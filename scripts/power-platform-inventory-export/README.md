# Export the Power Platform inventory to CSV

## Summary

Inventory data exports from the Power Platform admin center stop after December 1, 2026. Microsoft points to the [Power Platform inventory API](https://learn.microsoft.com/power-platform/admin/inventory-api) to export the inventory programmatically. See [the comparison of the two](https://learn.microsoft.com/power-platform/admin/inventory-data-availability-differences) for what maps, and which fields have no equivalent.

This script reads every app, flow and Copilot Studio agent in the tenant from that API and saves them to one CSV file, with the environment name, the owner, the dates and the connectors each one uses. For agents it adds the harness, the model, the authentication mode and the last publish date. It only reads data.

![Preview of the sample](assets/preview.png)

Good to know before you read the file:

- Usage and environment data exports aren't part of this retirement, and the script doesn't replace them.
- Owners are object IDs. The API doesn't return display names.
- `EnvironmentName` is empty when the resource belongs to an environment the inventory doesn't list.
- Power Pages sites (preview in the inventory) and connector records aren't exported. Add their type to `$types` if you need them.
- Agents created with the classic version (Power Virtual Agents) aren't in the inventory.

## Prerequisites

- PowerShell 7
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), signed in **as a user** with `az login --allow-no-subscriptions`. The API doesn't accept service principals or managed identities.
- A role that can see the whole inventory: Power Platform administrator, Dynamics 365 administrator, Global reader or Global administrator. With AI administrator or AI reader the file leaves out canvas apps, model-driven apps and cloud flows. See [access requirements](https://learn.microsoft.com/power-platform/admin/power-platform-inventory#access-requirements).

# [Azure CLI](#tab/azure-cli)

```powershell
param (
    [string] $Subscription,
    [string] $OutputFolder = ".",
    [ValidateRange(1, 1000)]
    [int] $PageSize = 1000
)

$ErrorActionPreference = "Stop"

$resource = "https://api.powerplatform.com"
$url = "$resource/resourcequery/resources/query?api-version=2024-10-01"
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

# The API only accepts a signed-in user: service principals and managed identities get a 403
$tokenArguments = @("account", "get-access-token", "--resource", $resource, "--query", "accessToken", "--output", "tsv")
if ($Subscription) { $tokenArguments += "--subscription", $Subscription }
$token = az @tokenArguments
if ($LASTEXITCODE -ne 0 -or -not $token) {
    throw "Could not get a Power Platform API token. Sign in with: az login --allow-no-subscriptions"
}
$headers = @{ Authorization = "Bearer $token" }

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
        $page = Invoke-RestMethod -Method Post -Uri $url -Headers $headers -ContentType "application/json" `
            -Body ($query | ConvertTo-Json -Depth 10) -MaximumRetryCount 5 -RetryIntervalSec 5
        $items += $page.data
        if ($page.skipToken) { $query.Options.SkipToken = $page.skipToken }
    } while ($page.skipToken -and $items.Count -lt $page.totalRecords)

    # A partial list would look like a clean result, so compare it with the total the API reports
    $read = @($items | Sort-Object type, name -Unique).Count
    if ($items.Count -ne $page.totalRecords -or $read -ne $page.totalRecords) {
        throw "Read $read of $($page.totalRecords) records. Nothing was exported, run the script again."
    }

    $items
}

$environments = @{}
foreach ($environment in Get-InventoryItems "microsoft.powerplatform/environments") {
    $environments[$environment.name] = $environment.properties
}

$report = foreach ($item in Get-InventoryItems $types) {
    $properties = $item.properties
    $environment = if ($properties.environmentId) { $environments[$properties.environmentId] }

    [pscustomobject]@{
        Type            = $item.type
        Name            = $properties.displayName
        Id              = $item.name
        EnvironmentName = $environment.displayName
        EnvironmentType = $environment.environmentType
        EnvironmentId   = $properties.environmentId
        OwnerId         = $properties.ownerId
        CreatedBy       = $properties.createdBy
        CreatedAt       = Format-Date $properties.createdAt
        LastModifiedAt  = Format-Date $properties.lastModifiedAt
        # Only agents have the next four
        LastPublishedAt = Format-Date $properties.lastPublishedAt
        Harness         = $properties.harness
        Model           = $properties.model
        Authentication  = $properties.authentication
        Connectors      = @($properties.powerPlatformConnectors.connectorId | Where-Object { $_ } | Sort-Object -Unique) -join "; "
    }
}

$report = @($report | Sort-Object Type, EnvironmentName, Name)
$report | Group-Object Type -NoElement | Format-Table Name, Count -AutoSize

$csvPath = Join-Path $OutputFolder "power-platform-inventory-$(Get-Date -Format 'yyyy-MM-dd').csv"
$report | Export-Csv -Path $csvPath -Encoding utf8BOM
Write-Host "$($report.Count) resource(s) saved to $csvPath"
```

Save the script as `Export-PowerPlatformInventory.ps1` and run it:

```powershell
.\Export-PowerPlatformInventory.ps1

# To another folder, with the Azure CLI account of a specific subscription
.\Export-PowerPlatformInventory.ps1 -Subscription "<subscription-id>" -OutputFolder "C:\Reports"
```

[!INCLUDE [More about Azure CLI](../../site/docs/includes/MORE-AZURECLI.md)]
***

## Contributors

| Author(s) |
|-----------|
| [Elliot Margot](https://github.com/OwnOptic) |

[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/power-platform-inventory-export" alt="" width="1" height="1" aria-hidden="true" />
