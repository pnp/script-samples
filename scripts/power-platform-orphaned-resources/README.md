# Find Power Platform agents, apps and flows whose owner has left

## Summary

When the owner of a Copilot Studio agent, an app or a flow leaves the organization, the resource stays behind with nobody responsible for it. Flows that use connections tied to that account can start failing, and an agent is left with nobody to manage its settings. Finding these resources is one of the tasks the [Power Platform inventory](https://learn.microsoft.com/power-platform/admin/power-platform-inventory) is meant for, but the inventory only returns the owner's object ID.

This script reads every agent, app and flow from the [Power Platform inventory API](https://learn.microsoft.com/power-platform/admin/inventory-api), looks up each owner in Microsoft Entra ID with Microsoft Graph, and saves to CSV the resources whose owner is:

- `Disabled`: the account still exists but is blocked from signing in.
- `Deleted`: the account is in the Entra recycle bin, so it can still be restored for 30 days after deletion.
- `NotFound`: Entra has no object with that ID, not even a deleted one.
- `NoOwner`: the inventory returns no owner for the resource.

It only reads data. Resources with an active owner aren't in the file.

![Preview of the sample](assets/preview.png)

Good to know before you act on the file:

- Model-driven apps are left out when they have no owner, and the script counts them instead. In the tenant I tested, the inventory returned no owner for any model-driven app, including the ones I created, so an empty owner says nothing about them.
- `NotFound` covers an account deleted more than 30 days ago, but also any record whose owner the script can't see. When `EnvironmentName` is empty as well, the resource belongs to an environment the inventory doesn't list: check it in the Power Platform admin center before you do anything.
- Only the owner is checked. A flow with an active co-owner, or an agent shared with other editors, still appears when its owner has left.

What to do next depends on the type. For agents, an admin can [reassign ownership with the Power Platform API](https://learn.microsoft.com/microsoft-copilot-studio/admin-api-reassign-ownership-orphaned-agent). For flows, see [Manage orphaned flows when the owner leaves the organization](https://learn.microsoft.com/troubleshoot/power-platform/power-automate/flow-management/manage-orphan-flow-when-owner-leaves-org). For apps, see [Assign valid owners to apps](https://learn.microsoft.com/power-platform/admin/security-recommendations#assign-valid-owners-to-apps-to-mitigate-business-continuity-risks).

## Prerequisites

- PowerShell 7
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), signed in **as a user** with `az login --allow-no-subscriptions`. The inventory API doesn't accept service principals or managed identities.
- A role that can see the whole inventory: Power Platform administrator, Dynamics 365 administrator, Global reader or Global administrator. See [access requirements](https://learn.microsoft.com/power-platform/admin/power-platform-inventory#access-requirements).
- Owners are looked up in Microsoft Graph with the same Azure CLI sign-in. Its token carries `User.Read.All`, the permission [reading a deleted user](https://learn.microsoft.com/graph/api/directory-deleteditems-get) needs.

# [Azure CLI](#tab/azure-cli)

```powershell
param (
    [string] $Subscription,
    [string] $OutputFolder = ".",
    [ValidateRange(1, 1000)]
    [int] $PageSize = 1000
)

$ErrorActionPreference = "Stop"

$powerPlatform = "https://api.powerplatform.com"
$inventoryUrl = "$powerPlatform/resourcequery/resources/query?api-version=2024-10-01"
$graph = "https://graph.microsoft.com/v1.0"
$types = @(
    "microsoft.powerapps/canvasapps"
    "microsoft.powerapps/modeldrivenapps"
    "microsoft.powerapps/codeapps"
    "microsoft.powerapps/apps"
    "microsoft.powerautomate/cloudflows"
    "microsoft.powerautomate/agentflows"
    "microsoft.powerautomate/m365agentflows"
    "microsoft.copilotstudio/agents"
)

function Get-AuthorizationHeader([string] $Resource) {
    $tokenArguments = @("account", "get-access-token", "--resource", $Resource, "--query", "accessToken", "--output", "tsv")
    if ($Subscription) { $tokenArguments += "--subscription", $Subscription }
    $token = az @tokenArguments
    if ($LASTEXITCODE -ne 0 -or -not $token) {
        throw "Could not get a token for $Resource. Sign in with: az login --allow-no-subscriptions"
    }
    @{ Authorization = "Bearer $token" }
}

$inventoryHeaders = Get-AuthorizationHeader $powerPlatform
$graphHeaders = Get-AuthorizationHeader "https://graph.microsoft.com"

function Format-Date($Value) {
    if ($Value) { ([datetime] $Value).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ") }
}

function Get-InventoryItems([string[]] $Type) {
    $query = @{
        TableName = "PowerPlatformResources"
        # $type has to be the first key of a clause, so these are ordered
        Clauses   = @(
            [ordered]@{ '$type' = "where"; FieldName = "type"; Operator = "in~"; Values = @($Type | ForEach-Object { "'$_'" }) }
            [ordered]@{ '$type' = "orderby"; FieldNamesAscDesc = @{ name = "asc" } }
        )
        # Don't send Skip: with Skip = 0 the API ignores SkipToken and returns the first page forever
        Options   = @{ Top = $PageSize }
    }

    $items = @()
    do {
        $page = Invoke-RestMethod -Method Post -Uri $inventoryUrl -Headers $inventoryHeaders -ContentType "application/json" `
            -Body ($query | ConvertTo-Json -Depth 10) -MaximumRetryCount 5 -RetryIntervalSec 5
        $items += $page.data
        if ($page.skipToken) { $query.Options.SkipToken = $page.skipToken }
    } while ($page.skipToken -and $items.Count -lt $page.totalRecords)

    # A partial list would look like a clean result, so compare it with the total the API reports
    $read = @($items | Sort-Object type, name -Unique).Count
    if ($items.Count -ne $page.totalRecords -or $read -ne $page.totalRecords) {
        throw "Read $read of $($page.totalRecords) records. Nothing was saved, run the script again."
    }

    $items
}

$environments = @{}
foreach ($environment in Get-InventoryItems "microsoft.powerplatform/environments") {
    $environments[$environment.name] = $environment.properties.displayName
}

$resources = @(Get-InventoryItems $types)

# Look up every owner once: getByIds takes up to 1,000 IDs and skips the ones it can't find
$owners = @{}
$ownerIds = @($resources | ForEach-Object { $_.properties.ownerId } | Where-Object { $_ } | Sort-Object -Unique)
for ($i = 0; $i -lt $ownerIds.Count; $i += 1000) {
    $body = @{
        ids   = @($ownerIds[$i..([Math]::Min($i + 999, $ownerIds.Count - 1))])
        types = @("user", "servicePrincipal")
    } | ConvertTo-Json
    $found = Invoke-RestMethod -Method Post -Uri "$graph/directoryObjects/getByIds?`$select=id,displayName,userPrincipalName,accountEnabled" `
        -Headers $graphHeaders -ContentType "application/json" -Body $body -MaximumRetryCount 5 -RetryIntervalSec 5
    foreach ($object in $found.value) {
        $owners[$object.id] = [pscustomobject]@{
            Status    = if ($object.accountEnabled) { "Active" } else { "Disabled" }
            Name      = $object.displayName
            Upn       = $object.userPrincipalName
            DeletedAt = $null
        }
    }
}

# An owner getByIds didn't return may still be in the Entra recycle bin
foreach ($id in $ownerIds | Where-Object { -not $owners.ContainsKey($_) }) {
    try {
        $deleted = Invoke-RestMethod -Uri "$graph/directory/deletedItems/$id" -Headers $graphHeaders
        $owners[$id] = [pscustomobject]@{
            Status    = "Deleted"
            Name      = $deleted.displayName
            Upn       = $deleted.userPrincipalName
            DeletedAt = Format-Date $deleted.deletedDateTime
        }
    }
    catch {
        if ($_.Exception.Response.StatusCode -ne 404) { throw }
        $owners[$id] = [pscustomobject]@{ Status = "NotFound"; Name = $null; Upn = $null; DeletedAt = $null }
    }
}

$skippedModelDrivenApps = 0
$report = foreach ($item in $resources) {
    $properties = $item.properties
    if (-not $properties.ownerId -and $item.type -eq "microsoft.powerapps/modeldrivenapps") {
        $skippedModelDrivenApps++
        continue
    }

    $owner = if ($properties.ownerId) { $owners[$properties.ownerId] } else { [pscustomobject]@{ Status = "NoOwner" } }
    if ($owner.Status -eq "Active") { continue }

    [pscustomobject]@{
        Status          = $owner.Status
        Type            = $item.type
        Name            = $properties.displayName
        Id              = $item.name
        EnvironmentName = if ($properties.environmentId) { $environments[$properties.environmentId] }
        EnvironmentId   = $properties.environmentId
        OwnerId         = $properties.ownerId
        OwnerName       = $owner.Name
        OwnerUpn        = $owner.Upn
        OwnerDeletedAt  = $owner.DeletedAt
        CreatedAt       = Format-Date $properties.createdAt
        LastModifiedAt  = Format-Date $properties.lastModifiedAt
        # Only agents have this one
        LastPublishedAt = Format-Date $properties.lastPublishedAt
    }
}

$report = @($report | Sort-Object Status, Type, EnvironmentName, Name)
Write-Host "$($resources.Count) resource(s) read, $($ownerIds.Count) owner(s) looked up in Microsoft Entra ID."
if ($skippedModelDrivenApps) {
    Write-Host "$skippedModelDrivenApps model-driven app(s) with no owner in the inventory were left out."
}

if (-not $report) {
    Write-Host "Every resource with an owner has an active one. Nothing to save."
    return
}

$report | Group-Object Status, Type -NoElement | Sort-Object Name | Format-Table Name, Count -AutoSize

$csvPath = Join-Path $OutputFolder "power-platform-orphaned-resources-$(Get-Date -Format 'yyyy-MM-dd').csv"
$report | Export-Csv -Path $csvPath -Encoding utf8BOM
Write-Host "$($report.Count) resource(s) saved to $csvPath"
```

Save the script as `Find-OrphanedPowerPlatformResources.ps1` and run it:

```powershell
.\Find-OrphanedPowerPlatformResources.ps1

# To another folder, with the Azure CLI account of a specific subscription
.\Find-OrphanedPowerPlatformResources.ps1 -Subscription "<subscription-id>" -OutputFolder "C:\Reports"
```

[!INCLUDE [More about Azure CLI](../../site/docs/includes/MORE-AZURECLI.md)]
***

## Contributors

| Author(s) |
|-----------|
| [Elliot Margot](https://github.com/OwnOptic) |

[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/power-platform-orphaned-resources" alt="" width="1" height="1" aria-hidden="true" />
