# Refunds

Your contribution sits in the property's escrow until funding succeeds. If it does not, you can get it back.

## When a refund is possible

| Situation | Outcome |
| --- | --- |
| The funding window ends and the raise is **below 75%** funded | Refundable straight away. The owner can still extend the window by paying the extension fee before an administrator starts the refund. |
| The raise is **75% or more** funded but not complete | The owner gets a decision period (7 days by default) to buy the remaining shares or extend the window. If they do nothing, the raise becomes refundable. |
| Investors filled the pool but the owner did not buy their reserved shares | Refundable after the owner's reserve deadline (14 days by default). |
| The SPV was rejected and not fixed | Refundable after the SPV rejection deadline (30 days by default). |

These thresholds and day counts can be changed by configuration. See [Business rules and constants](../reference/business-rules.md).

## How a refund works

1. An administrator **requests** the refund and a second step **approves** it, which puts the escrow into `Refunding`.
2. You can **claim** your refund yourself from the Refunds screen, or an administrator can refund contributors in batches of up to 100.
3. The refund is recorded as a negative ledger entry that mirrors your purchase, so your holdings, stats and rent shares net out correctly.

## What you get back

You get your contribution back **less the escrow's refund fee**, which is set when the escrow is created (1% by default). The **investment fee** you paid on top is never part of a refund.

## Refund status

| Status | Meaning |
| --- | --- |
| `Requested` | Waiting for approval. |
| `Confirmed` | The on-chain claim completed. |
