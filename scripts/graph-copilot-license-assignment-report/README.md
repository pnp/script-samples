# Report who holds a Microsoft 365 Copilot license and how it was assigned

## Summary

Before buying more Copilot seats, or when finance asks where they went, you need every assignment in one place. This script lists every user holding a Microsoft 365 Copilot license and, for each assignment, whether it came directly or through a group, which group, and its state. It flags the cases worth acting on:

- seats held by disabled accounts. Blocking sign-in does not remove a license, so the seat stays in use until someone removes it.
- users licensed both directly and through a group. Removing them from the group does not free the seat.
- assignments in error, for example `CountViolation` when there are not enough seats left to assign.
- assignments where the "Microsoft 365 Copilot in Productivity Apps" service plan is turned off, so the seat is in use while the Copilot apps are not.

The script finds the Copilot SKUs by the service plan `M365_COPILOT_APPS` (`a62f8878-de10-42f3-b68f-6149a25ceb97`) rather than by part number, so the education SKU and bundles such as Microsoft 365 Copilot for Sales are included. It writes one CSV row per assignment and prints a summary per SKU.

![Example Screenshot](assets/preview.png)

The script only sends GET requests to Microsoft Graph and changes nothing. Sign in first with `az login --allow-no-subscriptions`, using an account that can read users and groups in Microsoft Entra ID. It needs PowerShell 7.

# [Azure CLI](#tab/azure-cli)

```powershell

# Run "az login --allow-no-subscriptions" first, as an account that can read users, groups and licenses.

param(
    [string]$OutputPath = ".\$(Get-Date -Format 'yyyy-MM-dd')-CopilotLicenseAssignments.csv",
    [int]$PageSize = 999
)

# "Microsoft 365 Copilot in Productivity Apps" (M365_COPILOT_APPS). Every Microsoft 365 Copilot SKU
# carries this service plan, whatever its part number, so education and Copilot for Sales SKUs count too.
$copilotAppsPlanId = "a62f8878-de10-42f3-b68f-6149a25ceb97"

# The token comes from Azure CLI. "az rest" is not used for the calls because on Windows it runs
# through az.cmd, which splits a nextLink URL on its "&" and breaks paging.
$token = az account get-access-token --resource-type ms-graph --query accessToken --output tsv --only-show-errors
if ($LASTEXITCODE -ne 0 -or -not $token) { throw "Run 'az login --allow-no-subscriptions' first." }
$headers = @{ Authorization = "Bearer $token" }

function Invoke-GraphGet([string]$Url) {
    return Invoke-RestMethod -Method Get -Uri $Url -Headers $headers
}

$skus = @((Invoke-GraphGet "https://graph.microsoft.com/v1.0/subscribedSkus").value |
    Where-Object { $_.servicePlans.servicePlanId -contains $copilotAppsPlanId })

if ($skus.Count -eq 0) {
    Write-Host "No Microsoft 365 Copilot SKU in this tenant."
    return
}

$groupNames = @{}
function Get-GroupName([string]$GroupId) {
    if (-not $groupNames.ContainsKey($GroupId)) {
        try {
            $groupNames[$GroupId] = (Invoke-GraphGet "https://graph.microsoft.com/v1.0/groups/$GroupId`?`$select=displayName").displayName
        }
        catch {
            Write-Warning "Could not read group $GroupId, its ID is reported instead."
            $groupNames[$GroupId] = $GroupId
        }
    }
    return $groupNames[$GroupId]
}

$rows = foreach ($sku in $skus) {
    $url = "https://graph.microsoft.com/v1.0/users?`$filter=assignedLicenses/any(x:x/skuId eq $($sku.skuId))" +
        "&`$select=id,displayName,userPrincipalName,accountEnabled,licenseAssignmentStates&`$top=$PageSize"

    while ($url) {
        $page = Invoke-GraphGet $url
        foreach ($user in $page.value) {
            # One state per assignment: a user licensed directly and through a group has two.
            foreach ($state in @($user.licenseAssignmentStates | Where-Object { $_.skuId -eq $sku.skuId })) {
                [PSCustomObject]@{
                    UserPrincipalName   = $user.userPrincipalName
                    DisplayName         = $user.displayName
                    AccountEnabled      = $user.accountEnabled
                    Sku                 = $sku.skuPartNumber
                    AssignedVia         = if ($state.assignedByGroup) { "Group" } else { "Direct" }
                    Group               = if ($state.assignedByGroup) { Get-GroupName $state.assignedByGroup } else { "" }
                    State               = $state.state
                    Error               = $state.error
                    CopilotAppsDisabled = @($state.disabledPlans) -contains $copilotAppsPlanId
                    LastUpdated         = $state.lastUpdatedDateTime
                }
            }
        }
        $url = $page.'@odata.nextLink'
    }
}
$rows = @($rows)

$rows | Export-Csv -Path $OutputPath -Encoding UTF8

foreach ($sku in $skus) {
    $skuRows = @($rows | Where-Object Sku -eq $sku.skuPartNumber)
    $users = @($skuRows | Select-Object -ExpandProperty UserPrincipalName -Unique)
    Write-Host ""
    Write-Host "$($sku.skuPartNumber): $($sku.consumedUnits) of $($sku.prepaidUnits.enabled) seats in use"
    Write-Host "  Users holding it:                $($users.Count)"
    Write-Host "  On disabled accounts:            $(@($skuRows | Where-Object { -not $_.AccountEnabled } | Select-Object -ExpandProperty UserPrincipalName -Unique).Count)"
    Write-Host "  Assigned directly:               $(@($skuRows | Where-Object AssignedVia -eq 'Direct').Count)"
    Write-Host "  Direct and through a group:      $(@($skuRows | Group-Object UserPrincipalName | Where-Object { @($_.Group.AssignedVia | Select-Object -Unique).Count -gt 1 }).Count)"
    Write-Host "  In error:                        $(@($skuRows | Where-Object { $_.State -in 'Error', 'ActiveWithError' }).Count)"
    Write-Host "  Copilot apps plan turned off:    $(@($skuRows | Where-Object CopilotAppsDisabled).Count)"
}
Write-Host ""
Write-Host "Report saved to $OutputPath"

```
[!INCLUDE [More about Azure CLI](../../site/docs/includes/MORE-AZURECLI.md)]
***

## Output

| Column | Description |
|--------|-------------|
| UserPrincipalName | The user holding the license |
| DisplayName | The user's display name |
| AccountEnabled | `False` means the seat is held by an account that cannot sign in |
| Sku | The SKU part number, for example `Microsoft_365_Copilot` |
| AssignedVia | `Direct` or `Group`. A user with both has two rows |
| Group | The display name of the group the license comes from |
| State | `Active`, `ActiveWithError`, `Disabled` or `Error` |
| Error | The assignment error, for example `CountViolation` |
| CopilotAppsDisabled | `True` when the Microsoft 365 Copilot in Productivity Apps plan is turned off in this assignment |
| LastUpdated | When the assignment state last changed |

## References

- [Product names and service plan identifiers for licensing](https://learn.microsoft.com/entra/identity/users/licensing-service-plan-reference)
- [licenseAssignmentState resource type](https://learn.microsoft.com/graph/api/resources/licenseassignmentstate)
- [Remove and delete a license from a former employee](https://learn.microsoft.com/microsoft-365/admin/add-users/remove-former-employee-step-6)

## Contributors

| Author(s) |
|-----------|
| [Elliot Margot](https://github.com/OwnOptic) |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/graph-copilot-license-assignment-report" alt="" width="1" height="1" aria-hidden="true" />
