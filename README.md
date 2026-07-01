# Job Radar

Lightweight job alert service for recent postings. It uses JobSpy to search job
boards, filters by title/location/freshness, deduplicates links in SQLite, and
sends Telegram alerts.

## Single Config File

Edit `config.json` to control the scanner. The code should not require editing
for normal changes like city, sources, freshness window, title queries, filters,
Telegram recipients, or business hours.

Useful checks:

```powershell
python -m job_radar --config config.json --show-config
python -m job_radar --config config.json --test-telegram
```

`--show-config` prints the effective source locations. For Canadian Indeed
searches, the app derives the short Indeed location from `city`, for example
`Toronto, Ontario, Canada` becomes `Toronto, ON`.

## Setup

1. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

2. Copy the example config if `config.json` does not exist:

```powershell
Copy-Item config.example.json config.json
```

3. Edit `config.json`.

## Run Once

```powershell
python -m job_radar --config config.json --once
```

Dry run, without Telegram:

```powershell
python -m job_radar --config config.json --once --dry-run --debug-results
```

## Run Continuously

```powershell
python -m job_radar --config config.json --loop
```

The service only scans during the configured business-hours window unless
`business_hours.enabled` is set to `false`.

## Notes

- `sources` controls which boards are searched.
- The SQLite database at `database_path` prevents repeat notifications.
- `--resend-seen` is only for one-time backfills; normal runs should omit it.
- Google Jobs via JobSpy is currently unreliable; keep `google` out of `sources`
  unless you are explicitly testing it. Use `--diagnose-google` to classify
  Google failures. HTTP 429 means Google is rate-limiting the current IP/session.

