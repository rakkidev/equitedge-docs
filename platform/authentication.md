# Authentication and sessions

## Customers

| Method | How it works |
| --- | --- |
| **Wallet** | The app asks for a nonce, the user signs a sign-in message with their wallet, and the API verifies it. Profile details can be added later. |
| **Emailed code** | A one-time code is emailed and verified. No password is needed. |
| **Email and password** | Passwords are hashed with bcrypt. Sign-in also uses an emailed code. |

Accounts have a sign-in method (`email`, `wallet` or `emailCode`). Wallet ownership does not by itself prove a verified contact email, so some actions require a verified email.

Requests carry a signed token (JWT, HS256). The API accepts both the raw token and the `Bearer <token>` form.

## Staff

Administrators and facility managers sign in with their own credentials. Staff tokens end through a **token-version bump** on logout or password reset, so a token from before no longer matches. Admin sign-in uses a one-time code.

Facility managers get a temporary password from an administrator, and must change it and register a wallet with emailed codes.

## Gates on customer actions

| Middleware | Requires |
| --- | --- |
| Verified email | A verified contact email. |
| Complete profile | Name, phone and address, before KYC, investing, trading or listing. |
| Optional auth | Public pages that behave differently when signed in. |

## Protection of sign-in

* Rate limits apply across the API, with tighter limits on registration and sign-in. Defaults: `GENERAL_RATE_LIMIT=500`, `REGISTER_RATE_LIMIT=10`.
* Sign-in throttling guards against brute-forcing passwords and one-time codes.
* Password hashing runs through a bounded queue (`BCRYPT_CONCURRENCY`, `BCRYPT_MAX_QUEUE`).
* Cloudflare Turnstile protects the public contact form when `TURNSTILE_SECRET_KEY` is set.
