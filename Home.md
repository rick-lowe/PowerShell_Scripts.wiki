Welcome to the PowerShell_Scripts wiki!
Test 
``
$data = Import-Csv myusers.csv
foreach ($user in $data)
{
$upn = $user.users
if (!(Get-ADUser -Filter {UserPrincipalName -eq $upn}))
{
Write-Output “$upn doesn’t exist”
}
}
``