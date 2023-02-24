## Windows Server 2019 & Active Directory PowerShell Automation
**sconfig > 6 > Download (A)ll necessary updates**
### Active Directory Domain Services
* Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools
* Install-ADDSForest -DomainName "**Domain Name**.local" > **[Y]**
**Verify above by using Get-ADDomain**
* New-ADUser -Name **Account Name** -AccountPassword(Read-Host -AsSecureString AccountPassword) -PassThru | Enable-ADAccount
### DNS
* Get-WindowsFeature | where {($_.name -like "DNS")}
* Install-WindowsFeature DNS -IncludeManagementTools
* Add-DnsServerPrimaryZone -NetworkID **Network Address**/**CIDR** -ZoneFile "**DNS IP Address**.in-addr.arpa.dns"
* Add-DnsServerForwarder -IPAddress 8.8.8.8 (google) -PassThru
** Verify this by utilizing the Test-DnsServer cmdlet**
* Test-DnsServer -IPAddress **DNS IP Address** -ZoneName "**Domain Name".local"
### [DNS "A" Record Implementation via Powershell](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecorda?view=windowsserver2022-ps)
### [DNS "PTR" Record Implementation via Powershell](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordptr?view=windowsserver2022-ps)

## Organizational Unit Interface PowerShell Automation
### Organizational Unit Creation
* $OUName = Read-Host -Prompt "What is the name of the OU you are creating?"
* New-ADOrganizationalUnit -Name $OUName -ProtectedFromAccidentalDeletion $False
* redirusr "OU=$OUName,DC=**domain name**,DC=local"
### Account Creation 
* $NewUser = Read-Host -Prompt "What name do you want to give to your user?"
* $NewPass = Read-Host -Prompt "Enter the password you would like (Windows Credential Requirements in Mind)" -AsSecureString
* $NewDesc = Read-Host -Prompt "What description would you want to give your user?"
* New-LocalUser -AccountNeverExpires -Name $NewUser -Password $NewPass -PasswordNeverExpires -Description $NewDesc

**You can verify this by utiling the Get-LocalUser cmdlet**

* Get-LocalUser -Name "jahseem"
### Group Creation
* $NewGroup = Read-Host -Prompt "What is the name of the group that you're creating?"
* $OU = Read-Host -Prompt "Enter the name of your created OU:"
* New-ADGroup -Name $ NewGroup -GroupCategory Security -GroupScope Global -DisplayName $NewGroup -Path "OU=$OU,DC=jahseem,DC=local"

**You can add a user to a group using the Add-ADGroupMember cmdlet**

* Add-ADGroupMember -Identity $GroupName -Members $UserName