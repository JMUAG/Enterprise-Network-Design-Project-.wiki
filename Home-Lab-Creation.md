## VMware Workstation Pro Setup
* Edit thee NAT external connection in order to imitate your selected network
![image](https://user-images.githubusercontent.com/17182175/223786944-113e7556-1df2-469e-9163-fb875527c628.png)
* Now it's time to add new networks that are necessary for implementation
* Vmnet 4
* Host only connection
* Change the IP address 
![image](https://user-images.githubusercontent.com/17182175/223787440-ee516c35-a154-49f7-a147-929d9cb3e3d4.png)
* Repeat the above steps for 5 & 6
* Disable DHCP
This will be taking care of networking

## Kali
* Change the default location for virtual machines
* Monitor the default hardware compatibility
* Select your chosen ISO
* Choose your operating system - Linux - Ubuntu 64-bit
* Create a new folder to store it
* Give the disk capacity at least 40 GB - nessus
* Take the following file and open it in notepad to make the following config adjustments
![image](https://user-images.githubusercontent.com/17182175/223788229-d51a6fb1-48db-4caa-8223-f47f7b04f9de.png)
* For all of your vms, it is important to edit this setting in the file 
![image](https://user-images.githubusercontent.com/17182175/223788331-5304f8a9-1418-4474-81bf-49c70b88f9c0.png)
* Open up VMware and head towards Edit > Virtual Network Editor **requires sudo**
  * Go through the defaults and make the username and fullname ‘deployer’
  * Use a memorable password so that you can clone the vm later
If setting up on a host machine, you would want to encrypt it
Install the Grub Loader
The location is /dev/sda
Now it is time to clone our kali base
**linked clone**



