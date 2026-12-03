# Deployment

## Services

| Service | Command | Notes |
| --- | --- | --- |
| Public API | `yarn workspace @equitedge/api start` with `API_ROLE=public` | Internet-facing. No EVM signing keys. |
| Admin API | `yarn workspace @equitedge/api start:admin` with `API_ROLE=admin` | Private network or allowlist. Holds signing keys. |
| Customer app | `yarn workspace @equitedge/app start` after `build` | Serves the built app. |
| Admin app | Built static app | Points at the admin API. |
| Marketing site | `yarn workspace @equitedge/site start` | Express server plus static files. |

## Staging

`./staging.sh` manages the whole staging stack from the repo root. It needs `admin.env` and `public.env`.

| Command | Does |
| --- | --- |
| `build` | Build the customer and admin apps. |
| `up` | Start admin API, public API, customer app and admin app. |
| `down` | Stop everything. |
| `restart` | Down then up. |
| `status` | Show what is running and run health checks. |
| `logs [name]` | Follow logs (`admin-api`, `public-api`, `app`, `admin-app`). |
| `create-admin you@company.com` | Create or reset an admin. |

## Production checklist

1. `API_ROLE` is `public` on the public service and `admin` on the admin service.
2. `INTERNAL_SIGNER_SECRET` is the same on both and at least 32 characters.
3. The public service holds **no** EVM signing key. It has `ADMIN_API_INTERNAL_URL` and `CLAIM_ISSUER_ADDRESS`.
4. The admin service holds all signing keys.
5. `/internal` and the admin API are not reachable from the internet.
6. `ALLOW_KYC_BYPASS` and `SEED_ADMIN` are off.
7. A dedicated certificate minter key is set.
8. `TRUST_PROXY` matches the proxies in front.
9. `yarn check:deploy-env public` and `yarn check:deploy-env admin` pass.
10. Contract addresses are filled in for every enabled chain.
11. Solana is not enabled in production unless the key-handling gap is accepted.
12. `SUBSCRIPTION_TEST_DURATION_MINUTES` is unset.

## Build

```bash
yarn build
```

This checks images and the UI types, then builds the app, demo, site and admin.
