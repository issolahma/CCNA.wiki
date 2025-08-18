## 🔁 What Is an External Route?

An **external route** is a route **learned from outside the current routing protocol domain**, usually via **redistribution**.

### Example:
- Injecting a **RIP** route into **OSPF** → it's an **OSPF external route**
- Injecting a **static** or **connected** route into **EIGRP** → it's an **EIGRP external route**

---

## 🧭 When Does Redistribution Create External Routes?

| Source Protocol | Destination Protocol | Resulting Route Type           |
|------------------|----------------------|--------------------------------|
| RIP              | OSPF                 | OSPF External (E1 or E2)       |
| Static           | EIGRP                | EIGRP External (`D EX`)        |
| OSPF             | RIP                  | RIP Route                      |
| EIGRP            | OSPF                 | OSPF External (E1 or E2)       |
| Connected        | OSPF or EIGRP        | External if redistributed      |
| OSPF Area 1      | OSPF Area 0          | **Not external** (internal via ABR) |

---

## 🔍 Protocol-Specific External Route Behavior

### 🟦 OSPF External Routes

| Type  | Description                               | Metric Includes               | Default |
|--------|-------------------------------------------|--------------------------------|---------|
| **E1** | External + internal cost (more accurate) | External + OSPF path cost     | ❌      |
| **E2** | Only external cost used                  | External cost only            | ✅ Yes  |

---

## 📌 Administrative Distance Summary (Important for External Routes)

| Route Source           | AD Value |
|------------------------|----------|
| Connected              | 0        |
| Static                 | 1        |
| EIGRP (internal)       | 90       |
| OSPF                   | 110      |
| OSPF External (E1/E2)  | 110      |
| RIP                    | 120      |
| EIGRP (external)       | 170      |




