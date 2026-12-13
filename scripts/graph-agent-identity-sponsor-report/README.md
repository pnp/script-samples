# Find Microsoft Entra agent identities with no active sponsor

## Summary

Agents that use Microsoft Entra Agent ID, such as the ones Copilot Studio creates, each have an agent identity in the tenant, and each agent identity is meant to have a sponsor: the person or group accountable for whether the agent is still needed and what it can access. A sponsor is required when an agent identity is created, but people move and leave, and the Agent ID guidance is to maintain sponsorship so it survives that. This script lists every agent identity with its blueprint, sponsors and owners, and flags the ones that need a sponsor:

- agent identities with no sponsor at all.
- agent identities whose sponsors are all disabled user accounts. A group sponsor is treated as active.
- agent identities with neither a sponsor nor an owner, so nobody but an administrator can act on them.
- agent identities that are disabled (`accountEnabled` is false), to review for deletion.

It writes one CSV row per agent identity and prints a summary, including how many agent identities come from each blueprint, for example the Microsoft Copilot Studio agent identity blueprint.

![Example Screenshot](assets/preview.png)

The script only sends GET requests to Microsoft Graph v1.0 and changes nothing. Sign in first with `az login --allow-no-subscriptions`, using an account that can read service principals in Microsoft Entra ID; the List agentIdentity sponsors page lists Global Reader and Directory Readers among the roles that can. It needs PowerShell 7.

# [Azure CLI](#tab/azure-cli)

```powershell
# Run "az login --allow-no-subscriptions" first, as an account that can read service principals in Microsoft Entra ID.

param(
    [string]$OutputPath = ".\$(Get-Date -Format 'yyyy-MM-dd')-AgentIdentitySponsors.csv",
    [int]$PageSize = 999
)

# The token comes from Azure CLI. "az rest" is not used for the calls because on Windows it runs
# through az.cmd, which splits a nextLink URL on its "&" and breaks paging.
$token = az account get-access-token --resource-type ms-graph --query accessToken --output tsv --only-show-errors
if ($LASTEXITCODE -ne 0 -or -not $token) { throw "Run 'az login --allow-no-subscriptions' first." }
$headers = @{ Authorization = "Bearer $token" }
$graph = "https://graph.microsoft.com/v1.0"

function Get-GraphCollection([string]$Url) {
    while ($Url) {
        $page = Invoke-RestMethod -Method Get -Uri $Url -Headers $headers
        $page.value
        $Url = $page.'@odata.nextLink'
    }
}

# Agent identities point at their blueprint by app ID. The blueprint principal in this tenant carries
# its name, also for blueprints published by another organization, such as the Copilot Studio one.
$blueprintNames = @{}
function Get-BlueprintName([string]$AppId) {
    if (-not $AppId) { return "" }
    if (-not $blueprintNames.ContainsKey($AppId)) {
        try {
            $blueprintNames[$AppId] = (Invoke-RestMethod -Method Get -Headers $headers `
                -Uri "$graph/servicePrincipals(appId='$AppId')?`$select=displayName").displayName
        }
        catch {
            Write-Warning "Could not read the blueprint principal for app $AppId, its app ID is reported instead."
            $blueprintNames[$AppId] = $AppId
        }
    }
    return $blueprintNames[$AppId]
}

$agents = @(Get-GraphCollection ("$graph/servicePrincipals/microsoft.graph.agentIdentity" +
    "?`$select=id,displayName,accountEnabled,agentIdentityBlueprintId,createdDateTime&`$top=$PageSize"))

if ($agents.Count -eq 0) {
    Write-Host "No agent identity in this tenant."
    return
}

$rows = foreach ($agent in $agents) {
    $sponsors = @(Get-GraphCollection ("$graph/servicePrincipals/$($agent.id)/microsoft.graph.agentIdentity/sponsors" +
        "?`$select=id,displayName,userPrincipalName,accountEnabled"))
    $owners = @(Get-GraphCollection "$graph/servicePrincipals/$($agent.id)/owners?`$select=id")

    # A sponsor can be a user or a group. Only a user has accountEnabled, so a group counts as active.
    $activeSponsors = @($sponsors | Where-Object { $_.'@odata.type' -ne '#microsoft.graph.user' -or $_.accountEnabled })

    [PSCustomObject]@{
        AgentIdentity      = $agent.displayName
        AgentIdentityId    = $agent.id
        AccountEnabled     = $agent.accountEnabled
        Blueprint          = Get-BlueprintName $agent.agentIdentityBlueprintId
        Created            = $agent.createdDateTime
        Sponsors           = ($sponsors | ForEach-Object { if ($_.userPrincipalName) { $_.userPrincipalName } else { $_.displayName } }) -join "; "
        SponsorCount       = $sponsors.Count
        ActiveSponsorCount = $activeSponsors.Count
        OwnerCount         = $owners.Count
        NeedsSponsor       = $activeSponsors.Count -eq 0
    }
}
$rows = @($rows)

$rows | Export-Csv -Path $OutputPath -Encoding UTF8

Write-Host ""
Write-Host "Agent identities:                     $($rows.Count)"
Write-Host "  Disabled (accountEnabled false):    $(@($rows | Where-Object { -not $_.AccountEnabled }).Count)"
Write-Host "  With no sponsor:                    $(@($rows | Where-Object SponsorCount -eq 0).Count)"
Write-Host "  Whose sponsors are all disabled:    $(@($rows | Where-Object { $_.SponsorCount -gt 0 -and $_.ActiveSponsorCount -eq 0 }).Count)"
Write-Host "  With neither a sponsor nor owner:   $(@($rows | Where-Object { $_.SponsorCount -eq 0 -and $_.OwnerCount -eq 0 }).Count)"
Write-Host ""
Write-Host "By blueprint:"
$rows | Group-Object Blueprint | Sort-Object Count -Descending | ForEach-Object {
    Write-Host ("  {0,4}  {1}" -f $_.Count, $_.Name)
}
Write-Host ""
Write-Host "Report saved to $OutputPath"
```
[!INCLUDE [More about Azure CLI](../../site/docs/includes/MORE-AZURECLI.md)]
***

## Output

| Column | Description |
|--------|-------------|
| AgentIdentity | The agent identity's display name |
| AgentIdentityId | Its object ID, to look it up in the Microsoft Entra admin center |
| AccountEnabled | `False` means the agent identity is disabled |
| Blueprint | The display name of the agent identity blueprint it was created from |
| Created | When the agent identity was created |
| Sponsors | The sponsors' user principal names, or the group display names |
| SponsorCount | Number of sponsors |
| ActiveSponsorCount | Sponsors that are groups or enabled user accounts |
| OwnerCount | Number of owners |
| NeedsSponsor | `True` when there is no active sponsor |

## References

- [Administrative relationships in Microsoft Entra Agent ID (owners, sponsors, and managers)](https://learn.microsoft.com/entra/agent-id/agent-owners-sponsors-managers)
- [agentIdentity resource type](https://learn.microsoft.com/graph/api/resources/agentidentity)
- [List agentIdentity sponsors](https://learn.microsoft.com/graph/api/agentidentity-list-sponsors)

## Contributors

| Author(s) |
|-----------|
| [Elliot Margot](https://github.com/OwnOptic) |


[!INCLUDE [DISCLAIMER](../../site/docs/includes/DISCLAIMER.md)]
<img src="https://m365-visitor-stats.azurewebsites.net/script-samples/scripts/graph-agent-identity-sponsor-report" alt="" width="1" height="1" aria-hidden="true" />
