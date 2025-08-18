# Cisco Route Selection Process

When multiple routes to the same destination exist, Cisco routers use the following order to decide which route to **install** and **use**:

---

## 1. Administrative Distance (AD) — Route Installation

- The router first compares routes based on **AD** (trustworthiness).
- Only routes with the **lowest AD** for a given destination are installed in the routing table.
- Routes with higher ADs for the same destination are ignored and not installed.

## 2. Longest Prefix Match (Forwarding Decision)

- Among the installed routes (lowest AD), the router selects the route with the **longest subnet mask** (most specific) to forward traffic.
- A `/32` host route is preferred over a `/24` subnet route if both are installed.

## 3. Metric (Tie-breaker within Same Protocol)

- If multiple installed routes have the same AD and prefix length, the router chooses the one with the **lowest metric** (protocol-specific).

---

## Important Notes:

- AD determines **which routes are installed** in the routing table.
- Longest prefix match is used **only among installed routes** to select the forwarding path.
- A more specific route with a higher AD may **not be installed**, so it won't be used.
- Static routes usually have lower AD than dynamic protocols, affecting preference.

---

## Example:

| Route                    | Prefix Length | AD  | Installed?        | Used for Forwarding? |
|--------------------------|---------------|-----|-------------------|----------------------|
| OSPF route to 10.10.2.0  | /24           | 110 | Yes (lowest AD)   | Yes, if no better    |
| Static route to 10.10.2.1| /32           | 115 | No (higher AD)    | No                   |
| Static route to 10.10.2.1| /32           | 100 | Yes (lowest AD)   | Yes (most specific)  |

- The static route with AD 100 **overrides** the OSPF route because of lower AD.
- The static route with AD 115 is ignored despite being more specific because its AD is higher.

---

This logic is essential for CCNA-level routing knowledge.
