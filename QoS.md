Q at the end = queuing protocol = congestion management
* CBWFQ
* PQ (Priority Queueing)

### Data
WFQ, WRED (ineffective for voice applications)

### Voice - Video
LLQ, PQ

### Key Insights:

* Use **PQ or LLQ for voice** to ensure low latency. 

* Use **Priority Queuing (PQ)** when you need to **prioritize voice traffic in a data-heavy network**. It ensures voice quality by giving it top priority in transmission.

* Use WRED for data-heavy networks to avoid congestion collapse (TCP-sensitive). **WRED (Weighted Random Early Detection)**: Used for congestion avoidance by **randomly dropping packets** — not ideal for voice, as voice is sensitive to packet loss.

* WFQ and CBWFQ are great when fairness is needed across different flows or applications.

* Policing is for control/enforcement; shaping is for smoothing traffic.

* **Marking** is the QoS (Quality of Service) per-hop behavior that modifies the value of the **ToS** (Type of Service) field in an IPv4 packet header.

# 🎛️ QoS Tools Comparison Table

| QoS Tool | Full Name                   | Traffic Type Optimized | Behavior | Best For | Notes |
|----------|-----------------------------|-------------------------|----------|----------|-------|
| **FIFO** | First In, First Out         | None (default queueing) | No prioritization | Simple, low-load networks | All packets treated equally; no QoS |
| **PQ**   | Priority Queuing            | Real-time (Voice, VoIP) | Strict priority | Voice traffic | Voice always goes first; other queues may starve |
| **WFQ**  | Weighted Fair Queuing       | Interactive data (SSH, Telnet), fair sharing | Bandwidth fairness by flow | Low-bandwidth interactive sessions | Voice can suffer under congestion |
| **CBWFQ**| Class-Based WFQ             | Mixed traffic (voice, video, data) | Bandwidth guarantees per class | Enterprise networks | Does not guarantee low latency for voice |
| **LLQ**  | Low Latency Queuing         | Real-time + data        | CBWFQ + strict priority | VoIP + critical apps | Modern replacement for PQ with policing |
| **WRED** | Weighted Random Early Detection | TCP-based data (bulk transfers) | Early packet drop to prevent congestion | Congested links with TCP traffic | Drops lower-priority or large flows earlier |
| **Policing** | Traffic Policing         | Any                     | **Drops or marks excess traffic** | Enforcing traffic contracts | Can introduce jitter and loss if used on voice |
| **Shaping** | Traffic Shaping          | Any                     | **Buffers excess traffic** | Congested WAN links | Smooths traffic bursts, avoids loss |

