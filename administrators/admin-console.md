# Admin console

The admin console is for platform staff. It runs as a **separate app** against the **admin API**, which is reachable only from a private network or allowlist. Staff sign in with their own credentials and a one-time code.

## Screens

| Screen | Purpose | Guide |
| --- | --- | --- |
| **Dashboard** | Headline numbers and recent activity. | |
| **KYC** | Review identity verification and manage on-chain identities. | [KYC review](kyc-review.md) |
| **Properties** | Review listings, set values, manage SPVs and deed NFTs. | [Property and SPV review](property-review.md) |
| **Escrow** | Deploy, release, mint and refund. | [Escrow operations](escrow-operations.md) |
| **Payouts** | Distribute rent. | [Rent distribution](rent-distribution.md) |
| **Facility managers** | Create managers and assign properties. | [Facility manager guide](../facility-managers/facility-manager-guide.md) |
| **Rates** | The EEG/CHF exchange rate. | [Rates, audit and reconciliation](rates-audit-reconciliation.md) |
| **Fees** | Platform, investment and SPV fees. | [Fee configuration](fee-configuration.md) |
| **Reconciliation** | Compare the ledger with on-chain data. | [Rates, audit and reconciliation](rates-audit-reconciliation.md) |
| **Records** | Browse and delete records, with a preview first. | |

## Principles

* **Everything an administrator does that changes money or compliance is logged.** See the audit trail.
* **The public API answers 404 for every administrative route.** Staff operations run on the admin API only.
* **Signing keys live on the admin service.** The public API asks the admin service to sign. See [Architecture](../platform/architecture.md).
* **Destructive actions show a preview.** Deleting a record first shows what else would be removed.

## Creating the first administrator

Run the create-admin script, or use `./staging.sh create-admin you@company.com` on a staging stack. In local development, `SEED_ADMIN` can seed one. See [Running locally](../developers/running-locally.md).
