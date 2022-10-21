_Essentially, BGP allows the routers to become aware of the neighboring networks that it may be connected to_
## Setup 
- Always set the default route to the main router that is in the middle of all traffic or the one that is the last router before it hits the router
- It is able to work hand and hand with OSPF
- ip route 0.0.0.0 0.0.0.0 _ip of router_
- Inside OSPF, you have to input: default-information originate
- Inside BGP, you have to input: redistribute ospf _instance number_

## Implementation
- router bgp _instance number_
- config-router: neighbor _ip of peer_ remote-as _instance number_
- config-router: network _network being used on router_ mask _network subnet mask_
