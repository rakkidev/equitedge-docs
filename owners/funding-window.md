# Funding window and extensions

A property raises money during its **funding window**, from a start date to an end date. The owner chooses the length (the window period) when setting up the property. The page for each property shows the days left.

## What happens when the window ends

The outcome depends on how much investors have bought.

| Situation | What can happen |
| --- | --- |
| **Fully funded** | The deal moves to `Succeeded`. The owner buys their reserved shares, then an administrator releases funds. |
| **75% or more funded** | The owner has a **decision period** (7 days by default) to either **buy the remaining shares** themselves or **extend the window**. If the owner does nothing, the raise becomes refundable. |
| **Below 75% funded** | No owner buy-out. The raise is refundable straight away, although the owner can still extend before an administrator starts the refund. |

An administrator can override an early refund deliberately.

## Extending the window

The owner can extend the window by **30, 60 or 90 days** by paying an EEG-token fee to the EquitEdge treasury. The platform checks on-chain that a matching payment really happened before moving the end date.

| Limit | Default |
| --- | --- |
| Fee | Set per 30 days of extension (0 means not configured) |
| Maximum number of extensions | 2 |
| Maximum total extra days | 180 |

These limits exist so investor money is never locked indefinitely.

## Other deadlines that protect investors

| Deadline | Default | Effect |
| --- | --- | --- |
| Owner decision period after the end date | 7 days | After it, the raise is refundable. |
| Owner reserve deadline after the end date, once investors filled the pool | 14 days | The owner must buy their reserved shares, or the raise becomes refundable. |
| SPV rejection deadline | 30 days | If a rejected SPV is not approved, investors become refundable. |

All of these values can be tuned by configuration without a code change. See [Business rules and constants](../reference/business-rules.md).

## Where to see it

The owner's property page shows window status, the funded percentage, the decision deadline and the extension options.
