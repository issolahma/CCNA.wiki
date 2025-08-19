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