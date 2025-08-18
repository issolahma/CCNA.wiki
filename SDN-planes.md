# Summary of SDN Planes

Software-Defined Networking (SDN) architecture is logically divided into three main planes:

## 1. Data Plane (Forwarding Plane)
- Responsible for **packet forwarding** and **processing**.
- Located on network devices (switches, routers).
- Executes the decisions made by the control plane.
- Handles tasks like packet switching, filtering, and queueing.

## 2. Control Plane
- Responsible for **network intelligence and decision-making**.
- Runs the network operating system or controller software.
- Maintains the network topology and routing tables.
- Communicates with data plane devices via southbound APIs (e.g., OpenFlow).
- Decides how packets should flow through the network.

## 3. Application Plane (Management Plane)
- Hosts **network applications and services**.
- Provides network policy, security, analytics, and orchestration.
- Communicates with the control plane via northbound APIs.
- Examples: Firewall apps, load balancers, network monitoring tools.

---

### Summary Table

| Plane           | Role                                    | Key Functions                 | Interfaces               |
|-----------------|----------------------------------------|-------------------------------|--------------------------|
| Data Plane      | Packet forwarding                      | Forwarding, filtering         | Southbound API (receives) |
| Control Plane   | Network control and decision-making    | Routing, policy enforcement   | Southbound API (to data plane), Northbound API (to app plane) |
| Application Plane| Network applications and management    | Policy, analytics, orchestration| Northbound API (sends)    |

---

This separation allows SDN to be more flexible, programmable, and centralized compared to traditional networking.

