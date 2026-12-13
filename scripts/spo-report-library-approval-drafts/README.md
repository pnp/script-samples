# Report content approval and draft versions in document libraries

## Summary

Before you roll out AI search or Microsoft 365 Copilot on SharePoint content, it helps to know which document libraries hold files whose latest version is not approved or not published. This script gives you that picture for one site or a list of sites.

For every visible document library the script reports:

- Versioning settings: versioning on or off, major and minor (draft) versions, version limits
- Whether content approval is required (`EnableModeration`)
- Draft item security (`DraftVersionVisibility`: Reader, Author or Approver)
- Number of files, and how many of them have a minor (draft) version as their latest version
- For libraries with content approval: how many files are Approved, Pending, Rejected, Draft or Scheduled

The result is written to a CSV file, and a short summary is shown in the console.

The script is read only. It does not change any setting, file or version.

### Prerequisites

- [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell)
- [PnP PowerShell](https://pnp.github.io/powershell/)
- An Entra ID app registration for PnP PowerShell interactive login. If you do not have one, see `Register-PnPEntraIDAppForInteractiveLogin`.
- Run the script with an account that can see draft versions in the libraries, for example a site owner or a user with the Approve Items permission. Draft and pending files are hidden from users who are not allowed to see drafts, so with a reader account the counts can be lower than the real numbers.

### How to use

```powershell
.\Get-LibraryApprovalReport.ps1 -SiteUrls "https://contoso.sharepoint.com/sites/Quality","https://contoso.sharepoint.com/sites/Projects" -ClientId "00000000-0000-0000-0000-000000000000"
```

### How to read the result

- `LatestIsMinor` greater than 0: the latest version of these files is a minor version, so it is not published as a major version yet. In a library with content approval this also counts files that wait for approval or were rejected: a file sent for approval keeps its minor version number (for example 0.1) until it is approved, and a rejected first version stays 0.1. Do not add `LatestIsMinor` to the `Draft`, `Pending` and `Rejected` columns, they overlap.
- `Pending` greater than 0: these files wait for an approver.
- `Rejected` greater than 0: the latest version of these files was rejected.
- `EnableModeration` False and `EnableMinorVersions` False: every saved version is the current version, so there is no separate approved state to rely on.

# [PnP PowerShell](#tab/pnpps)

```powershell
<#
.SYNOPSIS
    Read-only report of versioning, content approval and draft status for every
    document library in one or more SharePoint sites.
#>
[CmdletBinding()]
param (
    [Parameter(Mandatory = $true, HelpMessage = "One or more site URLs, e.g. https://contoso.sharepoint.com/sites/Quality")]
    [string[]]$SiteUrls,

    [Parameter(Mandatory = $true, HelpMessage = "Client ID of your Entra ID app registration for PnP PowerShell")]
    [string]$ClientId,

    [Parameter(Mandatory = $false)]
    [string]$OutputPath = (Join-Path (Get-Location) ("library-approval-report-{0}.csv" -f (Get-Date -Format "yyyyMMdd-HHmm")))
)

# _ModerationStatus values: 0 Approved, 1 Denied (Rejected), 2 Pending, 3 Draft, 4 Scheduled
$report = @()

foreach ($siteUrl in $SiteUrls) {
    Write-Host "Connecting to $siteUrl" -ForegroundColor Cyan
    Connect-PnPOnline -Url $siteUrl -ClientId $ClientId -Interactive

    # Load the extra properties per library: loading them for all lists at once can fail with
    # "Access denied" on system lists the account cannot read in full.
    $libraries = Get-PnPList | Where-Object { $_.BaseTemplate -eq 101 -and $_.Hidden -eq $false }

    foreach ($listInfo in $libraries) {
        $library = Get-PnPList -Identity $listInfo.Id -Includes EnableVersioning, EnableMinorVersions, EnableModeration, DraftVersionVisibility, MajorVersionLimit, MajorWithMinorVersionsLimit, RootFolder
        Write-Host "  Reading $($library.Title)" -ForegroundColor Yellow

        $files = 0; $latestIsMinor = 0
        $approved = 0; $rejected = 0; $pending = 0; $draft = 0; $scheduled = 0

        $items = Get-PnPListItem -List $library -PageSize 2000 -Fields "FSObjType", "_UIVersionString", "_ModerationStatus"

        foreach ($item in $items) {
            # Skip folders, count files only
            if ($item.FieldValues["FSObjType"] -ne 0) { continue }
            $files++

            $version = [string]$item.FieldValues["_UIVersionString"]
            if ($version -and -not $version.EndsWith(".0")) { $latestIsMinor++ }

            if ($library.EnableModeration) {
                switch ([int]$item.FieldValues["_ModerationStatus"]) {
                    0 { $approved++ }
                    1 { $rejected++ }
                    2 { $pending++ }
                    3 { $draft++ }
                    4 { $scheduled++ }
                }
            }
        }

        $report += [PSCustomObject]@{
            SiteUrl                     = $siteUrl
            Library                     = $library.Title
            LibraryUrl                  = $library.RootFolder.ServerRelativeUrl
            EnableVersioning            = $library.EnableVersioning
            EnableMinorVersions         = $library.EnableMinorVersions
            MajorVersionLimit           = $library.MajorVersionLimit
            MajorWithMinorVersionsLimit = $library.MajorWithMinorVersionsLimit
            EnableModeration            = $library.EnableModeration
            DraftVersionVisibility      = $library.DraftVersionVisibility
            Files                       = $files
            LatestIsMinor               = $latestIsMinor
            Approved                    = if ($library.EnableModeration) { $approved } else { "" }
            Pending                     = if ($library.EnableModeration) { $pending } else { "" }
            Rejected                    = if ($library.EnableModeration) { $rejected } else { "" }
            Draft                       = if ($library.EnableModeration) { $draft } else { "" }
            Scheduled                   = if ($library.EnableModeration) { $scheduled } else { "" }
        }
    }
}

$report | Export-Csv -Path $OutputPath -Encoding utf8

# Short summary in the console
$report | Format-Table Library, EnableModeration, EnableMinorVersions, DraftVersionVisibility, Files, LatestIsMinor, Approved, Pending, Rejected -AutoSize

$withApproval = @($report | Where-Object { $_.EnableModeration })
$notApproved  = ($withApproval | Measure-Object -Property Pending -Sum).Sum + ($withApproval | Measure-Object -Property Rejected -Sum).Sum + ($withApproval | Measure-Object -Property Draft -Sum).Sum
Write-Host ("Libraries: {0}, with content approval: {1}" -f $report.Count, $withApproval.Count) -ForegroundColor Green
Write-Host ("Files: {0}, latest version is minor (draft, pending or rejected): {1}" -f ($report | Measure-Object -Property Files -Sum).Sum, ($report | Measure-Object -Property LatestIsMinor -Sum).Sum) -ForegroundColor Green
Write-Host ("Files not approved in libraries with content approval (pending, rejected or draft): {0}" -f $notApproved) -ForegroundColor Green
Write-Host "Report saved to $OutputPath" -ForegroundColor Green
```

[!INCLUDE [More about PnP PowerShell](../../site/docs/includes/MORE-PNPPS.md)]

***

## Source Credit

Sample first appeared on [https://ksj.lv/en/sharepoint-tools/library-content-approval-report/](https://ksj.lv/en/sharepoint-tools/library-content-approval-report/)

## Contributors

| Author(s) |
|-----------|
| [Kaspars Jurjans](https://github.com/jurjans) |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-report-library-approval-drafts" aria-hidden="true" />
