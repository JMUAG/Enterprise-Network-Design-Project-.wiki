## Organizational Unit Interface PowerShell Automation
### Organizational Unit Creation
* $OUName = Read-Host -Prompt "What is the name of the OU you are creating?"
* New-ADOrganizationalUnit -Name $OUName -ProtectedFromAccidentalDeletion $False
* redirusr "OU=$OUName,DC=jahseem,DC=local"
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

## Pen Tester Implementation
### [Choco Packages](https://community.chocolatey.org/) 
* Utilize whatever OS you want, turn off firewall/defender, lookup exploits in outdated/older versions of software (or the OS itself), 
* Look for a Proof Of Concept for the exploit - this way you can see it being performed and know what to do. 
* Finally download the package from [Chocolatey](https://community.chocolatey.org/) and install/run it.
 
### [Pen Tester Home Lab Creation](https://drive.google.com/file/d/1skcPHZfD3DC12l3LiQkmBpy0QgU7b370/view?usp=sharing)
* Utilizes; Vyos, Kali, Centos, and VMware
### [Metasploit Utilization](https://docs.google.com/document/d/1Y3TNRpBpc6F9zn7sXy27bUag_kde0FNz7deEB_97w1Y/edit)
* Detailed doc on how to use metasploit on your home lab
### [Reverse Shells & Weevely Utilization](https://docs.google.com/document/d/1QfJNGt09jWaXWKGwNB0y3TROSL6ElGPrUj2xHO0CTvU/edit)
* Detailed doc on how reverse shells functions along with an example of one being utilized.
