# Campus Wallet: File Backup and Recovery (Endterm pre-defense)

**Course:** CSS4004 Distributed and Cloud Computing
**Author:** Amangeldinova Nessibeli Viktorovna, group: 1.
**Professor:** KAZI GOLAM RABBANI
**Repository scope:** first checkpoint only (upload, catalogue, backup with verification, loss, restore).
Wallet transfers, the three-node database and Raft experiments belong to the final project and are not part of this checkpoint.

## What the system does

1. **Upload.** A client sends a file to the FastAPI service (`POST /files`).
2. **Store.** The original is written to MinIO, a self-hosted S3-compatible store, under `originals/`.
3. **Catalogue.** The service records the name, size and SHA-256 checksum in YugabyteDB and creates a backup job.
4. **Backup.** A background worker claims the job, copies the object to `backups/`, downloads it again and compares the SHA-256 of the original and the copy. Only then is the job marked `VERIFIED`.
5. **Loss and restore.** After the original is deleted, `POST /files/{id}/restore` copies the verified backup to `restored/` and checks its hash against the catalogue before reporting `RESTORED`.

## Architecture

```
client --> FastAPI (api) --> YugabyteDB   (file catalogue, backup_jobs)
                 |
                 +--------> MinIO bucket  originals/  backups/  restored/
                                  ^
backup worker -------------------+  (claims job, copies, re-hashes, verifies)
```

### S3 key layout

| Prefix | Content |
|---|---|
| `originals/<RUN_ID>/<file_id>/<name>` | the uploaded file |
| `backups/<RUN_ID>/<file_id>/<name>` | the verified backup copy |
| `restored/<RUN_ID>/<file_id>/<name>` | the copy produced by restore |

The bucket is private. Objects can only be read with credentials. `.env` is ignored by Git, and `.env.example` contains placeholders only.

## Why SHA-256 and why verify twice
A SHA-256 checksum is a 256-bit fingerprint of the file's bytes. If even one byte changes, the fingerprint changes completely, so equal hashes are strong evidence that two files are identical.

At upload the API computes the hash and stores it in the catalogue. The worker then checks twice against that stored value: it downloads the original and confirms its hash still matches the catalogue, copies it to `backups/`, downloads the copy again and confirms the copy's hash matches too. I re-download the copy instead of trusting the copy call, because a successful copy request does not prove the stored bytes are correct. Only after both checks pass is the job marked `VERIFIED`.

At restore time the service copies the verified backup to `restored/`, hashes the restored bytes and compares them with the catalogue hash before returning `RESTORED`. The catalogue hash is therefore the single reference value for upload, backup and restore. In my run all four hashes were identical (`4fff803e...0cbb`).

## Run it (Windows 11, PowerShell, Docker Desktop)

```powershell
Copy-Item .env.example .env        # then set your own RUN_ID, ADMIN_TOKEN, S3_BUCKET, MinIO password
Get-Content .env | ForEach-Object { if ($_ -match '^\s*([^#=\s]+)\s*=(.*)$') { Set-Item "env:$($matches[1])" $matches[2].Trim() } }
$env:AWS_DEFAULT_REGION = "us-east-1"

docker compose up -d minio
aws s3api create-bucket --bucket $env:S3_BUCKET --endpoint-url http://localhost:9000
aws s3api put-bucket-versioning --bucket $env:S3_BUCKET --endpoint-url http://localhost:9000 --versioning-configuration Status=Enabled
```

First start of the database needs a one-time fix. The new volume is owned by root while the image runs as uid 10001, so the container otherwise crash-loops with `Permission denied: /home/yugabyte/yb_data/conf`:

```powershell
docker compose up --no-start yb1
docker compose run --rm --no-deps --user root --entrypoint chown yb1 -R 10001:100 /home/yugabyte/yb_data
docker compose up -d yb1
do { Start-Sleep -Seconds 5; docker compose exec -T yb1 postgres/bin/pg_isready -U yugabyte -h yb1 } until ($LASTEXITCODE -eq 0)
docker compose up --build -d api backup-worker-1
curl.exe http://localhost:8000/health      # must show your own RUN_ID
```

### Demo: upload, backup, loss, restore

```powershell
"Campus recovery evidence for $env:RUN_ID`n" | Set-Content sample.txt -NoNewline -Encoding ascii
Get-FileHash sample.txt -Algorithm SHA256
$resp = curl.exe -s -X POST "http://localhost:8000/files?owner_name=student-a" -H "X-Admin-Token: $env:ADMIN_TOKEN" -F "file=@sample.txt"
$env:FILE_ID = ($resp | ConvertFrom-Json).file_id
curl.exe -s "http://localhost:8000/files/$env:FILE_ID"          # BACKED_UP, job VERIFIED

$env:ORIGINAL_KEY = aws s3api list-objects-v2 --bucket $env:S3_BUCKET --endpoint-url http://localhost:9000 --prefix "originals/$env:RUN_ID/$env:FILE_ID/" --query 'Contents[0].Key' --output text
docker compose exec -T api python scripts/simulate_loss.py $env:ORIGINAL_KEY
aws s3api head-object --bucket $env:S3_BUCKET --key $env:ORIGINAL_KEY --endpoint-url http://localhost:9000   # 404 expected

curl.exe -s -X POST "http://localhost:8000/files/$env:FILE_ID/restore" -H "X-Admin-Token: $env:ADMIN_TOKEN"
curl.exe -s -L "http://localhost:8000/files/$env:FILE_ID/download/restored" -o restored-copy.txt
Get-FileHash sample.txt, restored-copy.txt -Algorithm SHA256
fc.exe /b sample.txt restored-copy.txt                           # no differences
```

### Integration test

```powershell
docker compose exec -T api pytest -q tests/test_integration.py::test_upload_backup_loss_and_restore
```

## My results

| Item | Value |
|---|---|
| RUN_ID | `CWFB-NESSIBELI-RUN01` |
| Test file | `sample.txt`, 50 bytes |
| file_id | `ce238588-ebc4-4388-bdaf-5266cb7fc291` |
| SHA-256 (original, catalogue, backup, restored) | `4fff803e6008368358874d1437db4adf58f267b46147aa46f727ae4224df0cbb` |
| Backup job | `VERIFIED` by `worker-1`, 1 attempt, no error |
| Original after loss simulation | `404 Not Found` from `head-object` |
| Restore | `RESTORED`, hashes equal, `fc.exe` reports no differences |
| Integration test | `1 passed` |

Screenshots are in [`evidence/`](evidence/): `A1-minio-bucket.png`, `A3-upload-catalogue.png`, `A3-hashes-match.png`, `A4-original-deleted.png`, `A4-restore-hashes-match.png`, `A5-test-passed.png`.

## Problems I hit

- **Python on Windows.** `python --version` failed because of the Windows app alias, and `py` pointed to Python 3.14. I used `py -3.12` to create the virtual environment so it matches the required version.
- **Git added the whole virtual environment.** I ran `git add .` before `.gitignore` contained `.venv/`. I undid it with `git reset`, added the ignore rules, and only then made the commits.
- **Project unpacked one folder too deep.** The files ended up in `CampusWallet\campus-wallet-backup\campus-wallet-backup`. I moved them up to the repository root.
- **Missing `.env`.** `docker compose` stopped with "required variable RUN_ID is missing" until I created `.env` from `.env.example`.
- **MinIO password exposed.** I accidentally showed the MinIO password outside the terminal, so I generated a new one and recreated the MinIO volume before creating the bucket.
- **YugabyteDB crash loop on first start.** The log showed `Permission denied: /home/yugabyte/yb_data/conf`. The new volume was owned by root, but the image runs as uid 10001. My first `chown yugabyte:yugabyte` failed because the group is called `users` (gid 100). `chown -R 10001:100` fixed it.
- **Bash commands in the lab.** `export`, `sha256sum`, `cmp` and `curl` do not work as written in PowerShell. I used `Get-FileHash`, `fc.exe /b`, `curl.exe` and a small loop to load `.env`.


## Known limitations

- One database node and one worker. No failure experiments.
- Original, backup and restored copy live in the same MinIO instance, so this does not protect against losing the storage node itself.
- The backup is created asynchronously, so there is a short window after upload when only the original exists.
- No encryption at rest, quotas or malware scanning.
- Restore always uses the verified backup and overwrites the `restored/` key.

## Credits

The service code is based on the reference implementation in the course lab document "Campus Wallet, Receipt Backup and Recovery: Full Lab Tutorial". I ran, tested and adapted it for Windows PowerShell, and the evidence above comes from my own run. AI assistance is disclosed in the report.
