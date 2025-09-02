## 🔐 WLAN Security


### ✅ WLAN Security Levels

| Level       | Method              | Description                                |
|-------------|---------------------|--------------------------------------------|
| **Open**    | None                | No authentication, no encryption.          |
| **PSK**     | WPA2/WPA3-PSK       | Shared passphrase for access.              |
| **Enterprise** | WPA2/WPA3-Enterprise | Uses 802.1X and RADIUS for authentication. |



### 🔑 WPA Standards

| Standard   | Encryption | Authentication       | Notes                                 |
|------------|------------|-----------------------|----------------------------------------|
| **WEP**    | RC4        | None/Shared Key       | Obsolete, insecure.                    |
| **WPA**    | TKIP       | PSK or 802.1X         | Legacy, vulnerable.                    |
| **WPA2**   | AES (CCMP) | PSK or 802.1X         | Strong and widely used.               |
| **WPA3**   | AES (GCMP) | SAE (PSK) / 802.1X     | Strongest, includes forward secrecy.   |



### 🧱 WLAN Security Modes (Cisco WLC)

#### 🔐 Layer 2 Security
- **None (Open)**
- **WEP**
- **WPA + WPA2 (Personal or Enterprise)**
- **802.1X**

#### 🌐 Layer 3 Security (Web Authentication)
- **Web Policy**
- **Passthrough**
- **Authentication Required (local or external)**

### 🌐 Passthrough vs Authentication (WLAN Layer 3 Security)

| Feature                 | **Passthrough**                          | **Authentication**                          |
|------------------------|------------------------------------------|---------------------------------------------|
| 🔐 Login Required?      | ❌ No                                     | ✅ Yes                                       |
| 📄 User Experience      | Click "Accept" or continue               | Enter username and password                 |
| 🧾 Common Use Case      | Guest Wi-Fi (cafes, airports, hotels)   | Secure employee or guest access             |
| ⚙️ Authentication Method | None (just shows a web page)            | Local or external (RADIUS, LDAP, etc.)      |
| 🔄 Redirect to Web Page | ✅ Yes                                    | ✅ Yes                                       |
| 🔍 User Identification  | ❌ No user identity collected            | ✅ Yes, user identity is authenticated       |
| 🔐 Security Level       | Low (only consent)                       | High (controlled access)                    |
| 🔧 Configuration Path   | WLC → WLAN → Security → Layer 3 → Web Policy | Same                                        |


📌 **Note**: Both are **Layer 3 security mechanisms** and require a **web policy** to be enabled on the WLC.


---

### 📡 802.1X Authentication Process (WPA2-Enterprise)

```text
Client → Authenticator (AP/WLC) → Authentication Server (RADIUS)
Uses EAP over LAN (EAPoL)

Validates identity using credentials or certificates

Common protocols: PEAP, EAP-TLS, EAP-FAST
```

### 🛡 Additional Security Features

**MAC Filtering** – Only allow specified MAC addresses

**Disable SSID Broadcast** – Hides network name (security by obscurity)

**Rogue AP Detection** – Detect unauthorized APs

**Client Isolation** – Prevents client-to-client communication

#### 🚫 Weak Practices to Avoid

* Using WEP

* Using default SSIDs and passwords

* Relying solely on MAC filtering

* Disabling encryption


### 🧠 CPU ACL vs Flex ACL

| Feature           | **CPU ACL**                           | **Flex ACL**                         |
|------------------|----------------------------------------|--------------------------------------|
| 🎯 Purpose        | Control **access to the WLC itself**   | Control **traffic from clients**     |
| 🔁 Traffic Type   | Control plane                          | Data plane                           |
| 📌 Applied To     | Management interfaces (SSH, HTTP, etc) | WLANs (incoming client traffic)      |
| 🛠 Use Case        | Restrict WLC access to trusted IPs     | Filter client traffic by IP, port    |




