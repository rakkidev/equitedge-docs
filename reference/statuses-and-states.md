# Statuses and states

## Property review status

| Status | Meaning |
| --- | --- |
| `Draft` | Being prepared by the owner. |
| `Pending` | Submitted for review. |
| `Approved` | Approved by an administrator, with an approved value. |
| `Rejected` | Declined. |
| `Return for Clarification` | Sent back to the owner. |

## Listing status

`Draft` or `Published`.

## KYC

`Not Yet`, `Pending`, `Approved`, `Rejected`, `Key Added`.

## SPV

`Not Yet`, `Awaiting Owner Signature`, `Pending`, `Approved`, `Return for Clarification`, `Rejected`.

## Escrow deal state

| State | Meaning |
| --- | --- |
| `PendingEnable` | Deployed, not enabled. |
| `Active` | Collecting contributions. |
| `Succeeded` | Goal reached. |
| `Refunding` | Refunds open. |
| `Released` | Funds released. |
| `Ended` | Finished. |

## Funding window phases

| Phase | Meaning |
| --- | --- |
| Open | Within the funding window. |
| Owner options | 75% or more funded and the owner is deciding between buy-out and extension. |
| Refundable | Below the threshold, the decision period ended, or a deadline passed. |

## Purchase record types

| Type | Meaning |
| --- | --- |
| `Purchase` | An investor or owner purchase. |
| `TransferOut` | Tokens sent to another holder (negative). |
| `TransferIn` | Tokens received from another holder. |
| `Refund` | A refund (negative, mirroring the purchase). |

Purchases are also `investor` or `ownerReserve`.

## Refund claim

`Requested`, `Confirmed`.

## Marketplace listing

`Active`, `Filled`, `Cancelled`.

## Deed NFT

`not_minted`, `pending`, `minted`, `failed`.

## Rent payout paid by

`admin` or `facilityManager`.

## Roles

`user`, `admin`, `facilityManager`.
