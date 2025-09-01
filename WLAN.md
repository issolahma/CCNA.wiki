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

# PMF (Protected Management Frames) - CCNA-Oriented

## 🔍 What is PMF?

**PMF** stands for **Protected Management Frames**, defined in the **IEEE 802.11w** amendment.  
It secures Wi-Fi **management frames**, which are critical for maintaining wireless communication.

---

## 📡 What Are Management Frames?

Management frames control operations like:
- Association / Disassociation
- Authentication / Deauthentication
- Beacons and Probes

These frames were originally **unencrypted**, making them easy targets for attackers.

---

## ⚠️ Why is PMF Important?

Without PMF, attackers can:
- **Spoof deauthentication frames** to force disconnects (DoS attacks)
- Perform **Man-in-the-Middle (MitM)** attacks
- Exploit unprotected Wi-Fi control mechanisms

---

## 🔐 PMF in WPA Standards

| WPA Version     | PMF Support              |
|-----------------|--------------------------|
| **WPA2**        | Optional (not widely enforced) |
| **WPA3**        | ✅ **Mandatory**              |

---

## ✅ Summary (CCNA Key Points)

- **PMF = Protected Management Frames**
- Encrypts and authenticates Wi-Fi control traffic
- **Prevents spoofing attacks** (e.g., fake deauth/disassoc)
- **Required in WPA3**, optional in WPA2
- Defined in **802.11w**

> 💡 **CCNA Tip**: PMF enhances Wi-Fi security by protecting management frames. It’s mandatory in WPA3 and helps defend against disconnection attacks.


# 🛠️ Passive Client Mode

* Allows the WLC to support **clients using static IP addresses**
* Ensures the controller learns the IP-to-MAC mapping even without DHCP
* **Commonly needed for printers, IoT devices, or embedded clients**