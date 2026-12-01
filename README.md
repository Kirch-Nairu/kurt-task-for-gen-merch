# Kurt — Salryn General Merchandise import

**PRODUCTION — HOLD ALL IMPORT WRITES.**

The previous ZIP was qualified against the School Supplies kernel, not the exact installed General Merchandise edition. Do not use its Apply commands or change its version guard. The data CSVs are retained for review.

## Step 1 — Identify the actual installed application

Run in Windows PowerShell (read-only):

```powershell
$root = 'C:\Program Files\Kirjane Information Technology Services'
Get-ChildItem -LiteralPath $root -Recurse -File -Filter 'Salryn*.exe' |
    Select-Object FullName,@{n='Version';e={$_.VersionInfo.ProductVersion}}
Get-Process -Name 'Salryn*' -ErrorAction SilentlyContinue |
    Select-Object Id,ProcessName,Path
Get-NetTCPConnection -LocalPort 5299 -State Listen -ErrorAction SilentlyContinue |
    Select-Object LocalAddress,LocalPort,OwningProcess
````

Send the output privately to the task issuer. Do not upload client files, backups or credentials here.

## Step 2 — Production clearance required

The GM-branded source installer declares `Salryn General Merchandise` under the publisher folder, starts the API via the desktop executable and targets loopback port 5299. The installed executable version and edition-specific import qualification must be verified before any writes. No manual backend startup, database resets, upgrades, direct SQL, or version-check bypass. The existing client data is production.

The earlier instructions are superseded. Opening-stock reconciliation remains separate.
