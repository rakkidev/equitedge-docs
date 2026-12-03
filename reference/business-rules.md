# Business rules and constants

## Investing

| Rule | Value | Source |
| --- | --- | --- |
| Minimum investment | 100 USDC | Platform rule. |
| Minimum price per share | 100 USDC | `fraction-pricing`. |
| Minimum shares per property | 4 | `fraction-pricing`. |
| Maximum ownership per holder | 29% | `fraction-pricing`. Applies to owners and investors. |
| Payment token | USDC (6 decimals) | Per-chain config. |

## Fees

| Fee | Default | Range | Who pays | When |
| --- | --- | --- | --- | --- |
| Platform fee | 2% (200 bp) | 0, or 0.01% to 10% | Owner | At release |
| Default SPV fee | 2% (200 bp) | 0, or 0.01% to 10% | Owner | At release |
| SPV fee by country | Per country | 0, or 0.01% to 10% | Owner | At release |
| Investment fee | 0% (off) | 0, or 0.01% to 10% | Investor | On every contribution |
| Rent distribution fee | 1% of gross rent | Fixed in code | Property income | At each distribution |
| Refund fee | 1% | Set at escrow creation | Refunded investor | On refund |
| Marketplace fee | Read from contract | Contract | Seller | On sale |

Fees are stored in basis points (1 bp = 0.01%). Percentages are rounded down to the token's smallest unit, like the contracts.

## Funding

| Rule | Default |
| --- | --- |
| Funded percentage that unlocks owner buy-out | 75% |
| Owner decision period after the end date | 7 days |
| Owner reserve deadline after the pool fills | 14 days |
| SPV rejection deadline | 30 days |
| Extension lengths | 30, 60 or 90 days |
| Maximum extensions | 2 |
| Maximum total extension | 180 days |
| Extension fee | EEG per 30 days, configurable |

## Membership

| Plan | CHF per year | Images | Videos |
| --- | --- | --- | --- |
| Ordinary | 2,000 | 250 | 15 |
| Gold | 3,000 | 500 | 25 |
| Platinum | 4,000 | 1,000 | 50 |

Free trial: 15 days. Subscription length: 365 days.

## Facility managers

| Rule | Default |
| --- | --- |
| Largest payout | 10,000 USDC |
| Gap between payouts | 60 minutes |

## Rent distribution order

```
Net = Gross rent − maintenance (standing + one-off) − 1% distribution fee of gross
Per-share = Net ÷ tokens
```

## Display

Dollar amounts are shown to the cent (2 decimals). The exact amount is calculated and charged to 6 decimals.
