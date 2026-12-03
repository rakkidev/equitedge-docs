# Escrow operations

Each property has its own escrow. On EVM networks it is a **Safe** (multi-signature wallet) with a **crowdfund escrow module**. On Solana it is an escrow account owned by the escrow program. The Escrow screen drives it.

## Deal states

| State | Meaning |
| --- | --- |
| `PendingEnable` | The escrow module is deployed but not enabled yet. |
| `Active` | Collecting contributions. |
| `Succeeded` | The goal is reached. Release is allowed. |
| `Refunding` | Refunds are open. |
| `Released` | Funds have been released. |
| `Ended` | Finished. |

## Setting up an escrow

| Action | What it does |
| --- | --- |
| **Deploy** | Creates the Safe and module with the goal, price per share, refund fee, platform fee, SPV fee and deadline. Normally triggered automatically. |
| **Enable module** | Enables the module on the Safe. |
| **Confirm module** | Moves the module to `Active`. |

The goal covers the shares for sale **plus the owner's reserved shares**.

## Releasing funds

| Action | Notes |
| --- | --- |
| **Request release** | Only when the deal is `Succeeded` and the owner has bought their reserved shares. |
| **Approve release** | Second step. |
| **Release** | Pays the fees and forwards the owner's share. Safe to repeat: finished legs are skipped. |
| **Instant release** | Runs the whole sequence in one go. |

## Minting tokens

**Mint** is separate from release and is re-runnable. It deploys the property's token suite if needed, registers each contributor and mints their share. Contributors without a verified identity are reported and notified.

## Refunds

| Action | Notes |
| --- | --- |
| **Request refund** | Blocked while the owner can still buy out or extend, unless forced. |
| **Approve refund** | Moves the escrow to `Refunding`. |
| **Refund batch** | Refunds contributors in batches of up to 100. |

Investors can also claim their own refunds. See [Refunds](../investors/refunds.md).

## Contributors

The Escrow screen lists contributors with their contributions and mint status.

## Failure handling

If forwarding the owner's share fails after a successful release, the funds stay safe in the treasury, and pressing Release again retries only the forward.
