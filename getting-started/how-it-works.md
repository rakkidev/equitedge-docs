# How it works

This page follows one property from listing to exit. Each step links to the page that explains it.

## The lifecycle

```
Owner lists property  ──►  Admin reviews, sets the approved value
                                          │
                                          ▼
                     Owner confirms value and share split
                     (escrow and deed NFT are provisioned)
                                          │
                                          ▼
                              Owner publishes the property
                                          │
                                          ▼
                Investors contribute USDC during the funding window
                                          │
                    ┌─────────────────────┴───────────────────────┐
                    ▼                                             ▼
        Goal reached (Succeeded)                        Goal not reached
                    │                                             │
      Owner buys reserved shares                   Extension / owner buy-out
                    │                                             │
         Admin releases funds                           Refund to investors
 (platform + SPV fees taken, owner paid)
                    │
                    ▼
   Admin mints tokens to every contributor
                    │
                    ▼
   SPV signed by the owner, approved by the admin
                    │
                    ▼
   Rent collected ──► distributed to token holders
                    │
                    ▼
   Holders vote, hold, or sell on the secondary market
```

## Step by step

### 1. The owner lists a property

The owner needs an active membership plan, then fills in the property details, financials, rental information and manager details, and uploads documents. The property starts as a **Draft** and becomes **Pending** when submitted. See [Listing a property](../owners/listing-a-property.md).

### 2. The admin reviews it

An administrator can approve, reject or return the property for clarification, and sets the **approved value**. The owner then confirms (or rejects) that value and chooses the share split. See [Valuation and share structure](../owners/valuation-and-shares.md).

### 3. The escrow is created

Confirming the value and split provisions the property's escrow and its deed NFT. The **platform fee** and **SPV fee** that apply are **fixed on the escrow at this moment**. The owner can then publish the property. See [Release of funds and fees](../owners/release-and-fees.md).

### 4. The SPV

Each property is held by an SPV. An administrator uploads the SPV details and documents, the owner signs once the property is fully funded, and an administrator approves it. Investing is **not** blocked while the SPV is pending. See [The SPV](../owners/spv.md).

### 5. Investors contribute

Verified investors choose how many shares to buy and pay in USDC. The order summary shows the price, the platform fee added on top, and the network fee. See [Investing in a property](../investors/investing.md).

### 6. Funding closes

* **Goal reached.** The deal reaches *Succeeded*. The owner must buy their own reserved shares before funds can be released.
* **Window ends short of the goal.** Rules decide between owner buy-out, extension and refund. See [Funding window and extensions](../owners/funding-window.md).

### 7. Release and minting

An administrator releases the funds. The platform fee and SPV fee are taken, and the rest goes to the owner. Separately, the administrator mints tokens to every contributor. See [Escrow operations](../administrators/escrow-operations.md).

### 8. Income, governance and exit

Rental income is distributed to token holders. Holders can vote on proposals and sell on the secondary market once any lock-in ends. See [Rental income](../investors/rental-income.md), [Governance and voting](../investors/governance.md) and [Selling on the secondary market](../investors/secondary-market.md).

## Two money flows to keep apart

| Flow | Who pays | When | Where it comes from |
| --- | --- | --- | --- |
| **Investor platform fee** | Investor | On every contribution | Added on top of the investment |
| **Platform fee and SPV fee** | Owner | At release | Taken out of the raise |
| **Rent distribution fee** | Property income | At each rent distribution | Taken from gross rent |

The owner never sees the investor fee, and the investor never pays the owner's fees.
