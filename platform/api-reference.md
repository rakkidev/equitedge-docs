# API reference

This is a map of the API by area. Routes are mounted under `/api/...` (plus `/internal` and file upload). Unless stated, they require a signed-in user. Administrative routes exist only on the admin API.

{% hint style="info" %}
Send the user's active network in the `x-chain-id` header on every request that touches a chain.
{% endhint %}

## Users and sign-in (`/api/user`)

| Method and path | Purpose |
| --- | --- |
| `GET /wallet-nonce`, `POST /verify`, `POST /wallet-verify`, `POST /wallet` | Wallet sign-in and linking. |
| `POST /login`, `GET /logout` | Email sign-in and sign-out. |
| `POST /email-login`, `POST /email-verify` | Emailed-code sign-in. |
| `POST /attach-email`, `POST /wallet-signup-profile`, `POST /wallet-resend` | Finish a wallet account. |
| `POST /forgot`, `POST /reset-password` | Password reset. |
| `POST /edit`, `POST /update` | Edit profile. |
| `GET /admin/facility-managers`, `POST /admin/facility-managers` | Admin: list and create facility managers. |
| `PUT /admin/facility-managers/:id/assignments` | Admin: assign properties. |
| `POST /admin/facility-managers/:id/issue-temp-password` | Admin: issue a temporary password. |
| `POST /facility-manager/password-code`, `/change-password`, `/wallet-code`, `/wallet` | Facility-manager setup. |

## KYC and identity (`/api/kyc`, `/api/web3`)

| Method and path | Purpose |
| --- | --- |
| `GET /check` | Current KYC status. |
| `POST /edit` | Submit or update KYC. |
| `POST /webhook` | Signed provider result. |
| `GET /onchain-status`, `POST /create-onchain-identity`, `POST /repair-onchain-identity`, `POST /request-claim` | On-chain identity. |
| `GET /admin/all`, `PUT /admin/:id/verify` | Admin: list and decide. |
| `POST /admin/:userId/onchain-retry`, `/grant-claim-key`, `/issue-claim`, `/register-global` | Admin: fix on-chain steps. |
| `GET /api/web3/check-user-verification`, `POST /register-in-token-identity-registry`, `GET /check-token-mint-status` | Verification and mint status. |

## Properties (`/api/property`)

| Method and path | Purpose |
| --- | --- |
| `GET /`, `GET /facets`, `GET /recent` | Browse and filter properties. |
| `POST /` , `POST /edit`, `POST /delete-draft` | Create, edit, delete a draft. |
| `POST /confirm-value`, `POST /reject-value` | Owner's response to the approved value. |
| `POST /spv` | Owner signs the SPV. |
| `GET /window-status/:id`, `POST /extend-window` | Funding window. |
| `POST /publish` | Publish. |
| `POST /view`, `POST /rate-manager`, `POST /manager-rating` | Views and manager ratings. |
| `GET /admin/all`, `GET /admin/:id/detail` | Admin lists and detail. |
| `PUT /admin/:id/verify`, `POST /admin/:id/spv`, `PUT /admin/:id/verify-spv` | Admin review and SPV. |
| `POST /admin/:id/mint-nft`, `/deploy-token`, `/recalculate-available-fraction`, `/admin/repair-token-symbols` | Admin repair and issuance. |

## Buying and income (`/api/buy`)

| Method and path | Purpose |
| --- | --- |
| `POST /` | Record a purchase. |
| `POST /:id/retry-mint` | Retry a mint. |
| `GET /holdings`, `GET /investors/:propertyId` | Holdings and holders. |
| `GET /distributions`, `/distributions/:id`, `/pending-distributions`, `/pending-distributions-details`, `/last-distribution-date` | Rent received. |
| `GET /admin/payouts/:propertyId`, `/admin/payouts-history/:propertyId` | Admin payout previews and history. |
| `POST /admin/distribute-rent`, `POST /admin/resume-rent/:payoutId` | Admin rent distribution. |

## Escrow (`/api/escrow`, `/api/escrow-sign`, `/api/escrow-transaction`)

| Method and path | Purpose |
| --- | --- |
| `GET /:id`, `GET /status/:id` | Escrow details and status. |
| `GET /admin/requests`, `GET /admin/:id/contributors` | Admin lists. |
| `POST /admin/:id/deploy`, `/enable-module`, `/confirm-module` | Admin set-up. |
| `POST /admin/:id/request-release`, `/approve-release`, `/release`, `/instant-release`, `/mint` | Admin release and mint. |
| `POST /admin/:id/request-refund`, `/approve-refund`, `/refund-batch` | Admin refunds. |
| `/api/solana/escrow`, `/api/solana/market`, `/api/solana/onboarding` | Solana prepare, sign and submit routes for contributions, marketplace and identity. |

## Refunds, transfers and market

There is also `/api/refunds` for refund listings.

| Area | Routes |
| --- | --- |
| **Refund claims** (`/api/refund-claim`) | `GET /mine`, `GET /solana-state/:propertyId`, `POST /` |
| **Transfers** (`/api/transfer`) | `GET /lookup-recipient`, `GET /eligibility`, `POST /onboard-recipient`, `POST /record` |
| **Marketplace** (`/api/marketplace`) | `GET /:propertyId`, `GET /mine/listings`, `GET /config/info`, `GET /my-holding/:propertyId`, `POST /record-listing`, `/record-cancel`, `/record-purchase`, `/ensure-registered/:propertyId`, `POST /admin/:propertyId/unpause-token` |
| **Governance** (`/api/governance`) | `POST /admin/:propertyId/proposals`, `GET /:propertyId/proposals`, `POST /proposals/:proposalId/vote` |

## Facility managers (`/api/facility-manager`)

`GET /properties`, `/properties/:id`, `/payouts/:propertyId`, `/payouts-history/:propertyId`, `/wallet`, `POST /distribute-rent`, `/distribute-rent/start`, `GET /distribute-rent/unfinished/:propertyId`, `/distribute-rent/:payoutId`, `POST /distribute-rent/:payoutId/prepare-step`, `/record-step`, `/cancel`.

## Fees, rates and configuration

| Area | Routes |
| --- | --- |
| **Fees** (`/api/fees`) | `GET /` (any signed-in user), `GET /property/:id` (owner or admin), `PUT /`, `PUT /spv-country`, `DELETE /spv-country/:country`, `POST /sync` (admin) |
| **Rates** (`/api/rates`) | `GET /eeg-chf`, `PUT /eeg-chf` (admin) |
| **Plans** (`/api/plan`) | `GET /check` |
| **Payment history** (`/api/payment-history`) | Subscription purchase records |
| **SPV** (`/api/spv`) | `GET /check`, `GET /`, `POST /`, `GET /admin/all`, `PUT /admin/:id/verify` |

## Other

| Area | Routes |
| --- | --- |
| **Notifications** (`/api/notification`) | `GET /`, `POST /:id/read` |
| **Wishlist** (`/api/wishlist`) | `GET /`, `POST /add`, `POST /delete` |
| **Bank** (`/api/user-bank`) | `GET /`, `POST /` |
| **Files** | `GET /api/files/:id/download`, `/public-image`, `/local/:token` |
| **Contact** (`/api/contact`) | `POST /` (with CAPTCHA when configured) |
| **Settings** (`/api/setting`) | `GET /` |
| **Admin console** (`/api/admin-console`) | `GET /session`, `/dashboard`, `/reconciliation`, `/:resource`, `GET /:kind/:id/delete-preview`, `DELETE /:kind/:id` |
| **Audit** (`/api/audit`) | `GET /` |
| **Internal signer** | `POST /internal/signer/:op` (admin API only) |
