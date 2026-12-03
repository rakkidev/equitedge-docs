# Property and SPV review

## Reviewing a listing

| Action | Effect |
| --- | --- |
| **Verify** | Moves a fresh submission into the owner's financial and rental steps. |
| **Return for Clarification** | Sends the property back with comments. |
| **Reject** | Declines it. |
| **Approve** | Final approval. Requires an **approved value**, and is only possible after the owner completed the financial steps and resubmitted. |

Re-approving a property resets the owner's confirmation and lets them submit a fresh share split.

If an owner rejects the approved value, the administrator sees the rejected value and the owner's reason in the property detail.

## After approval

| Task | Detail |
| --- | --- |
| **Escrow** | Provisioned when the owner confirms the value and split. See [Escrow operations](escrow-operations.md). |
| **Deed NFT** | Minted automatically. Retry with *Mint NFT* if it is `failed`. |
| **Token symbol** | A repair action restores token symbols if needed. |
| **Available shares** | A recalculation action rebuilds the available-share count from the ledger. |

## SPV

The administrator **prepares** the SPV record (name, registration number, country, regulator, documents), then reviews it after the owner signs.

| Action | Result |
| --- | --- |
| **Upload SPV** | Status `Awaiting Owner Signature`. |
| **Verify SPV** | `Approved`, `Return for Clarification` or `Rejected`. |

## Fee preview

The property detail shows the platform fee and SPV fee that apply and what the owner would receive.
