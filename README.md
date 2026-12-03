---
description: The complete guide to EquitEdge, the fractional real-estate platform built on permissioned security tokens.
---

# EquitEdge Documentation

EquitEdge lets people own a share of verified real estate from **$100**. Each property is held in its own legal vehicle (an SPV), investors pay in **USDC**, and ownership is recorded as **ERC-3643 security tokens** in the investor's own wallet. Rental income is distributed to token holders, and tokens can be sold to other verified holders on a secondary market.

This GitBook explains the whole platform: what it does, who uses it, how money and tokens move, the rules the platform enforces, and how the software is built and run.

{% hint style="info" %}
**Where to start**

* New to the platform? Read [What is EquitEdge?](getting-started/what-is-equitedge.md) and [How it works](getting-started/how-it-works.md).
* Investing? Go to [Investor journey](investors/investor-journey.md).
* Listing a property? Go to [Property owner guide](owners/listing-a-property.md).
* Running the platform? Go to [Administrator guide](administrators/admin-console.md).
* Building or deploying? Go to [Developer guide](developers/repository-layout.md).
{% endhint %}

## The platform in one picture

| Question | Answer |
| --- | --- |
| What do investors buy? | Tokens that represent shares of one property. One token per share. |
| What do they pay with? | USDC, from their own crypto wallet. |
| Where does the money go? | Into the property's escrow, and only to the owner when funding succeeds. |
| What is the minimum? | $100 per investment. |
| How is the token protected? | ERC-3643 compliance: only verified (KYC/AML) wallets can hold or receive it. |
| How do investors earn? | Rental income, paid to token holders in proportion to the tokens they hold. |
| How do they exit? | List tokens on the secondary market, after any lock-in period. |
| Which networks? | XDC, Avalanche and Solana. |

## Who uses EquitEdge

| Role | What they do |
| --- | --- |
| **Investor** | Verifies identity, buys shares, receives tokens and rental income, votes, sells. |
| **Property owner** | Lists a property, forms an SPV, raises funds, receives the proceeds. |
| **Facility manager** | Manages an assigned property and runs its rent payouts. |
| **Administrator** | Reviews KYC, properties and SPVs, operates escrow, sets fees, distributes rent. |

## About this documentation

This guide was written from the EquitEdge source code (backend, customer app, admin app, marketing site and demo). Where behaviour depends on how a deployment is configured, the page says so. The page [Open questions and assumptions](reference/open-questions.md) lists the points that should be confirmed by the product team.
