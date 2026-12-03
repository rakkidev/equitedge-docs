# Testing

| Command | Runs |
| --- | --- |
| `yarn test` | Everything below. |
| `yarn test:ui` | Shared UI package. |
| `yarn test:app` | Customer app (type-checks the tests, then Vitest). |
| `yarn test:api` | Backend tests (Node's test runner). |
| `yarn test:admin` | Admin app. |
| `yarn test:site` | Marketing site. |
| `yarn test:demo` | Product demo. |
| `yarn test:scripts` | Repository scripts. |
| `yarn test:integration` | Integration tests. |
| `yarn typecheck` | Type checks for every workspace. |

## What the tests cover

* **API:** the admin-only routes answer 404 on the public API, sign-in throttling, the internal signer, fee maths, share pricing, the funding finalizer, ledger reconciliation, file service, and the attack surface.
* **App and admin:** components and flows with Testing Library.
* **Signing tests** use synthetic keys and locally constructed transactions. They do not send transactions to public chains.
* **API tests** use disposable databases.

## Before you merge

```bash
yarn typecheck && yarn test && yarn build
```
