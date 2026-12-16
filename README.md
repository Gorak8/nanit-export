# nanit-export

Tools to get your own Nanit baby-monitor data out of Nanit and into files and a Google Sheet.

| Folder | What it is |
|---|---|
| `nanit_export/` | `nanit_export.py` pulls your account's data into JSON/CSV; `nanit_report.py` builds daily totals (with overnight bedtime, wake time and wakings), an every-event log and charts. Also the macOS 7am job (`nanit_daily.sh`, `nanit_launcher.c`). See its README. |
| `nanit_cloud/` | A small Google Cloud Run service that refreshes a Google Sheet from Nanit every 30 minutes and on demand, with no computer involved. Start with `nanit_cloud/SETUP_GUIDE.md`. |

Nanit has no public API: this uses the same endpoints as the Nanit app, with your own login. Never commit
exported data, `session.json` or a refresh link to this repository.
