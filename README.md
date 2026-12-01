# General Merchandise — Production Salryn Catalog Prefill

**Task owner:** Kurt  
**Environment:** LIVE CLIENT PRODUCTION — NOT DEMO / NOT TEST DATA  
**Priority:** Immediate, controlled onboarding  
**Status:** CI-qualified utility; client-host acceptance and production change authorization required before writes.

## Objective

Populate the approved product catalog in the client's existing Salryn installation using the authenticated local application API. Preserve existing sales, payments, inventory movements, audit records, users, configuration and license. Do not reset or replace the database.

This repository contains instructions only. The client-specific ZIP is supplied separately through restricted Google Drive by the task issuer. Do not commit the ZIP, spreadsheets, generated plans/receipts, backups, credentials or client screenshots to this public repository. Request restricted access from the task issuer if needed.

## 1. Preflight — mandatory

- Confirm the correct live client workstation, active store and authorized operator with the owner. Obtain explicit maintenance/change approval from the technical authority, including clearance of any outstanding release hold. Do not install or distribute an unreleased build to make the script run.
- Agree a maintenance window. Suspend all selling, inventory changes and concurrent imports until acceptance. Record existing catalog count, stock/movement totals, and representative existing sales/payment/audit records through supported application reports.
- Create an application backup with Salryn, verify its integrity and recoverability using the supported verification/restore procedure on an isolated non-production instance, and retain a protected copy. Do not copy a running SQLite database or restore over the live database as a routine fix.
- Open the installed Salryn app. The utility expects its existing loopback listener at `127.0.0.1:5299` and the qualified executable ProductVersion containing source SHA `607fcc4b17e2c069d0fd36d0646c554940977e2d`. Preview may report a different version; apply refuses it. If mismatch, stop and report. Never bypass the version or authorization gate.
- Use a named, authorized Salryn account holding `Products.FastAdd`, `Products.View` and `Sales.Create`; no shared credentials or permission edits. Use PowerShell 7 (the CI runner tested pwsh 7), under the organization's approved execution policy.

## 2. Download and verify

Save the restricted Drive package as `Salryn-Catalog-Prefill.zip` in Downloads. The exact ZIP has SHA-256:

```text
17A910273E7A822B155BE5EFE966EC0C0F121B571B2B01410C4B8FCC0CC10C42
```

In PowerShell 7:

```powershell
$ErrorActionPreference = 'Stop'
$zip = Join-Path $env:USERPROFILE 'Downloads\Salryn-Catalog-Prefill.zip'
$expectedZip = '17A910273E7A822B155BE5EFE966EC0C0F121B571B2B01410C4B8FCC0CC10C42'
if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne $expectedZip) {
    throw 'ZIP checksum mismatch. Stop.'
}
$dest = Join-Path $env:LOCALAPPDATA ('Salryn-Prefill-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
Expand-Archive -LiteralPath $zip -DestinationPath $dest
Set-Location (Join-Path $dest 'salryn-prefill')
$expectedScript = '810625160FC78A99C4481B94DD77F7BD2878F98B6069183E76BD96DE34E1DF42'
if ((Get-FileHash -LiteralPath '.\Prefill-Salryn.ps1' -Algorithm SHA256).Hash -ne $expectedScript) {
    throw 'Script checksum mismatch. Stop.'
}
# Only if permitted by local IT policy, after reviewing the verified script:
Unblock-File -LiteralPath '.\Prefill-Salryn.ps1'
```

Do not change machine-wide execution policy. If local policy prevents execution, request approved assistance. The bundled README.txt predates CI; this handover supersedes its test-status statements, not its safety requirements.

## 3. Review the source before preview

The package includes products-review.csv, opening-stock-review.csv and stockroom-review.csv. Treat these as review inputs, not verified balances. Review each selected product with the client. The READY flag is transcription readiness, not authorization. Set Approved=YES only for accepted rows; leave excluded rows unapproved. Prefer actual manufacturer barcodes in ApprovedBarcode. If the owner explicitly approves internal barcode labels, use the existing SKU-derived INT- codes (not manufacturer codes). Confirm selling prices, exact active units, product identity and tax classification. Fast Add defaults to Vatable; do not import items for which that classification is not appropriate.

Recommended preview using individually approved rows:

```powershell
.\Prefill-Salryn.ps1 -UseInternalSkuBarcodes
```

If the client explicitly approves **every** READY row, the alternative preview is:

```powershell
.\Prefill-Salryn.ps1 -ApproveReadyCatalog -UseInternalSkuBarcodes
```

Omit -UseInternalSkuBarcodes when only actual approved barcodes are allowed. Keep the same selection and barcode flags in preview and apply. Enter the named Salryn credentials in the interactive prompt, not in command history. Login/logout audit effects may occur even during preview; no product or stock writes occur.

Inspect the generated plan-*.csv and units-*.csv. READY means proposed creation, EXISTS means exact matching active product (no update), BLOCK means resolve or deselect before any apply. Use ApprovedUnitName for exact active unit mappings. Re-preview after every input change. Do not silently merge duplicate names, prices or codes.

## 4. Apply exactly one real product — only after approval

Only proceed after the version, backup, maintenance, reviewed plan, tax policy and production change approvals are confirmed. The script checks backup file existence/extension/length, not restore validity. Keep a verified backup and preserve evidence outside GitHub.

```powershell
$backup = Read-Host 'Full path of verified .salryn-backup.zip'
.\Prefill-Salryn.ps1 `
    -UseInternalSkuBarcodes `
    -AcceptVatableDefault `
    -VerifiedBackupPath $backup `
    -Apply `
    -Limit 1
```

If using the all-READY approval route, include -ApproveReadyCatalog in both commands in this section and the next. If not using internal barcodes, omit that switch throughout.

Type CONFIRM at the first authorization prompt and APPLY at the final creation prompt only after checking the proposed count. This creates a real product, not a disposable production test record. Confirm the returned product ID, actual displayed name/barcode/unit/price, zero on-hand, and PRODUCT_CREATED audit attributed to the named operator. Verify no unexpected opening-stock movement or change to pre-existing records. If any check fails, stop and escalate.

## 5. Import remaining accepted rows

After the single-row acceptance, re-preview, verify the remaining plan and obtain approval to expand the batch.

```powershell
.\Prefill-Salryn.ps1 `
    -UseInternalSkuBarcodes `
    -AcceptVatableDefault `
    -VerifiedBackupPath $backup `
    -Apply `
    -Limit 0
```

Limit 0 means ALL eligible new products, not zero. The script creates one product per atomic API operation; the entire batch is NOT atomic. Prior successful writes persist if a later call fails. Never blindly retry an uncertain POST. Reconcile the receipt (INTENT, CREATED, STOP_RECONCILE), actual catalog and audit records first, then re-preview only after the discrepancy is resolved. Matching existing products are skipped; conflicts block apply. Do not delete products or audit records to clear errors.

## 6. Opening inventory — separate task

All imported items start with zero stock. The utility does not set real SKU, acquisition cost, category, brand, wholesale/order price, reorder level or spreadsheet notes. An internal barcode derived from SKU is not a stored SKU. Do not claim the client's complete inventory has been onboarded merely because the catalog was created.

Opening stock and stockroom entries are not imported. Confirm item identities, actual quantities, units and conversions, locations, acquisition costs, count date and existing balances with the client. Post only through a separately authorized inventory workflow that records correct stock movements and cost; never add mixed-unit stockroom values to main-store inventory blindly. Do not resume sales of affected stock-tracked products until their opening stock and sellability are reconciled.

## 7. Production stop conditions and closeout

STOP on wrong host/version, missing permissions, checksum failure, unverified backup, release hold, unexpected tax treatment, BLOCK rows, concurrent operations, write uncertainty, audit/readback discrepancy, or changed existing records. Preserve evidence and notify the technical authority. No direct SQL, credential resets, database replacement, forced restore, permission bypass, installer upgrade or script modifications under this task. A rollback of live production is a separately approved recovery operation; it must account for transactions since backup.

Return a restricted execution receipt to the task issuer: timestamp, workstation/store identifier, verified version, operator ID (not password), backup verification result, selected/created/existing/blocked counts, product IDs, audit verification, stock reconciliation status, and before/after checks of existing records. Include plan and receipt CSVs through the approved private channel. Report COMPLETE only for verified scope; distinguish catalog complete from stock pending. Obtain business acceptance before reopening normal operations.

## Qualification record

2026-12-01: GitHub Actions Windows PowerShell script contract job and separate real disposable Fast Add HTTP/SQLite regression job completed successfully. The exact script hash above was validated. The first harness run failed on mock scope; the corrected harness passed without changing the importer. Actual backend log confirmed 200/400/401/403/409 matrix and exactly one product, bucket, movement and audit in its positive stock-in fixture. This is not an end-to-end execution of the importer against a real installed production host; customer data was not used in CI. The production client version and actual backup/restore have not been verified here. CI success does not lift an installer release hold.

**Disposition: CI PASS / PRODUCTION PREFLIGHT REQUIRED / OPENING STOCK NOT AUTHORIZED BY THIS UTILITY.**
