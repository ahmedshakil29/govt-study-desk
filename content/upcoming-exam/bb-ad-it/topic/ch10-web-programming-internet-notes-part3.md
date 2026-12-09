# ch10-WP,IT,CSA - Part 3

# 🌐 Web Programming, Internet Technology ও Client-Server Architecture — Part 3

> **Bangladesh Bank Assistant Director (ICT) — Preliminary MCQ Exam Notes**
> **Part 3 কভার করে:** Hosting/CDN/Load Balancer/Caching/Proxy/SEO → Email/FTP/Browser → Web Security/MVC/CMS/E-commerce/E-governance
> **Source:** নিজের জ্ঞান (Book/PDF নেই)। যেখানে নিশ্চিত নই, সেখানে "নিশ্চিত নই" লেখা আছে। মতভেদ থাকলে ⚠️ চিহ্ন আছে।

**Part 3 সূচি**

| Section | বিষয়                                                                              |
| ------- | ---------------------------------------------------------------------------------- |
| 8       | Web Hosting, CDN, Load Balancer, Caching, Proxy/Reverse Proxy, Search Engine ও SEO |
| 9       | Email System (SMTP, POP3, IMAP, MIME), FTP, Web Browser                            |
| 10      | Web Security, MVC ও Framework, CMS, E-commerce, E-governance                       |
| 11      | Important MCQs (২০টি)                                                              |
| 12      | Quick Revision & Memory Tricks (পুরো Chapter-এর জন্য)                              |

---

# Section 8: Hosting, Delivery ও Search

## 8.1 Web Hosting

**Definition:** **Web hosting** is a service that provides storage space and connectivity on a server so that a website can be accessed over the Internet.
**ব্যাখ্যা:** Domain হলো **ঠিকানা**, Hosting হলো সেই ঠিকানার **জমি/বাড়ি** (যেখানে Website-এর ফাইল থাকে)। দুটি আলাদা সেবা।

### Hosting-এর ধরন

| ধরন                              | বর্ণনা                                                                                                      | খরচ              | নিয়ন্ত্রণ/Performance                  |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------- | --------------------------------------- |
| **Shared Hosting**               | একটি Physical Server-এর Resource (CPU, RAM) **অনেক Website ভাগাভাগি** করে                                   | **সবচেয়ে কম**   | কম; অন্য Site-এর চাপে প্রভাবিত হতে পারে |
| **VPS (Virtual Private Server)** | একটি Server **Virtualization**-এর মাধ্যমে ভাগ হয়; প্রতিটি VPS-এর নির্দিষ্ট Resource ও **Root Access**      | মাঝারি           | ভালো                                    |
| **Dedicated Hosting**            | একটি **পুরো Physical Server** একজন গ্রাহকের                                                                 | **বেশি**         | **সর্বোচ্চ** নিয়ন্ত্রণ ও Performance   |
| **Cloud Hosting**                | **একাধিক সংযুক্ত Server (Cluster)-এ** Site চলে; Resource প্রয়োজনমতো বাড়ানো/কমানো যায় (**Pay-as-you-go**) | ব্যবহার অনুযায়ী | **উচ্চ Scalability ও Availability**     |
| **Colocation**                   | গ্রাহক **নিজের Server** Provider-এর Data Centre-তে (Power, Cooling, Bandwidth সহ) রাখে                      | বেশি             | গ্রাহকের পূর্ণ নিয়ন্ত্রণ               |
| **Managed Hosting**              | Provider Server-এর রক্ষণাবেক্ষণ, Update ও নিরাপত্তা দেখে                                                    | বেশি             | সহজ ব্যবস্থাপনা                         |
| **Reseller Hosting**             | কেউ Hosting কিনে নিজে অন্যদের কাছে বিক্রি করে                                                               | —                | —                                       |

> **Trap:** Cloud Hosting-এ একটি Server ব্যর্থ হলে অন্যগুলো কাজ চালিয়ে যায়, ফলে **Single Point of Failure কম**। Shared Hosting-এ একটি Site-এর অতিরিক্ত চাপ অন্যদের ধীর করতে পারে ("Noisy Neighbor")।

**মূল শব্দ:**

- **Bandwidth:** নির্দিষ্ট সময়ে ডেটা স্থানান্তরের সর্বোচ্চ ক্ষমতা/পরিমাণ।
- **Uptime:** Server চালু থাকার শতকরা হার।
- **SLA (Service Level Agreement):** সেবার মান/Uptime-এর প্রতিশ্রুতিপত্র।
- **Control Panel:** cPanel, Plesk (Hosting ব্যবস্থাপনার GUI)।

**Uptime ও বার্ষিক Downtime (ধাপে ধাপে হিসাব):**

```
বছরে মোট সময় = 365 × 24 = 8760 ঘণ্টা

99.9%   Uptime → Downtime = 0.1%    × 8760 = 8.76 ঘণ্টা  (≈ 8 ঘণ্টা 45 মিনিট)
99.99%  Uptime → Downtime = 0.01%   × 8760 = 0.876 ঘণ্টা ≈ 52.6 মিনিট
99.999% Uptime → Downtime = 0.001%  × 8760 = 0.0876 ঘণ্টা ≈ 5.26 মিনিট ("Five Nines")
```

**Data Centre Tier (Uptime Institute):**

| Tier         | বৈশিষ্ট্য                                                | প্রত্যাশিত Availability |
| ------------ | -------------------------------------------------------- | ----------------------- |
| Tier I       | Redundancy নেই (Basic)                                   | ~99.671%                |
| Tier II      | আংশিক Redundancy                                         | ~99.741%                |
| **Tier III** | **Concurrently Maintainable** (বন্ধ না করে রক্ষণাবেক্ষণ) | **~99.982%**            |
| **Tier IV**  | **Fault Tolerant** (সর্বোচ্চ)                            | **~99.995%**            |

**বাংলাদেশ প্রেক্ষাপট:** সরকারি জাতীয় ডেটা সেন্টার (National Data Center) পরিচালনা করে **BCC (Bangladesh Computer Council)**; ICT Division-এর অধীনে **Bangabandhu Hi-Tech City (কালিয়াকৈর)**-এ Data Centre রয়েছে। Tier-সংক্রান্ত নির্দিষ্ট সনদ ও সর্বশেষ তথ্য — **নিশ্চিত নই**।

## 8.2 CDN (Content Delivery Network)

**Definition:** A **CDN** is a geographically distributed network of servers (**edge servers / Points of Presence**) that cache and deliver web content to users from a location **closer** to them.
**ব্যাখ্যা:** মূল Server (Origin) যদি যুক্তরাষ্ট্রে থাকে, ঢাকার ব্যবহারকারীকে প্রতিবার সেখান থেকে ছবি/ভিডিও আনতে হয় না; ঢাকার কাছের Edge Server থেকে দ্রুত পায়।

```mermaid
flowchart LR
    U1["User (ঢাকা)"] --> E1["Edge Server (কাছের PoP)"]
    U2["User (লন্ডন)"] --> E2["Edge Server (লন্ডন)"]
    E1 -->|"Cache Miss হলে"| O["Origin Server (মূল Server)"]
    E2 -->|"Cache Miss হলে"| O
    E1 -.->|"Cache Hit হলে সরাসরি উত্তর"| U1
```

**সুবিধা:**

1. **Latency কমে** (ব্যবহারকারীর কাছ থেকে সরবরাহ), Page Load দ্রুত।
2. **Origin Server-এর চাপ ও Bandwidth খরচ কমে।**
3. **Availability ও Scalability** বাড়ে (Traffic Spike সামলানো)।
4. **DDoS প্রতিরোধে** সহায়ক।

**কী Cache করে:** মূলত **Static Content** (ছবি, CSS, JavaScript, ভিডিও, ফন্ট); আধুনিক CDN কিছু Dynamic Content ও API Response-ও Cache/Accelerate করতে পারে।

**জনপ্রিয় CDN:** **Cloudflare, Akamai, Amazon CloudFront, Fastly**।

**ব্যবহারকারীকে Edge-এ পাঠানোর কৌশল:** **DNS-ভিত্তিক Routing** বা **Anycast**।

> **Trap:** CDN ও Hosting **এক নয়**। CDN মূল Hosting-এর **বিকল্প নয়**, বরং তার **সামনে বসে সহায়তা** করে। Origin Server ছাড়া CDN-এর মূল কনটেন্ট থাকে না।
> **Cache Hit** = Edge-এ কনটেন্ট পাওয়া গেছে; **Cache Miss** = পাওয়া যায়নি, Origin থেকে আনতে হয়।

## 8.3 Load Balancer

**Definition:** A **load balancer** distributes incoming network/application traffic across multiple servers to improve **availability, scalability and reliability**.
**ব্যাখ্যা:** ব্যাংকের কাউন্টারে ভিড় হলে একজন কর্মকর্তা গ্রাহকদের ভিন্ন ভিন্ন কাউন্টারে পাঠান, এটাই Load Balancer।

```mermaid
flowchart LR
    C["Clients"] --> LB["Load Balancer"]
    LB --> S1["Server 1"]
    LB --> S2["Server 2"]
    LB --> S3["Server 3"]
    S1 --> DB[("Database")]
    S2 --> DB
    S3 --> DB
```

**সুবিধা:** Single Server-এর ওপর চাপ কমে, **High Availability** (একটি Server বন্ধ হলে বাকিগুলো কাজ চালায়), **Horizontal Scaling** সহজ, **Health Check** (অসুস্থ Server-কে Traffic পাঠানো বন্ধ)।

**Horizontal বনাম Vertical Scaling:**

- **Horizontal (Scale Out):** **Server সংখ্যা বাড়ানো** (Load Balancer লাগে)।
- **Vertical (Scale Up):** **একই Server-এর** CPU/RAM বাড়ানো (সীমা আছে ও Downtime লাগতে পারে)।

### Load Balancing Algorithm

| Algorithm                | কীভাবে কাজ করে                                                                 |
| ------------------------ | ------------------------------------------------------------------------------ |
| **Round Robin**          | **ক্রমানুসারে** প্রতিটি Server-কে একটি করে Request (S1→S2→S3→S1...)            |
| **Weighted Round Robin** | বেশি ক্ষমতার Server বেশি Request পায় (Weight অনুযায়ী)                        |
| **Least Connections**    | **সবচেয়ে কম সক্রিয় Connection**-যুক্ত Server-কে পাঠায়                       |
| **Least Response Time**  | সবচেয়ে দ্রুত Response দেওয়া ও কম Connection-যুক্ত Server                     |
| **IP Hash**              | Client IP-র Hash থেকে Server নির্ধারণ; **একই Client সবসময় একই Server-এ** যায় |
| **Random**               | এলোমেলোভাবে                                                                    |

**Layer 4 বনাম Layer 7 Load Balancer:**

| বৈশিষ্ট্য | **Layer 4 (Transport)**                                 | **Layer 7 (Application)**                              |
| --------- | ------------------------------------------------------- | ------------------------------------------------------ |
| ভিত্তি    | **IP Address ও Port** (TCP/UDP)                         | **HTTP কনটেন্ট** (URL, Header, Cookie)                 |
| গতি       | দ্রুত, সরল                                              | তুলনামূলক ধীর, কিন্তু **বুদ্ধিমান Routing**            |
| উদাহরণ    | `/images` ও `/api`-কে আলাদা Server-এ পাঠানো **পারে না** | `/images` → Image Server, `/api` → API Server **পারে** |

**ধরন:** **Hardware** (F5 ইত্যাদি) বনাম **Software** (**Nginx, HAProxy**) বনাম **Cloud** (AWS ELB)।

**Sticky Session (Session Persistence):** একই ব্যবহারকারীর সব Request একই Server-এ পাঠানো (Server-এ Session থাকলে প্রয়োজন)।

> **Trap:** Load Balancer নিজেই **Single Point of Failure** হতে পারে, তাই বাস্তবে **Redundant জোড়া (Active-Passive/Active-Active)** ব্যবহৃত হয়।
> **Load Balancer বনাম Reverse Proxy:** Reverse Proxy-ই অনেক সময় Load Balancing করে; Load Balancer-এর প্রধান কাজ Traffic ভাগ করা, Reverse Proxy-র কাজ আরও বিস্তৃত (SSL, Cache, Security)।

## 8.4 Caching

**Definition:** **Caching** is storing copies of data in a faster location so future requests can be served more quickly.
**ব্যাখ্যা:** বারবার একই তথ্য আনতে না গিয়ে কাছে রাখা কপি থেকে দ্রুত দেওয়া।

**Cache-এর স্তর/ধরন:**

| স্তর                              | উদাহরণ                                |
| --------------------------------- | ------------------------------------- |
| **Browser Cache**                 | ব্যবহারকারীর Browser-এ (ছবি, CSS, JS) |
| **Proxy Cache**                   | Organization/ISP-র Proxy Server-এ     |
| **CDN Cache**                     | Edge Server-এ                         |
| **Server-side/Application Cache** | **Redis, Memcached** (In-memory)      |
| **Database Cache**                | Query Result Cache                    |
| **DNS Cache**                     | Resolver ও OS-এ (Part 1)              |

**মূল শব্দ:** **Cache Hit/Miss**, **TTL (Time To Live)** (কতক্ষণ বৈধ), **Cache Invalidation** (পুরোনো কপি সরানো), **Cache Hit Ratio**।

### HTTP Caching Header

| Header                                | কাজ                                                                                    |
| ------------------------------------- | -------------------------------------------------------------------------------------- |
| **Cache-Control**                     | আধুনিক ও প্রধান নিয়ন্ত্রক (`max-age`, `no-cache`, `no-store`, `public`, `private`)    |
| **Expires**                           | মেয়াদ শেষের নির্দিষ্ট তারিখ (পুরোনো পদ্ধতি; `max-age` থাকলে সেটি **অগ্রাধিকার** পায়) |
| **ETag**                              | Resource-এর সংস্করণের **শনাক্তকারী (Fingerprint)**                                     |
| **Last-Modified**                     | শেষ পরিবর্তনের সময়                                                                    |
| **If-None-Match / If-Modified-Since** | Conditional Request: Browser পুরোনো ETag/তারিখ পাঠিয়ে জিজ্ঞাসা করে                    |

**Conditional Request-এর প্রবাহ:**

```
প্রথমবার:   Browser ── GET /logo.png ──────────────────► Server
            Browser ◄── 200 OK + ETag: "v1" + ছবি ─────── Server

পরের বার:  Browser ── GET /logo.png + If-None-Match: "v1" ─► Server
            Browser ◄── 304 Not Modified (Body ছাড়া) ─────── Server
            → Browser নিজের Cache-এর কপি ব্যবহার করে
```

**Cache-Control নির্দেশ:**

| নির্দেশ        | অর্থ                                                                                       |
| -------------- | ------------------------------------------------------------------------------------------ |
| `max-age=3600` | ৩৬০০ সেকেন্ড (১ ঘণ্টা) বৈধ                                                                 |
| **`no-cache`** | Cache **করা যায়**, কিন্তু ব্যবহারের আগে **Server-এর কাছে যাচাই (Revalidate) বাধ্যতামূলক** |
| **`no-store`** | **কোথাও সংরক্ষণ করা নিষিদ্ধ** (সংবেদনশীল ডেটা, যেমন Banking Page)                          |
| `public`       | Shared Cache (CDN/Proxy)-ও রাখতে পারে                                                      |
| `private`      | শুধু ব্যবহারকারীর Browser রাখতে পারে                                                       |

> **ভয়ংকর ফাঁদ:** **`no-cache` ≠ `no-store`**। `no-cache` মানে "যাচাই ছাড়া ব্যবহার করো না" (সংরক্ষণ করা যায়); **`no-store` মানে "কিছুই সংরক্ষণ করো না"**।

**Redis বনাম Memcached:** দুটিই **In-memory Key-Value Store**। **Redis** আরও উন্নত ডেটা কাঠামো (List, Set, Hash) ও **Persistence** সমর্থন করে; **Memcached** সরল, শুধু Key-Value Cache।

**ব্যাংকিং ও নিরাপত্তা:** Internet Banking-এর সংবেদনশীল Page-এ `Cache-Control: no-store` ব্যবহার করা ভালো অনুশীলন, যাতে শেয়ার্ড কম্পিউটারে তথ্য থেকে না যায়।

**Hard Refresh:** `Ctrl + F5` (বা `Ctrl + Shift + R`) Browser Cache এড়িয়ে নতুন কপি আনে।

## 8.5 Proxy ও Reverse Proxy

### Forward Proxy (সাধারণ Proxy)

**Definition:** A **forward proxy** sits **in front of clients**, forwards their requests to the Internet on their behalf, and hides the **client's** identity from the destination server.

- **Client-এর পক্ষে** Server-এ Request পাঠায়।
- **ব্যবহার:** Content Filtering, Access Control, **Caching**, ব্যবহারকারীর IP লুকানো/নিয়ন্ত্রণ, প্রতিষ্ঠানের Internet পর্যবেক্ষণ।
- উদাহরণ: **Squid**।

### Reverse Proxy

**Definition:** A **reverse proxy** sits **in front of servers**, receives client requests, forwards them to appropriate backend servers, and hides the **servers'** identity from clients.

- **Server-এর পক্ষে** Client-এর Request গ্রহণ করে।
- **ব্যবহার:** **Load Balancing, SSL/TLS Termination, Caching, Compression, Security (Hide Backend, WAF)**।
- উদাহরণ: **Nginx, HAProxy, Cloudflare**।

```
Forward Proxy:                              Reverse Proxy:
Client ──► [Proxy] ──► Internet/Server      Client ──► Internet ──► [Reverse Proxy] ──► Server 1
(Server জানে না আসল Client কে)                                                     └──► Server 2
                                            (Client জানে না আসল Server কোনটি)
```

| বৈশিষ্ট্য         | **Forward Proxy**                      | **Reverse Proxy**                                    |
| ----------------- | -------------------------------------- | ---------------------------------------------------- |
| অবস্থান           | **Client-এর সামনে**                    | **Server-এর সামনে**                                  |
| কার পরিচয় লুকায় | **Client-এর**                          | **Server-এর**                                        |
| কে সেট করে        | Client/প্রতিষ্ঠান (Client কনফিগার করে) | Server-এর মালিক (Client জানেও না)                    |
| মূল উদ্দেশ্য      | Filtering, Anonymity, Cache            | **Load Balancing, SSL Termination, Security, Cache** |
| উদাহরণ            | Squid, প্রতিষ্ঠানের Gateway            | Nginx, HAProxy, Cloudflare                           |

**অন্যান্য:** **Transparent Proxy** (Client না জেনেই Request এর মধ্য দিয়ে যায়), **SSL Termination** (Reverse Proxy HTTPS Decrypt করে Backend-এ সাধারণ HTTP পাঠায়)।

> **Proxy বনাম VPN:** Proxy সাধারণত **Application-স্তরে** কাজ করে এবং **Default-ভাবে Encrypt করে না**; **VPN** Device-এর **সব Traffic Encrypt** করে একটি নিরাপদ Tunnel-এ পাঠায়।
> **Trap:** Reverse Proxy-তে "Reverse" মানে Client-এর দিকের পরিবর্তে **Server-এর দিকে** কাজ করা।

## 8.6 Search Engine ও SEO

### Search Engine

**Definition:** A **search engine** is a software system that finds web pages matching a user's query and ranks them.

**তিনটি মূল Component ও কার্যক্রম:**

```mermaid
flowchart LR
    A["1. Crawling<br/>Crawler/Spider/Bot<br/>(যেমন Googlebot) Link অনুসরণ করে Page খোঁজে"] --> B["2. Indexing<br/>Page-এর কনটেন্ট বিশ্লেষণ করে<br/>বিশাল Index/Database-এ রাখে"]
    B --> C["3. Ranking<br/>Query এলে Algorithm দিয়ে<br/>প্রাসঙ্গিকতা অনুযায়ী সাজায়"]
    C --> D["SERP<br/>(Search Engine Results Page)"]
```

- **Crawler/Spider/Bot:** স্বয়ংক্রিয় Program, যা Hyperlink অনুসরণ করে Page খোঁজে।
- **Index:** আবিষ্কৃত Page-এর তথ্যের সংগঠিত ভান্ডার (Book-এর সূচিপত্রের মতো)।
- **Ranking Algorithm:** শত শত Factor বিবেচনা করে (প্রাসঙ্গিকতা, কনটেন্টের মান, Backlink, গতি, Mobile-friendliness ইত্যাদি)।
- **PageRank:** **Larry Page ও Sergey Brin**-এর (Stanford, **1998**) Algorithm; কোনো Page-এ **কতগুলো ও কত গুরুত্বপূর্ণ Page থেকে Link** এসেছে তার ভিত্তিতে গুরুত্ব নির্ধারণ।
- উদাহরণ: **Google, Bing, DuckDuckGo, Yahoo, Baidu, Yandex**।
- **robots.txt:** Site-এর **Root-এ** রাখা ফাইল, যা Crawler-কে জানায় কোন অংশ Crawl করা যাবে/যাবে না (**অনুরোধ মাত্র**, নিরাপত্তা ব্যবস্থা নয়)।
- **sitemap.xml:** Site-এর গুরুত্বপূর্ণ Page-এর তালিকা, যা Crawler-কে সহায়তা করে।
- **Meta robots (`noindex`):** Page Index না করতে নির্দেশ।
- **Meta Search Engine:** অন্য Search Engine-এর ফলাফল একত্র করে (যেমন Dogpile)।

> **Trap:** **Search Engine ≠ Web Browser।** Google একটি Search Engine; **Chrome** একটি Browser। আবার Search Engine ≠ Web Server।
> **Trap:** `robots.txt` সংবেদনশীল তথ্য **লুকানোর নিরাপত্তা ব্যবস্থা নয়**; Page-এর ঠিকানা সবার জানা থাকলে তা Access করা যায়।

### SEO (Search Engine Optimization)

**Definition:** **SEO** is the practice of improving a website's visibility in **organic (unpaid)** search engine results.

| ধরন               | বিষয়                        | উদাহরণ                                                                                                                                                              |
| ----------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **On-page SEO**   | **Site-এর ভেতরের** উপাদান    | Title Tag, Meta Description, Heading (H1–H6), Keyword ব্যবহার, কনটেন্টের মান, Image-এর **alt** লেখা, URL গঠন, Internal Link, **Page Speed, Mobile-friendly, HTTPS** |
| **Off-page SEO**  | **Site-এর বাইরের** উপাদান    | **Backlink** (অন্য Site থেকে আসা Link), Brand Mention, Social Signal, Guest Post                                                                                    |
| **Technical SEO** | Crawl ও Index-এর কারিগরি দিক | Sitemap, robots.txt, **Structured Data (schema.org)**, Canonical Tag, Site Speed, Core Web Vitals, HTTPS                                                            |

**Core Web Vitals (Google-এর ব্যবহারকারী-অভিজ্ঞতা মাপক):** **LCP** (Largest Contentful Paint, লোডের গতি), **INP** (Interaction to Next Paint, সাড়া দেওয়ার গতি; আগে FID ছিল), **CLS** (Cumulative Layout Shift, লেআউটের স্থিতিশীলতা)। (সংস্করণ/পরিবর্তনের সর্বশেষ অবস্থা — **নিশ্চিত নই**।)

**White Hat বনাম Black Hat:**

| ধরন               | বর্ণনা                                                                                                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **White Hat SEO** | Search Engine-এর নির্দেশিকা মেনে বৈধ কৌশল (ভালো কনটেন্ট, বৈধ Backlink)                                                                                                  |
| **Black Hat SEO** | নিয়ম ভঙ্গ করে Ranking-এ প্রতারণা: **Keyword Stuffing, Cloaking** (Crawler ও ব্যবহারকারীকে ভিন্ন কনটেন্ট দেখানো), **Hidden Text, Link Farm**; ধরা পড়লে **Penalty/Ban** |
| **Grey Hat**      | মাঝামাঝি, ঝুঁকিপূর্ণ কৌশল                                                                                                                                               |

**SEO বনাম SEM:** **SEO** = **অর্গানিক** (বিনামূল্যে) ফলাফলে উন্নতি; **SEM (Search Engine Marketing)** = SEO **+ পেইড বিজ্ঞাপন** (**PPC**, Google Ads)। **Organic = অবৈতনিক; Paid = বিজ্ঞাপন।**

**অন্যান্য বিষয়:** **301 Redirect** পুরোনো URL-এর Link-এর মান নতুন URL-এ স্থানান্তরে সহায়তা করে; **Mobile-first Indexing** (প্রধানত Mobile সংস্করণ Index করা); **Canonical Tag** ডুপ্লিকেট কনটেন্টের মূল URL জানায়।

> **Trap:** আধুনিক Search Engine সাধারণত **`meta keywords` Tag গুরুত্ব দেয় না** (Google অন্তত দেয় না)। Keyword Stuffing **ক্ষতিকর**।

## 8.7 Common Confusions & Exam Traps (Section 8)

| ফাঁদ                                | সঠিক ধারণা                                                   |
| ----------------------------------- | ------------------------------------------------------------ |
| CDN = Hosting                       | CDN Hosting-এর বিকল্প নয়; Origin Server লাগেই               |
| Shared Hosting-এ নিজস্ব Root Access | **VPS/Dedicated**-এ Root Access; Shared-এ সাধারণত নেই        |
| Cloud Hosting-এ একটি মাত্র Server   | **একাধিক সংযুক্ত Server (Cluster)**                          |
| Load Balancer ব্যর্থ হয় না         | নিজেও SPOF; তাই Redundant রাখা হয়                           |
| Round Robin = Least Connections     | Round Robin **ক্রম**; Least Connections **কম সক্রিয় সংযোগ** |
| `no-cache` = সংরক্ষণ নিষেধ          | `no-cache` = যাচাই লাগবে; **`no-store`** = সংরক্ষণ নিষেধ     |
| Forward Proxy ও Reverse Proxy একই   | Forward = **Client-এর সামনে**; Reverse = **Server-এর সামনে** |
| Proxy সব Traffic Encrypt করে        | Default-ভাবে করে না; **VPN** করে                             |
| Google = Browser                    | Google = **Search Engine**; Chrome = Browser                 |
| Search ক্রম: Index → Crawl → Rank   | সঠিক: **Crawl → Index → Rank**                               |
| Backlink = On-page SEO              | Backlink = **Off-page**                                      |
| SEO = SEM                           | SEM = SEO + **Paid**                                         |
| `robots.txt` নিরাপত্তা দেয়         | কেবল Crawler-এর প্রতি **অনুরোধ**                             |

---

# Section 9: Email, FTP ও Web Browser

## 9.1 Email System

**Definition:** **Email (Electronic Mail)** is a method of exchanging digital messages over the Internet.

- Email উদ্ভাবক: **Ray Tomlinson** (1971), যিনি **@** চিহ্ন ব্যবহার করেন।
- Email Address গঠন: **`local-part@domain`** (যেমন `info@bb.org.bd`)।
- Domain অংশের মেইল Server খুঁজতে Sender-এর Server **DNS-এর MX Record** ব্যবহার করে (Part 1)।

### Email-এর স্থাপত্য

| Component | পূর্ণরূপ              | কাজ                                          | উদাহরণ                          |
| --------- | --------------------- | -------------------------------------------- | ------------------------------- |
| **MUA**   | Mail User Agent       | ব্যবহারকারীর Email Client                    | Outlook, Thunderbird, Gmail App |
| **MSA**   | Mail Submission Agent | MUA থেকে মেইল গ্রহণ ও যাচাই (Port 587)       | —                               |
| **MTA**   | Mail Transfer Agent   | মেইল **এক Server থেকে অন্য Server-এ** পাঠায় | Postfix, Sendmail, Exchange     |
| **MDA**   | Mail Delivery Agent   | মেইল **প্রাপকের Mailbox-এ** পৌঁছে দেয়       | Dovecot                         |

```mermaid
sequenceDiagram
    participant A as Sender (MUA)
    participant M1 as Sender's Mail Server (MTA)
    participant D as DNS
    participant M2 as Receiver's Mail Server (MTA/MDA)
    participant B as Receiver (MUA)
    A->>M1: SMTP (পাঠানো, Port 587/25)
    M1->>D: প্রাপকের Domain-এর MX Record কী?
    D-->>M1: Mail Server-এর ঠিকানা
    M1->>M2: SMTP (Server-to-Server, Port 25)
    Note over M2: Mailbox-এ জমা হয় (MDA)
    B->>M2: POP3 / IMAP (মেইল আনা)
    M2-->>B: মেইল ডেলিভারি
```

### SMTP (Simple Mail Transfer Protocol)

- **শুধু মেইল পাঠানোর (Send/Relay)** Protocol; **Push Protocol**।
- **TCP Port 25** (Server-to-Server Relay), **587** (Client Submission, **STARTTLS**), **465** (**SMTPS**, শুরু থেকেই TLS)।
- **Text-based**; মূল SMTP **7-bit ASCII**-এ সীমিত (তাই MIME লাগে)।
- **মূল Command:** `HELO/EHLO`, `MAIL FROM`, `RCPT TO`, `DATA`, `QUIT`।
- **Response Code:** `220` (Service Ready), `250` (OK), `354` (Data শুরু করো), `221` (বিদায়), `550` (মেইলবক্স পাওয়া যায়নি/অননুমোদিত)।

> **Trap:** SMTP দিয়ে মেইল **পাঠানো হয়, আনা হয় না**। মেইল আনতে POP3/IMAP।

### POP3 (Post Office Protocol v3)

- মেইল **Server থেকে ব্যবহারকারীর Device-এ ডাউনলোড (Pull)** করে।
- **Port 110** (সাধারণ), **995** (POP3S, TLS)।
- Default আচরণে ডাউনলোডের পর **Server থেকে মেইল মুছে যায়** (Setting-এ রাখাও যায়)।
- **একক Device**-এর জন্য উপযোগী; **Offline পড়া** সুবিধা; Folder/Read-status Sync **নেই**।
- Command: `USER`, `PASS`, `STAT`, `LIST`, `RETR`, `DELE`, `QUIT`।

### IMAP (Internet Message Access Protocol)

- মেইল **Server-এই থেকে যায়**; Client Server-এর মেইল দেখে ও পরিচালনা করে।
- **Port 143** (সাধারণ), **993** (IMAPS, TLS)।
- **একাধিক Device-এ Sync** (Read/Unread, Folder, Star), **আংশিক ডাউনলোড** (শুধু Header বা প্রয়োজনীয় অংশ), Server-এ **Folder** ব্যবস্থাপনা।
- বর্তমান সংস্করণ **IMAP4**।

### POP3 বনাম IMAP

| বৈশিষ্ট্য            | **POP3**                                    | **IMAP**                 |
| -------------------- | ------------------------------------------- | ------------------------ |
| মেইল কোথায় থাকে     | সাধারণত **Local Device** (Server থেকে মোছে) | **Server-এ**             |
| একাধিক Device        | **অনুপযুক্ত**                               | **উপযুক্ত (Sync)**       |
| Port (সাধারণ/Secure) | **110 / 995**                               | **143 / 993**            |
| Offline ব্যবহার      | **ভালো**                                    | সীমিত (Cache করলে সম্ভব) |
| Server Storage       | কম লাগে                                     | **বেশি লাগে**            |
| Folder Sync          | নেই                                         | **আছে**                  |
| ডাউনলোড              | **পুরো মেইল**                               | আংশিক সম্ভব              |
| জটিলতা               | সরল                                         | জটিল                     |

**SMTP বনাম POP3/IMAP:** SMTP = **পাঠানো (Outgoing)**; POP3/IMAP = **আনা (Incoming)**।

### MIME (Multipurpose Internet Mail Extensions)

**Definition:** **MIME** is an Internet standard that extends the format of email to support **non-ASCII text, attachments, images, audio, video and HTML**.
**ব্যাখ্যা:** মূল SMTP শুধু সাধারণ ইংরেজি (ASCII) লেখা পাঠাতে পারত। MIME ছবি, ফাইল, বাংলা লেখা (UTF-8) ইত্যাদি পাঠানো সম্ভব করে।

- **MIME একটি Protocol নয়**, এটি **Email-এর বার্তা-ফরম্যাটের সম্প্রসারণ (Extension)**।
- মূল MIME Header: `MIME-Version`, **`Content-Type`**, **`Content-Transfer-Encoding`**, `Content-Disposition`।
- **Content-Type উদাহরণ:** `text/plain`, `text/html`, `image/jpeg`, `application/pdf`, `multipart/mixed` (Attachment সহ), `multipart/alternative` (একই মেইলের Plain ও HTML সংস্করণ)।
- **Content-Transfer-Encoding:** `7bit`, `8bit`, **`base64`**, `quoted-printable`।
- **Base64:** বাইনারি ডেটাকে ASCII-তে রূপান্তর করে; **আকার প্রায় ৩৩% বাড়ে** (৩ বাইট → ৪ অক্ষর; 4/3 ≈ 1.33)।
- **MIME HTTP-তেও ব্যবহৃত** হয় (`Content-Type` Header, Part 1)।
- **S/MIME (Secure/MIME):** **Encryption ও Digital Signature** যোগ করে। **সাধারণ MIME নিজে Encrypt করে না।**

### Email নিরাপত্তা ও অন্যান্য

| বিষয়            | বিবরণ                                                                         |
| ---------------- | ----------------------------------------------------------------------------- |
| **SPF**          | কোন Server আপনার Domain-এর হয়ে মেইল পাঠাতে পারবে তা DNS (TXT)-এ ঘোষণা        |
| **DKIM**         | মেইলে **Digital Signature** দিয়ে অখণ্ডতা ও উৎস যাচাই                         |
| **DMARC**        | SPF/DKIM-এর ফলাফলের ভিত্তিতে নীতি ঠিক করে (Reject/Quarantine) ও রিপোর্ট দেয়  |
| **PGP / S/MIME** | মেইল Encryption ও Signature                                                   |
| **STARTTLS**     | সাধারণ সংযোগকে TLS-এ উন্নীত করে                                               |
| **Spoofing**     | ভুয়া প্রেরকের ঠিকানা দেখানো                                                  |
| **Phishing**     | প্রতারণামূলক মেইল দিয়ে তথ্য হাতানো                                           |
| **Open Relay**   | যেকোনো কারও মেইল বিনা যাচাইয়ে Relay করা Server (**স্প্যামের উৎস**; বিপজ্জনক) |

**Header-এর ক্ষেত্র:** `To`, `Cc` (Carbon Copy, সবাই দেখে), **`Bcc`** (Blind Carbon Copy, **অন্যরা দেখে না**), `From`, `Subject`, `Reply-To`।

**Webmail:** ব্যবহারকারী **HTTP/HTTPS দিয়ে** Browser-এ Gmail ইত্যাদি ব্যবহার করে, কিন্তু Server-এর মধ্যে মেইল চলাচল **SMTP** দিয়েই হয়।

**ব্যাংকিং প্রেক্ষাপট:** আর্থিক প্রতিষ্ঠানে Phishing/Spoofing ঝুঁকি বেশি, তাই **SPF/DKIM/DMARC**, মেইল গেটওয়ে ও কর্মী-সচেতনতা গুরুত্বপূর্ণ।

## 9.2 FTP (File Transfer Protocol)

**Definition:** **FTP** is a standard network protocol used to transfer files between a client and a server.

- **Application Layer Protocol, TCP**-এর ওপর চলে।
- **দুটি আলাদা Connection (Out-of-band):**
  - **Control Connection: Port 21** (Command ও Response)।
  - **Data Connection: Port 20** (Active Mode-এ; ফাইলের আসল ডেটা)।
- **Credential ও ডেটা Plain Text-এ যায** (Encryption নেই), তাই **অনিরাপদ**।
- **Stateful** Protocol (HTTP-এর বিপরীত)।
- **Anonymous FTP:** Username `anonymous`; পাসওয়ার্ড হিসেবে সাধারণত ইমেইল।
- **Transfer Mode:** **ASCII** (টেক্সট ফাইল) ও **Binary** (ছবি, প্রোগ্রাম, জিপ ফাইল; ভুল Mode-এ ফাইল নষ্ট হতে পারে)।

**FTP Command ও Reply Code:**

| Command         | কাজ                                |
| --------------- | ---------------------------------- |
| `USER` / `PASS` | ব্যবহারকারী নাম/পাসওয়ার্ড         |
| `LIST`          | ফাইল তালিকা                        |
| **`RETR`**      | **ডাউনলোড (Retrieve)**             |
| **`STOR`**      | **আপলোড (Store)**                  |
| `CWD` / `PWD`   | Directory বদলানো/বর্তমান Directory |
| `QUIT`          | সংযোগ শেষ                          |

| Reply Code | অর্থ                          |
| ---------- | ----------------------------- |
| 220        | Service Ready                 |
| 230        | Login সফল                     |
| 226        | Transfer সম্পূর্ণ             |
| 530        | Login ব্যর্থ                  |
| 550        | ফাইল পাওয়া যায়নি/অনুমতি নেই |

### Active বনাম Passive Mode

| বৈশিষ্ট্য                   | **Active Mode**                                         | **Passive Mode**                        |
| --------------------------- | ------------------------------------------------------- | --------------------------------------- |
| Data Connection কে শুরু করে | **Server** (Port 20 থেকে Client-এর নির্ধারিত Port-এ)    | **Client** (Server-এর দেওয়া Port-এ)    |
| Firewall/NAT                | **সমস্যা হয়** (Client-এর Firewall বাইরের সংযোগ আটকায়) | **বন্ধুত্বপূর্ণ**, তাই **বেশি ব্যবহৃত** |
| Server Port                 | 20                                                      | Server-এর এলোমেলো উচ্চ Port             |

### FTP-এর নিরাপদ বিকল্প

| Protocol | বর্ণনা                                                                                                                | Port       |
| -------- | --------------------------------------------------------------------------------------------------------------------- | ---------- |
| **SFTP** | **SSH File Transfer Protocol**; **SSH**-এর ওপর ভিত্তি করা **সম্পূর্ণ আলাদা Protocol**; **একটি Connection**, Encrypted | **22**     |
| **FTPS** | **FTP over SSL/TLS**; (Explicit: 21-এ শুরু করে TLS-এ উন্নীত; Implicit: **990**)                                       | 21 / 990   |
| **TFTP** | **Trivial FTP**; সরল, **Authentication নেই**, **UDP**; Network Boot/Router Config-এ ব্যবহৃত                           | **UDP 69** |

> **ফাঁদ:** **SFTP ≠ FTPS ≠ "Simple FTP"**। SFTP = SSH-ভিত্তিক (Port 22); FTPS = FTP + TLS; TFTP = Trivial FTP (UDP 69)। SFTP মানে "Secure FTP" নয়, নাম "SSH File Transfer Protocol"।
> **FTP বনাম HTTP:** ফাইল **Upload ও Directory ব্যবস্থাপনায়** FTP/SFTP উপযোগী; Browser-এ ডাউনলোডে সাধারণত HTTP/HTTPS। FTP Client: **FileZilla**।

## 9.3 Web Browser

**Definition:** A **web browser** is application software used to access, retrieve and display content on the World Wide Web.

### Browser-এর ইতিহাস

| Browser                      | সাল                                             | তথ্য                                     |
| ---------------------------- | ----------------------------------------------- | ---------------------------------------- |
| **WorldWideWeb** (পরে Nexus) | 1990                                            | **Tim Berners-Lee**-এর প্রথম Browser     |
| **Mosaic**                   | 1993                                            | গ্রাফিক্যাল Browser জনপ্রিয় করে         |
| **Netscape Navigator**       | 1994                                            | —                                        |
| **Internet Explorer**        | 1995                                            | Microsoft; **15 জুন 2022**-এ Support শেষ |
| **Firefox**                  | 2004                                            | Mozilla (Netscape-এর উত্তরসূরি)          |
| **Safari**                   | 2003                                            | Apple                                    |
| **Chrome**                   | **2008**                                        | Google; বর্তমানে সবচেয়ে জনপ্রিয়        |
| **Edge**                     | 2015 (EdgeHTML); **2020 থেকে Chromium-ভিত্তিক** | Microsoft                                |

### Browser-এর মূল Component

| Component                     | কাজ                                    |
| ----------------------------- | -------------------------------------- |
| **User Interface**            | Address Bar, Tab, Back/Forward Button  |
| **Browser Engine**            | UI ও Rendering Engine-এর মধ্যে সমন্বয় |
| **Rendering (Layout) Engine** | HTML/CSS পার্স করে Page আঁকে           |
| **JavaScript Engine**         | JavaScript চালায়                      |
| **Networking**                | HTTP/HTTPS Request পাঠায়              |
| **Data Storage**              | Cookie, Cache, LocalStorage            |

| Rendering Engine | কোন Browser                | JavaScript Engine  |
| ---------------- | -------------------------- | ------------------ |
| **Blink**        | Chrome, Edge, Opera, Brave | **V8**             |
| **WebKit**       | Safari                     | **JavaScriptCore** |
| **Gecko**        | Firefox                    | **SpiderMonkey**   |

### Browser কীভাবে Page দেখায় (Rendering প্রবাহ)

```mermaid
flowchart LR
    A["URL লেখা"] --> B["DNS Lookup → IP"]
    B --> C["TCP/TLS Connection"]
    C --> D["HTTP Request / Response (HTML)"]
    D --> E["HTML → DOM Tree"]
    D --> F["CSS → CSSOM Tree"]
    E --> G["Render Tree"]
    F --> G
    G --> H["Layout (আকার/অবস্থান)"]
    H --> I["Paint (রং/ছবি)"]
    I --> J["Composite → পর্দায় প্রদর্শন"]
```

**বৈশিষ্ট্য:** Tab, Bookmark, History, Cache, Cookie ব্যবস্থাপনা, **Extension/Add-on**, **Developer Tools (F12)**, Password Manager, Download Manager।

**Private/Incognito Mode:** Session শেষে **স্থানীয়ভাবে** (ওই Device-এ) History, Cookie ও Form তথ্য মুছে ফেলে।

> **বিখ্যাত ফাঁদ:** Incognito Mode ব্যবহারকারীকে **ISP, নিয়োগকর্তা (Network Admin) বা Website-এর কাছে অদৃশ্য করে না**; IP ও কার্যকলাপ সেখানে দৃশ্যমান থাকে। এটি **VPN নয়**।

**অন্যান্য:** **Text-based Browser** (Lynx); **Headless Browser** (GUI ছাড়া, স্বয়ংক্রিয় পরীক্ষার জন্য); **Mobile Browser**।

> **Trap:** **Browser ≠ Search Engine** (Chrome ≠ Google)। **Browser ≠ Web Server** (Browser = Client, Server = Apache/Nginx)।

## 9.4 Common Confusions & Exam Traps (Section 9)

| ফাঁদ                               | সঠিক ধারণা                                      |
| ---------------------------------- | ----------------------------------------------- |
| SMTP দিয়ে মেইল আনা যায়           | SMTP **পাঠায়**; আনে POP3/IMAP                  |
| POP3 একাধিক Device-এ Sync করে      | **IMAP** করে                                    |
| POP3 = 143, IMAP = 110             | **POP3 = 110, IMAP = 143**                      |
| SMTP Port 110                      | **25** (587/465 Submission)                     |
| MIME একটি Protocol                 | **Format-এর Extension**                         |
| MIME Email Encrypt করে             | **S/MIME** করে; সাধারণ MIME নয়                 |
| Bcc-র প্রাপক অন্যরা দেখে           | **দেখে না**                                     |
| FTP-এ একটিমাত্র Connection         | **দুটি** (Control 21, Data 20)                  |
| FTP নিরাপদ                         | **Plain Text**, অনিরাপদ                         |
| SFTP = FTP over SSL                | সেটি **FTPS**; SFTP = **SSH-ভিত্তিক (Port 22)** |
| TFTP-তে Authentication আছে         | **নেই**; UDP 69                                 |
| Active Mode Firewall-বন্ধুত্বপূর্ণ | **Passive** Mode                                |
| Incognito আপনাকে অদৃশ্য করে        | শুধু **স্থানীয়** চিহ্ন মোছে                    |
| Chrome = Google                    | Chrome Browser; Google Search Engine            |

---

# Section 10: Web Security, Framework, CMS, E-commerce ও E-governance

## 10.1 Web Security Basics

**CIA Triad:** **Confidentiality** (গোপনীয়তা), **Integrity** (অখণ্ডতা), **Availability** (প্রাপ্যতা)।

**Authentication বনাম Authorization:**

- **Authentication (AuthN):** **তুমি কে** তা যাচাই (Password, OTP, Biometric)।
- **Authorization (AuthZ):** **তুমি কী করতে পারো** তা নির্ধারণ (Permission)।
- (Part 1-এর **401 = Authentication**, **403 = Authorization**-এর সাথে মিলিয়ে মনে রাখুন।)

### প্রধান Web আক্রমণ

| আক্রমণ                                | বিবরণ                                                                                                      | লক্ষ্য                                 | প্রতিরোধ                                                                                |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------- | --------------------------------------------------------------------------------------- |
| **SQL Injection (SQLi)**              | Input Field দিয়ে **ক্ষতিকর SQL Command** ঢুকিয়ে Database নিয়ন্ত্রণ/ডেটা চুরি                            | **Database** (Server)                  | **Parameterized Query/Prepared Statement**, Input Validation, Least Privilege, ORM, WAF |
| **XSS (Cross-Site Scripting)**        | Website-এ **ক্ষতিকর JavaScript** ঢুকিয়ে অন্য ব্যবহারকারীর Browser-এ চালানো                                | **ব্যবহারকারীর Browser**               | **Output Encoding/Escaping**, CSP, HttpOnly Cookie, Input Validation                    |
| **CSRF (Cross-Site Request Forgery)** | লগইন করা ব্যবহারকারীর Browser দিয়ে **তার অজান্তে** Trusted Site-এ অনাকাঙ্ক্ষিত Request পাঠানো             | **ব্যবহারকারীর Authenticated Session** | **CSRF Token**, **SameSite Cookie**, Origin/Referer যাচাই                               |
| **DoS / DDoS**                        | **Availability** নষ্ট করতে Server-কে Traffic-এ প্লাবিত করা; **DoS = একক উৎস**, **DDoS = বহু উৎস (Botnet)** | Server/নেটওয়ার্ক                      | Rate Limiting, **CDN**, WAF, Load Balancer, Anti-DDoS সেবা                              |
| **MITM (Man-in-the-Middle)**          | দুই পক্ষের যোগাযোগের মাঝখানে বসে আড়ি পাতা/বদলানো                                                          | যোগাযোগ চ্যানেল                        | **HTTPS/TLS, HSTS**, Certificate যাচাই                                                  |
| **Session Hijacking**                 | অন্যের **Session ID চুরি** করে তার পরিচয়ে প্রবেশ                                                          | Session                                | HTTPS, **HttpOnly/Secure Cookie**, লগইনের পর **Session ID পুনর্গঠন**, Timeout           |
| **Phishing**                          | ভুয়া Site/মেইল দিয়ে Credential হাতানো                                                                    | মানুষ                                  | সচেতনতা, MFA, Email Filtering                                                           |
| **Pharming**                          | **DNS** বিকৃত করে সঠিক Domain-এ গেলেও ভুয়া Site-এ পাঠানো                                                  | DNS/ব্যবহারকারী                        | DNSSEC, HTTPS, নিরাপদ DNS                                                               |
| **Brute Force**                       | সম্ভাব্য সব Password একে একে চেষ্টা                                                                        | Login                                  | Account Lockout, CAPTCHA, MFA, Rate Limit                                               |
| **Clickjacking**                      | স্বচ্ছ Frame-এর আড়ালে ব্যবহারকারীকে অন্য Element-এ ক্লিক করানো                                            | UI                                     | `X-Frame-Options`, CSP `frame-ancestors`                                                |
| **Directory Traversal**               | `../` ব্যবহার করে নিষিদ্ধ ফাইলে প্রবেশ                                                                     | ফাইল সিস্টেম                           | Input Validation, Path সীমিতকরণ                                                         |
| **Zero-day**                          | **অজানা** (এখনও প্যাচ নেই) দুর্বলতার আক্রমণ                                                                | যেকোনো                                 | দ্রুত Patch, Defense in Depth                                                           |

**SQL Injection উদাহরণ:**

```sql
-- দুর্বল Code (Input সরাসরি Query-তে):
SELECT * FROM users WHERE name = '$name' AND pass = '$pass';

-- আক্রমণকারী $name-এ লেখে:  admin' --
-- ফলস্বরূপ Query:
SELECT * FROM users WHERE name = 'admin' --' AND pass = '';
-- "--" এর পরের অংশ মন্তব্য হয়ে যায়, ফলে Password যাচাই এড়িয়ে লগইন হয়ে যেতে পারে

-- নিরাপদ: Prepared Statement
SELECT * FROM users WHERE name = ? AND pass = ?;   -- মান আলাদাভাবে বাঁধা হয়
```

### XSS বনাম CSRF (পরীক্ষকের প্রিয় তুলনা)

| বৈশিষ্ট্য       | **XSS**                                                     | **CSRF**                                                                       |
| --------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------ |
| মূল ভিত্তি      | **ব্যবহারকারী Site-কে বিশ্বাস করে** (Site-এর Script চালায়) | **Site ব্যবহারকারীর Browser-কে বিশ্বাস করে** (Authenticated Request মেনে নেয়) |
| আক্রমণকারীর কাজ | ক্ষতিকর **Script ঢোকায়**                                   | ব্যবহারকারীকে দিয়ে **অনাকাঙ্ক্ষিত Request পাঠায়**                            |
| ক্ষতি           | Cookie/Session চুরি, Page বদলানো                            | ব্যবহারকারীর নামে লেনদেন/Password পরিবর্তন                                     |
| ধরন             | Stored, Reflected, DOM-based                                | —                                                                              |
| প্রধান প্রতিরোধ | **Output Encoding, CSP, HttpOnly**                          | **CSRF Token, SameSite Cookie**                                                |

> **XSS-এর তিন ধরন:** **Stored** (Database-এ স্থায়ীভাবে সংরক্ষিত, যেমন Comment), **Reflected** (URL/Request-এর মাধ্যমে প্রতিফলিত), **DOM-based** (Client-side Script-এর ভুলে)।

### প্রতিরক্ষা কৌশল

| কৌশল                                | বিবরণ                                                                                         |
| ----------------------------------- | --------------------------------------------------------------------------------------------- |
| **HTTPS/TLS**                       | যোগাযোগ Encrypt ও Authenticate (Part 1)                                                       |
| **Input Validation ও Sanitization** | **Server-side বাধ্যতামূলক** (Client-side এড়ানো যায়, Part 2)                                 |
| **Parameterized Query**             | SQL Injection প্রতিরোধ                                                                        |
| **Firewall**                        | নেটওয়ার্ক ট্র্যাফিক ফিল্টার (সাধারণত Layer 3/4)                                              |
| **WAF (Web Application Firewall)**  | **Layer 7**-এ HTTP Traffic বিশ্লেষণ করে SQLi/XSS-এর মতো Web আক্রমণ ঠেকায়                     |
| **IDS/IPS**                         | অনুপ্রবেশ শনাক্তকরণ/প্রতিরোধ ব্যবস্থা                                                         |
| **Password Hashing + Salt**         | **bcrypt, Argon2** ইত্যাদি; Password **Plain Text বা সাধারণ Encryption-এ নয়, Hash করে** রাখা |
| **MFA/2FA, OTP**                    | একাধিক পদ্ধতিতে পরিচয় যাচাই                                                                  |
| **Least Privilege**                 | ন্যূনতম প্রয়োজনীয় অনুমতি                                                                    |
| **Patch/Update**                    | সফটওয়্যার হালনাগাদ                                                                           |
| **CAPTCHA, Rate Limiting**          | Bot ও Brute Force ঠেকায়                                                                      |
| **VAPT**                            | **Vulnerability Assessment & Penetration Testing** (নিয়মিত নিরাপত্তা পরীক্ষা)                |
| **Backup**                          | Ransomware/ক্ষতির পর পুনরুদ্ধার                                                               |
| **Secure Cookie Flags**             | `HttpOnly`, `Secure`, `SameSite` (Part 1)                                                     |
| **Security Headers**                | CSP, HSTS, X-Frame-Options (Part 1)                                                           |

> **Encryption বনাম Hashing বনাম Encoding (বড় ফাঁদ):**
>
> - **Encryption:** **দ্বিমুখী**, Key দিয়ে ফেরানো যায় (গোপনীয়তার জন্য)।
> - **Hashing:** **একমুখী**, ফেরানো যায় না (অখণ্ডতা ও Password সংরক্ষণ)।
> - **Encoding (যেমন Base64):** শুধু **রূপ বদল**, কোনো নিরাপত্তা নেই (যে কেউ ডিকোড করতে পারে)।

**OWASP:** **Open Worldwide Application Security Project** (পূর্বনাম Open Web Application Security Project); Web নিরাপত্তায় সচেতনতা ও ঝুঁকির তালিকা **OWASP Top 10** প্রকাশ করে। **2021 সংস্করণে** শীর্ষে **Broken Access Control**; **2017 সংস্করণে** শীর্ষে ছিল **Injection**। (সর্বশেষ সংস্করণের তালিকা — **নিশ্চিত নই**, পরিবর্তন হতে পারে।)

**বাংলাদেশ প্রেক্ষাপট:**

- **ICT Act 2006** (সংশোধিত) — ইলেকট্রনিক লেনদেন, ডিজিটাল স্বাক্ষর ও সাইবার অপরাধ-সংক্রান্ত মূল আইন।
- **ডিজিটাল নিরাপত্তা আইন ২০১৮ বাতিল** হয়ে **সাইবার সুরক্ষা আইন ২০২৩** হয়েছে; ⚠️ এরপরের পরিবর্তন (২০২৫-এর অধ্যাদেশসহ) ও সর্বশেষ আইনি অবস্থা — **নিশ্চিত নই**, পরীক্ষার আগে যাচাই করুন।
- জাতীয় সাইবার ঘটনা-প্রতিক্রিয়া দল: **BGD e-GOV CIRT** (BCC-এর অধীন); নামের হুবহু রূপ ও বর্তমান কাঠামো — **নিশ্চিত নই**।
- **Bangladesh Bank** ব্যাংক ও আর্থিক প্রতিষ্ঠানের জন্য **ICT Security Guideline** জারি করে; সর্বশেষ সংস্করণের বিস্তারিত — **নিশ্চিত নই**।

## 10.2 MVC ও Web Application Framework

**Definition:** **MVC (Model–View–Controller)** is a software architectural pattern that separates an application into three interconnected components to achieve **separation of concerns**.

- ধারণাটি **Trygve Reenskaug** (**1979**, Smalltalk, Xerox PARC) প্রবর্তন করেন।

| Component      | দায়িত্ব                                                               |
| -------------- | ---------------------------------------------------------------------- |
| **Model**      | **ডেটা ও Business Logic**; Database-এর সাথে যোগাযোগ                    |
| **View**       | **UI/Presentation**; ব্যবহারকারীকে ডেটা দেখায় (HTML/Template)         |
| **Controller** | **ব্যবহারকারীর Input গ্রহণ** করে Model ও View-এর মধ্যে **সমন্বয়** করে |

```mermaid
flowchart LR
    U["User"] -->|"1. Request/Input"| C["Controller"]
    C -->|"2. ডেটা চায়/আপডেট করে"| M["Model"]
    M -->|"3. ডেটা ফেরত"| C
    C -->|"4. ডেটা পাঠায়"| V["View"]
    V -->|"5. HTML Response"| U
    M --- DB[("Database")]
```

**সুবিধা:** Separation of Concerns, **সমান্তরাল উন্নয়ন** (UI ও Logic আলাদা দল), **Code পুনর্ব্যবহার**, সহজ **Testing** ও রক্ষণাবেক্ষণ।

**জনপ্রিয় Framework:**

| ভাষা/প্ল্যাটফর্ম    | Framework                                                                                             |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| PHP                 | **Laravel**, CodeIgniter, Symfony                                                                     |
| Python              | **Django**, Flask                                                                                     |
| Ruby                | **Ruby on Rails**                                                                                     |
| Java                | **Spring (Spring MVC)**                                                                               |
| C#                  | **ASP.NET Core MVC**                                                                                  |
| JavaScript (Server) | **Express.js** (সরল), NestJS                                                                          |
| JavaScript (Client) | **Angular** (Google; পূর্ণ Framework, TypeScript), **React** (Meta/Facebook; **Library**), **Vue.js** |

**ফাঁদ ও গুরুত্বপূর্ণ ধারণা:**

- **Django-র "MTV"** (Model–**T**emplate–**V**iew): Django-র **Template = MVC-র View**, Django-র **View = MVC-র Controller**। (নামকরণের ভিন্নতা মাত্র।)
- **React Library, Angular Framework:** React মূলত **View স্তরের** Library; Angular পূর্ণ Framework।
- **Library বনাম Framework:** **Library** আপনি ডাকেন (আপনি নিয়ন্ত্রণে); **Framework** আপনার Code-কে ডাকে (**Inversion of Control**)।
- **ORM (Object-Relational Mapping):** Database-এর Table-কে Object-এর মতো ব্যবহার (Eloquent, **Hibernate**, **Entity Framework**, Django ORM)।
- **Front-end বনাম Back-end Framework:** Front-end = Browser-এ (Angular/React/Vue); Back-end = Server-এ (Laravel/Django/Spring)।
- **অন্যান্য Pattern:** MVP, **MVVM**।

## 10.3 CMS (Content Management System)

**Definition:** A **CMS** is software that lets users **create, manage and publish digital content** (mostly websites) **without writing code from scratch**.

**মূল উপাদান:** **CMA (Content Management Application)** (কনটেন্ট তৈরি/সম্পাদনা) ও **CDA (Content Delivery Application)** (কনটেন্ট প্রকাশ/সরবরাহ)।

**জনপ্রিয় CMS:**

| CMS                          | বৈশিষ্ট্য                                                                                                                    |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **WordPress**                | **PHP + MySQL**; সবচেয়ে জনপ্রিয়; Blog থেকে বিকশিত (2003, **Matt Mullenweg ও Mike Little**); হাজার হাজার **Theme ও Plugin** |
| **Joomla**                   | PHP-ভিত্তিক; মাঝারি জটিলতা                                                                                                   |
| **Drupal**                   | PHP-ভিত্তিক; শক্তিশালী ও নমনীয়, শেখা কঠিন; বড় ও জটিল Site                                                                  |
| **Magento (Adobe Commerce)** | **E-commerce**-কেন্দ্রিক                                                                                                     |
| **Shopify**                  | **Hosted SaaS** E-commerce প্ল্যাটফর্ম                                                                                       |
| **Wix, Squarespace**         | Hosted Drag-and-drop Site Builder                                                                                            |

**বৈশিষ্ট্য:** Theme/Template, **Plugin/Extension**, **User Role ও Permission**, **WYSIWYG Editor**, Media Library, SEO সুবিধা।

**Headless CMS:** কনটেন্ট ব্যবস্থাপনা (Back-end) ও প্রদর্শন (Front-end) **আলাদা**; কনটেন্ট **API (REST/GraphQL)** দিয়ে সরবরাহ হয় (উদাহরণ: Contentful, Strapi)।

**ঝুঁকি:** **Plugin/Theme-এর দুর্বলতা**, সফটওয়্যার হালনাগাদ না করা, দুর্বল পাসওয়ার্ড; জনপ্রিয়তার কারণে আক্রমণের প্রধান লক্ষ্য।

> **Trap:** **CMS ≠ Framework**। Laravel/Django Framework (কোড লিখে অ্যাপ বানাতে হয়); WordPress CMS (তৈরি করা সিস্টেম)। **WordPress.org** = Self-hosted Open-source; **WordPress.com** = Hosted সেবা।
> **Trap:** Moodle একটি **LMS** (Learning Management System), CMS-এর মতো কিন্তু শিক্ষা-কেন্দ্রিক।

## 10.4 E-commerce

**Definition:** **E-commerce** is the buying and selling of goods and services (and the transfer of money/data) over the Internet or other electronic networks.

> **E-commerce বনাম E-business:** E-commerce = **কেনাবেচা/লেনদেন**; **E-business** আরও বিস্তৃত (অভ্যন্তরীণ প্রক্রিয়া, Supply Chain, CRM, ERP সহ)। E-commerce, E-business-এর **অংশ**।

### E-commerce Model

| Model          | অর্থ                   | উদাহরণ                                           |
| -------------- | ---------------------- | ------------------------------------------------ |
| **B2B**        | Business to Business   | Alibaba (পাইকারি), পরিবেশক ও উৎপাদক              |
| **B2C**        | Business to Consumer   | **Daraz**, Amazon, Chaldal, Pickaboo             |
| **C2C**        | Consumer to Consumer   | **Bikroy.com**, eBay, Facebook Marketplace       |
| **C2B**        | Consumer to Business   | Freelancer ব্যবসাকে সেবা বিক্রি (Upwork, Fiverr) |
| **B2G**        | Business to Government | সরকারকে পণ্য/সেবা সরবরাহ                         |
| **M-commerce** | Mobile Commerce        | মোবাইল অ্যাপ/MFS দিয়ে কেনাকাটা                  |

### অনলাইন পেমেন্ট প্রক্রিয়া

```mermaid
flowchart LR
    A["Customer<br/>(Card/MFS/Net Banking)"] --> B["Merchant Website<br/>(HTTPS)"]
    B --> C["Payment Gateway<br/>(যেমন SSLCommerz, aamarPay)"]
    C --> D["Payment Processor / Acquirer"]
    D --> E["Card Network<br/>(Visa/Mastercard)"]
    E --> F["Issuing Bank<br/>(গ্রাহকের ব্যাংক)"]
    F -->|"Approve / Decline"| C
    C -->|"ফলাফল"| B
```

| শব্দ                                                   | অর্থ                                                                                                                       |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **Payment Gateway**                                    | অনলাইন পেমেন্টের তথ্য নিরাপদে প্রক্রিয়ার জন্য **Merchant ও ব্যাংক/Processor-এর মধ্যে সেতু** (ফিজিক্যাল POS-এর অনলাইন রূপ) |
| **Merchant Account**                                   | ব্যবসার জন্য কার্ড পেমেন্ট গ্রহণের ব্যাংক হিসাব                                                                            |
| **Acquirer**                                           | **Merchant-এর** ব্যাংক                                                                                                     |
| **Issuer**                                             | **গ্রাহকের** কার্ড ইস্যুকারী ব্যাংক                                                                                        |
| **PCI DSS**                                            | **Payment Card Industry Data Security Standard**; কার্ড ডেটা নিরাপত্তার আন্তর্জাতিক মানদণ্ড                                |
| **3-D Secure / OTP**                                   | কার্ড লেনদেনে অতিরিক্ত যাচাই                                                                                               |
| **Tokenization**                                       | কার্ড নম্বরের বদলে নিরাপদ **Token** ব্যবহার                                                                                |
| **COD**                                                | **Cash on Delivery** (বাংলাদেশে অত্যন্ত প্রচলিত)                                                                           |
| **Shopping Cart, Product Catalogue, Order Management** | E-commerce Site-এর মূল Module                                                                                              |

**নিরাপত্তা:** পেমেন্ট Page-এ **HTTPS বাধ্যতামূলক**, Merchant সাধারণত **কার্ড নম্বর নিজের Database-এ রাখে না** (Gateway/Tokenization ব্যবহার করে), **Digital Certificate** দিয়ে Site-এর পরিচয় যাচাই।

**বাংলাদেশ প্রেক্ষাপট:**

- **MFS:** **bKash, Nagad, Rocket** (Bangladesh Bank-এর নিয়ন্ত্রণাধীন; MFS Regulation ২০১৮)।
- আন্তঃব্যাংক ব্যবস্থা: **NPSB** (National Payment Switch Bangladesh), **BEFTN, RTGS**, **Bangla QR** (২০২১-এর দিকে চালু; সাল নিয়ে **নিশ্চিত নই**)।
- **e-CAB** (E-Commerce Association of Bangladesh)।
- বাণিজ্য মন্ত্রণালয়ের **ডিজিটাল কমার্স পরিচালনা নির্দেশিকা (২০২১)**; ⚠️ নির্দিষ্ট ধারা ও সর্বশেষ সংশোধন — **নিশ্চিত নই**।
- Payment Service Provider (PSP)/PSO লাইসেন্সিং কাঠামো Bangladesh Bank নিয়ন্ত্রণ করে; ⚠️ সর্বশেষ আইন ও নীতিমালা — **নিশ্চিত নই**।

## 10.5 E-governance

**Definition:** **E-governance** is the application of ICT by government to deliver services, exchange information, and improve **efficiency, transparency and accountability**.

> ⚠️ **E-government বনাম E-governance:** অনেকে সমার্থক ব্যবহার করে। কঠোর অর্থে **E-government** = ইলেকট্রনিক মাধ্যমে **সেবা সরবরাহ**; **E-governance** = আরও বিস্তৃত (নীতি-প্রণয়ন, নাগরিক অংশগ্রহণ, প্রশাসনিক প্রক্রিয়ার সংস্কার সহ)। পরীক্ষায় প্রেক্ষাপট দেখে উত্তর দিন।

### E-governance Model

| Model   | অর্থ                     | উদাহরণ                                                                    |
| ------- | ------------------------ | ------------------------------------------------------------------------- |
| **G2C** | Government to Citizen    | অনলাইন ট্যাক্স রিটার্ন (e-Return), পাসপোর্ট আবেদন, NID সেবা, জন্ম নিবন্ধন |
| **G2B** | Government to Business   | **e-GP** (সরকারি ই-ক্রয়), ট্রেড লাইসেন্স, কাস্টমস                        |
| **G2G** | Government to Government | মন্ত্রণালয়/বিভাগের মধ্যে তথ্য বিনিময় ও আন্তঃসংযোগ                       |
| **G2E** | Government to Employee   | সরকারি কর্মচারীদের HR/বেতন ব্যবস্থা (যেমন **iBAS++**)                     |

**বাংলাদেশের গুরুত্বপূর্ণ উদ্যোগ:**

| উদ্যোগ                                        | বিবরণ                                                                                             |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Digital Bangladesh**                        | ২০০৮-এর নির্বাচনী ইশতেহারে ঘোষিত ভিশন (ভিশন ২০২১)                                                 |
| **Smart Bangladesh Vision 2041**              | Digital Bangladesh-এর পরবর্তী ধাপ হিসেবে (২০২২-এ) ঘোষিত; ⚠️ বর্তমান নীতি-অবস্থান — **নিশ্চিত নই** |
| **ICT Division / BCC**                        | নীতি ও বাস্তবায়নকারী সংস্থা; **BCC (Bangladesh Computer Council)**                               |
| **a2i (Access to Information) Programme**     | ICT Division-এর অধীনে (UNDP-র সহায়তায়) সরকারি সেবা ডিজিটালাইজেশন প্রকল্প                        |
| **National Web Portal** (`bangladesh.gov.bd`) | সরকারি Website-সমূহের জাতীয় কাঠামো                                                               |
| **Union Digital Centre (UDC)**                | **ইউনিয়ন পর্যায়ে** সরকারি-বেসরকারি তথ্য ও সেবাকেন্দ্র (আগের নাম UISC)                           |
| **e-GP**                                      | সরকারি ক্রয়ের অনলাইন পদ্ধতি; **CPTU (Central Procurement Technical Unit)** পরিচালিত              |
| **e-Mutation (ই-নামজারি)**                    | ভূমি নামজারি অনলাইনে                                                                              |
| **iBAS++**                                    | সমন্বিত বাজেট ও হিসাব ব্যবস্থা (Integrated Budget and Accounting System)                          |
| **NID**                                       | জাতীয় পরিচয়পত্র; নির্বাচন কমিশন ব্যবস্থাপিত                                                     |
| **e-Passport**                                | ২০২০-এর দিকে চালু (সাল নিয়ে **নিশ্চিত নই**)                                                      |
| **999 / 333**                                 | জাতীয় জরুরি সেবা / সরকারি তথ্য ও সেবা হটলাইন                                                     |

**সুবিধা:** স্বচ্ছতা ও জবাবদিহি, সময় ও খরচ সাশ্রয়, দুর্নীতি হ্রাস, ২৪/৭ সেবা, নাগরিকের দোরগোড়ায় সেবা।
**চ্যালেঞ্জ:** **Digital Divide**, ডিজিটাল সাক্ষরতার অভাব, **সাইবার নিরাপত্তা ও গোপনীয়তা**, অবকাঠামো ও বিদ্যুৎ, পরিবর্তনে প্রতিরোধ, সিস্টেমের আন্তঃসংযোগ (Interoperability)।

> **আরেকটি দিক:** **Bangladesh Bank-এর পরীক্ষায়** E-governance-এর চেয়ে **ব্যাংকিং-সংশ্লিষ্ট (Payment, Security, MFS)** প্রশ্নই বেশি আসা স্বাভাবিক; তবু Model (G2C/G2B/G2G) ও উদাহরণ মুখস্থ রাখুন।

## 10.6 Common Confusions & Exam Traps (Section 10)

| ফাঁদ                                             | সঠিক ধারণা                                                      |
| ------------------------------------------------ | --------------------------------------------------------------- |
| XSS = CSRF                                       | XSS = **Script ঢোকানো**; CSRF = **ভুয়া Request পাঠানো**        |
| SQL Injection ব্যবহারকারীর Browser-কে লক্ষ্য করে | **Database**-কে লক্ষ্য করে                                      |
| SQLi ঠেকাতে Client-side Validation যথেষ্ট        | **Parameterized Query + Server-side Validation**                |
| DoS ও DDoS একই                                   | DoS = **একক উৎস**; DDoS = **বহু উৎস (Botnet)**                  |
| Password Encrypt করে রাখা উচিত                   | **Hash + Salt** করে রাখা উচিত                                   |
| Base64 = Encryption                              | **Encoding**, কোনো নিরাপত্তা নেই                                |
| Firewall = WAF                                   | Firewall সাধারণত নেটওয়ার্ক স্তর; **WAF = Layer 7, Web আক্রমণ** |
| Authentication = Authorization                   | AuthN = **কে**; AuthZ = **কী করতে পারে**                        |
| MVC-তে Controller ডেটা রাখে                      | **Model** ডেটা ও Logic রাখে; Controller সমন্বয় করে             |
| React = Framework                                | **Library**; Angular = Framework                                |
| Django MVC নামেই                                 | Django নামকরণ **MTV**                                           |
| WordPress = Framework                            | **CMS**                                                         |
| E-commerce = E-business                          | E-business বিস্তৃত; E-commerce তার অংশ                          |
| Acquirer = গ্রাহকের ব্যাংক                       | **Acquirer = Merchant-এর ব্যাংক; Issuer = গ্রাহকের ব্যাংক**     |
| e-GP = G2C                                       | **G2B** (সরকার ↔ ঠিকাদার/ব্যবসা)                                |

---

# Section 11: Important MCQs (২০টি)

> **বণ্টন:** Easy ৬, Medium ৮, Tricky ৬ | উত্তর-বণ্টন: ক-৫, খ-৫, গ-৫, ঘ-৫

### প্রশ্ন ১ 🟢 (Easy)

CDN-এর পূর্ণরূপ কী?

- ক) Central Data Network
- খ) Content Distribution Node
- গ) Content Delivery Network
- ঘ) Cloud Delivery Node

✅ **উত্তর: গ**
**ব্যাখ্যা:** CDN = **Content Delivery Network**।
ক, খ ও ঘ) এই নামগুলো CDN-এর সঠিক পূর্ণরূপ নয়।

---

### প্রশ্ন ২ 🟡 (Medium)

কোন Load Balancing Algorithm-এ Request ক্রমানুসারে প্রতিটি Server-কে একটি করে দেওয়া হয়?

- ক) Round Robin
- খ) Least Connections
- গ) IP Hash
- ঘ) Random

✅ **উত্তর: ক**
**ব্যাখ্যা:** **Round Robin** পর্যায়ক্রমে (S1→S2→S3→S1...) Request বণ্টন করে।
খ) Least Connections সবচেয়ে কম সক্রিয় সংযোগের Server বেছে নেয়। গ) IP Hash Client IP-র Hash দিয়ে নির্দিষ্ট Server ঠিক করে। ঘ) Random এলোমেলোভাবে বাছে।

---

### প্রশ্ন ৩ 🔴 (Tricky)

কোন `Cache-Control` নির্দেশ Response-কে **কোথাও সংরক্ষণ না করতে** নির্দেশ দেয়?

- ক) no-cache
- খ) max-age=0
- গ) public
- ঘ) no-store

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** **`no-store`** সংরক্ষণ সম্পূর্ণ নিষিদ্ধ করে (সংবেদনশীল ডেটার জন্য)।
ক) `no-cache` সংরক্ষণ করতে দেয়, কিন্তু ব্যবহারের আগে Server-এর কাছে যাচাই বাধ্যতামূলক করে। খ) `max-age=0` মানে সঙ্গে সঙ্গে বাসি (Stale), তবে সংরক্ষণ নিষেধ নয়। গ) `public` Shared Cache-কেও রাখার অনুমতি দেয়।

---

### প্রশ্ন ৪ 🟡 (Medium)

Reverse Proxy সম্পর্কে কোনটি সঠিক?

- ক) Client-এর সামনে বসে Client-এর পরিচয় লুকায়
- খ) Server-এর সামনে বসে Load Balancing, SSL Termination ও Caching করতে পারে
- গ) শুধু Email Forward করে
- ঘ) DNS Record সংরক্ষণ করে

✅ **উত্তর: খ**
**ব্যাখ্যা:** Reverse Proxy Server-এর পক্ষে Client-এর Request গ্রহণ করে এবং Backend Server আড়াল রাখে।
ক) এটি Forward Proxy-র বর্ণনা। গ) এর সাথে Email-এর সম্পর্ক নেই। ঘ) এটি DNS Server-এর কাজ।

---

### প্রশ্ন ৫ 🟡 (Medium)

Search Engine-এর কার্যপ্রক্রিয়ার সঠিক ক্রম কোনটি?

- ক) Rank → Index → Crawl
- খ) Index → Crawl → Rank
- গ) Crawl → Index → Rank
- ঘ) Crawl → Rank → Index

✅ **উত্তর: গ**
**ব্যাখ্যা:** আগে Page **Crawl** করা হয়, তারপর **Index** তৈরি হয়, Query এলে **Rank** করা হয়।
ক, খ ও ঘ) ক্রমগুলো যুক্তিবিরুদ্ধ; Crawl ছাড়া Index বা Rank সম্ভব নয়, আর Index ছাড়া Rank হয় না।

---

### প্রশ্ন ৬ 🟢 (Easy)

Email **পাঠানোর** জন্য কোন Protocol ব্যবহৃত হয়?

- ক) POP3
- খ) IMAP
- গ) FTP
- ঘ) SMTP

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** **SMTP** মেইল পাঠানোর/Relay করার Protocol।
ক) ও খ) POP3 ও IMAP মেইল **আনার** জন্য। গ) FTP ফাইল স্থানান্তরের Protocol।

---

### প্রশ্ন ৭ 🟢 (Easy)

SMTP-এর (Server-to-Server) সাধারণ Default Port কত?

- ক) 25
- খ) 110
- গ) 143
- ঘ) 21

✅ **উত্তর: ক**
**ব্যাখ্যা:** SMTP-র Default Port **25** (Submission-এ 587, SMTPS-এ 465)।
খ) 110 হলো POP3। গ) 143 হলো IMAP। ঘ) 21 হলো FTP Control।

---

### প্রশ্ন ৮ 🟡 (Medium)

IMAP ও POP3 সম্পর্কে কোনটি সঠিক?

- ক) POP3 একাধিক Device-এ Sync-এর জন্য উপযুক্ত
- খ) IMAP-এ মেইল Server-এ থেকে যায় এবং একাধিক Device-এ Sync হয়
- গ) IMAP-এর Default Port 110
- ঘ) POP3 মেইল পাঠানোর Protocol

✅ **উত্তর: খ**
**ব্যাখ্যা:** IMAP Server-কেন্দ্রিক, তাই একাধিক Device-এ Sync সম্ভব।
ক) POP3 সাধারণত একক Device-এর জন্য। গ) 110 হলো POP3-র Port; IMAP-এর 143। ঘ) পাঠায় SMTP, POP3 আনে।

---

### প্রশ্ন ৯ 🔴 (Tricky)

MIME সম্পর্কে কোনটি সঠিক?

- ক) MIME একটি Mail Retrieval Protocol
- খ) MIME শুধু ইংরেজি (ASCII) টেক্সট পাঠানোর জন্য
- গ) MIME Default-ভাবে Email Encrypt করে
- ঘ) MIME Attachment, Non-ASCII টেক্সট (যেমন বাংলা) ও Multimedia পাঠানো সম্ভব করে

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** MIME মূল SMTP-র 7-bit ASCII সীমাবদ্ধতা পেরিয়ে নানা কনটেন্ট পাঠাতে দেয়; এটি Email ফরম্যাটের Extension।
ক) এটি Protocol নয়, আর মেইল আনে POP3/IMAP। খ) MIME ঠিক এই সীমা দূর করার জন্যই। গ) Encryption দেয় **S/MIME**, সাধারণ MIME নয়।

---

### প্রশ্ন ১০ 🟡 (Medium)

নিচের কোনটি **Off-page SEO**-এর উদাহরণ (On-page নয়)?

- ক) Title Tag
- খ) Meta Description
- গ) Backlink (অন্য Site থেকে আসা Link)
- ঘ) Heading Tag (H1)

✅ **উত্তর: গ**
**ব্যাখ্যা:** **Backlink** Site-এর বাইরের উপাদান, তাই Off-page SEO।
ক), খ) ও ঘ) Title, Meta Description ও Heading Site-এর ভেতরের উপাদান (On-page)।

---

### প্রশ্ন ১১ 🔴 (Tricky)

**SFTP** সম্পর্কে কোনটি সঠিক?

- ক) FTP over SSL/TLS-কেই SFTP বলা হয়
- খ) এটি SSH-এর ওপর ভিত্তি করা ফাইল স্থানান্তর Protocol, সাধারণত Port 22
- গ) এটি Simple FTP, UDP Port 69 ব্যবহার করে
- ঘ) এটি শুধু Anonymous ব্যবহারকারীদের জন্য

✅ **উত্তর: খ**
**ব্যাখ্যা:** SFTP = **SSH File Transfer Protocol** (Port 22, Encrypted)।
ক) FTP over SSL/TLS হলো **FTPS**। গ) UDP 69 হলো **TFTP**। ঘ) SFTP-তে Authentication লাগে।

---

### প্রশ্ন ১২ 🟢 (Easy)

কোন Web Attack-এ আক্রমণকারী Input Field দিয়ে ক্ষতিকর SQL Command ঢুকিয়ে Database-এর ওপর নিয়ন্ত্রণ নেওয়ার চেষ্টা করে?

- ক) SQL Injection
- খ) XSS
- গ) CSRF
- ঘ) DDoS

✅ **উত্তর: ক**
**ব্যাখ্যা:** এটিই **SQL Injection**।
খ) XSS ক্ষতিকর Script ঢোকায়। গ) CSRF ভুয়া Request পাঠায়। ঘ) DDoS Traffic প্লাবন ঘটিয়ে সেবা অচল করে।

---

### প্রশ্ন ১৩ 🔴 (Tricky)

**CSRF** আক্রমণের মূল ভিত্তি কী?

- ক) ব্যবহারকারী Website-কে বিশ্বাস করে বলে ক্ষতিকর Script চলে
- খ) Database-এ ক্ষতিকর Query চালানো
- গ) বহু Machine থেকে Traffic-এর বন্যা
- ঘ) Website ব্যবহারকারীর Browser (Authenticated Session)-কে বিশ্বাস করে, ফলে ভুয়া Request কার্যকর হয়

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** CSRF Site-এর "ব্যবহারকারীর Browser-কে বিশ্বাস"-কে কাজে লাগায়।
ক) এটি **XSS**-এর ভিত্তি। খ) এটি **SQL Injection**। গ) এটি **DDoS**।

---

### প্রশ্ন ১৪ 🟡 (Medium)

SQL Injection প্রতিরোধের সবচেয়ে কার্যকর উপায় কোনটি?

- ক) শুধু Client-side Validation
- খ) Parameterized Query/Prepared Statement
- গ) Password-এ Base64 ব্যবহার
- ঘ) Page-এ CAPTCHA বসানো

✅ **উত্তর: খ**
**ব্যাখ্যা:** Parameterized Query Input-কে কোড থেকে আলাদা রাখে।
ক) Client-side Validation এড়ানো যায়। গ) Base64 কোনো নিরাপত্তা নয় (Encoding)। ঘ) CAPTCHA Bot ঠেকায়, SQLi-র বিরুদ্ধে প্রধান প্রতিরক্ষা নয়।

---

### প্রশ্ন ১৫ 🟡 (Medium)

MVC Architecture-এ ব্যবহারকারীর Input গ্রহণ করে Model ও View-এর মধ্যে সমন্বয় করে কোন Component?

- ক) Controller
- খ) Model
- গ) View
- ঘ) Router

✅ **উত্তর: ক**
**ব্যাখ্যা:** **Controller** Input নিয়ে Model থেকে ডেটা এনে View-কে দেয়।
খ) Model ডেটা ও Business Logic রাখে। গ) View UI দেখায়। ঘ) Router MVC-র তিন মূল Component-এর একটি নয় (URL-কে Controller-এর সাথে মেলায়)।

---

### প্রশ্ন ১৬ 🟡 (Medium)

নিচের কোনটি জনপ্রিয় Open-source **PHP-ভিত্তিক CMS**?

- ক) Django
- খ) Laravel
- গ) WordPress
- ঘ) React

✅ **উত্তর: গ**
**ব্যাখ্যা:** **WordPress** PHP ও MySQL-ভিত্তিক CMS।
ক) Django একটি Python Framework। খ) Laravel PHP Framework, কিন্তু CMS নয়। ঘ) React একটি JavaScript Library।

---

### প্রশ্ন ১৭ 🟢 (Easy)

যে Model-এ ব্যবসা প্রতিষ্ঠান সরাসরি ভোক্তার কাছে পণ্য বিক্রি করে (যেমন Daraz), সেটি কোনটি?

- ক) B2B
- খ) C2C
- গ) G2C
- ঘ) B2C

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** **B2C (Business to Consumer)**।
ক) B2B ব্যবসার সাথে ব্যবসার। খ) C2C ভোক্তার সাথে ভোক্তার (যেমন Bikroy)। গ) G2C সরকার-নাগরিক (E-governance)।

---

### প্রশ্ন ১৮ 🔴 (Tricky)

সরকারি ই-ক্রয় (e-GP), যেখানে সরকারি প্রতিষ্ঠান দরপত্র আহ্বান করে ও ব্যবসা প্রতিষ্ঠান অংশ নেয়, কোন E-governance Model-এর উদাহরণ?

- ক) G2B
- খ) G2C
- গ) G2G
- ঘ) G2E

✅ **উত্তর: ক**
**ব্যাখ্যা:** **G2B (Government to Business)**।
খ) G2C নাগরিক-কেন্দ্রিক সেবা (যেমন পাসপোর্ট)। গ) G2G সরকারি সংস্থার পারস্পরিক আদান-প্রদান। ঘ) G2E সরকারি কর্মচারী-কেন্দ্রিক।

---

### প্রশ্ন ১৯ 🔴 (Tricky)

Browser-এর Private/Incognito Mode সম্পর্কে কোনটি সঠিক?

- ক) ISP থেকে সম্পূর্ণ গোপন রাখে
- খ) Website-কে ব্যবহারকারীর IP জানা থেকে আটকায়
- গ) Session শেষে স্থানীয়ভাবে History ও Cookie মুছে ফেলে, কিন্তু ISP/Website-এর কাছে কার্যকলাপ দৃশ্যমান থাকে
- ঘ) সব Download করা ফাইল স্বয়ংক্রিয়ভাবে মুছে ফেলে

✅ **উত্তর: গ**
**ব্যাখ্যা:** Incognito শুধু ওই Device-এ চিহ্ন মোছে; এটি VPN নয়।
ক) ISP সব দেখতে পায়। খ) Website IP দেখতে পায়। ঘ) ডাউনলোড করা ফাইল থেকে যায়।

---

### প্রশ্ন ২০ 🟢 (Easy)

কোন Hosting-এ একটি Physical Server-এর Resource একাধিক Website ভাগাভাগি করে এবং খরচ সবচেয়ে কম?

- ক) Dedicated Hosting
- খ) Shared Hosting
- গ) VPS Hosting
- ঘ) Colocation

✅ **উত্তর: খ**
**ব্যাখ্যা:** **Shared Hosting** সবচেয়ে সস্তা, Resource ভাগাভাগি হয়।
ক) Dedicated-এ পুরো Server একজনের। গ) VPS-এ নির্দিষ্ট Virtual Resource ও Root Access থাকে। ঘ) Colocation-এ গ্রাহক নিজের Server রাখে।

---

# Section 12: Quick Revision & Memory Tricks (পুরো Chapter-এর জন্য)

## 12.1 Part 3-এর এক লাইনের পার্থক্য

| তুলনা                             | এক লাইনে                                                       |
| --------------------------------- | -------------------------------------------------------------- |
| Shared vs VPS vs Dedicated        | ভাগাভাগি, সস্তা vs Virtual নিজস্ব + Root vs **পুরো Server**    |
| CDN vs Hosting                    | **Edge-এ Cache** vs **মূল কনটেন্টের বাড়ি**                    |
| Horizontal vs Vertical Scaling    | **Server বাড়ানো** vs **একই Server শক্তিশালী করা**             |
| L4 vs L7 Load Balancer            | IP/Port ভিত্তিক vs **HTTP কনটেন্ট** ভিত্তিক                    |
| `no-cache` vs `no-store`          | **যাচাই লাগবে** vs **সংরক্ষণই নিষেধ**                          |
| Forward vs Reverse Proxy          | **Client-এর সামনে** vs **Server-এর সামনে**                     |
| Proxy vs VPN                      | সাধারণত Encrypt করে না vs **সব Traffic Encrypt**               |
| On-page vs Off-page SEO           | Site-এর ভেতর vs **Backlink ইত্যাদি বাইরে**                     |
| SEO vs SEM                        | অর্গানিক vs **অর্গানিক + পেইড**                                |
| SMTP vs POP3/IMAP                 | **পাঠানো** vs **আনা**                                          |
| POP3 vs IMAP                      | Local, একক Device vs **Server, Sync**                          |
| MIME vs S/MIME                    | কনটেন্ট ফরম্যাট vs **Encrypt + Signature**                     |
| FTP vs SFTP vs FTPS vs TFTP       | Plain, 21/20 vs SSH, 22 vs FTP+TLS vs UDP 69                   |
| Active vs Passive FTP             | **Server** Data সংযোগ শুরু vs **Client** শুরু (Firewall-বন্ধু) |
| XSS vs CSRF                       | Script ঢোকানো vs ভুয়া Request                                 |
| DoS vs DDoS                       | একক উৎস vs বহু উৎস                                             |
| Encryption vs Hashing vs Encoding | দ্বিমুখী vs একমুখী vs শুধু রূপ বদল                             |
| Firewall vs WAF                   | নেটওয়ার্ক স্তর vs **Layer 7 Web**                             |
| AuthN vs AuthZ                    | **কে** vs **কী করতে পারে**                                     |
| Library vs Framework              | আপনি ডাকেন vs **Framework আপনাকে ডাকে**                        |
| CMS vs Framework                  | তৈরি সিস্টেম vs কোড লিখে বানানোর কাঠামো                        |
| E-commerce vs E-business          | কেনাবেচা vs **সব ব্যবসায়িক প্রক্রিয়া**                       |
| Acquirer vs Issuer                | **Merchant-এর** ব্যাংক vs **গ্রাহকের** ব্যাংক                  |
| G2C / G2B / G2G / G2E             | নাগরিক / ব্যবসা / সরকার / কর্মচারী                             |

## 12.2 Memory Tricks

- **Search Engine:** "**C-I-R**": **C**rawl → **I**ndex → **R**ank
- **Round Robin:** "রাউন্ড রবিন = **পালা করে**", Least Connections = "**কম ভিড় যেখানে**"
- **MVC:** **M**odel = **M**ক্তার (ডেটা), **V**iew = দেখা, **C**ontroller = **C**ালক/সমন্বয়কারী
- **CIA:** Confidentiality, Integrity, Availability
- **XSS vs CSRF:** XSS = "**স্ক্রিপ্ট ঢোকে**"; CSRF = "**সাইট ধোঁকা খায়**" (Browser-কে বিশ্বাস করে)
- **Acquirer/Issuer:** **A**cquirer = **A**mar (Merchant-এর) ব্যাংক; **I**ssuer = **I** (গ্রাহকের) কার্ড-ওয়ালা ব্যাংক
- **Incognito:** "স্থানীয় চিহ্ন মোছে, **বাইরে সবাই দেখে**"
- **Uptime:** 99.9% → ~8.76 ঘণ্টা; 99.99% → ~52.6 মিনিট; 99.999% → ~5.26 মিনিট (প্রতিবার ৯ বাড়লে Downtime ১০ ভাগের ১ ভাগ)

## 12.3 পুরো Chapter-এর Port Quick Table

| Service                               | Port               |
| ------------------------------------- | ------------------ |
| **HTTP / HTTPS**                      | **80 / 443**       |
| **FTP** (Control/Data)                | **21 / 20**        |
| **SSH / SFTP**                        | **22**             |
| Telnet                                | 23                 |
| **SMTP** (Relay / Submission / SMTPS) | **25 / 587 / 465** |
| **DNS** (UDP/TCP); DoT                | **53**; 853        |
| DHCP (Server/Client)                  | 67 / 68            |
| TFTP                                  | **UDP 69**         |
| **POP3 / POP3S**                      | **110 / 995**      |
| **IMAP / IMAPS**                      | **143 / 993**      |

## 12.4 পুরো Chapter-এর সর্বাধিক সম্ভাব্য ১৫টি পয়েন্ট ✅

- [ ] Internet ≠ WWW; Intranet/Extranet; URL ⊂ URI (Part 1)
- [ ] IPv4 (32 bit) বনাম IPv6 (128 bit); Private Range; DNS Record (Part 1)
- [ ] Tier (Physical) বনাম Layer (Logical); 1/2/3/n-tier (Part 1)
- [ ] HTTP Method (Safe/Idempotent); Status Code (401/403, 502/504, 301/302) (Part 1)
- [ ] Cookie (Client) বনাম Session (Server); HTTPS = HTTP + TLS (Part 1)
- [ ] HTML Form (`readonly` বনাম `disabled`); CSS Box Model, Specificity, Flexbox (Part 2)
- [ ] JavaScript (`typeof null`, DOM, Event Bubbling, AJAX, JSON) (Part 2)
- [ ] PHP/Node.js/ASP.NET/JSP; Apache/Nginx/IIS; Web বনাম Application Server (Part 2)
- [ ] REST/SOAP/GraphQL; XML বনাম JSON; Microservices; Middleware (Part 2)
- [ ] Hosting-এর ধরন; CDN; Load Balancer Algorithm; Cache-Control (`no-cache` বনাম `no-store`)
- [ ] Forward বনাম Reverse Proxy; Search Engine ক্রম; On/Off-page SEO
- [ ] SMTP/POP3/IMAP/MIME ও Port; FTP (21/20), SFTP বনাম FTPS বনাম TFTP
- [ ] SQLi, XSS, CSRF, DDoS ও প্রতিরোধ; Hash বনাম Encrypt; WAF
- [ ] MVC; Library বনাম Framework; WordPress (CMS)
- [ ] E-commerce Model, Payment Gateway, Acquirer/Issuer; E-governance Model (G2C/G2B/G2G/G2E) ও বাংলাদেশের উদ্যোগ (a2i, e-GP, UDC)

---

**🎉 Chapter সম্পূর্ণ:** Part 1 + Part 2 + Part 3 = মোট **৬০টি MCQ**। শুভকামনা!
