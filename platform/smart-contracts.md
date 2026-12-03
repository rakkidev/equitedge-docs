# Smart contracts

## Overview

| Contract group | Purpose |
| --- | --- |
| **T-REX / ERC-3643 suite** | The permissioned property token and its identity and compliance machinery. |
| **Crowdfund escrow** | Holds contributions, enforces fees, supports release and refund. |
| **Secondary marketplace** | Peer-to-peer sales of tokens between verified holders. |
| **Certificate NFT** | Certificates minted to a wallet and tagged with a property. |
| **Membership (subscription)** | Pays for owner plans in EEG. |
| **Payment token** | USDC (a mock USDC with 6 decimals on testnets). |

The ABIs shipped with the backend cover Safe, SafeProxyFactory, CrowdfundEscrowFactory, CrowdfundEscrowModuleLite, the T-REX contracts (Token, IdentityRegistry, ModularCompliance, TREXFactory, TREXGateway, IdFactory, Identity, ClaimIssuer) and the certificate NFT.

## The property token (ERC-3643)

Every property gets its own token suite, deployed through the T-REX factory when tokens are first minted.

| Piece | Role |
| --- | --- |
| **Token** | The security token. One token equals one share. |
| **Identity registry** | Decides which wallets may hold the token. |
| **Compliance** | Rules checked on every transfer. |
| **Identity (ONCHAINID)** | One per investor, holding KYC claims. |
| **Claim issuer** | The trusted issuer that signs KYC claims. |

A transfer to a wallet that is not registered with a valid claim is rejected by the token.

## The escrow

On EVM networks each property escrow is a **Safe** with an **escrow module**. It is created through the escrow factory with:

* the funding goal and price per share,
* the refund fee percentage,
* the platform fee and SPV fee in basis points (fixed at creation),
* the deadline, the judge and the property owner address (the platform treasury, which forwards the owner's share).

The investment fee is set on the factory and read live by every escrow.

### Fee-aware contracts

The fee-aware escrow build adds `setInvestFee()` on the factory and a ninth argument, the SPV fee in basis points, to `createPropertyEscrow()`. While the older build is deployed, fees on chain stay off and behaviour is as before. The property records `feesOnChain` to say which applies.

### Deal states

`PendingEnable`, `Active`, `Succeeded`, `Refunding`, `Released`, `Ended`.

### Roles

| Role | Does |
| --- | --- |
| **Judge** | Approves release and refund actions. |
| **Treasury / owner address** | Receives funds on release and forwards the owner's share. |
| **Contributors** | Can claim their own refund. |

## The marketplace

The secondary marketplace holds listed tokens while a listing is active. It takes a fee (`feeBps`, sent to `feeRecipient`) and pays in the chain's USDC. Each chain has its own contract, so listing ids repeat across chains.

## Certificate NFT

Minted by the owner of the contract (a dedicated minter key in production), tagged with a property id and pointing to an IPFS metadata URI. The property deed NFT is minted to one fixed platform wallet.

## Membership

The subscription contract takes EEG for owner plans. The backend records the purchase and gates owner access by the plan stored on the user account.

## Addresses

Public addresses live in `apps/api/config/chains.js`. Secrets such as private keys stay in environment files.
