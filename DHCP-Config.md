## Configuring DHCP server
- Enable DHCP service located in the service tab
- Change the last octet in the starting pool to whatever you desire, but make sure there are enough host ip addresses available for your server pool
- Server pool is going to be your default pool
- Default gateway is going to be the IP address of the router
- Establish DNS
- Input the starting IP address and proper subnet mask of the network
- Input the Maximum users and make sure they match your subnet table

## DHCP Relay
- You need to run the ip helper-address command (enable, config t, interface vlan x) and run it with the IP address if the DHCP server

##Tips
- Make sure the DHCP server has an IP of (for example) 10.0.17.2 and that the gateway is 10.0.17.1