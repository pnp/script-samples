# Report how much SharePoint storage photos use

## Summary

Trimming old versions is the usual first step when SharePoint storage runs low. In libraries with construction site photos, damage reports or inspection records it often does not help much, because photos are rarely edited. There, the current files are the problem.

This script shows where that is the case. It checks all sites of the tenant or only the sites you choose. For every document library with photos, it reports how many photos there are, how much storage they use, and roughly how much you would save if larger photos were replaced by smaller previews and the originals were kept in cheaper storage.

The script is read only. It reads file names and sizes, not the photos themselves, and does not change any file, version or setting.

![Console output with four example libraries, sorted by estimated saving](assets/preview.png)

### Prerequisites

- [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell) and [PnP PowerShell](https://pnp.github.io/powershell/)
- An Entra ID app registration for PnP PowerShell. If you do not have one, see `Register-PnPEntraIDAppForInteractiveLogin`.

| You want to check | Sign-in | Permissions |
|-------------------|---------|-------------|
| Selected sites | Interactive | Read access to these sites |
| All sites | App-only with a certificate | SharePoint application permission `Sites.FullControl.All`, which SharePoint requires for listing all sites |

With interactive sign-in, `-TenantAdminUrl` needs the SharePoint Administrator role. That role alone does not give access to the content of every site, so sites without access are listed as warnings and are missing from the report. Protect the certificate: the application permission covers more than this read-only script uses.

### How to use

Save the script as `Get-PhotoStorageReport.ps1`. Run it for all sites of the tenant:

```powershell
# App-only with a certificate, only sites that use at least 10 GB
./Get-PhotoStorageReport.ps1 -TenantAdminUrl "https://contoso-admin.sharepoint.com" -ClientId "00000000-0000-0000-0000-000000000000" `
    -Tenant "contoso.onmicrosoft.com" -CertificatePath "./pnp.pfx" -CertificatePassword (Read-Host "Password" -AsSecureString) -MinimumSiteGB 10
```

Or for selected sites, with interactive sign-in:

```powershell
./Get-PhotoStorageReport.ps1 -SiteUrl "https://contoso.sharepoint.com/sites/construction" -ClientId "00000000-0000-0000-0000-000000000000"

# Several sites from a text file, with your own storage price per GB and month
./Get-PhotoStorageReport.ps1 -SiteUrl (Get-Content ./sites.txt) -ClientId "00000000-0000-0000-0000-000000000000" -PricePerGBMonth 0.20
```

### How to read the result

| Column | Meaning |
|--------|---------|
| `PhotosGB` | Size of the current photo files |
| `TotalStorageGB` | What SharePoint counts for these photos, including older versions and metadata |
| `PhotosAbovePreview` | Photos larger than the assumed preview size |
| `EstimatedSavingGB` | Saving if each of these photos is replaced by a preview of `PreviewSizeKB` (default 450 KB) |
| `EstimatedSavingPct` | Estimated saving in relation to `TotalStorageGB` |

- **`TotalStorageGB` is much larger than `PhotosGB`:** older versions use the space. Start with trimming versions.
- **Both values are close and `EstimatedSavingGB` is high:** the photos themselves use the space.
- `TotalStorageGB` can be higher than `PhotosGB` even without older versions. In our test, SharePoint counted roughly 0.4 to 0.9 MB more per photo.
- The saving is an estimate for the current files only. Replacing a file can create a new version that keeps the original in SharePoint, and retention policies can keep content as well. Check both before you replace photos.

OneDrive is only included with `-IncludeOneDrive`. Subsites are not included; pass their URLs with `-SiteUrl`. In large tenants, use `-MinimumSiteGB`, because the script reads every item in the document libraries. Sites and libraries that cannot be read are listed as warnings and are missing from the report.

# [PnP PowerShell](#tab/pnpps)

```powershell
<#
.SYNOPSIS
    Reports how much SharePoint storage photos use, per document library.
.DESCRIPTION
    Read-only. Reads file names and sizes from all sites of the tenant or from the given sites, not the photos themselves.
    The saving is an estimate: it assumes that every larger photo is replaced by a preview of PreviewSizeKB.
.EXAMPLE
    ./Get-PhotoStorageReport.ps1 -TenantAdminUrl "https://contoso-admin.sharepoint.com" -ClientId "<your app's client ID>" -Tenant "contoso.onmicrosoft.com" -Thumbprint "<certificate thumbprint>"
.EXAMPLE
    ./Get-PhotoStorageReport.ps1 -SiteUrl "https://contoso.sharepoint.com/sites/construction" -ClientId "<your app's client ID>"
#>
[CmdletBinding(DefaultParameterSetName = "AllSites")]
param(
    # All sites: URL of the SharePoint admin center
    [Parameter(Mandatory, ParameterSetName = "AllSites")] [string] $TenantAdminUrl,
    # All sites: skip sites that use less storage than this
    [Parameter(ParameterSetName = "AllSites")] [ValidateRange(0, 1048576)] [double] $MinimumSiteGB = 0,
    [Parameter(ParameterSetName = "AllSites")] [switch] $IncludeOneDrive,
    # Only these sites
    [Parameter(Mandatory, ParameterSetName = "Sites")] [string[]] $SiteUrl,
    # Client ID of your own Entra ID app registration for PnP PowerShell
    [Parameter(Mandatory)] [string] $ClientId,
    # App-only sign-in with a certificate. Without a certificate, the script signs you in interactively.
    [string] $Tenant,
    [string] $Thumbprint,
    [string] $CertificatePath,
    [securestring] $CertificatePassword,
    [string[]] $Extension = @("jpg", "jpeg", "png", "heic", "heif", "tif", "tiff"),
    # Expected size of a preview. In our test, 21 JPEG previews with a 1,600 pixel edge had 270 to 680 KB.
    [ValidateRange(1, 102400)] [int] $PreviewSizeKB = 450,
    # Your price for additional SharePoint storage per GB and month. 0 leaves the cost empty.
    [ValidateRange(0, 1000)] [double] $PricePerGBMonth = 0,
    [string] $OutputPath = "./photo-storage-report.csv"
)

$ErrorActionPreference = "Stop"
$previewBytes = $PreviewSizeKB * 1KB
$extensions = $Extension | ForEach-Object { $_.TrimStart(".").ToLowerInvariant() }
$systemFolders = "SiteAssets", "Style Library", "FormServerTemplates"
$libraryTemplates = 101, 109, 851    # document, picture and asset libraries

$signIn = @{ ClientId = $ClientId }
if ($Thumbprint -or $CertificatePath) {
    if (-not $Tenant) { throw "Sign-in with a certificate also needs -Tenant." }
    $signIn.Tenant = $Tenant
    if ($Thumbprint) { $signIn.Thumbprint = $Thumbprint }
    else {
        $signIn.CertificatePath = $CertificatePath
        if ($CertificatePassword) { $signIn.CertificatePassword = $CertificatePassword }
    }
}
else { $signIn.Interactive = $true }

if ($PSCmdlet.ParameterSetName -eq "AllSites") {
    $admin = Connect-PnPOnline -Url $TenantAdminUrl @signIn -ReturnConnection
    $tenantSites = @(Get-PnPTenantSite -IncludeOneDriveSites:$IncludeOneDrive -Connection $admin |
            Where-Object {
                # Skip redirects and leftovers that never answer, such as the old public website (EHS#0)
                $_.Url -like "https://*" -and $_.Template -notmatch "^(RedirectSite#|EHS#0)" -and $_.LockState -ne "NoAccess"
            })
    # StorageUsageCurrent is in MB. Largest sites first, so that the most important results come early.
    $SiteUrl = @($tenantSites | Where-Object { $_.StorageUsageCurrent -ge $MinimumSiteGB * 1024 } |
            Sort-Object StorageUsageCurrent -Descending | ForEach-Object Url)
    Write-Host "Checking $($SiteUrl.Count) of $($tenantSites.Count) sites."
}
if (Test-Path $OutputPath) { throw "$OutputPath already exists. Choose another -OutputPath or move the file." }

$report = [System.Collections.Generic.List[object]]::new()
$problems = [System.Collections.Generic.List[string]]::new()
[long] $allPhotos = 0; [long] $allPhotoBytes = 0; [long] $allSavingBytes = 0

$siteNumber = 0
foreach ($url in $SiteUrl) {
    $siteNumber++
    try {
        $connection = Connect-PnPOnline -Url $url @signIn -ReturnConnection
        $libraries = Get-PnPList -Connection $connection | Where-Object {
            -not $_.Hidden -and $_.BaseTemplate -in $libraryTemplates -and
            ($_.RootFolder.ServerRelativeUrl -split "/")[-1] -notin $systemFolders
        }
    }
    catch {
        $problems.Add("$url - $($_.Exception.Message)")
        continue
    }

    foreach ($library in $libraries) {
        Write-Progress -Activity "Site $siteNumber of $($SiteUrl.Count): $url" -Status "$($library.Title) ($($library.ItemCount) items)" -PercentComplete (100 * ($siteNumber - 1) / $SiteUrl.Count)
        $files = 0; $photos = 0; $larger = 0
        [long] $photoBytes = 0; [long] $storageBytes = 0; [long] $savingBytes = 0

        try {
            # Paging without a filter also works in libraries above the list view threshold
            Get-PnPListItem -List $library -PageSize 2000 -Connection $connection `
                -Fields "FileLeafRef", "FSObjType", "File_x0020_Size", "SMTotalSize" | ForEach-Object {
                if ([string]$_["FSObjType"] -ne "0") { return }    # skip folders
                $files++

                $type = [System.IO.Path]::GetExtension([string]$_["FileLeafRef"]).TrimStart(".").ToLowerInvariant()
                if ($type -notin $extensions) { return }

                [long] $size = $_["File_x0020_Size"]
                # SMTotalSize covers the current file, older versions and metadata. CSOM returns the bytes as LookupId.
                $total = $_["SMTotalSize"]
                if ($total -is [Microsoft.SharePoint.Client.FieldLookupValue]) { $total = $total.LookupId }

                $photos++
                $photoBytes += $size
                $storageBytes += [Math]::Max($size, [long]$total)
                if ($size -gt $previewBytes) {
                    $larger++
                    $savingBytes += $size - $previewBytes
                }
            }
        }
        catch {
            $problems.Add("$url - $($library.Title) - $($_.Exception.Message)")
            continue    # no row, so that a partly read library is never reported as complete
        }

        if ($photos -eq 0) { continue }
        $allPhotos += $photos; $allPhotoBytes += $photoBytes; $allSavingBytes += $savingBytes
        $row = [PSCustomObject]@{
            Site                 = $url
            Library              = $library.Title
            Files                = $files
            Photos               = $photos
            PhotosGB             = [Math]::Round($photoBytes / 1GB, 3)
            AveragePhotoMB       = [Math]::Round($photoBytes / $photos / 1MB, 2)
            PhotosAbovePreview   = $larger
            TotalStorageGB       = [Math]::Round($storageBytes / 1GB, 3)
            EstimatedSavingGB    = [Math]::Round($savingBytes / 1GB, 3)
            EstimatedSavingPct   = if ($storageBytes) { [Math]::Round(100 * $savingBytes / $storageBytes) } else { 0 }
            EstimatedSavingMonth = if ($PricePerGBMonth) { [Math]::Round($savingBytes / 1GB * $PricePerGBMonth, 2) } else { $null }
        }
        $report.Add($row)
        # Write each library at once, so that results are kept if a long run stops
        $row | Export-Csv -Path $OutputPath -NoTypeInformation -Encoding utf8BOM -Append
    }
}
Write-Progress -Activity "Done" -Completed

$sorted = @($report | Sort-Object EstimatedSavingGB -Descending)
if ($sorted.Count) {
    $sorted | Export-Csv -Path $OutputPath -NoTypeInformation -Encoding utf8BOM
    Write-Host ("{0:N0} photos use {1:N2} GB. Smaller previews would save about {2:N2} GB." -f $allPhotos, ($allPhotoBytes / 1GB), ($allSavingBytes / 1GB)) -ForegroundColor Green
    Write-Host "Report: $OutputPath"
}
else {
    Write-Host "No photos found."
}

if ($problems.Count) {
    Write-Warning "$($problems.Count) site(s) or library(ies) could not be read and are missing from the report:"
    $problems | ForEach-Object { Write-Warning $_ }
}

$sorted
```
[!INCLUDE [More about PnP PowerShell](../../site/docs/includes/MORE-PNPPS.md)]
***

## Further reading

- [SharePoint: deleting old versions automatically to free up storage](https://www.smarterbusiness.at/en/blog/sharepoint-delete-old-versions-automatically-free-up-storage), for libraries where versions use the space

## Contributors

| Author(s) |
|-----------|
| Florian Grasel |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-report-photo-storage-savings" alt="" width="1" height="1" aria-hidden="true" />
