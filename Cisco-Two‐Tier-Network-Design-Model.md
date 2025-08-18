# Cisco Two-Tier Network Design Model (Collapsed-Core) — CCNA Focus

The **Two-Tier Network Design Model** (aka **Collapsed-Core**) simplifies the traditional Three-Tier architecture by **merging the Core and Distribution layers** into a single tier.

---

## 🏗️ What Is the Collapsed-Core Model?

- **Definition**: A simplified design where the **Core** layer is **collapsed into** the **Distribution** layer.
- **Result**: Only two layers remain:
  - **Distribution Layer** (now includes Core functions)
  - **Access Layer**

---

## 🟧 Collapsed Distribution/Core Layer

- **Performs both roles** of:
  - **Core layer**: high-speed switching, backbone traffic
  - **Distribution layer**: policy enforcement, routing, ACLs, VLAN segmentation
- **Infrastructure must be robust enough** to handle increased load and redundancy demands.
- Still includes:
  - **InterVLAN routing**
  - **Access Control Lists (ACLs)**
  - **Redundancy and load balancing**
  - **Routing protocols**

---

## 🟩 Access Layer

- Same role as in the Three-Tier Model:
  - **Provides endpoint access**
  - **VLAN assignments**
  - **Port security**
  - **NAC (Network Admission Control)**

---

## 🔄 Two-Tier vs. Three-Tier Comparison

| Feature                     | Two-Tier (Collapsed-Core)        | Three-Tier                          |
|----------------------------|----------------------------------|-------------------------------------|
| Layers                     | Access, Distribution/Core        | Access, Distribution, Core          |
| Core Layer                 | Not separate                     | Separate, high-speed backbone       |
| Scalability                | Moderate                         | High                                |
| Cost                       | Lower                            | Higher                              |
| Complexity                 | Lower                            | Higher                              |
| Common Use                 | Small to medium networks         | Large enterprise networks           |

---

## ✅ When to Use Two-Tier Design

- **Smaller networks** with limited geographical spread
- Organizations where **cost and simplicity** are priorities
- Where **high-speed core switching** can be handled by distribution switches

---

## 📝 CCNA Exam Tips

- Understand **why and when** you'd use a collapsed-core model:
  - Cost-effective
  - Fewer devices to manage
  - Suitable for smaller enterprise or branch networks
- Know that in this model, the **distribution switches handle both routing and backbone functions**
- Be ready to **compare Two-Tier and Three-Tier** models in scenario-based questions

---

## 🚀 Summary

| Layer        | Role                                                  |
|--------------|-------------------------------------------------------|
| Distribution | Combines routing, policy control, and core switching |
| Access       | Connects endpoints, provides VLANs, port security    |

