# Work log and contribution record (RUN_ID CWFB-NESSIBELI-RUN01)

Individual project: Amangeldinova Nessibeli Viktorovna, group 1. All steps below were run by me on my own laptop. Dates and times come from the headers of the raw evidence files (+05:00).

| Date | What I did | Evidence |
|---|---|---|
| Endterm | File upload, catalogue, verified backup, loss and restore on one YugabyteDB node; tags `endterm`, `endterm-pre-defense` | `A*.png`, endterm report |
| 2026-12-11 17:58 | Baseline before Part B: 4 services, 11 endterm files | `step0_baseline.txt` |
| 2026-12-11 19:04 | B1: added yb2, yb3 (fixed volume ownership with `chown -R 10001:100`), RF3, second worker, multi-host `DATABASE_URL` | `b1_cluster.txt`, `b1_*.png` |
| 2026-12-11 19:21 | Recorded per-tablet Raft leaders | `b1_tablet_leaders.txt` |
| 2026-12-11 19:52 | B2: accounts and first transfer, ledger, receipt | `b2_first_transfer.txt` |
| 2026-12-11 19:58–20:10 | B3: idempotent replay and last-balance race | `b3_idempotency.txt`, `b3_race.txt` |
| 2026-12-11 20:22 | B4: receipt original/backup hashes | `b4_receipt_hashes.txt`, `receipts/` |
| 2026-12-11 20:25 | B5: worker lease recovery (worker-2 stopped, worker-1 took over) | `b5_worker_crash.txt` |
| 2026-12-11 21:21–22:46 | B6: baseline, one node down under load, two nodes down, recovery | `b6_*.txt`, `b6_*.png` |
| 2026-12-11 23:16 | B7: reconciliation and pytest (5 passed, 1 failed) | `b7_reconciliation_and_tests.txt` |
| 2026-12-13 | Fixed idempotent replay status in `app/main.py` (commit `6a589f0`); pytest 6 passed | `b7_reconciliation_and_tests.txt` |
| 2026-12-15 15:22 | B8: clean clone of `final-release` (code `317d627`), smoke test, down/up persistence | `b8_clean_deploy.txt`, `b8_down_up.txt` |
| 2026-12-15 15:36 | B9: load test at 1, 5, 10 clients | `b9_load.txt` |
| 2026-12-16 | Final README, run manifest, B9 graph, report and slides; `final-release` moved to the documentation commit (`final-code-b8` keeps 317d627) | `run_manifest.txt`, `b9_load.png`, `report/` |

Full commit history: `git log --oneline --date=short --format="%h %ad %s"`.

AI assistance: setup guidance, explanations of errors, and drafts of the README, report and slides. Commands and results are my own.
