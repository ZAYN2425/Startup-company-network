# **Router inter vlan config** 

Router>

Router>en

Router#conf t

Enter configuration commands, one per line. End with CNTL/Z.

Router(config)#int gig0/0

Router(config-if)#no sh



Router(config-if)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up



%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up



Router(config-if)#do wr

Building configuration...

\[OK]

Router(config-if)#ex

Router(config)#int gig0/0.10

Router(config-subif)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0.10, changed state to up



%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.10, changed state to up



Router(config-subif)#

Router(config-subif)#

Router(config-subif)#enc

% Incomplete command.

Router(config-subif)#encapsulation dot1Q 10

Router(config-subif)#ip add 192.168.1.1 255.255.255.192

Router(config-subif)#ex

Router(config)#int gig0/0.20

Router(config-subif)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0.20, changed state to up



%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.20, changed state to up



Router(config-subif)#encapsulation dot1Q 20

Router(config-subif)#ip add 192.168.1.65 255.255.255.192

Router(config-subif)#ex

Router(config)#

Router(config)#

Router(config)#int gig0/0.30

Router(config-subif)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0.30, changed state to up



%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to up



Router(config-subif)#

Router(config-subif)#encapsulation dot1Q 30

Router(config-subif)#ip add 192.168.1.129 255.255.255.192

Router(config-subif)#ex







# **Router DHCP config** 

Router#conf t

Enter configuration commands, one per line. End with CNTL/Z.

Router(config)#service dhcp 

Router(config)#ip dhcp pool Admin-Pool

Router(dhcp-config)#network 192.168.1.0 255.255.255.192

Router(dhcp-config)#default-router 192.168.1.1

Router(dhcp-config)#dns-server 192.169.1.1

Router(dhcp-config)#domain-name Admin.com

Router(dhcp-config)#ex

Router(config)#ip dhcp pool Finance-Pool

Router(dhcp-config)#network 192.168.1.64 255.255.255.192

Router(dhcp-config)#default-router 192.168.1.65

Router(dhcp-config)#dns-server 192.169.1.65

Router(dhcp-config)#domain-name Finance.com

Router(dhcp-config)#ex

Router(config)#ip dhcp pool CS-Pool

Router(dhcp-config)#network 192.168.1.128 255.255.255.192

Router(dhcp-config)#default-router 192.168.1.129

Router(dhcp-config)#domain-name CS.com

Router(dhcp-config)#ex

Router(config)#do wr



