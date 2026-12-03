# Investing in a property

## Browse without an account

The marketplace, property cards and property pages are open to everyone. A card shows the property type, location, price per share, expected ROI, lock-in, funding progress, shares available, days left and network.

## Choose shares

On a property page, use the stepper or the quick buttons (1, 5, 10, 25, Max). The amount under the stepper is the **investment amount**: shares multiplied by the price per share.

## Review the order summary

The order summary lists:

| Line | Meaning |
| --- | --- |
| Price per share | Fixed for the property. |
| Shares | How many you chose. |
| Platform fee | A small percentage added on top of your investment. Shown only when the platform fee is above zero. |
| Network fee (est.) | Paid from your wallet in the network's own coin, on top of the total. |
| **Total** | Investment plus platform fee, in USDC. |

The **Invest** button shows the same total, for example `Invest · $3,000.65 USDC`. Amounts are displayed to the cent. The exact amount is calculated and charged to six decimals.

## Rules checked before money moves

| Rule | Detail |
| --- | --- |
| Profile complete | Name, phone and address. |
| KYC approved | And an on-chain identity with an issued claim on this network. |
| Minimum investment | $100. |
| Ownership cap | No holder may end up with more than 29% of a property. |
| Funding window | You can only invest while the property is open for funding. |
| Availability | You cannot buy more shares than are available. |

On Solana the platform checks these **before** you sign. On EVM networks your wallet sends the contribution itself, so the same rules are enforced when the contribution is recorded, and again before tokens are minted.

## The transaction

| Network | What you sign |
| --- | --- |
| **EVM (XDC, Avalanche)** | An approval so the escrow can use your USDC, then the contribution. |
| **Solana** | A prepared transaction built by the platform. You sign it, and the platform validates and submits it. |

The investment fee is paid in the **same transaction**, on top of the contribution, and goes to the treasury. It is never part of the raise and never part of a refund.

## After you invest

* Your USDC sits in the property's escrow.
* You receive an **acknowledgement certificate** straight away. See [Tokens and certificates](tokens-and-certificates.md).
* Your tokens are minted once funding is complete.
* If funding fails, you can claim a refund. See [Refunds](refunds.md).

## When the pool is full

When investors fill the investor pool, the property owner is notified. The owner must then buy their own reserved shares before an administrator can release the funds.
