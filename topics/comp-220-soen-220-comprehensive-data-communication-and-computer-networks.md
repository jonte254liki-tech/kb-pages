---
title: "COMP 220 / SOEN 220: Comprehensive Data Communication and Computer Networks"
id: "kb_1795543645344"
category: "SOEN 220"
timestamp: "2026-11-24T18:07:25.344Z"
source: "file:///C:/Users/Admin/Downloads/comp%20220%20data%20communication%20and%20computer%20networks.docx"
tags: []
---
# COMP 220 / SOEN 220: Comprehensive Data Communication and Computer Networks

> **Category:** SOEN 220 | **ID:** `kb_1795543645344` | **Date:** 2026-11-24T18:07:25.344Z
> **Source:** file:///C:/Users/Admin/Downloads/comp%20220%20data%20communication%20and%20computer%20networks.docx

---
title: "COMP 220 / SOEN 220: Comprehensive Data Communication and Computer Networks"
external_id: "kb_1795543645344"
category: "SOEN 220"
learned_at: "2026-11-24T18:07:25.344Z"
source: "C:\Users\Admin\Downloads\comp 220 data communication and computer networks.docx"
created_via: "jonte_kb_dispatcher"
ai_provider: "Jonte Knowledge Archiver"
ai_model: "Canonical Synthesis"
mcp_client_name: "Jonte Learning Companion"
attribution_source: "caller_reported"
mastery_score: 1
times_reviewed: 0
---
# COMP 220 / SOEN 220: Comprehensive Data Communication & Computer Networks
> **Category:** SOEN 220 / COMP 220 | **ID:** `kb_1795543645344` | **Learned:** 2026-11-24
> **Source:** [comp 220 data communication and computer networks.docx](file:///C:/Users/Admin/Downloads/comp%20220%20data%20communication%20and%20computer%20networks.docx)

---

## 1. Core Concept & Intuition

**Data Communication** is the systematic transport and exchange of digitally represented information between communicating devices over a physical transmission medium according to predetermined rules (**protocols**).

At its essence, data communication bridges software abstractions (bytes, frames, files, messages) and physical reality (voltages, light pulses, radio frequencies). The goal of any communication architecture is to ensure reliable, high-speed, and secure transmission across potentially noisy and lossy physical conduits.

### The 3 Core Effectiveness Metrics
1. **Delivery:** The system must reliably transport bits to the intended destination node (and only that node).
2. **Accuracy:** Data must be delivered without bit corruption or loss; corrupted data left uncorrected is unusable.
3. **Timeliness:** Data must arrive within acceptable delay boundaries (latency and jitter). Real-time streams (voice, video) require immediate, ordered delivery without perceptible lag.

```
+------------+       Transmitted Signal       +------------+
|   Sender   | -----------------------------> |  Receiver  |
| (Computer) |           [ Medium ]           | (Computer) |
+------------+        Guided / Unguided       +------------+
      ^                                             ^
      +================ [ Protocol ] ===============+
             (Governing Rules & Conventions)
```

---

## 2. Detailed Technical Breakdown

### A. The 5 Foundational Components of Communication
1. **Message:** The data payload to be communicated (text, numbers, images, audio, video).
2. **Sender (Transmitter):** The originating device that formats and sends the message (workstation, server, phone).
3. **Receiver:** The destination sink that accepts and decodes the message.
4. **Medium:** The physical conduit carrying signals between sender and receiver.
5. **Protocol:** The set of rules governing syntax, semantics, and synchronization between communicating devices.

---

### B. Transmission Media: Guided vs. Unguided

| Media Type | Category | Physical Mechanism | Bandwidth / Distance | Key Properties & Vulnerabilities | Common Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Twisted Pair (UTP/STP)** | Guided | Insulated copper wires twisted in helical pairs to cancel EMI/crosstalk | Up to 10 Gbps (Cat 6a/7); ~100m limit | Cost-effective, flexible; susceptible to noise if unshielded | Office LANs, structured cabling, telephony |
| **Coaxial Cable** | Guided | Central copper conductor, dielectric insulator, braided metallic shield | Up to ~500 Mbps; higher noise resistance | Bulkier, harder to terminate and install | Cable broadband (DOCSIS), legacy bus networks |
| **Optical Fiber** | Guided | Core of high-purity glass/silica carrying light via Total Internal Reflection | Terabits/sec; 10–50+ km without repeaters | Zero electromagnetic interference; high installation/splicing cost | Telecommunication backbones, inter-building links, FTTH |
| **Terrestrial Microwave** | Unguided | Earth-bound directional line-of-sight parabolic dishes (1–40 GHz) | Hundreds of Mbps; up to ~50 km per hop | Vulnerable to rain fade, terrain obstruction, atmospheric absorption | Cellular base station backhaul, remote tower links |
| **Satellite Microwave** | Unguided | Ground stations communicating via GEO or LEO transponders | Global coverage; high latency (~250ms propagation for GEO) | High latency, launch expenses, weather fade | Remote oceanic/rural connectivity, GPS, global broadcasting |

---

### C. Transmission Modes

1. **Directionality:**
   - **Simplex:** Strictly one-way communication (e.g., keyboard to computer, traditional radio/TV broadcasting).
   - **Half-Duplex:** Bidirectional, but only one station can transmit at any given instant (e.g., walkie-talkie).
   - **Full-Duplex:** Simultaneous bidirectional transmission (e.g., switched Ethernet, cellular calls).

2. **Temporal Timing:**
   - **Parallel Transmission:** Multiple bits (e.g., 8 bits across 8 separate lines) are transmitted simultaneously per clock cycle. Ideal for short-distance internal buses; suffers from clock skew and crosstalk over longer distances.
   - **Serial Transmission:** Bits travel sequentially in a single line. Preferred for medium-to-long distance networking:
     - **Asynchronous Serial:** Bits are framed between **Start bits** (low/0) and **Stop bits** (high/1). Sender and receiver do not maintain a permanent synchronized clock; variable gaps can occur between character bytes.
     - **Synchronous Serial:** Continuous streams of bits regulated by a common synchronized clock. Eliminates per-byte start/stop overhead, yielding much higher throughput.

```
Asynchronous Character Framing:
+-----------+---+---+---+---+---+---+---+---+----------+
| Start (0) | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 0 | Stop (1) | [Idle Line]
+-----------+---+---+---+---+---+---+---+---+----------+
```

---

### D. Modulation & Demodulation

**Modulation** is the process of altering a high-frequency analog **carrier wave** ($s(t) = A \sin(2\pi f t + \phi)$) to represent baseband information signals.
**Demodulation** extracts the original information signal from the modulated carrier at the receiver. A **Modem** combines both functions.

#### Motivation for Modulation:
- **Antenna Feasibility:** Antenna height is proportional to wavelength ($\lambda = c / f$). Modulating onto high carrier frequencies dramatically shrinks required antenna sizes.
- **Multiplexing:** Allows multiple channels to share a single wideband medium using Frequency Division Multiplexing (FDM).
- **Interference Reduction:** Moves baseband signals out of low-frequency ambient electrical noise zones.

#### Key Modulation Schemes:
- **Analog-to-Analog Modulation:**
  - **Amplitude Modulation (AM):** Modulates the carrier amplitude $A$ proportionally to the message waveform; frequency and phase remain constant.
  - **Frequency Modulation (FM):** Shifts carrier frequency $f$ according to the message; provides high noise immunity.
  - **Phase Modulation (PM):** Changes the phase angle $\phi$ according to the modulating message.
- **Digital-to-Analog Conversion (Shift Keying):**
  - **Amplitude Shift Keying (ASK):** Binary 1 holds amplitude; binary 0 drops to 0 or lower level. Simple but susceptible to line noise.
  - **Frequency Shift Keying (FSK):** Binary 1 is encoded as frequency $f_1$; binary 0 is encoded as frequency $f_2$.
  - **Phase Shift Keying (PSK):** Phase shifts upon symbol transitions (e.g., BPSK uses 0 deg and 180 deg).
  - **Quadrature Phase Shift Keying (QPSK):** Shifts phase in 4 quadrants (45 deg, 135 deg, 225 deg, 315 deg), encoding **2 bits per symbol** ($2\times$ bandwidth efficiency).

---

### E. Information Coding & Line Coding (Digital-to-Digital)

Line coding maps binary digits into discrete electrical voltage sequences:

| Line Coding Scheme | Signaling Rule | Clock Synchronization | DC Component |
| :--- | :--- | :--- | :--- |
| **Unipolar NRZ** | Positive voltage for `1`, zero voltage for `0` | Poor (runs of `0`s or `1`s cause clock drift) | High DC bias |
| **Polar NRZ-L** | Positive voltage for `0`, negative voltage for `1` | Poor during long runs of identical bits | Low DC |
| **Polar NRZ-I** | Signal transition at start of bit denotes `1`; no transition denotes `0` | Synchronizes on `1`s; loses clock on long runs of `0`s | Low DC |
| **Return-to-Zero (RZ)** | High ($+V$) or Low ($-V$) for first half of bit; returns to $0V$ mid-bit | Excellent mid-bit pulse synchronization | Requires $2\times$ bandwidth |
| **Manchester** | Mid-bit transition: High-to-Low = `0`, Low-to-High = `1` | Self-clocking on every single bit cell | Used in classic 10BASE-T Ethernet |
| **Differential Manchester** | Transition at start of bit = `0`; no transition at start = `1` (always mid-bit transition) | Robust noise immunity and synchronization | High bandwidth requirement |

```
Manchester Encoding Waveform:
Bit:         [  0  ]      [  1  ]      [  0  ]
Signal:     +--+         +----+        +--+
            |  |         |    |        |  |
         ---+  +---   ---+    +---  ---+  +---
               Mid-bit      Mid-bit       Mid-bit
```

---

### F. Error Detection & Correction Mechanisms

Transmission noise and signal degradation inevitably introduce bit corruption.

1. **Error Classifications:**
   - **Single-Bit Error:** Exactly one bit in a data unit changes (e.g., 00010000 becomes 00000000).
   - **Burst Error:** Two or more consecutive bits are corrupted by transient electrical spikes or lightning.

2. **Detection Techniques:**
   - **Parity Check:** Appends an extra parity bit to make the count of `1`s always even (Even Parity) or odd (Odd Parity). Ineffective if an even number of bits flip.
   - **Cyclic Redundancy Check (CRC):**
     - Uses modulo-2 binary polynomial division (XOR arithmetic).
     - Sender divides binary frame $M(x)$ by predetermined generator polynomial $G(x)$.
     - The resulting remainder is appended to the frame as the Frame Check Sequence (FCS).
     - The receiver re-divides the entire received block by $G(x)$; a non-zero remainder signals corruption.

3. **Correction Approaches:**
   - **Backward Error Correction (ARQ):** Receiver requests retransmission when an error is flagged (Stop-and-Wait, Go-Back-N, Selective Repeat).
   - **Forward Error Correction (FEC):** Sender encodes redundant parity bits (e.g., Hamming codes) enabling the receiver to independently detect and flip corrupted bits without retransmission.

---

### G. Network Topologies & Architectural Properties

$$\text{Total Dedicated Links for Mesh of } N \text{ nodes} = \frac{N(N - 1)}{2}$$

| Topology | Physical Layout | Fault Tolerance | Installation & Cabling | Primary Applications |
| :--- | :--- | :--- | :--- | :--- |
| **Mesh** | Dedicated point-to-point links between every pair of nodes | Maximum; link failure does not affect other nodes | High cost; $O(N^2)$ cabling complexity | Mission-critical backbones, telecom core networks |
| **Star** | All stations connect directly to a central Hub or Switch | High; single cable break isolates only that device. Central hub failure stops network | Straightforward to wire, troubleshoot, and expand | Modern home, enterprise, and campus LANs |
| **Bus** | Single linear backbone cable with drop lines and taps | Low; a single break in the bus disables the entire segment | Minimal cabling; difficult to locate faults | Legacy Ethernet (10BASE2/5), industrial control buses |
| **Ring** | Nodes form an unbroken circular loop with exactly 2 neighbors | Low in single ring; dual-ring provides auto-healing redundancy | Deterministic token access; adding nodes briefly interrupts traffic | Fiber Distributed Data Interface (FDDI), SONET rings |
| **Tree / Hybrid** | Star-configured branches connected to a central trunk backbone | High; subtree faults do not propagate to the main network | Highly modular and scalable | Multi-building corporate and university networks |

---

### H. Network Interconnection Hardware

```
OSI Layer 7: Application  --> [ Gateway ] (Application protocol & format translation)
OSI Layer 3: Network      --> [ Router ] (IP routing, logical subnetting, path selection)
OSI Layer 2: Data Link    --> [ Switch / Bridge ] (MAC table learning, collision isolation)
OSI Layer 1: Physical     --> [ Repeater / Hub ] (Signal amplification & bit broadcasting)
```

1. **Repeater:** Layer 1 device that regenerates, cleans, and retimes electrical/optical signals to extend physical distance.
2. **Hub:** Multi-port repeater. Broadcasts any incoming bit across all other ports; creates a single shared collision domain.
3. **Bridge:** Layer 2 device connecting two network segments; filters frames by reading MAC addresses.
4. **Switch:** Intelligent Layer 2 device. Learns hardware MAC addresses into its Content Addressable Memory (CAM) table and forwards frames strictly to the target port, creating dedicated collision-free domains.
5. **Router:** Layer 3 device. Evaluates IP headers, maintains dynamic routing tables (OSPF, BGP, RIP), and routes packets across disparate subnets.
6. **Gateway:** Operates across Layers 4–7. Translates between incompatible network architectures, encoding schemes, and protocols (e.g., cellular voice to VoIP, or corporate intranet to cloud).

---

### I. Layered Protocol Architectures: OSI vs. TCP/IP

```mermaid
graph LR
    subgraph OSI_7_Layer ["OSI Reference Model"]
        O7["7. Application (User services: HTTP, FTP)"]
        O6["6. Presentation (Encryption, formatting)"]
        O5["5. Session (Dialog management)"]
        O4["4. Transport (End-to-end: TCP, UDP)"]
        O3["3. Network (IP addressing & routing)"]
        O2["2. Data Link (Frames, MAC addressing)"]
        O1["1. Physical (Bits on wires & signals)"]
    end

    subgraph TCPIP_4_Layer ["TCP/IP Protocol Suite"]
        T4["Application Layer (HTTP, SMTP, FTP, DNS)"]
        T3["Transport Layer (TCP, UDP, RTP)"]
        T2["Internet Layer (IP, ICMP, ARP, RARP)"]
        T1["Network Access Layer (Ethernet, Wi-Fi)"]
    end

    O7 --- T4
    O6 --- T4
    O5 --- T4
    O4 --- T3
    O3 --- T2
    O2 --- T1
    O1 --- T1
```

#### Application Layer Protocols:
- **HTTP / HTTPS:** HyperText Transfer Protocol for web communication. HTTP/1.0 opened fresh TCP connections per asset; HTTP/1.1 introduced persistent keep-alive connections.
- **FTP:** File Transfer Protocol utilizing dual ports: Port 21 for Control/Commands and Port 20 for bulk Data transfer.
- **SMTP:** Simple Mail Transfer Protocol; push-based mechanism for sending emails between client and mail servers.
- **POP3 vs. IMAP:**
  - **POP3 (Post Office Protocol v3):** Downloads messages to a local client and typically deletes them from the remote server.
  - **IMAP (Internet Message Access Protocol):** Keeps emails synchronized on the central server across multiple devices and folders.

---

## 3. Real-World Mechanism: End-to-End Packet Lifecycle

When an end-user navigates to `http://campus.edu/grades.html`:

1. **Application Layer (DNS & HTTP):** The browser crafts an `HTTP GET /grades.html` request. If the server IP is unknown, DNS queries resolve `campus.edu` to `10.20.30.40`.
2. **Transport Layer (TCP):** A TCP 3-way handshake (`SYN` -> `SYN-ACK` -> `ACK`) establishes a connection to port 80. The GET request is packaged into segments with sequence and acknowledgment numbers.
3. **Internet Layer (IP):** The segment is wrapped in an IP datagram with source IP (`192.168.1.100`) and destination IP (`10.20.30.40`).
4. **Data Link Layer (Ethernet):** An Ethernet frame encapsulates the IP packet. The local default gateway router MAC address is resolved via ARP and inserted as the destination MAC. A 32-bit CRC checksum is calculated and appended.
5. **Physical Layer (Manchester / 4B5B Line Coding):** Bits are converted into physical voltage transitions on copper twisted pair cables.
6. **Switch Forwarding:** The local Layer 2 switch checks its CAM table and forwards the frame out the specific port leading to the default gateway router.
7. **Routing & Gateway Traversal:** The router strips the Ethernet frame, inspects the destination IP, decrements the TTL, and consults routing tables to forward the packet across intermediate WAN hops to the destination web server.

---

## 4. Quick Recall Points (Active Recall & Spaced Repetition)

- **Q1: What are the three fundamental metrics determining data communication effectiveness?**
  *Answer:* **Delivery** (reaching the right destination), **Accuracy** (uncorrupted data), and **Timeliness** (timely delivery without obstructive delay/jitter).
- **Q2: Why does synchronous serial transmission achieve higher spectral efficiency than asynchronous transmission?**
  *Answer:* Asynchronous transmission incurs 20–30% overhead by wrapping every 8-bit character with start and stop bits. Synchronous transmission synchronizes clocks and transmits blocks of payload bits continuously.
- **Q3: What makes Manchester line coding "self-clocking"?**
  *Answer:* Every bit cell contains a mandatory electrical transition in the exact center (High-to-Low for 0, Low-to-High for 1), allowing the receiver's clock recovery circuits to stay continuously synchronized.
- **Q4: How does a Layer 2 Switch differ from a Layer 1 Hub?**
  *Answer:* A Hub blindly broadcasts incoming electrical signals out to all ports (one shared collision domain). A Switch examines Layer 2 MAC addresses, builds a dynamic forwarding table, and forwards frames only to the designated port (isolating collision domains).
- **Q5: How many dedicated links are needed to construct a fully connected mesh network of 8 nodes?**
  *Answer:* $N(N - 1) / 2 = 8(7) / 2 = 28$ dedicated links.
- **Q6: How does a Gateway differ from a Router?**
  *Answer:* A Router operates at Layer 3 to forward packets between networks using the same protocol suite (e.g., IP routing). A Gateway operates at Layers 4–7 to translate between completely different protocols, architectures, and data formats.

