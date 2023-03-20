## VMware Implementation
* Head to **Edit > Preferences > VMware VMs > New**

![image](https://user-images.githubusercontent.com/17182175/226237112-e7050326-410b-4dc4-a02b-a9efc5950862.png)
* Select the necessary VM from the provided drop-down menu 

![image](https://user-images.githubusercontent.com/17182175/226237698-e4a433f8-31da-42f7-a92d-36361a1cbc31.png)
* Head to **Edit > Preferences > VMware VMs > Edit > Network**
* Check the box that *Allows GNS3 to override a non-custom VMware adapter

![image](https://user-images.githubusercontent.com/17182175/226238272-b1237055-717e-46ce-aa3c-5f23ef722c71.png)
* Head to **Edit > Preferences > VMware > Advanced Local Settings**
* Adjust the amount of allocated network interfaces you would like configured on your system
* This essentially allows for GNS3 to automatically create the necessary Host-only VMnets for you

![image](https://user-images.githubusercontent.com/17182175/226239101-60934c57-309e-4f7a-82c8-ef5c73bb9fe5.png)

### Important Takeaways
* On MacOSX, VMware Fusion is used instead of VMware Workstation. The user interface of VMware Fusion is different than VMware Workstations, but it interacts in the same way with GNS3, so the same principles apply.
* GNS3 will randomly select an available Host-only VMnet to bridge the VMware virtual machine into the GNS3 topology. VMnet 0 (bridged), VMnet 1 (host-only), and VMnet 8 (NAT) are available in VMware by default, but will not be used by GNS3 for this purpose!
* It is important that any new Host-Only VMnet created for GNS3 to use have the default DHCP for it disabled
* By default, VMnets 2 - 7 are Host-only, and have their own local DHCP servers disabled
* The data of the VMware VMs are stored outside GNS3. This essentially means that any network topology utilizing a VMware VM will not be portable on a different computer. If you want a portable topology you will need to use Qemu.

## Network Topology Integration
*The following demonstration is for example usage only. Please apply your own network information*
* Select your newly created virtual machine and drag it into your topology
* After selecting the *connector icon*-
![image](https://user-images.githubusercontent.com/17182175/226248231-ca5fc9e5-e2fd-4b63-b114-73e14cac4d40.png)
, click the interface and then select another device in the topology to connect the interface to. In this example Ethernet 0 on WindowsServer2019 was selected and the link was joined to the FastEthernet0/0 interface of R1:
![image](https://user-images.githubusercontent.com/17182175/226248159-2f5c177a-cf32-4606-95e6-fcb99ebfae39.png)

* Configure R1 to have the necessary network address 
![image](https://user-images.githubusercontent.com/17182175/226247702-2c5ad9b9-8978-4036-a767-a90ed8df0e88.png)

* Configure your VM instance to have a network address viable for connection with your network topology
![image](https://user-images.githubusercontent.com/17182175/226248853-9b457c46-6bf7-4e2b-8084-5f8f5e3f7df4.png)
* You should now be able to ping between your two instances

_**VM**_-
![image](https://user-images.githubusercontent.com/17182175/226252556-111898dc-5a5b-404c-afd8-ee7050230af1.png)

_**R1**_-
![image](https://user-images.githubusercontent.com/17182175/226265038-bd0d01ca-d080-46ee-b7e7-a4dbe4c1b2e0.png)

### Tip
* When implementing such connections, it is helpful to have other routed devices within the network to allow there to be multiple-available testing capabilities.

![image](https://user-images.githubusercontent.com/17182175/226264301-838feb12-4b3e-49bd-bf76-0cff60d37b7d.png)

## Troubleshooting
_**Wireshark is a great troubleshooter for network activity**_

* If the following error occurs **unable to create NIO Ethernet for bridge 'ethernet0.vnet'**, this will stop bridged-connections from enabling which will ultimately impede your VMware > GNS3 network connectivity. To mitigate this issue, make sure Winpcap is installed and running followed by a `sc config npf start= auto`. Reboot your computer after a successful return.

On Linux, make sure the ubridge command has the proper capabilities by inputting the following commands:

`$ which ubridge`

`/usr/local/bin/ubridge`

`$ getcap /usr/local/bin/ubridge`

`/usr/local/bin/ubridge = cap_net_admin,cap_net_raw+ep`

*If the right capabilities aren't set then type the following:*

`sudo setcap cap_net_admin,cap_net_raw=ep /usr/local/bin/ubridge`

* If this error below occurs:

![image](https://user-images.githubusercontent.com/17182175/226257473-de195d2b-9072-466f-9ee7-fdefd7449b27.png)

It essentially means that there are network configuration rules that have been changed in your MacOSX Firewall/Windows Defender Firewall due to an update or installation. Turn on the *system notification* setting when your firewall blocks something. This is significant because a Windows Security Update will revert any personal changes you have made to the windows firewall and you will need to fix it again.



* If you receive an ICMP timeout error:

![image](https://user-images.githubusercontent.com/17182175/226263381-68fd031a-f3a4-4427-80b2-7a1febf30d36.png)
 
This is going to be caused by the default firewall settings presented in the VM. It is important to adjust the Windows Defender Firewall rules so that all established connections can be routed effectively without interruption. Be mindful when altering any Windows Defender Firewall rules due to the external implications that may arise.

**Utilize the following documentation to workaround Windows Defender Firewall antics mentioned above**
* **[ICMP Group Policy Integration](https://github.com/JMUAG/Senior-Capstone-Project/wiki/Group-Policy---Inbound-Rule-Implementation)**



