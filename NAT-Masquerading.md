# Setup

*The networks illustrated below are abstract for implementation*

- Interface *whatever ethernet or serial* *interface number*
- Interface fastethernet 0/0
- Ip address *ip* *subnet mask*
- Ip address 10.0.0.1 255.0.0.0
- Always followed by a no shutdown
- Ip routing 
- Ip route 30.0.0.0 255.0.0.0 20.0.0.1
- Anybody in the 30.0.0.0 network is going to go to 20.0.0.1 so any directed traffic will go this way
- Ip route 50.0.0.0 255.0.0.0 20.0.0.2
- Anybody in the 50.0.0.0 network is going to be directed to 20.0.0.2

# NAT interfaces
*The networks illustrated below are abstract for implementation*
- Interface fastethernet 0/0
- Ip nat inside
- Interface serial 0/0/0
- Ip nat outside
- If they are accessing 50.0.0.1, they are actually accessing the private server of 10.0.0.2
- Also must create a new static rule
- Ip nat inside source static 10.0.0.2 50.0.0.1
- Translates anybody going to 50.0.0.1 to 10.0.0.2

# PAT interfaces
*The networks illustrated below are abstract for implementation*
- Ip nat pool test is the range of ip addresses that the internal clients can use
- Ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
- Access list allows you to define which internal IP can be used by the Public IP pool
- Access-list 1 permit 192.168.0.0 0.0.0.255
- Basically you have to allow the access-list 1 address to be translated to the PAT IP from pool ‘test’ when going from the private network to the internet. Overload allows the IP tobe used by to 64,000 clients
- The entire process is similar to DHCP
- Ip nat inside source list 1 pool test overload
- After ping to the server, you are able to see the translations by using show ip nat translation