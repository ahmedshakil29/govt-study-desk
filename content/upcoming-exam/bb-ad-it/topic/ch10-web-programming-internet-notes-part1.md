# ch10-WP,IT,CSA - Part 1

# 🌐 Web Programming, Internet Technology ও Client-Server Architecture — Part 1

> **Bangladesh Bank Assistant Director (ICT) — Preliminary MCQ Exam Notes**
> **Part 1 কভার করে:** Internet Basics → Client-Server Architecture → HTTP/HTTPS
> **Source:** নিজের জ্ঞান (Book/PDF নেই)। যেখানে নিশ্চিত নই, সেখানে "নিশ্চিত নই" লেখা আছে। মতভেদ থাকলে ⚠️ চিহ্ন আছে।

**Part 1 সূচি**

| Section | বিষয়                                                                           |
| ------- | ------------------------------------------------------------------------------- |
| 1       | Internet Basics (ইতিহাস, ISP, IP, Domain, DNS, URL/URI, Intranet/Extranet, WWW) |
| 2       | Client-Server Architecture (1/2/3/n-tier, Thin/Fat Client, P2P)                 |
| 3       | HTTP ও HTTPS (Methods, Status Code, Headers, Stateless, Cookies, Sessions)      |
| 4       | Important MCQs (২০টি)                                                           |
| 5       | Quick Revision & Memory Tricks                                                  |

---

# Section 1: Internet Basics

## 1.1 Topic Introduction

**Internet** হলো সারা বিশ্বের অসংখ্য Computer Network-এর পারস্পরিক সংযুক্ত বিশাল নেটওয়ার্ক (**Network of Networks**), যা **TCP/IP Protocol Suite** ব্যবহার করে ডেটা আদান-প্রদান করে।

**World Wide Web (WWW)** হলো Internet-এর ওপর চলা একটি **Service/Application**, যেখানে Hypertext Document (Web Page) **HTTP** দিয়ে আদান-প্রদান হয়।

> ⚠️ **সবচেয়ে বড় Exam Trap:** Internet ≠ WWW। Internet হলো **Infrastructure**, WWW হলো তার ওপর চলা **একটি Service**। Email, FTP, VoIP-ও Internet-এর Service, কিন্তু WWW নয়।

| বিষয়         | Internet                                     | WWW                                        |
| ------------- | -------------------------------------------- | ------------------------------------------ |
| ধরন           | Network Infrastructure (Hardware + Protocol) | Information Service (Software/Application) |
| মূল Protocol  | TCP/IP                                       | HTTP/HTTPS                                 |
| উদ্ভাবক/সূচনা | ARPANET থেকে বিবর্তিত                        | **Tim Berners-Lee** (CERN)                 |
| উদাহরণ        | Router, Cable, ISP                           | Website, Web Browser, Web Page             |

## 1.2 Internet-এর ইতিহাস (Timeline)

| সাল      | ঘটনা                                                                                                       |
| -------- | ---------------------------------------------------------------------------------------------------------- |
| **1969** | **ARPANET** চালু (US Department of Defense-এর ARPA); প্রথম বার্তা UCLA ↔ Stanford Research Institute (SRI) |
| **1971** | **Ray Tomlinson** প্রথম Email পাঠান এবং **@** চিহ্ন ব্যবহার করেন                                           |
| 1973–74  | **Vint Cerf ও Bob Kahn** TCP/IP-এর ধারণা ও নকশা করেন (তাঁদের "Fathers of the Internet" বলা হয়)            |
| **1983** | ARPANET আনুষ্ঠানিকভাবে **TCP/IP**-তে স্থানান্তরিত হয় (1 January 1983); DNS-এর ধারণাও এ সময়ের             |
| **1989** | **Tim Berners-Lee** CERN-এ WWW-এর প্রস্তাব দেন                                                             |
| 1990–91  | প্রথম Web Browser ও Web Server তৈরি; 1991 সালে WWW সাধারণের জন্য উন্মুক্ত                                  |
| **1993** | **Mosaic** Browser (গ্রাফিক্যাল Browser জনপ্রিয় করে)                                                      |
| **1994** | **Netscape Navigator** প্রকাশ; **W3C** (World Wide Web Consortium) প্রতিষ্ঠা (প্রতিষ্ঠাতা Tim Berners-Lee) |

**বাংলাদেশ প্রেক্ষাপট:**

- বাংলাদেশে Internet-এর বাণিজ্যিক ব্যবহার শুরু হয় **১৯৯৬ সালের দিকে** (প্রথম ISP হিসেবে সাধারণত ISN-এর নাম বলা হয় — **সাল ও নাম নিয়ে নিশ্চিত নই**, উৎসভেদে ভিন্নতা আছে)।
- Submarine Cable দিয়ে আন্তর্জাতিক Bandwidth: **SEA-ME-WE-4** (২০০৬ সালে যুক্ত), পরবর্তীতে **SEA-ME-WE-5** (২০১৭)। পরবর্তী নতুন Cable-এর সর্বশেষ অবস্থা — **নিশ্চিত নই**।
- Regulator: **BTRC** (Bangladesh Telecommunication Regulatory Commission)।
- Local Traffic Exchange: **BDIX** (Bangladesh Internet Exchange)। দেশের ভেতরের ট্র্যাফিক বিদেশ ঘুরে না গিয়ে সরাসরি আদান-প্রদান হয়, ফলে Speed বাড়ে ও Bandwidth খরচ কমে।
- ⚠️ লাইসেন্সিং কাঠামো (IIG, ICX, NTTN, ISP ইত্যাদি) সময়ে সময়ে পরিবর্তন হয়েছে; সর্বশেষ অবস্থা **নিশ্চিত নই**।

## 1.3 ISP (Internet Service Provider)

**Definition:** An **ISP** is a company that provides Internet access to individuals and organizations.
**ব্যাখ্যা:** ISP হলো সেই প্রতিষ্ঠান, যা ব্যবহারকারীকে Internet-এর সাথে সংযুক্ত করে (যেমন Broadband, Fiber, Mobile Data)।

### ISP-এর স্তর (Tier)

| Tier       | বৈশিষ্ট্য                                                                                                            |
| ---------- | -------------------------------------------------------------------------------------------------------------------- |
| **Tier 1** | নিজস্ব Global Backbone আছে; অন্য Tier 1-এর সাথে **Settlement-free Peering** করে (Transit-এর জন্য কাউকে টাকা দেয় না) |
| **Tier 2** | কিছু Peering করে, কিছু ক্ষেত্রে Tier 1-এর কাছ থেকে **Transit** কেনে                                                  |
| **Tier 3** | সরাসরি শেষ-ব্যবহারকারীকে (Home/Office) সেবা দেয়; Upstream ISP-এর কাছ থেকে Bandwidth কেনে                            |

> **Trap:** Tier 1 মানে "সবচেয়ে বড় গ্রাহকসংখ্যা" নয়; Tier 1 মানে **Transit কিনতে হয় না, শুধু Peering দিয়ে পুরো Internet-এ পৌঁছায়**।

## 1.4 IP Address

**Definition:** An **IP (Internet Protocol) Address** is a unique numerical identifier assigned to every device on a network that uses the Internet Protocol.
**ব্যাখ্যা:** নেটওয়ার্কে প্রতিটি Device-কে চেনার জন্য ঠিকানা, যেমন বাড়ির ঠিকানা দিয়ে চিঠি পাঠানো হয়।

### IPv4 vs IPv6

| বৈশিষ্ট্য       | IPv4                            | IPv6                                       |
| --------------- | ------------------------------- | ------------------------------------------ |
| Address Size    | **32 bit**                      | **128 bit**                                |
| Notation        | Dotted Decimal (192.168.1.1)    | Hexadecimal, Colon-separated (2001:db8::1) |
| মোট Address     | 2³² ≈ **4.29 বিলিয়ন**          | 2¹²⁸ ≈ **3.4 × 10³⁸**                      |
| Header Size     | কমপক্ষে **20 byte** (Variable)  | **40 byte** (Fixed)                        |
| Broadcast       | আছে                             | **নেই** (Multicast ও Anycast ব্যবহৃত হয়)  |
| Header Checksum | আছে                             | নেই (Header সরল রাখতে বাদ)                 |
| Configuration   | Manual বা DHCP                  | Auto-configuration (SLAAC) ও DHCPv6        |
| Fragmentation   | Router ও Source উভয়ে করতে পারে | শুধু **Source Host** করে                   |

- IPv4 Address-এ **৪টি Octet** (প্রতিটি 8 bit), প্রতিটির মান **0–255**।
- IPv6 Address-এ **৮টি Group**, প্রতিটি 16 bit, মোট 128 bit; ধারাবাহিক শূন্য গ্রুপকে `::` দিয়ে সংক্ষিপ্ত করা যায় (**একটি Address-এ `::` মাত্র একবার**)।

### IPv4 Class (Classful Addressing)

| Class | প্রথম Octet-এর পরিসর | Default Subnet Mask | ব্যবহার               |
| ----- | -------------------- | ------------------- | --------------------- |
| **A** | 1 – 126              | 255.0.0.0           | বড় নেটওয়ার্ক        |
| **B** | 128 – 191            | 255.255.0.0         | মাঝারি নেটওয়ার্ক     |
| **C** | 192 – 223            | 255.255.255.0       | ছোট নেটওয়ার্ক        |
| **D** | 224 – 239            | —                   | **Multicast**         |
| **E** | 240 – 255            | —                   | Experimental/Reserved |

> **Exception/Trap:** Class A-এর পরিসর 1–**126**; **127 বাদ**, কারণ 127.x.x.x **Loopback** হিসেবে সংরক্ষিত।

### Public vs Private IP

| ধরন            | বর্ণনা                                                                                               |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| **Public IP**  | Internet-এ বিশ্বব্যাপী Unique; ISP বরাদ্দ করে; Internet থেকে সরাসরি পৌঁছানো যায়                     |
| **Private IP** | শুধু Local Network-এ ব্যবহৃত; Internet-এ Route হয় না; **NAT** দিয়ে Public IP-এর মাধ্যমে বাইরে যায় |

**Private IPv4 Range (RFC 1918):**

```
Class A : 10.0.0.0      – 10.255.255.255     (10.0.0.0/8)
Class B : 172.16.0.0    – 172.31.255.255     (172.16.0.0/12)
Class C : 192.168.0.0   – 192.168.255.255    (192.168.0.0/16)
```

**বিশেষ Address:**

| Address                        | অর্থ                                                   |
| ------------------------------ | ------------------------------------------------------ |
| **127.0.0.1** (বা 127.0.0.0/8) | Loopback / localhost (IPv6-এ `::1`)                    |
| **169.254.x.x**                | **APIPA** (DHCP Server না পেলে Windows নিজে নিজে নেয়) |
| **0.0.0.0**                    | Unspecified / Default Route                            |
| **255.255.255.255**            | Limited Broadcast                                      |

### Static vs Dynamic IP

- **Static IP:** Manual ও স্থায়ী (Server, Router-এর জন্য উপযোগী)।
- **Dynamic IP:** **DHCP** Server স্বয়ংক্রিয়ভাবে বরাদ্দ করে (সাধারণ ব্যবহারকারী)।

### IP Address বরাদ্দের কর্তৃপক্ষ

**IANA** (Internet Assigned Numbers Authority) → **RIR** (Regional Internet Registry) → ISP। এশিয়া-প্যাসিফিক অঞ্চলের RIR হলো **APNIC**।

> **Trap:** IP Address (Logical, Layer 3, পরিবর্তনযোগ্য) এবং **MAC Address** (Physical, Layer 2, 48 bit, সাধারণত Hardware-এ নির্ধারিত) এক জিনিস নয়।

## 1.5 Domain Name ও DNS

### Domain Name

**Definition:** A **Domain Name** is a human-readable name that maps to an IP address.
**ব্যাখ্যা:** মানুষ 192.0.2.10 মনে রাখতে পারে না, তাই `bb.org.bd`-এর মতো নাম ব্যবহার করা হয়।

**Domain-এর কাঠামো (উদাহরণ: `www.bb.org.bd`):**

```
www   .  bb   .  org   .  bd   .  (root)
 │       │       │        │
 │       │       │        └── Top-Level Domain (ccTLD: Bangladesh)
 │       │       └─────────── Second-Level Domain (সংগঠনের ধরন)
 │       └─────────────────── Third-Level Domain (প্রতিষ্ঠানের নাম)
 └─────────────────────────── Subdomain / Host name
```

| TLD ধরন                  | উদাহরণ                                                                             |
| ------------------------ | ---------------------------------------------------------------------------------- |
| **gTLD** (Generic)       | .com, .org, .net, .info, .edu, .gov, .mil                                          |
| **ccTLD** (Country Code) | **.bd** (বাংলাদেশ), .in, .uk, .us                                                  |
| **IDN ccTLD**            | **.বাংলা** (বাংলাদেশের জন্য; প্রবর্তনের সাল নিয়ে **নিশ্চিত নই**, ২০১৬-র কাছাকাছি) |

**.bd-এর পরিচিত Second-Level Domain:** `.com.bd`, `.net.bd`, `.org.bd`, `.gov.bd` (সরকারি), `.edu.bd`, `.ac.bd` (একাডেমিক), `.mil.bd`।

**নিয়ম/সীমা:**

- একটি Label সর্বোচ্চ **63 অক্ষর**; পূর্ণ Domain Name (FQDN) সর্বোচ্চ **253 অক্ষর**।
- **FQDN** (Fully Qualified Domain Name) = Host + Domain + TLD (পূর্ণ পথ, যেমন `www.bb.org.bd.`)।
- Domain Name **Case-insensitive**।

**নিয়ন্ত্রণ সংস্থা:** **ICANN** (Domain ও IP নীতি), **IANA** (Root Zone, IP/ASN বরাদ্দ), **Registrar** (Domain বিক্রয়কারী)।

### DNS (Domain Name System)

**Definition:** **DNS** is a hierarchical, distributed naming system that translates domain names into IP addresses.
**ব্যাখ্যা:** DNS হলো Internet-এর **Phone Book**: নাম দিলে IP Address বলে দেয় (এবং বিপরীতটাও পারে)।

**মূল তথ্য:**

- Port **53** (সাধারণ Query: **UDP 53**; Zone Transfer ও বড় Response: **TCP 53**)।
- Root Server **13টি Logical নাম (A থেকে M)**; কিন্তু Anycast-এর মাধ্যমে বিশ্বজুড়ে **শত শত Physical Instance** আছে।
- Distributed Database; **Caching** ব্যবহৃত হয় এবং প্রতিটি Record-এ **TTL** (Time To Live) থাকে।

**DNS Hierarchy:**

```
                 Root (.)
                    │
       ┌────────────┼────────────┐
      .com         .org         .bd         ← TLD Server
                      │           │
                 (wikipedia)    .org.bd
                                  │
                                 bb          ← Authoritative Server
```

**DNS Resolution-এর ধাপ (Recursive Query):**

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant R as Recursive Resolver (ISP)
    participant Root as Root Server
    participant TLD as TLD Server (.bd)
    participant Auth as Authoritative Server
    U->>R: www.bb.org.bd-এর IP কত?
    Note over U,R: আগে Browser Cache, OS Cache, hosts file দেখা হয়
    R->>Root: .bd-এর Server কোনটি?
    Root-->>R: TLD Server-এর ঠিকানা
    R->>TLD: org.bd / bb.org.bd-এর Server কোনটি?
    TLD-->>R: Authoritative Server-এর ঠিকানা
    R->>Auth: www.bb.org.bd-এর IP কত?
    Auth-->>R: IP Address (A Record)
    R-->>U: IP Address (এবং Cache করে রাখে)
```

**DNS Server-এর ধরন:**

| Server                   | কাজ                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------- |
| **Recursive Resolver**   | ব্যবহারকারীর হয়ে পুরো খোঁজার কাজ করে (সাধারণত ISP/Google 8.8.8.8/Cloudflare 1.1.1.1) |
| **Root Server**          | TLD Server-এর ঠিকানা জানায়                                                           |
| **TLD Server**           | নির্দিষ্ট TLD-র (.com, .bd) Authoritative Server জানায়                               |
| **Authoritative Server** | Domain-এর চূড়ান্ত ও আসল Record ধারণ করে                                              |

### Important DNS Records

| Record    | পূর্ণরূপ/কাজ                                                                        |
| --------- | ----------------------------------------------------------------------------------- |
| **A**     | Domain → **IPv4**                                                                   |
| **AAAA**  | Domain → **IPv6**                                                                   |
| **CNAME** | Canonical Name; এক নামকে অন্য নামের **Alias** করে                                   |
| **MX**    | Mail Exchange; Email Server নির্দেশ করে (**ছোট Priority সংখ্যা = বেশি অগ্রাধিকার**) |
| **NS**    | Name Server; Domain-এর Authoritative Server                                         |
| **PTR**   | Pointer; **Reverse DNS** (IP → Domain)                                              |
| **TXT**   | Text তথ্য (SPF, DKIM, Domain যাচাই)                                                 |
| **SOA**   | Start of Authority; Zone-এর প্রশাসনিক তথ্য                                          |
| **SRV**   | নির্দিষ্ট Service-এর Host ও Port                                                    |

> **Exception:** **CNAME** Zone-এর Root/Apex (যেমন `example.com`) নামে সাধারণত বসানো যায় না, কারণ সেখানে NS ও SOA থাকে।

**Related Terms:**

- **DNS Cache Poisoning:** ভুয়া DNS তথ্য Cache-এ ঢুকিয়ে ব্যবহারকারীকে ভুয়া Site-এ পাঠানো।
- **DNSSEC:** DNS Response-এর **Authenticity ও Integrity** নিশ্চিত করে, **Encryption করে না**।
- **DoT** (DNS over TLS, Port **853**) ও **DoH** (DNS over HTTPS, Port **443**): DNS Query Encrypt করে।

```bash
nslookup www.bb.org.bd      # Domain → IP খোঁজা
dig bb.org.bd MX            # MX Record দেখা
ipconfig /flushdns          # Windows-এ DNS Cache মোছা
```

## 1.6 URL, URI ও URN

| Term    | পূর্ণরূপ                    | অর্থ                                                   |
| ------- | --------------------------- | ------------------------------------------------------ |
| **URI** | Uniform Resource Identifier | কোনো Resource-কে **শনাক্ত** করে (সবচেয়ে বড় ধারণা)    |
| **URL** | Uniform Resource Locator    | Resource-এর **অবস্থান (Location) ও পাওয়ার উপায়** বলে |
| **URN** | Uniform Resource Name       | Resource-এর **নাম** দিয়ে শনাক্ত করে (অবস্থান ছাড়া)   |

```
URI
├── URL  → https://www.bb.org.bd/index.php   (কোথায় ও কীভাবে পাবেন)
└── URN  → urn:isbn:0451450523               (শুধু নাম/পরিচয়)
```

> **সম্পর্ক:** সব **URL-ই URI**, কিন্তু সব **URI URL নয়**। URL ও URN উভয়ই URI-এর **উপসেট**।

**URL-এর অংশ:**

```
https://user:pass@www.bb.org.bd:443/path/page.html?id=10&lang=bn#section2
└─┬──┘ └───┬───┘ └─────┬──────┘└┬─┘└─────┬─────┘└─────┬─────┘└───┬───┘
Scheme  Userinfo     Host     Port    Path        Query      Fragment
```

| অংশ                 | কাজ                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------- |
| **Scheme/Protocol** | http, https, ftp, mailto, file                                                          |
| **Host**            | Domain Name বা IP                                                                       |
| **Port**            | Default হলে লেখা লাগে না (HTTP 80, HTTPS 443)                                           |
| **Path**            | Server-এ Resource-এর পথ                                                                 |
| **Query String**    | `?key=value&key2=value2` আকারে প্যারামিটার                                              |
| **Fragment**        | `#` এর পর; Page-এর নির্দিষ্ট অংশ; **Browser নিজে ব্যবহার করে, Server-কে পাঠানো হয় না** |

**Absolute vs Relative URL:** Absolute URL-এ Scheme সহ পূর্ণ ঠিকানা থাকে; Relative URL শুধু বর্তমান Site-এর সাপেক্ষে পথ (যেমন `../images/logo.png`)।

## 1.7 Internet, Intranet ও Extranet

| বৈশিষ্ট্য   | **Internet**       | **Intranet**                               | **Extranet**                                                      |
| ----------- | ------------------ | ------------------------------------------ | ----------------------------------------------------------------- |
| ব্যবহারকারী | সবার জন্য উন্মুক্ত | **শুধু প্রতিষ্ঠানের অভ্যন্তরীণ** কর্মী     | প্রতিষ্ঠান + **অনুমোদিত বাইরের পক্ষ** (Partner, Supplier, Client) |
| Access      | Public             | Private, Restricted                        | Controlled (Login/VPN)                                            |
| মালিকানা    | কেউ একক মালিক নয়  | একটি প্রতিষ্ঠান                            | প্রতিষ্ঠান (Intranet-এর অংশ বাইরে উন্মুক্ত)                       |
| Technology  | TCP/IP, Web        | **Internet-এর একই প্রযুক্তি** (Web, Email) | Intranet প্রযুক্তি + নিরাপত্তা (VPN, Firewall)                    |
| উদাহরণ      | Google, Facebook   | অফিসের ভেতরের Portal, HR System            | Supplier Portal, Bank-এর Partner Gateway                          |
| নিরাপত্তা   | কম নিয়ন্ত্রিত     | বেশি                                       | মাঝারি থেকে বেশি                                                  |

> **মনে রাখুন:** Intranet **Private** → Extranet **Intranet-এর নিয়ন্ত্রিত বিস্তার** → Internet **Public**। Intranet-এ Internet-এর মতোই Web Technology ব্যবহৃত হয়, কিন্তু নেটওয়ার্ক Private।

## 1.8 WWW (World Wide Web)

**Definition:** The **World Wide Web** is a system of interlinked hypertext documents and resources accessed via the Internet using web browsers.

- উদ্ভাবক: **Sir Tim Berners-Lee** (CERN, 1989 প্রস্তাব)।
- তিনটি মূল স্তম্ভ: **HTTP** (Protocol), **HTML** (ভাষা), **URL** (ঠিকানা)।
- মূল Components: **Web Browser** (Client), **Web Server**, **Web Page/Website**, **Hyperlink**।
- **W3C** (প্রতিষ্ঠা 1994) Web Standard (HTML, CSS, XML ইত্যাদি) নির্ধারণ করে। **IETF** Internet Protocol (RFC) ও **WHATWG** HTML Living Standard দেখে।

### Web-এর বিবর্তন

| সংস্করণ     | বৈশিষ্ট্য                                               | উদাহরণ                  |
| ----------- | ------------------------------------------------------- | ----------------------- |
| **Web 1.0** | **Read-only**, Static Page                              | প্রাথমিক Website        |
| **Web 2.0** | **Read-Write**, User-generated Content, Social          | Facebook, YouTube, Blog |
| **Web 3.0** | Semantic Web / Decentralized (Blockchain-ভিত্তিক) ধারণা | Smart Contract, DApp    |

> ⚠️ **মতভেদ:** Web 3.0-এর সংজ্ঞা নিয়ে মতভেদ আছে। কেউ একে **Semantic Web** (Tim Berners-Lee-এর ধারণা, মেশিন-বোধগম্য ডেটা) বলে, কেউ **Blockchain-ভিত্তিক Decentralized Web** বলে। পরীক্ষায় প্রশ্নের প্রেক্ষাপট দেখে উত্তর দিন।

### Surface Web, Deep Web ও Dark Web

| ধরন             | বর্ণনা                                                                                  |
| --------------- | --------------------------------------------------------------------------------------- |
| **Surface Web** | Search Engine যা Index করে (সাধারণ Website)                                             |
| **Deep Web**    | Search Engine Index করে না, তবে **বৈধ** (Email Inbox, Online Banking Account, Database) |
| **Dark Web**    | Deep Web-এর ছোট অংশ; **বিশেষ Software (যেমন Tor)** লাগে; `.onion` Address               |

> **Trap:** Deep Web = Dark Web **নয়**। Deep Web-এর বেশিরভাগই সম্পূর্ণ বৈধ ও সাধারণ।

## 1.9 Common Confusions & Exam Traps (Section 1)

| ফাঁদ                    | সঠিক ধারণা                                        |
| ----------------------- | ------------------------------------------------- |
| Internet = WWW          | Internet Infrastructure; WWW তার একটি Service     |
| URL = URI               | সব URL-ই URI, কিন্তু উল্টোটা নয়                  |
| Class A: 1–127          | **1–126** (127 Loopback)                          |
| 172.x সব Private        | শুধু **172.16 – 172.31** Private                  |
| 192.x সব Private        | শুধু **192.168.x.x** Private                      |
| DNS শুধু TCP            | সাধারণ Query **UDP 53**; Zone Transfer **TCP 53** |
| DNSSEC Data Encrypt করে | DNSSEC **Authenticity** দেয়, Encryption দেয় না  |
| Deep Web = Dark Web     | আলাদা; Dark Web-এ Tor লাগে                        |
| Fragment Server-এ যায়  | `#` অংশ **Server-এ পাঠানো হয় না**                |
| IPv6-এ Broadcast আছে    | **নেই**; Multicast/Anycast                        |

---

# Section 2: Client-Server Architecture

## 2.1 Topic Introduction

**Definition:** **Client-Server Architecture** is a distributed computing model in which a **Client** requests services and a **Server** provides them.
**ব্যাখ্যা:** Client (যেমন Browser) অনুরোধ পাঠায়, Server (যেমন Web Server) সেই অনুরোধ প্রক্রিয়া করে উত্তর দেয়। রেস্টুরেন্টে গ্রাহক অর্ডার দেন, রান্নাঘর (Server) খাবার তৈরি করে পাঠায়, এটাই সহজ উদাহরণ।

**বৈশিষ্ট্য:**

- **Request–Response** মডেল।
- Server সাধারণত সর্বদা চালু (Always-on) এবং অনেক Client একসাথে সামলায়।
- Client সাধারণত অস্থায়ী Port (**Ephemeral Port**, IANA-র প্রস্তাবিত পরিসর 49152–65535) ব্যবহার করে; Server **Well-known Port** (0–1023) এ শোনে।

**Server-এর ধরন:** Web Server, Database Server, File Server, Mail Server, DNS Server, DHCP Server, Application Server।

## 2.2 Tier Architecture

> **Tier vs Layer (গুরুত্বপূর্ণ):**
> **Layer** = **Logical** বিভাজন (Code-এর স্তর)।
> **Tier** = **Physical** বিভাজন (আলাদা Machine/Server-এ চলে)।
> তিন Layer-এর Application একটাই Machine-এ চললে সেটি **Multi-layer কিন্তু 1-tier**।

প্রতিটি Application সাধারণত তিন কাজের সমন্বয়:

1. **Presentation** (UI)
2. **Application/Business Logic** (নিয়ম, প্রক্রিয়াকরণ)
3. **Data** (Database, সংরক্ষণ)

### 1-Tier (Single-Tier)

Presentation + Logic + Data **একই Machine-এ**।

```
┌──────────────────────────┐
│  UI + Business Logic +   │
│  Data  (একই Computer)    │
└──────────────────────────┘
```

- **উদাহরণ:** Standalone Desktop Application (Notepad, Calculator, MS Word), Local File/SQLite-ভিত্তিক সরল App, পুরোনো Mainframe + Dumb Terminal।
- **সুবিধা:** সহজ, Network লাগে না, দ্রুত।
- **অসুবিধা:** Data Share করা কঠিন, Update/Maintenance আলাদা Machine-এ করতে হয়, নিরাপত্তা সীমিত।

### 2-Tier

**Client** (UI + সাধারণত Business Logic) **সরাসরি Database Server**-এর সাথে যোগাযোগ করে।

```
┌────────────────────┐        ┌──────────────────┐
│ Tier 1: Client     │ ─────► │ Tier 2: DB Server│
│ (UI + Logic)       │ ◄───── │ (Data)           │
└────────────────────┘        └──────────────────┘
```

- **উদাহরণ:** পুরোনো Desktop Application যা সরাসরি Database-এ (ODBC/JDBC দিয়ে) যুক্ত হয়, Java/VB Desktop App + SQL Server।
- **সুবিধা:** 1-tier-এর চেয়ে Data কেন্দ্রীভূত ও Share করা সহজ।
- **অসুবিধা:** **Scalability কম** (অনেক Client সরাসরি DB Connection নিলে চাপ), **নিরাপত্তা ঝুঁকি** (Client থেকে সরাসরি DB-তে Access), Logic Update করতে প্রতিটি Client-এ Software বদলাতে হয়।

### 3-Tier

Client ও Database-এর মাঝে **Application Server** যুক্ত হয়।

```mermaid
flowchart LR
    A["Tier 1: Presentation Tier<br/>Browser / Mobile App"] -->|HTTP Request| B["Tier 2: Application Tier<br/>Web + App Server<br/>Business Logic"]
    B -->|SQL Query| C["Tier 3: Data Tier<br/>Database Server"]
    C -->|Result| B
    B -->|HTTP Response| A
```

| Tier                    | দায়িত্ব                                  | উদাহরণ                             |
| ----------------------- | ----------------------------------------- | ---------------------------------- |
| **Presentation**        | ব্যবহারকারীর সাথে মিথস্ক্রিয়া, UI        | Browser (HTML/CSS/JS), Mobile App  |
| **Application (Logic)** | Business Rule, Processing, Authentication | PHP, Node.js, Java, ASP.NET Server |
| **Data**                | ডেটা সংরক্ষণ ও পুনরুদ্ধার                 | MySQL, PostgreSQL, Oracle, MongoDB |

- **সুবিধা:** ভালো **Scalability**, **নিরাপত্তা** (Client সরাসরি DB দেখে না), **Maintainability** (প্রতিটি Tier আলাদাভাবে আপডেট/স্কেল করা যায়), Reusability।
- **অসুবিধা:** জটিলতা ও খরচ বেশি, Network Latency কিছুটা বেশি।
- আধুনিক প্রায় সব Web Application (E-commerce, Internet Banking) এই কাঠামোতে চলে।

### n-Tier (Multi-Tier)

৩-এর বেশি Tier; অতিরিক্ত Tier হতে পারে: **Load Balancer, Cache Server, API Gateway, Message Queue, Authentication Server, Microservices**।

```
Client → Load Balancer → Web Server → App Server → Cache → Database
                                          │
                                          └→ Message Queue → Worker
```

- **সুবিধা:** অত্যন্ত Scalable ও Flexible, Fault Tolerance ভালো।
- **অসুবিধা:** Design, Deployment ও Debugging জটিল; খরচ বেশি।

### Tier তুলনা (এক নজরে)

| বৈশিষ্ট্য                | 1-Tier    | 2-Tier           | 3-Tier               | n-Tier                 |
| ------------------------ | --------- | ---------------- | -------------------- | ---------------------- |
| Machine সংখ্যা           | ১         | ২                | ৩ (বা বেশি)          | ৩-এর বেশি              |
| Client কোথায় Logic রাখে | সব একসাথে | Client-এ         | Application Server-এ | বিভিন্ন Server-এ       |
| Scalability              | অতি কম    | কম               | ভালো                 | **সর্বোচ্চ**           |
| নিরাপত্তা                | কম        | কম               | ভালো                 | বেশি (Layered Defense) |
| জটিলতা                   | সর্বনিম্ন | কম               | মাঝারি               | **সর্বোচ্চ**           |
| উদাহরণ                   | Notepad   | Desktop App + DB | Web Application      | বড় E-commerce/Cloud   |

**ব্যাংকিং প্রেক্ষাপট:** Internet Banking ও Mobile Banking সাধারণত 3-tier বা n-tier কাঠামোতে চলে (Browser/App → Application Server → Core Banking Database)। মাঝে Firewall ও Load Balancer থাকাই স্বাভাবিক।

## 2.3 Thin Client vs Fat (Thick) Client

| বৈশিষ্ট্য              | **Thin Client**                                     | **Fat/Thick Client**                   |
| ---------------------- | --------------------------------------------------- | -------------------------------------- |
| Processing             | বেশিরভাগ **Server-এ**                               | বেশিরভাগ **Client-এ**                  |
| Client-এ Software      | ন্যূনতম (Browser)                                   | সম্পূর্ণ Application Install করা       |
| Hardware প্রয়োজন      | কম                                                  | বেশি                                   |
| Server-এর উপর নির্ভরতা | বেশি                                                | কম (Offline কাজ করতে পারে)             |
| Maintenance            | সহজ (শুধু Server আপডেট)                             | কঠিন (প্রতিটি Client আপডেট)            |
| Network নির্ভরতা       | **বেশি**                                            | কম                                     |
| উদাহরণ                 | **Web Browser-এ চলা Web App**, Chromebook, Terminal | MS Office Desktop, PC Games, Photoshop |

> **Hybrid/Rich Client (Thick-Thin মাঝামাঝি):** Single Page Application (SPA) বা Mobile App, যেখানে অনেক Logic Client-এ চলে কিন্তু Data Server-এ থাকে।

## 2.4 Client-Server vs Peer-to-Peer (P2P)

**P2P Definition:** In a **Peer-to-Peer** network, every node (peer) can act as both **client and server**, sharing resources directly without a dedicated central server.

| বৈশিষ্ট্য               | **Client-Server**                   | **Peer-to-Peer**                                               |
| ----------------------- | ----------------------------------- | -------------------------------------------------------------- |
| ভূমিকা                  | Client ও Server আলাদা               | প্রতিটি Node **Client ও Server দুই-ই**                         |
| নিয়ন্ত্রণ              | **কেন্দ্রীয়**                      | বিকেন্দ্রীভূত (Decentralized)                                  |
| Single Point of Failure | **আছে** (Server বন্ধ হলে সেবা বন্ধ) | নেই/কম                                                         |
| Scalability             | Server ক্ষমতার উপর নির্ভর           | Node বাড়লে সাধারণত Capacity বাড়ে                             |
| নিরাপত্তা/ব্যবস্থাপনা   | সহজে নিয়ন্ত্রণযোগ্য                | কঠিন                                                           |
| খরচ                     | Server কেনার খরচ বেশি               | কম                                                             |
| উদাহরণ                  | Web, Email, Banking                 | **BitTorrent**, Blockchain Network (Bitcoin), ছোট Home Network |

> **Exception:** সব P2P-তে কেন্দ্রীয় Server একেবারে থাকে না, এমন নয়। **Hybrid P2P**-তে (যেমন প্রাথমিক **Napster**) কেন্দ্রীয় Index Server থাকে, কিন্তু ফাইল Peer-to-Peer আদান-প্রদান হয়।

## 2.5 Common Confusions & Exam Traps (Section 2)

| ফাঁদ                            | সঠিক ধারণা                                                              |
| ------------------------------- | ----------------------------------------------------------------------- |
| Tier = Layer                    | Tier **Physical**, Layer **Logical**                                    |
| 3-tier মানেই 3 Layer            | Layer আলাদা হলেও একই Machine-এ চললে সেটি 1-tier                         |
| 2-tier-এ Application Server আছে | **নেই**; Client সরাসরি DB-র সাথে কথা বলে                                |
| Web Browser = Fat Client        | Web App-এর ক্ষেত্রে Browser একটি **Thin Client**                        |
| P2P-তে কোনো Server নেই          | Node নিজেই Server-এর কাজ করে; Hybrid P2P-তে কেন্দ্রীয় Index থাকতে পারে |
| Client-Server-এ Failure নেই     | Server-ই **Single Point of Failure**                                    |

---

# Section 3: HTTP ও HTTPS

## 3.1 Topic Introduction

**Definition:** **HTTP (HyperText Transfer Protocol)** is an application-layer, request–response protocol used to transfer hypermedia documents on the Web.
**ব্যাখ্যা:** Browser (Client) ও Web Server-এর মধ্যে ডেটা আদান-প্রদানের নিয়ম।

**মূল বৈশিষ্ট্য:**

- **Application Layer** Protocol (TCP/IP মডেলে Application Layer)।
- Default Port **80**; সাধারণত **TCP**-এর ওপর চলে (HTTP/3 ছাড়া)।
- **Text-based** (HTTP/1.x), **Stateless**, **Request–Response** মডেল।
- HTTP/1.1-এ **Persistent Connection** (Keep-Alive) Default; HTTP/1.0-তে প্রতিটি Request-এর জন্য নতুন Connection লাগত।

### HTTP-এর সংস্করণ

| সংস্করণ      | সাল  | মূল বৈশিষ্ট্য                                                                                     |
| ------------ | ---- | ------------------------------------------------------------------------------------------------- |
| HTTP/0.9     | 1991 | শুধু GET, শুধু HTML                                                                               |
| HTTP/1.0     | 1996 | Header, Status Code, বিভিন্ন Method                                                               |
| **HTTP/1.1** | 1997 | Persistent Connection, `Host` Header বাধ্যতামূলক, Chunked Transfer                                |
| **HTTP/2**   | 2015 | **Binary**, **Multiplexing**, Header Compression (HPACK), Server Push; Google-এর SPDY থেকে উদ্ভূত |
| **HTTP/3**   | 2022 | **QUIC** Protocol, যা **UDP**-এর ওপর চলে; Head-of-Line Blocking কমায়                             |

> **Trap:** "HTTP সবসময় TCP ব্যবহার করে", এটি **HTTP/3-এর ক্ষেত্রে ভুল**।

### HTTP Request ও Response-এর কাঠামো

```
Request:                                   Response:
GET /index.html HTTP/1.1  ← Request Line   HTTP/1.1 200 OK        ← Status Line
Host: www.bb.org.bd       ┐                Content-Type: text/html ┐
User-Agent: Mozilla/5.0   ├ Headers        Content-Length: 1024   ├ Headers
Accept: text/html         ┘                Server: Apache         ┘
                          ← ফাঁকা লাইন                            ← ফাঁকা লাইন
(Body: GET-এ সাধারণত থাকে না)             <html>...</html>       ← Body
```

```mermaid
sequenceDiagram
    participant C as Browser (Client)
    participant S as Web Server
    C->>S: TCP Connection (3-way handshake)
    C->>S: HTTP Request (GET /index.html)
    S-->>C: HTTP Response (200 OK + HTML)
    Note over C,S: HTTP/1.1-এ Connection খোলা থাকতে পারে (Keep-Alive)
```

## 3.2 HTTP Methods

| Method      | কাজ                                                                 | Safe |             Idempotent              |    Body     |
| ----------- | ------------------------------------------------------------------- | :--: | :---------------------------------: | :---------: |
| **GET**     | Resource **আনা/পড়া**                                               |  ✅  |                 ✅                  | সাধারণত নেই |
| **POST**    | নতুন ডেটা পাঠানো/Resource তৈরি/Form Submit                          |  ❌  |                 ❌                  |     আছে     |
| **PUT**     | সম্পূর্ণ Resource **প্রতিস্থাপন** (না থাকলে তৈরি)                   |  ❌  |                 ✅                  |     আছে     |
| **PATCH**   | Resource-এর **আংশিক** পরিবর্তন                                      |  ❌  | ⚠️ নিশ্চিত নয় (সাধারণত ধরা হয় না) |     আছে     |
| **DELETE**  | Resource **মোছা**                                                   |  ❌  |                 ✅                  | সাধারণত নেই |
| **HEAD**    | GET-এর মতো কিন্তু **শুধু Header**, Body নেই                         |  ✅  |                 ✅                  |     নেই     |
| **OPTIONS** | Server কোন Method সমর্থন করে তা জানা; **CORS Preflight**            |  ✅  |                 ✅                  | সাধারণত নেই |
| **TRACE**   | Request Loopback (Debug); নিরাপত্তা ঝুঁকির কারণে সাধারণত নিষ্ক্রিয় |  ✅  |                 ✅                  |     নেই     |
| **CONNECT** | Proxy-এর মাধ্যমে **Tunnel** তৈরি (HTTPS-এর জন্য)                    |  ❌  |                 ❌                  |      —      |

**সংজ্ঞা:**

- **Safe Method:** Server-এর অবস্থা (Data) **পরিবর্তন করে না** (শুধু পড়ার উদ্দেশ্যে)।
- **Idempotent Method:** একই Request **একবার বা বহুবার** পাঠালে Server-এর চূড়ান্ত অবস্থা **একই** থাকে।

> **Trap:** **DELETE Idempotent কিন্তু Safe নয়** (একবার মুছলে Resource নেই; আবার মুছলেও অবস্থা একই, তবে Data পরিবর্তিত হয়েছে)।
> **POST Idempotent নয়** (বারবার পাঠালে বারবার নতুন Record তৈরি হতে পারে)।

### GET vs POST

| বৈশিষ্ট্য        | **GET**                                                                       | **POST**                                       |
| ---------------- | ----------------------------------------------------------------------------- | ---------------------------------------------- |
| ডেটা কোথায় যায় | **URL-এর Query String-এ** (দৃশ্যমান)                                          | **Request Body-তে**                            |
| নিরাপত্তা        | কম (URL, History, Log-এ থেকে যায়)                                            | তুলনামূলক ভালো (তবে HTTPS ছাড়া Encrypted নয়) |
| ডেটার সীমা       | Browser/Server সীমা আছে (সাধারণত ~2000 অক্ষর; HTTP Spec-এ নির্দিষ্ট সীমা নেই) | সাধারণত বড় ডেটা পাঠানো যায়                   |
| Caching          | **হয়**                                                                       | সাধারণত হয় না                                 |
| Bookmark         | **করা যায়**                                                                  | যায় না                                        |
| ব্যবহার          | তথ্য পড়া/খোঁজা                                                               | Form Submit, Login, ফাইল Upload                |
| Idempotent       | **হ্যাঁ**                                                                     | **না**                                         |

> **নিরাপত্তার ফাঁদ:** POST মানেই Encrypted নয়। **Password পাঠাতে POST + HTTPS** দুটোই লাগে।

### PUT vs PATCH

- **PUT:** পুরো Resource পাঠিয়ে **Replace** করে।
- **PATCH:** শুধু পরিবর্তিত **অংশ** পাঠিয়ে **Update** করে।

## 3.3 HTTP Status Codes

| শ্রেণি  | অর্থ             | মনে রাখার উপায়        |
| ------- | ---------------- | ---------------------- |
| **1xx** | Informational    | "অপেক্ষা করো/চলছে"     |
| **2xx** | Success          | "সফল"                  |
| **3xx** | Redirection      | "অন্যত্র যাও"          |
| **4xx** | **Client Error** | "ভুলটা তোমার (Client)" |
| **5xx** | **Server Error** | "ভুলটা আমার (Server)"  |

### গুরুত্বপূর্ণ Code

| Code    | নাম                            | অর্থ                                                           |
| ------- | ------------------------------ | -------------------------------------------------------------- |
| 100     | Continue                       | Header পেয়েছি, Body পাঠাও                                     |
| 101     | Switching Protocols            | Protocol বদল (যেমন WebSocket)                                  |
| **200** | **OK**                         | সফল                                                            |
| **201** | **Created**                    | নতুন Resource তৈরি হয়েছে (সাধারণত POST/PUT-এর পর)             |
| 202     | Accepted                       | গ্রহণ করা হয়েছে, প্রক্রিয়া চলছে                              |
| **204** | **No Content**                 | সফল, কিন্তু ফেরত দেওয়ার Body নেই                              |
| **301** | **Moved Permanently**          | স্থায়ীভাবে নতুন URL (SEO-তে গুরুত্বপূর্ণ)                     |
| **302** | **Found** (Temporary Redirect) | সাময়িকভাবে অন্য URL                                           |
| 303     | See Other                      | অন্য URL-এ **GET** করো                                         |
| **304** | **Not Modified**               | Cache-এর কপিই ব্যবহার করো                                      |
| 307     | Temporary Redirect             | সাময়িক; **Method অপরিবর্তিত** থাকে                            |
| 308     | Permanent Redirect             | স্থায়ী; **Method অপরিবর্তিত** থাকে                            |
| **400** | **Bad Request**                | Request-এর গঠন/Syntax ভুল                                      |
| **401** | **Unauthorized**               | **Authentication** প্রয়োজন/ব্যর্থ (পরিচয় যাচাই হয়নি)        |
| **403** | **Forbidden**                  | পরিচয় জানা, কিন্তু **অনুমতি নেই**                             |
| **404** | **Not Found**                  | Resource পাওয়া যায়নি                                         |
| 405     | Method Not Allowed             | ওই URL-এ এই Method অনুমোদিত নয়                                |
| 408     | Request Timeout                | Client সময়মতো Request সম্পূর্ণ করেনি                          |
| 409     | Conflict                       | Resource-এর বর্তমান অবস্থার সাথে সংঘাত                         |
| 410     | Gone                           | Resource **স্থায়ীভাবে মুছে গেছে** (404-এর চেয়ে শক্তিশালী)    |
| 429     | Too Many Requests              | Rate Limit অতিক্রম                                             |
| **500** | **Internal Server Error**      | Server-এর অভ্যন্তরীণ ত্রুটি (সাধারণ)                           |
| 501     | Not Implemented                | Server ওই Method/Feature সমর্থন করে না                         |
| **502** | **Bad Gateway**                | Gateway/Proxy Upstream Server থেকে **অবৈধ Response** পেয়েছে   |
| **503** | **Service Unavailable**        | Server সাময়িকভাবে অনুপলব্ধ (Overload/Maintenance)             |
| **504** | **Gateway Timeout**            | Gateway/Proxy Upstream Server থেকে **সময়মতো Response পায়নি** |
| 505     | HTTP Version Not Supported     | HTTP সংস্করণ সমর্থিত নয়                                       |

### ফাঁদের জোড়া (পরীক্ষকের প্রিয়)

| তুলনা          | পার্থক্য                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------ |
| **401 vs 403** | 401 = **তুমি কে** জানি না (Login লাগবে); 403 = তুমি কে জানি, কিন্তু **অনুমতি নেই**         |
| **404 vs 410** | 404 = পাওয়া যাচ্ছে না (আছে কি না অজানা); 410 = **স্থায়ীভাবে নেই**                        |
| **301 vs 302** | 301 = **স্থায়ী** সরানো (Browser/Search Engine মনে রাখে); 302 = **সাময়িক**                |
| **302 vs 307** | 302-এ ঐতিহাসিকভাবে POST → GET হয়ে যেতে পারত; 307 **Method অপরিবর্তিত** রাখে               |
| **502 vs 504** | 502 = Upstream থেকে **ভুল Response**; 504 = Upstream থেকে **Response-ই আসেনি (Timeout)**   |
| **500 vs 503** | 500 = Server-এর **ভুল/Bug**; 503 = Server **সাময়িকভাবে অপ্রস্তুত** (Overload/Maintenance) |
| **400 vs 405** | 400 = Request-এর ধরনই ভুল; 405 = Request ঠিক, কিন্তু Method অনুমোদিত নয়                   |

> **Exception:** নিরাপত্তার কারণে কিছু Server কোনো Resource-এর **অস্তিত্ব লুকাতে** অননুমোদিত ব্যবহারকারীকে 403-এর বদলে **404** দেখায়।
> **নামের ফাঁদ:** **401-এর নাম "Unauthorized"** হলেও আসল অর্থ **Unauthenticated**।

## 3.4 HTTP Headers

**Definition:** **Headers** are key–value pairs that carry metadata about the request or response.

| ধরন      | Header                                             | কাজ                                                                                  |
| -------- | -------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Request  | **Host**                                           | Target Domain; **HTTP/1.1-এ বাধ্যতামূলক** (একই IP-তে একাধিক Site চালাতে সাহায্য করে) |
| Request  | **User-Agent**                                     | Client/Browser-এর পরিচয়                                                             |
| Request  | **Accept / Accept-Language / Accept-Encoding**     | Client যে Content Type/ভাষা/Compression চায়                                         |
| Request  | **Authorization**                                  | Credential/Token                                                                     |
| Request  | **Cookie**                                         | আগে সংরক্ষিত Cookie Server-কে ফেরত পাঠায়                                            |
| Request  | **Referer**                                        | কোন পাতা থেকে এসেছে (**বানানটি ঐতিহাসিকভাবে ভুল, তবুও এটাই Standard**)               |
| Request  | **If-Modified-Since / If-None-Match**              | Conditional Request (Cache যাচাই)                                                    |
| Response | **Server**                                         | Web Server Software-এর তথ্য                                                          |
| Response | **Set-Cookie**                                     | Client-কে Cookie সংরক্ষণ করতে বলে                                                    |
| Response | **Location**                                       | Redirect-এর গন্তব্য (3xx-এর সাথে)                                                    |
| উভয়     | **Content-Type**                                   | Body-র ধরন (text/html, application/json)                                             |
| উভয়     | **Content-Length**                                 | Body-র আকার (byte)                                                                   |
| Response | **Cache-Control / Expires / ETag / Last-Modified** | Caching নিয়ন্ত্রণ                                                                   |
| Response | **WWW-Authenticate**                               | 401-এর সাথে Authentication পদ্ধতি জানায়                                             |

**নিরাপত্তা-সম্পর্কিত Response Header:**

| Header                               | কাজ                                                                   |
| ------------------------------------ | --------------------------------------------------------------------- |
| **Strict-Transport-Security (HSTS)** | Browser-কে জোর করে **শুধু HTTPS** ব্যবহার করতে বলে                    |
| **Content-Security-Policy (CSP)**    | কোন Source থেকে Script/Resource লোড করা যাবে তা নির্ধারণ (XSS ঠেকাতে) |
| **X-Frame-Options**                  | Page অন্য Site-এর Frame-এ দেখানো আটকায় (Clickjacking প্রতিরোধ)       |
| **X-Content-Type-Options: nosniff**  | MIME-type Sniffing বন্ধ করে                                           |
| **Access-Control-Allow-Origin**      | **CORS**: কোন Origin-কে Access দেওয়া হবে                             |

## 3.5 Stateless Nature, Cookies ও Sessions

### Stateless

**Definition:** HTTP is **stateless**: each request is independent, and the server does not retain information about previous requests.
**ব্যাখ্যা:** Server আগের Request মনে রাখে না। তাই Login করার পর পরের Request-এ Server বুঝতে পারে না আপনি সেই ব্যবহারকারীই, যতক্ষণ না অতিরিক্ত ব্যবস্থা (Cookie/Session/Token) নেওয়া হয়।

**Stateless-এর সুবিধা:** সরল, Scalable (যেকোনো Server যেকোনো Request সামলাতে পারে), Server-এ Memory কম লাগে।

**State ধরে রাখার উপায়:**

1. **Cookies**
2. **Sessions** (Server-side)
3. **Token** (যেমন JWT)
4. **Hidden Form Field**
5. **URL Rewriting** (URL-এ Session ID যোগ করা)

> **Trap:** Session ব্যবহার করলেও **HTTP নিজে Stateless-ই থাকে**। State Management হয় **Application স্তরে**, Protocol স্তরে নয়।

### Cookies

**Definition:** A **Cookie** is a small piece of data that a server sends to the browser, which the browser stores and returns with later requests to the same server.

- Server `Set-Cookie` Header দিয়ে পাঠায়; Browser পরের Request-এ `Cookie` Header-এ ফেরত পাঠায়।
- সংরক্ষণ হয় **Client (Browser)**-এ।
- সাধারণ আকার সীমা: প্রতি Cookie-তে প্রায় **4 KB** (Browser ভেদে সামান্য ভিন্নতা)।
- উদ্ভাবক হিসেবে Netscape-এর **Lou Montulli** (1994) পরিচিত।

**Cookie-র ধরন:**

- **Session Cookie:** Browser বন্ধ করলে মুছে যায় (Expiry থাকে না)।
- **Persistent Cookie:** `Expires`/`Max-Age` পর্যন্ত থাকে।
- **First-party** (ব্যবহৃত Site-এর নিজের) বনাম **Third-party** (অন্য Domain-এর, যেমন Ad Tracking)।

**Cookie Attribute:**

| Attribute             | কাজ                                                            |
| --------------------- | -------------------------------------------------------------- |
| **Expires / Max-Age** | মেয়াদ                                                         |
| **Domain / Path**     | কোন Domain/Path-এ Cookie পাঠানো হবে                            |
| **Secure**            | শুধু **HTTPS**-এ পাঠানো হবে                                    |
| **HttpOnly**          | **JavaScript দিয়ে পড়া যাবে না** (XSS থেকে Cookie চুরি কমায়) |
| **SameSite**          | Cross-site Request-এ পাঠানো সীমিত করে (**CSRF** প্রতিরোধ)      |

### Sessions

**Definition:** A **Session** stores user state **on the server**, while the client holds only a **Session ID** (usually in a cookie).

- Session ID-র সাধারণ নাম: `PHPSESSID` (PHP), `JSESSIONID` (Java/JSP), `ASP.NET_SessionId` (ASP.NET)।
- Browser বন্ধ হলে বা Timeout হলে Session শেষ হয়।

### Cookie vs Session

| বৈশিষ্ট্য        | **Cookie**                                       | **Session**                                      |
| ---------------- | ------------------------------------------------ | ------------------------------------------------ |
| ডেটা কোথায় থাকে | **Client (Browser)**                             | **Server** (Client-এ শুধু Session ID)            |
| নিরাপত্তা        | কম (Client-এ দৃশ্যমান/পরিবর্তনযোগ্য)             | বেশি                                             |
| আকার সীমা        | ~4 KB                                            | Server-এর Memory/Storage অনুযায়ী (বড় হতে পারে) |
| মেয়াদ           | নির্ধারণযোগ্য (দীর্ঘ হতে পারে)                   | সাধারণত Browser Session/Timeout পর্যন্ত          |
| Performance      | Server-এ বোঝা নেই, তবে প্রতি Request-এ Data যায় | Server-এ Memory/Storage লাগে                     |
| উদাহরণ           | Language Preference, "Remember Me"               | Login State, Shopping Cart                       |

> **সম্পর্ক:** Session সাধারণত **Cookie-র মাধ্যমেই** Session ID বহন করে। কিন্তু Cookie বন্ধ থাকলে Session ID **URL Rewriting**-এও পাঠানো যায়।

### Web Storage (সংক্ষিপ্ত তুলনা)

| বৈশিষ্ট্য                     | Cookie    | localStorage                       | sessionStorage           |
| ----------------------------- | --------- | ---------------------------------- | ------------------------ |
| Server-কে স্বয়ংক্রিয় পাঠায় | **হ্যাঁ** | না                                 | না                       |
| আকার                          | ~4 KB     | ~5 MB                              | ~5 MB                    |
| মেয়াদ                        | নির্ধারিত | **স্থায়ী** (নিজে না মোছা পর্যন্ত) | **Tab বন্ধ করা পর্যন্ত** |

## 3.6 HTTPS

**Definition:** **HTTPS (HTTP Secure)** is **HTTP over SSL/TLS**, which encrypts communication between client and server.
**ব্যাখ্যা:** HTTP-এর ওপর Encryption স্তর যুক্ত করে ডেটা সুরক্ষিত করা হয়।

HTTPS তিনটি নিশ্চয়তা দেয়:

1. **Confidentiality** (গোপনীয়তা): ডেটা Encrypted, তৃতীয় পক্ষ পড়তে পারে না।
2. **Integrity** (অখণ্ডতা): ডেটা পথে বদলানো হয়নি।
3. **Authentication** (পরিচয় যাচাই): Server প্রকৃতই দাবিকৃত Site, **Digital Certificate** দিয়ে প্রমাণিত।

**মূল তথ্য:**

- Default Port **443**।
- **SSL (Secure Sockets Layer)** এখন অনিরাপদ ও অপ্রচলিত; আধুনিক Standard হলো **TLS (Transport Layer Security)**, যেমন **TLS 1.2, TLS 1.3**।
- Certificate জারি করে **CA (Certificate Authority)**; Format **X.509**; উদাহরণ: Let's Encrypt (বিনামূল্যে CA), DigiCert।
- Browser-এ **Padlock 🔒** আইকন দেখা যায়।

**TLS Handshake (সরলীকৃত):**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (সমর্থিত TLS সংস্করণ ও Cipher)
    S-->>C: ServerHello + Digital Certificate (Public Key সহ)
    Note over C: Certificate যাচাই (CA Trust Chain)
    C->>S: Key Exchange (Session Key তৈরির উপাদান)
    Note over C,S: উভয় পক্ষ একই Symmetric Session Key তৈরি করে
    C->>S: Encrypted Application Data (HTTP)
    S-->>C: Encrypted Application Data (HTTP)
```

> **গুরুত্বপূর্ণ ধারণা:** **Handshake/Key Exchange-এ Asymmetric Cryptography** (Public/Private Key) ব্যবহৃত হয়; পরে **বাস্তব ডেটা Encrypt করতে Symmetric Cryptography** (যেমন AES) ব্যবহৃত হয়, কারণ Symmetric অনেক দ্রুত।
> **TLS 1.3** (2018) Handshake-কে দ্রুত করেছে (সাধারণত এক Round-trip) এবং পুরোনো দুর্বল Algorithm বাদ দিয়েছে।

### HTTP vs HTTPS

| বৈশিষ্ট্য   | **HTTP**                                        | **HTTPS**                                                       |
| ----------- | ----------------------------------------------- | --------------------------------------------------------------- |
| Port        | **80**                                          | **443**                                                         |
| Encryption  | নেই (Plain Text)                                | **আছে (SSL/TLS)**                                               |
| Certificate | লাগে না                                         | **SSL/TLS Certificate** লাগে                                    |
| নিরাপত্তা   | অনিরাপদ (Eavesdropping/Man-in-the-Middle ঝুঁকি) | নিরাপদ                                                          |
| URL Prefix  | `http://`                                       | `https://`                                                      |
| গতি         | সামান্য দ্রুত                                   | Handshake-এর জন্য সামান্য ধীর (আধুনিক সংস্করণে পার্থক্য খুব কম) |
| SEO         | —                                               | Search Engine সাধারণত **HTTPS-কে অগ্রাধিকার** দেয়              |

**ব্যাংকিং ও ই-কমার্স প্রেক্ষাপট:** Internet Banking, Mobile Financial Service (MFS) ও Payment Gateway Page-এ Login/Payment তথ্য পাঠানোর জন্য **HTTPS বাধ্যতামূলক অনুশীলন**। (Bangladesh Bank-এর নির্দিষ্ট নীতিমালার ধারা নম্বর বা সর্বশেষ বিধান — **নিশ্চিত নই**।)

> **Trap (গুরুত্বপূর্ণ):**
>
> - HTTPS মানে Website **বিশ্বস্ত বা ক্ষতিকর নয়**, এমন নয়। Phishing Site-ও HTTPS ও Padlock ব্যবহার করতে পারে। HTTPS শুধু **যোগাযোগ সুরক্ষিত** করে।
> - HTTPS **URL-এর Path ও Query Encrypt করে** (Network-এর মাঝের পক্ষ দেখতে পায় না), তবে **Domain Name ও IP** সাধারণত দেখা যায় (DNS Query ও SNI-র কারণে)।

## 3.7 Common Confusions & Exam Traps (Section 3)

| ফাঁদ                     | সঠিক ধারণা                                                |
| ------------------------ | --------------------------------------------------------- |
| HTTP Stateful            | HTTP **Stateless**; State রাখতে Cookie/Session/Token লাগে |
| HTTP সবসময় TCP          | HTTP/3 চলে **QUIC (UDP)**-এ                               |
| POST নিরাপদ/Encrypted    | Encryption দেয় **HTTPS**, POST নয়                       |
| DELETE Safe              | DELETE **Idempotent কিন্তু Safe নয়**                     |
| 401 = 403                | 401 = Authentication, 403 = Authorization (অনুমতি নেই)    |
| 502 = 504                | 502 = অবৈধ Response, 504 = Timeout                        |
| 301 = 302                | 301 স্থায়ী, 302 সাময়িক                                  |
| Cookie Server-এ থাকে     | Cookie **Client**-এ; Session **Server**-এ                 |
| HTTPS পুরোটাই Asymmetric | Handshake-এ Asymmetric, ডেটায় **Symmetric**              |
| HTTPS = ওয়েবসাইট নিরাপদ | শুধু **যোগাযোগ** নিরাপদ; Site প্রতারণামূলক হতে পারে       |
| SSL এখনও Standard        | SSL অপ্রচলিত; এখন **TLS**                                 |
| Referer বানান ঠিক        | Standard-এ বানানটি **Referer** (Referrer নয়)             |

---

# Section 4: Important MCQs (২০টি)

> **বণ্টন:** Easy 6, Medium 8, Tricky 6 | সঠিক উত্তর: ক-৫, খ-৫, গ-৫, ঘ-৫

### প্রশ্ন ১ 🟢 (Easy)

Internet-এর পূর্বসূরি (Predecessor) নেটওয়ার্ক কোনটি?

- ক) Ethernet
- খ) ARPANET
- গ) Bluetooth
- ঘ) Intranet

✅ **উত্তর: খ**
**ব্যাখ্যা:** ARPANET (1969, US Department of Defense) থেকে Internet-এর বিকাশ।
ক) Ethernet হলো LAN Technology। গ) Bluetooth হলো স্বল্প-দূরত্বের Wireless Technology। ঘ) Intranet হলো প্রতিষ্ঠানের Private Network।

---

### প্রশ্ন ২ 🟢 (Easy)

IPv6 Address কত bit-এর?

- ক) 32
- খ) 64
- গ) 48
- ঘ) 128

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** IPv6 = **128 bit** (IPv4 = 32 bit)।
ক) 32 bit হলো IPv4। খ) 64 bit IPv6-এর Network/Interface অংশের সাধারণ আকার, পূর্ণ Address নয়। গ) 48 bit হলো MAC Address।

---

### প্রশ্ন ৩ 🟢 (Easy)

`www.bb.org.bd`-এ সর্বশেষ অংশ `bd` কোন ধরনের Domain?

- ক) Country Code Top-Level Domain (ccTLD)
- খ) Subdomain
- গ) Generic TLD (gTLD)
- ঘ) Fragment

✅ **উত্তর: ক**
**ব্যাখ্যা:** `.bd` বাংলাদেশের **ccTLD**।
খ) Subdomain হলো `www`-এর মতো বাম দিকের অংশ। গ) gTLD হলো .com/.org-এর মতো সাধারণ TLD। ঘ) Fragment হলো URL-এর `#` অংশ।

---

### প্রশ্ন ৪ 🟡 (Medium)

DNS-এ কোন Record Email Server নির্দেশ করে?

- ক) A
- খ) CNAME
- গ) MX
- ঘ) PTR

✅ **উত্তর: গ**
**ব্যাখ্যা:** **MX (Mail Exchange)** Record Email Server চিহ্নিত করে।
ক) A = Domain → IPv4। খ) CNAME = Alias। ঘ) PTR = Reverse DNS (IP → নাম)।

---

### প্রশ্ন ৫ 🟡 (Medium)

নিচের কোন IP Address **Private**?

- ক) 172.32.5.1
- খ) 172.20.10.5
- গ) 192.169.1.1
- ঘ) 11.0.0.1

✅ **উত্তর: খ**
**ব্যাখ্যা:** Private Range: 10.x.x.x, **172.16–172.31**, 192.168.x.x। 172.20.10.5 এই পরিসরে পড়ে।
ক) 172.32 পরিসরের বাইরে (Public)। গ) Private হলো 192.**168**, 192.169 নয়। ঘ) Private হলো 10.x, 11.x নয়।

---

### প্রশ্ন ৬ 🟢 (Easy)

HTTP-এর Default Port কত?

- ক) 80
- খ) 443
- গ) 21
- ঘ) 53

✅ **উত্তর: ক**
**ব্যাখ্যা:** HTTP = **80**।
খ) 443 হলো HTTPS। গ) 21 হলো FTP (Control)। ঘ) 53 হলো DNS।

---

### প্রশ্ন ৭ 🟡 (Medium)

3-Tier Architecture-এ Business Logic সাধারণত কোন Tier-এ থাকে?

- ক) Presentation Tier
- খ) Data Tier
- গ) Application Tier
- ঘ) Network Tier

✅ **উত্তর: গ**
**ব্যাখ্যা:** Business Logic **Application (Logic) Tier**-এর কাজ।
ক) Presentation Tier শুধু UI দেখায়। খ) Data Tier ডেটা সংরক্ষণ করে। ঘ) "Network Tier" 3-Tier মডেলের অংশ নয়।

---

### প্রশ্ন ৮ 🟡 (Medium)

নিচের কোন HTTP Method **Idempotent নয়**?

- ক) GET
- খ) PUT
- গ) DELETE
- ঘ) POST

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** POST বারবার পাঠালে বারবার নতুন Resource/ফলাফল তৈরি হতে পারে।
ক) GET কেবল পড়ে, ফলাফল একই। খ) PUT একই ডেটা দিয়ে বারবার Replace করলে অবস্থা একই থাকে। গ) DELETE একবার মোছার পর আবার মুছলেও চূড়ান্ত অবস্থা একই।

---

### প্রশ্ন ৯ 🟢 (Easy)

HTTP Status Code **404** কী নির্দেশ করে?

- ক) Not Found
- খ) Forbidden
- গ) Bad Gateway
- ঘ) Unauthorized

✅ **উত্তর: ক**
**ব্যাখ্যা:** 404 = **Not Found** (Resource পাওয়া যায়নি)।
খ) Forbidden = 403। গ) Bad Gateway = 502। ঘ) Unauthorized = 401।

---

### প্রশ্ন ১০ 🔴 (Tricky)

Login না করে সুরক্ষিত Resource চাইলে HTTP Specification অনুযায়ী উপযুক্ত Status Code কোনটি?

- ক) 403
- খ) 401
- গ) 404
- ঘ) 400

✅ **উত্তর: খ**
**ব্যাখ্যা:** **401** = Authentication প্রয়োজন (পরিচয় যাচাই হয়নি)।
ক) 403 হলো পরিচয় জানা সত্ত্বেও অনুমতি না থাকা। গ) 404 হলো Resource না পাওয়া (যদিও কিছু Server নিরাপত্তার জন্য অস্তিত্ব লুকাতে 404 দেয়)। ঘ) 400 হলো Request-এর গঠনগত ত্রুটি।

---

### প্রশ্ন ১১ 🔴 (Tricky)

Reverse Proxy/Gateway যদি Upstream Server থেকে **সময়মতো কোনো Response না পায়**, তবে কোন Status Code দেওয়া হয়?

- ক) 500
- খ) 502
- গ) 504
- ঘ) 503

✅ **উত্তর: গ**
**ব্যাখ্যা:** **504 Gateway Timeout** = Upstream থেকে সময়মতো উত্তর আসেনি।
ক) 500 হলো Server-এর সাধারণ অভ্যন্তরীণ ত্রুটি। খ) 502 হলো Upstream থেকে **অবৈধ** Response আসা। ঘ) 503 হলো Server সাময়িকভাবে অনুপলব্ধ (Overload/Maintenance)।

---

### প্রশ্ন ১২ 🟡 (Medium)

Session সম্পর্কে কোনটি সঠিক?

- ক) Session-এর পুরো ডেটা Client-এর Browser-এ থাকে
- খ) Session ব্যবহার করলে HTTP Stateful Protocol হয়ে যায়
- গ) Session ID কখনোই Cookie-তে রাখা যায় না
- ঘ) Session ডেটা সাধারণত Server-এ থাকে এবং Client-এ শুধু Session ID থাকে

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** Server-এ ডেটা, Client-এ কেবল ID।
ক) ডেটা Client-এ থাকে Cookie-র ক্ষেত্রে, Session-এ নয়। খ) HTTP Stateless-ই থাকে; State Management Application স্তরে হয়। গ) Session ID সাধারণত Cookie-তেই রাখা হয়।

---

### প্রশ্ন ১৩ 🔴 (Tricky)

HTTPS-এ Handshake-এর পর **বাস্তব ডেটা** Encrypt করতে কোন ধরনের Encryption ব্যবহৃত হয়?

- ক) Symmetric Encryption
- খ) শুধু Asymmetric Encryption
- গ) শুধু Hashing
- ঘ) Steganography

✅ **উত্তর: ক**
**ব্যাখ্যা:** Handshake-এ Asymmetric দিয়ে Session Key বিনিময় হয়; এরপর দ্রুততার জন্য **Symmetric** (যেমন AES) ব্যবহৃত হয়।
খ) Asymmetric ধীর, তাই পুরো ডেটার জন্য ব্যবহার হয় না। গ) Hashing একমুখী, Encryption নয় (Integrity-তে সহায়ক)। ঘ) Steganography হলো তথ্য লুকানোর কৌশল, HTTPS-এর অংশ নয়।

---

### প্রশ্ন ১৪ 🟡 (Medium)

**Extranet**-এর সঠিক বর্ণনা কোনটি?

- ক) সবার জন্য উন্মুক্ত Public Network
- খ) শুধু প্রতিষ্ঠানের অভ্যন্তরীণ কর্মীদের জন্য, বাইরের কারও Access নেই
- গ) Intranet-এর একটি নিয়ন্ত্রিত অংশ, যা বিশ্বস্ত বাইরের পক্ষ (Partner/Supplier) ব্যবহার করতে পারে
- ঘ) শুধু একটি Computer-এ সীমাবদ্ধ Network

✅ **উত্তর: গ**
**ব্যাখ্যা:** Extranet = Intranet-এর নিয়ন্ত্রিত বিস্তার, অনুমোদিত বাইরের পক্ষের জন্য।
ক) এটি Internet। খ) এটি Intranet। ঘ) এটি Network-ই নয় (Standalone)।

---

### প্রশ্ন ১৫ 🔴 (Tricky)

URL-এর কোন অংশ Browser সাধারণত Server-কে পাঠায় **না**?

- ক) Query String
- খ) Fragment (`#section`)
- গ) Path
- ঘ) Host (Host Header হিসেবে)

✅ **উত্তর: খ**
**ব্যাখ্যা:** Fragment শুধু Browser ব্যবহার করে (Page-এর নির্দিষ্ট অংশে যেতে), Server-কে পাঠানো হয় না।
ক) Query String Request Line-এর অংশ। গ) Path Request Line-এর অংশ। ঘ) Host `Host` Header-এ যায়।

---

### প্রশ্ন ১৬ 🔴 (Tricky)

URL ও URI সম্পর্কে কোনটি সঠিক?

- ক) URI হলো URL-এর উপসেট
- খ) URL ও URI সম্পূর্ণ একই জিনিস
- গ) URN হলো URL-এর একটি প্রকার
- ঘ) সব URL-ই URI, কিন্তু সব URI URL নয়

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** URL ও URN উভয়ই URI-এর উপসেট।
ক) উল্টো; URL হলো URI-এর উপসেট। খ) একই নয়; URI বৃহত্তর ধারণা। গ) URN আলাদা প্রকার (নাম দিয়ে শনাক্ত), URL-এর প্রকার নয়।

---

### প্রশ্ন ১৭ 🟡 (Medium)

HTTP/3 কোন Transport Protocol-এর ওপর ভিত্তি করে চলে?

- ক) QUIC (UDP-এর ওপর)
- খ) TCP
- গ) SCTP
- ঘ) ICMP

✅ **উত্তর: ক**
**ব্যাখ্যা:** HTTP/3 চলে **QUIC**-এ, যা **UDP**-এর ওপর নির্মিত।
খ) HTTP/1.1 ও HTTP/2 TCP ব্যবহার করে। গ) SCTP HTTP-এর জন্য ব্যবহৃত হয় না। ঘ) ICMP হলো Diagnostic/Error Message Protocol।

---

### প্রশ্ন ১৮ 🟡 (Medium)

সাধারণ DNS Query সাধারণত কোন Protocol ও Port ব্যবহার করে?

- ক) TCP 80
- খ) UDP 53
- গ) TCP 25
- ঘ) UDP 67

✅ **উত্তর: খ**
**ব্যাখ্যা:** সাধারণ DNS Query = **UDP 53** (Zone Transfer ও বড় Response-এ TCP 53)।
ক) TCP 80 হলো HTTP। গ) TCP 25 হলো SMTP। ঘ) UDP 67 হলো DHCP Server।

---

### প্রশ্ন ১৯ 🟢 (Easy)

Web Application চালানোর ক্ষেত্রে ব্যবহারকারীর Web Browser কোন ধরনের Client?

- ক) Fat Client
- খ) Peer Node
- গ) Thin Client
- ঘ) Database Client (2-tier)

✅ **উত্তর: গ**
**ব্যাখ্যা:** বেশিরভাগ Processing Server-এ হয়, Browser শুধু UI দেখায়, তাই **Thin Client**।
ক) Fat Client-এ পুরো Application Install করা থাকে। খ) Peer Node হলো P2P Network-এর ধারণা। ঘ) Browser সরাসরি Database-এ যুক্ত হয় না।

---

### প্রশ্ন ২০ 🔴 (Tricky)

Peer-to-Peer (P2P) Network সম্পর্কে কোনটি সঠিক?

- ক) প্রতিটি P2P Network-এ অবশ্যই একটি কেন্দ্রীয় Server থাকে
- খ) P2P-তে প্রতিটি Node শুধু Client-এর ভূমিকা পালন করে
- গ) P2P-তে Single Point of Failure সবচেয়ে বেশি
- ঘ) প্রতিটি Node একই সাথে Client ও Server হিসেবে কাজ করতে পারে

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** P2P-তে Node-গুলো Client ও Server উভয় ভূমিকা পালন করে।
ক) বেশিরভাগ P2P-তে কেন্দ্রীয় Server থাকে না (শুধু Hybrid P2P-তে Index Server থাকে)। খ) Node Client ও Server দুই-ই। গ) Single Point of Failure Client-Server-এর বৈশিষ্ট্য।

---

# Section 5: Quick Revision & Memory Tricks

## 5.1 এক লাইনের পার্থক্য

| তুলনা                | এক লাইনে                                                          |
| -------------------- | ----------------------------------------------------------------- |
| Internet vs WWW      | Internet = **নেটওয়ার্ক**; WWW = তার ওপর **একটি Service**         |
| Intranet vs Extranet | Intranet = **শুধু ভেতরের**; Extranet = **বিশ্বস্ত বাইরের পক্ষসহ** |
| URL vs URI           | সব URL-ই URI, উল্টোটা নয়                                         |
| IPv4 vs IPv6         | **32 bit** dotted-decimal বনাম **128 bit** hex                    |
| Tier vs Layer        | Tier = **Physical**; Layer = **Logical**                          |
| Thin vs Fat Client   | Thin = **Server-এ কাজ**; Fat = **Client-এ কাজ**                   |
| Client-Server vs P2P | কেন্দ্রীয় **Server** বনাম প্রতিটি Node **Client+Server**         |
| GET vs POST          | GET = **URL-এ, Idempotent**; POST = **Body-তে, Idempotent নয়**   |
| 401 vs 403           | 401 = **Login লাগবে**; 403 = **অনুমতি নেই**                       |
| Cookie vs Session    | Cookie = **Client-এ**; Session = **Server-এ**                     |
| HTTP vs HTTPS        | **80, Plain** বনাম **443, Encrypted (TLS)**                       |

## 5.2 Memory Tricks

- **Status Code:** "**২ সফল, ৩ সরাও, ৪ তুমি ভুল, ৫ আমি ভুল**"
- **Private IP:** "**১০** পুরোটা, **১৭২.১৬ থেকে ৩১**, **১৯২.১৬৮**"
- **IPv6-এর AAAA Record:** চারটি A = IPv4-এর (32 bit) **৪ গুণ** (128 bit)
- **Safe Method:** "**GHOT**" = **G**ET, **H**EAD, **O**PTIONS, **T**RACE; Idempotent = Safe + **PUT + DELETE**
- **Tier তুলনা:** 1-tier → সব একসাথে; 2-tier → Client ↔ DB; 3-tier → Client ↔ **App** ↔ DB
- **502 বনাম 504:** 502 = **B**ad (খারাপ Response); 504 = **T**imeout (সময় শেষ)
- **HTTPS ডেটা:** "**চাবি বদলাতে Asymmetric, মাল পাঠাতে Symmetric**"

## 5.3 গুরুত্বপূর্ণ Port (এই Part-সংশ্লিষ্ট)

| Service | Port                          |
| ------- | ----------------------------- |
| HTTP    | **80**                        |
| HTTPS   | **443**                       |
| DNS     | **53** (UDP/TCP); DoT **853** |
| DHCP    | 67 (Server), 68 (Client)      |

> অন্যান্য Port (SMTP, POP3, IMAP, FTP, SSH) **Part 3**-এ বিস্তারিত।

## 5.4 Last-Minute Checklist ✅

- [ ] Internet ≠ WWW, Intranet/Extranet-এর পার্থক্য
- [ ] IPv4 (32 bit) বনাম IPv6 (128 bit); Private Range; Class A = 1–126
- [ ] DNS Record: A, AAAA, MX, CNAME, NS, PTR, TXT; DNS Port 53
- [ ] URL-এর অংশ, Fragment Server-এ যায় না; URL ⊂ URI
- [ ] Tier (Physical) বনাম Layer (Logical); 1/2/3/n-tier
- [ ] Safe ও Idempotent Method; GET বনাম POST
- [ ] Status Code: 200/201/204, 301/302/304, 400/401/403/404, 500/502/503/504
- [ ] Cookie (Client) বনাম Session (Server); HttpOnly, Secure, SameSite
- [ ] HTTPS = HTTP + TLS, Port 443, Handshake-এ Asymmetric, ডেটায় Symmetric
- [ ] HTTP/2 (Multiplexing), HTTP/3 (QUIC/UDP)

---

**➡️ পরবর্তী:** Part 2 (HTML/CSS, JavaScript, Server-side Technologies, Web Services/API)
