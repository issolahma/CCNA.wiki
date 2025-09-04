## VPN Technologies Cheat Sheet

### 🔐 VPN Types & Use Cases

| VPN Type         | Full Form                          | Key Features / Notes                                          | Scale / Best Use Case            |
|------------------|------------------------------------|--------------------------------------------------------------|----------------------------------|
| **Site-to-Site** | N/A                                | Permanent tunnel between two sites (static config). Uses IPsec. | Small networks, branch ↔ HQ       |
| **Remote Access (IPsec/SSL)** | N/A                   | Users connect individually (IPsec client or SSL clientless). | Road warriors, teleworkers        |
| **DMVPN**        | Dynamic Multipoint VPN             | Creates on-demand spoke-to-spoke tunnels (mGRE + NHRP + IPsec). | Multi-branch scalable WAN         |
| **GETVPN**       | Group Encrypted Transport VPN      | Encrypts traffic within private MPLS/underlay. No tunnels; uses group keys. | Large enterprise, MPLS backbone   |



### 📝 Key Takeaways
- **Site-to-Site** = Static, simple, not scalable.  
- **Remote Access** = For end-users (IPsec client, SSL VPN).  
- **DMVPN** = Cisco’s **go-to for many branches** (dynamic, scalable).  
- **GETVPN** = For **large core/MPLS networks**, encrypts traffic without tunnels.  
