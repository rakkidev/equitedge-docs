# Selling on the secondary market

Verified holders can list tokens for sale to other verified holders. This is how you exit before any property sale.

## Lock-in

Some properties have a **lock-in period**, such as 1 year, shown on the property card. After it ends you can sell your tokens on the marketplace.

## How a sale works

| Step | What happens |
| --- | --- |
| **List** | You choose how many tokens and the price per token. Your tokens are held in the marketplace contract while the listing is active. |
| **Buy** | A verified buyer pays in USDC and receives the tokens. |
| **Cancel** | You can cancel an active listing and get your tokens back. |

Each listing is `Active`, `Filled` or `Cancelled`. The marketplace contract on each network is the source of truth. The platform keeps a cached copy so the marketplace page loads quickly, and only records a listing after checking the real on-chain event.

## Rules

| Rule | Detail |
| --- | --- |
| Buyers must be verified | The token checks every transfer. A buyer without a verified identity cannot receive tokens. |
| Ownership cap | No holder may end up above 29% of a property. |
| Marketplace fee | Charged by the marketplace contract. The current rate and recipient are shown in the app. |
| Per network | Each network has its own marketplace contract, so listing numbers repeat across networks. |

## Sending tokens directly

You can also transfer tokens to another verified holder. The platform checks the recipient's eligibility first, and can help onboard a recipient. Each transfer is recorded as a matching pair of ledger entries so holdings stay correct on both sides.

## No guarantee of a buyer

There is no guarantee of a buyer or a price. The market is limited to verified holders, so selling can take time. Treat property tokens as a long-term holding.
