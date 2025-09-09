# **Switch config for Vlans** 

## **Access Mode**



Switch>en 

Switch#config t

Enter configuration commands, one per line. End with CNTL/Z.

Switch(config)#int range fa0/2-4

Switch(config-if-range)#switchport mode access 

Switch(config-if-range)#switchport access vlan 10

% Access VLAN does not exist. Creating vlan 10

Switch(config-if-range)#int range fa0/5-7

Switch(config-if-range)#switchport mode access 

Switch(config-if-range)#switchport access vlan 20

% Access VLAN does not exist. Creating vlan 20

Switch(config-if-range)#

Switch(config-if-range)#

Switch(config-if-range)#int range fa0/8-10

Switch(config-if-range)#switchport mode access 

Switch(config-if-range)#switchport access vlan 30

% Access VLAN does not exist. Creating vlan 30

Switch(config-if-range)#

Switch(config-if-range)#

Switch(config-if-range)#

Switch(config-if-range)#do wr

Building configuration...

\[OK]

Switch(config-if-range)#ex







##  **Trunk Mode**



Switch(config)#int fa0/1 

Switch(config-if)#switchport mode trunk

Switch(config-if)#do wr



