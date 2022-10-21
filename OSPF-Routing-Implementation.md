## Necessary Commands and Details
* router ospf _instance number_ - where it says instance number, you can ideally put any number there as long as you keep it consistent across the entirety of the network.
*  network _network address_ _wildcard mask_ area 0 - The purpose of this command is to allow the given router to input all of the direct network addresses that they are connected to. The wildcard mask is essentially a reverse subnet mask. /24 turns into 0.0.0.255 and /30 turns into 0.0.0.3. You need to make sure area 0 is inputted in that command so that all routers on the instance can receive this information.
* Always make sure that you are able to see your ospf instance by typing in show ip ospf and the table should pop up
