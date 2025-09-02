## 🔐 Cisco WLC Security Mechanisms

### ✅ Layer 2 Security Mechanisms
| Setting      | Description                                      |
|--------------|--------------------------------------------------|
| WPA + WPA2   | Encryption and authentication (PSK or 802.1X)    |
| 802.1X       | EAP-based authentication using RADIUS server     |

### 🌐 Layer 3 Security Mechanisms (for WLAN)
| Setting      | Description                                      |
|--------------|--------------------------------------------------|
| Web Policy   | Captive portal requiring user interaction/login  |
| Passthrough  | Allows access after accepting terms or redirect  |


# WPA2 vs WPA3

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

# PMF (Protected Management Frames)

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

# IEEE 802.11 Standards Summary

| Standard     | Frequency Band     | Max Data Rate     | Modulation/Notes                                 | Year |
|--------------|--------------------|-------------------|--------------------------------------------------|------|
| **802.11**   | 2.4 GHz            | 2 Mbps            | Original standard, DSSS and FHSS                | 1997 |
| **802.11a**  | 5 GHz              | 54 Mbps           | OFDM, less interference, shorter range          | 1999 |
| **802.11b**  | 2.4 GHz            | 11 Mbps           | DSSS, longer range than 802.11a                 | 1999 |
| **802.11g**  | 2.4 GHz            | 54 Mbps           | OFDM (backward-compatible with b)               | 2003 |
| **802.11n**  | 2.4 & 5 GHz        | 600 Mbps (theoretical) | MIMO, channel bonding (20/40 MHz)             | 2009 |
| **802.11ac** | 5 GHz              | ~1.3 Gbps (Wave 1), >3 Gbps (Wave 2) | MU-MIMO, wider channels (80/160 MHz)    | 2013 |
| **802.11ax** | 2.4 & 5 GHz (Wi-Fi 6) | ~9.6 Gbps       | OFDMA, BSS Coloring, Target Wake Time (TWT)     | 2019 |
| **802.11be** | 6 GHz (Wi-Fi 7)    | >30 Gbps (projected) | Multi-Link Operation, Enhanced OFDMA        | Est. 2024 |
| **802.11e**  | N/A                | QoS enhancements   | Quality of Service for VoIP/video               | 2005 |
| **802.11i**  | N/A                | WPA2 Security      | Introduced AES and CCMP                         | 2004 |
| **802.11w**  | N/A                | PMF Support        | Protects management frames                      | 2009 |
| **802.11r**  | N/A                | Fast Roaming       | Seamless transition between APs (FT)            | 2008 |
| **802.11k**  | N/A                | Radio Management   | Optimizes AP selection and roaming              | 2008 |
| **802.11v**  | N/A                | Network Management | Enhances client steering and device management  | 2011 |

# 🧠 802.11 Amendments (w, r, k, v) - CCNA Mnemonics

| Standard     | Letter | Function                          | Easy Trick (Mnemonic)                              |
|--------------|--------|-----------------------------------|----------------------------------------------------|
| **802.11w**  | W      | **Protects management frames**    | **W = Warn** → Prevents spoofed disconnects        |
| **802.11r**  | R      | **Fast roaming between APs**      | **R = Roam** → Enables quick re-authentication     |
| **802.11k**  | K      | **Provides AP info to clients**   | **K = Knowledge** → Helps devices pick best AP     |
| **802.11v**  | V      | **Network-assisted roaming**      | **V = Vote** → APs "vote" or steer clients better  |

---

## 🎓 How to Remember Them Together

### 🔠 **“W-R-K-V” = Warn, Roam, Know, Vote**

- **W = Warn** me about spoofed frames
- **R = Roam** fast between APs
- **K = Know** which AP is best
- **V = Vote** me to the best AP (steering)

> 🧠 Think of it as:  
> "Wi-Fi clients need to **Warn**, **Roam**, **Know**, and **Vote** to stay secure and connected."

---

## ✅ CCNA Exam Notes

| Standard  | Key Use Case                     | Mandatory in WPA3? |
|-----------|----------------------------------|---------------------|
| 802.11w   | Protects deauth/disassoc frames  | ✅ Yes               |
| 802.11r   | Seamless transition between APs  | 🚫 No (optional)     |
| 802.11k   | Assists AP selection             | 🚫 No (optional)     |
| 802.11v   | Improves client steering         | 🚫 No (optional)     |

> 💡 Tip: These standards **work together** in modern Wi-Fi networks for fast, secure, and efficient roaming.


---
# AP Deployment 

## 🧠 Explanation of Options

| Option                       | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| **A. Autonomous AP**         | ✅ **Standalone (Fat) AP** – Handles all functions locally, no controller needed. |
| **B. Cloud-based AP**        | Managed via a **cloud controller** – still requires external control logic.   |
| **C. Lightweight AP**        | Needs a **WLC (Wireless LAN Controller)** – control plane is offloaded.       |
| **D. Embedded AP**           | AP is part of another device (e.g., router) – not specifically standalone.   |

---

## 🔑 Key Terms

- **Autonomous AP (Fat AP):**  
  - Works independently  
  - No controller required  
  - Suitable for **small networks**

- **Lightweight AP (Thin AP):**  
  - Requires **WLC**  
  - Used in **large enterprise** setups

---

## ✅ CCNA Exam Tip

- **Autonomous = No controller**
- **Lightweight = Needs WLC**
- **Cloud = Controller is remote**
- **Embedded = Depends on host device**



# 🛠️ Passive Client Mode

* Allows the WLC to support **clients using static IP addresses**
* Ensures the controller learns the IP-to-MAC mapping even without DHCP
* **Commonly needed for printers, IoT devices, or embedded clients**