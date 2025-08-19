## 🧪 Example: DHCP Helper Address in Action

### 📍 Network Topology
Client --- Router1 --- Router2 --- DHCP Server

- **Client** is in subnet `192.168.1.0/24`
- **DHCP Server** is in a different subnet (e.g., `10.0.0.0/24`)
- **Router1** is the **default gateway** for the client
- **Router2** is just a transit router

---

### 🛰️ DHCP Flow

1. **Client** sends a **DHCP Discover** (broadcast: `255.255.255.255`)
2. **Router1** receives the broadcast (since it's on the same subnet)
3. **Router1** uses the `ip helper-address` to:
   - Convert the broadcast to a **unicast**
   - Forward it to the **DHCP server’s IP**
4. **Router2** simply forwards the unicast DHCP request — no helper config needed
5. **DHCP Server** sends a **unicast** DHCP Offer back to the client via the same path

---

### ✅ Key Point

- The **helper address is only needed on Router1**, the router **closest to the client**
- **Other routers** just route packets — they do **not** process or need to forward broadcasts



