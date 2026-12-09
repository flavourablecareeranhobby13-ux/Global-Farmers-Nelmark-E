# NEL-002 Phase 2 Integration Guide

This package is a safe integration overlay for the existing Global Farmers / Nelmark Global TT Hub repository. It adds a static dashboard and an import-oriented PostgreSQL schema. It is not a live financial connection, authenticated service, or deployed portal.

## Contents

- `frontend/index.html` — static USD-primary / TTD-secondary status dashboard.
- `backend/database/schema.sql` — PostgreSQL tables for account metadata, imported transactions, dated FX rates, and audit events.
- `docs/INTEGRATION_GUIDE.md` — setup and import contract.

## Install and review

1. Review the schema and confirm that the target PostgreSQL database is new or explicitly approved. The schema creates `nel002_*` tables; it does not create a database or configure credentials.
2. Apply `backend/database/schema.sql` using your organization’s approved database process. Use a least-privilege database role and protect backups.
3. Open `frontend/index.html` as a static file or serve it through your existing trusted web host. No API, authentication flow, external platform integration, or write behavior is included.
4. Populate records only from statements or API exports that you have independently verified. Keep source records and import logs according to your retention policy.

## Import contract

Imports are manual and out of scope for this scaffold. Map reviewed data to these tables; do not assume that a screenshot or unverified export is authoritative.

### Accounts

Provide a human-readable `display_name`, `provider`, and supported currency (`USD` or `TTD`). New records default to `not_connected`. Do not create a connected status unless a real integration has been separately implemented and reviewed.

### Transactions

Each record requires a transaction type (`deposit`, `withdrawal`, `trade_pnl`, `fee`, or `other`), a non-negative amount, currency, occurrence timestamp with timezone, and a source name. Preserve provenance in `source_reference`; mark imported facts `unverified` until reconciliation is complete. A trade P/L record must remain `trade_pnl`; it is not a deposit, withdrawal, or withdrawable cash balance. Do not infer balances by summing incomplete transaction histories.

The dashboard’s USD 54.30 is only an unverified reported trade P/L from a screenshot. It is deliberately not inserted as a verified transaction or account balance.

### FX rates

Record USD-to-TTD rates with the rate date, source name, and source reference. Leave TTD equivalents unavailable until an applicable rate is independently verified. Never silently use a stale or unsourced rate.

### Audit events

Use audit rows for non-sensitive import and review metadata. Do not place authentication tokens, API secrets, card data, CVVs, seed phrases, private keys, or sensitive personal data in event details, notes, or source references.

## Import validation

Before loading any file, validate its structure and types, reject unknown currencies and transaction types, check timestamps and decimal precision, detect duplicate source records, and quarantine malformed or unverified rows for review. Treat all imported text as untrusted input. Do not use SQL assembled by string concatenation. Maintain a reviewable mapping from each imported row to its original statement or export without storing secrets.

## Security boundary

This is not a production-ready financial service. It does not authenticate to Binance, Trendo, a card issuer, or Google Wallet, and it does not authenticate users or expose an API. Do not put credentials, card numbers, CVVs, API secrets, seed phrases, or private keys in the repository or database.

Before publishing a live API or connecting real accounts, implement and test authentication, authorization, rate limiting, input validation, HTTPS, secret management, monitoring, secure backups, and recovery procedures. Obtain an independent security review and appropriate compliance advice. Do not connect real funds or rely on displayed values until the complete system has been verified.
