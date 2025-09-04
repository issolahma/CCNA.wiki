# IPv6 Prefix Cheat Sheet

## 🎯 Key IPv6 Address Types

### 1. **Global Unicast**
- **Prefix:** `2000::/3`
- **Binary:** `001`
- **Range:** 2000 – 3FFF
- **Use:** Publicly routable, like IPv4 public addresses

---

### 2. **Unique Local Address (ULA)**
- **Prefix:** `FC00::/7`
- **Binary:** `1111110`
- **Range:** FC00 – FDFF
- **Use:** Private IPv6, not routable on the Internet
- **Example:** `FD12:3456:789A::1`

---

### 3. **Link-Local**
- **Prefix:** `FE80::/10`
- **Binary:** `1111111010`
- **Range:** FE80 – FEBF
- **Use:** Auto-assigned on every IPv6 interface, required for neighbor discovery
- **Example:** `FE80::1`

---

### 4. **Multicast**
- **Prefix:** `FF00::/8`
- **Binary:** `11111111`
- **Range:** FF00 – FFFF
- **Use:** One-to-many communication
- **Examples:** 
  - `FF02::1` → All nodes
  - `FF02::2` → All routers

---

### 5. **Anycast**
- **Prefix:** Uses unicast address space
- **Use:** Assigned to multiple interfaces; packets go to the *nearest* node (routing decision)

---

### 6. **Loopback**
- **Address:** `::1/128`
- **Use:** Same as IPv4 `127.0.0.1`, testing local stack

---

### 7. **Unspecified**
- **Address:** `::/128`
- **Use:** Default "no address" (like 0.0.0.0 in IPv4)

---

## 🔑 Binary Quick Reference
- **Global Unicast:** `001` (2000::/3)
- **Unique Local:** `1111110` (FC00::/7 → includes FD00)
- **Link-Local:** `1111111010` (FE80::/10)
- **Multicast:** `11111111` (FF00::/8)
