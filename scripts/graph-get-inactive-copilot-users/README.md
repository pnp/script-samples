# Find Microsoft 365 Copilot licenses nobody is using

## Summary

Microsoft 365 Copilot licenses are often assigned and then forgotten. This script finds the users who hold one but have not used Copilot in a set number of days, so you can follow up with them or free the seat for someone else.

It joins two Microsoft Graph sources: the users assigned any SKU that contains the `M365_COPILOT_APPS` service plan, and the Microsoft 365 Copilot usage user detail report. Matching on the service plan rather than on a SKU ID also catches bundles that include Copilot. Each user gets a status and a suggested action. The results go to two CSV files, one with every licensed user and one with only the flagged users, and a summary is drawn in the console.

![Example Screenshot](assets/preview.png)

The script is read-only. It never removes a license.

## Prerequisites

- The `Microsoft.Graph.Authentication` module: `Install-Module Microsoft.Graph.Authentication -Scope CurrentUser`
- These Microsoft Graph permissions, delegated or application: `Reports.Read.All`, `User.Read.All`, `Organization.Read.All` and `GroupMember.Read.All`
- For interactive use, a Microsoft Entra role that can read usage reports, such as Reports Reader
- User names must be visible in usage reports. If they are concealed, the script stops and says where the setting is. The setting affects every usage report in the tenant, so check with whoever owns privacy before changing it.

Save the script as `Get-InactiveM365CopilotUsers.ps1` and run it:

```powershell
# Flag anyone who has not used Copilot in the last 45 days
.\Get-InactiveM365CopilotUsers.ps1 -InactiveDays 45

# Leave some people out, and do not flag licenses changed in the last 14 days
.\Get-InactiveM365CopilotUsers.ps1 -GraceDays 14 -ExcludeUpn 'megan@contoso.com', 'alex@contoso.com'
```

# [Microsoft Graph PowerShell](#tab/graphps)

```powershell

<#
.SYNOPSIS
    Reports users who hold a Microsoft 365 Copilot license but have not used Copilot in X days.

.DESCRIPTION
    Joins two Microsoft Graph sources:
      1. Users assigned any SKU that contains a Copilot service plan (who holds a license)
      2. The Microsoft 365 Copilot usage user detail report (who uses it)

    Read-only. It never removes a license.

    Output, in -OutputFolder:
      CopilotUsage_All_<timestamp>.csv       every licensed user, with status
      CopilotUsage_Inactive_<timestamp>.csv  users to act on or review

    Status values:
      Active          used Copilot within the threshold
      Inactive        last use is older than the threshold
      NoActivity      in the usage report, with no activity date
      NotInReport     licensed, but missing from the usage report; check by hand
      GracePeriod     not active, but the license was assigned or changed recently

.PARAMETER InactiveDays
    Days without Copilot activity before a user counts as inactive. 1-180, default 30.

.PARAMETER GraceDays
    Users whose license state changed within this many days are not flagged. Default 30.

.PARAMETER CopilotServicePlan
    Service plan name(s) that identify a Copilot SKU. Matching on the plan rather than
    on a SKU ID also catches bundles that include Copilot.

.PARAMETER ExcludeUpn
    UPNs to leave out, for example VIPs or people on long leave.

.EXAMPLE
    .\Get-InactiveM365CopilotUsers.ps1 -InactiveDays 45

.EXAMPLE
    .\Get-InactiveM365CopilotUsers.ps1 -InactiveDays 60 -TenantId <id> -ClientId <id> -CertificateThumbprint <thumbprint>

.NOTES
    Module: Microsoft.Graph.Authentication
    Scopes: Reports.Read.All, User.Read.All, Organization.Read.All, GroupMember.Read.All
    Interactive use also needs an Entra role that can read usage reports, such as Reports Reader.
#>
[CmdletBinding(DefaultParameterSetName = 'Interactive')]
param(
    [ValidateRange(1, 180)]
    [int]$InactiveDays = 30,

    [ValidateRange(0, 365)]
    [int]$GraceDays = 30,

    [string[]]$CopilotServicePlan = @('M365_COPILOT_APPS'),

    [string[]]$ExcludeUpn = @(),

    [string]$OutputFolder = (Get-Location).Path,

    [switch]$PassThru,

    [Parameter(ParameterSetName = 'AppOnly', Mandatory = $true)]
    [string]$TenantId,

    [Parameter(ParameterSetName = 'AppOnly', Mandatory = $true)]
    [string]$ClientId,

    [Parameter(ParameterSetName = 'AppOnly', Mandatory = $true)]
    [string]$CertificateThumbprint
)

$ErrorActionPreference = 'Stop'
$graph = 'https://graph.microsoft.com/v1.0'

#region Helpers
function Get-GraphCollection {
    param([string]$Uri)
    while ($Uri) {
        $page = Invoke-MgGraphRequest -Method GET -Uri $Uri -OutputType PSObject
        $page.value
        $Uri = $page.'@odata.nextLink'
    }
}

function Get-CopilotUsage {
    # The endpoint can answer with JSON or a CSV stream, so save it and check which one came back.
    $uri = "$graph/copilot/reports/getMicrosoft365CopilotUsageUserDetail(period='D180')"
    while ($uri) {
        $file = [IO.Path]::GetTempFileName()
        try {
            Invoke-MgGraphRequest -Method GET -Uri $uri -OutputFilePath $file | Out-Null
            $uri = $null
            $raw = Get-Content -Path $file -Raw -Encoding UTF8
            if (-not $raw) { return }
            if ($raw.TrimStart().StartsWith('{')) {
                $page = $raw | ConvertFrom-Json
                $page.value
                $uri = $page.'@odata.nextLink'
            }
            else {
                # 'Last Activity Date' -> 'LastActivityDate', which matches the JSON name
                foreach ($row in ($raw | ConvertFrom-Csv)) {
                    $clean = [ordered]@{}
                    foreach ($p in $row.PSObject.Properties) { $clean[($p.Name -replace '\s', '')] = $p.Value }
                    [pscustomobject]$clean
                }
            }
        }
        finally { Remove-Item -Path $file -Force -ErrorAction SilentlyContinue }
    }
}

function ConvertTo-UtcDate {
    param($Value)
    if (-not $Value) { return $null }
    if ($Value -is [datetime]) { return $Value.ToUniversalTime().Date }
    $styles = [Globalization.DateTimeStyles]'AssumeUniversal, AdjustToUniversal'
    return [datetime]::Parse([string]$Value, [Globalization.CultureInfo]::InvariantCulture, $styles).Date
}

function Format-Day {
    param($Value)
    if ($Value) { return $Value.ToString('yyyy-MM-dd') }
    return ''
}

$groupNames = @{}
function Get-GroupName {
    param([string]$Id)
    if (-not $groupNames.ContainsKey($Id)) {
        try {
            $groupNames[$Id] = (Invoke-MgGraphRequest -Method GET -Uri "$graph/groups/$Id`?`$select=displayName" -OutputType PSObject).displayName
        }
        catch { $groupNames[$Id] = $Id }
    }
    return $groupNames[$Id]
}
function Write-BarChart {
    # Draws horizontal bars in the console. Each item needs Label, Value and Color.
    param([string]$Title, [object[]]$Items, [int]$Total, [int]$Width = 40)
    if (-not $Items) { return }
    $labelWidth = ($Items | ForEach-Object { ([string]$_.Label).Length } | Measure-Object -Maximum).Maximum
    $max = [math]::Max(1, ($Items | Measure-Object -Property Value -Maximum).Maximum)
    Write-Host "`n$Title" -ForegroundColor White
    foreach ($i in $Items) {
        $len = [int][math]::Round($Width * $i.Value / $max)
        if ($i.Value -gt 0 -and $len -eq 0) { $len = 1 }
        $pct = 0
        if ($Total) { $pct = [math]::Round(100 * $i.Value / $Total) }
        Write-Host ('  ' + ([string]$i.Label).PadRight($labelWidth) + '  ') -NoNewline
        Write-Host ([string][char]0x2588 * $len) -ForegroundColor $i.Color -NoNewline
        Write-Host ([string][char]0x2591 * ($Width - $len)) -ForegroundColor DarkGray -NoNewline
        Write-Host " $($i.Value)" -ForegroundColor $i.Color -NoNewline
        Write-Host " ($pct%)" -ForegroundColor Gray
    }
}

function Write-Tiles {
    # Draws a row of solid colour blocks. Each item needs Label, Value, Back and Fore.
    param([object[]]$Items, [int]$Width = 18)
    foreach ($line in 'Blank', 'Value', 'Label', 'Blank') {
        Write-Host '  ' -NoNewline
        foreach ($i in $Items) {
            $text = ''
            if ($line -ne 'Blank') { $text = '  ' + $i.$line }
            Write-Host $text.PadRight($Width) -BackgroundColor $i.Back -ForegroundColor $i.Fore -NoNewline
            Write-Host '  ' -NoNewline
        }
        Write-Host ''
    }
}

function Write-StackedBar {
    # One bar split by colour. Rounds cumulatively so the parts always fill the width.
    param([object[]]$Items, [int]$Total, [int]$Width = 78)
    if (-not $Total) { return }
    $sum = 0
    $drawn = 0
    Write-Host '  ' -NoNewline
    foreach ($i in $Items) {
        $sum += $i.Value
        $end = [int][math]::Round($Width * $sum / $Total)
        Write-Host ([string][char]0x2588 * ($end - $drawn)) -ForegroundColor $i.Color -NoNewline
        $drawn = $end
    }
    Write-Host ''
}

function Limit-Text {
    param([string]$Text, [int]$Length)
    if ($Text.Length -gt $Length) { $Text = $Text.Substring(0, $Length - 2) + '..' }
    return $Text.PadRight($Length)
}
#endregion

#region Connect
if (-not (Get-Command Invoke-MgGraphRequest -ErrorAction SilentlyContinue)) {
    throw 'Microsoft.Graph.Authentication is missing. Run: Install-Module Microsoft.Graph.Authentication -Scope CurrentUser'
}
if ($PSCmdlet.ParameterSetName -eq 'AppOnly') {
    Connect-MgGraph -TenantId $TenantId -ClientId $ClientId -CertificateThumbprint $CertificateThumbprint -NoWelcome
}
else {
    Connect-MgGraph -Scopes 'Reports.Read.All', 'User.Read.All', 'Organization.Read.All', 'GroupMember.Read.All' -NoWelcome
}
#endregion

#region Copilot SKUs
$corePlans = 'EXCHANGE_S_ENTERPRISE', 'EXCHANGE_S_STANDARD', 'OFFICESUBSCRIPTION', 'OFFICE_BUSINESS', 'SHAREPOINTENTERPRISE', 'SHAREPOINTSTANDARD', 'TEAMS1'
$skus = @{}
foreach ($sku in (Get-GraphCollection "$graph/subscribedSkus")) {
    $plans = @($sku.servicePlans.servicePlanName)
    if (@($plans | Where-Object { $_ -in $CopilotServicePlan }).Count -eq 0) { continue }
    $skus[[string]$sku.skuId] = [pscustomobject]@{
        Name     = $sku.skuPartNumber
        IsBundle = @($plans | Where-Object { $_ -in $corePlans }).Count -gt 0
        Assigned = $sku.consumedUnits
        Enabled  = $sku.prepaidUnits.enabled
    }
}
if ($skus.Count -eq 0) {
    throw "No SKU in this tenant contains: $($CopilotServicePlan -join ', '). List your plans with GET /subscribedSkus and pass -CopilotServicePlan."
}
Write-Host 'Copilot SKUs found:'
$skus.Values | Format-Table Name, Assigned, Enabled, IsBundle -AutoSize | Out-String -Width 150 | Write-Host
#endregion

#region Usage report
Write-Host 'Reading the Copilot usage report...'
$usage = @{}
$refreshDate = $null
foreach ($row in (Get-CopilotUsage)) {
    if (-not $row.userPrincipalName) { continue }
    if ($row.userPrincipalName -notlike '*@*') {
        throw ('The usage report has concealed user names, so it cannot be matched to licenses. In the Microsoft 365 admin center go to ' +
            'Settings > Org settings > Services > Reports, turn off concealed names, wait a few minutes and run this again. ' +
            'The setting affects every usage report in the tenant, so check with whoever owns privacy first.')
    }
    $usage[$row.userPrincipalName.ToLowerInvariant()] = $row
    if (-not $refreshDate) { $refreshDate = ConvertTo-UtcDate $row.reportRefreshDate }
}
if ($usage.Count -eq 0) { throw 'The usage report came back empty, so nobody can be judged inactive. Try again later.' }

$today = [datetime]::UtcNow.Date
if (-not $refreshDate) { $refreshDate = $today }
# Usage data lags, so measure inactivity from the report's own date.
$lag = ($today - $refreshDate).Days
Write-Host "Usage data is current to $(Format-Day $refreshDate) ($lag day(s) behind today)."
if ($lag -gt 7) { Write-Warning 'The usage data is over a week old. Hold off on removing licenses.' }
#endregion

#region Licensed users
Write-Host 'Reading licensed users...'
$users = @{}
foreach ($id in $skus.Keys) {
    $uri = "$graph/users?`$filter=assignedLicenses/any(l:l/skuId%20eq%20$id)" +
        '&$select=id,displayName,userPrincipalName,accountEnabled,department,jobTitle,country,licenseAssignmentStates&$top=999'
    foreach ($u in (Get-GraphCollection $uri)) { $users[$u.id] = $u }
}
$excluded = @($ExcludeUpn | ForEach-Object { $_.ToLowerInvariant() })
#endregion

#region Join and classify
$appFields = [ordered]@{
    CopilotChat = 'copilotChatLastActivityDate'
    Teams       = 'microsoftTeamsCopilotLastActivityDate'
    Outlook     = 'outlookCopilotLastActivityDate'
    Word        = 'wordCopilotLastActivityDate'
    Excel       = 'excelCopilotLastActivityDate'
    PowerPoint  = 'powerPointCopilotLastActivityDate'
    OneNote     = 'oneNoteCopilotLastActivityDate'
    Loop        = 'loopCopilotLastActivityDate'
}

$report = foreach ($u in $users.Values) {
    $upn = $u.userPrincipalName.ToLowerInvariant()
    if ($upn -in $excluded) { continue }

    $states = @($u.licenseAssignmentStates | Where-Object { $skus.ContainsKey([string]$_.skuId) })
    $userSkus = @($states | ForEach-Object { $skus[[string]$_.skuId] } | Sort-Object Name -Unique)
    $groups = @($states | Where-Object { $_.assignedByGroup } | ForEach-Object { Get-GroupName $_.assignedByGroup } | Sort-Object -Unique)
    $isDirect = @($states | Where-Object { -not $_.assignedByGroup }).Count -gt 0
    $isBundle = @($userSkus | Where-Object { $_.IsBundle }).Count -gt 0
    # Date of the latest change to the assignment; the closest Graph offers to "assigned on"
    $changed = $states | ForEach-Object { ConvertTo-UtcDate $_.lastUpdatedDateTime } | Sort-Object -Descending | Select-Object -First 1

    $row = $usage[$upn]
    $last = $null
    $idle = $null
    if ($row) { $last = ConvertTo-UtcDate $row.lastActivityDate }
    if ($last) { $idle = [math]::Max(0, ($refreshDate - $last).Days) }

    if ($last -and $idle -lt $InactiveDays) { $status = 'Active' }
    elseif ($u.accountEnabled -and $changed -and ($today - $changed).Days -lt $GraceDays) { $status = 'GracePeriod' }
    elseif ($last) { $status = 'Inactive' }
    elseif ($row) { $status = 'NoActivity' }
    else { $status = 'NotInReport' }

    if (-not $u.accountEnabled) { $action = if ($isBundle) { 'Review: disabled account holds a suite license' } else { 'Reclaim: account is disabled' } }
    elseif ($status -in 'Active', 'GracePeriod') { $action = 'None' }
    elseif ($status -eq 'NotInReport') { $action = 'Check by hand: no usage record' }
    elseif ($isBundle) { $action = 'Review: Copilot is part of a suite license' }
    else { $action = 'Contact user, then reclaim' }

    if ($groups.Count -gt 0 -and $isDirect) { $assignment = 'Direct and group' }
    elseif ($groups.Count -gt 0) { $assignment = 'Group' }
    else { $assignment = 'Direct' }

    $out = [ordered]@{
        DisplayName         = $u.displayName
        UserPrincipalName   = $u.userPrincipalName
        Department          = $u.department
        JobTitle            = $u.jobTitle
        Country             = $u.country
        AccountEnabled      = $u.accountEnabled
        Status              = $status
        LastCopilotActivity = Format-Day $last
        DaysInactive        = $idle
        SuggestedAction     = $action
        License             = $userSkus.Name -join '; '
        AssignedVia         = $assignment
        LicenseGroups       = $groups -join '; '
        LicenseLastChanged  = Format-Day $changed
    }
    foreach ($app in $appFields.Keys) {
        $appDate = $null
        if ($row) { $appDate = ConvertTo-UtcDate $row.($appFields[$app]) }
        $out["Last$app"] = Format-Day $appDate
    }
    $out['UsageDataAsOf'] = Format-Day $refreshDate
    [pscustomobject]$out
}
$report = @($report | Sort-Object Status, @{ Expression = 'DaysInactive'; Descending = $true }, DisplayName)
$flagged = @($report | Where-Object { $_.SuggestedAction -ne 'None' })
#endregion

#region Output
if (-not (Test-Path $OutputFolder)) { New-Item -ItemType Directory -Path $OutputFolder | Out-Null }
$stamp = Get-Date -Format 'yyyyMMdd-HHmm'
$allPath = Join-Path $OutputFolder "CopilotUsage_All_$stamp.csv"
$flaggedPath = Join-Path $OutputFolder "CopilotUsage_Inactive_$stamp.csv"
$report | Export-Csv -Path $allPath -NoTypeInformation -Encoding UTF8
$flagged | Export-Csv -Path $flaggedPath -NoTypeInformation -Encoding UTF8

$active = @($report | Where-Object Status -eq 'Active').Count
$rate = 0
if ($report.Count) { $rate = [math]::Round(100 * $active / $report.Count, 1) }

$total = $report.Count
Write-Host ''
Write-Host '  ' -NoNewline
Write-Host "  MICROSOFT 365 COPILOT USAGE   last $InactiveDays days, data as of $(Format-Day $refreshDate)".PadRight(78) -BackgroundColor DarkBlue -ForegroundColor White
Write-Host ''
Write-Tiles -Items @(
    [pscustomobject]@{ Label = 'Licensed users'; Value = $total; Back = 'DarkCyan'; Fore = 'White' }
    [pscustomobject]@{ Label = 'Active'; Value = $active; Back = 'DarkGreen'; Fore = 'White' }
    [pscustomobject]@{ Label = 'Active rate'; Value = "$rate%"; Back = 'DarkMagenta'; Fore = 'White' }
    [pscustomobject]@{ Label = 'Flagged'; Value = $flagged.Count; Back = 'DarkRed'; Fore = 'White' }
)

$colors = [ordered]@{ Active = 'Green'; GracePeriod = 'Cyan'; Inactive = 'Red'; NoActivity = 'Magenta'; NotInReport = 'Yellow' }
$statusItems = @(foreach ($k in $colors.Keys) {
        [pscustomobject]@{ Label = $k; Value = @($report | Where-Object Status -eq $k).Count; Color = $colors[$k] }
    })
Write-Host ''
Write-StackedBar -Items $statusItems -Total $total
Write-BarChart -Title 'Licensed users by status' -Total $total -Items $statusItems

$bands = @(
    @('0-7 days', 0, 7, 'Green'), @('8-30 days', 8, 30, 'Cyan'), @('31-60 days', 31, 60, 'Yellow'),
    @('61-90 days', 61, 90, 'DarkYellow'), @('Over 90 days', 91, [int]::MaxValue, 'Red')
)
$items = @(foreach ($b in $bands) {
        $n = @($report | Where-Object { $null -ne $_.DaysInactive -and $_.DaysInactive -ge $b[1] -and $_.DaysInactive -le $b[2] }).Count
        [pscustomobject]@{ Label = $b[0]; Value = $n; Color = $b[3] }
    })
$items += [pscustomobject]@{ Label = 'None recorded'; Value = @($report | Where-Object { $null -eq $_.DaysInactive }).Count; Color = 'Magenta' }
Write-BarChart -Title 'Time since last Copilot use' -Total $total -Items $items

$appColors = @{
    CopilotChat = 'Magenta'; Teams = 'DarkMagenta'; Outlook = 'Cyan'; Word = 'Blue'
    Excel = 'Green'; PowerPoint = 'Red'; OneNote = 'DarkYellow'; Loop = 'Yellow'
}
$cutoff = Format-Day $refreshDate.AddDays(-$InactiveDays)
Write-BarChart -Title "Users active in each app, last $InactiveDays days" -Total $total -Items @($(foreach ($app in $appFields.Keys) {
            [pscustomobject]@{ Label = $app; Value = @($report | Where-Object { $_."Last$app" -gt $cutoff }).Count; Color = $appColors[$app] }
        }) | Sort-Object Value -Descending)

Write-BarChart -Title 'Flagged users by department (top 10)' -Total $flagged.Count -Items @(
    $flagged | Group-Object Department | Sort-Object Count -Descending | Select-Object -First 10 | ForEach-Object {
        $name = $_.Name
        if (-not $name) { $name = '(blank)' }
        if ($name.Length -gt 30) { $name = $name.Substring(0, 28) + '..' }
        [pscustomobject]@{ Label = $name; Value = $_.Count; Color = 'DarkYellow' }
    })

if ($flagged.Count) {
    # Longest idle first; people with no recorded use at all come before them
    $top = @($flagged | Sort-Object @{ Expression = { if ($null -eq $_.DaysInactive) { [int]::MaxValue } else { $_.DaysInactive } }; Descending = $true }, DisplayName |
            Select-Object -First 15)
    Write-Host "`nFlagged users (showing $($top.Count) of $($flagged.Count))" -ForegroundColor White
    Write-Host ('  ' + 'User'.PadRight(34) + 'Status'.PadRight(13) + 'Days'.PadLeft(5) + '  Suggested action') -ForegroundColor Black -BackgroundColor Gray
    foreach ($f in $top) {
        $days = '-'
        if ($null -ne $f.DaysInactive) { $days = [string]$f.DaysInactive }
        $actionColor = 'White'
        if ($f.SuggestedAction -like 'Reclaim*') { $actionColor = 'Red' }
        elseif ($f.SuggestedAction -like 'Contact*') { $actionColor = 'Yellow' }
        elseif ($f.SuggestedAction -like 'Review*') { $actionColor = 'Cyan' }
        Write-Host ('  ' + (Limit-Text $f.UserPrincipalName 32) + '  ') -NoNewline
        Write-Host $f.Status.PadRight(13) -ForegroundColor $colors[$f.Status] -NoNewline
        Write-Host ($days.PadLeft(5) + '  ') -NoNewline
        Write-Host $f.SuggestedAction -ForegroundColor $actionColor
    }
}
Write-Host ''
Write-Host "All users: $allPath" -ForegroundColor Green
Write-Host "Flagged:   $flaggedPath" -ForegroundColor Green

if ($PassThru) { $flagged }
#endregion

```
[!INCLUDE [More about Microsoft Graph PowerShell SDK](../../site/docs/includes/MORE-GRAPHSDK.md)]
***

## Output

| Status | Meaning |
|--------|---------|
| Active | Used Copilot within the threshold |
| Inactive | Last use is older than the threshold |
| NoActivity | In the usage report, with no activity date |
| NotInReport | Licensed, but missing from the usage report. Check by hand |
| GracePeriod | Not active, but the license was assigned or changed recently |

The CSV files also hold the last activity date per app, how the license was assigned (directly, through a group, or both) and the names of the licensing groups.

## Before you reclaim a license

- Usage data lags by a few days. Inactivity is measured from the date of the report, not from today, and the script warns when the data is more than a week old.
- The report covers up to 180 days, so `NoActivity` means no use recorded in that period, not that the user has never used Copilot.
- `LicenseLastChanged` is the last change to the assignment, the closest Microsoft Graph offers to an assigned date.
- A license that comes from a group has to be removed through the group.
- The CSV files contain personal usage data. Store and share them accordingly.

## References

- [Microsoft 365 Copilot usage user detail report](https://learn.microsoft.com/microsoft-365-copilot/extensibility/api/admin-settings/reports/copilotreportroot-getmicrosoft365copilotusageuserdetail)
- [Product names and service plan identifiers for licensing](https://learn.microsoft.com/entra/identity/users/licensing-service-plan-reference)
- [Report who holds a Microsoft 365 Copilot license and how it was assigned](../graph-copilot-license-assignment-report/README.md)

## Contributors

| Author(s) |
|-----------|
| [Divya Akula](https://github.com/divya-akula) |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/graph-get-inactive-copilot-users" alt="" width="1" height="1" aria-hidden="true" />
