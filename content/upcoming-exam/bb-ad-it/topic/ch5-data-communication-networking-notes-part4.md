# ch05-DataCom & Net.- Part 4

# 📘 Data Communication and Networking — Part 4

### Application Layer, Wireless & Mobile, Network Tools (Subtopic 12–14)

**Bangladesh Bank Assistant Director (ICT) | Preliminary MCQ Focus**

> **এই Part-এ যা আছে:** Section 12 (Application Layer Protocols + Master Port Table) → Section 13 (Wireless & Mobile) → Section 14 (Network Commands & Management) → Exam Traps → Quick Revision → **20টি MCQ** → **সম্পূর্ণ Chapter-এর Final Cheat Sheet**
>
> **Source:** নিজের জ্ঞান। মতভেদ ও অনিশ্চিত তথ্যে ⚠️ / "নিশ্চিত নই" দেওয়া হয়েছে।
>
> ⚠️ **Negative marking: প্রতি ভুলে −0.25।** Port number ও command-এর প্রশ্নে সাধারণত ফাঁদ থাকে — সাবধানে পড়ুন।

---

# Section 12: Application Layer Protocols

> **Application layer** = user-কে সরাসরি network service দেয়। TCP/IP-তে এটি OSI-এর Application + Presentation + Session-এর কাজ একত্রে করে।
> **Client-Server:** server সেবা দেয় (সর্বদা চালু), client অনুরোধ করে। **P2P:** প্রতিটি node একই সাথে client ও server (যেমন BitTorrent)।

## 12.1 HTTP & HTTPS

### HTTP (HyperText Transfer Protocol)

- **Port 80**, **TCP**; **Request–Response** মডেল; **Stateless** (প্রতি request স্বাধীন; state ধরে রাখতে **Cookie/Session** ব্যবহৃত)।
- **HTTP/1.0:** non-persistent (প্রতি object-এ নতুন TCP connection); **HTTP/1.1:** **persistent connection default**; **HTTP/2:** binary, **multiplexing**, header compression; **HTTP/3:** **QUIC (UDP)**-এর উপর।

**Methods:**

| Method      | কাজ                                |
| ----------- | ---------------------------------- |
| **GET**     | Resource আনা (data URL-এ)          |
| **POST**    | Data জমা/তৈরি (data body-তে)       |
| **PUT**     | Resource সম্পূর্ণ প্রতিস্থাপন/তৈরি |
| **PATCH**   | আংশিক পরিবর্তন                     |
| **DELETE**  | Resource মুছে ফেলা                 |
| **HEAD**    | শুধু header (body ছাড়া)           |
| **OPTIONS** | সমর্থিত method জানা                |

> **Idempotent:** GET, PUT, DELETE, HEAD; **POST idempotent নয়**।

**Status Code (🔥 অতি গুরুত্বপূর্ণ):**

| Class   | অর্থ             | গুরুত্বপূর্ণ কোড                                                                                                               |
| ------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **1xx** | Informational    | 100 Continue                                                                                                                   |
| **2xx** | **Success**      | **200 OK**, 201 Created, 204 No Content                                                                                        |
| **3xx** | **Redirection**  | **301** Moved Permanently, **302** Found (temporary), **304** Not Modified                                                     |
| **4xx** | **Client error** | **400** Bad Request, **401** Unauthorized, **403** Forbidden, **404** Not Found, 405 Method Not Allowed, 429 Too Many Requests |
| **5xx** | **Server error** | **500** Internal Server Error, **502** Bad Gateway, **503** Service Unavailable, **504** Gateway Timeout                       |

> 🚨 **Trap:** **401** = authentication প্রয়োজন/ব্যর্থ; **403** = পরিচয় জানা, কিন্তু **অনুমতি নেই**। 404 = resource নেই। 5xx = **server**-এর দোষ; 4xx = **client**-এর।

### HTTPS (HTTP Secure)

- **HTTP over TLS** (পূর্বের SSL); **Port 443**, TCP।
- **Confidentiality** (encryption), **Integrity** (hash/MAC), **Authentication** (server **digital certificate — X.509**, CA-স্বাক্ষরিত)।
- TLS handshake-এ **asymmetric (public-key)** দিয়ে key বিনিময়/যাচাই, তারপর **symmetric key** দিয়ে বাকি data encryption (দ্রুত)।
- **SSL deprecated**; বর্তমান **TLS 1.2/1.3**।

> 🚨 **Trap:** HTTPS মানে "সাইট নিরাপদ/বিশ্বাসযোগ্য" নয় — শুধু **সংযোগ encrypted**।

## 12.2 FTP (File Transfer Protocol)

- **TCP**; **দুটি আলাদা connection:** **Control = Port 21**, **Data = Port 20** (active mode-এ)।
- **Out-of-band control** (command ও data আলাদা channel)। Username/password **clear text** (অনিরাপদ)।

| বিষয়                    | **Active Mode**                          | **Passive Mode**                          |
| ------------------------ | ---------------------------------------- | ----------------------------------------- |
| Control connection       | Client → Server **port 21**              | একই                                       |
| Data connection শুরু করে | **Server** (port 20 → client-এর port)    | **Client** (server-এর random high port-এ) |
| Firewall/NAT             | **সমস্যা** (inbound connection client-এ) | **Firewall-friendly** (সব outbound)       |

- **FTPS** = FTP + TLS; **SFTP** = **SSH-এর উপর** (port 22) — ⚠️ FTPS ও SFTP **এক নয়**।
- **TFTP:** **UDP port 69**, সরল, **authentication নেই** (boot/config ফাইলে)।

## 12.3 Email Protocols — SMTP, POP3, IMAP

```mermaid
flowchart LR
    A[Sender<br/>Mail Client] -- "SMTP" --> B[Sender's<br/>Mail Server]
    B -- "SMTP (relay)" --> C[Receiver's<br/>Mail Server]
    C -- "POP3 / IMAP" --> D[Receiver<br/>Mail Client]
```

| Protocol | কাজ                                 | Port (plain) | Port (secure)                                   | বৈশিষ্ট্য                                                                        |
| -------- | ----------------------------------- | ------------ | ----------------------------------------------- | -------------------------------------------------------------------------------- |
| **SMTP** | **Email পাঠানো/relay** (Push)       | **25**       | **587** (submission, STARTTLS), **465** (SMTPS) | Text-ভিত্তিক; মূলত 7-bit ASCII ⇒ attachment-এ **MIME**                           |
| **POP3** | **Email ডাউনলোড** (Pull)            | **110**      | **995**                                         | Server থেকে **নামিয়ে (সাধারণত মুছে)** ফেলে; এক device-এর জন্য; offline পড়া সহজ |
| **IMAP** | **Server-এ রেখে** email পড়া (Pull) | **143**      | **993**                                         | **Folder, flag, multi-device sync**; server-side স্টোরেজ                         |

> 🚨 **Traps:**
>
> - **SMTP = পাঠানো; POP3/IMAP = গ্রহণ/পড়া।**
> - **Port 25 = server-to-server relay**; client-এর submission-এ আধুনিক standard **587**। ⚠️ কিছু বই 25-কেই "SMTP port" বলে — অপশনে শুধু 25 থাকলে সেটিই।
> - **IMAP = multi-device sync**; POP3 = সাধারণত একক device।
> - **MIME** ইমেইলে non-text (ছবি/ফাইল) পাঠানোর extension।
> - সংশ্লিষ্ট নিরাপত্তা: **SPF, DKIM, DMARC** (DNS TXT record-ভিত্তিক, email spoofing প্রতিরোধ)।

## 12.4 DNS (Domain Name System)

- **Domain name ↔ IP address** রূপান্তর (ইন্টারনেটের "ফোনবুক")।
- **Port 53** — **UDP** (সাধারণ query) ও **TCP** (zone transfer, বড় response)।
- **Hierarchical, distributed database।**

```
                 . (Root)
            ┌─────┴──────┬─────────┐
          .com          .org       .bd   ← TLD (Top-Level Domain)
            │                       │
         google.com            .gov.bd / .com.bd / .edu.bd ...  ← Second-level
            │
       www.google.com  (Host / FQDN)
```

**DNS Server প্রকার:** **Root** (13টি root server identity A–M, বহু anycast instance), **TLD server**, **Authoritative server**, **Recursive resolver** (ISP/8.8.8.8)।

| Query         | বর্ণনা                                              |
| ------------- | --------------------------------------------------- |
| **Recursive** | Resolver নিজে পুরো উত্তর খুঁজে client-কে দেয়       |
| **Iterative** | Server রেফারেল (পরবর্তী server-এর ঠিকানা) ফেরত দেয় |

**DNS Record Type (🔥 MCQ):**

| Record    | কাজ                                                             |
| --------- | --------------------------------------------------------------- |
| **A**     | Domain → **IPv4**                                               |
| **AAAA**  | Domain → **IPv6**                                               |
| **CNAME** | **Alias** (এক নাম → আরেক নাম)                                   |
| **MX**    | **Mail exchanger** (email server)                               |
| **NS**    | Domain-এর **name server**                                       |
| **PTR**   | **Reverse lookup** (IP → Domain)                                |
| **SOA**   | Zone-এর **Start of Authority** (প্রশাসনিক তথ্য, serial ইত্যাদি) |
| **TXT**   | Text (SPF/DKIM যাচাই ইত্যাদি)                                   |
| SRV       | Service location                                                |

- **Caching + TTL** — resolver উত্তর সংরক্ষণ করে; **TTL** শেষ হলে মেয়াদোত্তীর্ণ।
- **DNSSEC** → DNS উত্তরের **authenticity ও integrity** (digital signature); encryption নয়।
- **DoT** (DNS over TLS, port 853), **DoH** (DNS over HTTPS, port 443) — গোপনীয়তা বৃদ্ধি।
- **DNS poisoning/cache poisoning** — ভুয়া উত্তর ঢুকিয়ে ব্যবহারকারীকে নকল সাইটে পাঠানো।

> 🇧🇩 **প্রেক্ষাপট:** বাংলাদেশের country-code TLD = **.bd** (যেমন `.com.bd`, `.gov.bd`, `.edu.bd`, `.ac.bd`, `.org.bd`, `.net.bd`)। **.gov.bd** সরকারি প্রতিষ্ঠানের জন্য।

## 12.5 DHCP (Dynamic Host Configuration Protocol)

- Host-কে **স্বয়ংক্রিয়ভাবে** IP, Subnet mask, Default gateway, DNS server ও **lease time** দেয়।
- **UDP**; **Server = Port 67**, **Client = Port 68**।
- Application-layer protocol (BOOTP-এর উত্তরসূরি)।

### DORA প্রক্রিয়া

```mermaid
sequenceDiagram
    participant C as Client (0.0.0.0)
    participant S as DHCP Server
    C->>S: ① DISCOVER (Broadcast 255.255.255.255)
    S->>C: ② OFFER (প্রস্তাবিত IP)
    C->>S: ③ REQUEST (প্রস্তাব গ্রহণের অনুরোধ, broadcast)
    S->>C: ④ ACKNOWLEDGE (নিশ্চিত + lease)
```

| ধাপ             | সংক্ষেপ                          |
| --------------- | -------------------------------- |
| **D**iscover    | Client সার্ভার খোঁজে (broadcast) |
| **O**ffer       | Server IP প্রস্তাব করে           |
| **R**equest     | Client সেই IP চায়               |
| **A**cknowledge | Server নিশ্চিত করে               |

- **Lease renewal:** lease-এর **50% (T1)** সময়ে renew চেষ্টা (unicast); **87.5% (T2)** সময়ে rebinding (broadcast)।
- **DHCP Relay Agent:** ভিন্ন subnet-এ থাকা server-এ broadcast পৌঁছে দেয় (router-এ `ip helper-address`)।
- **DHCP Reservation:** MAC অনুযায়ী নির্দিষ্ট IP বরাদ্দ।
- DHCP server না পেলে → **APIPA (169.254.x.x)**।
- **IPv6-এ DHCPv6/SLAAC**।

> 🚨 **Trap:** DHCP **UDP**; DORA-র **Discover/Request দুটিই সাধারণত broadcast**। **Server port 67, Client port 68** (উল্টো নয়)।

## 12.6 Telnet vs SSH

| বিষয়          | **Telnet**                        | **SSH (Secure Shell)**                       |
| -------------- | --------------------------------- | -------------------------------------------- |
| Port           | **23**                            | **22**                                       |
| নিরাপত্তা      | **Plain text** (password-ও)       | **Encrypted**                                |
| Authentication | Password                          | Password + **Public-key**                    |
| ব্যবহার        | পুরোনো remote terminal, port test | **নিরাপদ remote login**, **SCP/SFTP** tunnel |
| আজকের অবস্থা   | **অনিরাপদ — পরিত্যক্ত**           | **Standard**                                 |

## 12.7 SNMP (Simple Network Management Protocol)

- Network device (router, switch, server) **পর্যবেক্ষণ ও পরিচালনা**।
- **UDP: Port 161** (Agent-কে query), **Port 162** (**Trap/Inform** — agent → manager)।

| উপাদান                                | কাজ                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------- |
| **NMS/Manager**                       | পর্যবেক্ষণকারী কেন্দ্র                                                    |
| **Agent**                             | ব্যবস্থাপিত device-এর software, তথ্য দেয়                                 |
| **MIB** (Management Information Base) | Device-এর তথ্যের **hierarchical database**; প্রতিটি object-এর **OID** আছে |

- **Operations:** **GET, GETNEXT, GETBULK, SET, TRAP, INFORM**।
- **Versions:** **v1/v2c** — **community string** (plain text, দুর্বল); **v3** — **authentication + encryption**।

## 12.8 ICMP ও ARP

### ICMP (Internet Control Message Protocol)

- **Network layer**; **IP protocol number 1**; **কোনো port নেই**, TCP/UDP-র উপর চলে না।
- **কাজ:** error reporting ও diagnostics (error সংশোধন করে না)।

| Message                     | Type |
| --------------------------- | ---- |
| **Echo Reply**              | 0    |
| **Destination Unreachable** | 3    |
| **Redirect**                | 5    |
| **Echo Request**            | 8    |
| **Time Exceeded** (TTL = 0) | 11   |

> `ping` = **Echo Request/Reply**; `traceroute/tracert` = **Time Exceeded** ব্যবহার করে।

### ARP (Address Resolution Protocol)

- **IP address → MAC address** জানা। **একই LAN-এর ভেতরে** কাজ করে।
- **ARP Request = Broadcast** ("এই IP কার?"); **ARP Reply = Unicast** (MAC জানিয়ে)।
- **ARP Cache** — আগের উত্তর সংরক্ষণ। **Gratuitous ARP**, **Proxy ARP** ধারণাও আছে।
- **ARP Spoofing/Poisoning** — ভুয়া ARP reply দিয়ে MITM আক্রমণ।
- **RARP:** MAC → IP (পুরোনো; BOOTP/DHCP দিয়ে প্রতিস্থাপিত)।
- ⚠️ ARP-এর layer: Layer 2/3 মাঝামাঝি — সাধারণত **Network (Internet) layer**; IPv6-এ **NDP** নেয়।

> 🚨 **Trap:** Router **ভিন্ন network**-এর জন্য **default gateway-র MAC** খোঁজে (গন্তব্যের নয়) — ARP **router পার করে না**।

## 12.9 🔥 Master Port Table (সবচেয়ে গুরুত্বপূর্ণ)

| Protocol                            | Port                                              | Transport                             | মন্তব্য              |
| ----------------------------------- | ------------------------------------------------- | ------------------------------------- | -------------------- |
| **FTP**                             | **20 (data), 21 (control)**                       | TCP                                   | —                    |
| **SSH / SFTP / SCP**                | **22**                                            | TCP                                   | নিরাপদ               |
| **Telnet**                          | **23**                                            | TCP                                   | অনিরাপদ              |
| **SMTP**                            | **25** (relay), **587** (submission), 465 (SMTPS) | TCP                                   | —                    |
| **DNS**                             | **53**                                            | **UDP** (query) + TCP (zone transfer) | —                    |
| **DHCP**                            | **67 (server), 68 (client)**                      | **UDP**                               | —                    |
| **TFTP**                            | **69**                                            | **UDP**                               | —                    |
| **HTTP**                            | **80**                                            | TCP                                   | 8080 = বিকল্প        |
| **POP3**                            | **110**                                           | TCP                                   | Secure: 995          |
| **NTP**                             | **123**                                           | **UDP**                               | সময় সমন্বয়         |
| **IMAP**                            | **143**                                           | TCP                                   | Secure: 993          |
| **SNMP**                            | **161 (query), 162 (trap)**                       | **UDP**                               | —                    |
| **LDAP**                            | **389** (LDAPS 636)                               | TCP/UDP                               | Directory            |
| **HTTPS**                           | **443**                                           | TCP (QUIC-এ UDP)                      | —                    |
| **SMB**                             | **445**                                           | TCP                                   | Windows file sharing |
| **Syslog**                          | **514**                                           | UDP                                   | Log                  |
| **RIP**                             | **520**                                           | UDP                                   | —                    |
| **BGP**                             | **179**                                           | TCP                                   | —                    |
| **RDP**                             | **3389**                                          | TCP                                   | Remote Desktop       |
| MySQL / PostgreSQL / MSSQL / Oracle | 3306 / 5432 / 1433 / 1521                         | TCP                                   | Database             |
| **ICMP**                            | — (port নেই)                                      | IP proto **1**                        | —                    |
| **OSPF**                            | —                                                 | IP proto **89**                       | —                    |

---

# Section 13: Wireless & Mobile Communication

## 13.1 Wi-Fi (IEEE 802.11)

| Standard     | Wi-Fi নাম        | সাল   | Frequency                  | সর্বোচ্চ গতি (তাত্ত্বিক) | প্রযুক্তি                                 |
| ------------ | ---------------- | ----- | -------------------------- | ------------------------ | ----------------------------------------- |
| **802.11**   | —                | 1997  | 2.4 GHz                    | 2 Mbps                   | DSSS/FHSS                                 |
| **802.11b**  | —                | 1999  | **2.4 GHz**                | **11 Mbps**              | DSSS                                      |
| **802.11a**  | —                | 1999  | **5 GHz**                  | **54 Mbps**              | OFDM                                      |
| **802.11g**  | —                | 2003  | **2.4 GHz**                | **54 Mbps**              | OFDM                                      |
| **802.11n**  | **Wi-Fi 4**      | 2009  | **2.4 ও 5 GHz**            | **600 Mbps**             | **MIMO**, 40 MHz channel                  |
| **802.11ac** | **Wi-Fi 5**      | 2013  | **5 GHz**                  | **~3.5–6.9 Gbps**        | MU-MIMO (downlink), 160 MHz, 256-QAM      |
| **802.11ax** | **Wi-Fi 6 / 6E** | 2019  | 2.4/5 GHz (**6E: +6 GHz**) | **~9.6 Gbps**            | **OFDMA**, MU-MIMO (UL+DL), TWT, 1024-QAM |
| **802.11be** | **Wi-Fi 7**      | ~2024 | 2.4/5/6 GHz                | **~46 Gbps**             | 320 MHz, **MLO**, 4096-QAM                |

> ⚠️ গতির সংখ্যা **তাত্ত্বিক সর্বোচ্চ**; বইভেদে ac-র মান ভিন্ন হতে পারে (3.46/6.93 Gbps)। বাস্তবে অনেক কম।

**মনে রাখার বিষয়:**

- **802.11b ও g = 2.4 GHz; 802.11a = শুধু 5 GHz; 802.11n = dual-band; 802.11ac = শুধু 5 GHz।**
- **2.4 GHz** — range বেশি, দেয়াল ভালো ভেদ করে, **interference বেশি** (Bluetooth, microwave oven)। **5 GHz** — গতি বেশি, range কম।
- **2.4 GHz-এ non-overlapping channel: 1, 6, 11** (প্রতিটি 20 MHz)।
- **MAC protocol: CSMA/CA**; **Wi-Fi Alliance** পণ্য সার্টিফিকেশন দেয়।

**Wi-Fi পরিভাষা:**

| শব্দ                     | অর্থ                                                  |
| ------------------------ | ----------------------------------------------------- |
| **SSID**                 | Network-এর নাম                                        |
| **BSSID**                | AP-র MAC address                                      |
| **BSS / ESS**            | একটি AP-র সেবা এলাকা / একাধিক AP-র সম্মিলিত (roaming) |
| **Infrastructure mode**  | AP-র মাধ্যমে যোগাযোগ                                  |
| **Ad-hoc (IBSS)**        | AP ছাড়া device-to-device                             |
| **AP / Wireless Router** | Wired ↔ Wireless সংযোগ                                |

### Wi-Fi Security

| Standard | Encryption                                         | অবস্থা                                                                                      |
| -------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **WEP**  | RC4 (দুর্বল IV)                                    | ❌ **সম্পূর্ণ ভঙ্গুর**                                                                      |
| **WPA**  | **TKIP** (RC4-ভিত্তিক)                             | ❌ অচল                                                                                      |
| **WPA2** | **AES-CCMP** (IEEE **802.11i**)                    | ✔ বহুল ব্যবহৃত; PSK-তে dictionary attack-ঝুঁকি                                              |
| **WPA3** | **AES (GCM/CCMP)**, **SAE (Dragonfly)** হ্যান্ডশেক | ✔ **সর্বশেষ, সবচেয়ে নিরাপদ**; **forward secrecy**, Protected Management Frames বাধ্যতামূলক |

- **WPA2/3-Personal** = **PSK/SAE** (পাসওয়ার্ড); **Enterprise** = **802.1X + RADIUS**।
- **WPS** দুর্বল (PIN আক্রমণ) — বন্ধ রাখা ভালো।
  > 🚨 **Trap:** WEP < WPA < WPA2 < **WPA3**। **WPA2 = AES-CCMP; WPA = TKIP।**

### Spread Spectrum

- **FHSS** (Frequency Hopping — Bluetooth), **DSSS** (Direct Sequence — 802.11b, CDMA), **OFDM** (a/g/n/ac), **OFDMA** (Wi-Fi 6, 4G/5G)।

## 13.2 Short-Range Wireless

### Bluetooth (IEEE 802.15.1)

- **2.4 GHz ISM**, **FHSS** (প্রায় 1600 hop/s), classic-এ **79 channel (1 MHz)**।
- **Piconet:** **1 Master + সর্বোচ্চ 7 active Slave** (মোট 8 active)। **Scatternet:** একাধিক piconet-এর সংযোগ।
- **Range class:** Class 1 ≈ **100 m**, Class 2 ≈ **10 m** (সবচেয়ে সাধারণ), Class 3 ≈ **1 m**।
- **Bluetooth Low Energy (BLE, v4.0+)** — কম শক্তি (IoT, wearable); **v5.0** — বেশি range/গতি।

### NFC (Near Field Communication)

- **13.56 MHz**, **~4 cm পর্যন্ত** (খুব কাছে); **contactless payment, tap-to-pay, ID card**।
- Passive ও active মোড; **নিরাপত্তা:** কম দূরত্বই একটি সুরক্ষা।

### RFID (Radio Frequency Identification)

- **Tag (passive/active) + Reader**; passive tag-এ **ব্যাটারি নেই** (reader-এর শক্তিতে চলে)।
- Band: **LF (125–134 kHz), HF (13.56 MHz), UHF (860–960 MHz)**। ব্যবহার: inventory, টোল, access card।
- **NFC = RFID-এর HF (13.56 MHz) উপসেট, দ্বিমুখী।**

### Zigbee (IEEE 802.15.4)

- **কম শক্তি, কম গতি (250 kbps)**, **mesh** সমর্থন; **2.4 GHz** (এবং 868/915 MHz); **IoT, smart home**।
- তুলনা: **LoRa/LoRaWAN** — দীর্ঘ দূরত্ব, অতি কম শক্তি IoT।

| প্রযুক্তি | Range           | গতি                 | Frequency   |
| --------- | --------------- | ------------------- | ----------- |
| NFC       | ~4 cm           | কম (≤ 424 kbps)     | 13.56 MHz   |
| Bluetooth | ~10 m (class 2) | ~1–3 Mbps (classic) | 2.4 GHz     |
| Zigbee    | ~10–100 m       | 250 kbps            | 2.4 GHz     |
| Wi-Fi     | ~50–100 m       | অনেক বেশি           | 2.4/5/6 GHz |

## 13.3 Cellular Network — মূল ধারণা

- **Cell** = একটি **Base Station (BTS)**-এর কভারেজ এলাকা (তাত্ত্বিকভাবে hexagon)।
- **Frequency Reuse:** দূরের cell-এ একই frequency পুনর্ব্যবহার ⇒ capacity বাড়ে।

```
Cluster size  N = i² + ij + j²   (i, j অ-ঋণাত্মক পূর্ণসংখ্যা)
সম্ভাব্য N = 1, 3, 4, 7, 9, 12 …   (সবচেয়ে প্রচলিত 7; i=2, j=1 ⇒ 4+2+1 = 7)
প্রতি cell-এ channel = মোট channel ÷ N
```

- **Handoff/Handover:** চলমান user এক cell থেকে অন্য cell-এ গেলে call অক্ষুণ্ণ রাখা। **Hard** (আগে ছিঁড়ে তারপর জোড়া) vs **Soft** (আগে জুড়ে তারপর ছেঁড়া — CDMA)।
- **Cell splitting, Sectoring** — capacity বাড়ানোর কৌশল।
- **GSM নেটওয়ার্ক উপাদান:** **MS** (মোবাইল), **BTS**, **BSC**, **MSC**, **HLR/VLR** (গ্রাহক তথ্য), **EIR** (IMEI), **AuC** (authentication)।

## 13.4 Mobile Generations (1G → 5G) — 🔥

| Gen       | সময়  | প্রযুক্তি/Standard                   | Access                       | ডেটা                                              | মূল বৈশিষ্ট্য                                                |
| --------- | ----- | ------------------------------------ | ---------------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| **1G**    | 1980s | **AMPS**                             | **FDMA**                     | —                                                 | **Analog**, শুধু voice                                       |
| **2G**    | 1990s | **GSM**, **CDMA (IS-95)**            | **TDMA/FDMA**, CDMA          | ~9.6–14.4 kbps                                    | **Digital**, voice + **SMS**, SIM                            |
| **2.5G**  | —     | **GPRS**                             | —                            | ~114 kbps তাত্ত্বিক                               | **Packet switching** শুরু                                    |
| **2.75G** | —     | **EDGE**                             | —                            | ~384 kbps                                         | GPRS-এর উন্নত রূপ                                            |
| **3G**    | 2000s | **UMTS/WCDMA, CDMA2000**             | **WCDMA**                    | **~2 Mbps** (HSPA: ১৪ Mbps+)                      | Mobile internet, video call                                  |
| **4G**    | 2010s | **LTE, LTE-Advanced, WiMAX 802.16m** | **OFDMA (DL), SC-FDMA (UL)** | **100 Mbps – 1 Gbps** (IMT-Advanced)              | **All-IP, packet-switched**; voice = **VoLTE**               |
| **5G**    | 2019+ | **NR (New Radio)**                   | OFDMA                        | **~20 Gbps peak (ITU লক্ষ্য)**; latency **~1 ms** | **eMBB, URLLC, mMTC**; network slicing; mmWave; massive MIMO |

> ⚠️ **মতভেদ:** গতির সংখ্যা তাত্ত্বিক/প্রচারিত; বইভেদে ভিন্ন। **LTE** কে কড়া ITU সংজ্ঞায় "3.9G" বলা হয়, বাজারে 4G নামে পরিচিত।

**5G-র তিন use case:**

- **eMBB** — Enhanced Mobile Broadband (অতি-দ্রুত গতি)।
- **URLLC** — Ultra-Reliable Low-Latency (self-driving, remote surgery)।
- **mMTC** — Massive Machine-Type Communication (বিপুল IoT, ~10⁶ device/km²)।

**5G Spectrum:** Low-band (<1 GHz — বিস্তৃত কভারেজ), **Mid-band (sub-6 GHz, যেমন 3.5 GHz)**, **High-band mmWave (24 GHz+ — অতি-দ্রুত, কম range)**। **NSA** (LTE core-এর সাহায্যে) vs **SA** (নিজস্ব 5G core)।

### GSM vs CDMA

| বিষয়              | **GSM**                             | **CDMA**                            |
| ------------------ | ----------------------------------- | ----------------------------------- |
| Access             | **TDMA + FDMA**                     | **Code Division** (spread spectrum) |
| Channel            | 200 kHz, প্রতি carrier-এ 8 timeslot | **1.25 MHz** (পুরো band শেয়ার)     |
| SIM                | **আছে** (SIM-ভিত্তিক)               | মূলত handset-ভিত্তিক (পরে R-UIM)    |
| Handoff            | Hard                                | **Soft**                            |
| ব্যাপ্তি           | **বিশ্বব্যাপী প্রধান** (ETSI)       | Qualcomm; কম প্রচলিত                |
| Frequency (সাধারণ) | 900 / 1800 MHz                      | 800/1900 MHz                        |

## 13.5 Satellite Communication (পূর্ব-আলোচনার সম্প্রসারণ)

| কক্ষপথ  | উচ্চতা          | বৈশিষ্ট্য                                                                     | উদাহরণ                          |
| ------- | --------------- | ----------------------------------------------------------------------------- | ------------------------------- |
| **LEO** | ~160–2000 km    | **কম delay**, অনেক satellite লাগে                                             | **Starlink** (~550 km), Iridium |
| **MEO** | ~2000–35,786 km | মাঝামাঝি                                                                      | **GPS** (~20,200 km)            |
| **GEO** | **~35,786 km**  | পৃথিবীর সাথে **স্থির**; ~3টি satellite প্রায় সারা বিশ্ব ঢাকে; **বেশি delay** | **Bangabandhu Satellite-1**     |

- **VSAT:** ছোট ভূ-কেন্দ্র; ব্যাংকের দূরবর্তী শাখা/ATM সংযোগে ব্যবহৃত হতে পারে।
- **GPS:** ন্যূনতম **4টি satellite** দরকার (3D position + সময় সংশোধন)।
- **Uplink > Downlink frequency** (সাধারণত uplink-এর frequency বেশি)।

> 🇧🇩 **প্রেক্ষাপট:** **Bangabandhu Satellite-1 (BS-1)** — বাংলাদেশের **প্রথম geostationary যোগাযোগ উপগ্রহ**, উৎক্ষেপণ **11 মে 2018**, **40টি transponder** (Ku ও C-band); পরিচালনা **BSCL (Bangladesh Satellite Company Limited)**। ⚠️ **Starlink**-এর বাংলাদেশে সেবা চালুর সর্বশেষ অবস্থা **নিশ্চিত নই** — পরীক্ষার আগে যাচাই করুন।

## 13.6 WiMAX

- **IEEE 802.16**; **Worldwide Interoperability for Microwave Access**; **Wireless MAN** প্রযুক্তি।
- **802.16d (Fixed)** ও **802.16e (Mobile WiMAX)**।
- **Range:** দৃষ্টিসীমায় **~50 km** পর্যন্ত (তাত্ত্বিক); mobile-এ ~5–15 km। **গতি:** তাত্ত্বিক ~70 Mbps পর্যন্ত। **OFDM/OFDMA**।
- **Last-mile broadband** (DSL/cable বিকল্প) ও backhaul-এ ব্যবহৃত।
- **WiMAX vs Wi-Fi:** WiMAX = **MAN**, বেশি দূরত্ব, **QoS** শক্তিশালী, licensed বা unlicensed spectrum; Wi-Fi = **LAN**, স্বল্প দূরত্ব।
  > 🇧🇩 বাংলাদেশে WiMAX অপারেটর ছিল (যেমন **Banglalion, Qubee**); এখনকার সেবা-অবস্থা **নিশ্চিত নই**।

## 13.7 🇧🇩 বাংলাদেশের মোবাইল ও MFS প্রেক্ষাপট

- **নিয়ন্ত্রক সংস্থা:** **BTRC (Bangladesh Telecommunication Regulatory Commission)**।
- **মোবাইল অপারেটর:** **Grameenphone, Robi, Banglalink, Teletalk** (Teletalk রাষ্ট্রীয় মালিকানাধীন)।
- **3G** — 2012–2013 থেকে (Teletalk আগে, বাকিরা 2013-এ); **4G (LTE)** — **2018**-এর শুরুতে বাণিজ্যিকভাবে চালু। ⚠️ **5G**-র বাণিজ্যিক চালুর সর্বশেষ অবস্থা **নিশ্চিত নই** — সর্বশেষ সংবাদ যাচাই করুন।
- **MFS (Mobile Financial Services):** **bKash, Nagad, Rocket, Upay** ইত্যাদি; **নিয়ন্ত্রক: Bangladesh Bank**। **USSD** (যেমন bKash `*247#`, Nagad `*167#`) feature phone-এও চলে — USSD **GSM signaling channel**-এর উপর session-ভিত্তিক, ইন্টারনেট ছাড়াই কাজ করে।
- **MFS সুরক্ষা:** PIN/OTP, **TLS**, **SIM-swap/SIM-clone ঝুঁকি** — কেন্দ্রীয় ব্যাংকের নির্দেশিকা অনুযায়ী ব্যবস্থাপনা।

---

# Section 14: Network Commands & Management

## 14.1 গুরুত্বপূর্ণ Command

| Command                                              | কাজ                                                               | প্রয়োজনীয় option                                                                                           |
| ---------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **ping**                                             | **ICMP Echo** দিয়ে সংযোগ/reachability ও **RTT** পরীক্ষা          | `-t` (Windows, ক্রমাগত), `-n` (Windows, সংখ্যা), `-c` (Linux, সংখ্যা), `-l` (Windows, size), `-4/-6`         |
| **tracert** (Windows) / **traceroute** (Linux/macOS) | Destination-এ **কোন কোন router (hop) দিয়ে** যায়                 | max hop default **30**                                                                                       |
| **pathping** (Windows)                               | ping + tracert + hop-ভিত্তিক **packet loss statistics**           | —                                                                                                            |
| **ipconfig** (Windows)                               | IP configuration দেখা                                             | `/all` (MAC, DHCP, DNS), **`/release`**, **`/renew`**, **`/flushdns`**, `/displaydns`                        |
| **ifconfig** / **ip addr** (Linux)                   | Interface config (`ip` আধুনিক)                                    | —                                                                                                            |
| **netstat**                                          | সক্রিয় **connection, listening port, routing table, statistics** | `-a` (সব), `-n` (numeric), `-o` (PID), `-b` (exe), **`-r`** (routing table), **`-s`** (protocol stats), `-e` |
| **nslookup**                                         | **DNS query** করে name↔IP যাচাই                                   | `set type=MX/NS/A`, `server <ip>` (Linux-এ **dig**)                                                          |
| **arp -a**                                           | **ARP cache** দেখা (IP↔MAC)                                       | `-d` (মোছা), `-s` (static)                                                                                   |
| **route print** / `route -n`                         | **Routing table** দেখা/পরিবর্তন                                   | `route add`                                                                                                  |
| **hostname / getmac**                                | Host নাম / MAC দেখা                                               | —                                                                                                            |
| **telnet / nc / Test-NetConnection**                 | নির্দিষ্ট **port** খোলা কি না পরীক্ষা                             | —                                                                                                            |
| **whois**                                            | Domain নিবন্ধনের তথ্য                                             | —                                                                                                            |
| **nmap**                                             | **Port scanner** (security audit)                                 | —                                                                                                            |
| **Wireshark / tcpdump**                              | **Packet sniffer/analyzer**                                       | NIC **promiscuous mode**                                                                                     |
| **iperf**                                            | Bandwidth/throughput পরীক্ষা                                      | —                                                                                                            |

### Command-এর কার্যপ্রণালী (গভীরে)

**ping:**

- ICMP **Echo Request (type 8)** → **Echo Reply (type 0)**; উত্তরে **TTL** ও **time (ms)** দেখায়।
- **"Request timed out"** = উত্তর আসেনি (ফিল্টার/ডাউন)। **"Destination host unreachable"** = কোনো router/local host বলছে পথ নেই।

**tracert/traceroute:**

- **TTL = 1, 2, 3…** ক্রমে বাড়িয়ে packet পাঠায়; প্রতিটি router TTL = 0 হলে **ICMP Time Exceeded** ফেরত দেয় ⇒ hop শনাক্ত।
- ⚠️ **Windows `tracert` = ICMP Echo probe;** **Linux `traceroute` = ডিফল্ট UDP probe** (উচ্চ port)। (Linux-এ `-I` দিলে ICMP)।
- ধীরগতির hop (`* * *` = সাড়া নেই/ফিল্টার্ড) চিহ্নিত করতে সাহায্য করে।

### 🔧 Troubleshooting ধাপ (Bottom-up)

```
1. ping 127.0.0.1         → নিজের TCP/IP stack ঠিক আছে?        (Loopback)
2. ping <নিজের IP>        → NIC/IP configuration ঠিক আছে?
3. ping <Default Gateway> → LAN সংযোগ ঠিক আছে?
4. ping <Remote IP, যেমন 8.8.8.8> → Internet (routing) ঠিক আছে?
5. ping <domain>          → DNS কাজ করছে? (ব্যর্থ হলে nslookup)
```

> **IP দিয়ে ping সফল, কিন্তু domain নাম দিয়ে ব্যর্থ ⇒ DNS সমস্যা।**

### দ্রুত "কোনটি ব্যবহার করব?" তালিকা

| উদ্দেশ্য               | Command                            |
| ---------------------- | ---------------------------------- |
| Destination-এর পথ দেখা | **tracert**                        |
| DNS ঠিক কি না          | **nslookup**                       |
| কোন port খোলা/শুনছে    | **netstat -an**                    |
| IP-র MAC কী            | **arp -a**                         |
| DHCP-তে নতুন IP        | **ipconfig /release** → **/renew** |
| DNS cache মোছা         | **ipconfig /flushdns**             |
| নিজের MAC/DNS/DHCP     | **ipconfig /all**                  |
| Routing table          | **route print / netstat -r**       |

## 14.2 Network Management

### FCAPS (ISO Network Management Model)

| অক্ষর | Area              | কাজ                                       |
| ----- | ----------------- | ----------------------------------------- |
| **F** | **Fault**         | ত্রুটি শনাক্ত, বিচ্ছিন্ন, সমাধান          |
| **C** | **Configuration** | Device কনফিগারেশন ও পরিবর্তন ব্যবস্থাপনা  |
| **A** | **Accounting**    | ব্যবহার পরিমাপ ও বিলিং/হিসাব              |
| **P** | **Performance**   | Throughput, delay, utilization পর্যবেক্ষণ |
| **S** | **Security**      | অ্যাক্সেস নিয়ন্ত্রণ ও সুরক্ষা            |

- **SNMP** (Manager–Agent–MIB) ইতোমধ্যে 12.7-এ আলোচিত। **Syslog** (UDP 514) — কেন্দ্রীয় log; **NetFlow/IPFIX** — traffic প্রবাহ বিশ্লেষণ।
- **Monitoring tools:** Nagios, Zabbix, PRTG, SolarWinds, Wireshark ইত্যাদি।
- **Baseline** (স্বাভাবিক আচরণ) নির্ধারণ ⇒ অস্বাভাবিকতা ধরা সহজ। **SLA** = সেবার মান-চুক্তি।

## 14.3 Firewall, IDS/IPS ও নিরাপত্তা (সংক্ষেপে)

| Firewall প্রকার         | কাজ                                                             |
| ----------------------- | --------------------------------------------------------------- |
| **Packet-filtering**    | L3/L4 — IP/port/protocol দেখে ACL দিয়ে অনুমতি/বাধা             |
| **Stateful inspection** | Connection-এর **অবস্থা (state)** ট্র্যাক করে                    |
| **Application/Proxy**   | L7 — নির্দিষ্ট application-এর বিষয়বস্তু পরীক্ষা                |
| **NGFW**                | Stateful + deep packet inspection + IPS + application-awareness |

- **DMZ (Demilitarized Zone):** ইন্টারনেট-মুখী server (web/mail) রাখার আলাদা অঞ্চল — অভ্যন্তরীণ LAN-কে সুরক্ষিত রেখে।

| বিষয়   | **IDS** (Intrusion **Detection**)                          | **IPS** (Intrusion **Prevention**)              |
| ------- | ---------------------------------------------------------- | ----------------------------------------------- |
| অবস্থান | সাধারণত **passive** (traffic-এর অনুলিপি দেখে, out-of-band) | **Inline** (traffic-এর পথে)                     |
| কাজ     | **শনাক্ত + সতর্কবার্তা (alert)**                           | **শনাক্ত + স্বয়ংক্রিয়ভাবে বাধা (block/drop)** |
| ঝুঁকি   | আক্রমণ আটকায় না                                           | False positive-এ বৈধ traffic আটকাতে পারে        |
| পদ্ধতি  | **Signature-based**, **Anomaly-based**                     | একই                                             |
| প্রকার  | **NIDS/NIPS** (network), **HIDS/HIPS** (host)              | —                                               |

- **VPN:** **IPsec** (**AH = protocol 51, ESP = protocol 50**, **IKE = UDP 500**, NAT-T = UDP 4500) বা SSL/TLS VPN।
- **Honeypot** — আক্রমণকারীকে প্রলুব্ধ করে আচরণ পর্যবেক্ষণের ফাঁদ।

> 🇧🇩 **প্রেক্ষাপট (ব্যাংকিং নিরাপত্তা):** ব্যাংকিং নেটওয়ার্কে **network segmentation (VLAN/DMZ)**, **firewall + IDS/IPS**, **SIEM/log monitoring**, **VPN/TLS**, ও **নিয়মিত patching** মূল প্রতিরক্ষা-স্তর। **2016 সালে Bangladesh Bank-এর SWIFT সংক্রান্ত সাইবার-হিস্ট (প্রায় $81 মিলিয়ন ক্ষতি)** এই ধরনের সুরক্ষা ও পর্যবেক্ষণের গুরুত্ব তুলে ধরেছে। Bangladesh Bank ব্যাংকগুলোর জন্য **ICT Security Guideline** জারি করেছে (⚠️ বর্তমান সংস্করণ নম্বর নিশ্চিত নই)।

---

# ⚠️ Common Confusions & Exam Traps (সারসংক্ষেপ)

1. **HTTP = 80, HTTPS = 443; FTP = 20/21; SSH = 22; Telnet = 23; SMTP = 25; DNS = 53; POP3 = 110; IMAP = 143; SNMP = 161/162; DHCP = 67/68।**
2. **DNS = UDP (query), TCP (zone transfer); DHCP = UDP; SNMP = UDP; BGP = TCP।**
3. **SMTP পাঠায়; POP3/IMAP গ্রহণ করে।** IMAP = server-এ রাখে, multi-device sync।
4. **SMTP Port 25 (relay) vs 587 (submission)।**
5. **Telnet plain text; SSH encrypted।**
6. **FTP Active: server port 20 থেকে data connection শুরু করে; Passive: client শুরু করে।**
7. **DHCP: Server 67, Client 68; DORA।**
8. **DNS: A = IPv4, AAAA = IPv6, MX = mail, CNAME = alias, PTR = reverse, NS = name server।**
9. **HTTP 401 ≠ 403; 4xx = client, 5xx = server।**
10. **ICMP = Network layer, port নেই, IP proto 1; ARP = IP→MAC, broadcast request।**
11. **802.11a = 5 GHz; b/g = 2.4 GHz; n = dual; ac = 5 GHz; ax = Wi-Fi 6।**
12. **WEP < WPA (TKIP) < WPA2 (AES-CCMP) < WPA3 (SAE)।**
13. **Bluetooth: FHSS, 2.4 GHz, piconet = 1 master + 7 active slave।**
14. **NFC = 13.56 MHz, ~4 cm।**
15. **GSM = TDMA+FDMA; CDMA = spread spectrum; 4G = All-IP (OFDMA); 5G = NR, eMBB/URLLC/mMTC।**
16. **GEO = 35,786 km; GPS = MEO, ≥4 satellite।**
17. **tracert (Windows, ICMP) vs traceroute (Linux, UDP)।**
18. **ipconfig /release + /renew = DHCP; /flushdns = DNS cache।**
19. **IDS = শুধু alert; IPS = inline block।**
20. **IP দিয়ে ping সফল কিন্তু নাম দিয়ে ব্যর্থ ⇒ DNS সমস্যা।**

---

# 🧠 Quick Revision & Memory Tricks

| বিষয়             | Trick                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| Port ক্রম (20→25) | **F**TP 20/21 → **S**SH 22 → **T**elnet 23 → **S**MTP 25 ("**F**ast **S**tudents **T**ake **S**ums") |
| মেইল পোর্ট        | **S**MTP 25, **P**OP 11**0**, **I**MAP 14**3**                                                       |
| Secure port       | 443 (HTTPS), 993 (IMAPS), 995 (POP3S), 465/587 (SMTP), 22 (SSH)                                      |
| DHCP              | **DORA** = Discover, Offer, Request, Acknowledge; **67 সার্ভার, 68 ক্লায়েন্ট**                      |
| FCAPS             | **F**ault, **C**onfiguration, **A**ccounting, **P**erformance, **S**ecurity                          |
| Wi-Fi gen         | b/g = 2.4; **a = 5**; **n = 2.4+5 (Wi-Fi 4)**; **ac = 5 (Wi-Fi 5)**; **ax = Wi-Fi 6**                |
| Mobile gen        | 1G Analog → 2G Digital/SMS → 3G Data → 4G **IP/LTE** → 5G **NR**                                     |
| IDS vs IPS        | **D**etection = **D**ekhe (শুধু দেখে); **P**revention = **P**athe-ই আটকায়                           |
| Troubleshooting   | **Loopback → নিজের IP → Gateway → Remote IP → DNS**                                                  |
| Bluetooth         | **B**lue = **7** slave + 1 master                                                                    |

---

# 📝 Important MCQs (20টি)

> **Difficulty:** Easy (Q1–6) | Medium (Q7–14) | Tricky (Q15–20)
> **Answer distribution:** ক = 5, খ = 5, গ = 5, ঘ = 5

### Q1. HTTPS-এর default port কত? _(Easy)_

- ক) 443
- খ) 80
- গ) 8080
- ঘ) 21

**✅ উত্তর: ক) 443**
**ব্যাখ্যা:** HTTPS = HTTP over TLS, port 443। **খ** ভুল — HTTP। **গ** ভুল — বিকল্প HTTP proxy/alt port। **ঘ** ভুল — FTP control।

---

### Q2. DNS-এর প্রধান কাজ কী? _(Easy)_

- ক) IP address থেকে MAC address বের করা
- খ) Host-কে স্বয়ংক্রিয় IP দেওয়া
- গ) Domain name থেকে IP address বের করা
- ঘ) Email পাঠানো

**✅ উত্তর: গ) Domain name থেকে IP address বের করা**
**ব্যাখ্যা:** DNS name↔IP রূপান্তর করে। **ক** ভুল — ARP। **খ** ভুল — DHCP। **ঘ** ভুল — SMTP।

---

### Q3. Email **পাঠানো (send/relay)**-এর জন্য কোন protocol ব্যবহৃত হয়? _(Easy)_

- ক) POP3
- খ) SMTP
- গ) IMAP
- ঘ) FTP

**✅ উত্তর: খ) SMTP**
**ব্যাখ্যা:** SMTP = Simple Mail Transfer Protocol (push)। **ক, গ** ভুল — এগুলো email গ্রহণ/পড়ার protocol। **ঘ** ভুল — ফাইল ট্রান্সফারের।

---

### Q4. DHCP-র **DORA** প্রক্রিয়ার সঠিক পূর্ণরূপ কোনটি? _(Easy)_

- ক) Detect, Offer, Request, Accept
- খ) Discover, Offer, Reply, Allocate
- গ) Discover, Obtain, Request, Acknowledge
- ঘ) Discover, Offer, Request, Acknowledge

**✅ উত্তর: ঘ) Discover, Offer, Request, Acknowledge**
**ব্যাখ্যা:** DORA = Discover → Offer → Request → Acknowledge। **ক, খ, গ** ভুল — শব্দগুলো মূল ধাপের নাম নয়।

---

### Q5. SSH (Secure Shell)-এর default port কত? _(Easy)_

- ক) 23
- খ) 22
- গ) 21
- ঘ) 25

**✅ উত্তর: খ) 22**
**ব্যাখ্যা:** SSH = TCP 22। **ক** ভুল — Telnet। **গ** ভুল — FTP control। **ঘ** ভুল — SMTP।

---

### Q6. Destination-এ পৌঁছাতে packet কোন কোন router (hop) পার হয়ে যায় তা দেখতে Windows-এ কোন command ব্যবহৃত হয়? _(Easy)_

- ক) ping
- খ) ipconfig
- গ) tracert
- ঘ) nslookup

**✅ উত্তর: গ) tracert**
**ব্যাখ্যা:** tracert প্রতিটি hop দেখায়। **ক** ভুল — শুধু reachability/RTT। **খ** ভুল — IP config। **ঘ** ভুল — DNS query।

---

### Q7. কোন DNS record একটি domain-এর **mail server** নির্দেশ করে? _(Medium)_

- ক) A
- খ) CNAME
- গ) PTR
- ঘ) MX

**✅ উত্তর: ঘ) MX**
**ব্যাখ্যা:** MX = Mail Exchanger। **ক** ভুল — IPv4 address। **খ** ভুল — alias। **গ** ভুল — reverse lookup।

---

### Q8. কোন protocol email server-এ রেখে একাধিক device থেকে একই mailbox sync করার সুবিধা দেয়? _(Medium)_

- ক) IMAP
- খ) POP3 (default আচরণ)
- গ) SMTP
- ঘ) TFTP

**✅ উত্তর: ক) IMAP**
**ব্যাখ্যা:** IMAP server-side folder ও multi-device sync সমর্থন করে। **খ** ভুল — POP3 সাধারণত ডাউনলোড করে নামিয়ে নেয়। **গ** ভুল — SMTP শুধু পাঠায়। **ঘ** ভুল — TFTP ফাইল ট্রান্সফার।

---

### Q9. FTP-র **control connection**-এর default port কোনটি? _(Medium)_

- ক) 20
- খ) 23
- গ) 21
- ঘ) 69

**✅ উত্তর: গ) 21**
**ব্যাখ্যা:** FTP control = 21; data = 20 (active mode)। **ক** ভুল — data port। **খ** ভুল — Telnet। **ঘ** ভুল — TFTP (UDP)।

---

### Q10. SNMP **Trap** message সাধারণত manager কোন port-এ গ্রহণ করে? _(Medium)_

- ক) UDP 161
- খ) UDP 162
- গ) TCP 161
- ঘ) TCP 162

**✅ উত্তর: খ) UDP 162**
**ব্যাখ্যা:** Trap/Inform → manager-এর UDP 162; query → agent-এর UDP 161। **ক** ভুল — agent-এর query port। **গ, ঘ** ভুল — SNMP সাধারণত UDP।

---

### Q11. কোন Wi-Fi standard **শুধুমাত্র 5 GHz** band-এ কাজ করে এবং তাত্ত্বিক সর্বোচ্চ গতি 54 Mbps? _(Medium)_

- ক) 802.11b
- খ) 802.11a
- গ) 802.11g
- ঘ) 802.11n

**✅ উত্তর: খ) 802.11a**
**ব্যাখ্যা:** 802.11a = 5 GHz, 54 Mbps, OFDM। **ক** ভুল — 2.4 GHz, 11 Mbps। **গ** ভুল — 2.4 GHz-এ 54 Mbps। **ঘ** ভুল — dual-band, 600 Mbps পর্যন্ত।

---

### Q12. একটি Bluetooth **piconet**-এ একটি master-এর সাথে সর্বোচ্চ কতটি **active slave** থাকতে পারে? _(Medium)_

- ক) 7
- খ) 8
- গ) 3
- ঘ) 255

**✅ উত্তর: ক) 7**
**ব্যাখ্যা:** 1 master + 7 active slave = মোট 8 active device। **খ** ভুল — 8 হলো মোট (master সহ)। **গ** ভুল — কোনো ভিত্তি নেই। **ঘ** ভুল — parked slave-এর সংখ্যা (classic), active নয়।

---

### Q13. 2G GSM নেটওয়ার্কে প্রধানত কোন multiple access পদ্ধতি ব্যবহৃত হয়? _(Medium)_

- ক) শুধু FDMA
- খ) CDMA (spread spectrum)
- গ) TDMA (FDMA-সহ)
- ঘ) OFDMA

**✅ উত্তর: গ) TDMA (FDMA-সহ)**
**ব্যাখ্যা:** GSM = TDMA + FDMA (200 kHz carrier, 8 timeslot)। **ক** ভুল — 1G (AMPS)। **খ** ভুল — IS-95/cdmaOne-এর পদ্ধতি। **ঘ** ভুল — 4G/5G।

---

### Q14. `ipconfig /flushdns` command কী মুছে ফেলে? _(Medium)_

- ক) ARP cache
- খ) DHCP lease
- গ) Host-এর IP address
- ঘ) DNS resolver cache

**✅ উত্তর: ঘ) DNS resolver cache**
**ব্যাখ্যা:** /flushdns স্থানীয় DNS cache পরিষ্কার করে। **ক** ভুল — `arp -d`। **খ** ভুল — `/release`/`/renew`। **গ** ভুল — IP মোছে না।

---

### Q15. ICMP সম্পর্কে কোন বক্তব্যটি সঠিক? _(Tricky)_

- ক) এটি TCP-র উপর চলে
- খ) এটি UDP port 53 ব্যবহার করে
- গ) এটি port 1 ব্যবহার করে
- ঘ) এটি সরাসরি IP-র উপর চলে (IP protocol number 1) এবং কোনো port নেই

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** ICMP Network layer-এর অংশ, IP protocol 1, port ধারণা নেই। **ক, খ** ভুল — TCP/UDP ব্যবহার করে না (UDP 53 = DNS)। **গ** ভুল — "port 1" ভুল ধারণা; protocol number 1 ও port এক জিনিস নয়।

---

### Q16. IDS ও IPS-এর মূল পার্থক্য কোনটি? _(Tricky)_

- ক) IPS inline বসে সন্দেহজনক traffic block করতে পারে; IDS সাধারণত শুধু alert দেয়
- খ) IDS inline block করে; IPS শুধু alert দেয়
- গ) দুটিই সম্পূর্ণ একই
- ঘ) IDS শুধুমাত্র Layer 2-এ কাজ করে

**✅ উত্তর: ক)**
**ব্যাখ্যা:** Prevention = প্রতিরোধ (inline, block); Detection = শনাক্ত ও সতর্কীকরণ। **খ** ভুল — উল্টো। **গ** ভুল — আচরণে পার্থক্য আছে। **ঘ** ভুল — Layer সীমাবদ্ধ নয়।

---

### Q17. Wi-Fi 6 (802.11ax)-এ প্রবর্তিত মূল নতুন প্রযুক্তি কোনটি? _(Tricky)_

- ক) DSSS
- খ) FHSS
- গ) OFDMA
- ঘ) CSMA/CD

**✅ উত্তর: গ) OFDMA**
**ব্যাখ্যা:** Wi-Fi 6-এ OFDMA (সাব-ক্যারিয়ার ভাগ করে একাধিক user), সাথে uplink MU-MIMO, TWT। **ক** ভুল — পুরোনো 802.11b/CDMA। **খ** ভুল — Bluetooth/পুরোনো 802.11। **ঘ** ভুল — wired Ethernet-এর পদ্ধতি; Wi-Fi-তে CSMA/CA।

---

### Q18. WPA3-Personal-এ পুরোনো PSK হ্যান্ডশেকের বদলে কোন পদ্ধতি ব্যবহৃত হয়? _(Tricky)_

- ক) TKIP
- খ) WEP
- গ) MD5
- ঘ) SAE (Simultaneous Authentication of Equals)

**✅ উত্তর: ঘ) SAE**
**ব্যাখ্যা:** SAE (Dragonfly) offline dictionary আক্রমণ ঠেকায় এবং forward secrecy দেয়। **ক** ভুল — WPA-র encryption। **খ** ভুল — অচল পুরোনো পদ্ধতি। **গ** ভুল — hash function, handshake নয়।

---

### Q19. Windows-এর `tracert` command ডিফল্টভাবে কোন ধরনের probe packet পাঠায়? _(Tricky)_

- ক) ICMP Echo Request
- খ) UDP datagram
- গ) TCP SYN
- ঘ) ARP request

**✅ উত্তর: ক) ICMP Echo Request**
**ব্যাখ্যা:** Windows tracert = ICMP Echo; TTL বাড়িয়ে পাঠায়। **খ** ভুল — Linux `traceroute`-এর ডিফল্ট UDP (⚠️ Windows-এর প্রশ্নে ICMP)। **গ** ভুল — ডিফল্ট নয়। **ঘ** ভুল — ARP শুধু LAN-এ MAC খোঁজে।

---

### Q20. Mail client থেকে mail server-এ authenticated email **submit** করার আধুনিক standard port কোনটি? _(Tricky)_

- ক) 25
- খ) 587
- গ) 110
- ঘ) 143

**✅ উত্তর: খ) 587**
**ব্যাখ্যা:** Submission = 587 (STARTTLS)। (⚠️ কিছু ক্ষেত্রে 465 implicit-TLS-ও ব্যবহৃত।) **ক** ভুল — 25 মূলত server-to-server relay। **গ** ভুল — POP3। **ঘ** ভুল — IMAP।

---

## ✅ Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | ক     | 6   | গ     | 11  | খ     | 16  | ক     |
| 2   | গ     | 7   | ঘ     | 12  | ক     | 17  | গ     |
| 3   | খ     | 8   | ক     | 13  | গ     | 18  | ঘ     |
| 4   | ঘ     | 9   | গ     | 14  | ঘ     | 19  | ক     |
| 5   | খ     | 10  | খ     | 15  | ঘ     | 20  | খ     |

**ফল:** ক = 5 (Q1, 8, 12, 16, 19) | খ = 5 (Q3, 5, 10, 11, 20) | গ = 5 (Q2, 6, 9, 13, 17) | ঘ = 5 (Q4, 7, 14, 15, 18)

---

# 🏁 সম্পূর্ণ Chapter-এর Final Cheat Sheet (Part 1–4)

### Physical Layer

- Walkie-talkie = **Half-duplex**; Bandwidth (Hz বনাম bps); **Throughput ≤ Bandwidth**।
- **Nyquist = 2·B·log₂L (noiseless); Shannon = B·log₂(1+SNR) (noisy)।** 0 dB ⇒ SNR = 1।
- Cat5e = 1G; **Cat6a = 10G (100 m)**; 10BASE2 = **185 m**; SMF = laser + long distance।
- FDM = analog; TDM = digital; WDM = optical; **T1 = 24 ch/1.544 Mbps; E1 = 2.048 Mbps।**
- Circuit (PSTN) vs Packet (Internet, datagram) vs Message; **ATM/Frame Relay = virtual circuit।**
- **CRC = Ethernet FCS (CRC-32);** Checksum = IP/TCP/UDP; **Hamming: 2^r ≥ m+r+1;** d_min = 2t+1।

### Data Link & Network Design

- **Hub L1, Switch/Bridge L2, Router L3;** Router/VLAN broadcast domain ভাঙে।
- **OSI 7, TCP/IP 4;** PDU: Bit→Frame→Packet→Segment→Data। MAC = **48 bit**।
- **GBN window 2ᵐ−1; SR window 2^(m−1);** Pure ALOHA 18.4%, Slotted 36.8%।
- Ethernet frame **64–1518 B**; CSMA/CD (wired) vs CSMA/CA (wireless)।
- VLAN ID **12 bit (1–4094)**; STP root = **lowest Bridge ID**।

### IP, Routing, Transport

- Class: A 1–126, B 128–191, C 192–223; Private: 10/8, **172.16–31**, 192.168/16; APIPA 169.254/16।
- Host = **2ʰ−2**; VLSM বড় আগে; CIDR aggregation (4 × /24 = /22)।
- **IPv6: 128 bit, header 40 B, NDP, no broadcast।**
- Route order: **Longest prefix → AD → Metric;** AD: **0, 1, 20, 90, 110, 120, 200।**
- **RIP (UDP 520, hop 15), OSPF (IP 89, Area 0, Dijkstra), BGP (TCP 179, path vector)।**
- **TCP (20–60 B hdr, handshake SYN→SYN-ACK→ACK); UDP 8 B।** Timeout ⇒ cwnd = 1।

### Application, Wireless, Tools

- **HTTP 80, HTTPS 443, FTP 20/21, SSH 22, Telnet 23, SMTP 25 (587), DNS 53, DHCP 67/68, POP3 110, IMAP 143, SNMP 161/162।**
- DNS: A, AAAA, MX, CNAME, PTR, NS, SOA। DHCP = **DORA।**
- 802.11a = 5 GHz; b/g = 2.4; n = dual; ac = 5; ax = Wi-Fi 6; **WPA3 = SAE।**
- Bluetooth FHSS, 7 active slave; NFC 13.56 MHz ~4 cm; GSM TDMA; 4G All-IP; 5G eMBB/URLLC/mMTC।
- Commands: **ping, tracert, ipconfig, netstat, nslookup, arp -a;** FCAPS; **IDS = alert, IPS = block।**

---

_✅ **Chapter সম্পূর্ণ।** মোট ৪ Part, ৮০টি MCQ। যাচাইকৃত নয় এমন তথ্য (যেমন বাংলাদেশের 5G/Starlink/WiMAX-এর বর্তমান অবস্থা, নতুন submarine cable) পরীক্ষার আগে সর্বশেষ সংবাদে মিলিয়ে নিন।_
