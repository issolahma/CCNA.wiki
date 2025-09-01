# 📚 Routing: Metric (Cost) vs. Administrative Distance (AD)

---

## 🔸 1. Metric (Cost)

**What it is**:
- A value used **within a routing protocol** to determine the **best path** to a destination.
- **Lower metric = better path**

**Used for**: 
- **Path selection within the same routing protocol**

**Examples**:

| Protocol   | Metric Type                          |
|------------|---------------------------------------|
| RIP        | Hop count (max 15 hops)              |
| EIGRP      | Composite metric (bandwidth, delay, etc.) |
| OSPF       | Cost (based on bandwidth, default: 100 Mbps / interface BW) |
| IS-IS      | Cost (can be manually configured)    |

**Key Notes**:
- **Protocol-specific**: Each routing protocol calculates its metric differently.
- If a router learns multiple paths to a destination **from the same protocol**, it picks the path with the **lowest metric**.

---

## 🔸 2. Administrative Distance (AD)

**What it is**:
- A value that ranks the **trustworthiness** of different routing sources (protocols).
- **Lower AD = more trusted**

**Used for**:
- Choosing between **different routing protocols** when multiple protocols know a route to the same destination.

**Default AD Values**:

| Source                | AD Value |
|-----------------------|----------|
| Directly Connected    | 0        |
| Static Route          | 1        |
| EIGRP (internal)      | 90       |
| OSPF                  | 110      |
| RIP                   | 120      |
| EIGRP (external)      | 170      |
| Unknown source        | 255 (unusable) |

**Key Notes**:
- **Not protocol-specific** — it's how the router decides between multiple protocols.
- If a route is learned via OSPF (AD 110) and RIP (AD 120), the router will **prefer OSPF**, regardless of metric.

---

## 🔁 Summary Table

| Concept           | Used For                                | Protocol-Specific? | Lower Is Better? |
|------------------|------------------------------------------|--------------------|------------------|
| Metric (Cost)     | Choosing best path **within** a protocol | ✅ Yes              | ✅ Yes            |
| Administrative Distance (AD) | Choosing best route **between** protocols | ❌ No               | ✅ Yes            |

---

## 🧠 Exam Tip (CCNA):

- If **two protocols** (e.g., RIP and OSPF) know about the same destination:
  - The router checks **AD first** → chooses more trusted protocol
  - Then within that protocol → chooses the path with **lowest metric**

# Recursive Static Route

## What is a Recursive Static Route?

A **recursive static route** is a static route where the **next-hop IP address** is specified instead of an outgoing interface.

## How It Works

- The router uses the **next-hop IP address** in the static route.
- To forward packets, the router **must first determine how to reach this next-hop IP**.
- This means the router **recursively looks up** its routing table to find a route to the next-hop IP address.
- Once the router knows the **outgoing interface** to reach the next-hop IP, it forwards the packet accordingly.
