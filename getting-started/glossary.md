# Glossary

| Term | Meaning |
| --- | --- |
| **Share / fraction** | One unit of a property. One share corresponds to one token. |
| **Token** | An ERC-3643 security token minted to an investor's wallet. |
| **ERC-3643 (T-REX)** | The permissioned security-token standard. Transfers are checked against an on-chain identity and compliance rules. |
| **KYC / AML** | Identity and anti-money-laundering checks an investor completes once. |
| **On-chain identity** | An identity contract linked to the investor's wallet, holding the KYC claim. |
| **Claim** | A signed statement from a trusted issuer that the investor passed KYC. |
| **Identity registry** | The contract that decides which wallets may hold a property's token. |
| **SPV** | Special Purpose Vehicle. The legal entity that holds one property. |
| **Escrow** | A contract that holds contributions until funding succeeds or they are refunded. |
| **Safe** | A multi-signature wallet. Each property escrow is built on a Safe with an escrow module. |
| **Judge** | The key that approves release and refund actions on the escrow. |
| **Deal state** | The escrow's stage: `PendingEnable`, `Active`, `Succeeded`, `Refunding`, `Released`, `Ended`. |
| **Funding window** | The period (start date to end date) during which a property can raise funds. |
| **Platform fee** | Fee taken from the raise at release. Paid by the owner. |
| **SPV fee** | Fee taken from the raise at release, set per country. Paid by the owner. |
| **Investment fee** | Fee the investor pays on top of each contribution. Also called the investor platform fee. |
| **Basis point (bp)** | 0.01%. Fees are stored in basis points. 200 bp is 2%. |
| **USDC** | The stablecoin used for investing, fees and income. |
| **Network fee** | The blockchain fee paid in the network's own coin (SOL, XDC, AVAX). |
| **Treasury** | The EquitEdge wallet that receives fees. |
| **Distribution** | A rent payout to token holders. |
| **Facility manager** | The person who manages a property day to day and can run its rent payouts. |
| **Lock-in** | A period after investing during which tokens cannot be sold on the marketplace. |
| **EEG** | The platform's token used to pay for memberships and funding-window extensions. |
| **Property deed NFT** | An NFT minted for the property, pointing to pinned deed metadata. |
| **Certificate NFT** | An NFT certificate contract used for investor certificates. |
