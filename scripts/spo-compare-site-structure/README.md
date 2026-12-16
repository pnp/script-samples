# Check that a provisioned site matches a reference site

## Summary

You changed the provisioning template, or the way you provision, and built a new site. Was it built right? This script reads a site you trust and the new one, and lists every difference in the structure. It only reads.

It compares, for every list and library that is not hidden:

- the list settings, item-level permissions, and whether the list has its own permissions
- every column, attribute by attribute
- every content type, with its columns in order
- every public view, with its columns in order, filter, sorting and formatting

![Example output: four differences, and the ignored ones with a reason](assets/example.png)

*Example output for two made-up sites.*

The script compares every simple property that SharePoint returns, and has a short list of things to **ignore**, each with a reason. What it ignores is still counted on the screen and written to the CSV report. At the end it names the properties that SharePoint did not return and the lists that it skipped, so you can see what was not compared. Name a hidden list with `-Lists` to include it.

Two correct sites are never completely alike: the URL, the list ids and the ids of the lists' own copies of the content types always differ. The script replaces those values and does not remove them. A lookup to `Projects` is the same on both sites, and a lookup that points at the wrong list is still found.

### How to use it

1. **Compare two sites you already trust.** What the script reports there is your noise. Find out what each difference is, and leave it out with `-Ignore` if it does not matter to you. Every pattern needs a reason.
2. **Compare the new site with one of them.** What is left now is worth looking at.

The exit code is `0` with no differences, `2` with differences and `1` when the script failed, so it can stop a pipeline.

### What it does not do

- It does not compare items, files, pages, navigation, site settings or who has access. For a list with its own permissions, it only tells you that it has them.
- It only looks at lists. Columns and content types that are not on a list, subsites, event receivers, custom actions, IRM settings and version policies are not compared.
- "No differences" means that what was compared is the same, not that it is right. Both sites can have the same mistake.
- It is made for two sites in the same tenant and the same language: lists are matched by title and views by URL. Do not compare the root site with a site under `/sites/`, because the URLs of their views do not match.

The [spo-compare-list-schema](../spo-compare-list-schema/README.md) sample compares lists and columns only, and can compare a site with a saved baseline.

> [!Note]
> You need PowerShell 7.4 or later, PnP PowerShell, your own Entra ID app registration (`Register-PnPEntraIDAppForInteractiveLogin`) and read access to every list on both sites. A list that you cannot see is reported as missing. To run without signing in, use `-Tenant` and `-Thumbprint` for an app with a certificate.

Save the script as `Compare-SPSiteStructure.ps1`.

# [PnP PowerShell](#tab/pnpps)

```powershell
<#
.SYNOPSIS
    Checks that a SharePoint site was built the way a reference site was. Read-only.

.DESCRIPTION
    Reads the lists and libraries of two sites and compares, per list:
      - the list settings, and whether the list has its own permissions
      - every column, attribute by attribute (also the hidden ones)
      - every content type with its columns in order, and the order of the New menu
      - every public view with its columns in order, filter, sorting and formatting

    The script compares every simple property that SharePoint returns, and has a list of things to ignore
    ($ignoreRules). Every rule has a reason, and what a rule ignores is still counted and written to the report.
    Properties that SharePoint did not return, and hidden lists, are named on the screen: they are not compared.

    Before the comparison, the values that are different on any two sites are replaced: the site's URL, the ids of
    its lists ({list:Title}) and the ids of the lists' own copies of the content types ({copy}). They are replaced
    and not removed, so a lookup that points at the wrong list is still found.

    Run it on two sites you already trust first. What it reports there is your noise: explain it, and add it with
    -Ignore if it does not matter to you.

    Not compared: items and files, pages, navigation, site settings, who has access, columns and content types
    that are not on a list, subsites, event receivers, custom actions, IRM settings and version policies.
    "No differences" means that what was compared is the same, not that it is right.

.PARAMETER ReferenceUrl
    The site you trust.

.PARAMETER CandidateUrl
    The site to check.

.PARAMETER ClientId
    Client id of your Entra ID app registration for PnP PowerShell.

.PARAMETER Tenant
    The tenant, such as contoso.onmicrosoft.com. Only for app-only sign-in.

.PARAMETER Thumbprint
    Thumbprint of the certificate for app-only sign-in. Without it you sign in interactively.

.PARAMETER Lists
    Titles of the lists to compare. Default: every list and library on either site that is not hidden.

.PARAMETER Ignore
    More to ignore, as a regular expression and the reason. The expression is matched against the text in the
    report's Path column, such as "Tasks / View[{site}/Lists/Tasks/AllItems.aspx] / RowLimit".

.PARAMETER ReportPath
    The CSV report. Default: .\SiteStructure-<date>-<time>.csv

.OUTPUTS
    A summary on the screen and a CSV file with one row per difference, the ignored ones included. The file is
    overwritten if it exists.
    Exit code 0: no differences. 2: differences. 1: the script failed.

.EXAMPLE
    .\Compare-SPSiteStructure.ps1 -ReferenceUrl https://contoso.sharepoint.com/sites/good -CandidateUrl https://contoso.sharepoint.com/sites/new -ClientId <client-id>

.EXAMPLE
    .\Compare-SPSiteStructure.ps1 -ReferenceUrl https://contoso.sharepoint.com/sites/good -CandidateUrl https://contoso.sharepoint.com/sites/new -ClientId <client-id> `
        -Lists "Projects", "Tasks" -Ignore @{ '/ View\[.*\] / RowLimit$' = 'People change the page size themselves' }
#>
#Requires -Version 7.4
[CmdletBinding(DefaultParameterSetName = 'Interactive')]
param(
    [Parameter(Mandatory)][string]$ReferenceUrl,
    [Parameter(Mandatory)][string]$CandidateUrl,
    [Parameter(Mandatory)][string]$ClientId,
    [Parameter(Mandatory, ParameterSetName = 'AppOnly')][string]$Tenant,
    [Parameter(Mandatory, ParameterSetName = 'AppOnly')][string]$Thumbprint,
    [string[]]$Lists,
    [hashtable]$Ignore = @{},
    [string]$ReportPath = ".\SiteStructure-$(Get-Date -Format 'yyyyMMdd-HHmmss').csv"
)

$ErrorActionPreference = 'Stop'
# Not #Requires -Modules: with that line, "pwsh -File" returned exit code 0 instead of 2 when this was tested
# (PowerShell 7.7.1, PnP.PowerShell 3.5.0).
Import-Module PnP.PowerShell

# What is ignored, and why. Pattern is matched against the path of the difference. With OnlyBetween, the difference is
# ignored only when both values are in that list.
$ignoreRules = @(
    @{ Pattern = '/ Field\[[^\]]+\] / (ColName2?|RowOrdinal2?)$'; Reason = 'Where SharePoint stores the column in its database' }
    @{ Pattern = '/ Field\[[^\]]+\] / (SourceID|Version)$'; Reason = 'Where the column came from, and how many times it was saved' }
    @{ Pattern = '/ Field\[[^\]]+\] / \w+$'; Reason = 'An attribute that is empty on one site and left out on the other'; OnlyBetween = '', '(missing)' }
    @{ Pattern = '/ Field\[[^\]]+\] / (Hidden|ReadOnly|Required)$'; Reason = 'FALSE on one site and left out on the other, which means the same'; OnlyBetween = 'FALSE', '(missing)' }
    @{ Pattern = '(Field|Column)\[(MediaService\w*|TaxCatchAll|TaxCatchAllLabel|lcf76f155ced4ddcb4097134ff3c332f)\]'; Reason = 'A column that SharePoint adds by itself' }
    @{ Pattern = '/ List / ItemCount$'; Reason = 'Changes when the list is used' }
)
foreach ($pattern in $Ignore.Keys) {
    if (-not $pattern -or -not $Ignore[$pattern]) { throw '-Ignore needs a pattern and a reason.' }
    $null = [regex]::new($pattern)
    $ignoreRules += @{ Pattern = $pattern; Reason = $Ignore[$pattern] }
}

# The whole definition as XML again (it is compared one property at a time), and a counter.
$duplicates = 'SchemaXml', 'SchemaXmlWithResourceTokens', 'HtmlSchemaXml', 'ListViewXml', 'ObjectVersion'

# List settings that SharePoint only returns when they are asked for by name.
$extraSettings = 'HasUniqueRoleAssignments', 'ReadSecurity', 'WriteSecurity', 'ValidationFormula', 'ValidationMessage',
    'DefaultNewFormUrl', 'DefaultEditFormUrl', 'DefaultDisplayFormUrl', 'BrowserFileHandling', 'ExcludeFromOfflineClient'

# What SharePoint did not return, for the summary.
$notReturned = @{}

# A value without what is different on any two sites.
function ConvertTo-Comparable {
    param($Value, $Site)
    $text = [string]$Value
    $text = $text -replace '\{?([0-9a-f]{8}(?:-[0-9a-f]{4}){3}-[0-9a-f]{12})\}?', {
        $id = $_.Groups[1].Value.ToLowerInvariant()
        if ($Site.Ids.ContainsKey($id)) { $Site.Ids[$id] } else { $_.Value }
    }
    # The lookahead keeps /sites/hr from also matching /sites/hr-archive.
    $text = $text -replace "$([regex]::Escape($Site.Url))(?![\w-])", '{siteurl}'
    if ($Site.Path -ne '/') { $text = $text -replace "$([regex]::Escape($Site.Path))(?![\w-])", '{site}' }
    return $text -replace '0x01[0-9a-f]+', { if ($Site.ContentTypes.ContainsKey($_.Value)) { $Site.ContentTypes[$_.Value] } else { $_.Value } }
}

# Every simple property that SharePoint returned for an object, as name -> value.
function Get-ComparableProperties {
    param($Object, $Site)
    $values = [ordered]@{}
    foreach ($property in $Object.GetType().GetProperties()) {
        if ($property.Name -in $duplicates) { continue }
        $type = $property.PropertyType
        if ($type -notin [string], [bool], [int], [uint32], [guid] -and -not $type.IsEnum) { continue }
        # Reading a property that SharePoint did not return throws.
        try { $value = $property.GetValue($Object) } catch { $notReturned["$($Object.GetType().Name).$($property.Name)"] = $true; continue }
        if ($property.Name -eq 'Id') { continue }
        $values[$property.Name] = ConvertTo-Comparable $value $Site
    }
    return $values
}

# Adds an item (a list, column, content type or view) to the snapshot. Two with the same name get a number.
function Add-Item {
    param($Snapshot, [string]$Name, $Values)
    $unique = $Name
    for ($number = 2; $Snapshot.Contains($unique); $number++) { $unique = "$Name#$number" }
    $Snapshot[$unique] = $Values
}

# One list as item -> (property -> value).
function Get-ListSnapshot {
    param($List, $Site)
    $connection = $Site.Connection
    $context = $connection.Context

    $null = Get-PnPProperty -ClientObject $List -Property $extraSettings -Connection $connection
    $null = Get-PnPProperty -ClientObject $List.RootFolder -Property ContentTypeOrder, UniqueContentTypeOrder -Connection $connection
    $List.Fields, $List.Views, $List.ContentTypes | ForEach-Object { $context.Load($_) }
    Invoke-PnPQuery -Connection $connection
    foreach ($contentType in $List.ContentTypes) { $context.Load($contentType.FieldLinks) }
    foreach ($view in $List.Views) { $context.Load($view.ViewFields) }
    Invoke-PnPQuery -Connection $connection

    # A list's own copy of a content type has the id of its parent, 00 and a new guid.
    foreach ($contentType in $List.ContentTypes) {
        $Site.ContentTypes[$contentType.StringId] = $contentType.StringId -replace '00[0-9a-f]{32}$', '{copy}'
    }

    $snapshot = [ordered]@{}
    $settings = Get-ComparableProperties $List $Site
    # The order of the New menu. UniqueContentTypeOrder is only there when somebody changed it.
    foreach ($name in 'ContentTypeOrder', 'UniqueContentTypeOrder') {
        $settings[$name] = @($List.RootFolder.$name | ForEach-Object { ConvertTo-Comparable $_.StringValue $Site }) -join ', '
    }
    Add-Item $snapshot 'List' $settings

    foreach ($field in $List.Fields) {
        $xml = [System.Xml.Linq.XElement]::Parse($field.SchemaXml)
        $values = [ordered]@{}
        foreach ($attribute in $xml.Attributes()) { $values[$attribute.Name.LocalName] = ConvertTo-Comparable $attribute.Value $Site }
        foreach ($element in $xml.Elements()) { $values["<$($element.Name.LocalName)>"] = ConvertTo-Comparable $element.ToString('DisableFormatting') $Site }
        Add-Item $snapshot "Field[$($field.InternalName)]" $values
    }
    foreach ($contentType in $List.ContentTypes) {
        $values = Get-ComparableProperties $contentType $Site
        foreach ($link in $contentType.FieldLinks) {
            $values["Column[$($link.Name)]"] = "$(if ($link.Required) { 'required' } else { 'optional' })$(if ($link.Hidden) { ', hidden' })"
        }
        $values['Column order'] = @($contentType.FieldLinks | ForEach-Object { $_.Name })
        Add-Item $snapshot "ContentType[$($contentType.Name)]" $values
    }
    foreach ($view in $List.Views) {
        if ($view.PersonalView) { continue }
        $values = Get-ComparableProperties $view $Site
        foreach ($name in $view.ViewFields) { $values["Column[$name]"] = 'shown' }
        $values['Column order'] = @($view.ViewFields)
        Add-Item $snapshot "View[$(ConvertTo-Comparable $view.ServerRelativeUrl $Site)]" $values
    }
    return $snapshot
}

function Connect-Site {
    param([string]$Url)
    $signIn = if ($Thumbprint) { @{ Tenant = $Tenant; Thumbprint = $Thumbprint } } else { @{ Interactive = $true } }
    $connection = Connect-PnPOnline -Url $Url -ClientId $ClientId @signIn -ReturnConnection
    $web = Get-PnPWeb -Connection $connection
    $site = @{ Url = $web.Url; Path = $web.ServerRelativeUrl; Connection = $connection; Ids = @{}; ContentTypes = @{}; Lists = @{} }
    $site.Ids[$web.Id.ToString()] = '{web}'
    foreach ($list in Get-PnPList -Connection $connection) {
        $site.Ids[$list.Id.ToString()] = "{list:$($list.Title)}"
        $site.Lists[$list.Title] = $list
    }
    return $site
}

# One difference, with the reason when a rule ignores it.
function New-Difference {
    param([string]$Path, $Reference, $Candidate)
    $rule = $ignoreRules | Where-Object {
        $Path -match $_.Pattern -and (-not $_.OnlyBetween -or ($Reference -in $_.OnlyBetween -and $Candidate -in $_.OnlyBetween))
    } | Select-Object -First 1
    return [pscustomobject]@{
        Result = if ($rule) { 'Ignored' } else { 'Different' }
        Path = $Path; Reference = $Reference; Candidate = $Candidate; Reason = $rule.Reason
    }
}

# The differences between two snapshots of a list. -ceq, because -eq does not see a change from "Open" to "open".
function Compare-ListSnapshot {
    param([string]$Title, $Reference, $Candidate)
    foreach ($item in @($Reference.Keys) + @($Candidate.Keys | Where-Object { -not $Reference.Contains($_) })) {
        # A column, view or content type that only one site has is one difference, not one per property.
        if (-not $Candidate.Contains($item)) { New-Difference "$Title / $item" '(exists)' '(missing)'; continue }
        if (-not $Reference.Contains($item)) { New-Difference "$Title / $item" '(missing)' '(exists)'; continue }
        $left = $Reference[$item]
        $right = $Candidate[$item]
        foreach ($property in @($left.Keys) + @($right.Keys | Where-Object { -not $left.Contains($_) })) {
            $a = if ($left.Contains($property)) { $left[$property] } else { '(missing)' }
            $b = if ($right.Contains($property)) { $right[$property] } else { '(missing)' }
            if ($property -eq 'Column order') {
                # A column that only one site has is already a difference: here only the order of the ones they share.
                $shared = @($a | Where-Object { $_ -in $b })
                $a = $shared -join ', '
                $b = @($b | Where-Object { $_ -in $shared }) -join ', '
            }
            if ($a -cne $b) { New-Difference "$Title / $item / $property" $a $b }
        }
    }
}

try {
    $folder = Split-Path $ReportPath
    if ($folder -and -not (Test-Path $folder)) { throw "The folder for the report does not exist: $folder" }

    $reference = Connect-Site $ReferenceUrl
    $candidate = Connect-Site $CandidateUrl
    if ($reference.Url -eq $candidate.Url) { throw 'Both URLs are the same site.' }

    $titles = if ($Lists) { $Lists } else {
        @($reference.Lists.Values) + @($candidate.Lists.Values) | Where-Object { -not $_.Hidden } | ForEach-Object { $_.Title } | Sort-Object -Unique
    }
    $unknown = @($titles | Where-Object { -not $reference.Lists.ContainsKey($_) -and -not $candidate.Lists.ContainsKey($_) })
    if ($unknown) { throw "Neither site has: $($unknown -join ', ')" }
    $hidden = @(@($reference.Lists.Values) + @($candidate.Lists.Values) | Where-Object { $_.Title -notin $titles } | ForEach-Object { $_.Title } | Sort-Object -Unique)

    $compared = 0
    $differences = @(foreach ($title in $titles) {
            if (-not $candidate.Lists.ContainsKey($title)) { New-Difference $title '(exists)' '(missing)'; continue }
            if (-not $reference.Lists.ContainsKey($title)) { New-Difference $title '(missing)' '(exists)'; continue }
            Write-Host "Comparing $title ..." -ForegroundColor DarkGray
            $left = Get-ListSnapshot $reference.Lists[$title] $reference
            $right = Get-ListSnapshot $candidate.Lists[$title] $candidate
            $compared += ($left.Values | ForEach-Object { $_.Count } | Measure-Object -Sum).Sum
            Compare-ListSnapshot $title $left $right
        })

    $different = @($differences | Where-Object Result -eq 'Different')
    $ignored = @($differences | Where-Object Result -eq 'Ignored')

    foreach ($difference in $different) {
        Write-Host "`n$($difference.Path)" -ForegroundColor Yellow
        Write-Host "  reference: $($difference.Reference)"
        Write-Host "  candidate: $($difference.Candidate)"
    }
    if ($ignored) {
        Write-Host "`nIgnored, and why:"
        $ignored | Group-Object Reason | Sort-Object Count -Descending | ForEach-Object { Write-Host ('  {0,5}  {1}' -f $_.Count, $_.Name) -ForegroundColor DarkGray }
    }
    if ($notReturned.Count) { Write-Host "`nNot returned by SharePoint, so not compared:`n  $(@($notReturned.Keys | Sort-Object) -join ', ')" -ForegroundColor DarkGray }
    if ($hidden) { Write-Host "`nLists not compared (hidden, or not in -Lists):`n  $($hidden -join ', ')" -ForegroundColor DarkGray }
    Write-Host "`n$compared values compared in $(@($titles).Count) list(s): $($different.Count) difference(s), $($ignored.Count) ignored." -ForegroundColor $(if ($different) { 'Yellow' } else { 'Green' })

    if ($differences) { $differences | Export-Csv -Path $ReportPath -Encoding utf8BOM }
    else { '"Result","Path","Reference","Candidate","Reason"' | Set-Content -Path $ReportPath -Encoding utf8BOM }
    Write-Host "Report: $ReportPath"
}
catch {
    Write-Host "ERROR: $($_.Exception.Message)" -ForegroundColor Red
    exit 1
}
if ($different) { exit 2 } else { exit 0 }
```
[!INCLUDE [More about PnP PowerShell](../../site/docs/includes/MORE-PNPPS.md)]
***

## Contributors

| Author(s) |
|-----------|
| Jeppe Spanggaard |

[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-compare-site-structure" alt="" width="1" height="1" aria-hidden="true" />
