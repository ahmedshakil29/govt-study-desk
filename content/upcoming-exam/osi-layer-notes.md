# 🌐 OSI Model (Open Systems Interconnection) — Complete Exam Notes

> **Target:** BCS (IT), Bangladesh Bank AD/AP (ICT), Assistant Programmer, Assistant Network Engineer (ANE), Assistant Maintenance Engineer (AME) ও অন্যান্য CSE/IT নিয়োগ পরীক্ষা
> **Subject Area:** Data Communication & Computer Networking

---

## 📑 সূচিপত্র

1. [Topic Introduction](#1-topic-introduction)
2. [Important Definitions](#2-important-definitions)
3. [Core Concepts: Layering, Peer-to-Peer, Encapsulation](#3-core-concepts-layering-peer-to-peer-encapsulation)
4. [Seven Layers — বিস্তারিত](#4-seven-layers--বিস্তারিত)
5. [Layer-wise Master Table](#5-layer-wise-master-table)
6. [Devices & Layers](#6-devices--layers)
7. [Protocols & Port Numbers](#7-protocols--port-numbers)
8. [Step-by-Step Example: একটি Web Page খোলা](#8-step-by-step-example-একটি-web-page-খোলা)
9. [OSI vs TCP/IP Model](#9-osi-vs-tcpip-model)
10. [Advantages & Disadvantages](#10-advantages--disadvantages)
11. [Troubleshooting-এ OSI-এর ব্যবহার](#11-troubleshooting-এ-osi-এর-ব্যবহার)
12. [Common Confusions & Exam Traps](#12-common-confusions--exam-traps)
13. [Important MCQs](#13-important-mcqs)
14. [Quick Revision](#14-quick-revision)

---

## 1. Topic Introduction

১৯৭০-এর দশকে IBM, DEC ইত্যাদি প্রতিটি কোম্পানির নিজস্ব Network ব্যবস্থা ছিল, যেগুলো একে অপরের সাথে যোগাযোগ করতে পারত না। এই সমস্যা সমাধানে **ISO (International Organization for Standardization)** একটি সাধারণ কাঠামো প্রস্তাব করে, যাতে **যেকোনো কোম্পানির System অন্য System-এর সাথে যোগাযোগ করতে পারে** — এটাই **OSI Model**।

### 📜 মূল তথ্য (Exam-এ আসে)
- **Developed by:** **ISO**
- **Standard:** ISO 7498 (পরবর্তীতে ISO/IEC 7498-1)
- **প্রকাশ:** **১৯৮৪** সালে Standard হিসেবে প্রকাশিত (কাজ শুরু ১৯৭০-এর দশকের শেষে)
- **Layer সংখ্যা:** **৭টি**
- **প্রকৃতি:** এটি একটি **Reference Model / Conceptual Framework** — নিজে কোনো Protocol নয়।

> ⚠️ **Trap:** OSI Model তৈরি করেছে **ISO**। "ISO" ও "OSI" — একটি সংস্থা, অন্যটি Model। প্রশ্নে অপশনে দুটোই থাকতে পারে।

### 🏠 বাস্তব উদাহরণ — চিঠি পাঠানো
ধরো তুমি বিদেশে একটি চিঠি পাঠাচ্ছ:
- তুমি চিঠি লিখলে (**Application**)
- ভাষা অনুবাদ করলে / খামে সিল দিলে (**Presentation**)
- কথোপকথন কখন শুরু-শেষ হবে ঠিক করলে (**Session**)
- বড় চিঠি কয়েকটি খামে ভাগ করে নম্বর দিলে (**Transport**)
- খামে দেশের ঠিকানা লিখে পোস্ট অফিস রুট ঠিক করল (**Network**)
- এক পোস্ট অফিস থেকে পরের পোস্ট অফিসে পৌঁছানো (**Data Link**)
- ট্রাক/বিমানে আসলে চিঠি বহন (**Physical**)

প্রতিটি ধাপ নিজের কাজ করে, অন্যের কাজ নিয়ে মাথা ঘামায় না — এটাই **Layered Architecture**।

---

## 2. Important Definitions

| Term | English Definition | বাংলা ব্যাখ্যা |
|---|---|---|
| **OSI Model** | A seven-layer reference model by ISO that standardizes the functions of a communication system. | ৭ স্তরের একটি কাঠামো, যা Network যোগাযোগের কাজগুলোকে ভাগ করে নির্দিষ্ট করে। |
| **Protocol** | A set of rules governing data communication between peer entities. | যোগাযোগের নিয়মের সমষ্টি (কী, কীভাবে, কখন পাঠানো হবে)। |
| **Interface** | The boundary between two adjacent layers defining services offered. | পাশাপাশি দুই Layer-এর মধ্যে সংযোগস্থল। |
| **Service** | Set of operations a layer provides to the layer above it. | নিচের Layer ওপরের Layer-কে যা সুবিধা দেয়। |
| **SAP (Service Access Point)** | The point where an upper layer accesses services of a lower layer. | ওপরের Layer যেখান দিয়ে নিচের Layer-এর Service নেয় (যেমন Transport-এ Port)। |
| **PDU (Protocol Data Unit)** | The unit of data at a particular layer, including headers. | প্রতিটি Layer-এ Data-র নাম/একক। |
| **Encapsulation** | Adding a layer's header (and trailer) to data while moving down the stack. | নিচে নামার সময় প্রতিটি Layer নিজের Header যোগ করে। |
| **Decapsulation** | Removing headers while moving up the stack at the receiver. | Receiver-এ ওপরে ওঠার সময় Header খুলে ফেলা। |
| **Peer-to-Peer Process** | Communication between the same layers on two different devices. | দুই Device-এর একই Layer-এর মধ্যে (Logical) যোগাযোগ। |

---

## 3. Core Concepts: Layering, Peer-to-Peer, Encapsulation

### 3.1 Layering কেন?
- জটিল যোগাযোগ প্রক্রিয়াকে ছোট ছোট অংশে ভাগ করা যায়।
- এক Layer পরিবর্তন করলে অন্য Layer-এ প্রভাব পড়ে না (যেমন Wi-Fi থেকে Ethernet-এ গেলে Browser বদলাতে হয় না)।
- বিভিন্ন Vendor-এর Product একসাথে কাজ করতে পারে (**Interoperability**)।

### 3.2 Seven Layers — ক্রম

```
 Layer 7  │ Application   │ ┐
 Layer 6  │ Presentation  │ ├─ Upper Layers (User / Software support)
 Layer 5  │ Session       │ ┘
 Layer 4  │ Transport     │ ── Upper ও Lower-এর সংযোগ (End-to-End)
 Layer 3  │ Network       │ ┐
 Layer 2  │ Data Link     │ ├─ Lower Layers (Network support)
 Layer 1  │ Physical      │ ┘
```

> ℹ️ বই ভেদে শ্রেণিবিন্যাস ভিন্ন: কেউ **Layer 5–7 = Upper (Host/Application layers)** এবং **Layer 1–4 = Lower (Media/Data-flow layers)** বলে। Forouzan-এ: 1–3 Network support, 4 সংযোগকারী, 5–7 User support।

### 🧠 মনে রাখার কৌশল (Mnemonic)

```
Top → Bottom (7 → 1):  All People Seem To Need Data Processing
                       Application, Presentation, Session, Transport, Network, Data Link, Physical

Bottom → Top (1 → 7):  Please Do Not Throw Sausage Pizza Away
                       Physical, Data Link, Network, Transport, Session, Presentation, Application
```

### 3.3 Peer-to-Peer Communication

```
   Sender                              Receiver
 ┌─────────┐  ← Layer 7 protocol →  ┌─────────┐
 │   L7    │ - - - - - - - - - - - -│   L7    │
 │   L6    │ - - - - - - - - - - - -│   L6    │
 │   ...   │      (Logical)         │   ...   │
 │   L1    │════════════════════════│   L1    │
 └─────────┘   Physical medium      └─────────┘
              (আসল Data এখান দিয়েই যায়)
```
- **Vertical:** একই Device-এ পাশাপাশি Layer-এর মধ্যে **Interface**-এর মাধ্যমে।
- **Horizontal:** দুই Device-এর একই Layer-এর মধ্যে **Protocol**-এর মাধ্যমে (Logical / Virtual)।
- **শুধুমাত্র Physical layer-এ Direct (আসল) সংযোগ থাকে।**

### 3.4 Encapsulation & Decapsulation

```
Sender (নিচে নামছে)                              PDU নাম
L7  [               DATA               ]         Data
L6  [ H6 |          DATA               ]         Data
L5  [ H5 | H6 |     DATA               ]         Data
L4  [ H4 | H5 | H6 | DATA              ]         Segment
L3  [ H3 | H4 | H5 | H6 | DATA         ]         Packet
L2  [ H2 | H3 | H4 | H5 | H6 | DATA | T2 ]       Frame   ← Header + Trailer
L1  0101101010101011010101011010101...           Bits
```
- **Data Link layer-ই একমাত্র Layer যা Header-এর পাশাপাশি Trailer (FCS/CRC) যোগ করে।**
- Physical layer কোনো Header যোগ করে না।
- Receiver-এ উল্টো ক্রমে প্রতিটি Layer নিজের Header খুলে ফেলে (**Decapsulation**)।

---

## 4. Seven Layers — বিস্তারিত

### 🔹 Layer 1: Physical Layer

**English:** Responsible for the transmission of raw bits over a physical medium.
**বাংলা:** Bit (0/1)-কে বৈদ্যুতিক Signal, আলো বা রেডিও তরঙ্গে রূপান্তর করে মাধ্যমে পাঠায়।

**প্রধান কাজ:**
- **Physical characteristics** of interface & medium (cable, connector, pin)
- **Representation of bits** — Encoding (Manchester, NRZ ইত্যাদি)
- **Data rate** (bits per second) নির্ধারণ
- **Bit synchronization** — Sender ও Receiver-এর Clock মেলানো
- **Line configuration** — Point-to-point / Multipoint
- **Physical topology** — Bus, Star, Ring, Mesh
- **Transmission mode** — Simplex, Half-duplex, Full-duplex

| বিষয় | তথ্য |
|---|---|
| PDU | **Bit** |
| Devices | **Hub, Repeater**, Cable, Connector (RJ-45), Modem (Signal conversion) |
| Standards/Examples | RS-232, Ethernet physical (10BASE-T, 100BASE-TX), DSL, Bluetooth/Wi-Fi radio part, USB physical |

---

### 🔹 Layer 2: Data Link Layer

**English:** Provides node-to-node (hop-to-hop) delivery of frames and error-free transfer over a single link.
**বাংলা:** একই Link-এ পাশাপাশি দুই Node-এর মধ্যে নির্ভরযোগ্যভাবে Frame পৌঁছে দেয়।

**প্রধান কাজ:**
- **Framing** — Bit stream-কে Frame-এ ভাগ করা
- **Physical addressing** — **MAC address** (48-bit) ব্যবহার
- **Flow control** — দ্রুত Sender যেন ধীর Receiver-কে না ভাসিয়ে দেয়
- **Error control** — **CRC** দিয়ে Error detection, Retransmission
- **Access control** — একই মাধ্যমে কে কখন পাঠাবে (CSMA/CD, CSMA/CA)

**দুটি Sublayer (IEEE 802 অনুযায়ী):**

| Sublayer | কাজ | Standard |
|---|---|---|
| **LLC (Logical Link Control)** — ওপরের অংশ | Network layer-এর সাথে Interface, Flow/Error control, Multiplexing | IEEE **802.2** |
| **MAC (Media Access Control)** — নিচের অংশ | MAC address, Medium access (CSMA/CD), Framing | IEEE **802.3** (Ethernet), **802.11** (Wi-Fi) |

| বিষয় | তথ্য |
|---|---|
| PDU | **Frame** |
| Address | **MAC / Physical address** (48-bit, যেমন `00:1A:2B:3C:4D:5E`) |
| Devices | **Switch, Bridge**, NIC (L1+L2) |
| Protocols | Ethernet, PPP, HDLC, Frame Relay, ATM (L2), 802.11 MAC, (ARP — নিচে Trap দেখো) |

---

### 🔹 Layer 3: Network Layer

**English:** Responsible for source-to-destination (host-to-host) delivery of packets, possibly across multiple networks.
**বাংলা:** ভিন্ন ভিন্ন Network পেরিয়ে উৎস থেকে গন্তব্যে Packet পৌঁছানো এবং সবচেয়ে ভালো পথ খুঁজে বের করা।

**প্রধান কাজ:**
- **Logical addressing** — **IP address** (IPv4: 32-bit, IPv6: 128-bit)
- **Routing** — Best path নির্বাচন
- **Fragmentation & Reassembly** — বড় Packet ছোট করা (MTU অনুযায়ী)
- **Congestion control** (আংশিক)

| বিষয় | তথ্য |
|---|---|
| PDU | **Packet** (IP-তে Datagram বলা হয়) |
| Address | **IP / Logical address** |
| Devices | **Router**, Layer-3 Switch |
| Protocols | **IP (IPv4/IPv6), ICMP, IGMP, IPsec**, Routing: OSPF, RIP, BGP (বই ভেদে) |

> 💡 `ping` ও `traceroute` → **ICMP** → **Network layer**।

---

### 🔹 Layer 4: Transport Layer

**English:** Provides process-to-process (end-to-end) delivery of the entire message.
**বাংলা:** উৎস Computer-এর নির্দিষ্ট Program (Process) থেকে গন্তব্যের নির্দিষ্ট Program-এ পুরো Message নির্ভরযোগ্যভাবে পৌঁছায়।

**প্রধান কাজ:**
- **Service-point (Port) addressing** — **Port number** (16-bit, 0–65535)
- **Segmentation & Reassembly** — Sequence number সহ
- **Connection control** — Connection-oriented (TCP) / Connectionless (UDP)
- **End-to-end Flow control** (TCP Sliding window)
- **End-to-end Error control**
- **Multiplexing / Demultiplexing**

| বিষয় | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (**3-way handshake**: SYN → SYN-ACK → ACK) | Connectionless |
| Reliability | Reliable (ACK, Retransmission) | Unreliable (Best effort) |
| Order | Ordered delivery | Order নিশ্চিত নয় |
| Speed | তুলনামূলক ধীর | দ্রুত |
| Header | 20–60 bytes | **8 bytes** |
| PDU | **Segment** | **Datagram** |
| ব্যবহার | HTTP, FTP, SMTP, SSH | DNS (query), DHCP, VoIP, Video streaming, Online game, SNMP, TFTP |

| বিষয় | তথ্য |
|---|---|
| PDU | **Segment** (TCP) / Datagram (UDP) |
| Address | **Port number** |
| Devices | (Firewall — L3/L4 filtering), Load balancer (L4) |
| Protocols | **TCP, UDP**, SCTP |

---

### 🔹 Layer 5: Session Layer

**English:** Establishes, maintains, synchronizes, and terminates dialogues (sessions) between applications.
**বাংলা:** দুই Application-এর মধ্যে কথোপকথন (Session) শুরু, চালু রাখা ও শেষ করে।

**প্রধান কাজ:**
- **Dialog control** — Half-duplex না Full-duplex যোগাযোগ, কে কখন পাঠাবে
- **Synchronization** — **Checkpoint (Synchronization point)** যোগ করা; যেমন ১০০০ পাতার File-এ প্রতি ১০০ পাতায় Checkpoint থাকলে ৫২৩ নম্বর পাতায় সমস্যা হলে শুধু ৫০১ থেকে আবার পাঠাতে হয়।
- Session establishment, maintenance, termination

| বিষয় | তথ্য |
|---|---|
| PDU | Data |
| Protocols (উদাহরণ) | **NetBIOS, RPC**, PPTP, SIP (বই ভেদে) |

---

### 🔹 Layer 6: Presentation Layer

**English:** Concerned with the syntax and semantics of information exchanged — translation, encryption, compression.
**বাংলা:** Data-র **রূপ (Format)** নিয়ে কাজ করে — যাতে দুই ভিন্ন System একে অপরের Data বুঝতে পারে। একে **"Translator of the network"** বলা হয়।

**প্রধান কাজ (মনে রাখো: TEC):**
- **T**ranslation — Character code রূপান্তর (ASCII ↔ EBCDIC ↔ Unicode)
- **E**ncryption / Decryption — গোপনীয়তা
- **C**ompression — Data-র আকার কমানো

| বিষয় | তথ্য |
|---|---|
| PDU | Data |
| Formats/Examples | **JPEG, GIF, PNG, MPEG, MP3, ASCII, EBCDIC**, MIME, XDR; SSL/TLS (Encryption অংশ — বই ভেদে) |

---

### 🔹 Layer 7: Application Layer

**English:** Provides network services directly to the user's applications.
**বাংলা:** User-এর ব্যবহৃত Application-কে Network Service দেয়। User সরাসরি এই Layer-এর সাথেই কাজ করে।

**প্রধান কাজ:**
- File transfer, access & management (FTP)
- Mail services (SMTP, POP3, IMAP)
- Directory services (DNS, LDAP)
- Remote login (Telnet, SSH)
- Network management (SNMP)

| বিষয় | তথ্য |
|---|---|
| PDU | **Data / Message** |
| Devices | **Gateway** (Protocol conversion), Proxy server, L7 Firewall/WAF |
| Protocols | **HTTP, HTTPS, FTP, TFTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP, LDAP, NTP** |

> ⚠️ **Trap:** Web Browser (Chrome) নিজে Application layer-এর Protocol **নয়** — এটি User Application, যা **HTTP** Protocol ব্যবহার করে।

---

## 5. Layer-wise Master Table

| # | Layer | PDU | Address / Identifier | Key Function | Device | Protocols |
|---|---|---|---|---|---|---|
| 7 | **Application** | Data | URL / Host name | User services | Gateway, Proxy | HTTP, FTP, SMTP, DNS, SNMP, Telnet |
| 6 | **Presentation** | Data | — | Translation, Encryption, Compression | — | JPEG, MPEG, ASCII, EBCDIC |
| 5 | **Session** | Data | — | Dialog control, Synchronization | — | NetBIOS, RPC |
| 4 | **Transport** | **Segment** | **Port** | Process-to-process delivery | (L4 Firewall) | TCP, UDP |
| 3 | **Network** | **Packet** | **IP address** | Routing, Logical addressing | **Router** | IP, ICMP, IGMP, IPsec |
| 2 | **Data Link** | **Frame** | **MAC address** | Framing, Hop-to-hop delivery | **Switch, Bridge** | Ethernet, PPP, HDLC |
| 1 | **Physical** | **Bit** | — | Bit transmission | **Hub, Repeater** | RS-232, DSL, 10BASE-T |

### 📦 Delivery Type (খুব গুরুত্বপূর্ণ)

| Delivery | Layer |
|---|---|
| **Node-to-node / Hop-to-hop** | **Data Link** |
| **Host-to-host / Source-to-destination** | **Network** |
| **Process-to-process / End-to-end** | **Transport** |

### 🔢 Address Summary

| Address | Layer | Size | উদাহরণ |
|---|---|---|---|
| **Physical (MAC)** | Data Link | 48 bit | `00:1A:2B:3C:4D:5E` |
| **Logical (IP)** | Network | 32 bit (v4) / 128 bit (v6) | `192.168.1.10` |
| **Port** | Transport | 16 bit | `80`, `443` |
| **Specific (URL/Email)** | Application | — | `www.bb.org.bd`, `abc@mail.com` |

---

## 6. Devices & Layers

| Device | OSI Layer | কেন |
|---|---|---|
| **Repeater** | 1 | শুধু Signal পুনরায় শক্তিশালী (Regenerate) করে |
| **Hub** | 1 | Multiport repeater; সব Port-এ Broadcast করে |
| **Modem** | 1 (মূলত) | Digital ↔ Analog Signal রূপান্তর |
| **NIC** | 1 ও 2 | Signal পাঠায় + MAC address বহন করে |
| **Bridge** | 2 | MAC address দেখে দুই LAN Segment যুক্ত করে |
| **Switch** | 2 | MAC address table অনুযায়ী নির্দিষ্ট Port-এ Frame পাঠায় |
| **Router** | 3 | IP address দেখে Routing করে |
| **Layer 3 Switch** | 3 | Switch + Routing ক্ষমতা |
| **Brouter** | 2 ও 3 | Bridge + Router |
| **Firewall** | 3, 4 (NGFW হলে 7 পর্যন্ত) | IP/Port/Application ভিত্তিক Filtering |
| **Gateway** | সাধারণত 7 (সব Layer-এ কাজ করতে পারে) | ভিন্ন Protocol-এর Network যুক্ত করে Protocol conversion |

### ⚔️ Collision & Broadcast Domain

| Device | Collision Domain ভাঙে? | Broadcast Domain ভাঙে? |
|---|---|---|
| Hub / Repeater | ❌ না | ❌ না |
| Switch / Bridge | ✅ হ্যাঁ (প্রতিটি Port আলাদা Collision domain) | ❌ না (VLAN ছাড়া) |
| Router | ✅ হ্যাঁ | ✅ হ্যাঁ (প্রতিটি Interface আলাদা Broadcast domain) |

---

## 7. Protocols & Port Numbers

| Protocol | Full Form | Layer | Transport | Port |
|---|---|---|---|---|
| FTP | File Transfer Protocol | 7 | TCP | **20 (data), 21 (control)** |
| SSH | Secure Shell | 7 | TCP | **22** |
| Telnet | Teletype Network | 7 | TCP | **23** |
| SMTP | Simple Mail Transfer Protocol | 7 | TCP | **25** |
| DNS | Domain Name System | 7 | UDP (মূলত) / TCP | **53** |
| DHCP | Dynamic Host Configuration Protocol | 7 | UDP | **67 (server), 68 (client)** |
| TFTP | Trivial FTP | 7 | UDP | **69** |
| HTTP | HyperText Transfer Protocol | 7 | TCP | **80** |
| POP3 | Post Office Protocol v3 | 7 | TCP | **110** |
| NTP | Network Time Protocol | 7 | UDP | **123** |
| IMAP | Internet Message Access Protocol | 7 | TCP | **143** |
| SNMP | Simple Network Management Protocol | 7 | UDP | **161, 162 (trap)** |
| HTTPS | HTTP Secure | 7 | TCP | **443** |
| RDP | Remote Desktop Protocol | 7 | TCP | **3389** |

> 💡 **Mail:** SMTP = পাঠানো (Push), POP3 / IMAP = গ্রহণ (Pull)। POP3 সাধারণত Server থেকে নামিয়ে নেয়, IMAP Server-এ রেখে Sync করে।

---

## 8. Step-by-Step Example: একটি Web Page খোলা

তুমি Browser-এ `http://example.com` লিখে Enter দিলে:

```
SENDER (তোমার PC)
L7 Application  → Browser একটি HTTP GET request তৈরি করল
L6 Presentation → Text encoding (UTF-8); HTTPS হলে TLS encryption
L5 Session      → Server-এর সাথে Session চালু/রক্ষণাবেক্ষণ
L4 Transport    → TCP header যোগ: Src port 50000 (random), Dst port 80  → Segment
L3 Network      → IP header যোগ: Src IP 192.168.1.10, Dst IP 93.x.x.x   → Packet
L2 Data Link    → Ethernet header (Src MAC = PC, Dst MAC = Default gateway router)
                  + FCS trailer                                            → Frame
L1 Physical     → Frame → Bits → Cable / Wi-Fi signal
```

পথে:
- **Switch** শুধু Frame-এর **MAC** দেখে পরের Port-এ পাঠায় (L2)।
- **Router** Frame খুলে **IP** দেখে পরবর্তী পথ ঠিক করে, তারপর **নতুন L2 Header** লাগিয়ে পাঠায় (L3)।
  👉 তাই প্রতি Hop-এ **MAC address বদলায়, কিন্তু Source/Destination IP একই থাকে** (NAT না থাকলে)।

```
RECEIVER (Server)
L1 → Bits গ্রহণ  → L2 → FCS যাচাই, MAC header খোলা
→ L3 → IP header খোলা → L4 → Port 80 দেখে Web server process-এ পাঠানো
→ L5/L6 → Session/Decryption → L7 → Web server HTTP request বুঝে Response দিল
```

---

## 9. OSI vs TCP/IP Model

### Layer Mapping

```
        OSI (7)                     TCP/IP (4)
 ┌──────────────────┐        ┌──────────────────────┐
 │ 7 Application    │        │                      │
 │ 6 Presentation   │  ───►  │   Application        │
 │ 5 Session        │        │                      │
 ├──────────────────┤        ├──────────────────────┤
 │ 4 Transport      │  ───►  │   Transport          │
 ├──────────────────┤        ├──────────────────────┤
 │ 3 Network        │  ───►  │   Internet           │
 ├──────────────────┤        ├──────────────────────┤
 │ 2 Data Link      │  ───►  │   Network Access     │
 │ 1 Physical       │        │   (Link / Host-to-   │
 └──────────────────┘        │    Network)          │
                             └──────────────────────┘
```
> ℹ️ Forouzan-এর বইয়ে TCP/IP-কে **5 layer** (Physical, Data Link, Network, Transport, Application) হিসেবে দেখানো হয়। Exam-এ "TCP/IP-এর Layer কয়টি?" — প্রচলিত উত্তর **4**, তবে অপশনে 4 না থাকলে 5।

### Comparison Table

| বিষয় | OSI Model | TCP/IP Model |
|---|---|---|
| Developed by | **ISO** | **US DoD (ARPANET project)** |
| Layer সংখ্যা | **7** | **4** (কিছু বইয়ে 5) |
| প্রকৃতি | Theoretical / Reference model | Practical / Implemented (Internet এর ভিত্তি) |
| ক্রম | Model আগে, Protocol পরে | Protocol আগে, Model পরে |
| Service, Interface, Protocol | স্পষ্টভাবে আলাদা | স্পষ্ট পার্থক্য নেই |
| Session ও Presentation | আলাদা Layer | Application layer-এ অন্তর্ভুক্ত |
| Network layer | Connection-oriented ও Connectionless **দুটোই** | শুধু **Connectionless** (IP) |
| Transport layer | শুধু **Connection-oriented** | **দুটোই** (TCP ও UDP) |
| Protocol independence | Protocol-independent | নির্দিষ্ট Protocol (TCP, IP) ভিত্তিক |
| বাস্তব ব্যবহার | মূলত শেখা ও Troubleshooting-এ | Internet-এ বাস্তবে ব্যবহৃত |

---

## 10. Advantages & Disadvantages

### ✅ Advantages
- **Standardization & Interoperability** — ভিন্ন Vendor-এর Device একসাথে কাজ করে।
- **Modularity** — এক Layer বদলালে অন্য Layer প্রভাবিত হয় না।
- **Easy troubleshooting** — সমস্যা কোন Layer-এ তা আলাদাভাবে খোঁজা যায়।
- **শিক্ষা ও ডিজাইনে সহজ** — Network কাজ বোঝার পরিষ্কার কাঠামো।
- Service, Interface, Protocol-এর স্পষ্ট বিভাজন।

### ❌ Disadvantages
- বাস্তবে সম্পূর্ণরূপে Implement হয়নি (Internet TCP/IP ব্যবহার করে)।
- Session ও Presentation layer-এর কাজ খুব কম, অনেক কাজ দুই Layer-এ পুনরাবৃত্ত (যেমন Error control Data Link ও Transport দুটোতেই)।
- Model জটিল; TCP/IP ইতিমধ্যে জনপ্রিয় হওয়ায় OSI Protocol suite বাজারে টেকেনি।

---

## 11. Troubleshooting-এ OSI-এর ব্যবহার

Network Engineer সাধারণত **Bottom-up** (Layer 1 থেকে) সমস্যা খোঁজেন:

| Layer | লক্ষণ | যাচাই |
|---|---|---|
| L1 | Link light বন্ধ, Cable কাটা | Cable, Port, LED চেক |
| L2 | একই LAN-এ যোগাযোগ নেই, MAC conflict | `arp -a`, Switch MAC table, VLAN |
| L3 | অন্য Network-এ যাওয়া যায় না | `ping`, `tracert/traceroute`, IP/Gateway/Route |
| L4 | নির্দিষ্ট Service কাজ করে না | Port blocked? `telnet host port`, `netstat`, Firewall |
| L7 | Website খোলে না কিন্তু IP-তে ping যায় | DNS (`nslookup`), Application/Server config |

---

## 12. Common Confusions & Exam Traps

| ❌ ভুল ধারণা | ✅ সঠিক তথ্য |
|---|---|
| OSI Model তৈরি করেছে IEEE / ANSI | **ISO** |
| OSI একটি Protocol | এটি **Reference model**; Protocol নয় |
| Router Layer 2 device | Router = **Layer 3**; Switch = **Layer 2**; Hub = **Layer 1** |
| Switch Broadcast domain ভাঙে | Switch শুধু **Collision domain** ভাঙে; Broadcast ভাঙে **Router** (বা VLAN) |
| Encryption হয় Application layer-এ | OSI অনুযায়ী Encryption, Compression, Translation → **Presentation** |
| Session layer Routing করে | Routing → **Network**; Session → Dialog control, Synchronization |
| End-to-end delivery Network layer-এর কাজ | Process-to-process / end-to-end → **Transport**; Host-to-host → **Network** |
| Error control শুধু Transport layer-এ | **Data Link (hop-by-hop)** ও **Transport (end-to-end)** দুটোতেই |
| Trailer প্রতিটি Layer যোগ করে | Trailer যোগ করে মূলত **Data Link** layer (FCS/CRC) |
| MAC address Network layer-এ | MAC → **Data Link**; IP → **Network** |
| Router পেরোলে IP address বদলায় | সাধারণত **MAC বদলায়**, IP অপরিবর্তিত থাকে (NAT না থাকলে) |
| Transport layer-এর PDU = Packet | Transport → **Segment**; Network → **Packet**; Data Link → **Frame** |
| ARP নিশ্চিতভাবে Layer 3 | ARP L3 (IP) ও L2 (MAC)-এর মাঝে কাজ করে; বই ভেদে **L2 বা L3**। Forouzan একে **Network layer**-এ রাখে। অপশন অনুযায়ী সতর্কভাবে উত্তর দাও। |
| ICMP Transport layer-এ | ICMP → **Network layer** (IP-এর ভেতরে বাহিত হয়) |
| DNS শুধু TCP ব্যবহার করে | সাধারণ Query → **UDP 53**; Zone transfer / বড় Response → TCP 53 |
| LLC নিচের Sublayer | **LLC = ওপরের**, **MAC = নিচের** Sublayer |
| TCP/IP-এ Network layer Connection-oriented | TCP/IP-এর Internet layer শুধু **Connectionless** |
| Dialog control → Transport | Dialog control → **Session** |

---

## 13. Important MCQs

**প্রশ্ন ১.** OSI Model-এ মোট কয়টি Layer আছে?
- ক) 4
- খ) 5
- গ) 7
- ঘ) 8

✅ **উত্তর: গ) 7**
📝 Physical থেকে Application পর্যন্ত ৭টি Layer।

---

**প্রশ্ন ২.** OSI Model কোন সংস্থা তৈরি করেছে?
- ক) IEEE
- খ) ISO
- গ) ANSI
- ঘ) IETF

✅ **উত্তর: খ) ISO**
📝 International Organization for Standardization; IETF TCP/IP-সম্পর্কিত Standard (RFC) দেখে।

---

**প্রশ্ন ৩.** কোন Layer-কে "Translator of the network" বলা হয়?
- ক) Application
- খ) Session
- গ) Presentation
- ঘ) Transport

✅ **উত্তর: গ) Presentation**
📝 Data format translation (ASCII ↔ EBCDIC), Encryption ও Compression এই Layer-এর কাজ।

---

**প্রশ্ন ৪.** Router OSI Model-এর কোন Layer-এ কাজ করে?
- ক) Physical
- খ) Data Link
- গ) Network
- ঘ) Transport

✅ **উত্তর: গ) Network**
📝 Router IP address দেখে Routing সিদ্ধান্ত নেয়।

---

**প্রশ্ন ৫.** Data Link layer-এর PDU-কে কী বলা হয়?
- ক) Bit
- খ) Frame
- গ) Packet
- ঘ) Segment

✅ **উত্তর: খ) Frame**
📝 Bit → Physical, Packet → Network, Segment → Transport।

---

**প্রশ্ন ৬.** Process-to-process delivery কোন Layer নিশ্চিত করে?
- ক) Network
- খ) Data Link
- গ) Transport
- ঘ) Session

✅ **উত্তর: গ) Transport**
📝 Port number দিয়ে নির্দিষ্ট Process শনাক্ত করে। Host-to-host → Network, Hop-to-hop → Data Link।

---

**প্রশ্ন ৭.** MAC address কত Bit-এর?
- ক) 32
- খ) 48
- গ) 64
- ঘ) 128

✅ **উত্তর: খ) 48**
📝 MAC = 48 bit (6 byte); IPv4 = 32 bit; IPv6 = 128 bit।

---

**প্রশ্ন ৮.** Data Link layer-এর দুটি Sublayer কোনগুলো?
- ক) LLC ও MAC
- খ) TCP ও UDP
- গ) IP ও ICMP
- ঘ) PHY ও PMD

✅ **উত্তর: ক) LLC ও MAC**
📝 LLC (IEEE 802.2) ওপরে, MAC নিচে।

---

**প্রশ্ন ৯.** Dialog control ও Synchronization (Checkpoint) কোন Layer-এর কাজ?
- ক) Transport
- খ) Session
- গ) Presentation
- ঘ) Application

✅ **উত্তর: খ) Session**
📝 Session layer Checkpoint বসিয়ে ব্যর্থতার পর শেষ Checkpoint থেকে পুনরায় শুরু করতে দেয়।

---

**প্রশ্ন ১০.** নিচের কোন Device Broadcast domain আলাদা করে?
- ক) Hub
- খ) Repeater
- গ) Switch
- ঘ) Router

✅ **উত্তর: ঘ) Router**
📝 Switch শুধু Collision domain আলাদা করে (VLAN ছাড়া Broadcast নয়)।

---

**প্রশ্ন ১১.** কোন Layer Header-এর পাশাপাশি Trailer যোগ করে?
- ক) Network
- খ) Transport
- গ) Data Link
- ঘ) Physical

✅ **উত্তর: গ) Data Link**
📝 Trailer-এ FCS (Frame Check Sequence), সাধারণত CRC থাকে।

---

**প্রশ্ন ১২.** `ping` command কোন Protocol ব্যবহার করে এবং এটি কোন Layer-এর?
- ক) TCP, Transport
- খ) UDP, Transport
- গ) ICMP, Network
- ঘ) ARP, Data Link

✅ **উত্তর: গ) ICMP, Network**
📝 ping ICMP Echo Request/Reply ব্যবহার করে; এতে কোনো Port নেই।

---

**প্রশ্ন ১৩.** OSI Model-এ ওপর থেকে নিচে (Top-down) চতুর্থ Layer কোনটি?
- ক) Network
- খ) Session
- গ) Transport
- ঘ) Data Link

✅ **উত্তর: গ) Transport**
📝 7-Application, 6-Presentation, 5-Session, **4-Transport** — Transport মাঝখানে, তাই ওপর বা নিচ যেদিক থেকেই গোনো, চতুর্থ।

---

**প্রশ্ন ১৪.** Encryption ও Compression OSI Model-এর কোন Layer-এ হয়?
- ক) Application
- খ) Presentation
- গ) Session
- ঘ) Network

✅ **উত্তর: খ) Presentation**

---

**প্রশ্ন ১৫.** একটি Packet একাধিক Router পেরিয়ে যাওয়ার সময় কোনটি সাধারণত প্রতি Hop-এ পরিবর্তিত হয়?
- ক) Source IP address
- খ) Destination IP address
- গ) Source ও Destination MAC address
- ঘ) Destination port

✅ **উত্তর: গ) Source ও Destination MAC address**
📝 প্রতিটি Router নতুন Frame তৈরি করে নিজের ও পরবর্তী Hop-এর MAC বসায়; IP একই থাকে (NAT না থাকলে)।

---

**প্রশ্ন ১৬.** OSI-এর তুলনায় TCP/IP Model সম্পর্কে কোন উক্তিটি সঠিক?
- ক) TCP/IP-এর Network layer Connection-oriented ও Connectionless দুটোই সমর্থন করে
- খ) TCP/IP-এ Session ও Presentation layer আলাদা
- গ) TCP/IP-এর Transport layer Connection-oriented ও Connectionless দুটোই সমর্থন করে
- ঘ) TCP/IP Model ISO তৈরি করেছে

✅ **উত্তর: গ)**
📝 TCP (Connection-oriented) ও UDP (Connectionless) — দুটোই Transport layer-এ। OSI-তে উল্টো: Network layer-এ দুটো, Transport-এ শুধু Connection-oriented।

---

**প্রশ্ন ১৭.** Switch OSI Model-এর কোন Layer-এর Device এবং কোন Address ব্যবহার করে?
- ক) Layer 1, IP
- খ) Layer 2, MAC
- গ) Layer 3, IP
- ঘ) Layer 2, Port number

✅ **উত্তর: খ) Layer 2, MAC**

---

**প্রশ্ন ১৮.** SMTP কোন Port ব্যবহার করে?
- ক) 21
- খ) 23
- গ) 25
- ঘ) 110

✅ **উত্তর: গ) 25**
📝 21 → FTP control, 23 → Telnet, 110 → POP3।

---

**প্রশ্ন ১৯.** Bit synchronization ও Transmission mode (Simplex/Half/Full-duplex) নির্ধারণ কোন Layer-এর দায়িত্ব?
- ক) Physical
- খ) Data Link
- গ) Session
- ঘ) Transport

✅ **উত্তর: ক) Physical**
📝 ⚠️ Session layer-এর "Dialog control"-ও Half/Full-duplex নিয়ে কাজ করে, তবে সেটি Application-স্তরের কথোপকথন; **Physical transmission mode ও Bit synchronization → Physical layer।**

---

**প্রশ্ন ২০.** Hub সম্পর্কে কোনটি সঠিক?
- ক) Layer 2 device, MAC address দেখে
- খ) Layer 1 device, সব Port-এ Data broadcast করে
- গ) Layer 3 device, Routing করে
- ঘ) প্রতিটি Port আলাদা Collision domain

✅ **উত্তর: খ)**
📝 Hub হলো Multiport repeater; পুরো Hub একটি মাত্র Collision domain।

---

**প্রশ্ন ২১.** Encapsulation-এর সঠিক ক্রম (Sender-এ) কোনটি?
- ক) Data → Packet → Segment → Frame → Bits
- খ) Data → Segment → Packet → Frame → Bits
- গ) Data → Frame → Packet → Segment → Bits
- ঘ) Bits → Frame → Packet → Segment → Data

✅ **উত্তর: খ) Data → Segment → Packet → Frame → Bits**
📝 (ঘ) হলো Receiver-এর Decapsulation ক্রম।

---

**প্রশ্ন ২২.** নিচের কোনটি Application layer Protocol **নয়**?
- ক) HTTP
- খ) DNS
- গ) UDP
- ঘ) SNMP

✅ **উত্তর: গ) UDP**
📝 UDP একটি Transport layer Protocol।

---

## 14. Quick Revision

### ⚡ One-Line Facts
- **OSI** = Open Systems Interconnection, **ISO** কর্তৃক, **১৯৮৪**, **৭ Layer**, Reference model।
- Mnemonic (7→1): **All People Seem To Need Data Processing**।
- **L1 Physical** → Bits, Hub/Repeater, Encoding, Topology, Transmission mode।
- **L2 Data Link** → Frame, **MAC** (48-bit), Switch/Bridge, Framing, CRC, **Hop-to-hop**; Sublayer **LLC + MAC**।
- **L3 Network** → Packet, **IP**, Router, Routing, **Host-to-host**; IP, ICMP, IGMP।
- **L4 Transport** → Segment, **Port** (16-bit), **Process-to-process / End-to-end**; TCP, UDP।
- **L5 Session** → Dialog control, **Synchronization (Checkpoint)**; NetBIOS, RPC।
- **L6 Presentation** → **Translation, Encryption, Compression**; JPEG, MPEG, ASCII।
- **L7 Application** → User service; HTTP, FTP, SMTP, DNS, Telnet, SSH, SNMP; Gateway।
- **Trailer** যোগ করে শুধু **Data Link**।
- **Router → Broadcast domain ভাঙে**, **Switch → Collision domain ভাঙে**, **Hub → কিছুই ভাঙে না**।
- **TCP/IP** = DoD, 4 layer (Application, Transport, Internet, Network Access)।
- OSI: Network layer = CO + CL, Transport = শুধু CO; TCP/IP: Internet = শুধু CL, Transport = CO + CL।
- প্রতি Hop-এ **MAC বদলায়, IP বদলায় না** (NAT ছাড়া)।

### 📋 Ultra-Short Table

| Layer | PDU | Address | Device | Keyword |
|---|---|---|---|---|
| 7 Application | Data | URL | Gateway | User service |
| 6 Presentation | Data | — | — | Translate / Encrypt / Compress |
| 5 Session | Data | — | — | Dialog, Checkpoint |
| 4 Transport | Segment | Port | — | End-to-end |
| 3 Network | Packet | IP | Router | Routing |
| 2 Data Link | Frame | MAC | Switch, Bridge | Hop-to-hop, CRC |
| 1 Physical | Bit | — | Hub, Repeater | Signal |

### 🔌 Must-Know Ports
```
20/21 FTP │ 22 SSH │ 23 Telnet │ 25 SMTP │ 53 DNS │ 67/68 DHCP │ 69 TFTP
80 HTTP   │ 110 POP3 │ 123 NTP │ 143 IMAP │ 161/162 SNMP │ 443 HTTPS │ 3389 RDP
```

---

> 📚 **Reference:** ISO/IEC 7498-1 (OSI Basic Reference Model); Behrouz A. Forouzan — *Data Communications and Networking*; Andrew S. Tanenbaum — *Computer Networks*; IANA Service Name and Port Number Registry।

*✍️ Exam tip: যেসব প্রশ্নে বই ভেদে উত্তর ভিন্ন (ARP, SSL/TLS, Gateway, RIP-এর Layer), সেখানে অপশনগুলো দেখে সবচেয়ে প্রচলিত (Forouzan-ভিত্তিক) উত্তর দাও; নিশ্চিত না হলে Negative marking এড়াতে Skip করাই নিরাপদ।*
