# AD Learning Path 13 — Design an OU Structure

> **Level:** Beginner  
> **Series:** Activity 13 of 64

## Objective
Create an OU hierarchy that supports Group Policy and least-privilege delegation without mirroring every temporary detail of an organization chart.

## Prerequisites
- Understanding of AD objects and distinguished names
- Permission to create OUs
- Documented naming convention

## Procedure
1. Design top-level OUs for `Users`, `Workstations`, `Servers`, `Groups`, `Service Accounts`, and `Admin`.
2. Create child OUs only where a different policy or delegation boundary is required.
3. Enable accidental-deletion protection.
4. Move test objects from default containers into the correct OUs.
5. Document GPO links and delegated owners separately from object location.

## Implementation
```powershell
$DomainDN = (Get-ADDomain).DistinguishedName
$OUs = @('Users','Workstations','Servers','Groups','Service Accounts','Admin')
foreach ($Name in $OUs) {
    if (-not (Get-ADOrganizationalUnit -LDAPFilter "(ou=$Name)" -SearchBase $DomainDN -SearchScope OneLevel -ErrorAction SilentlyContinue)) {
        New-ADOrganizationalUnit -Name $Name -Path $DomainDN -ProtectedFromAccidentalDeletion $true
    }
}
New-ADOrganizationalUnit -Name 'Tier 0' -Path "OU=Admin,$DomainDN" -ProtectedFromAccidentalDeletion $true
New-ADOrganizationalUnit -Name 'Member Servers' -Path "OU=Servers,$DomainDN" -ProtectedFromAccidentalDeletion $true
```

## Validation
```powershell
Get-ADOrganizationalUnit -Filter * -Properties ProtectedFromAccidentalDeletion |
    Sort-Object DistinguishedName |
    Select-Object Name,DistinguishedName,ProtectedFromAccidentalDeletion
```

## Evidence
Capture the OU diagram, PowerShell inventory, protection state, example object placement, rationale for each child OU, deviations, errors/remediation, and final result under `evidence/`.

## Troubleshooting
- Duplicate OU name: check the intended parent DN.
- Move denied: verify source and destination permissions.
- Deletion blocked: protection is working; remove it only for deliberate cleanup.

## Security notes
OUs are administration and policy scopes, not security boundaries. Avoid broad delegation at the domain root. Keep privileged identities in dedicated OUs.

## Cleanup
Disable protection only on empty disposable lab OUs, then delete them deliberately.

## References
- Microsoft Learn: Designing an OU structure
- Microsoft Learn: `New-ADOrganizationalUnit`

## Next activity
`AD-Learning-Path-14-Create-and-Manage-a-Domain-User`
