# Ledgerly project notes

Updated 2026-12-21.

## What we decided

- Ledgerly is intended to become an app for multiple customers.
- Direction for future Tally integration: online Ledgerly plus a local connector installed per customer, because Tally typically runs on the customer's computer.
- Initial sync direction requested: two-way.
- Keep Tally/company credentials out of browser code; do not expose Tally's local HTTP/XML port to the public internet.

## Current prototype

- `index.html`: Ledgerly UI, including a Tally sync setup page and browser-to-local-API persistence. Migrates old `ledgerly_company_records_v1` localStorage records when the API store is empty.
- `src/server.mjs`: local API bound to `127.0.0.1`, stores one local record set in `data/records.json`, and protects connector routes with a bearer token.
- `src/domain.mjs`: validation and limited Tally XML voucher build/parse mapping.
- `connector/cli.mjs` and `connector/tally-client.mjs`: preview by default; `--apply` sends new Income/Expense records as Receipt/Payment vouchers and imports supported Tally vouchers. Duplicate imports are skipped. Previously-synced edits are reported for manual review, not automatically synchronized.
- `test/`: 7 passing tests, including a mock Tally HTTP service.
- `README.md`: local setup, connector configuration, and limitations.

## Run locally

From PowerShell:

```powershell
Set-Location 'C:\Users\Dell\Desktop\CompanyRecords'
npm start
```

Open `http://127.0.0.1:4173`.

For connector usage, follow `README.md`. The API and connector must use the same private `LEDGERLY_CONNECTOR_TOKEN`; configure the exact Tally company and ledger names. Run connector preview first; only use `--apply` after reviewing it.

## Important limitations / next work

- Not a production multi-customer SaaS: no tenant accounts, deployed HTTPS service, secure enrollment/rotation, or hosted database.
- No real TallyPrime installation has been used for verification; XML compatibility needs testing against supported TallyPrime versions and a test company.
- Existing-record edits are detected for manual review but not synchronized/altered in Tally.
- No one-click or unattended sync in the UI; connector is run manually.
- The code uses dependency-free Node.js ES modules with JSDoc types; a TypeScript compiler was not available in the environment.

This note records project context, not a complete transcript of the chat.
