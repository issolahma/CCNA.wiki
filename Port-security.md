# 🔐 Port Security – Summary

| Violation Mode | Traffic from Unknown MAC | Port Status       | Syslog Message | Violation Counter | Use Case / Notes                        |
|----------------|---------------------------|-------------------|----------------|-------------------|------------------------------------------|
| **Protect**    | Dropped                   | Remains Up        | ❌ No          | ❌ Not Incremented | Silent drop of packets; lowest impact   |
| **Restrict**   | Dropped                   | Remains Up        | ✅ Yes         | ✅ Incremented     | Logs and counts violations              |
| **Shutdown**   | Dropped                   | **Error-Disabled**| ✅ Yes         | ✅ Incremented     | Most severe; port must be manually/auto recovered |


## 🎯 What Is Port Security?
**Port security** is a **Layer 2 switch feature** that allows you to **control and limit** the number of **MAC addresses** allowed on a specific physical switch port.

It helps:
- Prevent unauthorized device access
- Mitigate MAC flooding attacks
- Enforce per-port device restrictions

---

## ⚙️ How It Works
1. The switch learns the MAC address(es) on a port.
2. You can configure it to:
   - **Dynamically learn** MAC addresses
   - **Statically define** allowed MAC addresses
   - **Use sticky MAC**, which learns dynamically and saves as static
3. When a violation occurs (e.g., unknown MAC), the switch enforces a configured **security action**.

---

## 🔧 Configuration Options

### MAC Address Learning:
- `Static`: Manually configured
- `Dynamic`: Learned during operation (non-persistent)
- `Sticky`: Learned dynamically and saved as static (persistent)

### Violation Modes:
- **Protect**: Drops unknown traffic **silently**
- **Restrict**: Drops unknown traffic and **logs it**
- **Shutdown**: Disables the port (default and most severe)

### Example Command Snippet:
```bash
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 1
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation shutdown
```

## ✅ Use Cases

Allow only specific devices (e.g., printer, PC) on a port

Block unauthorized devices from connecting

Secure public-facing or critical network ports