# Open questions and assumptions

This documentation was written from the source code. These points should be confirmed before the guide is published to customers.

## To confirm with the product team

| Topic | What to confirm |
| --- | --- |
| **Refund conditions** | The FAQ says contributions can be refunded from the escrow, less a 1% refund fee, if a property is not funded. Confirm the exact customer-facing conditions. |
| **Token issue timing** | Tokens are minted by an administrator after release. Confirm how this is described to investors. |
| **Investment fee in production** | The default is 0% (off). Confirm the live rate and that investors should see it by name ("platform fee"). |
| **Lock-in meaning** | The About page says holders can sell after the lock-in ends. Confirm whether the lock-in also affects direct transfers. |
| **Governance buyback** | The landing page mentions committee-approved buyback rates. The code has proposals and votes, but no buyback mechanism was found. Confirm the wording. |
| **PostgreSQL layer** | Repositories for accounts and the catalogue exist behind `RDS_ENABLED`. Confirm whether it is used in production. |
| **Jurisdiction** | The platform's reference SPV jurisdiction is Switzerland. Confirm what to say about other countries. |
| **KYC provider** | A provider integration (`KYC_PROVIDER_URL`, webhook) exists alongside manual review. Confirm which is live. |
| **Fee-aware contracts** | Fees on chain depend on the contract build deployed per network (`feesOnChain`). Confirm which networks have the fee-aware build. |

## Known gaps in the code base

| Gap | Detail |
| --- | --- |
| **Solana key isolation** | Solana flows co-sign with keys held by the public service. Do not enable Solana in production until this is redesigned or accepted as a known risk. |
| **CAPTCHA coverage** | Turnstile protects only the contact form. Sign-in is protected by rate limits. |
| **EVM contribution timing** | On EVM networks the investor's wallet sends the contribution, so rules run when it is recorded. The release gate before minting is the safety net. |

## Documentation conventions

* Amounts are in USDC unless stated.
* Percentages are shown as the platform shows them. Stored values are basis points.
* Default values can be changed by configuration or by an administrator. Check the live settings for production.
