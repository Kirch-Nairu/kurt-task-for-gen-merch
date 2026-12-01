# Kurt — Salryn Product Import

**Goal:** Add the client's products to their existing Salryn installation.

**This is PRODUCTION. Do not reset the database.**

## Before you start

- Download `Salryn-Catalog-Prefill.zip` from the private Drive link sent by the task issuer.
- Open Salryn on the correct client PC. Pause cashier and stock transactions.
- Make a Salryn backup and verify that it can be restored on a separate test instance.
- Get the owner's approval for the selected products, prices, units, internal barcodes and Vatable tax treatment. Get technical approval to perform the production import; do not bypass any release hold.
- Use an authorized Salryn account and PowerShell 7.

## Step 1 — Extract and preview

Save the ZIP in Downloads. Open PowerShell 7 and paste:

```powershell
$ErrorActionPreference = 'Stop'
$zip = "$env:USERPROFILE\Downloads\Salryn-Catalog-Prefill.zip"
if ((Get-FileHash -LiteralPath $zip).Hash -ne '17A910273E7A822B155BE5EFE966EC0C0F121B571B2B01410C4B8FCC0CC10C42') { throw 'Wrong ZIP. Stop.' }
$dest = "$env:LOCALAPPDATA\Salryn-Prefill-$(Get-Date -Format yyyyMMdd-HHmmss)"
Expand-Archive -LiteralPath $zip -DestinationPath $dest
Set-Location "$dest\salryn-prefill"
if ((Get-FileHash .\Prefill-Salryn.ps1).Hash -ne '810625160FC78A99C4481B94DD77F7BD2878F98B6069183E76BD96DE34E1DF42') { throw 'Wrong script. Stop.' }
Unblock-File .\Prefill-Salryn.ps1
.\Prefill-Salryn.ps1 -ApproveReadyCatalog -UseInternalSkuBarcodes
```

Use the unblock command only if permitted by local IT policy. Do not change machine-wide policy.

Log in when prompted. Open the generated `plan-*.csv`.

- **READY:** New product to add.
- **EXISTS:** Already present; skipped.
- **BLOCK:** Stop and report the issue.

The commands assume the owner has approved ALL spreadsheet READY rows and SKU-derived internal barcodes (not manufacturer barcodes). Otherwise, mark only accepted rows `Approved=YES` in products-review.csv and remove `-ApproveReadyCatalog` from all commands. If internal barcodes are not approved, supply actual ApprovedBarcode values and omit `-UseInternalSkuBarcodes`. Re-preview after edits.

The installed version must match `607fcc4b17e2c069d0fd36d0646c554940977e2d`. If it does not match, stop. Do not upgrade the client or bypass the check on your own.

## Step 2 — Import ONE product

Only after the backup, preview and production approvals are confirmed, paste in the same PowerShell window:

```powershell
$backup = Read-Host 'Enter full path of verified .salryn-backup.zip'
.\Prefill-Salryn.ps1 -ApproveReadyCatalog -UseInternalSkuBarcodes -AcceptVatableDefault -VerifiedBackupPath $backup -Apply -Limit 1
```

Follow the CONFIRM and APPLY prompts. This adds a real product.

In Salryn, check the product name, barcode, price, unit, zero stock and PRODUCT_CREATED audit under your actual operator account. Make sure existing sales and stock are unchanged. If anything is wrong, stop.

## Step 3 — Import the remaining products

After the first product passes inspection, rerun the preview and get approval for the remaining batch.

```powershell
.\Prefill-Salryn.ps1 -ApproveReadyCatalog -UseInternalSkuBarcodes -AcceptVatableDefault -VerifiedBackupPath $backup -Apply -Limit 0
```

`-Limit 0` means all eligible new products. Existing matching products are skipped.

## Step 4 — Report back

Send the task issuer privately:

- Product counts: created, existing, blocked.
- Backup verification, generated plan and receipt CSVs.
- Confirmation that audit records and existing sales/stock are correct.
- Any errors, and whether opening stock remains pending.

## Important

**Products only.** All new products start with zero stock. Opening stock, stockroom quantities, acquisition costs, categories, brands, actual SKU fields and reorder levels are not imported. Opening inventory must be confirmed and posted separately before selling the affected items.

**If an error occurs, stop.** Some products may already have been saved. Check the receipt and actual catalog before retrying. Do not use direct SQL, reset the database, delete audit logs, bypass permissions or restore over live data without separate authorization.

**CI:** Both Windows jobs passed on December 1, 2026 (PowerShell synthetic tests and separate actual Fast Add HTTP/SQLite regression). The client's installed host has not yet been tested. CI does not clear the production release hold.

Keep client files, credentials, screenshots and backup data out of this public repository.
