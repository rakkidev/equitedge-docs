# Tokens and certificates

## Your token

Each property has its own ERC-3643 token. **One token equals one share.** Tokens are minted to your wallet after funding completes, and you can see the balance in your wallet and on the Holdings screen.

Because the token is permissioned:

* Only wallets with a verified identity can hold it.
* Every transfer is checked on-chain.
* A property's token can be paused. An administrator can unpause it if needed.

## Certificates

| Certificate | When you get it | What it shows |
| --- | --- | --- |
| **Acknowledgement certificate** | Right after your contribution | Your name, wallet address, property details and the contribution transaction hash. Downloadable as a PDF. |
| **Investment token certificate** | After tokens are minted | The number of tokens allotted, the minting transaction hash with a QR code, the property and investment details. |

You can find them under **Buyers > Digital certificate** and download them at any time.

## Property deed NFT

Separately from your tokens, each property can have a **deed NFT**. It points to deed metadata pinned to IPFS and is minted to one fixed platform wallet, whoever owns the property. Its status is one of `not_minted`, `pending`, `minted` or `failed`.

## Checking on-chain

Contract addresses, holdings and transactions can be inspected on the network's block explorer. Property pages show the network they are on.

## If tokens were not minted

If a contribution could not be minted, for example because identity verification was missing, you are notified with the reason and what to do. An administrator can retry the mint.
