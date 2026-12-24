# Ledgerly + Tally connector prototype

This is the first local integration foundation, not a production multi-customer SaaS release. The implementation uses dependency-free Node.js ES modules with JSDoc record types (the environment has no TypeScript compiler installed), so it can be run immediately without downloading packages. The UI/API currently run on loopback and store one local dataset in `data/records.json`. Browser-only data in `ledgerly_company_records_v1` is retained as a migration source and copied to the API on first launch when the API store is empty.

## Requirements

- Node.js 20 or newer (no npm packages are needed)
- TallyPrime configured on the same computer or a trusted local network, with its HTTP/XML interface enabled
- Existing Tally company and ledger names configured before importing vouchers

## Run Ledgerly

From PowerShell, in this folder:

```powershell
$env:LEDGERLY_CONNECTOR_TOKEN = [Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
npm start
```

Open `http://127.0.0.1:4173`. Keep the token available in this terminal for connector use. The app binds to `127.0.0.1` by default; do not expose this prototype API to the public internet.

## Connector configuration

In a second PowerShell terminal, set the **same** `LEDGERLY_CONNECTOR_TOKEN` value, then configure the local Tally endpoint, exact company name, and ledger names. Keep the token private and do not commit it into files:

```powershell
$env:LEDGERLY_CONNECTOR_TOKEN = '<same-token-as-server>'
$env:TALLY_URL = 'http://127.0.0.1:9000'
$env:TALLY_COMPANY = 'My Clothing Business'
$env:TALLY_CASH_LEDGER = 'Cash'
$env:TALLY_INCOME_LEDGER = 'Sales'
$env:TALLY_EXPENSE_LEDGER = 'Expenses'
npm run connector
```

The command defaults to **preview only**. Inspect the proposed changes first. To write Ledgerly records into Tally and import supported Tally vouchers into Ledgerly, run:

```powershell
npm run connector -- --apply
```

The connector stores sent record IDs in `data/connector-state.json`; back it up with the local data. If you switch Tally companies, stop and review/reset the connector state intentionally—do not reuse it across companies. The connector uses Tally references `LEDGERLY-<record-id>` to identify its own vouchers and avoid importing them back as new records.

## Supported mapping and limitations

- Ledgerly Income → Tally Receipt; Expense → Tally Payment.
- Each exported voucher has a cash/bank-side ledger and one category ledger; these ledgers must exist in the selected company.
- Imported Tally Receipt/Payment vouchers are reduced to one amount, one category, narration, date, and reference. Other voucher types are skipped.
- The connector only imports records with parseable voucher references and supported ledger-entry XML. Tally report/export XML can vary by TallyPrime configuration and version; validate against a test company before using real books.
- A Tally XML export/import is not a full accounting reconciliation. Review the preview and Tally’s import response. Existing or conflicting accounting data is never automatically overwritten by this prototype. New records sync automatically when you run `--apply`; edits to records already synced are reported for manual review and are not pushed or overwritten yet.

## Tests

```powershell
npm test
```

The test suite exercises record validation, XML escaping/mapping, supported voucher parsing, API token protection, and duplicate prevention using a temporary local store. It does not claim verification against a live Tally installation.

## Production work still required

A public multi-customer service needs HTTPS, tenant-scoped authentication/authorization, secure connector enrollment and token rotation, per-tenant databases, audit logs, encrypted secrets, rate limits, formal conflict/review workflows, and testing against supported TallyPrime versions. Do not deploy this prototype as-is or bind its API to a public interface.
