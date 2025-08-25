# Syslog Severity Levels (0–7)

| Level | Name           | Description                               | Typical Examples                                 |
|-------|----------------|-------------------------------------------|--------------------------------------------------|
| 0     | **Emergency**   | System is unusable                        | Kernel panic, complete system failure             |
| 1     | **Alert**       | Immediate action required                 | Database corruption, lost system partition       |
| 2     | **Critical**    | Critical condition                        | Hardware failure, out of memory/disk             |
| 3     | **Error**       | Error condition                          | Interface down, configuration error              |
| 4     | **Warning**     | Warning condition                        | High CPU usage, nearing disk capacity            |
| 5     | **Notice**      | Normal but significant condition          | Routing protocol flap, interface reset           |
| 6     | **Informational**| Informational messages                  | Successful login, service started                |
| 7     | **Debug**       | Debug-level messages                     | Detailed diagnostic logs, packet-level traces    |

**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ceCream **D**aily

When a level is specified in the logging trap level command, the router is configured to send messages with lower severity levels as well.

---

### 🔥 **Level 0 – Emergency**
- **Description**: System is **unusable**
- **Examples**:
  - Kernel panic
  - System crash
  - Power failure or total hardware failure

---

### 🚨 **Level 1 – Alert**
- **Description**: **Immediate action required**
- **Examples**:
  - Lost critical system component
  - Database corruption
  - Failed system partition

---

### ❗ **Level 2 – Critical**
- **Description**: Critical condition, but system still running
- **Examples**:
  - Hardware failure
  - Out of memory
  - RAID array failure

---

### ⚠️ **Level 3 – Error**
- **Description**: General error condition
- **Examples**:
  - Interface down unexpectedly
  - Application crash
  - Authentication failure

---

### ⚡ **Level 4 – Warning**
- **Description**: Warning condition, may require attention
- **Examples**:
  - High CPU usage
  - Disk space nearing capacity
  - Packet drops on an interface

---

### 📘 **Level 5 – Notice**
- **Description**: **Normal but significant condition**
- **Examples**:
  - Routing instance flapped
  - Interface reset or reinitialized
  - Configuration chang

---
### Divers
A syslog facility is a categorization or tag used to identify the source or origin of a log message, such as which system process, application, or service generated it.

**Syslog Facility** = Source Identifier

Used to determine which process or subsystem generated the log message.