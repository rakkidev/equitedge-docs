# Files and storage

## Uploaded files

Property photos, documents and KYC files are stored through a storage layer that supports **Amazon S3** (`S3_BUCKET`, `AWS_REGION`) and a **local-disk stand-in** for development. Files are saved as `s3/<UploadedFile id>`, and the database keeps an `UploadedFile` record. Older records hold a bare filename in the legacy uploads folder.

| Endpoint | Purpose |
| --- | --- |
| `GET /api/files/:id/download` | Authenticated download. |
| `GET /api/files/:id/public-image` | Public property images. |
| `GET /api/files/local/:token` | Signed link for local development files. |

Documents linked from a property can be restricted to approved hosts (`DOCUMENT_URL_HOSTS`).

## IPFS (Pinata)

Deed metadata for the property NFT is pinned to **IPFS** through Pinata (`PINATA_JWT` or the API key pair, and a gateway URL). The NFT's token URI is an `ipfs://` link.

## Bank data

Bank details are encrypted at the field level with `BANK_DATA_KEY`.

## Brand assets

The `packages/assets` workspace holds shared brand images and a catalogue. `yarn check:images` validates them and runs before dev and build.
