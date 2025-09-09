# Startup Company Branch Network 

This project designs and implements a branch office network for XYZ Company using Cisco Packet Tracer.  
It includes VLAN segmentation, inter-VLAN routing, DHCP, and wireless access points for three departments.

---

## 📜 Problem Statement
XYZ Company needs a network that:
- Uses one router and one switch
- Creates 3 VLANs for Admin/IT, Finance/HR, and Customer Service
- Provides DHCP-based automatic IPv4 addressing
- Connects laptops, PCs, and smartphones (wired + wireless)
- Enables inter-department communication

---

## 🖼 Network Topology
![Network Topology](topology.png)

---

## 🗂 IP Addressing & VLAN Plan

| Department       | VLAN ID | Subnet             | Gateway        |
|------------------|--------|------------------|---------------|
| Admin/IT         | 10     | 192.168.1.0/26   | 192.168.1.1   |
| Finance/HR       | 20     | 192.168.1.64/26  | 192.168.1.65  |
| Customer Service | 30     | 192.168.1.128/26 | 192.168.1.129 |

---

## ⚙ Configuration Summary
- *Router-on-a-stick* with sub-interfaces for each VLAN
- *DHCP pools* created for each VLAN
- *Trunk port* configured between switch and router
- *Wireless APs* with department-specific SSIDs
- *Inter-VLAN communication* tested with successful ping

---

## 🧪 Testing & Verification
- All devices receive IP addresses automatically via DHCP
- Devices in different VLANs can communicate
- Wireless devices can connect and access resources

---

## 📂 Files in This Repository
- Network.pkt → Main Packet Tracer project file
- topology.png → Network topology diagram
- configs/router-config.txt → Router running configuration
- configs/switch-config.txt → Switch running configuration
- ip_plan.txt → VLAN and IP addressing plan

---

## 🚀 Future Improvements
- Configure *ACLs* to restrict access between VLANs
- Configure *NAT* for internet access simulation
- Implement *switchport security* on access ports"# Startup-company-network" 
"# Startup-company-network" 
"# Startup-company-network" 
