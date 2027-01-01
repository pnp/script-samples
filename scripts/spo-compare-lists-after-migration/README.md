# Compare SharePoint lists and libraries after a migration

## Summary

Migration tools such as SPMT and ShareGate report what they copied. They do not tell you what the old site still has that the new one does not. This script reads both sites after the move and compares every list and library, down to the item and the column:

- lists and libraries that exist on only one side, with item counts
- columns on the old list that are missing on the new one (for the column types below)
- items missing on the new site, and items that only exist there
- matched items whose values differ, column by column: text, multi-line text, number, choice, yes/no, date, lookup, person and link (a change in case counts)
- library files whose size differs

![Example Screenshot](assets/example.png)

There are no shared IDs after a migration, so items are matched on what survives the move: list items on Created (to the second) plus Title, library files on folder path plus file name. Values from each side are turned into the same plain text before they are compared, so a date, a person or a multi-choice value that came across intact is not reported as changed. Items that share a match key are paired in ID order and counted, so one that was not copied still shows as missing.

The old site can be:

- **on-premises** (default): SharePoint 2010, 2013, 2016, 2019 or Subscription Edition, read through the classic `Lists.asmx` web service, so nothing needs to be installed on the old farm. You are prompted for a Windows account, and the script refuses an `http://` address unless you add `-AllowHttp`.
- **SharePoint Online** (`-SourceOnline`): after a tenant-to-tenant or site move. For two tenants, the app registration must be multi-tenant and allowed on both.

With either kind of old site, lists renamed on the way are paired with `-ListMap @{ 'Old title' = 'New title' }`.

Output is a folder with a `Summary.txt` (per-list detail and an overview with MATCH, differences, GAPS or MISSING ON NEW) and, per list, CSV files with the missing items, the extra items and every value difference. On a server or over a remote session, add `-DeviceLogin` to sign in with a code. An open PnP connection to the same site is reused and left open.

You need your own Entra ID app registration for PnP PowerShell (`Register-PnPEntraIDAppForInteractiveLogin`) and read access to both sites. The script only reads; nothing is changed on either site.

Not covered: managed metadata, calculated and other read-only columns. Lookups that are blank on the old site but filled on the new one (the linked item was deleted on the old site) are counted in the summary, not listed as differences.

The existing [spo-compare-list-schema](../spo-compare-list-schema/README.md) sample compares column definitions between two sites. This one compares the content: items, values and files.

> [!Note]
> Read-only on both sites. You need read access to every list you compare: a list you cannot see on the old site shows as "only on the NEW site", and an error while reading one list shows as FAILED while the others still run. Save the script as `Compare-SharePointLists.ps1`.

# [PnP PowerShell](#tab/pnpps)

```powershell
<#
.SYNOPSIS
    Checks that a SharePoint migration lost nothing: compares every list and library on the old
    site with its copy on SharePoint Online. The old site can be on-premises or online. Read-only.

.DESCRIPTION
    For each list and document library found on either site, the script reports:

      1. Whether it exists on both sites, and the item counts.
      2. Columns on the old list that are missing on the new one.
      3. Items on the old site that are missing on the new one, and items only on the new one.
           Lists:     matched on Created (to the second) + Title
           Libraries: matched on folder path + file name
      4. Matched items whose values differ, column by column
         (text, note, number, choice, yes/no, date, lookup, person, link). Case counts.
    Steps 2 and 4 cover those column types only: managed metadata, calculated and other
    read-only columns are not compared.
      5. Libraries: files whose size differs.

    The old site is read one of two ways:
      - on-premises (default): through the classic Lists.asmx web service, so it works against
        SharePoint 2010, 2013, 2016, 2019 and Subscription Edition with no module installed there.
      - SharePoint Online (-SourceOnline): with PnP PowerShell, for tenant-to-tenant moves,
        site moves, or a list copied to a new name (-ListMap).
    The new site is read with PnP PowerShell. Nothing is changed on either site.

    Output: a Summary.txt with an overview table, plus CSV files per list with the
    item-level detail (MissingOnNew, OnlyOnNew, ValueDifferences).

.PARAMETER SourceWebUrl
    URL of the old site, e.g. https://sharepoint.contoso.local/sites/Projects
    (or https://contoso.sharepoint.com/sites/OldProjects with -SourceOnline)

.PARAMETER TargetSiteUrl
    URL of the new SharePoint Online site, e.g. https://contoso.sharepoint.com/sites/Projects

.PARAMETER ClientId
    Application (client) ID of YOUR Entra ID app registration for PnP PowerShell
    (delegated permissions, interactive sign-in). Create one with
    Register-PnPEntraIDAppForInteractiveLogin. For two tenants it must be a multi-tenant app.

.PARAMETER SourceCredential
    On-premises only. Windows account that can read the old site. If left out, you are prompted.

.PARAMETER AllowHttp
    On-premises only. Allow an http:// source URL. Without it the script refuses, because your
    Windows password would cross the network unencrypted.

.PARAMETER SourceOnline
    The old site is on SharePoint Online too. It is read with PnP PowerShell, using the same
    app registration. If it is on another tenant, you sign in to each site separately, and the
    app registration must be multi-tenant and allowed on both tenants.

.PARAMETER ListTitle
    Only compare these lists/libraries (old or new title). Default: all of them.

.PARAMETER ListMap
    Lists that were renamed in the move, as old title = new title, e.g.
    @{ 'Project Tracker' = 'Projects' }. Lists not in the map are paired by the same title.
    Works with either kind of old site.

.PARAMETER OutputFolder
    Where to write the report. Default: .\ListCompare-<yyyyMMdd-HHmm>

.PARAMETER DeviceLogin
    Sign in to SharePoint Online with a device code instead of a browser pop-up. Use it on a
    server or over a remote session: the script prints a code, you enter it at
    https://login.microsoft.com/device on any signed-in browser. If you are already connected
    to a site with Connect-PnPOnline, the script reuses that connection for that site.

.EXAMPLE
    .\Compare-SharePointLists.ps1 -SourceWebUrl https://sharepoint.contoso.local/sites/Projects `
        -TargetSiteUrl https://contoso.sharepoint.com/sites/Projects -ClientId 00000000-0000-0000-0000-000000000000

.EXAMPLE
    .\Compare-SharePointLists.ps1 -SourceOnline -SourceWebUrl https://contoso.sharepoint.com/sites/OldProjects `
        -TargetSiteUrl https://contoso.sharepoint.com/sites/Projects -ClientId 00000000-0000-0000-0000-000000000000 `
        -ListMap @{ 'Project Tracker' = 'Projects' }

.NOTES
    Author  : TenantCraft (https://tenantcraft.ca)
    License : MIT
    Requires: PnP.PowerShell 2.x on PowerShell 7.2+, or PnP.PowerShell 3.x on PowerShell 7.4+
    Tested  : PnP.PowerShell 3.4.1, PowerShell 7.7.1
    Rights  : Read on both sites.
    Provided as-is, without warranty.
#>
[CmdletBinding(DefaultParameterSetName = 'OnPrem')]
param(
    [Parameter(Mandatory)][string]$SourceWebUrl,
    [Parameter(Mandatory)][string]$TargetSiteUrl,
    [Parameter(Mandatory)][string]$ClientId,
    [Parameter(ParameterSetName = 'OnPrem')][pscredential]$SourceCredential,
    [Parameter(ParameterSetName = 'OnPrem')][switch]$AllowHttp,
    [Parameter(Mandatory, ParameterSetName = 'Online')][switch]$SourceOnline,
    [string[]]$ListTitle,
    [hashtable]$ListMap,
    [string]$OutputFolder = (Join-Path (Get-Location) ("ListCompare-" + (Get-Date -Format 'yyyyMMdd-HHmm'))),
    [switch]$DeviceLogin
)

#Requires -Version 7.2
#Requires -Modules PnP.PowerShell

# How this script is laid out
#   Settings      - columns and list types that are never compared
#   Connections   - signs in to the old site (Windows account or PnP) and the new site (PnP)
#   Helpers       - read either site into the same shape: lists, columns, items as plain text
#   Main loop     - for each pair of lists: columns, items, values, then write the report
#   Overview      - one line per list at the end of Summary.txt
#
# Why two ways of reading the old site: an on-premises site is read through Lists.asmx
# (SOAP), which every on-premises version since 2010 has, so nothing needs installing there.
# An online site is read with PnP PowerShell, like the new site. The helpers turn every
# value into the same plain text, so a value on the old site and the same value on the new
# site compare as equal however they were read.
#
# How items are matched (there are no shared IDs after a migration):
#   lists     -> Created date, to the second, plus Title
#   libraries -> folder path plus file name

$SourceWebUrl  = $SourceWebUrl.TrimEnd('/')
$TargetSiteUrl = $TargetSiteUrl.TrimEnd('/')
$isHttp = (-not $SourceOnline) -and $SourceWebUrl -like 'http://*'
if ($isHttp -and -not $AllowHttp) {
    Write-Host "Source URL uses http://. Your password would be sent unencrypted. Use https://, or add -AllowHttp if you accept that risk." -ForegroundColor Red
    return
}

# Columns never compared (system columns, or expected to change during a migration)
$SkipFields = "ID","Modified","Editor","_UIVersionString","_ModerationStatus","Attachments","ContentType",
              "FileLeafRef","FileRef","FileDirRef","File_x0020_Size","FSObjType","Created","Author",
              "_ComplianceTag","_ComplianceFlags","_ComplianceTagUserId","_ComplianceTagWrittenTime","_IsRecord",
              "AppAuthor","AppEditor","ComplianceAssetId","_ColorTag","CheckoutUser","_CheckinComment","Order"
$CompareTypes = "Text","Note","Number","Currency","Integer","Choice","MultiChoice","Boolean","DateTime",
                "Lookup","LookupMulti","User","UserMulti","URL"
# Galleries and system libraries
$SkipTemplates = 109,110,111,112,113,114,116,117,119,121,122,123,124,130,140,175,544,550,3100

# =====================================================================================
# Connections
# =====================================================================================
# On-premises: sign in once with a Windows account and test it straight away.
if (-not $SourceOnline) {
    if (-not $SourceCredential) {
        $SourceCredential = Get-Credential -Message "Account that can read $SourceWebUrl (DOMAIN\user)"
    }
    $webArgs = @{ Credential = $SourceCredential; UseBasicParsing = $true; ErrorAction = 'Stop' }
    if ($isHttp) { $webArgs.AllowUnencryptedAuthentication = $true }
    try {
        Invoke-WebRequest -Uri "$SourceWebUrl/_vti_bin/Lists.asmx" @webArgs | Out-Null
        Write-Host "Old-site login OK" -ForegroundColor Green
    }
    catch { Write-Host "Old-site login FAILED: $($_.Exception.Message)" -ForegroundColor Red; return }
}

# SharePoint Online: reuse an open PnP connection to the same site, so you are not asked to
# sign in twice. Otherwise open a new one with -ReturnConnection: it is used only by this
# script and never replaces or closes a connection you opened yourself.
$current = try { Get-PnPConnection -ErrorAction Stop } catch { $null }
function Connect-Site($url) {
    if ($current -and $current.Url.TrimEnd('/') -eq $url) {
        Write-Host "Using the existing PnP connection to $url" -ForegroundColor DarkGray
        return $current
    }
    $a = @{ Url = $url; ClientId = $ClientId; ReturnConnection = $true }
    if ($DeviceLogin) { $a.DeviceLogin = $true } else { $a.Interactive = $true }
    $c = Connect-PnPOnline @a -ErrorAction Stop
    if (-not $c) { throw "no connection returned for $url" }   # never fall back to another connection
    $c
}
try {
    $tgtConn = Connect-Site $TargetSiteUrl
    $srcConn = $null
    if ($SourceOnline) { $srcConn = if ($SourceWebUrl -eq $TargetSiteUrl) { $tgtConn } else { Connect-Site $SourceWebUrl } }
}
catch { Write-Host "SharePoint Online sign-in FAILED: $($_.Exception.Message)" -ForegroundColor Red; return }

New-Item -ItemType Directory -Path $OutputFolder -Force | Out-Null
$OutFile = Join-Path $OutputFolder "Summary.txt"

# =====================================================================================
# Helpers
# =====================================================================================
function Out-Both($text, $colour = "Gray") { Write-Host $text -ForegroundColor $colour; $text | Add-Content $OutFile }

# ---- on-premises (SOAP) ----
function Invoke-OldSoap($web, $action, $inner) {
    $ns   = "http://schemas.microsoft.com/sharepoint/soap/"
    $body = "<?xml version=`"1.0`" encoding=`"utf-8`"?><soap:Envelope xmlns:soap=`"http://schemas.xmlsoap.org/soap/envelope/`"><soap:Body><$action xmlns=`"$ns`">$inner</$action></soap:Body></soap:Envelope>"
    $r = Invoke-WebRequest -Uri "$web/_vti_bin/Lists.asmx" -Method Post @webArgs `
            -ContentType "text/xml; charset=utf-8" -Headers @{ SOAPAction = "$ns$action" } -Body $body
    [xml]$r.Content
}
function Get-OldRows($web, $listId, $fields) {
    $vf = (($fields + "ID","Created","Title","FileRef","FSObjType","File_x0020_Size" | Sort-Object -Unique) |
           ForEach-Object { "<FieldRef Name=`"$_`" />" }) -join ""
    $rows = @(); $next = ""
    do {
        $paging = ""
        if ($next) { $paging = "<Paging ListItemCollectionPositionNext=`"$([System.Security.SecurityElement]::Escape($next))`" />" }
        $x = Invoke-OldSoap $web "GetListItems" ("<listName>$listId</listName>" +
             "<query><Query><OrderBy><FieldRef Name=`"ID`" /></OrderBy></Query></query>" +
             "<viewFields><ViewFields>$vf</ViewFields></viewFields><rowLimit>2000</rowLimit>" +
             "<queryOptions><QueryOptions><DateInUtc>TRUE</DateInUtc><ViewAttributes Scope=`"RecursiveAll`" />" +
             "<IncludeMandatoryColumns>FALSE</IncludeMandatoryColumns>$paging</QueryOptions></queryOptions>")
        $rows += @($x.GetElementsByTagName("z:row"))
        $next  = ($x.GetElementsByTagName("rs:data") | Select-Object -First 1).ListItemCollectionPositionNext
    } while ($next)
    $rows
}

# ---- shared ----
function Remove-IdPrefix($v) { if ("$v" -match "^\d+;#") { ("$v" -split ";#", 2)[1] } else { "$v" } }
function Get-Utc($v) { if ("$v" -eq "") { $null } else { [datetime]::Parse("$v", [cultureinfo]::InvariantCulture, [System.Globalization.DateTimeStyles]::AdjustToUniversal) } }
function Get-RelPath($fileRef, $root) {
    $p = "/" + (Remove-IdPrefix $fileRef).TrimStart("/")
    $r = "/" + "$root".TrimStart("/")
    if ($p.StartsWith($r, [StringComparison]::OrdinalIgnoreCase)) { $p = $p.Substring($r.Length) }
    $p.TrimStart("/").ToLower()
}
function Get-ListKey($created, $title) { "{0:yyyy-MM-dd HH:mm:ss}|{1}" -f $created, "$title".Trim().ToLower() }
function ConvertTo-PlainNote($text) {
    $t = [regex]::Replace("$text", "<[^>]+>", " ")
    $t = [System.Net.WebUtility]::HtmlDecode($t)
    $t = [regex]::Replace($t, "\s+", " ")
    return $t.Trim()
}
# Normalise values so SOAP text and CSOM objects compare fairly
function ConvertFrom-OldValue($v, $type) {
    $s = "$v"
    switch ($type) {
        { $_ -in "Number","Currency","Integer" } { if ($s -eq "") { return "" }; return [math]::Round([double]::Parse(($s -replace "^float;#",""), [cultureinfo]::InvariantCulture), 4).ToString([cultureinfo]::InvariantCulture) }
        "Boolean"     { return [string]($s -in "1","True","TRUE","-1") }
        "DateTime"    { $d = Get-Utc $s; if ($d) { return $d.ToString("yyyy-MM-dd HH:mm") }; return "" }
        { $_ -in "Lookup","User" }           { return (Remove-IdPrefix $s).Trim() }
        { $_ -in "LookupMulti","UserMulti" } { $parts = $s -split ";#"; $out = for ($i = 1; $i -lt $parts.Count; $i += 2) { $parts[$i].Trim() }; return (($out | Where-Object { $_ } | Sort-Object) -join "; ") }
        "MultiChoice" { return ((($s -split ";#") | Where-Object { $_ } | ForEach-Object { $_.Trim() } | Sort-Object) -join "; ") }
        "URL"         { return ($s -split ", ", 2)[0].Trim() }
        "Note"        { return ConvertTo-PlainNote $s }
        default       { return $s.Trim() }
    }
}
function ConvertFrom-NewValue($v, $type) {
    if ($null -eq $v) { return "" }
    switch ($type) {
        { $_ -in "Number","Currency","Integer" } { return [math]::Round([double]$v, 4).ToString([cultureinfo]::InvariantCulture) }
        "Boolean"     { return [string]([bool]$v) }
        "DateTime"    { return ([datetime]$v).ToUniversalTime().ToString("yyyy-MM-dd HH:mm") }
        { $_ -in "Lookup","User" }           { return "$($v.LookupValue)".Trim() }
        { $_ -in "LookupMulti","UserMulti" } { return ((@($v) | ForEach-Object { "$($_.LookupValue)".Trim() } | Where-Object { $_ } | Sort-Object) -join "; ") }
        "MultiChoice" { return ((@($v) | Where-Object { $_ } | ForEach-Object { "$_".Trim() } | Sort-Object) -join "; ") }
        "URL"         { return "$($v.Url)".Trim() }
        "Note"        { return ConvertTo-PlainNote "$v" }
        default       { return "$v".Trim() }
    }
}
function Get-SafeName($s) { ($s -replace '[\\/:*?"<>|]', '_') }

# ---- read a site into one shape ----
# A list:   Title, Id, ItemCount, IsLib
# A column: Name (internal), DisplayName, Type
# An item:  Key, Id, Size (libraries), Values (column name -> plain text)
function Get-SpoLists($conn) {
    @(Get-PnPList -Includes RootFolder -Connection $conn | Where-Object { -not $_.Hidden -and [int]$_.BaseTemplate -notin $SkipTemplates } |
      ForEach-Object { [pscustomobject]@{ Title = $_.Title; Id = $_.Id; ItemCount = $_.ItemCount; IsLib = ([int]$_.BaseType -eq 1) } })
}
function Get-OldLists {
    @((Invoke-OldSoap $SourceWebUrl "GetListCollection" "").GetElementsByTagName("List") |
      Where-Object { $_.Hidden -ne "True" -and [int]$_.ServerTemplate -notin $SkipTemplates } |
      ForEach-Object { [pscustomobject]@{ Title = $_.Title; Id = $_.ID; ItemCount = $_.ItemCount; IsLib = ([int]$_.BaseType -eq 1) } })
}
# Returns @{ Fields = <columns that can be compared>; Root = <library root, server-relative>; AllNames = <every visible column> }
function Get-SpoSchema($list, $conn) {
    $l   = Get-PnPList -Identity $list.Id -Includes RootFolder -Connection $conn
    $all = @(Get-PnPField -List $list.Id -Connection $conn | Where-Object { -not $_.Hidden })
    $f   = @($all | Where-Object { -not $_.ReadOnlyField -and $_.TypeAsString -in $CompareTypes -and $_.InternalName -notin $SkipFields } |
             ForEach-Object { [pscustomobject]@{ Name = $_.InternalName; DisplayName = $_.Title; Type = $_.TypeAsString } })
    @{ Fields = $f; Root = $l.RootFolder.ServerRelativeUrl; AllNames = @($all.InternalName) }
}
function Get-OldSchema($list) {
    $def = (Invoke-OldSoap $SourceWebUrl "GetList" "<listName>$($list.Id)</listName>").GetElementsByTagName("List") | Select-Object -First 1
    $f = @($def.GetElementsByTagName("Field") |
           Where-Object { $_.Name -and $_.Hidden -ne "TRUE" -and $_.ReadOnly -ne "TRUE" -and $_.Type -in $CompareTypes -and $_.Name -notin $SkipFields } |
           ForEach-Object { [pscustomobject]@{ Name = $_.Name; DisplayName = $_.DisplayName; Type = $_.Type } })
    @{ Fields = $f; Root = $def.RootFolder }
}
function Get-SpoItems($list, $conn, $fields, $root) {
    Get-PnPListItem -List $list.Id -PageSize 2000 -Connection $conn | Where-Object { "$($_.FieldValues['FSObjType'])" -ne "1" } | ForEach-Object {
        $i = $_
        $vals = @{}; foreach ($f in $fields) { $vals[$f.Name] = ConvertFrom-NewValue $i[$f.Name] $f.Type }
        [pscustomobject]@{
            Key    = if ($list.IsLib) { Get-RelPath $i["FileRef"] $root } else { Get-ListKey ([datetime]$i["Created"]).ToUniversalTime() $i["Title"] }
            Id     = $i.Id
            Size   = [long]("0" + ("$($i['File_x0020_Size'])" -replace "\D", ""))
            Values = $vals
        }
    }
}
function Get-OldItems($list, $fields, $root) {
    Get-OldRows $SourceWebUrl $list.Id @($fields.Name) | Where-Object { "$($_.ows_FSObjType)" -notmatch "1$" } | ForEach-Object {
        $r = $_
        $vals = @{}; foreach ($f in $fields) { $vals[$f.Name] = ConvertFrom-OldValue ($r.GetAttribute("ows_$($f.Name)")) $f.Type }
        [pscustomobject]@{
            Key    = if ($list.IsLib) { Get-RelPath $r.ows_FileRef $root } else { Get-ListKey (Get-Utc $r.ows_Created) $r.ows_Title }
            Id     = $r.ows_ID
            Size   = [long]("0" + ($r.ows_File_x0020_Size -replace "^\d+;#", "" -replace "\D", ""))
            Values = $vals
        }
    }
}

# =====================================================================================
# Main
# =====================================================================================
"Every list and library, old vs new - $(Get-Date)" | Set-Content $OutFile
Out-Both "OLD: $SourceWebUrl"
Out-Both "NEW: $TargetSiteUrl"

$oldLists = if ($SourceOnline) { Get-SpoLists $srcConn } else { Get-OldLists }
$newLists = Get-SpoLists $tgtConn

# Pair the lists: same title, unless -ListMap gives the new title.
# Lists only on the new site are listed too, unless their title is an old title that -ListMap
# sent elsewhere. -ListTitle keeps a pair when either its old or its new title matches.
$map = @{}; if ($ListMap) { foreach ($k in $ListMap.Keys) { $map["$k"] = "$($ListMap[$k])" } }
foreach ($k in $map.Keys) { if ($k -notin $oldLists.Title) { Out-Both "-ListMap: '$k' was not found on the old site." "Yellow" } }
$pairs = @(foreach ($t in ($oldLists.Title | Sort-Object -Unique)) { [pscustomobject]@{ Old = $t; New = $(if ($map.ContainsKey($t)) { $map[$t] } else { $t }) } })
$pairedNew = @($pairs.New)
$pairs += @(foreach ($t in ($newLists.Title | Sort-Object -Unique)) { if ($t -notin $pairedNew -and $t -notin $oldLists.Title) { [pscustomobject]@{ Old = $null; New = $t } } })
if ($ListTitle) { $pairs = @($pairs | Where-Object { $_.Old -in $ListTitle -or $_.New -in $ListTitle }) }
if (-not $pairs.Count) { Out-Both "No lists to compare. Check -ListTitle and -ListMap." "Yellow" }

$overview = @()
foreach ($p in $pairs) {
    $label = if (-not $p.Old) { $p.New } elseif ($p.Old -eq $p.New) { $p.Old } else { "$($p.Old) -> $($p.New)" }
    $o = if ($p.Old) { $oldLists | Where-Object { $_.Title -eq $p.Old } | Select-Object -First 1 }
    $n = $newLists | Where-Object { $_.Title -eq $p.New } | Select-Object -First 1
    Out-Both "`n----- $label -----" "Yellow"

    if (-not $o) { Out-Both ("  only on the NEW site ({0} items) - not compared" -f $n.ItemCount) "DarkGray"; $overview += [pscustomobject]@{ List = $label; Result = "new site only" }; continue }
    if (-not $n) { Out-Both ("  MISSING ON THE NEW SITE ({0} items on old){1}" -f $o.ItemCount, $(if ($map.ContainsKey($p.Old)) { " - -ListMap points to '$($p.New)'" })) "Red";        $overview += [pscustomobject]@{ List = $label; Result = "MISSING ON NEW" }; continue }

    try {
        $isLib = $o.IsLib

        # ---- columns ----
        $oldSchema = if ($SourceOnline) { Get-SpoSchema $o $srcConn } else { Get-OldSchema $o }
        $newSchema = Get-SpoSchema $n $tgtConn
        $newNames  = @{}; foreach ($name in $newSchema.AllNames) { $newNames[$name] = $true }

        $missingCols = @($oldSchema.Fields | Where-Object { -not $newNames.ContainsKey($_.Name) })
        $cmpFields   = @($oldSchema.Fields | Where-Object { $newNames.ContainsKey($_.Name) })
        if ($missingCols.Count) { Out-Both ("  columns on old, missing on new: {0}" -f (($missingCols | ForEach-Object { "$($_.DisplayName) ($($_.Name))" }) -join ", ")) "Red" }

        # ---- items ----
        $oldItems = @(if ($SourceOnline) { Get-SpoItems $o $srcConn $cmpFields $oldSchema.Root } else { Get-OldItems $o $cmpFields $oldSchema.Root })
        $newItems = @(Get-SpoItems $n $tgtConn $cmpFields $newSchema.Root)

        # Group by match key. Items that share a key are paired in the order they were read
        # (by ID); any left over on one side count as missing or extra, so none are hidden.
        $oldMap = @{}; foreach ($r in $oldItems) { if (-not $oldMap.ContainsKey($r.Key)) { $oldMap[$r.Key] = [System.Collections.Generic.List[object]]::new() }; $oldMap[$r.Key].Add($r) }
        $newMap = @{}; foreach ($i in $newItems) { if (-not $newMap.ContainsKey($i.Key)) { $newMap[$i.Key] = [System.Collections.Generic.List[object]]::new() }; $newMap[$i.Key].Add($i) }
        $dupOld = @($oldMap.Values | Where-Object { $_.Count -gt 1 }).Count
        $dupNew = @($newMap.Values | Where-Object { $_.Count -gt 1 }).Count
        $missing = @(foreach ($k in $oldMap.Keys) { $nc = if ($newMap.ContainsKey($k)) { $newMap[$k].Count } else { 0 }; $oldMap[$k] | Select-Object -Skip $nc })
        $extra   = @(foreach ($k in $newMap.Keys) { $oc = if ($oldMap.ContainsKey($k)) { $oldMap[$k].Count } else { 0 }; $newMap[$k] | Select-Object -Skip $oc })

        # ---- values ----
        $diffs = [System.Collections.Generic.List[object]]::new()
        $diffItems = @{}; $lookupGone = 0
        foreach ($k in $oldMap.Keys) {
            if (-not $newMap.ContainsKey($k)) { continue }
            for ($x = 0; $x -lt [math]::Min($oldMap[$k].Count, $newMap[$k].Count); $x++) {
                $r = $oldMap[$k][$x]; $i = $newMap[$k][$x]
                foreach ($f in $cmpFields) {
                    $ov = $r.Values[$f.Name]; $nv = $i.Values[$f.Name]
                    if ($ov -ceq $nv) { continue }   # case counts: "abc" and "ABC" differ
                    if ($f.Type -in "Lookup","LookupMulti" -and $ov -eq "" -and $nv -ne "") { $lookupGone++; continue }   # linked item removed on old
                    $diffItems["$k#$x"] = $true
                    $diffs.Add([pscustomobject]@{ Key = $k; OldId = $r.Id; NewId = $i.Id; Column = $f.DisplayName; Old = $ov; New = $nv })
                }
                if ($isLib -and $r.Size -ne $i.Size) {
                    $diffItems["$k#$x"] = $true
                    $diffs.Add([pscustomobject]@{ Key = $k; OldId = $r.Id; NewId = $i.Id; Column = "(file size)"; Old = $r.Size; New = $i.Size })
                }
            }
        }

        # ---- report ----
        $matchedCount = $oldItems.Count - $missing.Count
        Out-Both ("  type: {0}   items old={1}  new={2}   matched={3}" -f $(if ($isLib) { "library" } else { "list" }), $oldItems.Count, $newItems.Count, $matchedCount)
        Out-Both ("  on old, missing on new: {0}" -f $missing.Count) $(if ($missing.Count) { "Red" } else { "Green" })
        foreach ($k in ($missing.Key | Sort-Object | Select-Object -First 10)) { Out-Both "     $k" "Red" }
        Out-Both ("  only on new: {0}" -f $extra.Count) $(if ($extra.Count) { "Yellow" } else { "Green" })
        foreach ($k in ($extra.Key | Sort-Object | Select-Object -First 10)) { Out-Both "     $k" "Yellow" }
        Out-Both ("  matched items with different values: {0}" -f $diffItems.Count) $(if ($diffItems.Count) { "Yellow" } else { "Green" })
        foreach ($g in ($diffs | Group-Object Column | Sort-Object Count -Descending)) { Out-Both ("     {0,-30} {1} difference(s)" -f $g.Name, $g.Count) }
        if ($lookupGone) { Out-Both ("  lookups blank on old but filled on new (linked item removed on old - not a problem): {0}" -f $lookupGone) "DarkGray" }
        if ($dupOld -or $dupNew) { Out-Both ("  items sharing the same match key - old: {0}  new: {1} (paired in ID order; check these by hand)" -f $dupOld, $dupNew) "DarkGray" }

        $base = Join-Path $OutputFolder (Get-SafeName $p.Old)   # files are named after the old list
        if ($missing.Count) { $missing | ForEach-Object { [pscustomobject]@{ Key = $_.Key; OldId = $_.Id } } | Export-Csv "$base-MissingOnNew.csv" -Encoding UTF8 }
        if ($extra.Count)   { $extra   | ForEach-Object { [pscustomobject]@{ Key = $_.Key; NewId = $_.Id } } | Export-Csv "$base-OnlyOnNew.csv"    -Encoding UTF8 }
        if ($diffs.Count)   { $diffs | Export-Csv "$base-ValueDifferences.csv" -Encoding UTF8 }

        $result = if ($missing.Count -or $missingCols.Count) { "GAPS" } elseif ($diffItems.Count -or $extra.Count) { "differences" } else { "MATCH" }
        $overview += [pscustomobject]@{ List = $label; Result = $result; Old = $oldItems.Count; New = $newItems.Count; Missing = $missing.Count; Extra = $extra.Count; Different = $diffItems.Count }
    }
    catch {
        Out-Both "  FAILED: $($_.Exception.Message)" "Red"
        $overview += [pscustomobject]@{ List = $label; Result = "FAILED" }
    }
}

# ---- overview ----
Out-Both "`n##### OVERVIEW #####" "Cyan"
$w = [math]::Max(30, ($overview.List | Measure-Object -Property Length -Maximum).Maximum)
foreach ($row in $overview) {
    $col = switch ($row.Result) { "MATCH" { "Green" } "differences" { "Yellow" } "new site only" { "DarkGray" } default { "Red" } }
    Out-Both (("  {0,-$w} {1,-15} old={2,-6} new={3,-6} missing={4,-5} extra={5,-5} different={6}") -f $row.List, $row.Result, $row.Old, $row.New, $row.Missing, $row.Extra, $row.Different) $col
}

Write-Host "`nDone. Report: $OutputFolder" -ForegroundColor Green

# Old site on-premises:
# .\Compare-SharePointLists.ps1 -SourceWebUrl https://sharepoint.contoso.local/sites/Projects -TargetSiteUrl https://contoso.sharepoint.com/sites/Projects -ClientId <your-app-client-id>
# Old site on SharePoint Online, one list renamed in the move:
# .\Compare-SharePointLists.ps1 -SourceOnline -SourceWebUrl https://contoso.sharepoint.com/sites/OldProjects -TargetSiteUrl https://contoso.sharepoint.com/sites/Projects -ClientId <your-app-client-id> -ListMap @{ 'Project Tracker' = 'Projects' }
```
[!INCLUDE [More about PnP PowerShell](../../site/docs/includes/MORE-PNPPS.md)]

***

## Source Credit

Sample first appeared on [TenantCraft SharePoint toolkit](https://github.com/gcr81/tenantcraft-sharepoint-toolkit/tree/main/scripts/migration-checks/Compare-SharePointLists)

## Contributors

| Author(s) |
|-----------|
| [Geri Crroj](https://github.com/gcr81) |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-compare-lists-after-migration" aria-hidden="true" />
