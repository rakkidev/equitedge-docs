# Identity and KYC

Only verified investors can hold EquitEdge tokens. Verification has two parts: an off-chain **KYC/AML review** and an **on-chain identity**.

## 1. KYC review

You submit your details and documents once. An administrator (or the KYC provider, through a signed webhook) decides the result.

| KYC status | Meaning |
| --- | --- |
| `Not Yet` | You have not started. |
| `Pending` | Under review. |
| `Approved` | Passed. |
| `Rejected` | Not passed. Comments say why. |
| `Key Added` | Approved and your wallet's management key has been added to your identity. |

Every approval needs an **evidence reference** (a provider case id or document reference), and records who decided and when.

## 2. On-chain identity

After approval, the platform creates an on-chain identity for your wallet and a trusted issuer attaches a **claim** saying you passed KYC. The property token checks this claim on every transfer.

| Step | Done by |
| --- | --- |
| Create the identity for your wallet | Platform |
| Add your wallet's management key | Platform |
| Issue the KYC claim | Claim issuer (a trusted issuer) |
| Register your wallet on the property's identity registry | Platform, when you invest |

If a step fails, an administrator can retry it, grant the claim key, issue the claim or register the wallet globally.

## One identity per network

Identity and claims are **per network**. If you invest on a different network, the platform creates and registers the identity there too.

## What the token will and will not allow

| Situation | Result |
| --- | --- |
| Verified wallet receives tokens | Allowed |
| Wallet without a verified identity receives tokens | Rejected by the token |
| Transfer breaks a compliance rule | Rejected by the compliance contract |

## Your data

Sensitive fields such as bank details are stored encrypted. See [Security model](../platform/security.md).
