# 🔧 CCNA — Show Interface Troubleshooting Cheat Sheet

## 🏷️ Key Conditions & Symptoms

### 1. Duplex Mismatch
- **Symptoms:**
  - Interface shows **Half-duplex** on one side, **Full-duplex** on the other
  - **Collisions, late collisions, CRC errors**
- **Cause:** Ends of a link not configured the same (auto/forced mismatch).
- **Fix:** Ensure both sides use the same duplex (prefer auto on both, or hardcode both).

---

### 2. Bad NIC (or faulty cable)
- **Symptoms:**
  - High **input errors, CRC errors, overruns**
  - **Watchdog** or **interface resets**
  - Errors persist even at low traffic
- **Cause:** Defective network card or cable.
- **Fix:** Replace NIC/cable.

---

### 3. Broadcast Storm
- **Symptoms:**
  - Extremely high number of **broadcast packets**
  - Input/output rates spike
  - CPU utilization may rise on switch
- **Cause:** Layer 2 loop, misconfigured network (STP failure).
- **Fix:** Check spanning-tree, enable storm-control.

---

### 4. High Throughput
- **Symptoms:**
  - High **input/output rate** (close to interface bandwidth)
  - No significant errors, no collisions
- **Cause:** Interface is **busy but healthy**.
- **Fix:** Monitor, consider upgrading bandwidth if persistent.

---

## 📊 Quick Reference — `show interface` Clues

| Symptom                | Likely Issue        |
|-------------------------|---------------------|
| Many **collisions**     | Duplex mismatch     |
| **CRC / frame errors**  | Bad NIC or cable    |
| **Lots of broadcasts**  | Broadcast storm     |
| High bps, **no errors** | High throughput     |

---

✅ **Tip for exams:**  
- Look at **duplex & collision counters** → mismatch.  
- Look at **error counters** → bad NIC/cable.  
- Look at **broadcast counts** → storm.  
- Look at **traffic rate vs bandwidth** → high throughput.
