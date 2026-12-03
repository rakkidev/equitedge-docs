# Architecture

EquitEdge is a **monorepo** (Yarn workspaces, Node 24+). One backend code base serves two deployments, and several front ends share a UI package.

## Components

| Workspace | Role |
| --- | --- |
| `apps/app` | The customer app (React, Vite, TypeScript). Marketplace, investor and owner tools, facility-manager and admin screens. |
| `apps/admin` | The standalone admin app. |
| `apps/api` | The backend (Node, Express). Run as the public API or the admin API. |
| `apps/site` | The marketing site with a small Express server for the launch list and security headers. |
| `apps/demo` | An interactive product demo with a guided tour. |
| `packages/ui` | Shared UI components, styles and number formatting. |
| `packages/assets` | Shared brand assets and image catalogue. |
| `packages/trex-sdk` | Solana T-REX program definitions and scripts. |
| `tests/` | Unit, integration and API tests. |
| `migrations/` | Database migrations (migrate-mongo). |

## Two API deployments

One code base, chosen by `API_ROLE`.

| Service | `API_ROLE` | Reached by |
| --- | --- | --- |
| **Public API** | `public` | Investors, owners, facility managers (internet) |
| **Admin API** | `admin` | The admin app only (VPN or IP allowlist) |

* The public API answers **404** for every administrative route, and a test fails if a new admin route is not covered.
* Outside local development, `API_ROLE` must be set. `all` is for local development only.
* The admin API listens on its own port (default 4805) and should have its own domain.

## Key isolation

The **public API holds no EVM signing key**. When it needs a transaction signed, it asks the admin service. In production the public service refuses to start if it holds any EVM signing key.

Wrapped operations: ensure investor identity, ensure wallet management key, issue KYC claim, register on property, mint fraction, auto-provision escrow and auto-mint property NFT.

The admin service accepts a signing request only when:

1. It carries a valid HMAC-SHA256 of the exact request bytes, using `INTERNAL_SIGNER_SECRET` (32+ characters).
2. The timestamp is within 60 seconds and the nonce has not been used before (stored in MongoDB, so it holds across instances).
3. The operation is on the allowlist.
4. The database agrees: the wallet belongs to an account with approved KYC, the identity belongs to that wallet, the property exists, and a mint needs a confirmed, not-yet-minted purchase no larger than the amount.

Holding the secret alone does not let anyone mint tokens nobody paid for. If the admin service is down, buying still records the payment and the mint can be retried.

{% hint style="warning" %}
**Known gap: Solana.** Solana flows co-sign with Solana keys held by the public service. They cannot be moved without a redesign, so Solana should not be enabled in production until that is addressed, or the risk should be accepted knowingly.
{% endhint %}

## Request flow

```
Browser ── x-chain-id ──► Public API ──► MongoDB (state)
                              │
                              ├── reads ──► blockchain RPC
                              └── signing ─► Admin API ──► blockchain (keys live here)
```

The browser sends the user's active network in the `x-chain-id` header. Code that already knows a record's network uses the stored network, which always wins over the request.

## Data stores

| Store | Used for |
| --- | --- |
| **MongoDB** | Users, properties, purchases, listings, proposals, payouts, fees, locks and more. |
| **PostgreSQL (optional)** | A repository layer for accounts and the public property catalogue, selected by configuration. |
| **S3 or local disk** | Uploaded files. |
| **IPFS (Pinata)** | Pinned deed metadata for the property NFT. |
