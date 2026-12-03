# Running locally

## Requirements

* Node 24 or later (below 27), Yarn 4.
* MongoDB.
* Environment files in the repo root. Start from `public.env.example` and `admin.env.example`.

## Install

```bash
yarn install
```

## Start everything

```bash
yarn dev
```

This runs an image check, then a launcher that starts each dev server on its own port and shows their status. You can also run them separately:

| Command | Starts |
| --- | --- |
| `yarn dev:app` | Customer app |
| `yarn dev:api` | Backend (watch mode) |
| `yarn dev:admin` | Admin app |
| `yarn dev:site` | Marketing site |
| `yarn dev:demo` | Product demo |

The customer app runs at `http://127.0.0.1:4800` and the public API at `4801` by default. The admin API listens on `4805`. Each dev server can override its port, and ports must be unique.

## Local mode

For local development set `APP_ENV=dev` and `NODE_ENV=development`. Only then can `API_ROLE=all` run both API roles in one process.

## Database

```bash
yarn db:status     # show migrations
yarn db:up         # apply migrations
yarn db:down       # roll back one
yarn db:create     # create a migration
```

## First administrator

Use the create-admin script in `apps/api/scripts`, or set `SEED_ADMIN` in local development. On a staging stack: `./staging.sh create-admin you@company.com`.

## Useful scripts

| Script | Purpose |
| --- | --- |
| `reconcile-ledger.js` | Compare the ledger with the chain. |
| `audit-investor-claim-topics.js`, `fix-global-claim-topics.js`, `fix-global-trusted-issuer-topics.js`, `add-global-claim-topic.js`, `diagnose-global-verification.js` | Identity and claim diagnostics and fixes. |
| `recover-trex-token.js`, `recover-trex-token-symbol.js` | Token recovery. |
| `check-property-onchain-fields.js`, `check-listings.js` | Data checks. |
| `backfill-facility-managers.js`, `cleanup-unverified-users.js`, `resolve-wallet-conflict.js` | Data maintenance. |
| `yarn check:connections` | Verify the configured connections work. |

## KYC bypass

Only for development, and only when `ALLOW_KYC_BYPASS=true`. Never enable it in production.
