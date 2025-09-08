# 🌐 CCNA STP Cheatsheet

## 🏆 Root Bridge Election
- **Bridge ID (BID) = Priority + MAC address**
- **Lowest wins**
  1. Compare **Priority** (default = 32768)
     - Lower priority = better
     - Common values: 0, 4096, 8192, 16384, 24576, 32768
  2. If tie → compare **MAC address**
     - Lowest MAC = root bridge

✅ **Shortcut:** “Priority beats MAC; lower is better.”

---

## 🔑 STP Port Roles
- **Root Port (RP):**  
  - On non-root switches, the port with the lowest path cost to the root bridge.
- **Designated Port (DP):**  
  - On each segment, the port with the lowest path cost to the root → forwards frames.
- **Blocked Port (BP):**  
  - Prevents loops by not forwarding traffic (but listens to BPDUs).
- **Root Bridge Ports:**  
  - All ports on the root bridge are **Designated**.

---

## 📶 STP Port States (802.1D)
1. **Disabled** – administratively down
2. **Blocking** – receives BPDUs, does not forward data
3. **Listening** – processes BPDUs, no data forwarding
4. **Learning** – builds MAC table, no data forwarding
5. **Forwarding** – sends & receives user traffic

✅ Shortcut: **BLuLF → Blocking, Listening, Learning, Forwarding**

---

## ⏱️ STP Timers
- **Hello Time:** 2 seconds (BPDU interval)
- **Forward Delay:** 15 seconds (Listening + Learning each)
- **Max Age:** 20 seconds (BPDU expiration)

---

## 🚀 STP Variants
- **PVST+ (Per-VLAN STP):** Cisco default, separate STP instance per VLAN
- **RSTP (802.1w):** Faster convergence (~1 sec), replaces 802.1D
- **MST (802.1s):** Groups VLANs into one STP instance (scalable)

---

## 📝 Quick Tips
- Always start by finding the **Root Bridge**.
- Root Bridge = **all ports designated**.
- Each other switch = **1 Root Port** (lowest cost to root).
- One **Designated Port** per link/segment, others may block.
- **PortFast**: Skip Listening/Learning → directly to Forwarding (for access ports).
- **BPDU Guard**: Shut down PortFast ports if BPDUs seen (protects against rogue switches).
