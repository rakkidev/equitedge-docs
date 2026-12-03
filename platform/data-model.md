# Data model

Main application state lives in **MongoDB**, accessed with Mongoose. These are the collections.

## People and access

| Collection | Holds |
| --- | --- |
| **User** | Account, role, sign-in method, profile, wallets, subscription state. |
| **Kyc** | One per user. Status, evidence reference, reviewer, provider fields. |
| **Spv** | User-level SPV record. |
| **UserBank** | Bank details (sensitive fields encrypted). |
| **WalletNonce, WalletLoginChallenge, WalletSession, EmailLoginChallenge** | Sign-in challenges and sessions. |

## Property and funding

| Collection | Holds |
| --- | --- |
| **Property** | The listing, financials, rental, manager, SPV status, token, escrow and deed NFT details. |
| **PropertySpvDocument** | Documents attached to a property's SPV. |
| **Buy** | The investor ledger: purchases, transfers in and out, and refunds. |
| **RefundClaim** | Requested and confirmed refund claims. |
| **SolanaPending** | Prepared Solana transactions awaiting signature. |
| **UsedPaymentHash** | Transaction hashes already used, to stop replays. |

## Market and governance

| Collection | Holds |
| --- | --- |
| **Listing** | A cache of marketplace listings. The contract is the source of truth. |
| **Proposal, Vote** | Property-level decisions and weighted votes. |
| **ManagerRating** | One 1 to 5 rating per investor per property. |
| **Wishlist** | Saved properties. |

## Money and configuration

| Collection | Holds |
| --- | --- |
| **FeeSetting** | The platform-wide fees (singleton `global`). |
| **SpvCountryFee** | The SPV fee per country. |
| **ExchangeRate** | The EEG/CHF rate. |
| **Plan, PaymentHistory** | Membership tiers and purchases. |
| **Payout** | Rent distributions with full breakdown and recipients. |

## Operations

| Collection | Holds |
| --- | --- |
| **AuditLog** | Administrator and administrative-route actions. |
| **Notification** | In-app notices, such as "property fully funded". |
| **Contact** | Public contact-form messages. |
| **UploadedFile** | Stored file records. |
| **Lock** | Short-lived locks so only one process does a job at a time. |

## The Buy ledger

`Buy` has a `recordType` of `Purchase`, `TransferOut`, `TransferIn` or `Refund`. Transfers are recorded as a matched pair with opposite signs, and a refund is a negative entry that mirrors the purchase. Because quantities are simply summed, holdings, stats, rent shares and caps net out correctly everywhere.

A purchase is also marked `investor` or `ownerReserve`, so the owner's reserve and the investor pool are capped separately.

## Migrations

Schema and index changes are applied with explicit migrations (`yarn db:up`), not silently at startup.
