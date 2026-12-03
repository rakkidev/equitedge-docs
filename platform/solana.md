# Solana

Solana is supported alongside the EVM networks. The business rules are identical; the transaction mechanics differ.

## Programs

| Program (IDL) | Purpose |
| --- | --- |
| `equitedge_escrow` | The crowdfunding escrow. |
| `equitedge_secondary_marketplace` | Secondary sales. |
| `equitedge_certificate` | Certificates. |
| `trex_token`, `trex_identity`, `trex_identity_registry`, `trex_claim_topics_registry`, `trex_trusted_issuers_registry`, `trex_modular_compliance`, `trex_gateway`, `trex_role_manager`, `trex_dva`, `trex_hook` | The ERC-3643-style token suite on Solana. |
| `my_usdc` | Test USDC. |

## Prepare, sign, submit

Solana identity, escrow and marketplace endpoints work in three steps:

1. The **API builds** the transaction.
2. The **investor signs** it in their wallet.
3. The **API validates and submits** it.

A prepared transaction is bound to the user, network and purpose, so it cannot be reused for something else. Pending items are held in a pending store (`SOLANA_PENDING_STORE`).

## Keys

Solana needs separately provisioned **admin**, **claim issuer** and **judge** keys, plus optional treasury and NFT wallet addresses. No credentials are included in the repository.

## Fees

The Solana escrow is fee-aware: the platform fee and SPV fee are fixed per escrow and the investment fee is paid on top of each contribution, in the same transaction.

## Known limitation

Solana flows co-sign with keys held by the public service. This cannot be moved to the admin service without a redesign. See [Architecture](architecture.md).

## Case sensitivity

Solana addresses keep their original letter case. EVM addresses are lowercased.
