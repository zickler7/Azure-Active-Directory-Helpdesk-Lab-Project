# Knowledge Base

How-to articles for common helpdesk requests in the `lab.local` domain. Run PowerShell as an administrator on `dc01`. Examples use the test user `jsmith`.

## KB001: Reset a password

Verify the caller's identity first.

```powershell
Set-ADAccountPassword -Identity jsmith -Reset -NewPassword (Read-Host -AsSecureString 'Temporary password')
Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true
```

## KB002: Unlock an account

Verify the caller's identity first.

```powershell
Get-ADUser -Identity jsmith -Properties LockedOut
Unlock-ADAccount -Identity jsmith
```

If it locks again, check for an old password saved on a phone or mapped drive.

## KB003: Onboard a new user

```powershell
New-ADUser -Name 'Jane Smith' -SamAccountName jsmith -Path 'OU=Lab,DC=lab,DC=local' -AccountPassword (Read-Host -AsSecureString 'Temporary password') -ChangePasswordAtLogon $true -Enabled $true
Add-ADGroupMember -Identity Helpdesk -Members jsmith
```

## KB004: Offboard a leaver

```powershell
Disable-ADAccount -Identity jsmith
Remove-ADGroupMember -Identity Helpdesk -Members jsmith
$user = Get-ADUser -Identity jsmith
$ou = Get-ADOrganizationalUnit -Filter {Name -eq 'Disabled'}
Move-ADObject -Identity $user.DistinguishedName -TargetPath $ou.DistinguishedName
```
