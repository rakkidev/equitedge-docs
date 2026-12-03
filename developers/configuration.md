# Configuration

The backend reads environment files (`public.env` and `admin.env`, from `public.env.example` and `admin.env.example`). Only variable **names** are listed here. Never commit values.

## Core

| Variable | Purpose |
| --- | --- |
| `APP_ENV`, `NODE_ENV` | Environment. Local development needs `APP_ENV=dev` and `NODE_ENV=development`. |
| `API_ROLE` | `public`, `admin`, or `all` (local only). |
| `PORT`, `ADMIN_API_PORT` | Service ports. |
| `CLIENT_URL`, `API_PUBLIC_URL`, `PUBLIC_API_URL` | Public addresses. |
| `ADMIN_API_INTERNAL_URL`, `REACT_APP_ADMIN_API_URL` | Where the public API and the admin app reach the admin API. |
| `TRUST_PROXY` | Number of proxies in front of the service. |
| `MONGODB_URI` | Database connection. |
| `RDS_ENABLED` | Use the PostgreSQL repository layer. |

## Networks

| Variable | Purpose |
| --- | --- |
| `ENABLED_CHAINS`, `DEFAULT_CHAIN_ID` | Networks served (API). |
| `APP_PUBLIC_ENABLED_CHAINS`, `APP_PUBLIC_DEFAULT_CHAIN_ID` | Networks shown in the browser. |
| `XDC_APOTHEM_RPC_URL`, `AVALANCHE_FUJI_RPC_URL`, `APP_PUBLIC_SOLANA_DEVNET_RPC`, `RPC_URL_<chainId>` | RPC endpoints. |
| `<NAME>_<chainId>` (for example `USDC_TOKEN_43113`) | Override one contract address on one chain. |
| `SUBSCRIPTION_CONTRACT_ADDRESS`, `EEG_TOKEN_ADDRESS` | Membership contract and token. |

## Keys and signing

| Variable | Purpose |
| --- | --- |
| `ADMIN_PRIVATE_KEY`, `IR_AGENT_PRIVATE_KEY`, `JUDGE_PRIVATE_KEY`, `TRUSTED_ISSUERS_REGISTRY_PRIVATE_KEY`, `CLAIM_ISSUER_PRIVATE_KEY`, `CERTIFICATE_MINTER_PRIVATE_KEY`, `EQUITEDGE_TREASURY_PRIVATE_KEY` | EVM signing keys. **Admin service only** in production. |
| `CLAIM_ISSUER_ADDRESS` | Address of the claim issuer key (public service). |
| `INTERNAL_SIGNER_SECRET` | Shared secret between public and admin services (32+ characters). |
| `EQUITEDGE_TREASURY_ADDRESS`, `ADMIN_NFT_WALLET_ADDRESS` | Treasury and deed-NFT wallets. |
| `SOLANA_ADMIN_SECRET_KEY`, `SOLANA_CLAIM_ISSUER_SECRET_KEY`, `SOLANA_JUDGE_SECRET_KEY`, `SOLANA_TREASURY_ADDRESS`, `SOLANA_ADMIN_NFT_WALLET_ADDRESS`, `SOLANA_PENDING_STORE` | Solana keys and addresses. |

## Sign-in and security

| Variable | Purpose |
| --- | --- |
| `JWT_SECRET`, `JWT_EXPIRE`, `JWT_STAFF_EXPIRE` | Token signing and lifetimes. |
| `OTP_HASH_SECRET`, `SIGN_IN_DOMAIN` | One-time codes and the wallet sign-in message. |
| `BCRYPT_ROUNDS`, `BCRYPT_CONCURRENCY`, `BCRYPT_MAX_QUEUE`, `ALLOW_BCRYPTJS` | Password hashing. |
| `GENERAL_RATE_LIMIT`, `REGISTER_RATE_LIMIT`, `GAS_LIMIT_PER_HOUR` | Rate limits. |
| `TURNSTILE_SECRET_KEY` | Contact-form CAPTCHA. |
| `BANK_DATA_KEY` | Field encryption for bank details. |
| `ALLOW_KYC_BYPASS`, `SEED_ADMIN` | Development helpers. Keep off elsewhere. |
| `KYC_PROVIDER_URL`, `KYC_WEBHOOK_SECRET` | KYC provider integration. |
| `ADMIN_ALERT_WEBHOOK_URL` | Alerts for administrator actions. |

## Storage and mail

| Variable | Purpose |
| --- | --- |
| `S3_BUCKET`, `AWS_REGION`, `APP_ENV_STORAGE` | File storage. |
| `PINATA_JWT`, `PINATA_API_KEY`, `PINATA_SECRET_API_KEY`, `PINATA_GATEWAY_URL` | IPFS pinning. |
| `DOCUMENT_URL_HOSTS` | Allowed hosts for document links. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `MAIL_LOGO_URL` | Email. |

## Business tuning

| Variable | Default | Purpose |
| --- | --- | --- |
| `FUNDING_MIN_PERCENT_FOR_OWNER_BUYOUT` | 75 | Funded percentage that unlocks owner buy-out. |
| `FUNDING_OWNER_DECISION_DAYS` | 7 | Owner decision period after the end date. |
| `FUNDING_OWNER_RESERVE_DEADLINE_DAYS` | 14 | Time to buy the owner's reserve after the pool fills. |
| `FUNDING_SPV_REJECTION_DEADLINE_DAYS` | 30 | Time to fix a rejected SPV. |
| `FUNDING_MAX_EXTENSIONS` | 2 | Most extensions per raise. |
| `FUNDING_MAX_TOTAL_EXTENSION_DAYS` | 180 | Most extra days in total. |
| `FUNDING_EXTENSION_FEE_EEG_PER_30_DAYS` | 0 | Extension fee in EEG per 30 days. |
| `FM_MAX_RENT_PAYOUT_USDC` | 10000 | Facility-manager payout cap. |
| `FM_PAYOUT_COOLDOWN_MINUTES` | 60 | Gap between facility-manager payouts. |
| `SUBSCRIPTION_TEST_DURATION_MINUTES` | unset | Shortens trials and plans for testing. Leave unset in production. |

## Browser variables

Variables beginning `APP_PUBLIC_` are exposed to the browser through the public environment loader. Do not put secrets in them.

## Checking a deployment

`yarn check:deploy-env` fails when a deployed service is missing something it needs. It prints only the **names** of what is wrong.
