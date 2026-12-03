# What is EquitEdge?

EquitEdge is a platform for **fractional ownership of real estate**. A property is divided into shares. Investors buy shares with USDC and receive a security token for each share. The token proves ownership, earns rental income and can be sold to other verified investors.

## The problem

Property investing has three long-standing barriers:

| Barrier | What it means |
| --- | --- |
| **High entry points** | Direct ownership needs large capital up front. |
| **Slow exits** | Selling a property takes months. |
| **Opaque records** | Ownership and income history are hard to verify. |

## The approach

| Barrier | How EquitEdge answers it |
| --- | --- |
| High entry points | Investments start at **$100**. Each property is split into shares. |
| Slow exits | Tokens can be listed on a **secondary market** for other verified holders. |
| Opaque records | Issuance, transfers and distributions happen on-chain and can be inspected on the network explorer. |

## What makes it different

**Every property sits in its own SPV.** Each asset is isolated in a Special Purpose Vehicle (the platform's reference jurisdiction is Switzerland), which clarifies investor rights.

**The token enforces the rules.** Tokens follow **ERC-3643**, the permissioned security-token standard. A transfer to a wallet without a verified identity is rejected by the token itself, not by a spreadsheet.

**Money is held in escrow.** Investor USDC is not paid to the owner directly. It stays in the property's escrow until funding succeeds, and can be refunded if it does not.

**Fees are visible.** Investors see their fee in the order summary before they confirm. Owners see theirs on the property's Financials tab.

## What the platform includes

| Component | Purpose |
| --- | --- |
| Customer app | Marketplace, investor dashboard, owner tools, facility-manager and admin screens. |
| Admin app | A separate staff console for administrators, served with the admin API. |
| Public API and admin API | One code base, two deployments with different permissions. |
| Smart contracts | ERC-3643 token suite, crowdfunding escrow, secondary marketplace, certificate NFT, membership. |
| Marketing site | Public pages: home, articles, exchanges, contact and legal. |
| Interactive demo | A guided product walkthrough for visitors. |

## Supported networks

Properties are issued on **XDC**, **Avalanche** and **Solana**. Each property page shows the network it is on. See [Blockchain networks](../platform/blockchain-networks.md).

## Important limits

* Investing involves risk, including the loss of capital. Returns are not guaranteed.
* No single holder, owner included, may end up with more than **29%** of a property.
* The secondary market is limited to verified holders, so selling can take time.

See [Risks](../investors/risks.md).
