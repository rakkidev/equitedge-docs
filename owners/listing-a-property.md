# Listing a property

## Before you start

* An active membership plan with available image and video allowance. See [Membership plans](membership-plans.md).
* A complete profile.
* Details of the property, its rent and its manager.

## The listing workflow

| Step | Owner action | Status afterwards |
| --- | --- | --- |
| **1. Create** | Add the property details, location, photos, video and documents. | `Draft` |
| **2. Submit** | Send for verification. | `Pending` |
| **3. Review** | An administrator verifies, returns or rejects. | `Return for Clarification` or `Rejected` |
| **4. Financial details** | After a fresh submission is verified, complete the financial and rental steps and send it back. | Back to review |
| **5. Approval** | An administrator approves and sets the **approved value**. | `Approved` |
| **6. Confirm value** | Confirm the approved value and the share split, or reject the value with a reason. | Value confirmed |
| **7. Publish** | Publish the property to the marketplace. | Listing: `Published` |

A property cannot be published unless it is `Approved` **and** the owner has confirmed the value and split. Publishing is not itself an approval.

## What you provide

| Area | Examples |
| --- | --- |
| **Property** | Name, category, type, address, map location, size, rooms, floors, age, renovations, features, neighbourhood, description and why invest. |
| **Media** | Images, a video link and documents. The hosts allowed for document links can be restricted by configuration (`DOCUMENT_URL_HOSTS`). |
| **Financials** | Declared value, number of shares, owner-retained shares, price per share, investment period, funding window, dividend frequency, payment mode, annual appreciation. |
| **Rental** | Rent type, status, start date, rent per month, maintenance cost. |
| **Manager** | Name, email, mobile, address, experience. |

## Returned or rejected properties

If a property is returned, the owner edits it and sends it for verification again. Once a property is approved, its key fields are locked until an administrator returns it.

If the owner **rejects the approved value**, they must give a reason. The property returns to draft, and the administrator sees the rejected value and the reason.

## Deleting drafts

Owners can delete their own drafts.
