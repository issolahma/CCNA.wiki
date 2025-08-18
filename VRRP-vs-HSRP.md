# 🔄 VRRP vs HSRP (CCNA Comparison)

## What They Do
Both **VRRP** and **HSRP** provide **gateway redundancy** for hosts in a subnet by allowing multiple routers to work together to present a **single virtual default gateway**. This prevents loss of connectivity if one router fails.

---

## 🧪 Basic Comparison Table

| Feature                   | HSRP (Cisco proprietary)          | VRRP (Open Standard)               |
|---------------------------|-----------------------------------|------------------------------------|
| **Full Name**             | Hot Standby Router Protocol       | Virtual Router Redundancy Protocol |
| **Standard**              | Cisco proprietary (RFC 2281, 5798) | Open standard (RFC 3768, 5798)     |
| **Vendor Support**        | Cisco only                        | Cisco and other vendors (Juniper, etc.) |
| **Virtual IP ownership**  | Only active router responds       | Master router can be real IP owner |
| **Default Virtual MAC**   | 0000.0C07.AC**xx**                | 0000.5E00.01**xx**                 |
| **Default Priority**      | 100                               | 100                                |
| **Preemption**            | Disabled by default               | Enabled by default                 |
| **Active/Master role**    | Active / Standby                  | Master / Backup                    |
| **Max Groups per Interface** | 255                            | 255                                |
| **Multicast Address**     | 224.0.0.2                         | 224.0.0.18                         |
| **Authentication**        | Optional (plain text or MD5)      | Optional (plain text or AH)        |

---

## 🎯 Behavior Differences

### HSRP
- Routers elect an **Active** and a **Standby** router.
- Only the **Active** router forwards traffic for the virtual IP.
- Requires **preemption to be manually enabled** if a higher-priority router should take over after recovery.
- **Cisco-only**, unless using HSRPv2 with limited multivendor support.

### VRRP
- Routers elect a **Master** router (usually the one with highest priority or the one owning the real IP).
- **Master router may be the actual IP of the router**, unlike HSRP which always uses a virtual IP.
- Preemption is **enabled by default**, so higher-priority routers take control automatically after coming online.
- Being an **open standard**, it’s supported on many vendors.

---

## 🧠 CCNA Exam Tips

- **Know that HSRP is Cisco-proprietary**, VRRP is open standard.
- **HSRP uses Active/Standby**, VRRP uses Master/Backup terminology.
- Watch for **default preemption settings**:
  - HSRP: **Off by default**
  - VRRP: **On by default**
- Both use **virtual IPs and MACs** for transparent failover.

---

## ✅ When to Use Which

| Scenario                          | Use                            |
|----------------------------------|--------------------------------|
| Cisco-only network               | HSRP or VRRP                   |
| Mixed-vendor environment         | VRRP (open standard)           |
| Need actual gateway IP on router | VRRP supports this             |
| Want full control over failover  | HSRP (manual preemption)       |

