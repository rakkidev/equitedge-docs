# Rates, audit and reconciliation

## Exchange rate

Memberships are priced in CHF and paid in **EEG**. EEG has no market price feed, so an administrator sets the **EEG/CHF rate** on the Rates screen. The app divides the CHF price by this rate to get the EEG amount at checkout.

## Audit trail

Every state-changing request made by an administrator, or aimed at an administrative route by anyone, is recorded after the response. This covers money and compliance actions such as KYC approvals, escrow deploy, release and refund, token mints, rent distributions and plan rates. Failed attempts are recorded too. An optional alert webhook (`ADMIN_ALERT_WEBHOOK_URL`) can notify staff.

## Ledger reconciliation

The **Reconciliation** screen runs a **read-only** check that the database ledger agrees with the chain. It changes nothing; it reports.

For each deployed property it compares, wallet by wallet, what the ledger says an investor holds with what the token contract says. It also lists purchases that were paid but never minted, and any tokens minted to wallets the ledger does not know (`unaccountedFractions`).

Purchases not yet minted (for example, escrow contributions waiting for release) are not counted as on-chain, and refund rows are not counted because refunds apply to escrow money before any token is minted. A script (`reconcile-ledger`) runs the same check from the command line.

## Deleting records

The **Records** screen can delete records. It first shows a **preview** of what else would be removed. Deletions are audited.

## Contact messages

Messages sent through the public contact form are stored and protected by Cloudflare Turnstile when configured.
