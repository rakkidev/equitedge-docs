# Facility manager guide

A facility manager looks after one or more properties and can run their **rent payouts**. They have their own sign-in and a limited set of screens.

## Getting started

| Step | Detail |
| --- | --- |
| **Account** | An administrator creates the account, assigns properties and issues a **temporary password**. |
| **Sign in** | Use the facility-manager login. |
| **Change password** | Required with an emailed code. |
| **Register a wallet** | Verify a wallet with an emailed code. Payouts are paid from this wallet. |

## Screens

| Screen | Purpose |
| --- | --- |
| **Payouts** | Properties assigned to you, pending distributions and history. |
| **Property detail** | Details and holders of an assigned property. |
| **Wallet** | Your verified payout wallet. |
| **Password** | Change your password. |

## Running a rent payout

1. Open an assigned property and enter the **gross rent** collected for the period, plus any one-off extra maintenance with a note.
2. Review the preview: maintenance, the 1% distribution fee, the net amount and each investor's share.
3. Start the payout. It runs in **steps**, each prepared and then recorded, so an interruption can be resumed or cancelled.
4. The platform records every recipient and transaction.

See [Rental income](../investors/rental-income.md) for the maths.

## Safety limits

Payouts made by a facility manager are limited by two settings:

| Setting | Default | Meaning |
| --- | --- | --- |
| `FM_MAX_RENT_PAYOUT_USDC` | 10,000 | Largest payout a facility manager can run in one go. |
| `FM_PAYOUT_COOLDOWN_MINUTES` | 60 | Minimum gap between payouts. |

You can only act on properties assigned to you.

## Ratings

Investors who hold shares can rate a property's manager from 1 to 5 stars.
