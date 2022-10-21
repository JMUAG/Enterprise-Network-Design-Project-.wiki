## Useful commands
- enable (allows you to begin your manual routing process)
- config (allows you to enter the manual configuration settings inside the device)
- interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
- switchport access vlan x (defines the vlan for all ports in the range)
- ip routing (turns on routing on multilayer switches)
- interface vlan 100 (brings you into vlan interface config mode)
- ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)

## Important Concepts for Me
- Trunk Ports - multiple
- Access Ports - single
- Make sure VLAN Switches and Routers are on Trunk
- Make sure all VLANs are present in the VLAN database
