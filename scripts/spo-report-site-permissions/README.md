# Report who has access to what in SharePoint sites

## Summary

Before you switch on AI search or an AI assistant, with or without Microsoft 365 Copilot, it helps to know who can open what. This script reads the permissions of one or more SharePoint sites and writes them to one CSV file. You see where inheritance is broken, what is open to everyone, which sharing links exist and which guests have access.

For each site you name, the script reports:

- The site itself, and every list and library that is not hidden. A list or library that inherits its permissions from the site gets one row with `Inheritance` Inherited, so you see every list.
- With `-IncludeFoldersAndFiles`: every folder, file and list item that has its own (unique) permissions.
- Who has access and with which permission level: SharePoint groups, people, Microsoft Entra security groups, Microsoft 365 groups, Everyone and Everyone except external users.
- The members of each SharePoint group, one per row.
- Sharing links. SharePoint creates a group for each link. The report shows it with `GrantedToType` SharingLink and the kind of link, for example OrganizationEdit, in `Note`.
- Guests from outside your organization, in the column `External`.

Each row is one object, one principal, one permission level and one member. After the CSV file is written, the console shows a short summary for each site: objects with unique permissions, grants to Everyone or Everyone except external users, sharing link groups, direct user grants outside groups, external users, and Limited Access grants left out.

The script is read only. It does not change any permission, group, file, list or setting.

### What the report does not cover

- Subsites are not followed. Run the script again with the subsite URL. Direct subsites are listed in the console as not included.
- Members of Microsoft Entra security groups and Microsoft 365 groups are not expanded. Such a grant gets one row with `Note` "group members not expanded".
- Site collection administrators can open everything, but they are not a permission grant, so they are not in the CSV. `Get-PnPSiteCollectionAdmin` lists them.
- SharePoint only returns folders, files and items that the signed-in account can see. For a complete report, run the script as a site collection administrator.
- Limited Access rows are left out unless you use `-IncludeLimitedAccess`.
- `External` is True when the sign-in name shows a guest (`#ext#` or `urn:spo:guest`). For members of SharePoint groups the script also checks the guest flags SharePoint keeps on each user. For a permission granted directly to a person these flags cannot be read, so there the sign-in name is the only check.

### Prerequisites

- [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell), version 7.4 or later. Windows PowerShell 5.1 does not run this script.
- [PnP PowerShell](https://pnp.github.io/powershell/) 3.x. The script was written for version 3.5.0.
- An Entra ID app registration for PnP PowerShell interactive login, with the delegated SharePoint permission `AllSites.FullControl` and admin consent. See below.
- Sign in as a site owner (Full Control) or as a site collection administrator. For a complete report, use a site collection administrator.

#### Why the app needs AllSites.FullControl

SharePoint shows permissions only to an account with the Enumerate Permissions right. Of the default permission levels Read, Contribute, Edit, Design and Full Control, only Full Control has it ([Permission levels in SharePoint](https://learn.microsoft.com/sharepoint/understanding-permission-levels)). With a delegated permission, an app can only do what both you and the app are allowed to do, so the app registration needs the delegated SharePoint permission `AllSites.FullControl` as well. In our tests, with an app that had only `AllSites.Read`, and with an app that had `AllSites.Read` and `AllSites.Manage`, SharePoint refused with "Attempted to perform an unauthorized operation." The script then names the missing permission.

`AllSites.FullControl` lets the app do everything that you can do on the sites. This script uses it only to read. If you already have an app with `AllSites.Read` for other scripts, keep it as it is and register a second app for this script, for example:

```powershell
Register-PnPEntraIDAppForInteractiveLogin -ApplicationName "PnP permissions report" -Tenant contoso.onmicrosoft.com -SharePointDelegatePermissions "AllSites.FullControl"
```

Replace `contoso.onmicrosoft.com` with your tenant name. When the command finishes, it shows the Application (client) ID. The script asks for that ID.

### How to use

Save the script as `Get-SharePointPermissionsReport.ps1` and run it with your site address and the client ID of your app registration. The script signs in to each site with `Connect-PnPOnline -Url <site> -ClientId <client id> -Interactive`.

```powershell
.\Get-SharePointPermissionsReport.ps1 -SiteUrls "https://contoso.sharepoint.com/sites/Contoso" -ClientId "00000000-0000-0000-0000-000000000000"
```

Two sites, including folders, files and items with unique permissions:

```powershell
.\Get-SharePointPermissionsReport.ps1 -SiteUrls "https://contoso.sharepoint.com/sites/Contoso","https://contoso.sharepoint.com/sites/Projects" -ClientId "00000000-0000-0000-0000-000000000000" -IncludeFoldersAndFiles -OutputPath .\contoso-permissions.csv
```

Without `-OutputPath`, the CSV file is saved in the current folder as `sharepoint-permissions-report-yyyyMMdd-HHmm.csv`.

| Parameter | What it does |
|-----------|--------------|
| `-SiteUrls` | One or more site URLs, for example `https://contoso.sharepoint.com/sites/Contoso`. You can also give several URLs in one text, separated by commas. This is what you get when you start the script with `pwsh -File` from cmd or Task Scheduler. |
| `-ClientId` | Client ID of your own Entra ID app registration for PnP PowerShell. |
| `-OutputPath` | Path of the CSV file. The folder must exist. The script checks this before it reads anything. An existing file with the same name is replaced. |
| `-IncludeFoldersAndFiles` | Also report folders, files and list items that have unique permissions. Off by default, because the script then reads every item in every visible list and library: one request for every 2,000 items, then two requests for every 25 objects with unique permissions, and one request the first time each SharePoint group is seen. The unique permission flag comes with each page of items. |
| `-IncludeLimitedAccess` | Keep rows whose permission level is Limited Access. SharePoint adds Limited Access by itself when someone gets access to a single file or folder further down, so these rows are usually noise. By default they are left out and counted in the console summary. With this switch they are in the CSV, but the console counts of grants to Everyone, of direct user grants and of external users still leave them out. |

### Output

One CSV file with these columns:

| Column | Values |
|--------|--------|
| `SiteUrl` | The site URL |
| `ObjectType` | Site, List, Library, Folder, File, Item |
| `ObjectTitle`, `ObjectUrl` | The object |
| `Inheritance` | Unique, Inherited |
| `GrantedTo` | The SharePoint group, person, group or sharing link group that has the permission |
| `GrantedToType` | SharePointGroup, User, SecurityGroup, Microsoft365Group, EveryoneExceptExternal, Everyone, SharingLink, Other |
| `PermissionLevel` | For example Full Control, Edit, Read |
| `Member`, `MemberLogin` | A member of the SharePoint group, or the principal itself |
| `MemberType` | User, SecurityGroup, Microsoft365Group, EveryoneExceptExternal, Everyone, Other |
| `External` | True or False |
| `Note` | For example the kind of sharing link, "group members not expanded", "empty group", or what could not be read |

If something cannot be read, the CSV says so too: a site that was skipped (for example because it was not found or you cannot read its permissions) gets one row with `ObjectType` Site, the URL as you gave it, and `Note` "skipped:" with the reason. Lists, folders, files, items and groups that could not be read get a row with a `Note` as well.

Exit code, useful when another script or a scheduled task runs this one:

- 0: the CSV file was written, and everything was read.
- 2: the CSV file was written, but the report is not complete: a site was skipped, or a list, folder, file, item or group could not be read. The console summary ends with a warning that says what is missing.
- 1: nothing could be read, or no CSV file was written: the output folder does not exist, the file could not be written, or no site could be read. When no site could be read, the CSV file is still written, with one "skipped" row for each site.

### What to check first in the result

- `GrantedToType` or `MemberType` Everyone or EveryoneExceptExternal: content that everyone in your organization can open. A grant on the site also applies to every list and library with `Inheritance` Inherited.
- `GrantedToType` SharingLink: a file or folder shared with a link. The kind of link is in `Note`.
- `External` True: a guest from outside your organization.
- `GrantedToType` User: access given to a person directly, not through a group. Such grants are easy to forget when someone changes role or leaves.
- `Inheritance` Unique: an object with its own permissions. Here access can differ from the site.
- `Note` "group members not expanded": a Microsoft Entra security group or Microsoft 365 group. The people in it are not in the file.

# [PnP PowerShell](#tab/pnpps)

```powershell
#Requires -Version 7.4

<#
.SYNOPSIS
    Read-only report of who has access to what in one or more SharePoint sites.

.DESCRIPTION
    Before you switch on AI search or an AI assistant, it helps to know who can open what.
    This script reads the permissions of each site you name and writes them to one CSV file.

    For each site the script reads:
    - The site itself (the web at the URL you give).
    - Every list and library that is not hidden. A list or library with its own (unique)
      permissions gets one row for each grant. A list or library that inherits its
      permissions gets one row with Inheritance = Inherited, so you see every list.
    - With -IncludeFoldersAndFiles: every folder, file and list item with unique permissions.

    Each CSV row is one object, one principal, one permission level and one member.
    Members of SharePoint groups are listed one per row. Sharing links show up as
    GrantedToType SharingLink, with the link kind (for example OrganizationEdit) in Note.

    After the CSV is written, the console shows a short summary for each site.

    The script is read only. It does not change any permission, group, file, list or setting.

    What the report does not cover:
    - Subsites are not followed. Run the script again with the subsite URL. Direct subsites
      are listed in the console as not included.
    - Members of Microsoft Entra security groups and Microsoft 365 groups are not expanded.
      Such a grant gets one row with Note "group members not expanded".
    - Site collection administrators can open everything, but they are not a permission
      grant, so they are not in the CSV. Get-PnPSiteCollectionAdmin lists them.
    - SharePoint only returns folders, files and items that the signed-in account can see.
      For a complete report, run the script as a site collection administrator.
    - Limited Access rows are left out unless you use -IncludeLimitedAccess.
    - External is True when the sign-in name shows a guest (#ext# or urn:spo:guest). For members
      of SharePoint groups the script also checks the guest flags SharePoint keeps on each user.
      For a permission granted directly to a person these flags cannot be read, so there the
      sign-in name is the only check.

    If something cannot be read, the CSV says so too. Each of these gets a row with a Note: a site
    that was skipped (for example because it was not found or you cannot read its permissions;
    one row with ObjectType Site, the URL as you gave it, and Note "skipped:" with the reason),
    a site whose lists could not be listed, a list or library that could not be read, a list whose
    folders and files could not all be read, a folder, file or item whose permissions could not
    be read, and a group whose members could not be read.

.PARAMETER SiteUrls
    One or more site URLs, for example https://contoso.sharepoint.com/sites/Contoso.
    You can also give several URLs in one text, separated by commas. This is what you get when
    you start the script with pwsh -File from cmd or Task Scheduler.

.PARAMETER ClientId
    Client ID of your own Entra ID app registration for PnP PowerShell.

.PARAMETER OutputPath
    Path of the CSV file. Default: sharepoint-permissions-report-yyyyMMdd-HHmm.csv in the
    current folder. The folder must exist. The script checks this before it reads anything.
    An existing file with the same name is replaced.

.PARAMETER IncludeFoldersAndFiles
    Also report folders, files and list items that have unique permissions.
    Off by default, because the script then reads every item in every visible list and library.
    Cost: one request for every 2,000 items. The unique permission flag comes with each page,
    so this also works on lists above the 5,000 item list view threshold. Then two requests
    for every 25 objects with unique permissions, and one request the first time each
    SharePoint group is seen. A library with 100,000 files needs at least 50 requests.

.PARAMETER IncludeLimitedAccess
    Keep rows whose permission level is Limited Access. SharePoint adds Limited Access by itself
    when someone gets access to a single file or folder further down, so these rows are
    usually noise. By default they are left out and counted in the console summary.
    With this switch they are in the CSV, but the console counts of grants to Everyone, of
    direct user grants and of external users still leave them out.

.EXAMPLE
    .\Get-SharePointPermissionsReport.ps1 -SiteUrls "https://contoso.sharepoint.com/sites/Contoso" -ClientId "00000000-0000-0000-0000-000000000000"

    Reports the site and every visible list and library of the Contoso site.

.EXAMPLE
    .\Get-SharePointPermissionsReport.ps1 -SiteUrls "https://contoso.sharepoint.com/sites/Contoso","https://contoso.sharepoint.com/sites/Projects" -ClientId "00000000-0000-0000-0000-000000000000" -IncludeFoldersAndFiles -OutputPath .\contoso-permissions.csv

    Reports two sites, including folders, files and items with unique permissions.

.EXAMPLE
    .\Get-SharePointPermissionsReport.ps1 -SiteUrls "https://contoso.sharepoint.com/sites/Contoso" -ClientId "00000000-0000-0000-0000-000000000000" -Verbose

    Shows each step, so you can see where a problem starts. PnP PowerShell then also prints its own
    "Cmdlet execution" lines.

.OUTPUTS
    One CSV file with these columns:
    SiteUrl, ObjectType (Site, List, Library, Folder, File, Item), ObjectTitle, ObjectUrl,
    Inheritance (Unique, Inherited), GrantedTo, GrantedToType (SharePointGroup, User,
    SecurityGroup, Microsoft365Group, EveryoneExceptExternal, Everyone, SharingLink, Other),
    PermissionLevel, Member, MemberLogin, MemberType (User, SecurityGroup, Microsoft365Group,
    EveryoneExceptExternal, Everyone, Other), External (True or False), Note.

.NOTES
    Requirements:
    - PowerShell 7.4 or later and PnP.PowerShell 3.x (written for 3.5.0).
    - An Entra ID app registration for PnP PowerShell interactive login, with the delegated
      SharePoint permission AllSites.FullControl and admin consent. If you do not have one,
      see Register-PnPEntraIDAppForInteractiveLogin.
    - Sign in as a site owner (Full Control) or as a site collection administrator.
      With less, SharePoint does not let you read permissions, and the script stops that
      site with a message.

    Exit code (useful when another script or a scheduled task runs this one):
    - 0: the CSV file was written, and everything was read.
    - 2: the CSV file was written, but the report is not complete: a site was skipped, or a
      list, folder, file, item or group could not be read. The console summary ends with a
      warning that says what is missing.
    - 1: nothing could be read, or no CSV file was written: the output folder does not exist,
      the file could not be written, or no site could be read. When no site could be read,
      the CSV file is still written, with one "skipped" row for each site.
#>
[CmdletBinding()]
param (
    [Parameter(Mandatory = $true, HelpMessage = "One or more site URLs, for example https://contoso.sharepoint.com/sites/Contoso")]
    [string[]]$SiteUrls,

    [Parameter(Mandatory = $true, HelpMessage = "Client ID of your Entra ID app registration for PnP PowerShell")]
    [string]$ClientId,

    [Parameter(Mandatory = $false)]
    [string]$OutputPath = (Join-Path (Get-Location) ("sharepoint-permissions-report-{0}.csv" -f (Get-Date -Format "yyyyMMdd-HHmm"))),

    [switch]$IncludeFoldersAndFiles,

    [switch]$IncludeLimitedAccess
)

# ---------------------------------------------------------------------------------------------
# Helper functions. They only read. Classification and row building use plain property access,
# so they work the same on SharePoint objects and on test data.
# ---------------------------------------------------------------------------------------------

function Get-SafeValue {
    # Returns a property value, or $null if SharePoint did not load it (instead of an exception).
    param([object]$Object, [string]$Name)
    if ($null -eq $Object) { return $null }
    if ($Object.PSObject.Methods['IsPropertyAvailable']) {
        # SharePoint client object: scalar properties and child objects are checked differently.
        if ($Object.IsPropertyAvailable($Name) -or $Object.IsObjectPropertyInstantiated($Name)) { return $Object.$Name }
        return $null
    }
    if ($Object -is [System.Collections.IDictionary]) { return $Object[$Name] }
    $property = $Object.PSObject.Properties[$Name]
    if ($property) { return $property.Value }
    return $null
}

function Get-ErrorText {
    # One short line from an error: the innermost message, without a stack trace.
    param([object]$ErrorObject)
    $exception = if ($ErrorObject -is [System.Management.Automation.ErrorRecord]) { $ErrorObject.Exception } else { $ErrorObject }
    $message = ''
    while ($null -ne $exception) {
        if ($exception.Message) { $message = [string]$exception.Message }
        $exception = $exception.InnerException
    }
    if (-not $message -and $ErrorObject) { $message = [string]$ErrorObject }
    $firstLine = ($message -split "`r?`n")[0].Trim()
    if ($firstLine.Length -gt 300) { $firstLine = $firstLine.Substring(0, 300) }
    return $firstLine
}

function Test-AccessDenied {
    # True if the error means "you are not allowed to read this".
    param([object]$ErrorObject)
    $exception = if ($ErrorObject -is [System.Management.Automation.ErrorRecord]) { $ErrorObject.Exception } else { $ErrorObject }
    while ($null -ne $exception) {
        if ($exception.GetType().FullName -eq 'Microsoft.SharePoint.Client.ServerUnauthorizedAccessException') { return $true }
        # PnP passes the server message on in a plain System.Exception, so the text is checked too.
        if ([string]$exception.Message -match 'unauthorized|access denied|access is denied|E_ACCESSDENIED|0x80070005|\(401\)|\(403\)|forbidden') { return $true }
        $exception = $exception.InnerException
    }
    return $false
}

function Test-NotFound {
    # True if the error means "there is no site at this address".
    param([object]$ErrorObject)
    $exception = if ($ErrorObject -is [System.Management.Automation.ErrorRecord]) { $ErrorObject.Exception } else { $ErrorObject }
    while ($null -ne $exception) {
        if ([string]$exception.Message -match '"NotFound"|\(404\)|\b404 \(Not Found\)|status code is 404') { return $true }
        $exception = $exception.InnerException
    }
    return $false
}

function ConvertTo-PrincipalTypeName {
    # SharePoint PrincipalType as text. Accepts the enum value or its number.
    param([object]$Value)
    $text = [string]$Value
    if ($text -match '^\d+$') {
        switch ([int]$text) {
            1 { return 'User' }
            2 { return 'DistributionList' }
            4 { return 'SecurityGroup' }
            8 { return 'SharePointGroup' }
            default { return 'Other' }
        }
    }
    return $text
}

function Get-PrincipalKind {
    # GrantedToType for a principal. Login name patterns are checked first, because
    # Everyone, Everyone except external users and Microsoft 365 groups are security group
    # principals in SharePoint.
    param([object]$PrincipalType, [string]$LoginName, [string]$Title)
    $login = [string]$LoginName
    if ($login -match 'spo-grid-all-users') { return 'EveryoneExceptExternal' }
    if ($login.StartsWith('c:0(.s|true', [System.StringComparison]::OrdinalIgnoreCase)) { return 'Everyone' }
    if ($login -match 'federateddirectoryclaimprovider') { return 'Microsoft365Group' }
    switch (ConvertTo-PrincipalTypeName $PrincipalType) {
        'SharePointGroup' {
            if (([string]$Title).StartsWith('SharingLinks.', [System.StringComparison]::OrdinalIgnoreCase) -or
                $login.StartsWith('SharingLinks.', [System.StringComparison]::OrdinalIgnoreCase)) { return 'SharingLink' }
            return 'SharePointGroup'
        }
        'User' { return 'User' }
        'SecurityGroup' { return 'SecurityGroup' }
    }
    if ($login.StartsWith('c:0t.c|tenant|', [System.StringComparison]::OrdinalIgnoreCase)) { return 'SecurityGroup' }
    return 'Other'
}

function Test-ExternalPrincipal {
    # True for guests: #ext# in the login name, a SharePoint guest login, or a guest flag on the user.
    param([string]$LoginName, [object]$Principal)
    if ($LoginName -match '#ext#' -or $LoginName -match 'urn(%3a|:)spo(%3a|:)guest') { return $true }
    foreach ($name in 'IsShareByEmailGuestUser', 'IsEmailAuthenticationGuestUser') {
        if ((Get-SafeValue $Principal $name) -eq $true) { return $true }
    }
    return $false
}

function Format-LoginName {
    # "i:0#.f|membership|anna@contoso.com" becomes "anna@contoso.com". Other logins stay as they are.
    param([string]$LoginName, [string]$Email)
    $prefix = 'i:0#.f|membership|'
    $login = [string]$LoginName
    if ($login.StartsWith($prefix, [System.StringComparison]::OrdinalIgnoreCase)) { $login = $login.Substring($prefix.Length) }
    if (-not $login) { $login = [string]$Email }
    return $login
}

function Test-LimitedAccessLevel {
    # Limited Access (RoleTypeKind Guest, 1) and Web-Only Limited Access (RoleTypeKind RestrictedGuest, 9).
    # RoleTypeKind does not depend on the site language. The CSOM in PnP.PowerShell 3.5.0 gives the name,
    # an older CSOM may give the number. The English level name is only the fallback.
    param([object]$Binding)
    $kind = [string](Get-SafeValue $Binding 'RoleTypeKind')
    $name = [string](Get-SafeValue $Binding 'Name')
    return ($kind -in 'Guest', '1', 'RestrictedGuest', '9' -or $name -match 'Limited Access')
}

function Get-SharingLinkKind {
    # "SharingLinks.<item id>.OrganizationEdit.<link id>" gives "OrganizationEdit".
    param([string]$Title)
    $parts = ([string]$Title).Split('.')
    if ($parts.Count -ge 3) { return $parts[2] }
    return ''
}

function Join-Note {
    param([Parameter(ValueFromRemainingArguments = $true)][string[]]$Parts)
    return (@($Parts | Where-Object { $_ }) -join '; ')
}

function ConvertTo-ReportRow {
    param(
        [hashtable]$Target,
        [string]$Inheritance,
        [string]$GrantedTo = '',
        [string]$GrantedToType = '',
        [string]$PermissionLevel = '',
        [string]$Member = '',
        [string]$MemberLogin = '',
        [string]$MemberType = '',
        [string]$External = '',
        [string]$Note = ''
    )
    [PSCustomObject]@{
        SiteUrl         = $Target.SiteUrl
        ObjectType      = $Target.ObjectType
        ObjectTitle     = $Target.ObjectTitle
        ObjectUrl       = $Target.ObjectUrl
        Inheritance     = $Inheritance
        GrantedTo       = $GrantedTo
        GrantedToType   = $GrantedToType
        PermissionLevel = $PermissionLevel
        Member          = $Member
        MemberLogin     = $MemberLogin
        MemberType      = $MemberType
        External        = $External
        Note            = $Note
    }
}

function ConvertTo-MemberInfo {
    # Member columns for one principal: a group member, or the principal of a direct grant.
    param([object]$Principal, [string]$ExtraNote = '')
    $title = [string](Get-SafeValue $Principal 'Title')
    $login = [string](Get-SafeValue $Principal 'LoginName')
    $kind = Get-PrincipalKind -PrincipalType (Get-SafeValue $Principal 'PrincipalType') -LoginName $login -Title $title
    if ($kind -in 'SharePointGroup', 'SharingLink') { $kind = 'Other' }
    $note = if ($kind -in 'SecurityGroup', 'Microsoft365Group') { 'group members not expanded' } else { '' }
    return @{
        Member      = $title
        MemberLogin = Format-LoginName -LoginName $login -Email ([string](Get-SafeValue $Principal 'Email'))
        MemberType  = $kind
        External    = [string](Test-ExternalPrincipal -LoginName $login -Principal $Principal)
        Note        = Join-Note $ExtraNote $note
    }
}

function Initialize-SiteStat {
    param([string]$SiteUrl)
    $ignoreCase = [System.StringComparer]::OrdinalIgnoreCase
    return @{
        SiteUrl              = $SiteUrl
        SiteTitle            = ''
        Stopped              = $false
        StopReason           = ''
        ListsVisible         = 0
        ListsRead            = 0
        ListsNotListed       = ''
        ListsFailed          = [System.Collections.Generic.List[string]]::new()
        UniqueByType         = [ordered]@{ Site = 0; List = 0; Library = 0; Folder = 0; File = 0; Item = 0 }
        EveryoneGrants       = 0
        EveryoneObjects      = [System.Collections.Generic.List[string]]::new()
        SharingLinkGroups    = [System.Collections.Generic.HashSet[string]]::new($ignoreCase)
        DirectUserGrants     = [System.Collections.Generic.HashSet[string]]::new($ignoreCase)
        ExternalUsers        = [System.Collections.Generic.HashSet[string]]::new($ignoreCase)
        LimitedAccessLeftOut = 0
        GroupsUnreadable     = [System.Collections.Generic.HashSet[string]]::new($ignoreCase)
        ObjectsUnreadable    = [System.Collections.Generic.List[string]]::new()
        ItemListsFailed      = [System.Collections.Generic.List[string]]::new()
        Subsites             = [System.Collections.Generic.List[string]]::new()
        Errors               = [System.Collections.Generic.List[string]]::new()
        RowsCollected        = 0
    }
}

function Test-SiteIncomplete {
    # True if the site was read, but some part of it could not be read.
    param([hashtable]$Stats)
    return ($Stats.ListsNotListed -or $Stats.ListsFailed.Count -gt 0 -or $Stats.ItemListsFailed.Count -gt 0 -or
        $Stats.ObjectsUnreadable.Count -gt 0 -or $Stats.GroupsUnreadable.Count -gt 0)
}

function Write-ErrorCount {
    # Every caught error goes through here: a warning now, and a line in the summary later.
    param([hashtable]$Stats, [string]$Where, [string]$Message)
    $Stats.Errors.Add("${Where}: $Message")
    Write-Warning "${Where}: $Message"
}

function Get-GroupMemberResult {
    # Members of one SharePoint group, read once per site and cached by group id.
    param([object]$GroupId, [string]$GroupTitle, [hashtable]$State)
    $key = [string]$GroupId
    if (-not $State.MemberCache.ContainsKey($key)) {
        Write-Verbose "    Reading members of SharePoint group '$GroupTitle' (id $GroupId)"
        try {
            $users = @(& $State.MemberReader $GroupId)
            $State.MemberCache[$key] = @{ Ok = $true; Members = $users }
            Write-Verbose "    Group '$GroupTitle': $($users.Count) members"
        }
        catch {
            $message = Get-ErrorText $_
            $State.MemberCache[$key] = @{ Ok = $false; Members = @(); Error = $message }
            [void]$State.Stats.GroupsUnreadable.Add($GroupTitle)
            Write-ErrorCount -Stats $State.Stats -Where "Members of SharePoint group '$GroupTitle'" -Message $message
        }
    }
    return $State.MemberCache[$key]
}

function Get-GrantRow {
    # Rows for the role assignments of one object with unique permissions.
    param([hashtable]$Target, [object[]]$RoleAssignments, [hashtable]$State)
    $stats = $State.Stats
    foreach ($assignment in $RoleAssignments) {
        $principal = $assignment.Member
        $title = [string](Get-SafeValue $principal 'Title')
        $login = [string](Get-SafeValue $principal 'LoginName')
        $principalId = Get-SafeValue $principal 'Id'
        $kind = Get-PrincipalKind -PrincipalType (Get-SafeValue $principal 'PrincipalType') -LoginName $login -Title $title
        if ($kind -eq 'SharingLink') { [void]$stats.SharingLinkGroups.Add("$principalId|$title") }

        $levels = [System.Collections.Generic.List[hashtable]]::new()
        foreach ($binding in $assignment.RoleDefinitionBindings) {
            $levelName = [string](Get-SafeValue $binding 'Name')
            $isLimited = Test-LimitedAccessLevel $binding
            if ($isLimited -and -not $State.IncludeLimitedAccess) {
                $stats.LimitedAccessLeftOut++
                Write-Verbose ("    Left out: '{0}' has '{1}' (RoleTypeKind {2}) on '{3}'" -f $title, $levelName, (Get-SafeValue $binding 'RoleTypeKind'), $Target.ObjectTitle)
                continue
            }
            $levels.Add(@{ Name = $levelName; Limited = $isLimited })
        }
        if ($levels.Count -eq 0) { continue }

        $linkKind = if ($kind -eq 'SharingLink') { Get-SharingLinkKind $title } else { '' }
        $members = [System.Collections.Generic.List[hashtable]]::new()
        if ($kind -in 'SharePointGroup', 'SharingLink') {
            $result = Get-GroupMemberResult -GroupId $principalId -GroupTitle $title -State $State
            if (-not $result.Ok) {
                $members.Add(@{ Member = ''; MemberLogin = ''; MemberType = ''; External = ''; Note = (Join-Note $linkKind 'members could not be read') })
            }
            elseif ($result.Members.Count -eq 0) {
                $members.Add(@{ Member = ''; MemberLogin = ''; MemberType = ''; External = ''; Note = (Join-Note $linkKind 'empty group') })
            }
            else {
                foreach ($user in $result.Members) { $members.Add((ConvertTo-MemberInfo -Principal $user -ExtraNote $linkKind)) }
            }
        }
        else {
            $members.Add((ConvertTo-MemberInfo -Principal $principal))
        }

        foreach ($level in $levels) {
            foreach ($m in $members) {
                $row = ConvertTo-ReportRow -Target $Target -Inheritance 'Unique' -GrantedTo $title -GrantedToType $kind -PermissionLevel $level.Name `
                    -Member $m.Member -MemberLogin $m.MemberLogin -MemberType $m.MemberType -External $m.External -Note $m.Note
                # Limited Access rows (kept only with -IncludeLimitedAccess) are not counted as grants to
                # Everyone, as direct user grants or as external users. The browser tool counts the same way.
                if (-not $level.Limited) {
                    if ($kind -eq 'User') { [void]$stats.DirectUserGrants.Add("$($Target.ObjectUrl)|$($m.MemberLogin)") }
                    if ($m.External -eq 'True') { [void]$stats.ExternalUsers.Add($m.MemberLogin) }
                    if ($kind -in 'Everyone', 'EveryoneExceptExternal' -or $m.MemberType -in 'Everyone', 'EveryoneExceptExternal') {
                        $stats.EveryoneGrants++
                        if (-not $stats.EveryoneObjects.Contains($Target.ObjectTitle)) { $stats.EveryoneObjects.Add($Target.ObjectTitle) }
                    }
                }
                $row
            }
        }
    }
}

function Get-ObjectRow {
    # All rows for one object: one Inherited row, or the grant rows of an object with unique permissions.
    param([hashtable]$Target, [bool]$HasUniquePermissions, [object[]]$RoleAssignments, [hashtable]$State)
    if (-not $HasUniquePermissions) {
        return (ConvertTo-ReportRow -Target $Target -Inheritance 'Inherited')
    }
    $State.Stats.UniqueByType[$Target.ObjectType]++
    $rows = @(Get-GrantRow -Target $Target -RoleAssignments $RoleAssignments -State $State)
    if ($rows.Count -eq 0) {
        # Keep the object visible even when nothing is left to show.
        $note = if (@($RoleAssignments).Count -eq 0) { 'no permission grants' } else { 'only Limited Access grants, left out' }
        $rows = @(ConvertTo-ReportRow -Target $Target -Inheritance 'Unique' -Note $note)
    }
    return $rows
}

function Read-RoleAssignment {
    # Loads RoleAssignments, Member and RoleDefinitionBindings for a batch of objects
    # (site, list or items) with two read requests in total.
    param([object]$Context, [object[]]$Objects)
    $collections = 0
    foreach ($object in $Objects) {
        if (-not $object.RoleAssignments.AreItemsAvailable) { $Context.Load($object.RoleAssignments); $collections++ }
    }
    if ($collections -gt 0) { Invoke-PnPQuery -ErrorAction Stop }
    $assignments = 0
    foreach ($object in $Objects) {
        foreach ($assignment in $object.RoleAssignments) {
            $Context.Load($assignment.Member)
            $Context.Load($assignment.RoleDefinitionBindings)
            $assignments++
        }
    }
    if ($assignments -gt 0) { Invoke-PnPQuery -ErrorAction Stop }
    Write-Verbose "    Read $assignments role assignments on $(@($Objects).Count) objects"
}

function Get-ItemTarget {
    # SiteUrl, ObjectType, ObjectTitle and ObjectUrl for a folder, file or list item.
    param([object]$Item, [hashtable]$ListTarget, [object]$List, [string]$Authority)
    $values = $Item.FieldValues
    $id = Get-SafeValue $Item 'Id'
    if ($null -eq $id) { $id = $values['ID'] }
    $isFolder = ([string]$values['FSObjType']) -eq '1' -or ([string](Get-SafeValue $Item 'FileSystemObjectType')) -eq 'Folder'
    $objectType = if ($isFolder) { 'Folder' } elseif ($ListTarget.ObjectType -eq 'Library') { 'File' } else { 'Item' }
    if ($objectType -eq 'Item') {
        $title = [string]$values['Title']
        if (-not $title) { $title = "Item $id" }
        $form = [string](Get-SafeValue $List 'DefaultDisplayFormUrl')
        if (-not $form) { $form = $List.RootFolder.ServerRelativeUrl + '/DispForm.aspx' }
        $url = $Authority + $form + '?ID=' + $id
    }
    else {
        $title = [string]$values['FileLeafRef']
        $url = $Authority + [string]$values['FileRef']
    }
    return @{ SiteUrl = $ListTarget.SiteUrl; ObjectType = $objectType; ObjectTitle = $title; ObjectUrl = $url }
}

function Get-ListItemRow {
    # Level 2: folders, files and items with unique permissions in one list or library.
    param([object]$List, [hashtable]$ListTarget, [string]$Authority, [object]$Context, [hashtable]$State)
    $stats = $State.Stats
    $unique = [System.Collections.Generic.List[object]]::new()
    $seen = 0
    Write-Verbose "  $($List.Title): reading items in pages of $($State.PageSize)"
    try {
        Get-PnPListItem -List $List -PageSize $State.PageSize -Fields 'FileRef', 'FileLeafRef', 'FSObjType', 'Title' -Includes 'HasUniqueRoleAssignments' -ErrorAction Stop |
            ForEach-Object {
                $seen++
                if ($seen % $State.PageSize -eq 0) { Write-Verbose "  $($List.Title): $seen items read, $($unique.Count) with unique permissions so far" }
                if ($_.HasUniqueRoleAssignments) { $unique.Add($_) }
            }
    }
    catch {
        $message = Get-ErrorText $_
        $stats.ItemListsFailed.Add($List.Title)
        Write-ErrorCount -Stats $stats -Where "Items in '$($List.Title)' (read $seen before the error)" -Message $message
        # A row in the CSV too, so the file itself shows that this list was not read in full.
        $listInheritance = if (Get-SafeValue $List 'HasUniqueRoleAssignments') { 'Unique' } else { 'Inherited' }
        ConvertTo-ReportRow -Target $ListTarget -Inheritance $listInheritance -Note "folders, files and items could not all be read ($seen read before the error): $message"
    }
    Write-Verbose "  $($List.Title): $seen items read, $($unique.Count) with unique permissions"

    for ($i = 0; $i -lt $unique.Count; $i += $State.BatchSize) {
        $batch = $unique.GetRange($i, [Math]::Min($State.BatchSize, $unique.Count - $i))
        $readable = $batch
        try {
            Read-RoleAssignment -Context $Context -Objects $batch.ToArray()
        }
        catch {
            # One unreadable object fails the whole batch. Read the batch again one by one.
            Write-Verbose "    Batch of $($batch.Count) failed ($(Get-ErrorText $_)). Reading them one by one."
            $readable = [System.Collections.Generic.List[object]]::new()
            foreach ($item in $batch) {
                try {
                    Read-RoleAssignment -Context $Context -Objects @($item)
                    $readable.Add($item)
                }
                catch {
                    $target = Get-ItemTarget -Item $item -ListTarget $ListTarget -List $List -Authority $Authority
                    $message = Get-ErrorText $_
                    $stats.ObjectsUnreadable.Add($target.ObjectUrl)
                    Write-ErrorCount -Stats $stats -Where "Permissions of '$($target.ObjectUrl)'" -Message $message
                    ConvertTo-ReportRow -Target $target -Inheritance 'Unique' -Note "permissions could not be read: $message"
                }
            }
        }
        foreach ($item in $readable) {
            $target = Get-ItemTarget -Item $item -ListTarget $ListTarget -List $List -Authority $Authority
            Get-ObjectRow -Target $target -HasUniquePermissions $true -RoleAssignments @($item.RoleAssignments) -State $State
        }
    }
}

function Write-StopMessage {
    # A site that is skipped: the message in the console, and one row in the CSV, so that the file
    # itself shows that this site is not in it. The row has the URL as given, ObjectType Site and
    # Note "skipped: <reason>"; the other columns are empty.
    param([hashtable]$Stats, [string]$Message, [string]$Reason, [System.Collections.Generic.List[object]]$Report)
    $Stats.Stopped = $true
    $Stats.StopReason = $Message
    Write-Host $Message -ForegroundColor Red
    if ($null -ne $Report) {
        $target = @{ SiteUrl = $Stats.SiteUrl; ObjectType = 'Site'; ObjectTitle = ''; ObjectUrl = '' }
        $report.Add((ConvertTo-ReportRow -Target $target -Inheritance '' -Note "skipped: $Reason"))
    }
}

function Write-SiteSummary {
    param([hashtable]$Stats, [bool]$LimitedAccessIncluded, [bool]$CsvWritten)
    Write-Host ""
    $titlePart = if ($Stats.SiteTitle) { " ($($Stats.SiteTitle))" } else { '' }
    Write-Host "Site: $($Stats.SiteUrl)$titlePart" -ForegroundColor Green
    if ($Stats.Stopped) {
        Write-Host "  Skipped. $($Stats.StopReason)" -ForegroundColor Red
        return
    }
    $byType = ($Stats.UniqueByType.GetEnumerator() | ForEach-Object { "$($_.Key) $($_.Value)" }) -join ', '
    $everyoneNames = @($Stats.EveryoneObjects | Select-Object -First 10) -join ', '
    $failedNames = @($Stats.ListsFailed) -join ', '
    # With -IncludeLimitedAccess the CSV has Limited Access rows, but these three counts leave them out.
    $notCounted = if ($LimitedAccessIncluded) { ' (Limited Access not counted)' } else { '' }
    if ($Stats.ListsNotListed) {
        Write-Host ("  The lists and libraries of this site could not be listed: {0}" -f $Stats.ListsNotListed) -ForegroundColor Yellow
    }
    Write-Host ("  Lists and libraries read: {0} of {1}" -f $Stats.ListsRead, $Stats.ListsVisible) -ForegroundColor Green
    Write-Host ("  Objects with unique permissions: {0}" -f $byType) -ForegroundColor Green
    Write-Host ("  Grants to Everyone or Everyone except external users{0}: {1}{2}" -f $notCounted, $Stats.EveryoneGrants, $(if ($everyoneNames) { " ($everyoneNames)" } else { '' })) -ForegroundColor Green
    Write-Host ("  Sharing link groups: {0}" -f $Stats.SharingLinkGroups.Count) -ForegroundColor Green
    Write-Host ("  Direct user grants outside groups{0}: {1}" -f $notCounted, $Stats.DirectUserGrants.Count) -ForegroundColor Green
    Write-Host ("  External users{0}: {1}" -f $notCounted, $Stats.ExternalUsers.Count) -ForegroundColor Green
    if ($LimitedAccessIncluded) {
        Write-Host "  Limited Access rows: kept (-IncludeLimitedAccess)" -ForegroundColor Green
    }
    else {
        Write-Host ("  Limited Access grants left out: {0} (one per object and principal; use -IncludeLimitedAccess to keep them)" -f $Stats.LimitedAccessLeftOut) -ForegroundColor Green
    }
    Write-Host ("  Lists that could not be read: {0}{1}" -f $Stats.ListsFailed.Count, $(if ($failedNames) { " ($failedNames)" } else { '' })) -ForegroundColor Green
    if ($Stats.ItemListsFailed.Count -gt 0) {
        Write-Host ("  Lists whose folders and files could not be read in full: {0} ({1})" -f $Stats.ItemListsFailed.Count, (@($Stats.ItemListsFailed) -join ', ')) -ForegroundColor Yellow
    }
    if ($Stats.ObjectsUnreadable.Count -gt 0) {
        Write-Host ("  Folders, files and items whose permissions could not be read: {0}" -f $Stats.ObjectsUnreadable.Count) -ForegroundColor Yellow
    }
    if ($Stats.GroupsUnreadable.Count -gt 0) {
        Write-Host ("  SharePoint groups whose members could not be read: {0} ({1})" -f $Stats.GroupsUnreadable.Count, (@($Stats.GroupsUnreadable) -join ', ')) -ForegroundColor Yellow
    }
    if ($Stats.Subsites.Count -gt 0) {
        Write-Host ("  Subsites not included: {0}" -f $Stats.Subsites.Count) -ForegroundColor Green
        foreach ($subsite in @($Stats.Subsites | Select-Object -First 10)) { Write-Host "    $subsite" -ForegroundColor Green }
        if ($Stats.Subsites.Count -gt 10) { Write-Host "    and $($Stats.Subsites.Count - 10) more" -ForegroundColor Green }
    }
    if ($CsvWritten) {
        Write-Host ("  Rows in the CSV: {0}" -f $Stats.RowsCollected) -ForegroundColor Green
    }
    else {
        Write-Host ("  Rows read: {0} (the CSV file was not written)" -f $Stats.RowsCollected) -ForegroundColor Yellow
    }
    if ($Stats.Errors.Count -gt 0) {
        Write-Host ("  Errors: {0}" -f $Stats.Errors.Count) -ForegroundColor Yellow
        foreach ($line in @($Stats.Errors | Select-Object -First 10)) { Write-Host "    $line" -ForegroundColor Yellow }
        if ($Stats.Errors.Count -gt 10) { Write-Host "    and $($Stats.Errors.Count - 10) more" -ForegroundColor Yellow }
    }
}

# ---------------------------------------------------------------------------------------------
# Main
# ---------------------------------------------------------------------------------------------

# Several URLs in one text, as pwsh -File passes "a,b", are split at the commas.
$SiteUrls = @($SiteUrls | ForEach-Object { ([string]$_) -split ',' } | ForEach-Object { $_.Trim() } | Where-Object { $_ })
if ($SiteUrls.Count -eq 0) {
    Write-Host "No site URL was given. Use -SiteUrls, for example -SiteUrls https://contoso.sharepoint.com/sites/Contoso" -ForegroundColor Red
    exit 1
}

# Check the output file path before anything is read, so a long run is not lost at the end.
try {
    $OutputPath = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath($OutputPath)
}
catch {
    Write-Host "The output path is not valid: $OutputPath. $(Get-ErrorText $_)" -ForegroundColor Red
    exit 1
}
if (Test-Path -LiteralPath $OutputPath -PathType Container) {
    Write-Host "The output path is a folder: $OutputPath. Give a file name, for example $(Join-Path $OutputPath 'permissions.csv')" -ForegroundColor Red
    exit 1
}
$outputFolder = [System.IO.Path]::GetDirectoryName($OutputPath)
if (-not $outputFolder -or -not (Test-Path -LiteralPath $outputFolder -PathType Container)) {
    Write-Host "The folder for the CSV file does not exist: $outputFolder. Create it first, or give another -OutputPath. Nothing was read." -ForegroundColor Red
    exit 1
}

$permissionMessage = "Cannot read permissions on {0}. Sign in as a site owner or site collection administrator, and check that your app registration has the delegated SharePoint permission AllSites.FullControl."
$notFoundMessage = "Site not found or not available: {0}. Check the URL, and that you can open the site in a browser with the same account."
$report = [System.Collections.Generic.List[object]]::new()
$allStats = [System.Collections.Generic.List[hashtable]]::new()

foreach ($siteUrl in $SiteUrls) {
    $stats = Initialize-SiteStat -SiteUrl $siteUrl
    $allStats.Add($stats)
    $rowsBefore = $report.Count
    $state = @{
        Stats                = $stats
        IncludeLimitedAccess = [bool]$IncludeLimitedAccess
        MemberCache          = @{}
        MemberReader         = { param($GroupId) Get-PnPGroupMember -Group ([int]$GroupId) -ErrorAction Stop }
        PageSize             = 2000
        BatchSize            = 25
    }

    Write-Host "Connecting to $siteUrl" -ForegroundColor Cyan
    try {
        Connect-PnPOnline -Url $siteUrl -ClientId $ClientId -Interactive -ErrorAction Stop
    }
    catch {
        $message = Get-ErrorText $_
        Write-StopMessage -Stats $stats -Report $report -Reason "could not connect: $message" -Message "Could not connect to ${siteUrl}: $message"
        continue
    }

    # Step 1: the site itself.
    try {
        $web = Get-PnPWeb -Includes Title, Url, HasUniqueRoleAssignments -ErrorAction Stop
        $context = Get-PnPContext -ErrorAction Stop
    }
    catch {
        $message = Get-ErrorText $_
        if (Test-AccessDenied $_) { Write-StopMessage -Stats $stats -Report $report -Reason "cannot read permissions: $message" -Message (($permissionMessage -f $siteUrl) + " Server message: " + $message) }
        elseif (Test-NotFound $_) { Write-StopMessage -Stats $stats -Report $report -Reason "site not found or not available: $message" -Message (($notFoundMessage -f $siteUrl) + " Server message: " + $message) }
        else { Write-StopMessage -Stats $stats -Report $report -Reason "could not open the site: $message" -Message "Could not open ${siteUrl}: $message" }
        continue
    }
    if (-not [object]::ReferenceEquals($context, $web.Context)) {
        Write-StopMessage -Stats $stats -Report $report -Reason "the PnP connection and the loaded site use different contexts" -Message "Could not read ${siteUrl}: the PnP connection and the loaded site use different contexts. Please report this."
        continue
    }
    $stats.SiteTitle = $web.Title
    if ($web.Url.TrimEnd('/') -ne $siteUrl.TrimEnd('/')) { Write-Verbose "The URL $siteUrl opened the site $($web.Url)" }
    $authority = ([Uri]$web.Url).GetLeftPart([UriPartial]::Authority)
    Write-Verbose "Site '$($web.Title)': unique permissions = $($web.HasUniqueRoleAssignments)"

    # Step 2: the first permission read. If this is denied, the account cannot read permissions here.
    try {
        $webWithAssignments = Get-PnPWeb -Includes RoleAssignments -ErrorAction Stop
        Read-RoleAssignment -Context $context -Objects @($webWithAssignments)
    }
    catch {
        $message = Get-ErrorText $_
        if (Test-AccessDenied $_) { Write-StopMessage -Stats $stats -Report $report -Reason "cannot read permissions: $message" -Message (($permissionMessage -f $siteUrl) + " Server message: " + $message) }
        else { Write-StopMessage -Stats $stats -Report $report -Reason "could not read permissions: $message" -Message "Could not read permissions on ${siteUrl}: $message If this message means that access was denied, sign in as a site owner or site collection administrator, and check that your app registration has the delegated SharePoint permission AllSites.FullControl." }
        continue
    }
    $siteTarget = @{ SiteUrl = $web.Url; ObjectType = 'Site'; ObjectTitle = $web.Title; ObjectUrl = $web.Url }
    foreach ($row in @(Get-ObjectRow -Target $siteTarget -HasUniquePermissions $web.HasUniqueRoleAssignments -RoleAssignments @($webWithAssignments.RoleAssignments) -State $state)) { $report.Add($row) }

    # Step 3: direct subsites, listed in the console only.
    try {
        foreach ($subweb in @(Get-PnPSubWeb -Includes Title, Url -ErrorAction Stop)) { $stats.Subsites.Add($subweb.Url) }
        Write-Verbose "Direct subsites (not included): $($stats.Subsites.Count)"
    }
    catch {
        Write-ErrorCount -Stats $stats -Where "Subsites of $siteUrl" -Message (Get-ErrorText $_)
    }

    # Step 4: every list and library that is not hidden.
    try {
        $lists = @(Get-PnPList -ErrorAction Stop | Where-Object { $_.Hidden -eq $false })
    }
    catch {
        $message = Get-ErrorText $_
        $stats.ListsNotListed = $message
        Write-ErrorCount -Stats $stats -Where "Lists of $siteUrl" -Message $message
        # A row in the CSV too, so the file itself shows that no list of this site is in it.
        $siteInheritance = if ($web.HasUniqueRoleAssignments) { 'Unique' } else { 'Inherited' }
        $report.Add((ConvertTo-ReportRow -Target $siteTarget -Inheritance $siteInheritance -Note "lists and libraries could not be listed: $message"))
        $lists = @()
    }
    $stats.ListsVisible = $lists.Count
    Write-Verbose "Visible lists and libraries: $($lists.Count)"

    foreach ($listInfo in $lists) {
        Write-Host "  Reading $($listInfo.Title)" -ForegroundColor Yellow
        # Load the extra properties per list, so one list that cannot be read does not stop the others.
        try {
            $list = Get-PnPList -Identity $listInfo.Id -Includes HasUniqueRoleAssignments, BaseType, RootFolder, DefaultDisplayFormUrl -ErrorAction Stop
            $objectType = if ([string]$list.BaseType -eq 'DocumentLibrary') { 'Library' } else { 'List' }
            $listTarget = @{ SiteUrl = $web.Url; ObjectType = $objectType; ObjectTitle = $list.Title; ObjectUrl = $authority + $list.RootFolder.ServerRelativeUrl }
            Write-Verbose "  $($list.Title): $objectType, unique permissions = $($list.HasUniqueRoleAssignments)"
            $assignments = @()
            if ($list.HasUniqueRoleAssignments) {
                Read-RoleAssignment -Context $context -Objects @($list)
                $assignments = @($list.RoleAssignments)
            }
            $listRows = @(Get-ObjectRow -Target $listTarget -HasUniquePermissions $list.HasUniqueRoleAssignments -RoleAssignments $assignments -State $state)
        }
        catch {
            $message = Get-ErrorText $_
            $stats.ListsFailed.Add($listInfo.Title)
            Write-ErrorCount -Stats $stats -Where "List '$($listInfo.Title)'" -Message $message
            $failedType = if ([string](Get-SafeValue $listInfo 'BaseType') -eq 'DocumentLibrary' -or (Get-SafeValue $listInfo 'BaseTemplate') -eq 101) { 'Library' } else { 'List' }
            $failedFolder = Get-SafeValue $listInfo 'RootFolder'
            $failedUrl = if ($failedFolder -and (Get-SafeValue $failedFolder 'ServerRelativeUrl')) { $authority + $failedFolder.ServerRelativeUrl } else { '' }
            $failedTarget = @{ SiteUrl = $web.Url; ObjectType = $failedType; ObjectTitle = $listInfo.Title; ObjectUrl = $failedUrl }
            $report.Add((ConvertTo-ReportRow -Target $failedTarget -Inheritance '' -Note "could not be read: $message"))
            continue
        }
        foreach ($row in $listRows) { $report.Add($row) }
        $stats.ListsRead++

        if ($IncludeFoldersAndFiles) {
            foreach ($row in @(Get-ListItemRow -List $list -ListTarget $listTarget -Authority $authority -Context $context -State $state)) { $report.Add($row) }
        }
    }
    $stats.RowsCollected = $report.Count - $rowsBefore
}

# Write the CSV, then the summary.
$csvWritten = $false
$csvError = ''
if ($report.Count -gt 0) {
    try {
        $report | Export-Csv -LiteralPath $OutputPath -Encoding utf8BOM -ErrorAction Stop
        $csvWritten = $true
    }
    catch {
        $csvError = Get-ErrorText $_
    }
}

foreach ($stats in $allStats) { Write-SiteSummary -Stats $stats -LimitedAccessIncluded ([bool]$IncludeLimitedAccess) -CsvWritten $csvWritten }

# Exit code: 0 = CSV written and complete, 2 = CSV written but not complete,
# 1 = no site could be read (the CSV then only lists the skipped sites) or no CSV written.
$skipped = @($allStats | Where-Object { $_.Stopped })
$incomplete = @($allStats | Where-Object { -not $_.Stopped -and (Test-SiteIncomplete $_) })
Write-Host ""
if ($csvWritten) {
    Write-Host ("Rows: {0}" -f $report.Count) -ForegroundColor Green
    Write-Host "Report saved to $OutputPath" -ForegroundColor Green
    if ($skipped.Count -eq $allStats.Count) {
        Write-Host ("No site could be read: skipped: {0} of {1} sites ({2}). The CSV file only lists the skipped sites. See the summary above." -f $skipped.Count, $allStats.Count, (@($skipped | ForEach-Object { $_.SiteUrl }) -join ', ')) -ForegroundColor Red
        exit 1
    }
    if ($skipped.Count -gt 0 -or $incomplete.Count -gt 0) {
        $parts = [System.Collections.Generic.List[string]]::new()
        if ($skipped.Count -gt 0) { $parts.Add(("skipped: {0} of {1} sites ({2})" -f $skipped.Count, $allStats.Count, (@($skipped | ForEach-Object { $_.SiteUrl }) -join ', '))) }
        if ($incomplete.Count -gt 0) { $parts.Add(("not read in full: {0} of {1} sites ({2})" -f $incomplete.Count, $allStats.Count, (@($incomplete | ForEach-Object { $_.SiteUrl }) -join ', '))) }
        Write-Host ("Warning: the report is not complete: {0}. See the summary above." -f ($parts -join '; ')) -ForegroundColor Yellow
        exit 2
    }
    exit 0
}
if ($report.Count -eq 0) {
    Write-Host "No rows were collected, so no CSV file was written." -ForegroundColor Red
}
else {
    Write-Host "The CSV file was NOT written: ${OutputPath}: $csvError" -ForegroundColor Red
}
exit 1
```

[!INCLUDE [More about PnP PowerShell](../../docs/includes/MORE-PNPPS.md)]

***

## Source Credit

Sample first appeared on [https://ksj.lv/en/sharepoint-tools/sharepoint-permissions-report/](https://ksj.lv/en/sharepoint-tools/sharepoint-permissions-report/)

## Contributors

| Author(s) |
|-----------|
| [Kaspars Jurjans](https://github.com/jurjans) |


[!INCLUDE [DISCLAIMER](../../docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-report-site-permissions" aria-hidden="true" />
