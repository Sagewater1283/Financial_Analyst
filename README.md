# Financial_Analyst
Financial Analyst Repo
# Personal Cash-Flow Analyst

This project is a mock-data-first cash-flow analyst for checking, savings, and credit-card accounts.
It does **not** include investments, brokerage accounts, retirement accounts, crypto, trading, or payment initiation.

## What it does

- Tracks checking, savings, and credit-card accounts
- Stores normalized data in SQLite
- Detects recurring income, bills, subscriptions, duplicates, unusual transactions, stale data, and cash-buffer risk
- Forecasts liquid cash at 7, 14, 30, 60, and 90 days
- Generates concise daily and weekly Markdown reports

## Setup

```bash
pip install -r requirements.txt
```

## Run tests

```bash
pytest
```

## Generate reports

Daily report:

```bash
python -m src.reporting.daily_cash_report
```

Weekly report:

```bash
python -m src.reporting.weekly_spending_report
```

## Local dashboard

Run the dashboard on your Mac and bind it to all interfaces so you can open it from another device on the same network:

```bash
python -m src.dashboard.app --host 0.0.0.0 --port 8080
```

Then open `http://<your-mac-lan-ip>:8080` from another device on your network.

If you only want local access on the Mac itself, use:

```bash
python -m src.dashboard.app --host 127.0.0.1 --port 8080
```

The dashboard includes:

- liquid cash and buffer status
- 7/14/30/60/90 day forecasts
- account balances
- recurring items
- spending summaries
- alerts
- links to the daily and weekly Markdown reports

## Connecting real data

The project is still mock-first by default. The easiest first Plaid setup is:

1. Use Plaid Sandbox.
2. Connect one institution through Plaid Link.
3. Refresh the dashboard to pull accounts and transactions into SQLite.
4. Keep webhooks optional until you have a public HTTPS URL.

If you are running the dashboard on a Tailscale-only Mac, that is fine for a first pass. Plaid can complete Link in your browser, but Plaid webhooks will not be able to call a private Tailscale address directly.

Recommended flow:

1. Create a Plaid developer account.
2. Copy `.env.example` to `.env` and fill in `PLAID_CLIENT_ID` and `PLAID_SECRET`.
3. Keep `PLAID_ENV=sandbox` while you are learning.
4. Open the dashboard and go to `/plaid/connect`.
5. Click `Connect with Plaid Link`.
6. Finish the bank login flow in the Plaid popup.
7. Let the app exchange the public token and sync the data into SQLite.
8. Use `Refresh from Plaid` any time you want a manual update.
9. Later, if you expose the server on a public HTTPS URL, add `PLAID_WEBHOOK_URL` for automatic updates.

Sync command:

```bash
python -m src.sync.plaid_sync --provider plaid
```

Mock seed command:

```bash
python -m src.sync.plaid_sync --provider mock
```

Useful Plaid env vars:

- `PLAID_ENV=sandbox`
- `PLAID_CLIENT_ID`
- `PLAID_SECRET`
- `PLAID_ACCESS_TOKEN`
- `PLAID_WEBHOOK_URL`

Dashboard connect flow:

- Open `http://<host>:8080/plaid/connect`
- Generate a Link token from the server
- Use that token in Plaid Link on the client side
- POST the returned `public_token` to `/api/plaid/exchange`
- Configure Plaid webhooks to call `/api/plaid/webhook` only after the server is publicly reachable over HTTPS
- Run `python -m src.sync.plaid_sync --provider plaid` to refresh the SQLite cache

If you want the least confusing first setup, use the dashboard button flow first and skip webhook configuration until the local connection works.

Safety notes:

- Keep read-only products only
- Do not add Investments, Transfer, or payment initiation products
- Never commit access tokens, client secrets, or account numbers
- Keep all synced data normalized in SQLite

## Data and config

- `config/forecast_settings.yaml` controls the cash buffer and forecast thresholds
- `.env.example` shows the optional local overrides
- Mock data is seeded automatically into SQLite on first run
- Real bank credentials, account numbers, and API tokens are intentionally not used or stored

## Output

- SQLite database: `data/mock_cashflow.sqlite3`
- Daily report: `data/reports/daily/YYYY-MM-DD.md`
- Weekly report: `data/reports/weekly/YYYY-MM-DD.md`
