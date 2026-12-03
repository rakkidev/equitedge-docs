# Release of funds and fees

When a property is fully funded and the owner has bought their reserved shares, an administrator **releases** the funds from the escrow.

## Fees on release

Two fees are taken from the raise **when it is released**. Both are paid by the owner.

| Fee | Set by | Notes |
| --- | --- | --- |
| **Platform fee** | Administrator, one global rate | Default 2%. |
| **SPV fee** | Administrator, per country | Default 2% for countries without their own rate. The country comes from the property's address, with the SPV's registered country as a fallback. |

Each fee is 0 (off) or between 0.01% and 10%.

{% hint style="warning" %}
**Fees are fixed on the escrow when it is created.** Changing a fee later affects only escrows created afterwards. An escrow that is already collecting money keeps the fees it was created with.
{% endhint %}

## What the owner sees

The owner's **Financials** tab has a **Fees on release** panel with:

* **You receive (estimate)**: the raise minus both fees.
* A **split bar** showing the platform fee, SPV fee and the owner's share.
* The platform fee and SPV fee as percentages and amounts.
* A badge: **Fixed for this property** once the escrow exists, or **May change until the escrow is created** before then.

The **investor fee is not shown** to the owner. It is paid by the investor on top of each contribution and is not deducted from the owner's proceeds.

## Example

On a raise of $1,402,222 with a 2% platform fee and a 1.5% SPV fee (Switzerland):

| Item | Amount |
| --- | --- |
| Platform fee (2%) | $28,044.44 |
| SPV fee (1.5%) | $21,033.33 |
| **Owner receives** | **$1,353,144.23** |

## How release works

1. The raise reaches its goal and the deal state becomes `Succeeded`.
2. The owner must have bought their reserved shares.
3. An administrator requests release, approves it and releases the funds.
4. The escrow pays the fees and the remainder is paid to the owner. If the forward to the owner fails, the funds are safe in the treasury and a repeat release retries only the forward.

Release and token minting are **two separate administrator actions**. See [Escrow operations](../administrators/escrow-operations.md).
