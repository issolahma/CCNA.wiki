# Cisco CLI Configuration Cheat Sheet

---

## 1. VLAN Configuration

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

## 2. NAT Configuration (PAT example)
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

## 3. ACL Configuration (Standard and Extended)
```bash
# Standard ACL (filter by source IP)
Router(config)\# access-list <1-99> permit/deny <source_ip> <wildcard_mask>
Router(config)\# interface <interface_id>
Router(config-if)\# ip access-group <acl_number> in|out
```
---

## 4. VTP Configuration
```bash
# Set VTP domain
Switch(config)\# vtp domain <domain_name>

# Set VTP mode (server/client/transparent)
Switch(config)\# vtp mode server|client|transparent

# Set VTP password (optional)
Switch(config)\# vtp password <password>
```
---

## STP Configuration (Common commands)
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


