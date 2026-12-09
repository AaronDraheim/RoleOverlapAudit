# Microsoft Entra User Role Overlap Analyzer

A read-only PowerShell script that reviews Microsoft Entra role assignments and helps identify roles that may overlap or be potentially redundant.

The report is designed to be easy to review: each user appears once, with their assigned roles and overlap findings shown in separate columns.

## What the script does

The script can audit:

1. All user accounts in the tenant
2. Enabled user accounts only
3. One specific user by user principal name (UPN)

For each user, it:

- Lists all directly assigned, active Microsoft Entra roles
- Counts assigned roles
- Finds roles with overlapping permission actions
- Finds roles whose listed actions may be covered by multiple other assigned roles
- Shows which assigned roles provide that coverage
- Keeps comparisons within the same assignment scope
- Exports one row per user to Excel or CSV

The script does **not** modify or remove role assignments.

## Report columns

| Column | Description |
| --- | --- |
| `User` | User principal name |
| `AccountEnabled` | Whether the user account is enabled |
| `AssignedRoleCount` | Number of directly assigned active roles |
| `AssignedRoles` | All roles assigned to the user |
| `PotentiallyRedundantRoleCount` | Number of roles fully covered by the exact listed actions of other assigned roles |
| `PotentiallyRedundantRoles` | Specific roles that may require review |
| `CoveredByAssignedRoles` | Other assigned roles that provide the combined coverage |
| `PartialOverlapPairCount` | Number of role pairs that share actions but still have unique actions |
| `PartialOverlapPairs` | Specific role pairs and their overlap counts |
| `RoleCoverageSummary` | Coverage percentage and unique action count for each role |
| `AssignmentScopes` | Directory or application scope for each assignment |
| `ValidationStatus` | Reminder that findings require manual validation |

## Requirements

- PowerShell 7 or later
- Microsoft Graph PowerShell modules:
  - `Microsoft.Graph.Authentication`
  - `Microsoft.Graph.Users`
  - `Microsoft.Graph.Identity.Governance`
- Microsoft Graph delegated permissions:
  - `User.Read.All`
  - `RoleManagement.Read.Directory`

Install the required modules if needed:

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
Install-Module Microsoft.Graph.Users -Scope CurrentUser
Install-Module Microsoft.Graph.Identity.Governance -Scope CurrentUser
```

### Optional Excel export

For the best report format, install the community `ImportExcel` module:

```powershell
Install-Module ImportExcel -Scope CurrentUser
```

The script does not install this module automatically.

If `ImportExcel` is unavailable, the script attempts to use locally installed Microsoft Excel on Windows. If neither option is available, it exports the same one-row-per-user report as CSV.

## Run the script

Start the script from PowerShell 7:

```powershell
.\Entra-UserRoleOverlap-PowerShell_final.ps1
```

The interactive menu provides these options:

```text
0. Disconnect and reconnect Microsoft Graph
1. Audit all user accounts
2. Audit enabled user accounts only
3. Audit a specific UPN
```

The script prompts for an export folder before retrieving tenant data. Press **Enter** to use the default folder:

```text
Documents\EntraRoleOverlap
```

## Noninteractive examples

Audit one user:

```powershell
.\Entra-UserRoleOverlap-PowerShell_final.ps1 `
    -Mode UPN `
    -UserPrincipalName "admin@contoso.com"
```

Audit enabled accounts and specify the output folder:

```powershell
.\Entra-UserRoleOverlap-PowerShell_final.ps1 `
    -Mode Enabled `
    -OutputDirectory "C:\Temp\EntraRoleAudit"
```

Audit all user accounts:

```powershell
.\Entra-UserRoleOverlap-PowerShell_final.ps1 `
    -Mode All `
    -OutputDirectory "C:\Temp\EntraRoleAudit"
```

## How to interpret the findings

### Potentially redundant role

A role is flagged when all of its exact listed permission actions are also present across one or more other roles assigned to the same user at the same scope.

Example:

- Role A has 10 listed actions
- Role B covers 6 actions
- Role C covers the remaining 4 actions
- The report flags Role A for review and lists Roles B and C as the covering roles

This is a review candidate, not an automatic removal recommendation.

### Partial overlap

A partial overlap means two roles share some permission actions, but each role still has unique actions.

Example:

```text
Global Administrator <> Teams Administrator
24 shared actions; 242/9 unique actions
```

This does not mean either role is redundant.

## Important limitations

The script currently evaluates:

- Direct user role assignments
- Active assignments
- Exact `allowedResourceActions` strings
- Assignments with identical directory and application scopes

The script does not currently calculate:

- Roles inherited through role-assignable groups
- PIM eligible-only assignments
- Semantic expansion of wildcard actions
- The effect of permission conditions
- Service-specific authorization behavior
- Business need for an assignment
- Whether removing a role is safe

Always validate the report against assignment scope, PIM, group inheritance, conditions, operational requirements, and least-privilege design before changing access.

## Scale

A user with 50 assigned roles produces up to 1,225 pairwise comparisons:

```text
50 × 49 ÷ 2 = 1,225
```

This volume is manageable, but long text fields can approach Excel's 32,767-character cell limit. The script caps oversized text fields and marks them as truncated to keep the workbook valid.

## Sample script disclaimer

The sample script is not supported under any Microsoft standard support program or service. The sample script is provided **AS IS** without warranty of any kind. Use of the script and any access changes based on its output remain the responsibility of the administrator running and reviewing it.

## Microsoft documentation

- [Microsoft Entra role definitions](https://learn.microsoft.com/entra/identity/role-based-access-control/role-definitions-list)
- [Microsoft Entra built-in role permissions](https://learn.microsoft.com/entra/identity/role-based-access-control/permissions-reference)
- [Microsoft Entra RBAC overview](https://learn.microsoft.com/entra/identity/role-based-access-control/custom-overview)
- [Microsoft Graph role permission resource](https://learn.microsoft.com/graph/api/resources/unifiedrolepermission)
- [Microsoft Graph PowerShell authentication](https://learn.microsoft.com/powershell/microsoftgraph/authentication-commands)
