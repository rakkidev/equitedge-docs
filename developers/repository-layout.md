# Repository layout

```
Equitedge/
├── apps/
│   ├── api/          Backend (Express). Public and admin deployments.
│   │   ├── config/       chains, contracts, escrow, trex, marketplace, payment, platform share
│   │   ├── contracts/    ABIs: certificate, escrow, trex
│   │   ├── middleware/   auth, rate limits, captcha, audit, profile and email gates
│   │   ├── models/       Mongoose models
│   │   ├── repositories/ PostgreSQL repositories (optional)
│   │   ├── routes/       One file per area
│   │   ├── scripts/      Operational scripts
│   │   ├── solana/       Solana adapter, IDLs, signing
│   │   └── utils/        Business rules and helpers
│   ├── app/          Customer app (React + Vite)
│   ├── admin/        Admin app
│   ├── site/         Marketing site + small Express server
│   └── demo/         Interactive product demo
├── packages/
│   ├── ui/           Shared components, styles, number formatting
│   ├── assets/       Brand assets
│   └── trex-sdk/     Solana T-REX program definitions
├── tests/            api, app, admin, site, demo, ui, scripts, integration
├── migrations/       migrate-mongo migrations
├── scripts/          Dev launcher, env loading, checks
├── staging.sh        Staging stack manager
└── package.json      Workspace root
```

## Where to find a business rule

| Rule | File |
| --- | --- |
| Fee maths | `apps/api/utils/fee-math.js` |
| Fee settings | `apps/api/utils/fee-config.js`, `models/fee-setting.js` |
| Funding window rules | `apps/api/utils/funding-window.js` |
| Purchase rules | `apps/api/utils/purchase-rules.js` |
| Share pricing and the 29% cap | `apps/api/utils/fraction-pricing.js` |
| Rent distribution | `apps/api/utils/rent-distribution.js` |
| Minting and release | `apps/api/utils/funding-finalizer.js` |
| Escrow creation | `apps/api/utils/escrow-auto-deploy.js` |
| Plans and trial | `apps/api/utils/seed-plans.js`, `utils/subscription.js` |
| Chains and contracts | `apps/api/config/chains.js` |
| Browser chain list | `apps/app/src/config/chains.ts` |

## Frontend structure (`apps/app/src`)

| Folder | Holds |
| --- | --- |
| `components/landing` | The landing page and its motion styles. |
| `components/properties` | Marketplace and property detail. |
| `components/user` | Investor and owner screens. |
| `components/admin` | Admin screens inside the customer app. |
| `components/facility-manager` | Facility-manager screens. |
| `api/registry`, `api/clients` | Endpoint definitions and typed clients. |
| `hooks`, `utils`, `config` | Shared logic, formatting, chain config and navigation. |
