# WPA2 vs WPA3 - CCNA-Oriented Comparison

| Feature                    | WPA2                             | WPA3                                   |
|----------------------------|----------------------------------|----------------------------------------|
| **Key Management**         | Pre-Shared Key (**PSK**) or 802.1X   | Simultaneous Authentication of Equals (**SAE**) replaces PSK |
| **Encryption Algorithm**   | AES-CCMP                         | AES-CCMP (Personal), AES-GCMP (Enterprise) |
| **Forward Secrecy**        | ❌ Not supported                  | ✅ Supported via SAE                   |
| **Brute-force Protection** | ❌ Vulnerable to offline attacks | ✅ Strong protection with SAE          |
| **Protected Management Frames (PMF)** | Optional              | Mandatory                              |
| **Ease of Configuration**  | ✅ Easy (PSK mode)               | ✅ Easy (SAE, similar to PSK usage)    |
| **Enterprise Enhancements**| Basic 802.1X                     | 192-bit security suite (WPA3-Enterprise) |
| **IoT Support**            | ❌ Limited                       | ✅ Better with Easy Connect (DPP)      |

## Summary
- **WPA2** is still widely used but has known vulnerabilities (e.g. KRACK, weak PSK handling).
- **WPA3** improves wireless security with **SAE**, **mandatory PMF**, and **forward secrecy**.
- For **CCNA**, know that WPA3 is the modern, more secure standard and **SAE replaces PSK** in WPA3-Personal.

> ✅ **Tip**: For the CCNA exam, remember **SAE = WPA3-Personal** and **PMF = Mandatory in WPA3**.


# 🛠️ Passive Client Mode

* Allows the WLC to support **clients using static IP addresses**
* Ensures the controller learns the IP-to-MAC mapping even without DHCP
* **Commonly needed for printers, IoT devices, or embedded clients**