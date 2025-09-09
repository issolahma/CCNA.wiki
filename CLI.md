# Cisco CLI Configuration Cheat Sheet

---

## VLAN

```bash
# Create VLAN and name it
Switch(config)\# vlan <VLAN_ID>
Switch(config-vlan)\# name <VLAN_NAME>

# Assign VLAN to interface
Switch(config)\# interface <interface_id>
Switch(config-if)\# switchport mode access
Switch(config-if)\# switchport access vlan <VLAN_ID>
```
---

## NAT-PAT
```bash
# Define inside and outside interfaces
Router(config)\# interface <inside_interface>
Router(config-if)\# ip nat inside

Router(config)\# interface <outside_interface>
Router(config-if)\# ip nat outside

# Configure NAT overload (PAT) for inside network
Router(config)\# access-list 1 permit <inside_subnet> <wildcard_mask>
Router(config)\# ip nat inside source list 1 interface <outside_interface> overload
```
---

## ACL
```bash
# Standard ACL (filter by source IP)
Router(config)\# access-list <1-99> permit/deny <source_ip> <wildcard_mask>
Router(config)\# interface <interface_id>
Router(config-if)\# ip access-group <acl_number> in|out
```
---

## VTP
```bash
# Set VTP domain
Switch(config)\# vtp domain <domain_name>

# Set VTP mode (server/client/transparent)
Switch(config)\# vtp mode server|client|transparent

# Set VTP password (optional)
Switch(config)\# vtp password <password>
```
---

## STP
```bash
# Enable Rapid PVST+ (default on many switches)
Switch(config)\# spanning-tree mode rapid-pvst

# Set bridge priority (lower value = higher priority)
Switch(config)\# spanning-tree vlan <vlan_id> priority <priority_value>

# Set port cost manually
Switch(config)\# interface <interface_id>
Switch(config-if)\# spanning-tree cost <cost_value>

# Set port to edge (PortFast)
Switch(config)\# interface <interface_id>
Switch(config-if)\# spanning-tree portfast

# Enable BPDU guard on portfast ports
Switch(config-if)\# spanning-tree bpduguard enable
```
---

## OSPF

| Command                               | Mode               | Description                              |
|-------------------------------------|--------------------|------------------------------------------|
| **router ospf [process-id]**          | Global Config      | Starts OSPF routing process               |
| **router-id [ip-address]**             | Router Config (inside `router ospf`) | Sets router ID manually                   |
| **network [network] [wildcard] area [id]** | Router Config (inside `router ospf`) | Enables OSPF on interfaces matching network |
| **show ip ospf neighbor**               | Exec Mode          | Shows OSPF neighbor adjacencies           |
| **show ip route ospf**                  | Exec Mode          | Shows OSPF-learned routes                   |
| **show ip ospf database**               | Exec Mode          | Displays OSPF link-state database           |
| **interface [type/number]**              | Global Config      | Enter interface configuration mode         |
| **ip ospf cost [value]**                 | Interface Config   | Sets OSPF cost on the interface             |
| **passive-interface [interface]**       | Router Config (inside `router ospf`) | Stops OSPF hellos on interface (no neighborship) |
| **ip ospf authentication message-digest** | Interface Config   | Enables MD5 authentication on interface     |
| **ip ospf message-digest-key [key-id] md5 [password]** | Interface Config   | Configures MD5 key for OSPF authentication   |
| **clear ip ospf process**                | Exec Mode          | Restarts the OSPF routing process           |

---

**Quick Reference Modes**

- **Global Config**: `configure terminal`
- **Router Config**: Inside OSPF process (after `router ospf [id]`)
- **Interface Config**: After `interface [type/number]`
- **Exec Mode**: Normal privileged mode (e.g., `show` commands)

---

**Example Minimal OSPF Config**

```plaintext
configure terminal
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.255 area 1
exit
interface GigabitEthernet0/0
 ip ospf cost 10
exit

show ip protocols
clear ip ospf process
```

---

## IPv6
```bash
ipv6 unicast-routing
```

---

## QoS
```bash
class-map
policy-map
```
---

## Discovery Protocols
**CDP vs LLDP**

```cisco
# Global
(config) no cdp run
(config) no lldp run

# Interfaces
(config-if) no cdp enable
(config-if) no lldp transmit
(config-if) no lldp receive
```

---

## First Hop Redundancy Protocol
HSRP vs VRRP vs GLBP

```cisco
# HSRP
show standby

# Enable HSRP on an interface
(config-if)# standby 1 ip 192.168.0.1
# Configure HSRP version on an interface
(config-if)# standby 1 version 2
# Configure the HSRP hello timer and hold timer in seconds (hello-hold)
(config-if)# standby 1 timers 2 6
# Configure the HSRP hello timer and hold timer in milliseconds
(config-if)# standby 1 timers msec 200 msec 600

#TODO...
```

