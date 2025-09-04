## 🔐 Cisco IOS: `access-class` vs `access-group`

### 🔄 Summary Table

| Feature                        | `access-class`                            | `access-group`                                |
|-------------------------------|--------------------------------------------|------------------------------------------------|
| **Usage Context**             | **VTY lines** (Telnet/SSH access)              | **Interfaces** (traffic between networks)          |
| **Direction of Traffic**      | Controls access to the device          | Controls traffic through the device        |
| **Purpose**                   | Restrict remote management access      | Filter data packets in/out of interfaces   |
| **Command Mode**              | `line vty` configuration mode              | `interface` configuration mode                 |
| **Syntax**                    | `access-class <ACL> in [| out]`            | `ip access-group <ACL> in [| out]`             |

access-class -> VTY lines

access-group -> Interfaces