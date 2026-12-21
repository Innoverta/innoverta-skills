# Planova native file profile and mapping

Checked 2026-11-05 against a genuine empty-study **Save JSON** download from the public [Planova interface](https://www.innoverta.com/planova/), with read-only parser/default-field corroboration. The distributed blank template is a public export with stable synthetic row IDs. No original engine/source file is bundled.

## Envelope and preservation

The current native file has `format: planova-study`, integer `schemaVersion: 1`, an `exportedAt` timestamp and a `data` object. The observed complete blank backup has 116 editable data fields. Calculated `financials` is excluded. The skill's complete-version-1 format checks require those fields and rejects unknown fields instead of discarding them. Native Planova also supports some legacy/partial forms; this skill intentionally does not promise those migrations. Ask for a fresh native export if the supported profile rejects a legacy/future file.

The source website separates draft restoration from calculation validation. Importing a complete file can therefore preserve unfinished assumptions. Passing the format checks means valid supported file shape, not a complete model, verified facts, valid tax assumptions or successful calculation. Never use the template's zeros, rates or other defaults as confirmed user data. Obtain agreement to keep a draft with disclosed defaults, or collect the missing input. Unknowns belong in the separate progress file; do not substitute zero or native null.

## Selected field mapping

| User information | Native field / unit | Notes |
| --- | --- | --- |
| Project identity | `projectName`, `ownerName`, `preparedBy`, `date`, `city`, `country` | Plain text; do not collect identifiers unless needed |
| Business narrative | `businessDesc`, `vision`, `mission`, `products` | Narrative is not calculated output |
| Currency and horizon | `currency`, `projectionYears` | Current UI 1–5 years; do not infer tax law from currency |
| Discount/tax/VAT | `discountRate`, `taxMode` and existing tax fields, `vatEnabled`, `vatRate` | Preserve the user's choices; no statutory rates guessed |
| Standard revenue | `revenueRows`: `id`, `startYear`, `name`, `unit`, `price`, `qtyM`, `customersM`, `growth`; optional `model: standard` | `price` per unit; quantity and customer inputs are monthly; growth percent, not decimal fraction |
| E-commerce revenue | Same row with `model: ecommerce`, optional `refundPct` | Refund allowance is a percent of sales value, not an automatic cost reversal |
| Monthly subscriptions | Revenue row with `model: subscription`, `price`, `customersM`, `newSubscribers`, `churnPct` | Monthly price/start subscribers/additions/churn; do not apply generic annual growth as SaaS churn |
| Salary | `salaryRows`: `jobTitle`, `count`, `monthlyPer`, `growth`, `startYear`, `id` | Monthly per employee; do not put annual salary in `monthlyPer` |
| Direct costs | `directCostRows`: base `monthly`, `growth`, row identity/start year; optional `costBasis`, `unitCost`, `revenueRowId` | Per-unit costs link a revenue row ID; avoid double counting manual and unit costs |
| Other operating costs | Existing marketing/fixed/admin/utility/maintenance row arrays | Follow schema fields; annual admin field is separate from monthly |
| Equipment/furniture | `machineryRows` / `furnitureRows`: `unitCost`, `qty`, `lifeYrs`, `startYear`, row identity/name | Purchases and useful lives, not an independently valued asset balance |
| Setup | `foundingRows`: `amount`, row identity/name/start year | Initial purchase/setup assumptions |
| Funding | `equity`, `loanAmount`, `loanRate`, `loanTermYears`, `gracePeriod` | Enter agreed amounts/rates/years only |
| Cash timing | `creditSalesPct`, `collectionDays`, `supplierCreditPct`, `paymentDays`, `inventoryDays` | Per-row -1 overrides mean inherit; zero can mean immediate settlement |
| Minimum cash reserve | `workingCapital` | Legacy field name now represents reserve target; not an added expense |

Field units come from the verified current guide/source. Do not infer year-specific price controls or startup/continuation modes. Every row ID must be nonempty and unique within its section. Annual-array positions correspond to Years 1–5. Do not map annual/monthly figures without explaining and confirming the conversion. Preserve unchanged input fields, including exit, benefits and tax options, when updating a user's existing backup.

## Export and user-operated round trip

1. Back up any current website study with **Save JSON** before loading another file.
2. Use the selected supported native backup as a base and an updates object for confirmed changes. Run the format checks on the result and create a new file; never overwrite the base or calculate outcomes.
3. Download and load `PROJECT.planova.json` through **Load JSON** in the original website. Review populated fields/defaults and any warnings.
4. Choose **Refresh results** only in the website. Any resulting values are application-calculated, not generated by this skill.
5. After edits, choose **Save JSON** in Planova. Reattach that native backup to Claude if the user wants input review/resume. Existing studies do not synchronize with the conversation automatically.

If the actual interface rejects a file, retain the error and file for review; do not claim import success or bypass warnings. Version/source drift may require a refreshed template and schema rather than a production code change.
