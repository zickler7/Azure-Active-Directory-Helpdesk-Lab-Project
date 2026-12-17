# Offboarding a User in Active Directory

**Environment:** Windows Server domain controller (`dc01`) in Azure, domain `lab.local`
**Scenario:** Jane Smith (`jsmith`) has left the company. Her access must be removed safely and the account kept for audit.

## Why not just delete the account?
Deleting removes the account's history and SID, which makes it hard to investigate problems or restore access if the leaver comes back. Standard practice is to **disable, strip access, and move** the account, then delete it after a retention period.

## Steps

### 1. Check the account's current state
```powershell
Get-ADUser -Identity jsmith -Properties Enabled,MemberOf
```
The account is enabled and a member of the Helpdesk group.

![Before offboarding](screenshots/01-before-offboarding.png)

### 2. Disable the account
```powershell
Set-ADUser -Identity jsmith -Enabled $false
```
She can no longer sign in. `Enabled : False` confirms it.

![Account disabled](screenshots/02-account-disabled.png)

### 3. Remove group memberships
```powershell
Remove-ADGroupMember -Identity Helpdesk -Members jsmith -Confirm:$false
```
This removes the permissions she inherited from the group. `MemberOf : {}` confirms it.

![Groups removed](screenshots/03-groups-removed.png)

### 4. Move the account to a Disabled OU
```powershell
New-ADOrganizationalUnit -Name 'Disabled' -Path 'DC=lab,DC=local'
Move-ADObject -Identity '<ObjectGUID>' -TargetPath 'OU=Disabled,DC=lab,DC=local'
```
Keeping leavers in one OU makes them easy to audit and clean up later.

![Moved to Disabled OU](screenshots/04-moved-to-disabled-ou.png)

## Result
The account is disabled, has no group memberships, and sits in `OU=Disabled`.

## What I learned
- The order matters: disable first so access stops immediately, then clean up.
- Using the ObjectGUID avoids typos in long distinguished names.
- In a real company, this would also include removing mailbox access, licences and MFA devices, and following the HR leaver ticket.

## Next improvement
Automate this for several leavers from a CSV file (see `03-bulk-offboarding`).
