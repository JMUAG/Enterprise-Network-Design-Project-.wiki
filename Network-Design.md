## Phase 1: Burlington Network
### Base the network topology off of the real-world interface
* Setup an IP Table for the necessary networks
* Begin Burlington, VT configs
* Implement the necessary vlans on the three muti-layer switches (Division was only implemented on Central due to the fact that all of the Division Heads have offices in this region of campus)
  * [VLAN Configs](https://github.com/JMUAG/CCC-410ITS-05/wiki/VLAN-Configuration)
* Make the necessary Ethernet connections either Access or Trunk depending on the instance
* Establish necessary PCs to test VLAN Configuration is successful
* Establish a Router for the FinneyQuad Student Dormitories
* Implement a VLAN Configuration for the Green House that is separate from the Student Dormitories
* Initiate intranet connection test
* Initiate connections with Main Border Router

<img width="603" alt="Screen Shot 2022-10-21 at 4 12 47 AM" src="https://user-images.githubusercontent.com/17182175/197147111-bc6e7ab0-b863-456e-9dcf-b75c3e9fafb9.png">

## Phase 2: International
* Begin implementation of Montreal, Canada configs
* Begin implementation of Dublin, Ireland configs
* Implement the necessary VLANs on the muti-layer switches (Student, Professor, Admin)
* Implement the respective IP Addresses associated with each VLAN
* Make the necessary Ethernet connections either Access or Trunk depending on the instance
* Establish multilayer switches for the Montreal and Dublin Campuses
* Implement the necessary VLANs for these campuses (Student, Professor, Admin)
* Implement the respective IP Addresses associated with each VLAN
* Establish necessary PCs to test VLAN Configuration is successful (Student, Professor, Admin)

<img width="486" alt="Screen Shot 2022-10-21 at 2 27 52 PM" src="https://user-images.githubusercontent.com/17182175/197264652-47974c34-b2f5-4c5f-aa1f-ccbad9ae5808.png">


## Phase 3: OSPF

## Phase 4: BGP

## Essential Syntax:
* Sh vlan-switch br - shows you a table of all documented VMs on said routing device
* Switchport mode (trunk/access) - alters the type of VLAN configuration on the device 
* Switchport trunk allowed vlan (add/remove) (vlan) - allows you to remove or add ports to the allocated trunk list
* Show interfaces (interface id) switchport - Verifies your entries in the Trunking VLANs Enabled field of the display.
* Sh ip int br - Show IP interface brief - Allows the user to view the assigned network interfaces
* Copy run start - allows for router configurations to be saved to the user system
* Sh run | sec router bgp - allows for the BGP protocol to be illustrated on the system
* Sh run | sec router ospf - allows for the OSPF protocol to be illustrated on the system

## References
* [Cisco Router Iso for GSN3](https://networkrare.com/free-download-cisco-ios-images-for-gns3-and-eve-ng/)
* [Multilayer Switch Implementation](https://docs.gns3.com/docs/using-gns3/beginners/switching-and-gns3/)
* [Cisco Switch Trunking](https://www.section.io/engineering-education/vlan-trunking/)
* [VLAN Trunking CLI](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst_digital_building_series_switches/software/15-2_5_ex/configuration_guide/b_1525ex_consolidated_cdb_cg/b_1525ex_consolidated_cdb_cg_chapter_0110101.pdf)
* [VLAN Trunking](https://www.hackingdna.com/2021/04/trunking-on-gns3.html)
* [Cisco OSPF CLI](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/xe-16/iro-xe-16-book/iro-cfg.html)
* [BGP CLI](https://www.rogerperkin.co.uk/bgp/bgp-peer-wrong/)
* [Champlain Burlington Map](https://vtroundtable.org/wp-content/uploads/2017/08/Champlain-College-Campus-Map.pdf)
