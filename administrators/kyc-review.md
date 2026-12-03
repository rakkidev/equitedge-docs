# KYC review

The KYC screen lists every submission with its status and comments.

## Deciding a submission

| Action | Result |
| --- | --- |
| **Approve** | Status becomes `Approved`. An **evidence reference** is required (a provider case id or document reference). The reviewer and time are recorded. |
| **Reject** | Status becomes `Rejected`, with comments for the investor. |

If a KYC provider is configured, results can also arrive through a **signed webhook**. Only the webhook writes the provider case id, provider status and result time.

## On-chain follow-up

After approval, the investor's on-chain identity must exist and carry a claim. The KYC screen offers these tools when a step fails:

| Tool | Use it when |
| --- | --- |
| **Retry on-chain** | The identity creation did not finish. |
| **Grant claim key** | The issuer needs the investor's management key. |
| **Issue claim** | The identity exists but has no KYC claim. |
| **Register globally** | The wallet is missing from the global identity registry. |

Investors can also repair their own identity from their KYC screen.

## Development-only bypass

A KYC bypass exists for development. It only works when `ALLOW_KYC_BYPASS=true` is set explicitly **and** the environment is not production. It must stay off elsewhere.

## Operational scripts

The API ships scripts to audit investor claim topics, fix global claim topics and trusted-issuer topics, diagnose global verification and clean up unverified users. See [Running locally](../developers/running-locally.md).
