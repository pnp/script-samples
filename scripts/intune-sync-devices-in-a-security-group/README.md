

# Sync all Intune devices that are members of a security group using the Microsoft Graph API.

## Summary

This script triggers an Intune sync on the devices in an Entra ID security group, so they can check in for the latest policies and apps without waiting for the next scheduled sync. Enter the group name, and the script signs in with Connect-MgGraph, finds the group and sends a sync request through the Microsoft Graph API to each Intune device added directly to it. Users and nested groups are skipped, and devices not found in Intune are reported.

![Example Screenshot](assets/example.png)

By default, the script has only registered Microsoft Graph and SharePoint Online Microsoft AAD apps (with their respective appId property). Feel free to add any other API listed [here](https://learn.microsoft.com/troubleshoot/azure/active-directory/verify-first-party-apps-sign-in#application-ids-for-commonly-used-microsoft-applications) in the `AadApis` class!


# [CLI for Microsoft 365 using PowerShell](#tab/cli-m365-ps)

```powershell

# User Input
$api = "Microsoft Graph" # Or "SharePoint"
$permission = "Sites.Read.All" # Can be "Read" if seeking more permissions

# Connect to Microsoft 365
if ($(m365 status) -match "Logged Out") {
  m365 login
}

# Configure the CLI to output as JSON on each execution
$m365output = m365 cli config get --key output
if ($m365output -notmatch "json") {
    m365 cli config set --key output --value json
}

# Get CLI commands JSON output converted as objects
function Get-CLIValue {
    [cmdletbinding()]
    param(
        [parameter(Mandatory = $true, ValueFromPipeline = $true)]
        $input
    )
    
    $output = $input | ConvertFrom-Json
    if ($null -ne $output.error) {
        throw $output.error
    }
    return $output
}

# Dedicated class to store Azure AD (AAD) Enterprise Microsoft Apps as valid param inputs 
class AadApis : System.Management.Automation.IValidateSetValuesGenerator {
    [String[]] GetValidValues() {
        $Global:aadApis = @{
            "SharePoint" = "00000003-0000-0ff1-ce00-000000000000"
            "Microsoft Graph" = "00000003-0000-0000-c000-000000000000"
        }

        return ($Global:aadApis).Keys
    }
}

# Method to get delegated or application permissions from a registered AAD MS App, based on name
function Get-AADPermission {
    [cmdletbinding()]
    param(
        [parameter(Mandatory)]
        [ValidateSet([AadApis], IgnoreCase = $false)]
        $ApiName,
        [parameter(Mandatory)]
        $PermissionName,
        [parameter(Mandatory = $false)]
        [Switch]$Delegated,
        [parameter(Mandatory = $false)]
        [Switch]$Application
    )

    try {
        $sp = m365 aad sp get --appId ($Global:aadApis)[$ApiName] | Get-CLIValue

        if ($Delegated) {
            $permissionsInfo = $sp.oauth2PermissionScopes | Where-Object { $_.value -match $PermissionName }
        }
        elseif ($Application) {
            $permissionsInfo = $sp.appRoles | Where-Object { $_.value -match $PermissionName }
        }
        else {
            throw "Please define if seeked permission is a delegated (-Scope) or an application (-Role) one"
        }

        if ($permissionsInfo) {
            Write-Host "AAD app info:"
            Write-Host ($sp | Select-Object id, appId, displayName | Format-List | Out-String)
            Write-Host "-----------"
            Write-Host "Permissions info:"

            foreach ($perm in $permissionsInfo) {
                Write-Host ($perm | Format-List | Out-String)
            }
        }
        else {
            $permissionType = (&{If($Delegated -eq $true) {"Delegated"} Else {"Application"}})
            
            Write-Warning "No $($permissionType) permission named [$($PermissionName)] found for $($ApiName) App"
        }
    }
    catch {
        Write-Error $_.Exception
    }
}

# Run the command
Get-AADPermission -ApiName $api -PermissionName $permission -Application

```
[!INCLUDE [More about CLI for Microsoft 365](../../docfx/includes/MORE-CLIM365.md)]


# [Microsoft Graph PowerShell](#tab/graphps)

```powershell

<#
.SYNOPSIS
    Sync all Intune devices that are members of a security group.

.DESCRIPTION
    Signs in with Connect-MgGraph, finds the security group by name and sends an
    Intune sync to each device added directly to the group. Users and nested
    groups are skipped.

.PARAMETER GroupName
    Display name of the security group.

.EXAMPLE
    .\Sync-IntuneGroupDevices.ps1 -GroupName "Your Group Name"
#>

<#
.AUTHOR
    Sujin Nelladath — Microsoft Graph MVP
#>

param(
    [Parameter(Mandatory)]
    [string]$GroupName
)

$ErrorActionPreference = "Stop"

Connect-MgGraph -Scopes "GroupMember.Read.All", "Device.Read.All", "DeviceManagementManagedDevices.Read.All", "DeviceManagementManagedDevices.PrivilegedOperations.All" -NoWelcome

$graph = "https://graph.microsoft.com/v1.0"

# Find the group
$name = [uri]::EscapeDataString($GroupName.Replace("'", "''"))
$group = @((Invoke-MgGraphRequest -Uri "$graph/groups?`$filter=displayName eq '$name'").value)

if ($group.Count -ne 1) 
{
    Write-Host "Found $($group.Count) groups named '$GroupName'. Check the name and try again." -ForegroundColor Red
    return
}

# Get group members (results come in pages)
$uri = "$graph/groups/$($group.id)/members"
$members = while ($uri) 
{
    $response = Invoke-MgGraphRequest -Uri $uri
    $response.value
    $uri = $response.'@odata.nextLink'
}

foreach ($member in $members)
 {
    # Skip users and nested groups
    if (-not $member.deviceId) { continue }

    $devices = (Invoke-MgGraphRequest -Uri "$graph/deviceManagement/managedDevices?`$filter=azureADDeviceId eq '$($member.deviceId)'").value

    if (-not $devices) 
    {
        Write-Host "$($member.displayName) not found in Intune" -ForegroundColor Yellow
        continue
    }

    foreach ($device in $devices) 
    {
        try
        {
            Invoke-MgGraphRequest -Method POST -Uri "$graph/deviceManagement/managedDevices/$($device.id)/syncDevice"
            Write-Host "Sync sent to $($device.deviceName)" -ForegroundColor Green
        }
        catch 
        {
            Write-Host "Sync failed for $($device.deviceName): $($_.Exception.Message)" -ForegroundColor Red
        }
    }
}


```
[!INCLUDE [More about Microsoft Graph PowerShell SDK](../../docfx/includes/MORE-GRAPHSDK.md)]
***


## Contributors

| Author(s)                                            |
|------------------------------------------------------|
| [Sujin Nelladath](https://github.com/nelladath) | (https://www.linkedin.com/in/sujin-nelladath-8911968a/)


[!INCLUDE [DISCLAIMER](../../docfx/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/intune-remove-primary-user-of-a-corporate-device" aria-hidden="true" />