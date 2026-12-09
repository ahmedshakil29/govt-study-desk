# ch05-DataCom & Net.- Part 2

# 📘 Data Communication and Networking — Part 2

### Network Design & Data Link Layer (Subtopic 6–8)

**Bangladesh Bank Assistant Director (ICT) | Preliminary MCQ Focus**

> **এই Part-এ যা আছে:** Section 6 (Topology, Network Types, Devices) → Section 7 (OSI vs TCP/IP) → Section 8 (Data Link Layer) → Exam Traps → Quick Revision → **20টি MCQ**
>
> **Source:** নিজের জ্ঞান। মতভেদের জায়গায় ⚠️ দেওয়া হয়েছে।
>
> ⚠️ **Negative marking: প্রতি ভুলে −0.25।** নিশ্চিত না হলে elimination করে এগোন।

---

# Section 6: Network Topologies, Network Types & Devices

## 6.1 Network Topology — Introduction

> **Topology:** Network-এর device (node) ও link-গুলো কীভাবে সাজানো থাকে তার নকশা।

- **Physical topology** — তার/device-এর বাস্তব বিন্যাস।
- **Logical topology** — data কীভাবে প্রবাহিত হয় তার নকশা।

> 🚨 **Trap:** পুরোনো **Hub-ভিত্তিক Ethernet = Physical Star, কিন্তু Logical Bus** (hub সব port-এ data ছড়িয়ে দেয়)। **Token Ring = Physical Star (MAU), Logical Ring**।

## 6.2 Topology-র প্রকারভেদ

```
BUS                STAR              RING             MESH (4 node)
─┬──┬──┬──┬─       ●   ●             ●───●            ●───●
 A  B  C  D         \ /              │   │            │╲ ╱│
                     ◉  (hub/switch) ●───●            │ ╳ │
                    / \                               │╱ ╲│
                   ●   ●                              ●───●
```

| Topology   | বর্ণনা                                                                 | সুবিধা                                                                      | অসুবিধা                                                                                             |
| ---------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Bus**    | একটি **backbone cable**-এ সব node সংযুক্ত; দুই প্রান্তে **terminator** | সস্তা, কম তার                                                               | Backbone কাটলে পুরো network বন্ধ; collision বেশি; troubleshooting কঠিন; node বাড়লে performance কমে |
| **Star**   | সব node **central hub/switch**-এ সংযুক্ত                               | যোগ/বাদ সহজ; একটি link নষ্ট হলে শুধু সেই node প্রভাবিত; troubleshooting সহজ | **Central device = Single Point of Failure**; বেশি cable                                            |
| **Ring**   | প্রতিটি node ঠিক **দুটি** প্রতিবেশীর সাথে যুক্ত; বদ্ধ বৃত্ত            | সমান access (token); collision নেই                                          | একটি node/link নষ্ট হলে পুরো ring ব্যাহত (**dual ring** হলে সহনীয়, যেমন FDDI)                      |
| **Mesh**   | প্রতিটি node অন্য **প্রতিটির** সাথে যুক্ত                              | **সর্বোচ্চ নির্ভরযোগ্যতা**, redundancy, privacy                             | **অত্যন্ত ব্যয়বহুল**, জটিল                                                                         |
| **Tree**   | **Star-এর Star** (hierarchical)                                        | Scalable, সহজে ভাগ করা যায়                                                 | Root/backbone নষ্ট হলে পুরো শাখা বন্ধ                                                               |
| **Hybrid** | একাধিক topology-র সমন্বয়                                              | নমনীয়                                                                      | নকশা ও পরিচালনা জটিল                                                                                |

### 🔢 Mesh Topology-র সূত্র

```
n টি device-এর Full Mesh-এ:
  মোট Physical Link  = n(n − 1) / 2
  প্রতি device-এ Port = n − 1
  (Duplex ধরলে link সংখ্যা এটিই; Simplex হলে n(n−1))
```

**উদাহরণ:** 5 device ⇒ Link = 5×4/2 = **10**, প্রতি device-এ port = **4**।
**উদাহরণ:** 6 device ⇒ Link = 6×5/2 = **15**।

> 🚨 **Trap:** **n(n−1)** (সংখ্যা দ্বিগুণ) পাওয়া যায় যদি প্রতিটি link-কে **দুই দিক আলাদা** গণনা করা হয় (simplex)। Duplex link-এ উত্তর **n(n−1)/2**।

## 6.3 Network Types (Coverage অনুযায়ী)

| Type     | সম্পূর্ণ নাম              | পরিধি (প্রায়)                          | বৈশিষ্ট্য                                           | উদাহরণ                                     |
| -------- | ------------------------- | --------------------------------------- | --------------------------------------------------- | ------------------------------------------ |
| **PAN**  | Personal Area Network     | **~1–10 m**                             | ব্যক্তিগত device                                    | Bluetooth headset, Smartphone ↔ Smartwatch |
| **LAN**  | Local Area Network        | **ঘর/ভবন/ক্যাম্পাস (কয়েক km পর্যন্ত)** | উচ্চ গতি, ব্যক্তিগত মালিকানা, কম খরচ                | অফিস/ল্যাব network, Ethernet/Wi-Fi         |
| **CAN**  | Campus Area Network       | কয়েকটি ভবনের LAN-এর সমষ্টি             | বিশ্ববিদ্যালয়/সংস্থা                               | University campus                          |
| **MAN**  | Metropolitan Area Network | **একটি শহর (~5–50 km)**                 | LAN ও WAN-এর মাঝামাঝি                               | Cable TV network, city-wide ISP            |
| **WAN**  | Wide Area Network         | **দেশ/মহাদেশ/বিশ্ব**                    | ধীরতর, খরচ বেশি, leased line/public carrier ব্যবহার | **Internet**, ব্যাংকের শাখা-নেটওয়ার্ক     |
| **SAN**  | Storage Area Network      | Data centre                             | Storage device-এর উচ্চ গতির নেটওয়ার্ক              | **Fibre Channel**                          |
| **WLAN** | Wireless LAN              | LAN-এর সমান                             | Wi-Fi (IEEE 802.11)                                 | Wi-Fi hotspot                              |

- **MAN standard:** IEEE **802.6 (DQDB)** — ⚠️ বর্তমানে বিরল, শুধু তথ্য হিসেবে।
- **Intranet:** সংস্থার **ব্যক্তিগত** network (internet প্রযুক্তি ব্যবহার করে)। **Extranet:** intranet-এর কিছু অংশ **বাইরের অনুমোদিত** পক্ষের (client/supplier) জন্য উন্মুক্ত। **Internet:** বিশ্বব্যাপী পরস্পর-সংযুক্ত network-সমষ্টি (network of networks)।
- **Peer-to-Peer (P2P):** সব node সমান, কোনো dedicated server নেই (ছোট network)। **Client-Server:** server সেবা দেয়, client অনুরোধ করে (কেন্দ্রীয় নিয়ন্ত্রণ, নিরাপত্তা সহজ)।
- **VPN:** public network-এর উপর **encrypted tunnel** দিয়ে private network-এর মতো সংযোগ।

> 🇧🇩 **প্রেক্ষাপট (সাধারণ কাঠামো):** ব্যাংকের শাখার ভেতরের network = **LAN**; শাখাগুলো থেকে head office/data centre পর্যন্ত সংযোগ = **WAN** (leased line/MPLS/VPN-ভিত্তিক হতে পারে)। RTGS/BEFTN/NPSB-এর মতো ব্যবস্থায় নির্ভরযোগ্যতার জন্য WAN link-এ **redundancy** রাখা হয়। (নির্দিষ্ট বাস্তবায়ন-তথ্য নিশ্চিত নই।)

## 6.4 Network Devices

| Device                | OSI Layer                | কাজ                                                                         | মূল বৈশিষ্ট্য                                                                                                |
| --------------------- | ------------------------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Repeater**          | **L1 Physical**          | Signal **regenerate** করে দূরত্ব বাড়ায়                                    | MAC/IP বোঝে না; দুই port                                                                                     |
| **Hub**               | **L1 Physical**          | **Multiport repeater**; আসা signal **সব port-এ** পাঠায়                     | সব port মিলে **1 collision domain** ও **1 broadcast domain**; half-duplex; নিরাপত্তা দুর্বল                  |
| **Bridge**            | **L2 Data Link**         | LAN segment সংযুক্ত করে; **MAC table** দিয়ে filter/forward                 | সাধারণত **2 port**; software-ভিত্তিক; collision domain ভাগ করে                                               |
| **Switch**            | **L2 Data Link**         | **Multiport bridge**; MAC table দেখে **শুধু নির্দিষ্ট port-এ** frame পাঠায় | Hardware (ASIC), **প্রতি port = আলাদা collision domain**; full-duplex; **একই broadcast domain** (VLAN ছাড়া) |
| **Router**            | **L3 Network**           | বিভিন্ন network সংযুক্ত করে; **IP address দেখে routing**                    | **প্রতি interface = আলাদা collision ও broadcast domain**; routing table; NAT/ACL করতে পারে                   |
| **Layer 3 Switch**    | L2 + L3                  | Switch-এর গতিতে routing (inter-VLAN)                                        | Hardware routing                                                                                             |
| **Gateway**           | **L4–L7 (যেকোনো layer)** | **ভিন্ন protocol/architecture**-এর network সংযুক্ত ও protocol convert করে   | ⚠️ "Default gateway" বলতে সাধারণত **router interface**-কে বোঝায়                                             |
| **Modem**             | **L1 Physical**          | Digital ↔ Analog (**Modulator-Demodulator**)                                | DSL/Cable modem                                                                                              |
| **Access Point (AP)** | L2                       | Wireless client-কে wired network-এ সংযুক্ত করে                              | 802.11 ↔ 802.3 bridge                                                                                        |
| **NIC**               | L1/L2                    | Device-কে network-এ সংযুক্ত করে; **MAC address** বহন করে                    | —                                                                                                            |
| **Firewall**          | L3–L7                    | Traffic filter (নিরাপত্তা)                                                  | Packet filter, stateful, application                                                                         |

### Switch কীভাবে কাজ করে (🔥 MCQ-তে আসে)

| ধাপ            | কাজ                                                                                                       |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| **Learning**   | আসা frame-এর **Source MAC** ও আসা port **MAC table**-এ লেখে                                               |
| **Forwarding** | **Destination MAC** table-এ থাকলে **শুধু সেই port**-এ পাঠায়                                              |
| **Flooding**   | Destination **অজানা (unknown unicast)** বা **broadcast/multicast** হলে **আসা port বাদে সব port**-এ পাঠায় |
| **Filtering**  | Source ও destination একই port-এ থাকলে frame **বাদ** দেয়                                                  |
| **Aging**      | নির্দিষ্ট সময় নিষ্ক্রিয় entry মুছে ফেলে (সাধারণত ~300 s)                                                |

**Switching method:**

| Method                | কখন forward করে                           | বৈশিষ্ট্য                                         |
| --------------------- | ----------------------------------------- | ------------------------------------------------- |
| **Store-and-Forward** | **পুরো frame** পাওয়ার পর (FCS যাচাই করে) | Error ফিল্টার করে; **latency বেশি**               |
| **Cut-Through**       | **Destination MAC (প্রথম ~6 byte)** পড়েই | **সবচেয়ে দ্রুত**; error frame-ও এগিয়ে যেতে পারে |
| **Fragment-Free**     | প্রথম **64 byte** পড়ার পর                | Collision fragment ফিল্টার করে; মাঝামাঝি          |

### Collision Domain vs Broadcast Domain

| বিষয়      | **Collision Domain**                          | **Broadcast Domain**                       |
| ---------- | --------------------------------------------- | ------------------------------------------ |
| সংজ্ঞা     | যে অংশে একসাথে পাঠালে **collision** ঘটতে পারে | যে অংশে একটি **broadcast** frame সবাই পায় |
| **Hub**    | সব port মিলে **1**                            | **1**                                      |
| **Switch** | **প্রতি port = 1**                            | **1** (VLAN না থাকলে)                      |
| **Router** | **প্রতি interface = 1**                       | **প্রতি interface = 1**                    |
| ভাঙে       | Switch, Bridge, Router                        | **Router** (ও VLAN)                        |

```
উদাহরণ: 8-port switch-এ 8টি PC (VLAN নেই)
  Collision domain = 8,  Broadcast domain = 1

উদাহরণ: 1 router-এর 3টি interface-এ 3টি আলাদা LAN
  Broadcast domain = 3
```

> 🚨 **Traps:**
>
> - **Hub = Layer 1** (Layer 2 নয়!)।
> - **Switch broadcast domain ভাঙে না** (VLAN ছাড়া); **Router ভাঙে**।
> - **Bridge ও Switch Layer 2**; **Router Layer 3**।
> - Router-এর প্রতি interface-এ **আলাদা IP network** থাকে।

---

# Section 7: OSI Model vs TCP/IP Model

## 7.1 OSI Model — 7 Layers

> **OSI (Open Systems Interconnection):** **ISO** কর্তৃক প্রস্তাবিত (1984) একটি **তাত্ত্বিক reference model**। Network communication-কে 7 স্তরে ভাগ করে।

| #     | Layer            | PDU                                    | মূল কাজ                                                                                              | Protocol/উদাহরণ                 | Device/Address                           |
| ----- | ---------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------- | ---------------------------------------- |
| **7** | **Application**  | Data                                   | User-কে network service দেয় (সরাসরি application নয়, **interface**)                                 | HTTP, FTP, SMTP, DNS, Telnet    | —                                        |
| **6** | **Presentation** | Data                                   | **Translation, Encryption/Decryption, Compression**, data format                                     | JPEG, MPEG, ASCII, SSL/TLS (⚠️) | —                                        |
| **5** | **Session**      | Data                                   | **Session খোলা/চালানো/বন্ধ (dialog control)**, **synchronization (checkpoint)**                      | NetBIOS, RPC, PPTP              | —                                        |
| **4** | **Transport**    | **Segment** (TCP) / **Datagram** (UDP) | **End-to-end** (process-to-process) delivery; **segmentation, flow, error control, port addressing** | TCP, UDP                        | **Port number**; Firewall (L4)           |
| **3** | **Network**      | **Packet**                             | **Logical addressing (IP), Routing**, path নির্বাচন                                                  | IP, ICMP, IGMP, OSPF, RIP       | **Router**; **IP address**               |
| **2** | **Data Link**    | **Frame**                              | **Framing, Physical (MAC) addressing, node-to-node delivery, flow/error control, access control**    | Ethernet, PPP, HDLC, ARP (⚠️)   | **Switch, Bridge, NIC**; **MAC address** |
| **1** | **Physical**     | **Bit**                                | **Raw bit transmission**, voltage, cable, connector, topology, transmission mode                     | RS-232, cable, 802.3 PHY        | **Hub, Repeater, Modem**, cable          |

```mermaid
flowchart TB
    A7["7 Application — Data"] --> A6["6 Presentation — Data"] --> A5["5 Session — Data"] --> A4["4 Transport — Segment/Datagram"] --> A3["3 Network — Packet"] --> A2["2 Data Link — Frame"] --> A1["1 Physical — Bits"]
```

### Mnemonic (মনে রাখার কৌশল)

- **উপর থেকে নিচে (7→1):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
- **নিচ থেকে উপরে (1→7):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

### Layer-ভিত্তিক Addressing

| Layer       | Address                                   |
| ----------- | ----------------------------------------- |
| Application | Application-specific (URL, email address) |
| Transport   | **Port number**                           |
| Network     | **Logical (IP) address**                  |
| Data Link   | **Physical (MAC) address**                |

### 🚨 Layer-wise Exam Traps

- **Encryption/Compression** → **Presentation**; **Routing** → **Network**; **Framing** → **Data Link**; **Dialog control/Checkpoint** → **Session**।
- **Transport = end-to-end (process-to-process)**; **Data Link = hop-to-hop (node-to-node)**; **Network = host-to-host (source-to-destination)**।
- **Flow control ও Error control** — **Data Link** (hop-to-hop) এবং **Transport** (end-to-end), দুই জায়গাতেই।
- **TCP PDU = Segment; UDP PDU = Datagram।**
- ⚠️ **SSL/TLS-এর layer:** বইভেদে Presentation, Session বা "Transport ও Application-এর মাঝামাঝি" ধরা হয়। MCQ-তে **"Encryption" → Presentation** অনুসরণ করুন, অপশনে SSL/TLS-এর layer সরাসরি চাইলে বইয়ের ধরণ দেখে সিদ্ধান্ত নিন।
- ⚠️ **ARP-এর layer:** কিছু বই Layer 2, কিছু Layer 3, কেউ "Layer 2.5"। Exam-এ সাধারণত **Network (L3) / Internet layer** ধরা হয়।

## 7.2 TCP/IP Model

| TCP/IP Layer                                | সম্পর্কিত OSI Layer                                | Protocol                                 |
| ------------------------------------------- | -------------------------------------------------- | ---------------------------------------- |
| **Application**                             | **5, 6, 7** (Session + Presentation + Application) | HTTP, FTP, SMTP, DNS, DHCP, SNMP, Telnet |
| **Transport**                               | **4**                                              | TCP, UDP                                 |
| **Internet** (Network)                      | **3**                                              | IP, ICMP, ARP, IGMP                      |
| **Network Access** (Link / Host-to-Network) | **1, 2** (Data Link + Physical)                    | Ethernet, Wi-Fi, PPP                     |

> ⚠️ **মতভেদ:** কিছু বই (যেমন Forouzan, Tanenbaum-এর সংস্করণভেদে) **5-layer hybrid model** (Physical, Data Link, Network, Transport, Application) ব্যবহার করে। MCQ-তে "TCP/IP কয় layer?" → সাধারণ উত্তর **4**; তবে অপশনে 5 থাকলে এবং 4 না থাকলে প্রসঙ্গ দেখুন।

## 7.3 OSI vs TCP/IP

| বিষয়                   | **OSI**                                            | **TCP/IP**                                                 |
| ----------------------- | -------------------------------------------------- | ---------------------------------------------------------- |
| Layer সংখ্যা            | **7**                                              | **4** (বা 5)                                               |
| উৎপত্তি                 | **ISO** (1984)                                     | **DoD/ARPANET**                                            |
| প্রকৃতি                 | **Theoretical reference model**                    | **Practical, বাস্তবে ব্যবহৃত** (Internet-এর ভিত্তি)        |
| Protocol                | Protocol-**independent** (আগে model, পরে protocol) | Protocol-**specific** (আগে protocol, পরে model)            |
| Session ও Presentation  | **আলাদা layer**                                    | **Application layer-এ অন্তর্ভুক্ত**                        |
| Network layer service   | **Connectionless ও Connection-oriented উভয়**      | শুধু **Connectionless (IP)**                               |
| Transport layer service | শুধু **Connection-oriented**                       | **উভয়** (TCP = connection-oriented, UDP = connectionless) |
| Layering                | কঠোর                                               | তুলনামূলক শিথিল                                            |

> 🚨 **ক্লাসিক Trap:** Connection-oriented/less-এর ক্ষেত্রে দুই model **উল্টো**: OSI Network = উভয় / Transport = শুধু CO; TCP/IP Network = শুধু CL / Transport = উভয়।

## 7.4 Encapsulation ও Decapsulation

```
Sender                                         Receiver
Application  ── Data ───────────────────────▶  Application
Transport    ── [TH | Data] = Segment ──────▶  Transport
Network      ── [NH | Segment] = Packet ────▶  Network
Data Link    ── [DH | Packet | DT] = Frame ─▶  Data Link
Physical     ── 0101011010... (Bits) ───────▶  Physical
```

- **Encapsulation:** উপর থেকে নিচে নামার সময় প্রতিটি layer নিজের **header** যোগ করে।
- **Decapsulation:** receiver-এ নিচ থেকে উপরে উঠার সময় header খুলে ফেলা হয়।
- **Trailer শুধু Data Link layer-এ** থাকে (**FCS**)।
- প্রতিটি layer তার **peer layer**-এর সাথে যোগাযোগ করে (peer-to-peer process)।

---

# Section 8: Data Link Layer

## 8.1 কাজ ও Sublayer

**Data Link Layer-এর কাজ:** Framing • Physical addressing (MAC) • Flow control • Error control (detection) • Access control (shared medium-এ)।

| Sublayer                       | Standard            | কাজ                                                 |
| ------------------------------ | ------------------- | --------------------------------------------------- |
| **LLC** (Logical Link Control) | IEEE **802.2**      | Network layer-এর সাথে interface, flow/error control |
| **MAC** (Media Access Control) | IEEE 802.3, 802.11… | **Medium access** ও **MAC addressing**; framing     |

## 8.2 Framing

> **Framing:** bit stream-কে **frame**-এ ভাগ করে frame-এর শুরু ও শেষ চেনার ব্যবস্থা।

| পদ্ধতি                          | ধারণা                                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------- |
| **Character count**             | Header-এ frame-এর দৈর্ঘ্য লেখা থাকে                                                    |
| **Byte (Character) stuffing**   | Flag byte আসলে আগে **ESC byte** বসানো                                                  |
| **Bit stuffing**                | Flag = **01111110**; data-তে **পরপর পাঁচটি 1** এলে পরে একটি **0** ঢোকানো হয় (HDLC-তে) |
| Physical layer coding violation | অব্যবহৃত signal pattern দিয়ে frame বোঝানো                                             |

**Bit Stuffing উদাহরণ:** Data = **01111110**

```
পরপর পাঁচটি 1 (positions 2–6) এর পর 0 ঢোকাও:
0 11111 [0] 1 0  →  Stuffed = 011111010  (receiver পাঁচটি 1-এর পর আসা 0 সরিয়ে ফেলে)
```

## 8.3 MAC Address

- **48 bit (6 byte)**, hexadecimal, যেমন `00:1A:2B:3C:4D:5E` (বা `00-1A-2B-3C-4D-5E`)।
- প্রথম **24 bit = OUI (Organizationally Unique Identifier)** — **IEEE** বরাদ্দ করে (প্রস্তুতকারক শনাক্ত); শেষ **24 bit = NIC-specific**।
- **Broadcast MAC = FF:FF:FF:FF:FF:FF**।
- প্রথম byte-এর **শেষ bit (I/G bit)**: **0 = Unicast, 1 = Multicast/Group**। পরের bit (U/L): 0 = universally administered (প্রস্তুতকারক-দেওয়া), 1 = locally administered।
- **Burned-in address (BIA)** — NIC-তে স্থায়ীভাবে লেখা, তবে software দিয়ে **spoof** করা সম্ভব।
- মোট সম্ভাব্য address = **2⁴⁸**।

> 🚨 **Trap:** MAC = **48 bit**; IPv4 = **32 bit**; IPv6 = **128 bit**। MAC **Layer 2**; **প্রতি hop-এ MAC বদলায়**, কিন্তু **IP source-to-destination একই থাকে** (NAT ছাড়া)।

## 8.4 Flow Control

> **Flow control:** দ্রুত sender যেন ধীর receiver-কে **প্লাবিত (overwhelm)** না করে।

### Stop-and-Wait

- Sender **একটি frame** পাঠিয়ে **ACK-এর অপেক্ষা** করে। সহজ কিন্তু **অদক্ষ** (বিশেষত দীর্ঘ delay-এ)।

```
a = Tp / Tt        (Tp = propagation time, Tt = transmission time)
Efficiency (η) = Tt / (Tt + 2·Tp) = 1 / (1 + 2a)
```

**উদাহরণ:** Tt = 1 ms, Tp = 1 ms ⇒ a = 1 ⇒ η = 1/(1+2) = **33.3%**।

### Sliding Window

- Sender ACK-এর আগেই **একাধিক frame (window size = N)** পাঠাতে পারে।

```
Efficiency = N / (1 + 2a)     (সর্বোচ্চ 100%)
```

**উদাহরণ:** a = 1, N = 3 ⇒ 3/(1+2) = **100%**।

> **Piggybacking:** ACK আলাদা frame-এ না পাঠিয়ে বিপরীত দিকের data frame-এর সাথে জুড়ে দেওয়া।

## 8.5 ARQ (Automatic Repeat reQuest)

ভুল/হারানো frame **পুনঃ-প্রেরণ** করার কৌশল (timer + ACK/NAK + sequence number)।

| বিষয়            | **Stop-and-Wait ARQ** | **Go-Back-N (GBN)**                    | **Selective Repeat (SR)**         |
| ---------------- | --------------------- | -------------------------------------- | --------------------------------- |
| Sender window    | **1**                 | **2ᵐ − 1**                             | **2^(m−1)**                       |
| Receiver window  | 1                     | **1**                                  | **2^(m−1)**                       |
| ভুল হলে          | ঐ frame পুনরায়       | **ভুল frame থেকে শুরু করে সব** পুনরায় | **শুধু ভুল/হারানো frame** পুনরায় |
| Receiver buffer  | লাগে না               | লাগে না (out-of-order বাতিল)           | **লাগে** (out-of-order সংরক্ষণ)   |
| ACK              | প্রতি frame           | **Cumulative**                         | **Individual**                    |
| জটিলতা/Bandwidth | কম/অপচয়              | মাঝারি                                 | বেশি জটিলতা/কম অপচয়              |

_(m = sequence number-এর bit সংখ্যা; মোট sequence number = 2ᵐ)_

```
উদাহরণ: m = 3
  Go-Back-N  Sender window = 2³ − 1 = 7
  Selective Repeat Sender/Receiver window = 2² = 4

উদাহরণ: m = 4  ⇒  GBN = 15,  SR = 8
Stop-and-Wait ARQ-এ sequence number লাগে মাত্র 1 bit (0/1)
```

> 🚨 **Traps:**
>
> - **GBN sender window = 2ᵐ − 1 (2ᵐ নয়)**; **SR window = 2ᵐ⁻¹**।
> - GBN-এ **receiver window = 1** (তাই out-of-order frame বাদ যায়)।
> - Sequence number কম হলে SR-এ window বেশি হলে **পুরোনো/নতুন frame গুলিয়ে যায়** (তাই 2ᵐ⁻¹)।

## 8.6 Multiple Access (Channel Access) Protocols

```mermaid
flowchart TD
    A[Multiple Access] --> R[Random Access]
    A --> C[Controlled Access]
    A --> CH[Channelization]
    R --> R1[ALOHA<br/>Pure / Slotted]
    R --> R2[CSMA]
    R2 --> R3[CSMA/CD]
    R2 --> R4[CSMA/CA]
    C --> C1[Reservation, Polling, Token Passing]
    CH --> CH1[FDMA, TDMA, CDMA]
```

### ALOHA

| বিষয়               | **Pure ALOHA**              | **Slotted ALOHA**        |
| ------------------- | --------------------------- | ------------------------ |
| পাঠানো              | যেকোনো সময়                 | **শুধু slot-এর শুরুতে**  |
| Vulnerable time     | **2 × Tfr**                 | **Tfr**                  |
| সর্বোচ্চ efficiency | **18.4%** (= 1/2e, G = 0.5) | **36.8%** (= 1/e, G = 1) |

### CSMA (Carrier Sense Multiple Access)

- পাঠানোর আগে **channel শুনে** দেখে (listen before talk)। Variant: **1-persistent, Non-persistent, p-persistent**।

### CSMA/CD (Collision Detection) — **Wired Ethernet (half-duplex)**

1. Channel ফাঁকা হলে পাঠায়।
2. পাঠানোর সময়ও channel শোনে; **collision** ঘটলে **jam signal** পাঠায়।
3. **Binary Exponential Backoff**: বিরতি দিয়ে পুনরায় চেষ্টা (K টি slot-এর মধ্যে random, K = 0 … 2ⁿ − 1)।
4. **শর্ত:** **Tt ≥ 2·Tp** — তাই **ন্যূনতম frame size** বাধ্যতামূলক।

```
উদাহরণ: 10 Mbps Ethernet, ন্যূনতম frame = 64 byte = 512 bit
Tt = 512 / 10⁷ = 51.2 µs  (এটিই slot time = 2·Tp)
```

> **Full-duplex switch-based Ethernet-এ CSMA/CD লাগে না** (collision নেই)।

### CSMA/CA (Collision Avoidance) — **Wi-Fi (IEEE 802.11)**

- **Collision এড়ানো** হয়, শনাক্ত নয়: **IFS (Inter-Frame Space), Random backoff, ACK, (ঐচ্ছিক) RTS/CTS**।
- **কেন CD নয়?** (১) Wireless transmitter পাঠানোর সময় একই সাথে শুনতে পায় না (নিজের signal প্রবল), (২) **Hidden terminal problem** — দুই node পরস্পরকে শোনে না, কিন্তু মাঝের node-কে একসাথে পাঠায়।
- **RTS/CTS** hidden terminal সমস্যা কমায়।

| বিষয়     | **CSMA/CD**       | **CSMA/CA**           |
| --------- | ----------------- | --------------------- |
| Collision | **শনাক্ত করে**    | **এড়িয়ে চলে**       |
| Medium    | **Wired** (802.3) | **Wireless** (802.11) |
| ACK       | সাধারণত নেই       | **আছে**               |

> **Token Ring (IEEE 802.5)** ও **FDDI**: token passing — controlled access।

## 8.7 Ethernet (IEEE 802.3)

### Ethernet Frame Format

| Field                           | আকার               | কাজ                                                                                                 |
| ------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------- |
| **Preamble**                    | 7 byte             | Synchronization (10101010…)                                                                         |
| **SFD** (Start Frame Delimiter) | 1 byte             | `10101011` — frame শুরু                                                                             |
| **Destination MAC**             | 6 byte             | গন্তব্য                                                                                             |
| **Source MAC**                  | 6 byte             | উৎস                                                                                                 |
| **Type/Length**                 | 2 byte             | Ethernet II-তে **Type** (যেমন 0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP); IEEE 802.3-তে **Length** |
| **Data (Payload)**              | **46 – 1500 byte** | Upper layer data (padding সহ)                                                                       |
| **FCS** (CRC-32)                | 4 byte             | Error detection                                                                                     |

```
ন্যূনতম frame (preamble+SFD বাদে) = 6 + 6 + 2 + 46 + 4 = 64 byte
সর্বোচ্চ frame (preamble+SFD বাদে) = 6 + 6 + 2 + 1500 + 4 = 1518 byte
MTU (Maximum Transmission Unit) = 1500 byte
802.1Q VLAN tag (4 byte) যুক্ত হলে সর্বোচ্চ = 1522 byte
```

> 🚨 **Trap:** **46 byte** = ন্যূনতম **data field**; **64 byte** = ন্যূনতম **পুরো frame**। দুটি গুলিয়ে ফেলা প্রশ্নকর্তার প্রিয় ফাঁদ।
>
> ⚠️ কিছু বই preamble-সহ **72/1526** বলে। প্রশ্নে "preamble বাদে" না থাকলে মানদণ্ড দেখুন; **64–1518** সবচেয়ে প্রচলিত।

### Ethernet Evolution

| নাম                 | গতি      | Standard                      |
| ------------------- | -------- | ----------------------------- |
| Standard Ethernet   | 10 Mbps  | 802.3                         |
| Fast Ethernet       | 100 Mbps | 802.3u                        |
| Gigabit Ethernet    | 1 Gbps   | 802.3ab (T) / 802.3z (fiber)  |
| 10 Gigabit Ethernet | 10 Gbps  | 802.3ae (fiber) / 802.3an (T) |

### গুরুত্বপূর্ণ IEEE 802 Standards

| Standard              | বিষয়                     |
| --------------------- | ------------------------- |
| **802.2**             | LLC                       |
| **802.3**             | **Ethernet**              |
| **802.5**             | Token Ring                |
| **802.11**            | **Wi-Fi (WLAN)**          |
| **802.15**            | PAN (Bluetooth 802.15.1)  |
| **802.16**            | **WiMAX**                 |
| **802.1Q**            | **VLAN tagging**          |
| **802.1D**            | **STP** (Spanning Tree)   |
| **802.1w**            | **RSTP**                  |
| **802.1X**            | Port-based authentication |
| **802.3ad / 802.1AX** | Link aggregation          |
| **802.3af/at**        | **PoE**                   |

## 8.8 VLAN (Virtual LAN) — IEEE 802.1Q

> **VLAN:** একটি physical switch-কে **logical-ভাবে একাধিক আলাদা broadcast domain**-এ ভাগ করা — device-এর ভৌত অবস্থান নির্বিশেষে।

- **প্রতিটি VLAN = আলাদা broadcast domain (সাধারণত আলাদা IP subnet)**।
- **ভিন্ন VLAN-এর মধ্যে যোগাযোগ** করতে **Router বা Layer 3 switch** লাগে (**Inter-VLAN routing**; একক link-এ হলে _router-on-a-stick_)।
- **Access port:** **একটি VLAN**-এর অন্তর্গত, end device-এর জন্য, **untagged** frame।
- **Trunk port:** **একাধিক VLAN**-এর traffic বহন করে, switch-to-switch/router-এ; frame-এ **802.1Q tag**।
- **Native VLAN:** trunk-এ **untagged** থাকে (default VLAN 1)।

### 802.1Q Tag (4 byte)

| Field                  | আকার       |
| ---------------------- | ---------- |
| TPID (0x8100)          | 16 bit     |
| PCP (priority, 802.1p) | 3 bit      |
| DEI                    | 1 bit      |
| **VLAN ID (VID)**      | **12 bit** |

```
VID = 12 bit ⇒ 2¹² = 4096 মান; 0 ও 4095 সংরক্ষিত ⇒ ব্যবহারযোগ্য VLAN ID = 1 – 4094
```

**সুবিধা:** broadcast কমে, নিরাপত্তা, নমনীয়তা, সহজ ব্যবস্থাপনা, খরচ সাশ্রয়।

> 🚨 **Trap:** VLAN **Layer 2** প্রযুক্তি; VLAN-গুলোর মধ্যে routing ছাড়া যোগাযোগ **হয় না**। Switch একাই broadcast domain ভাঙে না — **VLAN** ভাঙে।

## 8.9 STP (Spanning Tree Protocol) — IEEE 802.1D

> **সমস্যা:** Redundant link থাকলে Layer 2-তে **loop** → **broadcast storm**, MAC table অস্থিরতা, duplicate frame (Ethernet frame-এ **TTL নেই**)।
> **সমাধান:** STP **loop-free logical tree** তৈরি করে, redundant port-কে **block** করে রাখে।

**কাজের ধাপ:**

1. **Root Bridge নির্বাচন:** সর্বনিম্ন **Bridge ID** (= **Priority (default 32768)** + **MAC address**) যার সে-ই root।
2. প্রতিটি **non-root bridge**-এ একটি **Root Port** (root-এর দিকে **সর্বনিম্ন cost** পথ)।
3. প্রতিটি segment-এ একটি **Designated Port**।
4. বাকি port **Blocked (Non-designated)**।

- Switch-গুলো **BPDU (Bridge Protocol Data Unit)** আদান-প্রদান করে (**Hello = 2 s**)।

**Port Cost (classic):**

| গতি      | Cost |
| -------- | ---- |
| 10 Mbps  | 100  |
| 100 Mbps | 19   |
| 1 Gbps   | 4    |
| 10 Gbps  | 2    |

**STP Port States:** **Blocking → Listening → Learning → Forwarding** (+ **Disabled**)

- Convergence ~ **30–50 সেকেন্ড** (Max age 20 s + Listening 15 s + Learning 15 s)।
- **RSTP (802.1w)**: দ্রুত convergence; states: **Discarding, Learning, Forwarding**।

| State      | Frame forward? | MAC learn? | BPDU        |
| ---------- | -------------- | ---------- | ----------- |
| Blocking   | না             | না         | শোনে        |
| Listening  | না             | না         | পাঠায়/শোনে |
| Learning   | না             | **হ্যাঁ**  | পাঠায়/শোনে |
| Forwarding | **হ্যাঁ**      | হ্যাঁ      | পাঠায়/শোনে |

> 🚨 **Traps:**
>
> - Root bridge = **সর্বনিম্ন** Bridge ID (সবচেয়ে বেশি নয়)।
> - Priority সমান হলে **ছোট MAC address** জেতে।
> - Root bridge-এর সব port সাধারণত **Designated**; **Root bridge-এ Root port থাকে না**।
> - **Link aggregation/EtherChannel** ও STP আলাদা বিষয়।

## 8.10 অন্যান্য Data Link Protocol (সংক্ষেপে)

| Protocol | বৈশিষ্ট্য                                                                                                             |
| -------- | --------------------------------------------------------------------------------------------------------------------- |
| **HDLC** | Bit-oriented; flag **01111110**; bit stuffing; point-to-point/multipoint                                              |
| **PPP**  | Point-to-point; **authentication (PAP, CHAP)**; একাধিক network protocol সমর্থন; dial-up ও broadband (PPPoE)-এ ব্যবহৃত |

---

# ⚠️ Common Confusions & Exam Traps (সারসংক্ষেপ)

1. Full mesh link = **n(n−1)/2**; প্রতি node-এ port = **n−1**।
2. **Hub = L1**; Switch/Bridge = **L2**; Router = **L3**।
3. Switch → **collision domain ভাঙে**; broadcast domain ভাঙে **Router (বা VLAN)**।
4. Switch MAC table **Source MAC** থেকে শেখে; unknown destination হলে **flood**।
5. **Physical star + Logical bus** = hub-based Ethernet।
6. **OSI = 7, TCP/IP = 4 (বা 5);** Session+Presentation → TCP/IP-এ **Application**-এ।
7. **Connection-oriented/less উল্টো:** OSI Network = উভয়, Transport = CO; TCP/IP Network = CL, Transport = উভয়।
8. **Segment (TCP) ≠ Datagram (UDP)**; **Packet = Network**; **Frame = Data Link**।
9. **Trailer (FCS) শুধু Data Link**-এ।
10. **MAC = 48 bit; OUI = প্রথম 24 bit।**
11. **Ethernet: data 46–1500; frame 64–1518 byte।**
12. **GBN window = 2ᵐ−1; SR window = 2^(m−1);** GBN receiver window = 1।
13. **Pure ALOHA = 18.4%; Slotted = 36.8%।**
14. **CSMA/CD = wired (detect); CSMA/CA = wireless (avoid)।**
15. **VLAN ID = 12 bit; usable 1–4094।**
16. **Root bridge = lowest Bridge ID।**
17. STP states: **Blocking → Listening → Learning → Forwarding।**
18. Stop-and-wait efficiency = **1/(1+2a)**।

---

# 🧠 Quick Revision & Memory Tricks

| বিষয়          | Trick                                                                                    |
| -------------- | ---------------------------------------------------------------------------------------- |
| OSI (উপর→নিচে) | **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing                      |
| OSI (নিচ→উপরে) | **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way                       |
| PDU (নিচ→উপরে) | **B**it → **F**rame → **P**acket → **S**egment → **D**ata                                |
| Device layer   | **H**ub = **1**; **B**ridge/**S**witch = **2**; **R**outer = **3**                       |
| STP states     | **B**lock → **L**isten → **L**earn → **F**orward ("**B**ig **L**ions **L**ove **F**ood") |
| ALOHA          | Pure = **18** (দুটি 1.8 → 18.4); Slotted = দ্বিগুণ **36.8**                              |
| GBN vs SR      | **GBN = "Go back = বড় window (2ᵐ−1), receiver ১"**; **SR = অর্ধেক (2ᵐ⁻¹)**              |
| Ethernet frame | 7+1+6+6+2+(46~1500)+4                                                                    |
| Switch         | **Learn Source, Forward Destination, Flood Unknown**                                     |

---

# 📝 Important MCQs (20টি)

> **Difficulty:** Easy (Q1–6) | Medium (Q7–14) | Tricky (Q15–20)
> **Answer distribution:** ক = 5, খ = 5, গ = 5, ঘ = 5

### Q1. 6টি device নিয়ে গঠিত full mesh topology-তে মোট কতটি duplex physical link লাগে? _(Easy)_

- ক) 12
- খ) 15
- গ) 30
- ঘ) 36

**✅ উত্তর: খ) 15**
**ব্যাখ্যা:** n(n−1)/2 = 6×5/2 = **15**। **ক** ভুল — কোনো সূত্রে আসে না। **গ** ভুল — n(n−1) (simplex গণনা)। **ঘ** ভুল — n² যা ভুল সূত্র।

---

### Q2. নিচের কোন device **Network Layer (Layer 3)**-এ কাজ করে? _(Easy)_

- ক) Hub
- খ) Layer 2 Switch
- গ) Bridge
- ঘ) Router

**✅ উত্তর: ঘ) Router**
**ব্যাখ্যা:** Router IP address দেখে routing করে (L3)। **ক** ভুল — Hub L1। **খ, গ** ভুল — Switch ও Bridge L2।

---

### Q3. একটি MAC address-এর দৈর্ঘ্য কত bit? _(Easy)_

- ক) 32
- খ) 64
- গ) 48
- ঘ) 128

**✅ উত্তর: গ) 48**
**ব্যাখ্যা:** MAC = 6 byte = 48 bit। **ক** ভুল — IPv4 address। **খ** ভুল — EUI-64 বা অন্য ক্ষেত্রে; standard MAC নয়। **ঘ** ভুল — IPv6 address।

---

### Q4. OSI model-এর Data Link layer-এর PDU কী? _(Easy)_

- ক) Frame
- খ) Packet
- গ) Segment
- ঘ) Bit

**✅ উত্তর: ক) Frame**
**ব্যাখ্যা:** Data Link-এর PDU = **Frame**। **খ** ভুল — Packet = Network। **গ** ভুল — Segment = Transport (TCP)। **ঘ** ভুল — Bit = Physical।

---

### Q5. OSI model-এ **encryption, decryption ও compression** সাধারণত কোন layer-এর কাজ ধরা হয়? _(Easy)_

- ক) Session
- খ) Presentation
- গ) Transport
- ঘ) Application

**✅ উত্তর: খ) Presentation**
**ব্যাখ্যা:** Presentation layer = translation, encryption, compression। **ক** ভুল — Session = dialog control/synchronization। **গ** ভুল — Transport = end-to-end delivery। **ঘ** ভুল — Application = user-র network service interface।

---

### Q6. কেন্দ্রীয় hub/switch নষ্ট হলে পুরো network বন্ধ হয়ে যায় — এটি কোন topology-র প্রধান দুর্বলতা? _(Easy)_

- ক) Mesh
- খ) Bus
- গ) Star
- ঘ) Dual ring

**✅ উত্তর: গ) Star**
**ব্যাখ্যা:** Star-এ central device = Single Point of Failure। **ক** ভুল — Mesh-এ বহু বিকল্প পথ। **খ** ভুল — Bus-এ সমস্যা backbone cable-এর, কেন্দ্রীয় device-এর নয়। **ঘ** ভুল — Dual ring নিজেই fault-tolerant।

---

### Q7. 8-port একটি switch-এ (VLAN ছাড়া) 8টি PC যুক্ত থাকলে collision domain ও broadcast domain সংখ্যা কত? _(Medium)_

- ক) Collision domain = 8, Broadcast domain = 1
- খ) Collision domain = 1, Broadcast domain = 8
- গ) Collision domain = 1, Broadcast domain = 1
- ঘ) Collision domain = 8, Broadcast domain = 8

**✅ উত্তর: ক)**
**ব্যাখ্যা:** Switch প্রতি port-কে আলাদা collision domain করে, কিন্তু broadcast domain একটিই থাকে। **খ, ঘ** ভুল — switch broadcast domain ভাঙে না। **গ** ভুল — এটি hub-এর ক্ষেত্রে সঠিক।

---

### Q8. Ethernet frame-এর ন্যূনতম size (preamble ও SFD বাদে) কত? _(Medium)_

- ক) 46 byte
- খ) 32 byte
- গ) 512 byte
- ঘ) 64 byte

**✅ উত্তর: ঘ) 64 byte**
**ব্যাখ্যা:** 6+6+2+46+4 = **64 byte**। **ক** ভুল — 46 হলো ন্যূনতম **data field**। **খ** ভুল — কোনো standard নয়। **গ** ভুল — 512 হলো **bit** (= 64 byte), byte নয়।

---

### Q9. 3-bit sequence number ব্যবহার করলে Go-Back-N ARQ-এর সর্বোচ্চ sender window size কত? _(Medium)_

- ক) 3
- খ) 4
- গ) 7
- ঘ) 8

**✅ উত্তর: গ) 7**
**ব্যাখ্যা:** GBN sender window = 2ᵐ − 1 = 2³ − 1 = **7**। **খ** ভুল — এটি Selective Repeat-এর (2^(m−1) = 4)। **ঘ** ভুল — 2ᵐ হলে sequence number আবর্তিত হয়ে অস্পষ্টতা (ambiguity) তৈরি হয়। **ক** ভুল — কোনো সূত্রে নয়।

---

### Q10. Pure ALOHA-র সর্বোচ্চ channel efficiency (throughput) কত? _(Medium)_

- ক) 36.8%
- খ) 18.4%
- গ) 50%
- ঘ) 100%

**✅ উত্তর: খ) 18.4%**
**ব্যাখ্যা:** Pure ALOHA = 1/(2e) ≈ 18.4%। **ক** ভুল — Slotted ALOHA-র মান। **গ, ঘ** ভুল — অবাস্তব।

---

### Q11. OSI ও TCP/IP model সম্পর্কে কোন বক্তব্যটি সঠিক? _(Medium)_

- ক) OSI-এর Network layer connectionless ও connection-oriented উভয় সেবা দেয়, কিন্তু TCP/IP-এর Network (Internet) layer শুধু connectionless
- খ) TCP/IP model-এ 7টি layer আছে
- গ) OSI model DoD (ARPANET) তৈরি করেছে
- ঘ) TCP/IP-এর Transport layer শুধু connection-oriented

**✅ উত্তর: ক)**
**ব্যাখ্যা:** সঠিক। **খ** ভুল — TCP/IP-এ 4 (বা 5) layer। **গ** ভুল — OSI তৈরি করেছে ISO। **ঘ** ভুল — TCP (CO) ও UDP (CL) দুটিই আছে।

---

### Q12. Flag = 01111110 ধরে bit stuffing (পাঁচটি 1-এর পর 0 ঢোকানো) প্রয়োগ করলে data **01111110**-এর stuffed রূপ কী? _(Medium)_

- ক) 01111110
- খ) 011111100
- গ) 0111110110
- ঘ) 011111010

**✅ উত্তর: ঘ) 011111010**
**ব্যাখ্যা:** পরপর পাঁচটি 1-এর পর 0 ঢুকালে 0 11111 **0** 1 0 = 011111010। **ক** ভুল — কোনো stuffing হয়নি (flag-এর মতো দেখাবে)। **খ** ভুল — ছয়টি 1 পরপর রয়ে গেছে। **গ** ভুল — অতিরিক্ত 1 যুক্ত হয়ে data পরিবর্তিত হয়েছে।

---

### Q13. OSI model-এর Physical ও Data Link layer মিলিয়ে TCP/IP model-এর কোন layer? _(Medium)_

- ক) Internet layer
- খ) Network Access (Link) layer
- গ) Transport layer
- ঘ) Application layer

**✅ উত্তর: খ) Network Access (Link) layer**
**ব্যাখ্যা:** TCP/IP-এ OSI-এর L1+L2 একসাথে Network Access। **ক** ভুল — Internet = OSI L3। **গ** ভুল — Transport = L4। **ঘ** ভুল — Application = L5–7।

---

### Q14. Stop-and-Wait protocol-এ Tt = 1 ms, Tp = 1 ms হলে channel efficiency কত? _(Medium)_

- ক) 25%
- খ) 50%
- গ) 33.3%
- ঘ) 66.7%

**✅ উত্তর: গ) 33.3%**
**ব্যাখ্যা:** η = Tt/(Tt + 2Tp) = 1/(1+2) = **33.3%**। **ক** ভুল — 1/(1+3) হতো। **খ** ভুল — Tp উপেক্ষা (2Tp না ধরে Tp ধরলে 50%)। **ঘ** ভুল — কোনো সূত্রে নয়।

---

### Q15. ডিফল্টভাবে নিচের কোন device **broadcast domain ভাঙে**? _(Tricky)_

- ক) Hub
- খ) Layer 2 Switch
- গ) Bridge
- ঘ) Router

**✅ উত্তর: ঘ) Router**
**ব্যাখ্যা:** Router প্রতি interface-এ আলাদা broadcast domain তৈরি করে; broadcast forward করে না। **ক, খ, গ** ভুল — এগুলো broadcast সব দিকে ছড়ায় (switch/bridge শুধু collision domain ভাঙে)।

---

### Q16. STP (IEEE 802.1D)-এ **Root Bridge** কীভাবে নির্বাচিত হয়? _(Tricky)_

- ক) সর্বনিম্ন Bridge ID (Priority + MAC) যার
- খ) সর্বোচ্চ MAC address যার
- গ) সর্বোচ্চ priority মান যার
- ঘ) সবচেয়ে বেশি port থাকা switch

**✅ উত্তর: ক) সর্বনিম্ন Bridge ID**
**ব্যাখ্যা:** Bridge ID = Priority (default 32768) + MAC; **ছোট** ID জেতে। **খ, গ** ভুল — "সর্বোচ্চ" নয়, সর্বনিম্ন। **ঘ** ভুল — port সংখ্যা মানদণ্ড নয়।

---

### Q17. Selective Repeat ARQ-এ 4-bit sequence number ব্যবহার করলে সর্বোচ্চ sender window size কত? _(Tricky)_

- ক) 15
- খ) 16
- গ) 8
- ঘ) 4

**✅ উত্তর: গ) 8**
**ব্যাখ্যা:** SR window = 2^(m−1) = 2³ = **8**। **ক** ভুল — 15 হলো GBN-এর (2⁴−1)। **খ** ভুল — মোট sequence number সংখ্যা, window নয়। **ঘ** ভুল — 3-bit-এর SR window।

---

### Q18. IEEE 802.1Q VLAN tag-এ VLAN ID কত bit এবং সাধারণভাবে ব্যবহারযোগ্য VLAN সংখ্যা কত? _(Tricky)_

- ক) 10 bit; 1022
- খ) 12 bit; 4094
- গ) 12 bit; 4096
- ঘ) 16 bit; 65534

**✅ উত্তর: খ) 12 bit; 4094**
**ব্যাখ্যা:** VID 12 bit ⇒ 4096 মান, তবে **0 ও 4095 সংরক্ষিত** ⇒ ব্যবহারযোগ্য **1–4094**। **গ** ভুল — মোট মান 4096, ব্যবহারযোগ্য নয়। **ক, ঘ** ভুল — bit সংখ্যা ভুল।

---

### Q19. Wi-Fi (802.11)-তে CSMA/CD-র বদলে CSMA/CA ব্যবহারের মূল কারণ কোনটি? _(Tricky)_

- ক) Wireless NIC-এ CRC সুবিধা থাকে না
- খ) Wireless network ধীরগতির
- গ) Wireless frame অত্যন্ত ছোট হয়
- ঘ) Wireless node পাঠানোর সময় collision শনাক্ত করতে পারে না (hidden terminal সমস্যাও আছে)

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Transmit করার সময় একই সাথে শোনা সম্ভব নয় এবং hidden terminal-এ node পরস্পরকে শুনতে পায় না — তাই collision এড়ানোর (CA) পদ্ধতি। **ক** ভুল — Wireless frame-এও FCS আছে। **খ, গ** ভুল — আসল কারণ নয়।

---

### Q20. একটি Layer 2 switch তার MAC address table কীভাবে তৈরি করে? _(Tricky)_

- ক) আসা frame-এর **Source MAC address** ও আসা port থেকে
- খ) আসা frame-এর Destination MAC address থেকে
- গ) শুধুমাত্র ARP reply থেকে
- ঘ) DHCP server থেকে

**✅ উত্তর: ক)**
**ব্যাখ্যা:** Switch **Source MAC** দেখে শেখে (learning), **Destination MAC** দেখে forward করে। **খ** ভুল — destination দিয়ে forward হয়, শেখা নয়। **গ** ভুল — ARP আলাদা (IP→MAC) এবং switch ARP-এর উপর নির্ভর করে না। **ঘ** ভুল — DHCP-র সাথে সম্পর্ক নেই।

---

## ✅ Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | খ     | 6   | গ     | 11  | ক     | 16  | ক     |
| 2   | ঘ     | 7   | ক     | 12  | ঘ     | 17  | গ     |
| 3   | গ     | 8   | ঘ     | 13  | খ     | 18  | খ     |
| 4   | ক     | 9   | গ     | 14  | গ     | 19  | ঘ     |
| 5   | খ     | 10  | খ     | 15  | ঘ     | 20  | ক     |

**ফল:** ক = 5 (Q4, 7, 11, 16, 20) | খ = 5 (Q1, 5, 10, 13, 18) | গ = 5 (Q3, 6, 9, 14, 17) | ঘ = 5 (Q2, 8, 12, 15, 19)

---

_📌 Part 3 (Subtopic 9–11): IP Addressing, Subnetting, IPv6, Routing, Transport Layer — পরবর্তী ফাইলে।_
