# Fee configuration

The **Fees** screen sets the platform-wide fees. All values are stored in basis points (1 bp = 0.01%). A fee is 0 (off) or between 0.01% and 10%.

## The three fees

| Fee | Who pays | When | Default |
| --- | --- | --- | --- |
| **Platform fee** | Owner | Taken from the raise at release | 2% |
| **Default SPV fee** | Owner | Taken from the raise at release, for countries without their own fee | 2% |
| **Investment fee** | Investor | On top of every contribution | 0% (off until turned on) |

## SPV fee by country

Add a country and a fee to give it its own rate. A property uses the fee for the country in its address, falling back to the SPV's registered country, and then to the default. Remove a country to return it to the default.

## When a change applies

| Fee | Applies to |
| --- | --- |
| Platform fee and SPV fee | **Escrows created afterwards.** The value is copied onto each escrow at creation. |
| Investment fee | **Every escrow at once.** The contracts read it live. |

## Saving

* **Save fees** is enabled only when something changed.
* A preview shows the effect on a $100,000 raise, and what an investor pays on $1,000.
* After saving, the page shows whether the contracts on the current network match. If not, it shows the error and a **Retry** button that pushes the fees to the contracts again.

## Rent distribution fee

The 1% fee on rent distributions is separate and is set in code. See [Rental income](../investors/rental-income.md).
