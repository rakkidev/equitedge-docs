# Security model

## Principles

| Principle | How it is applied |
| --- | --- |
| **Separate public and admin** | Two API deployments. The public one answers 404 for admin routes. |
| **Keep keys off the internet-facing service** | EVM signing keys live only on the admin service. The public service asks it to sign. |
| **Never trust a single secret** | Signing requests need an HMAC, a fresh timestamp, a one-time nonce, an allowlisted operation and agreement from the database. |
| **Check before money moves** | Purchase rules run before a Solana contribution is signed, and again before minting on every network. |
| **Make actions idempotent** | Minting, release and rent payouts skip anything already done, so retries are safe. |
| **Record everything that matters** | Administrator actions are audited, and failed attempts too. |

## Application controls

| Area | Control |
| --- | --- |
| **Rate limiting** | General and registration limits, sign-in throttling, a limit on gas-spending actions per hour (`GAS_LIMIT_PER_HOUR`). |
| **Input safety** | Input validators and safe-input helpers on routes. |
| **Sensitive fields** | Bank details are encrypted with a field key (`BANK_DATA_KEY`). |
| **Replays** | Used payment hashes are stored so one on-chain payment funds only one subscription. |
| **Concurrency** | Database locks stop two processes doing the same job, such as one purchase at a time per buyer and property. |
| **Headers** | Security headers on the app and site servers. |
| **Proxy trust** | `TRUST_PROXY` sets how many proxies sit in front, so per-IP limits see real addresses. |
| **Production guard** | In production the public service refuses to start with EVM signing keys, and API roles must be explicit. |

## Compliance controls

| Control | Detail |
| --- | --- |
| KYC evidence | Every approval needs an evidence reference and records the reviewer. |
| Ownership cap | 29% per holder, owner included. A recorded movement that breaks it is flagged for review (`complianceFlag`). |
| Permissioned token | Only verified wallets can hold or receive tokens. |
| Escrow | Funds are released to the owner only after success, and can be refunded otherwise. |

## Operational advice

* Keep `/internal` unreachable from the internet at the network level.
* Use a dedicated certificate-minter key in production, not the admin key.
* Keep `ALLOW_KYC_BYPASS` off outside development.
* Do not enable Solana in production until its key handling is redesigned, or accept the risk explicitly.
