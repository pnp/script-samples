# Convert a classic calendar to a modern list with calendar views

## Summary

Classic SharePoint calendars (Events lists, template 106) never get the modern list experience, and migration tools such as SPMT and ShareGate bring them across as classic calendars. The modern calendar view only works on a custom list.

This script builds a new custom list beside the old calendar and copies everything a user would miss:

- the columns, with the same internal names
- every public view, with calendar views turned into modern calendar views that keep their own filters
- the form layout: column order, hidden and required settings, and the header, body and footer JSON
- the events in a date window (default: the last 12 months), with attachments and the original Created, Modified, Created By and Modified By values

![Example Screenshot](assets/example.png)

Two details took the most time to get right. Calendar view queries carry a `DateRangesOverlap` clause that breaks a modern calendar view, so the script strips it and keeps the rest of the filter. All-day events are stored at midnight UTC, so copied as-is they show on the previous day anywhere west of UTC; the script asks SharePoint for the site's time zone and shifts them to midnight there, so it does not matter where you run it from.

The old calendar is only read, never changed. The script is safe to run again: a hidden `SourceItemID` column tracks copied items, and anything already created is skipped. Run it with `-WhatIf` first to see the columns and views it would create. On a remote machine, add `-DeviceLogin` to sign in with a code.

Not covered: recurring series (custom lists have no recurrence, so the script prints each series for you to re-create), managed metadata, and the calendar-only Recurrence, Free/Busy and Facilities columns.

You need your own Entra ID app registration for PnP PowerShell (`Register-PnPEntraIDAppForInteractiveLogin`), Site Owner on the site, and Site Collection Admin if you want to keep Created By and Modified By.

> [!Note]
> Needs Site Owner on the site, and Site Collection Admin to keep Created By and Modified By. Run it with `-WhatIf` first. The old calendar is never changed.

# [PnP PowerShell](#tab/pnpps)

```powershell
<#
.SYNOPSIS
    Converts a classic SharePoint Online calendar (Events list) into a modern custom list
    with modern calendar views.

.DESCRIPTION
    Classic calendars (Events lists, template 106) do not get the modern list experience.
    This script builds a NEW custom list next to the old calendar and:

      1. Creates the custom list (GenericList).
      2. Recreates the columns with the same internal names.
      3. Recreates every public view. Classic calendar views become modern calendar views,
         and each view keeps its own filter.
      4. Copies the form layout: column order, hidden/required settings and the
         form header/body/footer JSON.
      5. Copies items in a date window, with attachments and the original
         Created / Modified / Created By / Modified By values.

    The source calendar is only read. Nothing in it is changed or deleted.
    The script is re-runnable: an existing list, columns, views and already-copied items
    are skipped (a hidden SourceItemID column tracks what was copied).

    Recurring series are listed at the end but not copied, because custom lists have no
    recurrence. Re-create those by hand or as separate items.

    Run with -WhatIf first to see what would be created without changing anything.

.PARAMETER SiteUrl
    Full URL of the site that holds the calendar, e.g. https://contoso.sharepoint.com/sites/Operations

.PARAMETER SourceList
    Title, URL or ID of the classic calendar.

.PARAMETER ClientId
    Application (client) ID of YOUR Entra ID app registration for PnP PowerShell
    (delegated permissions, interactive sign-in). See the README for a one-line setup.
    Not used when the script reuses an existing connection to -SiteUrl; that connection
    keeps its own app and account.

.PARAMETER NewListTitle
    Title of the new list. Default: "<source title> - Modern".

.PARAMETER FromDate
    Oldest event to copy. Default: one year ago.

.PARAMETER ToDate
    Newest event to copy. Default: end of today.

.PARAMETER SkipItems
    Build the list, columns, views and form only. Copy no items.

.PARAMETER SkipAttachments
    Copy items but not their attachments.

.PARAMETER TimeZoneId
    Only needed to override the site's time zone, which keeps all-day events on the right
    day. Default: the site's own regional setting, read from SharePoint. Example value:
    "Pacific Standard Time".

.PARAMETER DeviceLogin
    Sign in with a device code instead of a browser pop-up. Use it on a server or over a
    remote session: the script prints a code, you enter it at https://login.microsoft.com/device
    on any signed-in browser. If you are already connected to -SiteUrl with Connect-PnPOnline,
    the script reuses that connection and asks for nothing.

.EXAMPLE
    .\Convert-CalendarToModernList.ps1 -SiteUrl https://contoso.sharepoint.com/sites/Operations `
        -SourceList "Team Calendar" -ClientId 00000000-0000-0000-0000-000000000000 -WhatIf

.EXAMPLE
    .\Convert-CalendarToModernList.ps1 -SiteUrl https://contoso.sharepoint.com/sites/Operations `
        -SourceList "Team Calendar" -ClientId 00000000-0000-0000-0000-000000000000 -FromDate 2025-01-01

.NOTES
    Author  : Geri Crroj, TenantCraft
    License : MIT
    Requires: PnP.PowerShell 2.x or later (tested on 3.4.1). PnP 3.x needs PowerShell 7.4+.
    Rights  : Site Owner on the site (Full Control). Keeping Created By / Modified By needs
              Site Collection Admin.
    Test on a copy of the site first. Provided as-is, without warranty.
#>
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)][string]$SiteUrl,
    [Parameter(Mandatory)][string]$SourceList,
    [Parameter(Mandatory)][string]$ClientId,
    [string]$NewListTitle,
    [datetime]$FromDate = (Get-Date).Date.AddYears(-1),
    [datetime]$ToDate   = (Get-Date).Date.AddDays(1),
    [switch]$SkipItems,
    [switch]$SkipAttachments,
    [string]$TimeZoneId,
    [switch]$DeviceLogin
)

#Requires -Modules PnP.PowerShell

# Check -TimeZoneId now, before anything is created on the site.
if ($TimeZoneId) {
    try { $null = [TimeZoneInfo]::FindSystemTimeZoneById($TimeZoneId) }
    catch { Write-Host "Unknown -TimeZoneId '$TimeZoneId'. Example: 'Pacific Standard Time'." -ForegroundColor Red; return }
}

# How this script is laid out
#   Settings  - which column types to skip
#   Helpers   - three small functions used by the steps
#   Step 1    - read the old calendar
#   Step 2    - create the new list (or stop here under -WhatIf)
#   Step 3    - columns
#   Step 4    - views
#   Step 5    - form layout
#   Step 6    - items and attachments
#   Summary   - anything you need to fix by hand
#
# Every write is wrapped in $PSCmdlet.ShouldProcess(...), which is what makes -WhatIf work.

# =====================================================================================
# Settings
# =====================================================================================

# Calendar-only or system column types. A custom list can't hold them, so they are skipped.
$skipTypes = 'Recurrence','CrossProjectLink','Facilities','FreeBusy','Overbook','Computed','Guid',
             'TaxonomyFieldType','TaxonomyFieldTypeMulti','ContentTypeId','Attachments','File','ModStat','Counter','WorkflowStatus'

# Columns every new list already has.
$skipNames = 'Title','ContentType','Attachments'

# Problems collected along the way and printed in the summary.
$warnings  = [System.Collections.Generic.List[string]]::new()

# =====================================================================================
# Helpers
# =====================================================================================

# Takes a column from the old list and returns XML that can create the same column
# on the new list. The old XML holds IDs and storage details that belong to the old
# list; SharePoint rejects the copy if they stay, so they are removed.
function Get-CleanFieldXml($f) {
    # "All Day Event" is a calendar-only type. A Yes/No column holds the same value.
    if ($f.TypeAsString -eq 'AllDayEvent') {
        return "<Field Type='Boolean' Name='$($f.InternalName)' StaticName='$($f.InternalName)' DisplayName='$([System.Security.SecurityElement]::Escape($f.Title))'><Default>0</Default></Field>"
    }
    [xml]$x = $f.SchemaXml
    $n = $x.DocumentElement
    foreach ($a in 'ID','SourceID','ColName','ColName2','RowOrdinal','RowOrdinal2','Version','WebId',
                   'Sealed','FromBaseType','Filterable','FilterableNoRecurrence') {
        if ($n.HasAttribute($a)) { $n.RemoveAttribute($a) }
    }
    # Only calculated columns need their list of referenced columns.
    if ($f.TypeAsString -ne 'Calculated') {
        foreach ($c in @($n.SelectNodes('FieldRefs'))) { [void]$n.RemoveChild($c) }
    }
    $n.SetAttribute('StaticName', $f.InternalName)
    return $n.OuterXml
}

# Classic calendar views filter with <DateRangesOverlap>, which only works on Events lists.
# This removes that clause and keeps any other filter the view had (e.g. Category = Training).
function Remove-DateRangesOverlap([string]$q) {
    if (-not $q) { return '' }
    try {
        [xml]$x = "<r>$q</r>"
        foreach ($d in @($x.SelectNodes('//DateRangesOverlap'))) {
            $p = $d.ParentNode
            if ($p.Name -in 'And', 'Or') {
                # <And>DateRangesOverlap + other filter</And>  ->  other filter
                $keep = @($p.ChildNodes | Where-Object { -not [object]::ReferenceEquals($_, $d) })[0]
                [void]$p.ParentNode.ReplaceChild($keep, $p)
            } else {
                [void]$p.ParentNode.RemoveChild($p)
            }
        }
        return $x.DocumentElement.InnerXml
    } catch { return '' }
}

# Midnight of a given day in the SITE's time zone, as UTC. Asks SharePoint itself
# (RegionalSettings/TimeZone/utcToLocalTime), so it is right even when the computer running
# the script is in another time zone. Results are cached per day.
$script:siteMidnight = @{}
function Get-SiteOffset([datetime]$utc) {
    # Site clock minus UTC at the given moment.
    $iso = $utc.ToString('yyyy-MM-ddTHH:mm:ssZ')
    $r = Invoke-PnPSPRestMethod -Url "/_api/web/RegionalSettings/TimeZone/utcToLocalTime(@d)?@d='$iso'"
    if (-not $r -or -not $r.value) { throw "SharePoint did not return the site time. Use -TimeZoneId instead." }
    # The value is the site's local clock. Drop any Z or offset so .NET does not convert it.
    $text  = ([string]$r.value) -replace '(Z|[+-]\d{2}:\d{2})$', ''
    $local = [datetime]::Parse($text, [Globalization.CultureInfo]::InvariantCulture, [Globalization.DateTimeStyles]::None)
    return [datetime]::SpecifyKind($local, 'Unspecified') - [datetime]::SpecifyKind($utc, 'Unspecified')
}
function Get-SiteMidnightUtc([datetime]$day) {
    $key = $day.ToString('yyyy-MM-dd')
    if (-not $script:siteMidnight.ContainsKey($key)) {
        $midnight = [datetime]::SpecifyKind($day.Date, [DateTimeKind]::Utc)
        # First guess from the offset at noon, then check the offset at that guess.
        # The second step matters on the days the clocks change.
        $guess = $midnight - (Get-SiteOffset $midnight.AddHours(12))
        $script:siteMidnight[$key] = $midnight - (Get-SiteOffset $guess)
    }
    return $script:siteMidnight[$key]
}

# Turns a value read from the old item into something CSOM can write to the new item.
# People and lookups are copied by ID, which works because both lists are on the same site.
# $tz is $null unless -TimeZoneId was given; then the site's own time zone is used.
function ConvertTo-WritableValue($val, [string]$type, [string]$name, [bool]$allDay, [TimeZoneInfo]$tz) {
    switch ($type) {
        'User' {
            $u = New-Object Microsoft.SharePoint.Client.FieldUserValue; $u.LookupId = $val.LookupId
            return $u
        }
        'UserMulti' {
            return [Microsoft.SharePoint.Client.FieldUserValue[]]@($val | ForEach-Object {
                $u = New-Object Microsoft.SharePoint.Client.FieldUserValue; $u.LookupId = $_.LookupId; $u })
        }
        'Lookup' {
            $l = New-Object Microsoft.SharePoint.Client.FieldLookupValue; $l.LookupId = $val.LookupId
            return $l
        }
        'LookupMulti' {
            return [Microsoft.SharePoint.Client.FieldLookupValue[]]@($val | ForEach-Object {
                $l = New-Object Microsoft.SharePoint.Client.FieldLookupValue; $l.LookupId = $_.LookupId; $l })
        }
        'URL' {
            $l = New-Object Microsoft.SharePoint.Client.FieldUrlValue; $l.Url = $val.Url; $l.Description = $val.Description
            return $l
        }
        'MultiChoice' { return [string[]]@($val) }
        'DateTime' {
            # Calendars store all-day events at midnight UTC. Written as-is into a normal
            # date column, they would show on the previous day west of UTC. Shift them
            # to midnight in the site's time zone instead.
            if ($allDay -and $name -in 'EventDate', 'EndDate') {
                if ($tz) { return [TimeZoneInfo]::ConvertTimeToUtc([datetime]::SpecifyKind($val, [DateTimeKind]::Unspecified), $tz) }
                # Keep the time of day (all-day end times are 23:59), shifted to the site's day.
                return (Get-SiteMidnightUtc $val) + $val.TimeOfDay
            }
            return $val
        }
        default { return $val }
    }
}

# =====================================================================================
# Connect
# =====================================================================================
# Reuse a connection to the same site if there is one, so you are not asked to sign in twice.
$current = try { Get-PnPConnection -ErrorAction Stop } catch { $null }
$ownConnection = $true
if ($current -and $current.Url.TrimEnd('/') -eq $SiteUrl.TrimEnd('/')) {
    Write-Host "Using the existing PnP connection to $SiteUrl (its own app and account)" -ForegroundColor DarkGray
    $ownConnection = $false   # leave it open for whoever opened it
} elseif ($DeviceLogin) {
    Connect-PnPOnline -Url $SiteUrl -ClientId $ClientId -DeviceLogin
} else {
    Connect-PnPOnline -Url $SiteUrl -ClientId $ClientId -Interactive
}
$ctx = Get-PnPContext   # needed for the CSOM calls in step 6

# =====================================================================================
Write-Host "`n=== 1. Source list ===" -ForegroundColor Cyan
# =====================================================================================
$src = Get-PnPList -Identity $SourceList -Includes EnableAttachments, Description, ContentTypes -ErrorAction SilentlyContinue
if (-not $src) { Write-Host "Source list '$SourceList' not found." -ForegroundColor Red; if ($ownConnection) { Disconnect-PnPOnline }; return }
$srcFields = Get-PnPField -List $src
Write-Host "Source : $($src.Title)  (template $($src.BaseTemplate), $($src.ItemCount) items)" -ForegroundColor Green
if ($src.BaseTemplate -ne 106) {
    Write-Host "Note   : this is not a classic Events list (template 106). Continuing anyway." -ForegroundColor Yellow
}

if (-not $NewListTitle) { $NewListTitle = "$($src.Title) - Modern" }
$newUrl = "Lists/" + ($NewListTitle -replace '[^A-Za-z0-9]', '')

$toCreate = $srcFields | Where-Object {
    -not $_.Hidden -and
    ($_.ReadOnlyField -eq $false -or $_.TypeAsString -eq 'Calculated') -and
    $skipNames -notcontains $_.InternalName
}
# calculated columns last (they reference the others)
$toCreate = @($toCreate | Where-Object TypeAsString -ne 'Calculated') + @($toCreate | Where-Object TypeAsString -eq 'Calculated')

# =====================================================================================
Write-Host "`n=== 2. Create custom list ===" -ForegroundColor Cyan
# =====================================================================================
$new = Get-PnPList -Identity $NewListTitle -ErrorAction SilentlyContinue
if ($new) {
    Write-Host "Exists : $NewListTitle (re-using)" -ForegroundColor Yellow
} elseif ($PSCmdlet.ShouldProcess($NewListTitle, "Create custom list at $newUrl")) {
    New-PnPList -Title $NewListTitle -Url $newUrl -Template GenericList | Out-Null
    $new = Get-PnPList -Identity $NewListTitle
    Write-Host "Created: $NewListTitle  ($newUrl)" -ForegroundColor Green
} else {
    # -WhatIf with no target list yet: show the plan and stop.
    Write-Host "`nWould create these columns:" -ForegroundColor Cyan
    $toCreate | Where-Object { $skipTypes -notcontains $_.TypeAsString } |
        ForEach-Object { Write-Host ("  {0} [{1}]" -f $_.Title, $_.TypeAsString) }
    $views = Get-PnPView -List $src | Where-Object { -not $_.Hidden -and -not $_.PersonalView }
    Write-Host "Would create these views:" -ForegroundColor Cyan
    $views | ForEach-Object { Write-Host ("  {0} [{1}]" -f $_.Title, $_.ViewType) }
    if ($ownConnection) { Disconnect-PnPOnline }
    return
}
if ($PSCmdlet.ShouldProcess($NewListTitle, 'Match attachments setting and description')) {
    Set-PnPList -Identity $new -EnableAttachments $src.EnableAttachments -Description $src.Description | Out-Null
}

# =====================================================================================
Write-Host "`n=== 3. Columns ===" -ForegroundColor Cyan
# =====================================================================================
# Keep the same internal names as the old list, and add each column to the list's form.
$addOpts = [Microsoft.SharePoint.Client.AddFieldOptions](
    [int][Microsoft.SharePoint.Client.AddFieldOptions]::AddFieldInternalNameHint -bor
    [int][Microsoft.SharePoint.Client.AddFieldOptions]::AddToDefaultContentType)

$existing = (Get-PnPField -List $new).InternalName
foreach ($f in $toCreate) {
    if ($skipTypes -contains $f.TypeAsString) {
        Write-Host ("Skip   : {0} [{1}] - type not supported in a custom list" -f $f.Title, $f.TypeAsString) -ForegroundColor DarkGray
        continue
    }
    if ($existing -contains $f.InternalName) { Write-Host "Exists : $($f.Title)" -ForegroundColor Yellow; continue }
    if (-not $PSCmdlet.ShouldProcess($f.Title, 'Add column')) { continue }
    try {
        [void]$new.Fields.AddFieldAsXml((Get-CleanFieldXml $f), $false, $addOpts)
        Invoke-PnPQuery
        Write-Host ("Added  : {0} [{1}]" -f $f.Title, $f.TypeAsString) -ForegroundColor Green
    } catch {
        Write-Host ("FAILED : {0} [{1}] - {2}" -f $f.Title, $f.TypeAsString, $_.Exception.Message) -ForegroundColor Red
        $warnings.Add("Column '$($f.Title)' not created - add it by hand.")
    }
}

if ($PSCmdlet.ShouldProcess('Title', 'Match label and required setting')) {
    $srcTitle = $srcFields | Where-Object InternalName -eq 'Title'
    Set-PnPField -List $new -Identity 'Title' -Values @{ Title = $srcTitle.Title; Required = $srcTitle.Required } | Out-Null
}

# Hidden tracking column so re-runs never duplicate items
if ($existing -notcontains 'SourceItemID' -and $PSCmdlet.ShouldProcess('SourceItemID', 'Add hidden tracking column')) {
    [void]$new.Fields.AddFieldAsXml("<Field Type='Number' Name='SourceItemID' StaticName='SourceItemID' DisplayName='SourceItemID' Decimals='0' Indexed='TRUE' ShowInNewForm='FALSE' ShowInEditForm='FALSE' ShowInDisplayForm='FALSE' />", $false, [Microsoft.SharePoint.Client.AddFieldOptions]::AddFieldInternalNameHint)
    Invoke-PnPQuery
}

$newFields     = Get-PnPField -List $new
$newFieldNames = $newFields.InternalName

# =====================================================================================
Write-Host "`n=== 4. Views ===" -ForegroundColor Cyan
# =====================================================================================
# Read the views with REST: one call returns each view's type, filter and columns.
$select   = "Title,ViewType,ViewQuery,ViewData,RowLimit,Paged,DefaultView,Hidden,PersonalView"
$srcViews = (Invoke-PnPSPRestMethod -Url "/_api/web/lists(guid'$($src.Id)')/views?`$select=$select&`$expand=ViewFields").value
$newViews = (Get-PnPView -List $new).Title
$defaultView = $null

foreach ($v in $srcViews) {
    if ($v.Hidden -or $v.PersonalView -or [string]::IsNullOrWhiteSpace($v.Title)) { continue }
    if ($v.DefaultView) { $defaultView = $v.Title }
    if ($newViews -contains $v.Title) { Write-Host "Exists : $($v.Title)" -ForegroundColor Yellow; continue }
    if (-not $PSCmdlet.ShouldProcess($v.Title, "Add view ($($v.ViewType))")) { continue }

    $vf = $v.ViewFields.Items
    if ($vf.results) { $vf = $vf.results }

    try {
        if ($v.ViewType -eq 'CALENDAR') {
            # classic calendar view -> modern calendar view
            $titleField = 'Title'
            if ($v.ViewData -match 'Name="([^"]+)"\s+Type="CalendarMonthTitle"') {
                if ($newFieldNames -contains $Matches[1]) { $titleField = $Matches[1] }
            }
            $body = @{
                parameters = @{
                    '__metadata'       = @{ type = 'SP.ViewCreationInformation' }
                    Title              = $v.Title
                    ViewFields         = @{ '__metadata' = @{ type = 'Collection(Edm.String)' }; results = @('EventDate', 'EndDate', $titleField) }
                    ViewTypeKind       = 1
                    ViewType2          = 'MODERNCALENDAR'
                    ViewData           = "<FieldRef Name=`"$titleField`" Type=`"CalendarMonthTitle`" /><FieldRef Name=`"$titleField`" Type=`"CalendarWeekTitle`" /><FieldRef Name=`"$titleField`" Type=`"CalendarDayTitle`" />"
                    CalendarViewStyles = '<CalendarViewStyle Title="Day" Type="day" Template="CalendarViewdayChrome" Sequence="1" Default="FALSE" /><CalendarViewStyle Title="Week" Type="week" Template="CalendarViewweekChrome" Sequence="2" Default="FALSE" /><CalendarViewStyle Title="Month" Type="month" Template="CalendarViewmonthChrome" Sequence="3" Default="TRUE" />'
                    Query              = (Remove-DateRangesOverlap ([string]$v.ViewQuery))
                    Paged              = $true
                    PersonalView       = $false
                    RowLimit           = 0
                }
            }
            # Must be a plain string: a piped ConvertTo-Json result gets mangled by Invoke-PnPSPRestMethod
            $body = "$($body | ConvertTo-Json -Depth 6 -Compress)"
            Invoke-PnPSPRestMethod -Method Post -Url "/_api/web/lists(guid'$($new.Id)')/Views/Add" -ContentType "application/json;odata=verbose" -Content $body | Out-Null
            Write-Host "Added  : $($v.Title)  (modern calendar)" -ForegroundColor Green
        }
        else {
            $fields = @($vf | Where-Object { $newFieldNames -contains $_ })
            if ($fields.Count -eq 0) { $fields = @('LinkTitle', 'EventDate', 'EndDate') }
            $query = [string]$v.ViewQuery
            if ($query -match 'DateRangesOverlap|RecurrenceID') {
                # "Current Events" style filter: recurrence fields don't exist in a custom list
                $query = "<Where><Geq><FieldRef Name='EndDate' /><Value Type='DateTime'><Today /></Value></Geq></Where><OrderBy><FieldRef Name='EventDate' /></OrderBy>"
            }
            $p = @{ List = $new; Title = $v.Title; Fields = $fields; RowLimit = [int]$v.RowLimit }
            if ($query)   { $p.Query = $query }
            if ($v.Paged) { $p.Paged = $true }
            Add-PnPView @p | Out-Null
            Write-Host "Added  : $($v.Title)" -ForegroundColor Green
        }
    } catch {
        Write-Host "FAILED : $($v.Title) - $($_.Exception.Message)" -ForegroundColor Red
        $warnings.Add("View '$($v.Title)' not created - add it by hand.")
    }
}

if ($defaultView -and $PSCmdlet.ShouldProcess($defaultView, 'Set as default view')) {
    try {
        Set-PnPView -List $new -Identity $defaultView -Values @{ DefaultView = $true } | Out-Null
        Write-Host "Default: $defaultView" -ForegroundColor Green
    } catch { $warnings.Add("Could not set '$defaultView' as the default view.") }
}

# =====================================================================================
Write-Host "`n=== 5. Form (column order, hidden fields, form JSON) ===" -ForegroundColor Cyan
# =====================================================================================
if ($PSCmdlet.ShouldProcess($NewListTitle, 'Copy form layout')) {
    try {
        $srcCt  = $src.ContentTypes | Where-Object { $_.StringId -notlike '0x0120*' } | Select-Object -First 1
        $newCts = Get-PnPProperty -ClientObject $new -Property ContentTypes
        $newCt  = $newCts | Where-Object { $_.StringId -notlike '0x0120*' } | Select-Object -First 1
        Get-PnPProperty -ClientObject $srcCt -Property FieldLinks | Out-Null
        Get-PnPProperty -ClientObject $newCt -Property FieldLinks | Out-Null

        $newLinks = @($newCt.FieldLinks | ForEach-Object Name)
        $order    = @($srcCt.FieldLinks | ForEach-Object Name | Where-Object { $newLinks -contains $_ })
        $order   += @($newLinks | Where-Object { $order -notcontains $_ })
        $newCt.FieldLinks.Reorder([string[]]$order)

        foreach ($fl in $newCt.FieldLinks) {
            $s = $srcCt.FieldLinks | Where-Object Name -eq $fl.Name
            if ($s -and $fl.Name -ne 'SourceItemID') { $fl.Hidden = $s.Hidden; $fl.Required = $s.Required }
        }
        $newCt.Update($false)
        Invoke-PnPQuery
        Write-Host "Column order + hidden/required settings copied" -ForegroundColor Green

        try {
            $fmt = Get-PnPProperty -ClientObject $srcCt -Property ClientFormCustomFormatter
            if ($fmt) {
                $newCt.ClientFormCustomFormatter = $fmt
                $newCt.Update($false)
                Invoke-PnPQuery
                Write-Host "Form header/body/footer JSON copied" -ForegroundColor Green
            } else {
                Write-Host "No form JSON on the source form" -ForegroundColor DarkGray
            }
        } catch { $warnings.Add("Form JSON not copied - paste it by hand via Edit form > Configure layout.") }
    } catch {
        Write-Host "FAILED : $($_.Exception.Message)" -ForegroundColor Red
        $warnings.Add("Form layout not copied.")
    }
}

# =====================================================================================
Write-Host "`n=== 6. Items  ($($FromDate.ToString('yyyy-MM-dd')) to $($ToDate.ToString('yyyy-MM-dd'))) ===" -ForegroundColor Cyan
# =====================================================================================
if (-not $SkipItems) {
    $tz      = if ($TimeZoneId) { [TimeZoneInfo]::FindSystemTimeZoneById($TimeZoneId) } else { $null }
    Write-Host ("All-day events use: {0}" -f $(if ($tz) { "$TimeZoneId (from -TimeZoneId)" } else { "the site's time zone" })) -ForegroundColor DarkGray
    $fromUtc = $FromDate.ToUniversalTime()
    $toUtc   = $ToDate.ToUniversalTime()

    # column map: internal name -> type (only writable columns that exist in the new list)
    $map = foreach ($f in $toCreate) {
        $t = $newFields | Where-Object InternalName -eq $f.InternalName
        if ($t -and -not $t.ReadOnlyField) { [pscustomobject]@{ Name = $f.InternalName; Type = $f.TypeAsString } }
    }

    $done = @(Get-PnPListItem -List $new -PageSize 500 -Fields 'SourceItemID' | ForEach-Object { [int]$_['SourceItemID'] })
    $all  = Get-PnPListItem -List $src -PageSize 500

    $copied = 0; $skipped = 0; $failed = 0; $recurring = @()
    $metaWarned = $false
    $badFields  = @()

    foreach ($it in $all) {
        $start = $it['EventDate']
        $end   = $it['EndDate']; if (-not $end) { $end = $start }
        if (-not $start -or $start -gt $toUtc -or $end -lt $fromUtc) { continue }

        if ($it['fRecurrence'] -eq $true) {
            $recurring += [pscustomobject]@{ ID = $it.Id; Title = $it['Title']; Start = $start }
            continue
        }
        if ($done -contains $it.Id) { $skipped++; continue }
        if (-not $PSCmdlet.ShouldProcess("#$($it.Id) $($it['Title'])", 'Copy item')) { continue }

        try {
            $allDay = ($it['fAllDayEvent'] -eq $true)
            $vals = [ordered]@{}
            foreach ($m in $map) {
                if ($badFields -contains $m.Name) { continue }
                $val = $it[$m.Name]
                if ($null -eq $val) { continue }
                if ($val -is [array] -and $val.Count -eq 0) { continue }
                if ($val -is [string] -and $val -eq '') { continue }
                $vals[$m.Name] = ConvertTo-WritableValue $val $m.Type $m.Name $allDay $tz
            }

            # Attempt 1: everything in one request
            $n = $null
            try {
                $n = $new.AddItem((New-Object Microsoft.SharePoint.Client.ListItemCreationInformation))
                $n['Title']        = $it['Title']
                $n['SourceItemID'] = $it.Id
                foreach ($k in $vals.Keys) { $n[$k] = $vals[$k] }
                $n.Update()
                $ctx.Load($n)
                Invoke-PnPQuery
            } catch {
                # Attempt 2: create the item, then one column at a time to find the column SharePoint rejects
                $n = $new.AddItem((New-Object Microsoft.SharePoint.Client.ListItemCreationInformation))
                $n['Title']        = $it['Title']
                $n['SourceItemID'] = $it.Id
                $n.Update()
                $ctx.Load($n)
                Invoke-PnPQuery
                foreach ($k in @($vals.Keys)) {
                    try {
                        $n[$k] = $vals[$k]
                        $n.Update()
                        Invoke-PnPQuery
                    } catch {
                        $badFields += $k
                        Write-Host ("  Column '{0}' rejected ({1}) - skipped from here on" -f $k, $_.Exception.Message) -ForegroundColor Yellow
                    }
                }
            }

            # Keep the original Created / Modified / Created By / Modified By
            try {
                $a = New-Object Microsoft.SharePoint.Client.FieldUserValue; $a.LookupId = $it['Author'].LookupId
                $e = New-Object Microsoft.SharePoint.Client.FieldUserValue; $e.LookupId = $it['Editor'].LookupId
                $n['Created'] = $it['Created']; $n['Modified'] = $it['Modified']; $n['Author'] = $a; $n['Editor'] = $e
                $n.UpdateOverwriteVersion()
                Invoke-PnPQuery
            } catch {
                if (-not $metaWarned) { $warnings.Add("Created/Modified details could not be kept on some items (needs Site Collection Admin)."); $metaWarned = $true }
            }

            if (-not $SkipAttachments -and $it['Attachments'] -eq $true) {
                $atts = Get-PnPProperty -ClientObject $it -Property AttachmentFiles
                foreach ($att in $atts) {
                    $stream = Get-PnPFile -Url $att.ServerRelativeUrl -AsMemoryStream
                    Add-PnPListItemAttachment -List $new -Identity $n.Id -FileName $att.FileName -Stream $stream | Out-Null
                }
            }
            $copied++
            Write-Host ("Copied : #{0}  {1}" -f $it.Id, $it['Title']) -ForegroundColor Green
        } catch {
            $failed++
            Write-Host ("FAILED : #{0}  {1} - {2}" -f $it.Id, $it['Title'], $_.Exception.Message) -ForegroundColor Red
        }
    }

    Write-Host "`nCopied: $copied   Already there: $skipped   Failed: $failed" -ForegroundColor White
    foreach ($b in ($badFields | Select-Object -Unique)) { $warnings.Add("Column '$b' values were NOT copied (SharePoint rejected them).") }
    if ($recurring.Count -gt 0) {
        Write-Host "`nRecurring series NOT copied (custom lists have no recurrence) - re-create by hand:" -ForegroundColor Yellow
        $recurring | Sort-Object Start | Format-Table ID, Title, Start -AutoSize
    }
} else {
    Write-Host "Skipped (-SkipItems)" -ForegroundColor DarkGray
}

# =====================================================================================
Write-Host "`n=== Summary ===" -ForegroundColor Cyan
# =====================================================================================
Write-Host "New list: $($SiteUrl.TrimEnd('/'))/$newUrl" -ForegroundColor Green
if ($warnings.Count -gt 0) {
    Write-Host "Check these:" -ForegroundColor Yellow
    $warnings | ForEach-Object { Write-Host "  - $_" -ForegroundColor Yellow }
} else {
    Write-Host "No warnings." -ForegroundColor Green
}

if ($ownConnection) { Disconnect-PnPOnline }

# Preview first, changes nothing:
# .\Convert-CalendarToModernList.ps1 -SiteUrl https://contoso.sharepoint.com/sites/Operations -SourceList "Team Calendar" -ClientId <your-app-client-id> -WhatIf
# Then run it:
# .\Convert-CalendarToModernList.ps1 -SiteUrl https://contoso.sharepoint.com/sites/Operations -SourceList "Team Calendar" -ClientId <your-app-client-id> -FromDate 2025-01-01
```
[!INCLUDE [More about PnP PowerShell](../../site/docs/includes/MORE-PNPPS.md)]

***

## Source Credit

Sample first appeared on [TenantCraft SharePoint toolkit](https://github.com/gcr81/tenantcraft-sharepoint-toolkit/tree/main/scripts/calendars/Convert-CalendarToModernList)

## Contributors

| Author(s) |
|-----------|
| [Geri Crroj](https://github.com/gcr81) |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-convert-classic-calendar-to-modern-list" aria-hidden="true" />
