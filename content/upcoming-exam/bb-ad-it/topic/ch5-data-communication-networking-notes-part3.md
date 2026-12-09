# ch05-DataCom & Net.- Part 3

# 📘 Data Communication and Networking — Part 3

### Network Layer & Transport Layer (Subtopic 9–11)

**Bangladesh Bank Assistant Director (ICT) | Preliminary MCQ Focus**

> **এই Part-এ যা আছে:** Section 9 (IP Addressing, Subnetting, CIDR, VLSM, NAT, IPv6) → Section 10 (Routing) → Section 11 (Transport Layer) → Exam Traps → Quick Revision → **20টি MCQ**
>
> **Source:** নিজের জ্ঞান। মতভেদের জায়গায় ⚠️ দেওয়া হয়েছে।
>
> ⚠️ **Negative marking: প্রতি ভুলে −0.25।** Subnetting-এর প্রশ্নে ধাপে ধাপে হিসাব করে তবেই উত্তর দিন।

---

# Section 9: IP Addressing

## 9.1 IPv4 Address — মৌলিক ধারণা

- **32 bit**, **4 octet**, dotted-decimal (যেমন `192.168.1.10`)। প্রতি octet **0–255**।
- মোট address = **2³² ≈ 4.29 বিলিয়ন**।
- প্রতিটি IP address = **Network ID + Host ID**।
- **Logical address** (Layer 3); host বা network বদলালে বদলায় (MAC-এর মতো স্থায়ী নয়)।

## 9.2 Classful Addressing (Class A–E)

| Class | শুরুর bit | প্রথম octet-এর পরিসর | Default Mask  | Prefix | মোট Network               | প্রতি Network-এ usable Host |
| ----- | --------- | -------------------- | ------------- | ------ | ------------------------- | --------------------------- |
| **A** | **0**     | **1 – 126**          | 255.0.0.0     | /8     | 2⁷ = 128 (**126 usable**) | 2²⁴ − 2 = **16,777,214**    |
| **B** | **10**    | **128 – 191**        | 255.255.0.0   | /16    | 2¹⁴ = **16,384**          | 2¹⁶ − 2 = **65,534**        |
| **C** | **110**   | **192 – 223**        | 255.255.255.0 | /24    | 2²¹ = **2,097,152**       | 2⁸ − 2 = **254**            |
| **D** | **1110**  | **224 – 239**        | —             | —      | **Multicast**             | —                           |
| **E** | **1111**  | **240 – 255**        | —             | —      | **Reserved/Experimental** | —                           |

> 🚨 **Traps:**
>
> - **127.x.x.x** Class A-র পরিসরের মাঝে থাকলেও **Loopback** — host-এ বরাদ্দ হয় না। তাই Class A usable network **126** (0 ও 127 বাদে)।
> - **Host সংখ্যা = 2ʰ − 2** (Network address ও Broadcast address বাদ)।
> - **Class D** → শুধু destination হিসেবে (multicast), host-এ বরাদ্দ হয় না।

**Classful-এর অসুবিধা:** address অপচয় (যেমন 300 host-এর জন্য Class B দিলে ~65,000 অপচয়) — তাই **CIDR** এসেছে।

## 9.3 বিশেষ IP Address

| Address                                 | অর্থ                                                                      |
| --------------------------------------- | ------------------------------------------------------------------------- |
| **0.0.0.0**                             | "This host"/ Default route (0.0.0.0/0)/ অনির্দিষ্ট                        |
| **127.0.0.0/8** (সাধারণত **127.0.0.1**) | **Loopback** — নিজের host পরীক্ষা (`ping 127.0.0.1`)                      |
| **169.254.0.0/16**                      | **APIPA / Link-local** — DHCP server না পেলে Windows নিজে নিজে বরাদ্দ করে |
| **255.255.255.255**                     | **Limited broadcast** (নিজের network-এর সবাই; router পার করে না)          |
| Host bits সব **0**                      | **Network address**                                                       |
| Host bits সব **1**                      | **Directed broadcast address** (নির্দিষ্ট network-এর সবাই)                |
| **224.0.0.0/4**                         | Multicast (যেমন 224.0.0.5 = OSPF, 224.0.0.9 = RIPv2)                      |

## 9.4 Private IP Address (RFC 1918) ও NAT

| Class | Private Range                     | CIDR           |
| ----- | --------------------------------- | -------------- |
| A     | **10.0.0.0 – 10.255.255.255**     | 10.0.0.0/8     |
| B     | **172.16.0.0 – 172.31.255.255**   | 172.16.0.0/12  |
| C     | **192.168.0.0 – 192.168.255.255** | 192.168.0.0/16 |

> 🚨 **Trap:** Class B private = **172.16 থেকে 172.31** মাত্র। **172.32.x.x ও 172.15.x.x public!** আবার **192.169.x.x public**।
>
> **100.64.0.0/10** = **Shared Address Space (CGNAT)** — ISP-র carrier-grade NAT-এ ব্যবহৃত (private নয়, public-ও নয়; RFC 6598)।

### NAT (Network Address Translation)

> Private IP-কে public IP-তে **অনুবাদ** করে — router/firewall-এ ঘটে।

| প্রকার                                            | বর্ণনা                                                                |
| ------------------------------------------------- | --------------------------------------------------------------------- |
| **Static NAT**                                    | **1 private ↔ 1 public** (স্থির, one-to-one) — সার্ভার প্রকাশে        |
| **Dynamic NAT**                                   | Public IP-র **pool** থেকে ক্ষণস্থায়ী mapping                         |
| **PAT (Port Address Translation / NAT Overload)** | **বহু private → একটি public IP**, **port number** দিয়ে আলাদা করা হয় |

**সুবিধা:** IPv4 address সাশ্রয়, অভ্যন্তরীণ network গোপন (এক ধরনের নিরাপত্তা)।
**অসুবিধা:** End-to-end connectivity ভাঙে, কিছু protocol-এ (IPsec, VoIP) সমস্যা, translation overhead।

> 🚨 **Trap:** NAT কোনো **firewall নয়** (যদিও কিছুটা আড়াল করে)। PAT-এর কারণে **একটি public IP দিয়ে হাজার হাজার host** চলে — আলাদা করার চাবিকাঠি = **Port number**।

> 🇧🇩 **প্রেক্ষাপট:** IPv4 ঘাটতির কারণে মোবাইল/ব্রডব্যান্ড ISP-গুলো সাধারণত **CGNAT** ব্যবহার করে। দেশের ভেতরের traffic আদান-প্রদানের জন্য **BDIX (Bangladesh Internet Exchange)** আছে। (নির্দিষ্ট ISP-ভিত্তিক বাস্তবায়ন তথ্য নিশ্চিত নই।)

## 9.5 Subnetting — ধাপে ধাপে

> **Subnetting:** একটি বড় network-কে **ছোট ছোট sub-network**-এ ভাগ করা — Host bit থেকে bit **ধার** নিয়ে।

### মূল সূত্র

```
ধার করা bit = s  ⇒  Subnet সংখ্যা = 2ˢ
অবশিষ্ট Host bit = h ⇒  প্রতি Subnet-এ usable Host = 2ʰ − 2
Block size (Increment) = 256 − (interesting octet-এর mask মান)
```

### Subnet Mask Quick Table

| Prefix | Mask                | Block size | Usable Host (প্রতি subnet)  |
| ------ | ------------------- | ---------- | --------------------------- |
| /24    | 255.255.255.0       | 256        | 254                         |
| /25    | 255.255.255.**128** | 128        | **126**                     |
| /26    | 255.255.255.**192** | 64         | **62**                      |
| /27    | 255.255.255.**224** | 32         | **30**                      |
| /28    | 255.255.255.**240** | 16         | **14**                      |
| /29    | 255.255.255.**248** | 8          | **6**                       |
| /30    | 255.255.255.**252** | 4          | **2** (point-to-point link) |
| /31    | 255.255.255.254     | 2          | 2 (RFC 3021, p2p link-এ)    |
| /32    | 255.255.255.255     | 1          | একটি নির্দিষ্ট host         |

বড় prefix: /8 = 255.0.0.0 • /16 = 255.255.0.0 • /20 = 255.255.**240**.0 • /22 = 255.255.**252**.0 (1022 host) • /23 = 255.255.**254**.0 (510 host)

### ✏️ উদাহরণ ১: 192.168.10.0/24-কে **4টি** subnet-এ ভাগ

```
4 subnet ⇒ 2ˢ ≥ 4 ⇒ s = 2 bit ধার ⇒ নতুন prefix = /24 + 2 = /26
Mask = 255.255.255.192 ; Block size = 256 − 192 = 64 ; Host = 2⁶ − 2 = 62
```

| Subnet | Network               | Usable Host range | Broadcast |
| ------ | --------------------- | ----------------- | --------- |
| 1      | 192.168.10.**0**/26   | .1 – .62          | .63       |
| 2      | 192.168.10.**64**/26  | .65 – .126        | .127      |
| 3      | 192.168.10.**128**/26 | .129 – .190       | .191      |
| 4      | 192.168.10.**192**/26 | .193 – .254       | .255      |

### ✏️ উদাহরণ ২: 172.16.45.200/20 — Network ও Broadcast কত?

```
/20 ⇒ Mask = 255.255.240.0 ; তৃতীয় octet-এ block size = 256 − 240 = 16
45 কোন block-এ? 16×2 = 32 ≤ 45 < 48  ⇒  Network = 172.16.32.0
Broadcast = পরবর্তী network (172.16.48.0) − 1 = 172.16.47.255
Usable host range = 172.16.32.1 – 172.16.47.254 ; Host = 2¹² − 2 = 4094
```

### ✏️ উদাহরণ ৩: 500 host-এর জন্য কোন prefix?

```
2ʰ − 2 ≥ 500 ⇒ h = 9 (2⁹ − 2 = 510) ⇒ Prefix = 32 − 9 = /23 ⇒ Mask = 255.255.254.0
(h = 8 হলে 254 < 500 ✖; তাই /24 যথেষ্ট নয়)
```

> **Wildcard mask** = Subnet mask-এর **উল্টো** (যেমন /24 ⇒ 0.0.0.255); ACL ও OSPF-এ ব্যবহৃত।
>
> 🚨 **Trap:** "কত **subnet**" প্রশ্নে **2ˢ** (−2 নয়, আধুনিক classless নিয়মে); "কত **host**" প্রশ্নে **2ʰ − 2**। ⚠️ পুরোনো classful বইয়ে "subnet-zero" বাদ দিয়ে **2ˢ − 2** গোনা হতো — প্রশ্নে স্পষ্ট না হলে CIDR (2ˢ) অনুসরণ করুন।

## 9.6 CIDR (Classless Inter-Domain Routing) ও Supernetting

- **Class সীমানা উপেক্ষা**; **Prefix length (/n)** দিয়ে network নির্ধারণ। **Notation:** `a.b.c.d/n`।
- উদ্দেশ্য: **IPv4 অপচয় রোধ** ও **routing table ছোট (Route Aggregation / Summarization)**।
- **Supernetting** = একাধিক ছোট network-কে একটি বড় block-এ **একত্র** করা (Subnetting-এর উল্টো)।

**Aggregation শর্ত:** block-সংখ্যা **2-এর ঘাত**, block-গুলো **সংলগ্ন (contiguous)**, এবং প্রথম address block-আকারের **গুণিতক** (aligned)।

```
উদাহরণ: 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24, 192.168.3.0/24
4 টি /24 = 2² ⇒ prefix 2 bit কমে ⇒ 192.168.0.0/22  (Mask 255.255.252.0)
```

## 9.7 VLSM (Variable Length Subnet Mask)

> একই network-কে **বিভিন্ন আকারের** subnet-এ ভাগ করা — **বৃহত্তর চাহিদা আগে** বরাদ্দ করুন।

### ✏️ উদাহরণ: 192.168.1.0/24 থেকে চাহিদা — A=100, B=50, C=20 host, D=2 (WAN link)

| Subnet | চাহিদা | Block (2ʰ−2 ≥ চাহিদা) | Network/Prefix       | Host range  | Broadcast |
| ------ | ------ | --------------------- | -------------------- | ----------- | --------- |
| A      | 100    | 128 (/25)             | 192.168.1.**0**/25   | .1 – .126   | .127      |
| B      | 50     | 64 (/26)              | 192.168.1.**128**/26 | .129 – .190 | .191      |
| C      | 20     | 32 (/27)              | 192.168.1.**192**/27 | .193 – .222 | .223      |
| D      | 2      | 4 (/30)               | 192.168.1.**224**/30 | .225 – .226 | .227      |

> VLSM/CIDR সমর্থন করে: **RIPv2, OSPF, EIGRP, BGP**। **RIPv1 ও IGRP (classful) সমর্থন করে না।**

## 9.8 IPv4 Header (সংক্ষেপে)

| Field                                      | আকার        | কাজ                                                 |
| ------------------------------------------ | ----------- | --------------------------------------------------- |
| Version                                    | 4 bit       | 4                                                   |
| **IHL**                                    | 4 bit       | Header দৈর্ঘ্য (4-byte word-এ); **min 5 = 20 byte** |
| DSCP/ToS                                   | 8 bit       | QoS                                                 |
| **Total Length**                           | 16 bit      | Header+Data; **max 65,535 byte**                    |
| Identification, Flags, **Fragment Offset** | 16+3+13 bit | **Fragmentation/Reassembly**                        |
| **TTL**                                    | 8 bit       | প্রতি router-এ **−1**; 0 হলে বাতিল (loop প্রতিরোধ)  |
| **Protocol**                               | 8 bit       | **TCP = 6, UDP = 17, ICMP = 1, OSPF = 89**          |
| **Header Checksum**                        | 16 bit      | **শুধু header**-এর error-check                      |
| Source/Destination IP                      | 32+32 bit   | —                                                   |
| Options                                    | 0–40 byte   | ঐচ্ছিক                                              |

> **IPv4 header = 20–60 byte।** Fragmentation **router বা source** করতে পারে; **MTU (Ethernet = 1500)** অতিক্রম করলে ভাঙা হয়।

## 9.9 IPv6

**IPv4 ঘাটতির সমাধান।**

### বৈশিষ্ট্য

- **128 bit** address ⇒ 2¹²⁸ (≈ 3.4 × 10³⁸)।
- **8 group × 16 bit**, hexadecimal, **colon (:)** দিয়ে আলাদা।
- **Fixed 40-byte base header**; **Header checksum নেই**; **Router fragment করে না** (শুধু source; **Path MTU Discovery**)।
- **Broadcast নেই** (Multicast ও **Anycast** আছে)।
- **ARP-এর বদলে NDP (Neighbor Discovery Protocol, ICMPv6)**।
- **Auto-configuration:** **SLAAC** (stateless) ও **DHCPv6**।
- ন্যূনতম MTU = **1280 byte**।
- **IPsec** সমর্থন built-in (⚠️ মূল design-এ বাধ্যতামূলক ছিল; এখন "সুপারিশকৃত")।

### Notation ও সংক্ষিপ্তকরণ (Abbreviation)

**নিয়ম:** (১) প্রতি group-এর **leading zero বাদ** দেওয়া যায়; (২) **পরপর all-zero group**-কে **`::`** দিয়ে প্রতিস্থাপন — **সমগ্র address-এ কেবল একবার**।

```
সম্পূর্ণ : 2001:0db8:0000:0000:0000:ff00:0042:8329
সংক্ষিপ্ত: 2001:db8::ff00:42:8329

Loopback : 0000:0000:0000:0000:0000:0000:0000:0001  ⇒  ::1
Unspecified: ::
```

### IPv6 Address Types

| Type                   | Prefix                              | মন্তব্য                                               |
| ---------------------- | ----------------------------------- | ----------------------------------------------------- |
| **Global Unicast**     | **2000::/3**                        | Public, Internet-routable                             |
| **Link-Local**         | **FE80::/10**                       | একই link-এ; প্রতি interface-এ থাকে; router পার করে না |
| **Unique Local (ULA)** | **FC00::/7** (বাস্তবে **FD00::/8**) | Private-এর মতো (IPv4 RFC1918-এর সমতুল্য)              |
| **Multicast**          | **FF00::/8**                        | যেমন FF02::1 = all nodes, FF02::2 = all routers       |
| **Anycast**            | —                                   | একই address একাধিক node-এ; **সবচেয়ে কাছেরটি** পায়   |
| **Loopback**           | ::1/128                             | —                                                     |

- সাধারণ subnet prefix = **/64** (host অংশ 64 bit — Interface ID)। **EUI-64:** MAC (48 bit)-এর মাঝে **FFFE** ঢুকিয়ে ও 7ম bit (U/L) উল্টে 64-bit Interface ID তৈরি।

### IPv4 vs IPv6

| বিষয়              | **IPv4**                 | **IPv6**                    |
| ------------------ | ------------------------ | --------------------------- |
| Address size       | **32 bit**               | **128 bit**                 |
| Notation           | Dotted decimal           | **Hex, colon**              |
| Header             | **20–60 byte**, variable | **40 byte, fixed**          |
| Checksum           | **আছে** (header)         | **নেই**                     |
| Broadcast          | আছে                      | **নেই** (Multicast/Anycast) |
| Fragmentation      | Router ও source          | **শুধু source**             |
| Address resolution | **ARP**                  | **NDP (ICMPv6)**            |
| Config             | Manual/DHCP              | **SLAAC / DHCPv6**          |
| IPsec              | ঐচ্ছিক                   | সমর্থন বিল্ট-ইন             |
| NAT                | প্রয়োজন                 | সাধারণত **দরকার নেই**       |
| Field নাম          | TTL                      | **Hop Limit**               |

### IPv4 → IPv6 Transition কৌশল

1. **Dual Stack** — device একসাথে দুটি IP stack চালায়।
2. **Tunneling** — IPv6 packet-কে IPv4 packet-এর ভেতরে মুড়ে পাঠানো (6to4, Teredo, ISATAP)।
3. **Translation** — **NAT64/DNS64** ইত্যাদি দিয়ে অনুবাদ।

> 🚨 **Traps:** IPv6-এ **TTL নেই → Hop Limit**; **ARP নেই → NDP**; **Broadcast নেই**; Header **fixed 40 byte** (IPv4-এর মতো variable নয়); address বড় হলেও header সরল। **`::` একবারের বেশি ব্যবহার করা যায় না।**

---

# Section 10: Routing

## 10.1 ধারণা

> **Routing:** একটি packet-কে source থেকে destination পর্যন্ত যাওয়ার **সেরা পথ নির্ধারণ**। **Forwarding:** router-এর ভেতরে নির্ধারিত পথে packet পাঠানো (routing table দেখে)।

**Routing table-এর উপাদান:** Destination network • Prefix/Mask • Next-hop • Outgoing interface • Metric • Source/AD।

### Route নির্বাচনের ক্রম (🔥 গুরুত্বপূর্ণ)

1. **Longest Prefix Match** — সবচেয়ে **নির্দিষ্ট (দীর্ঘতম prefix)** route আগে।
2. একই prefix হলে **সর্বনিম্ন Administrative Distance (AD)**।
3. AD সমান হলে **সর্বনিম্ন Metric**।

> 🚨 **Trap:** Longest prefix match **AD-র চেয়েও আগে** যাচাই হয়। `10.1.1.0/24 (OSPF, AD 110)` ও `10.1.0.0/16 (Static, AD 1)` থাকলে **10.1.1.5** যায় **/24 (OSPF)** route দিয়ে।

## 10.2 Static vs Dynamic Routing

| বিষয়                | **Static**               | **Dynamic**                       |
| -------------------- | ------------------------ | --------------------------------- |
| কনফিগার              | **ম্যানুয়াল**           | **Routing protocol** স্বয়ংক্রিয় |
| Topology পরিবর্তন    | নিজে খাপ খাওয়ায় **না** | **স্বয়ংক্রিয়** খাপ খাওয়ায়     |
| CPU/Bandwidth        | **কম** (overhead নেই)    | বেশি                              |
| নিরাপত্তা/নিয়ন্ত্রণ | বেশি                     | কম                                |
| Scalability          | **ছোট network**          | **বড় network**                   |
| AD                   | **1**                    | প্রোটোকলভেদে                      |
| উদাহরণ               | `ip route …`             | RIP, OSPF, EIGRP, BGP             |

- **Default Route = 0.0.0.0/0** — অন্য কোনো route না মিললে ("Gateway of last resort")।
- **Floating static route** — dynamic route ব্যর্থ হলে ব্যাকআপ হিসেবে **বেশি AD**-সহ static route।

## 10.3 Routing Protocol-এর শ্রেণিবিন্যাস

```mermaid
flowchart TD
    R[Routing Protocols] --> IGP["IGP — একই AS-এর ভেতরে"]
    R --> EGP["EGP — AS-গুলোর মধ্যে"]
    IGP --> DV["Distance Vector<br/>RIP, (EIGRP)"]
    IGP --> LS["Link State<br/>OSPF, IS-IS"]
    EGP --> PV["Path Vector<br/>BGP"]
```

> **AS (Autonomous System):** একক প্রশাসনের অধীন network-সমষ্টি, একটি **AS Number (ASN)** থাকে।

## 10.4 Distance Vector vs Link State

| বিষয়        | **Distance Vector**                                              | **Link State**                                        |
| ------------ | ---------------------------------------------------------------- | ----------------------------------------------------- |
| ধারণা        | "Routing by rumor" — **প্রতিবেশীর** কাছ থেকে শোনা তথ্য           | প্রতিটি router **সম্পূর্ণ topology** জানে             |
| তথ্য বিনিময় | **নিজের পুরো routing table** শুধু **প্রতিবেশীকে** (পর্যায়ক্রমে) | **নিজের link-এর অবস্থা (LSA)** সব router-কে **flood** |
| Algorithm    | **Bellman-Ford**                                                 | **Dijkstra (SPF)**                                    |
| Metric       | সাধারণত **hop count** (RIP)                                      | **Cost** (bandwidth) (OSPF)                           |
| Convergence  | **ধীর**                                                          | **দ্রুত**                                             |
| Loop সমস্যা  | **Count-to-infinity**                                            | নেই (প্রায়)                                          |
| CPU/Memory   | **কম**                                                           | **বেশি**                                              |
| Update       | পর্যায়ক্রমে (RIP: 30 s)                                         | **Event-triggered** (পরিবর্তন হলে)                    |
| উদাহরণ       | **RIP**, (EIGRP)                                                 | **OSPF, IS-IS**                                       |

**Count-to-infinity সমাধান:** **Split Horizon** (যে interface থেকে শুনেছে সেখানে ফেরত বলে না), **Route Poisoning** (ব্যর্থ route-কে অসীম metric), **Poison Reverse**, **Hold-down timer**, **Triggered update**।

### ✏️ Dijkstra উদাহরণ (A থেকে সব গন্তব্যে সংক্ষিপ্ততম পথ)

Link cost: A–B = 2, A–C = 5, B–C = 1, B–D = 4, C–D = 1

| ধাপ  | চূড়ান্ত node | A→B | A→C           | A→D             |
| ---- | ------------- | --- | ------------- | --------------- |
| শুরু | A (0)         | 2   | 5             | ∞               |
| 1    | **B (2)**     | 2   | **3** (A-B-C) | 6 (A-B-D)       |
| 2    | **C (3)**     | 2   | 3             | **4** (A-B-C-D) |
| 3    | **D (4)**     | 2   | 3             | 4               |

**A→D সংক্ষিপ্ততম পথ = A → B → C → D, cost = 4।**

## 10.5 RIP (Routing Information Protocol)

- **Distance Vector**, metric = **Hop count**।
- **সর্বোচ্চ 15 hop; 16 = Unreachable (infinity)** ⇒ ছোট network-এর জন্য।
- Update প্রতি **30 সেকেন্ড**; (Invalid 180 s, Hold-down 180 s, Flush 240 s — Cisco default)।
- **UDP port 520**।
- **AD = 120**।

| বিষয়              | **RIPv1**                       | **RIPv2**                    |
| ------------------ | ------------------------------- | ---------------------------- |
| Addressing         | **Classful**                    | **Classless**                |
| Subnet mask পাঠায় | **না** (VLSM/CIDR ✖)            | **হ্যাঁ** (VLSM ✔)           |
| Update             | **Broadcast** (255.255.255.255) | **Multicast 224.0.0.9**      |
| Authentication     | **নেই**                         | **আছে**                      |
| IPv6               | —                               | **RIPng** (UDP 521, FF02::9) |

## 10.6 OSPF (Open Shortest Path First)

- **Link State**, **IGP**, **Open standard** (RFC 2328, OSPFv2)।
- **Dijkstra SPF algorithm** দিয়ে সেরা পথ।
- **Metric = Cost** (bandwidth-ভিত্তিক): `Cost = Reference BW ÷ Interface BW`; default **Reference = 100 Mbps** ⇒ 100 Mbps = **1**, 10 Mbps = **10**; ≥ 100 Mbps সবই cost **1** (সর্বনিম্ন 1)।
- **IP Protocol number 89** — **সরাসরি IP-র উপর** (TCP/UDP নয়)।
- **Multicast:** **224.0.0.5** (সব OSPF router), **224.0.0.6** (DR/BDR)।
- **Hello 10 s, Dead 40 s** (broadcast/point-to-point network-এ)।
- **Area-ভিত্তিক hierarchy:** **Area 0 = Backbone** — অন্য সব area-কে অবশ্যই Area 0-র সাথে সংযুক্ত থাকতে হবে।
- **Router প্রকার:** **ABR** (Area Border Router), **ASBR** (AS Boundary Router), Internal, Backbone।
- **DR/BDR** (Designated/Backup Designated Router) — multi-access network-এ নির্বাচিত (বেশি priority/বড় Router ID)।
- **VLSM/CIDR সমর্থন**, **Authentication** আছে, দ্রুত convergence, **AD = 110**।
- **OSPFv3** — IPv6-এর জন্য।

> 🚨 **Traps:** OSPF **TCP/UDP নয় — IP protocol 89**; metric **hop count নয়, cost**; **Area 0** বাধ্যতামূলক; OSPF **IGP** (BGP নয়)।

## 10.7 EIGRP (সংক্ষেপে)

- **Advanced Distance Vector (Hybrid)**; **DUAL** algorithm; metric = **Bandwidth + Delay** (default); IP protocol **88**; multicast **224.0.0.10**; AD **90** (internal)।
- ⚠️ প্রথমে **Cisco-proprietary** ছিল; পরে (RFC 7868, 2016) আংশিক উন্মুক্ত হয়েছে — বইভেদে "Cisco proprietary" ধরা হয়।

## 10.8 BGP (Border Gateway Protocol)

- **EGP** — **AS-গুলোর মধ্যে** routing; **Internet-এর মেরুদণ্ড**।
- **Path Vector** protocol — প্রতিটি route-এর সাথে **AS-PATH** (যে AS-গুলো পার হয়েছে) থাকে; নিজের ASN path-এ দেখলে route বাদ (**loop prevention**)।
- **TCP port 179** (নির্ভরযোগ্য session)।
- **eBGP** (ভিন্ন AS-এ, AD **20**) ও **iBGP** (একই AS-এ, AD **200**)।
- **Policy-based** (শুধু shortest নয়, নীতি অনুযায়ী) — attribute: AS-PATH, NEXT-HOP, LOCAL_PREF, MED।
- **CIDR** সমর্থন; **ধীর convergence**, বিশাল routing table।
- **ASN:** 16-bit (1–65535) ও 32-bit; **Private ASN: 64512 – 65534**।
- ব্যবহারকারী: ISP, IIG/IGW-জাতীয় বড় অপারেটর, বড় সংস্থা (multi-homing)।

## 10.9 Administrative Distance (AD) — 🔥 মুখস্থ

| Route source            | AD      |
| ----------------------- | ------- |
| **Connected interface** | **0**   |
| **Static route**        | **1**   |
| eBGP                    | **20**  |
| EIGRP (internal)        | **90**  |
| **OSPF**                | **110** |
| IS-IS                   | 115     |
| **RIP**                 | **120** |
| EIGRP (external)        | 170     |
| iBGP                    | **200** |
| Unknown                 | 255     |

> **AD যত কম, বিশ্বাসযোগ্যতা তত বেশি।** মুখস্থ কৌশল: **0-1-20-90-110-120-200** (Connected, Static, eBGP, EIGRP, OSPF, RIP, iBGP)।

## 10.10 Routing Protocol তুলনা (সারসংক্ষেপ)

| Protocol  | ধরন                  | Algorithm      | Metric             | Transport       | AD       |
| --------- | -------------------- | -------------- | ------------------ | --------------- | -------- |
| **RIP**   | IGP, Distance Vector | Bellman-Ford   | Hop count (max 15) | UDP 520         | 120      |
| **OSPF**  | IGP, Link State      | Dijkstra       | Cost               | **IP proto 89** | 110      |
| **EIGRP** | IGP, Advanced DV     | DUAL           | BW + Delay         | IP proto 88     | 90       |
| **BGP**   | **EGP, Path Vector** | Path selection | Attributes/Policy  | **TCP 179**     | 20 / 200 |

---

# Section 11: Transport Layer

## 11.1 কাজ

**Transport layer = end-to-end (process-to-process) যোগাযোগ।**

- **Port addressing**, **Segmentation & Reassembly**, **Multiplexing/Demultiplexing**
- **Connection control** (connection-oriented/less), **Flow control**, **Error control**, **Congestion control** (TCP)

## 11.2 Port ও Socket

| পরিসর             | নাম                       | বিবরণ                              |
| ----------------- | ------------------------- | ---------------------------------- |
| **0 – 1023**      | **Well-known ports**      | IANA নির্ধারিত (HTTP 80, SMTP 25…) |
| **1024 – 49151**  | Registered ports          | অ্যাপ্লিকেশন-নিবন্ধিত              |
| **49152 – 65535** | Dynamic/Ephemeral/Private | Client-এর অস্থায়ী port            |

- Port = **16 bit** ⇒ **0 – 65535**।
- **Socket = IP address + Port** (যেমন `192.168.1.5:443`)। একটি connection **5-tuple** দিয়ে শনাক্ত: (Protocol, Src IP, Src Port, Dst IP, Dst Port)।
- **IP = host শনাক্ত; Port = host-এর ভেতরে process শনাক্ত।**

**সাধারণ Port (বিস্তারিত Part 4-এ):**

| Port    | Protocol | Transport                                         |
| ------- | -------- | ------------------------------------------------- |
| 20/21   | FTP      | TCP                                               |
| 22      | SSH      | TCP                                               |
| 23      | Telnet   | TCP                                               |
| 25      | SMTP     | TCP                                               |
| 53      | DNS      | **UDP** (query); TCP (zone transfer/বড় response) |
| 67/68   | DHCP     | UDP                                               |
| 80      | HTTP     | TCP                                               |
| 110     | POP3     | TCP                                               |
| 143     | IMAP     | TCP                                               |
| 161/162 | SNMP     | UDP                                               |
| 443     | HTTPS    | TCP                                               |

## 11.3 TCP vs UDP

| বিষয়                   | **TCP**                             | **UDP**                                              |
| ----------------------- | ----------------------------------- | ---------------------------------------------------- |
| পূর্ণ নাম               | Transmission Control Protocol       | User Datagram Protocol                               |
| Connection              | **Connection-oriented** (handshake) | **Connectionless**                                   |
| নির্ভরযোগ্যতা           | **Reliable** (ACK, retransmission)  | **Unreliable** (best-effort)                         |
| ক্রম (ordering)         | **নিশ্চিত** (sequence number)       | নেই                                                  |
| Flow/Congestion control | **আছে**                             | **নেই**                                              |
| Header                  | **20–60 byte**                      | **8 byte (ছোট ও সরল)**                               |
| গতি/Overhead            | ধীর/বেশি                            | **দ্রুত/কম**                                         |
| PDU                     | **Segment**                         | **Datagram**                                         |
| Data                    | **Byte stream**                     | **Message (datagram) boundary** রক্ষা করে            |
| Broadcast/Multicast     | ✖                                   | ✔                                                    |
| উদাহরণ                  | HTTP/S, FTP, SMTP, SSH, POP3        | **DNS, DHCP, SNMP, TFTP, VoIP, streaming, গেম, NTP** |

> **QUIC** (HTTP/3-এর transport) = **UDP**-এর উপর নির্মিত নির্ভরযোগ্য, TLS-সংহত protocol (সাধারণত UDP 443)।

**UDP header (মাত্র 4 field × 2 byte = 8 byte):** Source Port, Destination Port, **Length**, **Checksum** (IPv4-এ ঐচ্ছিক, IPv6-এ বাধ্যতামূলক)।

**TCP header-এর গুরুত্বপূর্ণ field:**

| Field                     | আকার        | কাজ                                                                            |
| ------------------------- | ----------- | ------------------------------------------------------------------------------ |
| Source / Destination Port | 16 + 16 bit | —                                                                              |
| **Sequence Number**       | **32 bit**  | Byte-এর ক্রম                                                                   |
| **Acknowledgment Number** | **32 bit**  | **পরবর্তী প্রত্যাশিত byte**                                                    |
| Data Offset (HLEN)        | 4 bit       | Header দৈর্ঘ্য; **max 15×4 = 60 byte**                                         |
| **Flags**                 | 6 (+) bit   | **URG, ACK, PSH, RST, SYN, FIN**                                               |
| **Window Size**           | **16 bit**  | Receiver window (flow control); max 65,535 (scaling option দিয়ে বাড়ানো যায়) |
| Checksum                  | 16 bit      | **বাধ্যতামূলক** (header+data+pseudo-header)                                    |
| Urgent Pointer            | 16 bit      | URG সেট থাকলে                                                                  |

> 🚨 **Traps:** TCP **PDU = Segment**; UDP **Datagram**। **DNS সাধারণত UDP 53**, কিন্তু **zone transfer = TCP 53**। **ICMP TCP/UDP নয়** (IP protocol 1)। UDP **"unreliable" মানে অকেজো নয়** — real-time-এ দেরির চেয়ে loss সহনীয় বলে পছন্দ।

## 11.4 TCP Connection Establishment — Three-Way Handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ① SYN (seq = x)
    S->>C: ② SYN + ACK (seq = y, ack = x+1)
    C->>S: ③ ACK (seq = x+1, ack = y+1)
    Note over C,S: ESTABLISHED
```

### ✏️ সংখ্যাসহ উদাহরণ (Client ISN = 1000, Server ISN = 5000)

```
① Client → Server : SYN        seq=1000
② Server → Client : SYN, ACK   seq=5000, ack=1001   (SYN একটি sequence number "খরচ" করে)
③ Client → Server : ACK        seq=1001, ack=5001
এরপর Client 500 byte data পাঠালে: seq=1001 ⇒ Server ack=1501
```

> **SYN ও FIN** প্রতিটি **1 sequence number** খরচ করে; **pure ACK করে না।** **ISN** সাধারণত random।
>
> **SYN Flood attack:** অসংখ্য SYN পাঠিয়ে server-এর half-open connection ভরে দেওয়া (DoS)।

## 11.5 Connection Termination (4-Way)

```
Client                     Server
  FIN (seq=u)    ───────▶
                 ◀───────  ACK (ack=u+1)
                 ◀───────  FIN (seq=v)
  ACK (ack=v+1)  ───────▶
  [TIME_WAIT = 2×MSL]
```

- **Half-close** সম্ভব (এক দিক বন্ধ, অন্য দিক চালু)।
- **RST** = তাৎক্ষণিক connection বাতিল/প্রত্যাখ্যান।
- **TIME_WAIT**: শেষ ACK হারালে পুনঃ-প্রেরণ ও পুরোনো segment শেষ হওয়ার জন্য **2 × MSL** অপেক্ষা।

**TCP State (সংক্ষেপে):** CLOSED → LISTEN → SYN_SENT → SYN_RECEIVED → **ESTABLISHED** → FIN_WAIT_1/2 → CLOSE_WAIT → LAST_ACK → TIME_WAIT → CLOSED।

## 11.6 Flow Control বনাম Congestion Control

| বিষয়         | **Flow Control**                     | **Congestion Control**             |
| ------------- | ------------------------------------ | ---------------------------------- |
| উদ্দেশ্য      | **Receiver**-কে overwhelm থেকে রক্ষা | **Network**-কে overload থেকে রক্ষা |
| সীমিত করে     | **rwnd** (receiver window)           | **cwnd** (congestion window)       |
| ব্যাপ্তি      | Sender ↔ Receiver                    | সমগ্র network path                 |
| Sender window | **min(rwnd, cwnd)**                  | —                                  |

### TCP Congestion Control

1. **Slow Start:** **cwnd = 1 MSS** থেকে শুরু; **প্রতি RTT-তে দ্বিগুণ (exponential)** — **ssthresh** পর্যন্ত।
2. **Congestion Avoidance:** ssthresh-এর পর **প্রতি RTT-তে +1 MSS (linear)** — **Additive Increase**।
3. **Congestion শনাক্ত হলে:**
   - **Timeout:** `ssthresh = cwnd / 2`, **cwnd = 1 MSS** → আবার Slow Start।
   - **3 Duplicate ACK (Fast Retransmit / Fast Recovery — Reno):** `ssthresh = cwnd/2`, `cwnd = ssthresh` → Congestion Avoidance।
4. সামগ্রিক নীতি = **AIMD (Additive Increase, Multiplicative Decrease)**।

### ✏️ Slow Start উদাহরণ (ssthresh = 16 MSS)

| RTT      | 0          | 1   | 2   | 3   | 4               | 5                 | 6   |
| -------- | ---------- | --- | --- | --- | --------------- | ----------------- | --- |
| **cwnd** | 1          | 2   | 4   | 8   | **16**          | 17                | 18  |
| ধাপ      | Slow start | ←   | ←   | ←   | ssthresh পৌঁছাল | Cong. avoidance → |     |

```
cwnd = 20 অবস্থায় Timeout হলে ⇒ ssthresh = 20/2 = 10, cwnd = 1 (Slow Start আবার)
```

> 🚨 **Traps:** Timeout-এ **cwnd = 1**, 3-dup-ACK-এ **cwnd = ssthresh (Reno)**; Slow start "slow" নাম হলেও **exponential**; Congestion avoidance **linear**। TCP-তে **ACK cumulative**।

**Error Control (TCP):** Sequence number + ACK + **timeout-ভিত্তিক retransmission** (RTO RTT থেকে গতিশীলভাবে নির্ধারিত) + Checksum; **Selective ACK (SACK)** ঐচ্ছিক।

> 🇧🇩 **ব্যাংকিং প্রেক্ষাপট:** ইন্টারনেট ব্যাংকিং, MFS ও NPSB/BEFTN-জাতীয় সেবার আদান-প্রদান নির্ভরযোগ্যতা ও সুরক্ষার জন্য সাধারণত **TCP + TLS (HTTPS)**-ভিত্তিক channel ব্যবহার করে; নির্দিষ্ট বাস্তবায়নের তথ্য নিশ্চিত নই।

---

# ⚠️ Common Confusions & Exam Traps (সারসংক্ষেপ)

1. **Class A usable network = 126; host = 2²⁴ − 2।** 127 = Loopback।
2. **Class B = 128–191, /16; Class C = 192–223, /24।** Class D = Multicast।
3. **Private:** 10/8, **172.16–172.31**, 192.168/16। 172.32 ও 192.169 = **public**।
4. **APIPA = 169.254.x.x** (DHCP ব্যর্থ)।
5. **Host = 2ʰ − 2; Subnet = 2ˢ।**
6. **CIDR aggregation:** সংলগ্ন + 2-এর ঘাত + aligned।
7. **VLSM: বড় চাহিদা আগে।** RIPv1 VLSM সমর্থন করে না।
8. **IPv6: 128 bit; header 40 byte fixed; checksum নেই; broadcast নেই; ARP→NDP; TTL→Hop Limit।**
9. **`::` শুধু একবার।**
10. **Route নির্বাচন:** Longest prefix → AD → Metric।
11. **AD:** 0, 1, 20, 90, 110, 120, 200।
12. **RIP:** hop 15, UDP 520, v2 multicast 224.0.0.9। **OSPF:** IP proto 89, Area 0, Dijkstra। **BGP:** TCP 179, Path Vector, EGP।
13. **Distance Vector = Bellman-Ford; Link State = Dijkstra।**
14. **TCP segment (20–60 B header); UDP datagram (8 B)।**
15. **Handshake:** SYN → SYN+ACK → ACK; **SYN 1 seq number খরচ করে।**
16. **Well-known port = 0–1023।**
17. **Timeout ⇒ cwnd = 1; 3-dup-ACK ⇒ cwnd = ssthresh।**
18. **DNS: UDP 53 (query), TCP 53 (zone transfer)।**

---

# 🧠 Quick Revision & Memory Tricks

| বিষয়            | Trick                                                                               |
| ---------------- | ----------------------------------------------------------------------------------- |
| Class range      | **A: 1–126, B: 128–191, C: 192–223, D: 224–239, E: 240–255** ("১২৬, ১৯১, ২২৩, ২৩৯") |
| Class শুরুর bit  | **0, 10, 110, 1110, 1111**                                                          |
| Private B        | **16 থেকে 31** (মোট 16টি /16)                                                       |
| Block size       | **256 − mask octet**                                                                |
| Host সূত্র       | **2ʰ − 2**                                                                          |
| AD               | **0-1-20-90-110-120-200**                                                           |
| IGP/EGP          | **IGP = ভেতরে (RIP, OSPF)**, **EGP = বাইরে (BGP)**                                  |
| OSPF             | **O**pen, **S**PF-Dijkstra, **A**rea 0, **89**                                      |
| BGP              | **B**ig **G**uy **P**ath — **179**                                                  |
| Handshake        | **S**yn → **S**yn-**A**ck → **A**ck ("SSA")                                         |
| Congestion       | **Slow Start → Avoidance → (Timeout) → Start again**                                |
| TCP ও UDP header | **20** ও **8**                                                                      |

---

# 📝 Important MCQs (20টি)

> **Difficulty:** Easy (Q1–6) | Medium (Q7–14) | Tricky (Q15–20)
> **Answer distribution:** ক = 5, খ = 5, গ = 5, ঘ = 5

### Q1. Class B IP address-এর default subnet mask কোনটি? _(Easy)_

- ক) 255.0.0.0
- খ) 255.255.0.0
- গ) 255.255.255.0
- ঘ) 255.255.255.255

**✅ উত্তর: খ) 255.255.0.0**
**ব্যাখ্যা:** Class B = /16। **ক** ভুল — Class A (/8)। **গ** ভুল — Class C (/24)। **ঘ** ভুল — /32 একটি নির্দিষ্ট host।

---

### Q2. IPv6 address-এর আকার কত bit? _(Easy)_

- ক) 32
- খ) 48
- গ) 64
- ঘ) 128

**✅ উত্তর: ঘ) 128**
**ব্যাখ্যা:** IPv6 = 128 bit। **ক** ভুল — IPv4। **খ** ভুল — MAC address। **গ** ভুল — IPv6-এর Interface ID/ সাধারণ subnet prefix।

---

### Q3. নিচের কোনটি একটি **private IP address**? _(Easy)_

- ক) 172.32.10.5
- খ) 192.169.1.1
- গ) 172.20.10.5
- ঘ) 11.0.0.1

**✅ উত্তর: গ) 172.20.10.5**
**ব্যাখ্যা:** Private Class B = 172.16.0.0–172.31.255.255; 172.20 এর মধ্যে পড়ে। **ক** ভুল — 172.32 সীমার বাইরে (public)। **খ** ভুল — private হলো 192.**168**। **ঘ** ভুল — Private A শুধু 10.x.x.x।

---

### Q4. RIP-এ ব্যবহারযোগ্য সর্বোচ্চ hop count কত? _(Easy)_

- ক) 15
- খ) 16
- গ) 30
- ঘ) 255

**✅ উত্তর: ক) 15**
**ব্যাখ্যা:** RIP-এ সর্বোচ্চ 15 hop; 16 মানে unreachable। **খ** ভুল — 16 = infinity (অপ্রাপ্য)। **গ** ভুল — 30 সেকেন্ড হলো update interval। **ঘ** ভুল — RIP-এ নয়।

---

### Q5. BGP কোন transport protocol ও port ব্যবহার করে? _(Easy)_

- ক) TCP 80
- খ) TCP 179
- গ) UDP 520
- ঘ) TCP 443

**✅ উত্তর: খ) TCP 179**
**ব্যাখ্যা:** BGP TCP port 179 ব্যবহার করে। **ক** ভুল — HTTP। **গ** ভুল — RIP। **ঘ** ভুল — HTTPS।

---

### Q6. TCP three-way handshake-এর সঠিক ক্রম কোনটি? _(Easy)_

- ক) SYN, ACK, FIN
- খ) SYN-ACK, SYN, ACK
- গ) SYN, SYN-ACK, ACK
- ঘ) ACK, SYN, SYN-ACK

**✅ উত্তর: গ) SYN, SYN-ACK, ACK**
**ব্যাখ্যা:** Client SYN → Server SYN+ACK → Client ACK। **ক** ভুল — FIN সংযোগ বন্ধের জন্য। **খ, ঘ** ভুল — ক্রম উল্টো।

---

### Q7. 192.168.10.0/26 subnet-এ প্রতি subnet-এ usable host সংখ্যা কত? _(Medium)_

- ক) 64
- খ) 62
- গ) 30
- ঘ) 126

**✅ উত্তর: খ) 62**
**ব্যাখ্যা:** /26 ⇒ host bit = 6 ⇒ 2⁶ − 2 = **62**। **ক** ভুল — 64 মোট address (network+broadcast সহ)। **গ** ভুল — /27-এর। **ঘ** ভুল — /25-এর।

---

### Q8. 172.16.45.200/20 address-এর Network address কোনটি? _(Medium)_

- ক) 172.16.0.0
- খ) 172.16.45.0
- গ) 172.16.40.0
- ঘ) 172.16.32.0

**✅ উত্তর: ঘ) 172.16.32.0**
**ব্যাখ্যা:** /20 ⇒ mask 255.255.240.0, block size 16 (তৃতীয় octet); 45-এর নিচের গুণিতক = 32 ⇒ **172.16.32.0**। **ক** ভুল — /16 হলে হতো। **খ** ভুল — block সীমায় নয়। **গ** ভুল — 40 16-এর গুণিতক নয়।

---

### Q9. DHCP server না পেলে Windows host স্বয়ংক্রিয়ভাবে কোন পরিসরের IP নেয় (APIPA)? _(Medium)_

- ক) 10.0.0.x
- খ) 127.0.0.x
- গ) 169.254.x.x
- ঘ) 192.168.0.x

**✅ উত্তর: গ) 169.254.x.x**
**ব্যাখ্যা:** APIPA/Link-local = 169.254.0.0/16। **ক, ঘ** ভুল — private range, কিন্তু APIPA নয়। **খ** ভুল — Loopback।

---

### Q10. OSPF কোন পদ্ধতিতে data পাঠায়? _(Medium)_

- ক) সরাসরি IP-র উপর (IP protocol number 89)
- খ) TCP port 179
- গ) UDP port 520
- ঘ) ICMP-র মাধ্যমে

**✅ উত্তর: ক)**
**ব্যাখ্যা:** OSPF নিজেই IP protocol 89 — TCP/UDP ব্যবহার করে না। **খ** ভুল — BGP। **গ** ভুল — RIP। **ঘ** ভুল — ICMP আলাদা control protocol।

---

### Q11. IPv6 base header-এর আকার কত? _(Medium)_

- ক) 20 byte
- খ) 32 byte
- গ) 40 byte
- ঘ) 60 byte

**✅ উত্তর: গ) 40 byte**
**ব্যাখ্যা:** IPv6 base header স্থির 40 byte। **ক** ভুল — IPv4 ন্যূনতম header। **খ** ভুল — কোনো standard নয়। **ঘ** ভুল — IPv4 সর্বোচ্চ header।

---

### Q12. OSPF সেরা পথ নির্ধারণে কোন algorithm ব্যবহার করে? _(Medium)_

- ক) Bellman-Ford
- খ) Floyd-Warshall
- গ) Prim's algorithm
- ঘ) Dijkstra's SPF

**✅ উত্তর: ঘ) Dijkstra's SPF**
**ব্যাখ্যা:** OSPF = Link State ⇒ Dijkstra। **ক** ভুল — Distance Vector (RIP)। **খ, গ** ভুল — OSPF-এ ব্যবহৃত হয় না।

---

### Q13. TCP Slow Start-এ cwnd = 1 MSS থেকে শুরু হলে (ssthresh অনেক বড়, কোনো loss নেই) **4 RTT পর** cwnd কত হবে? _(Medium)_

- ক) 16
- খ) 8
- গ) 4
- ঘ) 32

**✅ উত্তর: ক) 16**
**ব্যাখ্যা:** প্রতি RTT-তে দ্বিগুণ: 1 → 2 → 4 → 8 → **16**। **খ** ভুল — 3 RTT পর। **গ** ভুল — 2 RTT পর। **ঘ** ভুল — 5 RTT পর।

---

### Q14. Well-known port-এর পরিসর কোনটি? _(Medium)_

- ক) 1 – 1024
- খ) 0 – 1023
- গ) 1024 – 49151
- ঘ) 49152 – 65535

**✅ উত্তর: খ) 0 – 1023**
**ব্যাখ্যা:** IANA অনুযায়ী Well-known = 0–1023। **ক** ভুল — পরিসরের সীমা ভুল (1024 registered)। **গ** ভুল — Registered port। **ঘ** ভুল — Dynamic/Ephemeral।

---

### Q15. একটি router-এ দুটি route আছে: **10.1.0.0/16** (Static, AD = 1) এবং **10.1.1.0/24** (OSPF, AD = 110)। গন্তব্য **10.1.1.5** হলে packet কোন route দিয়ে যাবে? _(Tricky)_

- ক) Static /16 route (AD কম বলে)
- খ) যেকোনো একটি, random
- গ) দুটিতে load balance
- ঘ) OSPF /24 route (longest prefix match)

**✅ উত্তর: ঘ) OSPF /24 route**
**ব্যাখ্যা:** আগে **Longest Prefix Match** (/24 বেশি নির্দিষ্ট); AD তুলনা হয় শুধু **একই prefix** থাকলে। **ক** ভুল — AD আগে দেখা হয় না। **খ, গ** ভুল — নির্ধারিত নিয়ম আছে।

---

### Q16. PAT (NAT Overload)-এ একটি public IP দিয়ে বহু private host-এর traffic কীভাবে আলাদা করা হয়? _(Tricky)_

- ক) Port number দিয়ে
- খ) MAC address দিয়ে
- গ) TTL মান দিয়ে
- ঘ) VLAN ID দিয়ে

**✅ উত্তর: ক) Port number দিয়ে**
**ব্যাখ্যা:** PAT প্রতি session-এ ভিন্ন source port বরাদ্দ করে। **খ** ভুল — MAC প্রতি hop-এ বদলায়, router পার করে না। **গ** ভুল — TTL loop-প্রতিরোধ। **ঘ** ভুল — VLAN Layer 2-এর স্থানীয় ধারণা।

---

### Q17. একটি subnet-এ ন্যূনতম **500 host** প্রয়োজন। সবচেয়ে ছোট উপযুক্ত subnet-এর prefix length কত? _(Tricky)_

- ক) /22
- খ) /24
- গ) /23
- ঘ) /25

**✅ উত্তর: গ) /23**
**ব্যাখ্যা:** /23 ⇒ 2⁹ − 2 = **510** ≥ 500। **ক** ভুল — /22 (1022 host) কাজ করে, কিন্তু "সবচেয়ে ছোট" নয়। **খ** ভুল — /24 = 254 < 500। **ঘ** ভুল — /25 = 126।

---

### Q18. চারটি সংলগ্ন network 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24 ও 192.168.3.0/24-কে একটি route-এ summarize করলে ফল কী? _(Tricky)_

- ক) 192.168.0.0/21
- খ) 192.168.0.0/23
- গ) 192.168.0.0/24
- ঘ) 192.168.0.0/22

**✅ উত্তর: ঘ) 192.168.0.0/22**
**ব্যাখ্যা:** 4 = 2² block ⇒ prefix 2 bit কমে /24 → /22 (mask 255.255.252.0)। **ক** ভুল — /21 = 8টি /24। **খ** ভুল — /23 = 2টি /24। **গ** ভুল — summarize হয়নি।

---

### Q19. TCP handshake-এ Client SYN segment-এ **seq = 1000** পাঠালে Server-এর SYN+ACK-এ **ack number** কত হবে? _(Tricky)_

- ক) 1001
- খ) 1000
- গ) 1002
- ঘ) 999

**✅ উত্তর: ক) 1001**
**ব্যাখ্যা:** SYN একটি sequence number খরচ করে, তাই প্রত্যাশিত পরবর্তী = 1000 + 1 = **1001**। **খ** ভুল — ack = পরবর্তী প্রত্যাশিত number, একই নয়। **গ, ঘ** ভুল — কোনো ভিত্তি নেই।

---

### Q20. Default reference bandwidth (100 Mbps) থাকলে একটি **1 Gbps** interface-এর OSPF cost কত? _(Tricky)_

- ক) 0
- খ) 1
- গ) 10
- ঘ) 100

**✅ উত্তর: খ) 1**
**ব্যাখ্যা:** 10⁸ / 10⁹ = 0.1 → সর্বনিম্ন cost **1** ধরা হয়। (এজন্য 100 Mbps ও 1 Gbps-এর cost সমান হয়ে যায় — reference bandwidth বদলাতে হয়।) **ক** ভুল — cost 0 হয় না। **গ** ভুল — 10 Mbps interface-এর cost। **ঘ** ভুল — 1 Mbps interface-এর cost।

---

## ✅ Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | খ     | 6   | গ     | 11  | গ     | 16  | ক     |
| 2   | ঘ     | 7   | খ     | 12  | ঘ     | 17  | গ     |
| 3   | গ     | 8   | ঘ     | 13  | ক     | 18  | ঘ     |
| 4   | ক     | 9   | গ     | 14  | খ     | 19  | ক     |
| 5   | খ     | 10  | ক     | 15  | ঘ     | 20  | খ     |

**ফল:** ক = 5 (Q4, 10, 13, 16, 19) | খ = 5 (Q1, 5, 7, 14, 20) | গ = 5 (Q3, 6, 9, 11, 17) | ঘ = 5 (Q2, 8, 12, 15, 18)

---

_📌 Part 4 (Subtopic 12–14): Application Layer Protocols, Wireless & Mobile, Network Commands & Management — পরবর্তী ফাইলে।_
