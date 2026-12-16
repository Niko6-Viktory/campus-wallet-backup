# Campus Wallet: Receipt Backup and Recovery (Final project)

- Course: CSS4004 Distributed and Cloud Computing
- Author: Amangeldinova Nessibeli Viktorovna, group 1
- Professor: Kazi Golam Rabbani
- RUN_ID: `CWFB-NESSIBELI-RUN01`
- Tags: `endterm` / `endterm-pre-defense` (Part A), `final-release` (Part B), `final-code-b8` (the code commit deployed in B8)
- Final code commit: `317d627e89f4b805e0ef0eb5af72724d7ebaec9f` (deployed from a clean clone in B8). The `final-release` tag points to the documentation commit on top of it, which changes no code (see [Traceability](#traceability)).

Full results are in [`evidence/run_manifest.txt`](evidence/run_manifest.txt), the report in [`report/`](report/) and the slides in [`report/slides/`](report/slides/).

## What the system does

A small campus wallet with double-entry bookkeeping, where every transfer gets a JSON receipt that is stored, backed up and checked by SHA-256, and any file can be restored after its original is lost.

1. **Transfer.** `POST /transfers` (admin token + `Idempotency-Key`) locks both account rows in a fixed order, checks the sender's balance, updates both balances, inserts the transfer, one DEBIT and one CREDIT ledger entry and a `PENDING` receipt record, all in one transaction.
2. **Idempotency.** A repeated key returns the existing transfer (HTTP 200) instead of creating a second one.
3. **Receipt.** A backup worker writes a deterministic receipt `originals/<RUN_ID>/receipts/<transfer_id>.json` (sorted JSON with RUN_ID, accounts, amount and both ledger entries) and creates a backup job. Transfer status becomes `RECEIPT_READY`.
4. **Backup.** A worker claims the job with a time-limited lease, re-hashes the original, copies it to `backups/`, downloads the copy and hashes it again. Only then is the job `VERIFIED` and the file `BACKED_UP`.
5. **Lease recovery.** If a worker dies, its lease expires and the other worker takes the job (`attempts` goes up). Completion is conditional on `worker_id`, so a stale worker cannot overwrite a newer one.
6. **Loss and restore.** `POST /files/{id}/restore` copies the verified backup to `restored/` and checks its hash against the catalogue before reporting `RESTORED`.

## Architecture

```
                        Docker Compose project (one Windows host)
 client ──HTTP:8000──> api (FastAPI) ───────────┐
                          │                      │ SQL (yb1,yb2,yb3:5433, target_session_attrs=any)
                          │ S3 API               v
                          v               ┌────────────── YugabyteDB, RF3 ──────────────┐
                    minio (private bucket) │  yb1        yb2        yb3                  │
                    originals/ backups/    │  one Raft group per tablet; leaders differ  │
                    restored/              └─────────────────────────────────────────────┘
                          ^                      ^
 backup-worker-1 ─────────┴──────────────────────┤ claim job (lease), receipt, copy, re-hash
 backup-worker-2 ────────────────────────────────┘
```

Seven services: `yb1`, `yb2`, `yb3`, `minio`, `api`, `backup-worker-1`, `backup-worker-2`. Volumes: `yb1-data`, `yb2-data`, `yb3-data`, `minio-data`. Only the API (8000), MinIO (9000/9001), YSQL (5433) and the YugabyteDB UI (15433) are published, for local use only.

### Tables (YugabyteDB)

| Table | Purpose |
|---|---|
| `accounts` | balance per account, `CHECK (balance >= 0)`, unique `(run_id, owner_name)` |
| `transfers` | one row per transfer, unique `(run_id, idempotency_key)` |
| `ledger_entries` | exactly one DEBIT and one CREDIT per transfer |
| `files` | catalogue of uploads and receipts (keys, SHA-256, size, status) |
| `backup_jobs` | job status, `worker_id`, `attempts`, `lease_until` |

### S3 key layout (MinIO)

| Prefix | Content |
|---|---|
| `originals/<RUN_ID>/<file_id>/<name>` | uploaded file |
| `originals/<RUN_ID>/receipts/<transfer_id>.json` | wallet receipt |
| `backups/<RUN_ID>/<file_id>/<name>` | verified backup copy |
| `restored/<RUN_ID>/<file_id>/<name>` | copy produced by restore |

The bucket is private and versioned. `.env` is ignored by Git; `.env.example` contains placeholders only.

## Deployment guide (Windows 11, PowerShell, Docker Desktop)

Needs about 8 GB of free RAM for the full stack. Close heavy applications and watch `docker stats`.

```powershell
git clone https://github.com/Niko6-Viktory/campus-wallet-backup.git D:\CampusWallet-clean
cd D:\CampusWallet-clean
git checkout final-release

Copy-Item .env.example .env   # set your own RUN_ID, ADMIN_TOKEN, S3_BUCKET, MinIO credentials
# keep DATABASE_URL=postgresql://yugabyte:yugabyte@yb1:5433,yb2:5433,yb3:5433/yugabyte?target_session_attrs=any
Get-Content .env | ForEach-Object { if ($_ -match '^\s*([^#=\s]+)\s*=(.*)$') { Set-Item "env:$($matches[1])" $matches[2].Trim() } }
$env:AWS_DEFAULT_REGION = "us-east-1"
```

**One-time fixes for new volumes.** The YugabyteDB image runs as uid 10001 but new volumes are owned by root (`Permission denied: /home/yugabyte/yb_data/conf`):

```powershell
docker compose --profile cluster up --no-start
foreach ($n in "yb1","yb2","yb3") {
  docker compose --profile cluster run --rm --no-deps --user root --entrypoint chown $n -R 10001:100 /home/yugabyte/yb_data
}
docker compose up -d minio
aws s3api create-bucket --bucket $env:S3_BUCKET --endpoint-url http://localhost:9000
aws s3api put-bucket-versioning --bucket $env:S3_BUCKET --endpoint-url http://localhost:9000 --versioning-configuration Status=Enabled
```

**Start the full topology:**

```powershell
docker compose --profile cluster up -d --build
docker compose ps                                   # 7 services Up
curl.exe http://localhost:8000/health               # {"status":"ok","run_id":"<your RUN_ID>"}
docker compose exec yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "SELECT host,node_type FROM yb_servers() ORDER BY host;"
docker compose exec yb1 bin/yugabyted status --base_dir=/home/yugabyte/yb_data   # Replication Factor: 3
```

On my clean deploy the cluster first came up with one replica per tablet. I set RF3 with `docker compose exec yb1 bin/yb-admin --master_addresses yb1:7100,yb2:7100,yb3:7100 modify_placement_info cloud1.datacenter1.rack1 3` and checked that every tablet had a leader and two followers. YugabyteDB UI: http://localhost:15433.

### Smoke test: accounts, transfer, receipt, restore

```powershell
$h = @{ "X-Admin-Token" = $env:ADMIN_TOKEN; "Content-Type" = "application/json" }
$a = Invoke-RestMethod -Method Post http://localhost:8000/accounts -Headers $h -Body (@{owner_name="Alice-$env:RUN_ID"; initial_balance="1000.00"} | ConvertTo-Json)
$b = Invoke-RestMethod -Method Post http://localhost:8000/accounts -Headers $h -Body (@{owner_name="Bob-$env:RUN_ID"; initial_balance="100.00"} | ConvertTo-Json)
$h2 = $h + @{ "Idempotency-Key" = "pay-$env:RUN_ID-001" }
$body = @{from_account=$a.account_id; to_account=$b.account_id; amount="25.00"} | ConvertTo-Json
$t = Invoke-RestMethod -Method Post http://localhost:8000/transfers -Headers $h2 -Body $body
Invoke-RestMethod -Method Post http://localhost:8000/transfers -Headers $h2 -Body $body   # same transfer_id (HTTP 200)
Invoke-RestMethod http://localhost:8000/ledger/$($t.transfer_id)                         # one DEBIT, one CREDIT
Invoke-RestMethod http://localhost:8000/transfers/$($t.transfer_id)                      # RECEIPT_READY, receipt BACKED_UP
Invoke-RestMethod -Method Post "http://localhost:8000/files/$($t.receipt.file_id)/restore" -Headers $h
```

### Tests, reconciliation and load

```powershell
docker compose exec api pytest -q tests/test_integration.py      # 6 passed
docker compose exec yb1 bin/ysqlsh -h yb1 -U yugabyte -d yugabyte -c "SELECT run_id,sum(balance) FROM accounts GROUP BY run_id;"

$env:SENDER_ID = "<account uuid>"; $env:RECEIVER_ID = "<account uuid>"
foreach ($c in 1,5,10) {
  docker compose exec -e API_URL=http://localhost:8000 -e ADMIN_TOKEN -e SENDER_ID -e RECEIVER_ID -e REQUEST_COUNT=50 -e CONCURRENCY=$c api python scripts/load_transfers.py
}
```

### Redeploy and persistence

```powershell
docker compose --profile cluster down        # no -v: volumes are kept
docker compose --profile cluster up -d
curl.exe http://localhost:8000/health        # data and balances are still there
```

A Docker volume is not a backup: it survives container replacement, not host loss or `down -v`. The verified MinIO backup and the restore procedure are the separate recovery mechanism.

## My results (RUN_ID `CWFB-NESSIBELI-RUN01`)

| Step | Result | Raw evidence |
|---|---|---|
| A. Endterm file backup | `sample.txt` 50 B, all four SHA-256 equal (`4fff803e…0cbb`), original 404 after loss, restore `RESTORED` | `A*.png` |
| B1. Three nodes | `yb_servers()` lists yb1, yb2, yb3; RF 3; 11 endterm files kept | `b1_cluster.txt`, `b1_tablet_leaders.txt`, `b1_*.png` |
| B2. First transfer | 25.00: A 1000→975, B 100→125; one DEBIT + one CREDIT; receipt `BACKED_UP`, status `RECEIPT_READY` | `b2_first_transfer.txt` |
| B3. Idempotency | replay of `pay-CWFB-NESSIBELI-RUN01-001` returned the same `transfer_id`, balances unchanged, 2 ledger entries | `b3_idempotency.txt` |
| B3. Last-balance race | two parallel 80.00 from 100.00: one 201, one 409 `Insufficient balance`, final 20.00 | `b3_race.txt`, `b3_race.png` |
| B4. Receipt | original and backup receipt SHA-256 `ba36516b…e18f`, same as the API | `b4_receipt_hashes.txt`, `receipts/` |
| B5. Lease recovery | worker-2 held the job (attempts 1) and was stopped; after the 15 s lease worker-1 took it (attempts 2), `VERIFIED` | `b5_worker_crash.txt`, `b5_recovered.png` |
| B6. One node down | yb2 stopped under 600 requests: 0 errors, total 1200.00 before and after, `accounts` leader moved yb2→yb1, median 7.8 s | `b6_one_node_down*.txt`, `b6_*.png` |
| B6. Two nodes down | 3 attempts → HTTP 500, `/health` 503, `stray_transfers = 0`; after restart 3 nodes, balances unchanged | `b6_two_nodes_down.txt` |
| B7. Tests | first run 5 passed / 1 failed (replay returned 201); after the fix 6 passed; 0 broken ledger pairs | `b7_reconciliation_and_tests.txt` |
| B8. Clean deploy | clone of `final-release` (code `317d627`), 7 services, smoke transfer + restore OK; data survived down/up | `b8_clean_deploy.txt`, `b8_down_up.txt` |
| B9. Load | see below | `b9_load.txt`, `b9_load.png` |

### B9 load test (50 requests of 1.00 per level, 3 nodes RF3 on one host, 0 errors)

| Clients | Throughput | Median | p95 |
|---|---|---|---|
| 1 | 1.89 req/s | 430 ms | 738 ms |
| 5 | 4.61 req/s | 745 ms | 3,867 ms |
| 10 | 7.69 req/s | 1,070 ms | 2,663 ms |

![B9 load test](evidence/b9_load.png)

Throughput grows with concurrency while median latency rises, so requests wait on row locks of the same two accounts. The p95 at 5 clients is higher than at 10; with 50 requests the p95 is just the 48th sample, so a single slow request moves it. Runs vary on this 7.7 GB laptop.

## Change from the reference code

`app/main.py` differs from the course reference in one place. The reference returned the default 201 when an idempotency key was replayed, so `test_wallet_transfer_and_idempotency` failed (expected 200). I added a `response: Response` parameter to `transfer()` and set `response.status_code = 200` in both replay paths (the key lookup and the `UniqueViolation` path). The body and the stored data were already correct; only the status code changed. Commit `6a589f0`.

## Known limitations

- All three database nodes share one host: this shows container failure and Raft, not host-level availability.
- With two of three nodes down, writes fail (no Raft majority); the API returns 500 instead of a clean 503.
- One-node-down latency rose from about 0.6 s to about 8 s median; I did not isolate the cause.
- MinIO and the database are separate systems: the receipt is written after the transfer commits, so for a short time a transfer can be `RECEIPT_PENDING`.
- Original and backup live in the same MinIO instance.
- A fresh deploy needs manual steps: volume `chown`, RF3 via `modify_placement_info`, bucket and versioning.
- Read endpoints (`GET /files`, downloads) need no token.

## Traceability

```powershell
git rev-parse final-release^{commit}
git diff --stat 317d627 final-release -- app scripts tests Dockerfile docker-compose.yml requirements.txt .env.example   # empty
```

## Credits

The service code is the reference implementation from the course document "Campus Wallet, Receipt Backup and Recovery: Full Lab Tutorial", with the one change described above. I ran every step, collected the evidence and adapted the commands for Windows PowerShell. AI assistance is disclosed in the report.
