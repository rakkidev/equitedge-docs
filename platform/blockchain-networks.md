# Blockchain networks

The platform serves **EVM** chains and **Solana** from one code base. Each network is described in a single registry (`apps/api/config/chains.js`, mirrored in the browser at `apps/app/src/config/chains.ts`).

## Supported networks

| Network | Chain ID | Family | Type |
| --- | --- | --- | --- |
| XDC Apothem | 51 | xdc | Testnet |
| XDC Mainnet | 50 | xdc | Mainnet |
| Avalanche Fuji | 43113 | avalanche | Testnet |
| Avalanche C-Chain | 43114 | avalanche | Mainnet |
| Solana Devnet | 900001 | solana | Testnet |
| Solana Mainnet | 900002 | solana | Mainnet |

Solana has no numeric chain id, so each cluster gets a synthetic one, large enough never to clash with a real EVM chain.

## Enabling networks

| Setting | Where |
| --- | --- |
| `ENABLED_CHAINS`, `DEFAULT_CHAIN_ID` | API environment |
| `APP_PUBLIC_ENABLED_CHAINS`, `APP_PUBLIC_DEFAULT_CHAIN_ID` | Browser environment |

Mainnets are opt-in. To add a chain, copy a block in the registry, change its values and add its chain id to `ENABLED_CHAINS`.

## How a network is chosen

1. The `x-chain-id` header (the user's active network).
2. `chainId` or `network` in the body or query.
3. `DEFAULT_CHAIN_ID`.

A property's stored network always beats the request's for administration, payouts, refunds and minting.

## Per-network contracts

Each network has its own set of deployed contract addresses, which are public and kept in the registry:

| Address | Purpose |
| --- | --- |
| `usdc` | Payment token |
| `marketplace` | Secondary marketplace |
| `certificateNft` | Certificate NFT |
| `subscription` | Membership (EEG) |
| `trexFactory`, `trexGateway`, `trexImplementationAuthority` | Token suite deployment |
| `trexIdentityFactory`, `trexIdentityRegistry`, `trexClaimIssuer` | Identity and claims |
| `trexRoleIrAgent`, `trexRoleTokenAgent` | Operating roles |
| `safeSingleton`, `safeProxyFactory`, `safeFallbackHandler`, `escrowFactory` | Escrow |

An empty value means "not deployed on this chain yet". A request that needs it fails with a message naming the chain and the missing key. Environment variables of the form `<NAME>_<chainId>` override a value for one deployment.

## Wallets per account

One EVM wallet and one Solana wallet per account. Identity and claims are per network.

## Fees on each network

| Network | Network fee paid in |
| --- | --- |
| XDC | XDC (TXDC on Apothem) |
| Avalanche | AVAX |
| Solana | SOL |
