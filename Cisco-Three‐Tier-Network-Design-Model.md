# Cisco Three-Tier Network Design Model (CCNA Focus)

Cisco's hierarchical network model improves **scalability**, **manageability**, and **troubleshooting** by dividing the network into three layers:

---

## 🟦 Core Layer
- **Role**: Network backbone
- **Key features**:
  - High-speed **switching**
  - **Low latency** and **high reliability**
  - No policy enforcement or packet manipulation
- **CCNA Tip**: Keep the core simple and fast — avoid ACLs and routing here.

---

## 🟧 Distribution Layer (Aggregation Layer)
- **Role**: Intermediate layer between core and access
- **Functions**:
  - **InterVLAN routing**
  - **Route summarization**
  - **Access Control Lists (ACLs)**
  - **Packet filtering (e.g., IPS)**
  - **Policy enforcement**
  - **Next-hop redundancy**
- **CCNA Tip**: This is the **ideal layer for policy control and routing** decisions.

---

## 🟩 Access Layer
- **Role**: Provides **network access** to endpoints (PCs, printers, IP phones)
- **Functions**:
  - **Network Admission Control (NAC)**
    - Prevents non-compliant hosts from connecting
    - **NAC Profiler** automates device discovery/inventory
  - **Port security**
  - **User authentication**
  - **VLAN assignment**
- **Layer Type**:
  - Traditionally **Layer 2 switches**
  - Some modern designs use **Layer 3 switches** for routing at the access layer

---

## ✅ Quick Summary for CCNA:
| Layer        | Role                      | Key Features                         |
|--------------|---------------------------|--------------------------------------|
| Core         | Fast transport            | High speed, no filtering             |
| Distribution | Policy & routing control  | ACLs, InterVLAN routing, redundancy  |
| Access       | Endpoint connectivity     | NAC, port security, VLANs           |

---

**Exam Tip:** Know which features belong to which layer. Expect scenario-based questions on where to implement ACLs, VLANs, or routing functions.

