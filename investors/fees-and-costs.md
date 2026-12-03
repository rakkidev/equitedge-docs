# Fees and costs

An investor can meet three kinds of cost.

| Cost | Paid to | Amount | Where you see it |
| --- | --- | --- | --- |
| **Share price** | The property's raise | Shares × price per share | Stepper and order summary |
| **Platform fee** | EquitEdge treasury | A percentage of your investment, set by the platform | Order summary |
| **Network fee** | The blockchain | Small, paid in SOL, XDC or AVAX | Order summary (estimate) |

## The platform fee

The platform fee is the **investment fee** configured by an administrator. It is stored in basis points, can be 0 (off) or between 0.01% and 10%, and is read live. A change applies to every escrow at once, including ones already collecting money.

It is added on top of the contribution, paid in USDC, and is **never** part of the amount raised or of any refund.

### Example

| Item | Value |
| --- | --- |
| Investment | $3,000.05 |
| Platform fee at 0.02% | $0.60 |
| **Total charged** | **$3,000.65** |

The platform rounds the fee down to the token's smallest unit, the same way the contracts do.

## What you never pay

Owners pay the **platform fee** and **SPV fee** out of the raise, at release. Those never come out of your investment. See [Release of funds and fees](../owners/release-and-fees.md).

Rent distributions have their own deductions (maintenance and a distribution fee) taken before you are paid. See [Rental income](rental-income.md).

## Secondary market

Selling on the marketplace carries a **marketplace fee**. The current rate is read from the marketplace contract and shown in the app. See [Selling on the secondary market](secondary-market.md).

## Refunds

A refund returns your contribution less the escrow's refund fee. See [Refunds](refunds.md).
