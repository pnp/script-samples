# Find apps that may lose write access to the tenant app catalog

## Summary

From January 31, 2027, app-only writes to the tenant app catalog need the `SharePointTenantSettings.ReadWrite.All` application permission on the **Office 365 SharePoint Online** resource. A pipeline or unattended script that uploads or updates SharePoint Framework packages, or edits the Tenant-Wide Extensions list, with only a permission such as `Sites.ReadWrite.All` or `Sites.FullControl.All` will stop working. See [Configure app-only permissions for tenant App Catalog operations](https://learn.microsoft.com/sharepoint/dev/spfx/tenant-app-catalog-app-only-permissions).

This script lists every service principal, managed identities included, that has app-only write access to SharePoint, and shows whether it already has the new permission. It only reads data.

![Preview of the sample](assets/preview.png)

| Status | Meaning |
|---|---|
| `Missing` | The app doesn't have the permission on the SharePoint resource. |
| `Missing (has the Graph role only)` | The app has the Microsoft Graph permission with the same name. It's a different role and doesn't satisfy the SharePoint check. |
| `Ready` | The app has the permission on the SharePoint resource. |

The list is a starting point for a review. Permissions don't show whether an app really writes to the tenant app catalog, so check with the app owner before you grant anything. An app with `Sites.Selected` is only a candidate if it was granted write access to the app catalog site. Apps that only use delegated permissions aren't affected and aren't listed.

## Prerequisites

- PowerShell 7
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), signed in to the tenant with `az login --allow-no-subscriptions`. No Azure subscription is needed.
- An account that can read app role assignments, for example with the Directory Readers role

# [Azure CLI](#tab/azure-cli)

```powershell
param (
    [string] $TenantId,
    [string] $CsvPath
)

$requiredRole = "SharePointTenantSettings.ReadWrite.All"
$writeRoles = "Sites.FullControl.All", "Sites.Manage.All", "Sites.ReadWrite.All", "Sites.Selected"
$graphUrl = "https://graph.microsoft.com/v1.0"

# App IDs of the two resources that expose a role named SharePointTenantSettings.ReadWrite.All
$sharePointAppId = "00000003-0000-0ff1-ce00-000000000000"
$graphAppId = "00000003-0000-0000-c000-000000000000"

$tokenArguments = @("account", "get-access-token", "--resource-type", "ms-graph", "--query", "accessToken", "--output", "tsv")
if ($TenantId) { $tokenArguments += "--tenant", $TenantId }
$token = az @tokenArguments
if ($LASTEXITCODE -ne 0 -or -not $token) {
    throw "Could not get a Microsoft Graph token. Sign in with: az login --allow-no-subscriptions"
}
$headers = @{ Authorization = "Bearer $token" }

function Get-GraphItems([string] $Url) {
    while ($Url) {
        $page = Invoke-RestMethod -Uri $Url -Headers $headers -MaximumRetryCount 5 -RetryIntervalSec 5
        $page.value
        $Url = $page.'@odata.nextLink'
    }
}

# Stop on any error from here: a partial list would look like a clean result
$ErrorActionPreference = "Stop"

$sharePoint = Invoke-RestMethod -Headers $headers -Uri "$graphUrl/servicePrincipals(appId='$sharePointAppId')?`$select=id,appRoles"
$graph = Invoke-RestMethod -Headers $headers -Uri "$graphUrl/servicePrincipals(appId='$graphAppId')?`$select=id,appRoles"

# Look the role IDs up instead of hardcoding them
$sharePointRoles = @{}
$sharePoint.appRoles | ForEach-Object { $sharePointRoles[$_.id] = $_.value }
$graphRoleId = ($graph.appRoles | Where-Object value -eq $requiredRole).id

if ($requiredRole -notin $sharePointRoles.Values) {
    throw "$requiredRole was not found on the SharePoint resource of this tenant."
}

$assignments = @(Get-GraphItems "$graphUrl/servicePrincipals/$($sharePoint.id)/appRoleAssignedTo?`$top=999")

$report = foreach ($app in $assignments | Where-Object principalType -eq "ServicePrincipal" | Group-Object principalId) {
    $roles = @($app.Group | ForEach-Object { $sharePointRoles[$_.appRoleId] })
    $granted = @($roles | Where-Object { $_ -in $writeRoles } | Sort-Object)

    if ($granted.Count -eq 0) { continue }

    $status = "Ready"
    if ($requiredRole -notin $roles) {
        $status = "Missing"

        # The Microsoft Graph role has the same name but doesn't satisfy the SharePoint check
        $allRoles = @(Get-GraphItems "$graphUrl/servicePrincipals/$($app.Name)/appRoleAssignments?`$top=999")
        if ($allRoles | Where-Object { $_.resourceId -eq $graph.id -and $_.appRoleId -eq $graphRoleId }) {
            $status = "Missing (has the Graph role only)"
        }
    }

    [pscustomobject]@{
        App          = $app.Group[0].principalDisplayName
        ObjectId     = $app.Name
        GrantedRoles = $granted -join ", "
        Status       = $status
    }
}

$report = @($report | Sort-Object Status, App)
$report | Format-Table -AutoSize

$missing = @($report | Where-Object Status -ne "Ready").Count
Write-Host "$($report.Count) app(s) with app-only SharePoint write access, $missing without $requiredRole on the SharePoint resource."

if ($CsvPath) {
    $report | Export-Csv -Path $CsvPath -Encoding utf8
    Write-Host "Report saved to $CsvPath"
}
```

Save the script as `Find-AppsMissingAppCatalogPermission.ps1` and run it:

```powershell
.\Find-AppsMissingAppCatalogPermission.ps1

# For a specific tenant, with a CSV file
.\Find-AppsMissingAppCatalogPermission.ps1 -TenantId "<tenant-id>" -CsvPath ".\apps.csv"
```

[!INCLUDE [More about Azure CLI](../../site/docs/includes/MORE-AZURECLI.md)]
***

## Contributors

| Author(s) |
|-----------|
| [Elliot Margot](https://github.com/OwnOptic) |

[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/spo-find-apps-missing-app-catalog-permission" alt="" width="1" height="1" aria-hidden="true" />
