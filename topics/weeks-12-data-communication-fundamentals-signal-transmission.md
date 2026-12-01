---
title: "Weeks 1–2: Data Communication Fundamentals & Signal Transmission"
id: "kb_1795452162143"
category: "SOEN 220"
timestamp: "2026-11-23T16:42:42.143Z"
source: "https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1789762445/units/soen220/notes.pdf"
tags: []
---
# Weeks 1–2: Data Communication Fundamentals & Signal Transmission

> **Category:** SOEN 220 | **ID:** `kb_1795452162143` | **Date:** 2026-11-23T16:42:42.143Z
> **Source:** https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1789762445/units/soen220/notes.pdf

## SOEN 220 — Data Communication Fundamentals & Signal Transmission

- **Academic Unit:** SOEN 220
- **Weekly Batch:** Weeks 1–2
- **Original Source PDF:** [SOEN220_Data_Communication_Weeks1-2_Notes.pdf](https://res.cloudinary.com/nd4ofxfu/raw/upload/fl_attachment/v1789762445/units/soen220/notes.pdf)

---

### Page 1

Funny fact: The first message ever sent over ARPANET in 1969 was "LO" — the system crashed before they could finish typing "LOGIN". Page 1
Plug Wa Notes • SOEN 220 • Kisii University
SOEN 220
Data Communication & Networks
Weeks 1 – 2 | Clean Revision Notes
Software Engineering • Kisii University
1. What is Data Communication?
Data communication is the process of exchanging data or information between two or more devices through a transmission
medium such as a wire cable or wireless channel. For communication to occur, the devices must be part of a communication
system made up of a combination of hardware (physical equipment) and software (programs).
In simple terms: Data Communication = Transfer of data from a source to a destination in a form that the receiver can understand and
use.
2. Components of a Data Communication System
A complete data communication system has five basic components:
1. Message
The information (data) to be communicated. It can be text, numbers, pictures, audio, video, or any combination of these.
2. Sender (Source)
The device that sends the data message. It can be a computer, phone, camera, or any other device capable of sending data.
3. Receiver
The device that receives the message. It must be able to accept and interpret the data sent by the source.
4. Transmission Medium
The physical path through which the message travels from sender to receiver. Examples: twisted-pair cable, coaxial cable,
fibre-optic cable, or free space (wireless).
5. Protocol
A set of rules that govern data communication. It represents an agreement between the communicating devices. Without a
protocol, devices may be connected but cannot understand each other.
3. Data Flow (Transmission Modes)
Communication between two devices can happen in three different ways depending on the direction of data flow:
Simplex
Data flows in one direction only. One device can only send and the other can only receive. Example: Traditional keyboard →
computer, or a radio broadcast. The receiver cannot send any data back.
Half-Duplex
Each device can both send and receive, but not at the same time. When one device is sending, the other can only receive,
and vice versa. Example: Walkie-talkies or older police radio systems.
Full-Duplex
Both devices can send and receive data simultaneously. This is the most efficient mode. Example: Modern telephone
conversations or high-speed internet connections.

### Page 2

Funny fact: The term "bug" in computing came from an actual moth found stuck in a relay of the Harvard Mark II computer in 1947. Page 2
Plug Wa Notes • SOEN 220 • Kisii University
4. Networks and Types of Networks
A network is a set of devices (often called nodes) connected by communication links. A node can be a computer, printer, or
any other device capable of sending and/or receiving data.
4.1 Types of Networks by Size / Coverage
PAN – Personal Area Network
Smallest network, usually covers a range of a few metres. Example: connecting your phone to wireless earphones via
Bluetooth.
LAN – Local Area Network
Covers a small geographical area such as a single building, office, or campus. High speed and low error rate. Example: the
network inside a university computer lab.
MAN – Metropolitan Area Network
Covers a larger area than a LAN, typically a city or a large campus. Example: a network connecting several branches of a
bank within Nairobi.
WAN – Wide Area Network
Covers a very large geographical area (country, continent, or the whole world). The Internet is the largest and best-known
WAN.
4.2 Other Important Network Concepts
Internet – A global system of interconnected computer networks that use the Internet Protocol suite (TCP/IP).
Intranet – A private network that uses Internet technologies but is restricted to an organisation’s internal users.
Extranet – An intranet that has been extended to allow controlled access by external users (partners, suppliers, customers).
5. Criteria of a Good Data Communication System / Network
When evaluating a network, three main criteria are used:
1. Performance
Depends on the number of users, type of transmission medium, hardware capabilities, and software efficiency. It is often
measured by throughput (how much data is actually delivered) and delay / latency (how long it takes for data to travel from
source to destination).
2. Reliability
Measured by how often the network fails, how long it takes to recover from failure, and how robust it is against disasters or
attacks. A reliable network has high availability and good fault tolerance.
3. Security
Protecting data from unauthorised access, damage, or modification. This includes physical security of equipment as well as
protection against viruses, eavesdropping, and cyber attacks.
6. Network Topology
Topology refers to the layout or arrangement of devices and connections in a network. There are two main views of topology:
• Physical Topology – The actual physical arrangement of cables and devices (what you can see and touch).
• Logical Topology – How data actually flows in the network (which can be different from the physical layout).
Common Physical Topologies:
Mesh
Every device is connected to every other device. Very reliable but expensive and complex. Used in critical systems.
Star
All devices connect to a central hub or switch. Easy to install and manage. If the centre fails, the whole network goes down.
Bus
All devices share a single backbone cable. Simple and cheap, but if the main cable fails, the entire network fails.
Ring
Each device connects to exactly two other devices, forming a circle. Data travels in one direction. Failure of one device can
affect the whole ring unless dual rings are used.
Hybrid
Combination of two or more topologies (e.g., star-bus or star-ring). Most large modern networks are hybrid.

### Page 3

Funny fact: There are more devices connected to the internet than there are people on Earth — and the gap keeps growing every year. Page 3
Plug Wa Notes • SOEN 220 • Kisii University
7. Transmission Media
The transmission medium is the physical path between transmitter and receiver. It is broadly divided into two categories:
7.1 Guided Media (Wired)
Signals are guided along a solid medium. Common types:
• Twisted-Pair Cable – Two insulated copper wires twisted together. Cheap and widely used in LANs (e.g., Ethernet cables).
• Coaxial Cable – Central conductor surrounded by insulating layer, metallic shield, and outer plastic cover. Better shielding
than twisted pair.
• Fibre-Optic Cable – Uses light pulses through glass or plastic fibres. Extremely high bandwidth, immune to electromagnetic
interference, and suitable for long distances.
7.2 Unguided Media (Wireless)
Signals travel through air or free space without a physical conductor. Examples include radio waves, microwaves, infrared,
and satellite communication. Wireless is more flexible but generally more susceptible to interference and security issues.
8. Switching Techniques
When data needs to travel across a network with multiple intermediate nodes, switching decides how the data is forwarded.
Three main switching techniques exist:
Circuit Switching
A dedicated communication path is established between sender and receiver for the entire duration of the conversation. Used
in traditional telephone networks. Three phases: Path establishment → Data transfer → Path termination. Resources are
reserved even if no data is being sent (can be inefficient).
Packet Switching
Data is broken into small packets. Each packet is sent independently and may take different routes. Packets are reassembled
at the destination. More efficient use of network resources. This is how the Internet works.
Message Switching
The entire message is sent from node to node (store-and-forward). Each intermediate node receives the full message, stores
it, and then forwards it. Less common today compared to packet switching.
9. Types of Connections
• Point-to-Point – Direct dedicated link between two devices. Simple and secure but does not scale well.
• Multipoint / Multidrop – More than two devices share a single link. Cheaper but requires mechanisms to control who
transmits when.
• Broadcast – One device sends and all other devices on the network receive the message (classic example: traditional
Ethernet hub).
10. Data Transmission Process (Simplified)
A typical flow when sending data looks like this:
1. Source generates the raw data (message).
2. Data is encoded into a form suitable for transmission (bits, signals).
3. The encoded signal is transmitted over the medium.
4. At the receiving end the signal is decoded back into usable data.
5. The receiver gets the original message.
Protocols and error-control mechanisms work throughout this process to ensure the data arrives correctly and in order.

### Page 4

Funny fact: The average person spends more time waiting for pages to load than they realize — good network design saves collective years of human life. Page 4
Plug Wa Notes • SOEN 220 • Kisii University
11. Important Supporting Concepts
Flow Control
A technique that ensures the sender does not overwhelm the receiver with data faster than it can process. It prevents buffer
overflow and data loss.
Error Detection & Correction
Methods used to discover whether data has been corrupted during transmission and, if possible, to correct it. Common
techniques include parity bits, checksums, and CRC (Cyclic Redundancy Check).
Addressing
Every device on a network needs a unique address so that data can be delivered to the correct destination. Examples: MAC
addresses (physical) and IP addresses (logical).
Routing
The process of selecting the best path for data to travel from source to destination across multiple networks. Routers perform
this function using routing tables and protocols.
Network Management
Activities required to keep a network running efficiently and securely. Key areas include:
• Security management
• Performance / bandwidth monitoring
• Fault detection and recovery
• Configuration management
• Accounting (who is using what resources)
12. Advantages of Networking
• Resource sharing (printers, files, internet connection)
• Better communication and collaboration
• Centralised data management and backup
• Cost reduction through shared hardware and software
• Improved reliability and redundancy (if designed well)
• Easier expansion and scalability
13. Reference Models (Brief Introduction)
To standardise how different systems communicate, two important models were developed:
• OSI Model (Open Systems Interconnection) – A 7-layer theoretical model developed by ISO. It is excellent for
understanding and teaching networking concepts.
• TCP/IP Model – The practical model actually used on the Internet. It has 4 (or 5) layers and is the foundation of modern
networking.
You will study both models in more detail in later weeks. For now, just remember that they provide a structured way to think about the
different functions needed for successful data communication.
14. Emerging Issues in Data Communication
Modern networks face several ongoing challenges:
• Ever-increasing demand for higher bandwidth and lower latency
• Security threats (hacking, malware, phishing, DDoS attacks)
• Privacy concerns with large-scale data collection
• Network congestion and quality of service (QoS)
• Integration of IoT (Internet of Things) devices at massive scale
• Energy efficiency of network infrastructure
These notes cover the foundational concepts from the first two weeks of SOEN 220. Master these ideas well — almost
everything later in the unit builds on them.
Tip for revision: Try to explain each concept out loud in your own words. If you can teach it to a classmate, you truly understand it.
