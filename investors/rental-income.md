# Rental income

Rental income from the property is collected and distributed to token holders in proportion to the tokens they hold, on the schedule set for each property. The property page shows the expected ROI and the **dividend frequency**. These are projections from the property owner, not guarantees.

## How a distribution is calculated

An administrator (or the property's facility manager) enters the **gross rent** collected for the period. The platform then works out what is left to share.

```
Gross rent collected
  − maintenance cost            (the property's standing maintenance cost, plus any one-off extra for this payout)
  − distribution fee            (1% of gross rent, sent to the EquitEdge treasury)
  ────────────────────────────
  = Net rent shared with investors
```

The net amount is divided by the number of tokens, giving a **per-share amount**. Each holder receives that amount for every token they hold.

| Detail | Behaviour |
| --- | --- |
| Who is paid | Every confirmed holder, using live on-chain token balances once the token exists. |
| Rounding | Each amount is rounded to 6 decimals. The largest holder absorbs any remainder so the total matches exactly. |
| Currency | USDC. |
| Who funds the transfers | The platform admin wallet, or the facility manager's own verified wallet. |
| Record | Each distribution stores the gross rent, maintenance, fee, per-share amount and every recipient, so it can be audited later. |

{% hint style="info" %}
The one-off extra maintenance is added for that distribution only. It is not written back to the property.
{% endhint %}

## Where to see what you received

| Screen | Shows |
| --- | --- |
| Distributions | Every distribution with its amount and status. |
| Distribution detail | The breakdown and the transaction. |
| Holdings | Your balances. |

## Unfinished distributions

A distribution is paid in steps. If one is interrupted, it can be resumed, so nobody is paid twice and nobody is missed.

## Tax

Tax depends on where you live. EquitEdge does not give tax advice. Speak to a tax adviser about rental income and any gain when you sell.
