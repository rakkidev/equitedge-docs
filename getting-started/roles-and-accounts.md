# Roles and accounts

## Roles

Every account has a role, stored as its user type.

| Role | User type | Sign-in | Home screen |
| --- | --- | --- | --- |
| Investor or owner | `user` | Wallet or emailed code, or email and password | `/dashboard` |
| Administrator | `admin` | Staff sign-in | `/admin/kyc` |
| Facility manager | `facilityManager` | Staff-style sign-in with a temporary password | `/facility-manager/payouts` |

A regular account can be both an **investor** and a **property owner**. Owners need a membership plan to list properties.

## Account creation

Accounts can be created in three ways:

| Method | How it works |
| --- | --- |
| **Email** | Name, email, mobile and password, with email verification. |
| **Wallet** | Sign a message with your wallet. Profile details can be filled in later. |
| **Emailed code** | Sign in with a one-time code sent by email. Name, mobile and wallet are added later. |

See [Authentication and sessions](../platform/authentication.md).

## What must be complete before investing

A customer must finish their **profile** (name, phone, address) before KYC, investing, trading or listing. They must then pass **KYC**, have an **on-chain identity**, and connect a wallet that holds USDC and a little of the network's own coin for fees.

## Wallets

Each account can link **one EVM wallet** (XDC and Avalanche) and **one Solana wallet**. Solana addresses keep their original letter case.

## Facility managers

Facility managers are created by an administrator, who assigns them to properties and issues a temporary password. They must change the password and register a wallet before running payouts. See [Facility manager guide](../facility-managers/facility-manager-guide.md).
