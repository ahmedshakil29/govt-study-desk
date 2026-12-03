# BB AD (ICT) EXAM 12 — Cyber Security: উত্তর ও বিস্তারিত ব্যাখ্যা

**মোট প্রশ্ন:** ৪০ | **মান:** প্রতিটি ১ | **বিষয়:** CIA Triad, Firewall, IDS/IPS, VPN, Proxy, Attack Types, Malware, Cryptography

---

## 📋 PDF-এর ভুল উত্তরের তালিকা

PDF-টি একটি **অসম্পূর্ণ (0/40 answered) এক্সাম পেজ** — এতে কোনো উত্তর টিক দেওয়া নেই এবং কোনো answer key-ও নেই। তাই PDF-এ "ভুল উত্তর" নেই। নিচের সব উত্তর আমি প্রতিটি প্রশ্ন নিজে যাচাই করে দিয়েছি (এগুলো stable networking/security concept, তাই web search লাগেনি)।

| প্রশ্ন নং | PDF-এর উত্তর | সঠিক উত্তর | মন্তব্য |
|---|---|---|---|
| — | কোনো উত্তর দেওয়া নেই | — | কোনো ভুল পাওয়া যায়নি |

### দ্রুত Answer Key

| ১ | ২ | ৩ | ৪ | ৫ | ৬ | ৭ | ৮ | ৯ | ১০ |
|---|---|---|---|---|---|---|---|---|---|
| খ | খ | ক | ক | ঘ | ক | ঘ | ক | ঘ | খ |

| ১১ | ১২ | ১৩ | ১৪ | ১৫ | ১৬ | ১৭ | ১৮ | ১৯ | ২০ |
|---|---|---|---|---|---|---|---|---|---|
| খ | ক | ক | খ | গ | খ | ক | ক | গ | খ |

| ২১ | ২২ | ২৩ | ২৪ | ২৫ | ২৬ | ২৭ | ২৮ | ২৯ | ৩০ |
|---|---|---|---|---|---|---|---|---|---|
| ক | গ | গ | গ | ঘ | ঘ | খ | ঘ | গ | খ |

| ৩১ | ৩২ | ৩৩ | ৩৪ | ৩৫ | ৩৬ | ৩৭ | ৩৮ | ৩৯ | ৪০ |
|---|---|---|---|---|---|---|---|---|---|
| ক | গ | খ | খ | ক | ক | খ | গ | ঘ | ক |

---

### ১. Encryption mainly protects which goal of the CIA Triad?

- ক. Accounting
- **খ. Confidentiality** ✅
- গ. Availability
- ঘ. Integrity

**ব্যাখ্যা:** Encryption ডেটাকে ciphertext-এ রূপান্তর করে, ফলে অননুমোদিত ব্যক্তি ডেটা পড়লেও বুঝতে পারে না। অর্থাৎ ডেটা **গোপন** থাকে — এটাই Confidentiality।

**ভুল অপশন:**
- Accounting — এটা AAA (Authentication, Authorization, Accounting) মডেলের অংশ, CIA-এর নয়।
- Availability — সিস্টেম/ডেটা প্রয়োজনের সময় পাওয়া যাওয়া; backup, redundancy এর সাথে সম্পর্কিত।
- Integrity — ডেটা অপরিবর্তিত থাকা; এটা hash, digital signature দিয়ে নিশ্চিত হয়।

---

### ২. Which of the following is NOT one of the three goals of the CIA Triad?

- ক. Availability
- **খ. Authorization** ✅
- গ. Integrity
- ঘ. Confidentiality

**ব্যাখ্যা:** CIA Triad = **C**onfidentiality, **I**ntegrity, **A**vailability। Authorization (কে কী করতে পারবে তার অনুমতি) হলো access control-এর একটি ধাপ, CIA-এর লক্ষ্য নয়।

**ভুল অপশন:** Availability, Integrity, Confidentiality — তিনটিই CIA Triad-এর অংশ।

---

### ৩. An attacker secretly changes the balance in a bank record. Which CIA goal is violated?

- **ক. Integrity** ✅
- খ. Authentication
- গ. Confidentiality
- ঘ. Availability

**ব্যাখ্যা:** ডেটা **অননুমোদিতভাবে পরিবর্তন** হলে Integrity নষ্ট হয়। এখানে ব্যালেন্স বদলে ফেলা হয়েছে — ডেটা দেখা বা সিস্টেম বন্ধ করা হয়নি।

**ভুল অপশন:**
- Authentication — এটা CIA Triad-এর অংশই নয়; পরিচয় যাচাইয়ের প্রক্রিয়া।
- Confidentiality — ডেটা ফাঁস হলে লঙ্ঘিত হয়; এখানে শুধু পরিবর্তন হয়েছে।
- Availability — সেবা অনুপলব্ধ হলে লঙ্ঘিত হয়।

---

### ৪. Where is a firewall normally placed?

- **ক. Between a trusted network and an untrusted network (like the internet)** ✅
- খ. Between the keyboard and the monitor
- গ. Only on the printer
- ঘ. Inside the CPU

**ব্যাখ্যা:** Firewall সাধারণত **বিশ্বস্ত অভ্যন্তরীণ নেটওয়ার্ক (LAN)** এবং **অবিশ্বস্ত নেটওয়ার্ক (Internet)**-এর সীমানায় (perimeter) বসানো হয় এবং সেখান দিয়ে যাওয়া ট্রাফিক নিয়ম অনুযায়ী ফিল্টার করে।

**ভুল অপশন:** খ, গ, ঘ — এগুলো hardware component মাত্র, নেটওয়ার্ক ট্রাফিকের সীমানা নয়।

---

### ৫. Regular backups and redundant servers mainly support which CIA goal?

- ক. Non-repudiation
- খ. Integrity
- গ. Confidentiality
- **ঘ. Availability** ✅

**ব্যাখ্যা:** Backup ও redundant server থাকলে একটি সিস্টেম নষ্ট হলেও সেবা চালু থাকে বা দ্রুত ফেরানো যায় — এটাই **Availability**।

**ভুল অপশন:**
- Non-repudiation — কেউ কাজ অস্বীকার করতে পারবে না; digital signature দিয়ে হয়।
- Integrity ও Confidentiality — যথাক্রমে ডেটা অপরিবর্তিত ও গোপন রাখার সাথে সম্পর্কিত।

---

### ৬. Which system monitors the activity of a single computer (host) and alerts about suspicious behaviour?

- **ক. HIDS** ✅
- খ. NIDS
- গ. WAF
- ঘ. VPN

**ব্যাখ্যা:** **HIDS (Host-based Intrusion Detection System)** একটি নির্দিষ্ট host-এর log, file change, system call ইত্যাদি পর্যবেক্ষণ করে সন্দেহজনক কার্যক্রমে alert দেয়।

**ভুল অপশন:**
- NIDS — পুরো নেটওয়ার্ক ট্রাফিক মনিটর করে, একক host নয়।
- WAF — web application সুরক্ষা দেয়।
- VPN — এনক্রিপ্টেড টানেল তৈরি করে।

---

### ৭. Which of the following is mainly used to check the integrity of a file?

- ক. A VPN
- খ. A firewall
- গ. A proxy server
- **ঘ. A hash function (e.g. SHA-256)** ✅

**ব্যাখ্যা:** Hash function ফাইল থেকে একটি fixed-length digest তৈরি করে। ফাইলের এক বিটও বদলালে hash সম্পূর্ণ বদলে যায়, তাই আগের ও পরের hash মিলিয়ে integrity যাচাই করা যায়।

**ভুল অপশন:** VPN, firewall, proxy — এগুলো নেটওয়ার্ক ট্রাফিক সংক্রান্ত টুল; ফাইলের অখণ্ডতা যাচাই করে না।

---

### ৮. Which device stands between users and the internet, can hide the user's IP address and store web pages in a cache?

- **ক. Proxy server** ✅
- খ. Hub
- গ. Modem
- ঘ. Repeater

**ব্যাখ্যা:** **Proxy server** ব্যবহারকারীর হয়ে ইন্টারনেটে request পাঠায় (ফলে আসল IP লুকানো যায়) এবং ঘন ঘন ব্যবহৃত web page **cache** করে রাখে।

**ভুল অপশন:** Hub (শুধু signal সব পোর্টে পাঠায়), Modem (signal modulation/demodulation), Repeater (signal শক্তিশালী করে) — কোনোটিই IP লুকায় না বা cache করে না।

---

### ৯. Which comes first in a secure login process?

- ক. Authorization, then authentication
- খ. Both at the same time
- গ. Neither is needed
- **ঘ. Authentication, then authorization** ✅

**ব্যাখ্যা:** আগে **Authentication** (তুমি কে? — পরিচয় যাচাই), তারপর **Authorization** (তুমি কী করতে পারবে? — অনুমতি নির্ধারণ)। পরিচয় না জেনে অনুমতি দেওয়া সম্ভব নয়।

**ভুল অপশন:** ক উল্টো ক্রম; খ ও গ নিরাপদ লগইনের ধারণার সাথে সামঞ্জস্যপূর্ণ নয়।

---

### ১০. Which of the following VPN protocols is considered weak and outdated?

- ক. IKEv2
- **খ. PPTP** ✅
- গ. OpenVPN
- ঘ. WireGuard

**ব্যাখ্যা:** **PPTP** (Point-to-Point Tunneling Protocol) এর encryption (MPPE) ও authentication (MS-CHAPv2) এ একাধিক পরিচিত দুর্বলতা আছে, তাই এটি অনিরাপদ ও পুরনো বলে বিবেচিত।

**ভুল অপশন:** IKEv2, OpenVPN, WireGuard — তিনটিই আধুনিক ও শক্তিশালী protocol।

---

### ১১. What is the main job of a firewall?

- ক. To encrypt all files
- **খ. To allow or block network traffic using rules** ✅
- গ. To remove viruses from files
- ঘ. To speed up the internet

**ব্যাখ্যা:** Firewall পূর্বনির্ধারিত **rule** (IP, port, protocol ইত্যাদি) অনুযায়ী ট্রাফিক allow বা block করে।

**ভুল অপশন:** ফাইল এনক্রিপশন (encryption software), ভাইরাস অপসারণ (antivirus), ইন্টারনেট দ্রুত করা (firewall-এর কাজ নয়)।

---

### ১২. An attacker puts false entries into a DNS server's cache so that users who type a real website name are sent to a fake site. This is called:

- **ক. DNS poisoning** ✅
- খ. Packet sniffing
- গ. Replay attack
- ঘ. Brute force attack

**ব্যাখ্যা:** **DNS poisoning (DNS cache poisoning/spoofing)**-এ DNS cache-এ ভুয়া IP ঢুকিয়ে দেওয়া হয়, ফলে আসল domain লিখলেও ব্যবহারকারী ভুয়া সাইটে যায়।

**ভুল অপশন:** Packet sniffing (ট্রাফিক আড়ি পাতা), Replay attack (বৈধ message পুনরায় পাঠানো), Brute force (সব সম্ভাব্য password চেষ্টা)।

---

### ১৩. An IDS (Intrusion Detection System) will:

- **ক. Detect suspicious activity and send an alert** ✅
- খ. Encrypt the traffic
- গ. Automatically block every attack
- ঘ. Assign IP addresses

**ব্যাখ্যা:** IDS একটি **passive monitoring** সিস্টেম — সন্দেহজনক কার্যক্রম শনাক্ত করে alert দেয়, নিজে ট্রাফিক আটকায় না।

**ভুল অপশন:** Encryption (VPN/TLS), সব attack block করা (IPS-এর কাজ, তাও "every" নয়), IP assign করা (DHCP-এর কাজ)।

---

### ১৪. In IP spoofing, what does the attacker fake?

- ক. The user's password
- **খ. The source IP address of the packets** ✅
- গ. The hash value
- ঘ. The encryption key

**ব্যাখ্যা:** **IP spoofing**-এ আক্রমণকারী packet-এর **source IP address** জাল করে অন্য কারো পরিচয়ে প্যাকেট পাঠায়।

**ভুল অপশন:** Password, hash value, encryption key জাল করা IP spoofing নয়।

---

### ১৫. Which device detects an attack and also blocks it automatically?

- ক. Hub
- খ. Sniffer
- **গ. IPS** ✅
- ঘ. IDS

**ব্যাখ্যা:** **IPS (Intrusion Prevention System)** শনাক্তের পাশাপাশি স্বয়ংক্রিয়ভাবে ট্রাফিক block/drop করে।

**ভুল অপশন:** IDS শুধু alert দেয়; Hub ও Sniffer-এর কাজ আক্রমণ ঠেকানো নয় (Sniffer তো উল্টো ট্রাফিক capture করে)।

---

### ১৬. Why can an IPS block an attack while an IDS only raises an alert?

- ক. An IDS cannot read packets
- **খ. An IPS sits inline in the traffic path** ✅
- গ. An IDS works only on Wi-Fi
- ঘ. An IPS uses a bigger hard disk

**ব্যাখ্যা:** IPS ট্রাফিকের **সরাসরি পথে (inline)** বসে, তাই প্যাকেট পার হওয়ার আগেই drop করতে পারে। IDS সাধারণত ট্রাফিকের কপি (SPAN/mirror port) দেখে, তাই শুধু alert দিতে পারে।

**ভুল অপশন:** IDS প্যাকেট পড়তে পারে; IDS শুধু Wi-Fi-তে কাজ করে না; hard disk-এর আকারের সাথে blocking ক্ষমতার সম্পর্ক নেই।

---

### ১৭. Which security tool is specially designed to protect web applications from attacks like SQL injection and XSS?

- **ক. WAF** ✅
- খ. ARP
- গ. DHCP
- ঘ. NAT

**ব্যাখ্যা:** **WAF (Web Application Firewall)** Layer 7 (HTTP/HTTPS)-এ কাজ করে SQL injection, XSS, CSRF-এর মতো web আক্রমণ ঠেকায়।

**ভুল অপশন:** ARP (IP→MAC resolution protocol), DHCP (IP বণ্টন), NAT (private↔public IP অনুবাদ) — এগুলো security tool নয়।

---

### ১৮. Which pairing of attack type and example is correct?

- **ক. Passive: packet sniffing; Active: man-in-the-middle** ✅
- খ. Passive: MITM; Active: eavesdropping
- গ. Passive: DoS; Active: eavesdropping
- ঘ. Passive: replay; Active: sniffing

**ব্যাখ্যা:** **Passive attack** ডেটা শুধু দেখে/শোনে, পরিবর্তন করে না (sniffing, eavesdropping, traffic analysis)। **Active attack** ডেটা বা সেবায় হস্তক্ষেপ করে (MITM, DoS, replay, spoofing)।

**ভুল অপশন:**
- খ — MITM active, eavesdropping passive; উল্টো দেওয়া হয়েছে।
- গ — DoS active, eavesdropping passive; উল্টো।
- ঘ — replay active, sniffing passive; উল্টো।

---

### ১৯. A VPN mainly provides:

- ক. Virus scanning
- খ. Extra storage
- **গ. An encrypted tunnel over a public network** ✅
- ঘ. Faster disk access

**ব্যাখ্যা:** **VPN (Virtual Private Network)** পাবলিক নেটওয়ার্কের (ইন্টারনেট) উপর দিয়ে **এনক্রিপ্টেড টানেল** তৈরি করে নিরাপদ যোগাযোগ দেয়।

**ভুল অপশন:** Virus scanning (antivirus), extra storage (cloud/disk), disk speed — VPN-এর কাজ নয়।

---

### ২০. An attacker steals a logged-in user's session ID through XSS and then acts as that user without knowing the password. This attack is:

- ক. Ransomware
- **খ. Session hijacking** ✅
- গ. Brute force attack
- ঘ. Phishing

**ব্যাখ্যা:** **Session hijacking**-এ আক্রমণকারী বৈধ ব্যবহারকারীর session ID/cookie চুরি করে password ছাড়াই তার পরিচয়ে প্রবেশ করে।

**ভুল অপশন:** Ransomware (ডেটা লক করে মুক্তিপণ চায়), Brute force (password অনুমান), Phishing (ভুয়া মেইল/সাইট দিয়ে তথ্য হাতানো)।

---

### ২১. A reverse proxy is placed:

- **ক. In front of servers to protect them and share the load** ✅
- খ. Inside the CPU
- গ. Between users and their own laptop
- ঘ. Only on mobile phones

**ব্যাখ্যা:** **Reverse proxy** সার্ভারগুলোর **সামনে** বসে, client-এর request গ্রহণ করে সঠিক backend সার্ভারে পাঠায় — ফলে সার্ভার আড়ালে থাকে ও load balancing হয় (পাশাপাশি SSL termination, caching)।

**ভুল অপশন:** অন্য তিনটি অপশন বাস্তবসম্মত নয়। (Forward proxy ব্যবহারকারীর পক্ষে কাজ করে, reverse proxy সার্ভারের পক্ষে।)

---

### ২২. Which firewall type adds deep packet inspection (DPI) and threat prevention?

- ক. Hub
- খ. Repeater
- **গ. NGFW** ✅
- ঘ. Packet-filtering firewall

**ব্যাখ্যা:** **NGFW (Next-Generation Firewall)** প্রচলিত firewall-এর সাথে DPI, application awareness, IPS ও threat intelligence যুক্ত করে।

**ভুল অপশন:** Packet-filtering firewall শুধু header (IP/port) দেখে, payload নয়; Hub ও Repeater firewall-ই নয়।

---

### ২৩. A stateful firewall differs from a simple packet filter because it:

- ক. Never blocks anything
- খ. Only checks the MAC address
- **গ. Remembers active connections** ✅
- ঘ. Encrypts every packet

**ব্যাখ্যা:** **Stateful firewall** একটি **state table**-এ চলমান connection (TCP session) মনে রাখে এবং প্যাকেট কোনো বৈধ session-এর অংশ কি না তা যাচাই করে। Simple packet filter প্রতিটি প্যাকেট আলাদাভাবে বিচার করে।

**ভুল অপশন:** সবকিছু block না করা বা না-করা, শুধু MAC দেখা, বা সব প্যাকেট encrypt করা — কোনোটিই stateful firewall-এর বৈশিষ্ট্য নয়।

---

### ২৪. Which of the following is a passive attack?

- ক. DoS
- খ. IP spoofing
- **গ. Packet sniffing** ✅
- ঘ. Replay attack

**ব্যাখ্যা:** Packet sniffing-এ ডেটা শুধু **ধরে দেখা** হয়, কিছু পরিবর্তন বা বিঘ্নিত করা হয় না — তাই এটি passive।

**ভুল অপশন:** DoS, IP spoofing, Replay attack — তিনটিই **active** (সেবা নষ্ট বা ডেটা/পরিচয় জাল/পুনঃপ্রেরণ)।

---

### ২৫. Which of the following is an active attack?

- ক. Eavesdropping
- খ. Packet sniffing
- গ. Traffic monitoring
- **ঘ. Replay attack** ✅

**ব্যাখ্যা:** **Replay attack**-এ আগের বৈধ message ধরে রেখে পরে আবার পাঠানো হয় — এটি নেটওয়ার্কে সক্রিয় হস্তক্ষেপ, তাই active।

**ভুল অপশন:** Eavesdropping, packet sniffing, traffic monitoring — তিনটিই কেবল পর্যবেক্ষণ, তাই passive।

---

### ২৬. What is the main difference between DoS and DDoS?

- ক. DoS is always stronger
- খ. DDoS uses only one source
- গ. DDoS encrypts data
- **ঘ. DDoS uses many sources at the same time** ✅

**ব্যাখ্যা:** **DoS** একটি উৎস থেকে হয়; **DDoS (Distributed DoS)** অনেক উৎস (সাধারণত botnet) থেকে একযোগে হয়।

**ভুল অপশন:** DDoS-ই সাধারণত বেশি শক্তিশালী (ক ভুল); DDoS একাধিক উৎস ব্যবহার করে (খ ভুল); DDoS ডেটা encrypt করে না (গ ভুল — সেটা ransomware)।

---

### ২৭. Which protection helps most against a man-in-the-middle (MITM) attack?

- ক. HTTP
- **খ. HTTPS/TLS** ✅
- গ. FTP
- ঘ. Telnet

**ব্যাখ্যা:** **HTTPS/TLS** ট্রাফিক এনক্রিপ্ট করে এবং সার্ভারের certificate দিয়ে পরিচয় যাচাই করে, ফলে মাঝখানের আক্রমণকারী ডেটা পড়তে বা বদলাতে পারে না।

**ভুল অপশন:** HTTP, FTP, Telnet — তিনটিই ডিফল্টভাবে **plaintext**, তাই MITM-এর জন্য ঝুঁকিপূর্ণ।

---

### ২৮. Phishing is:

- ক. A method of data compression
- খ. A type of hardware failure
- গ. A backup technique
- **ঘ. A fake email or website that tricks users into giving secret information** ✅

**ব্যাখ্যা:** **Phishing** একটি social engineering আক্রমণ — ভুয়া ইমেইল/ওয়েবসাইট দিয়ে password, ব্যাংক তথ্য ইত্যাদি হাতিয়ে নেওয়া হয়।

**ভুল অপশন:** ক, খ, গ — কোনোটিই phishing-এর সংজ্ঞা নয়।

---

### ২৯. Which malware spreads by itself across a network without needing a host file or user action?

- ক. Virus
- খ. Trojan
- **গ. Worm** ✅
- ঘ. Adware

**ব্যাখ্যা:** **Worm** স্বাধীন (standalone) প্রোগ্রাম, কোনো host file বা ব্যবহারকারীর কাজ ছাড়াই নেটওয়ার্কের মাধ্যমে নিজে নিজে ছড়ায় (যেমন WannaCry-র ছড়ানোর অংশ)।

**ভুল অপশন:**
- Virus — host file-এ যুক্ত হয় এবং সাধারণত ফাইল চালালে ছড়ায়।
- Trojan — বৈধ সফটওয়্যার সেজে থাকে, নিজে ছড়ায় না।
- Adware — অযাচিত বিজ্ঞাপন দেখায়।

---

### ৩০. What is the best way to recover from a ransomware attack?

- ক. Add more RAM
- **খ. Restore from an offline backup** ✅
- গ. Pay the ransom
- ঘ. Defragment the disk

**ব্যাখ্যা:** Ransomware থেকে সবচেয়ে নিরাপদ উপায় হলো **offline (বা immutable) backup** থেকে ডেটা পুনরুদ্ধার। Offline হওয়ায় ransomware backup-ও encrypt করতে পারে না।

**ভুল অপশন:** RAM বাড়ালে কিছু হয় না; মুক্তিপণ দিলে ডেটা ফেরত পাওয়ার নিশ্চয়তা নেই ও অপরাধে উৎসাহ দেওয়া হয়; defragment-এর সাথে সম্পর্ক নেই।

---

### ৩১. Which detection method can discover new, previously unknown attacks, but may also produce more false alarms?

- **ক. Anomaly-based detection** ✅
- খ. Port-based filtering
- গ. Signature-based detection
- ঘ. MAC-based filtering

**ব্যাখ্যা:** **Anomaly-based detection** স্বাভাবিক আচরণের baseline তৈরি করে এবং তা থেকে বিচ্যুতি ধরে — তাই নতুন (zero-day) আক্রমণও ধরতে পারে, কিন্তু বৈধ অস্বাভাবিক কার্যক্রমকেও আক্রমণ ভেবে **false positive** বেশি দেয়।

**ভুল অপশন:** Signature-based শুধু পরিচিত আক্রমণ ধরে (false alarm কম, কিন্তু নতুন আক্রমণ ধরতে ব্যর্থ); Port-based ও MAC-based filtering detection method নয়, সাধারণ ফিল্টার।

---

### ৩২. A company's web application is being hit by SQL injection attempts over HTTPS. Which device is the best fit to block these requests?

- ক. A basic packet-filtering firewall
- খ. A repeater
- **গ. A WAF** ✅
- ঘ. A hub

**ব্যাখ্যা:** SQL injection হলো application-layer (Layer 7) আক্রমণ। **WAF** HTTP/HTTPS request-এর বিষয়বস্তু বিশ্লেষণ করে (HTTPS decrypt করে) এ ধরনের payload block করতে পারে।

**ভুল অপশন:** Basic packet-filtering firewall শুধু IP/port দেখে, payload বোঝে না; Repeater ও Hub শুধু signal/frame ফরওয়ার্ড করে।

---

### ৩৩. Why are passive attacks such as sniffing hard to notice?

- ক. They always delete log files
- **খ. They do not change the data or disturb the service** ✅
- গ. They only happen at night
- ঘ. They use very large amounts of bandwidth

**ব্যাখ্যা:** Passive attack ডেটা বা সেবায় কোনো পরিবর্তন/বিঘ্ন ঘটায় না, তাই কোনো দৃশ্যমান লক্ষণ থাকে না। এ কারণে এগুলো **প্রতিরোধ (prevention, যেমন encryption)** করাই মূল কৌশল, শনাক্ত করা কঠিন।

**ভুল অপশন:** Log মুছে ফেলা বা রাতে ঘটা বা বেশি bandwidth ব্যবহার — এগুলো passive attack-এর বৈশিষ্ট্য নয় (বেশি bandwidth বরং সহজে ধরা পড়ত)।

---

### ৩৪. An attacker records a valid payment request and sends it again later. Which control stops this even if the message is encrypted?

- ক. A proxy cache
- **খ. A nonce or timestamp** ✅
- গ. A bigger hard disk
- ঘ. A longer password

**ব্যাখ্যা:** এটি **replay attack**। Encryption থাকলেও পুরনো message হুবহু পাঠালে সার্ভার বৈধ মনে করতে পারে। প্রতিটি message-এ একবার-ব্যবহারযোগ্য **nonce** বা **timestamp** থাকলে পুরনো message গ্রহণযোগ্য হয় না।

**ভুল অপশন:** Proxy cache, hard disk, longer password — কোনোটিই message-এর পুনঃব্যবহার ঠেকায় না।

⚠️ **নোট:** Sequence number ও session token-ও replay protection দেয়; তবে অপশনগুলোর মধ্যে nonce/timestamp-ই একমাত্র সঠিক।

---

### ৩৫. ARP spoofing can be carried out only by an attacker who is:

- **ক. In the same local network (LAN)** ✅
- খ. Anywhere on the internet
- গ. Only inside the DNS server
- ঘ. Only on the web server

**ব্যাখ্যা:** ARP শুধু **local network (একই broadcast domain)**-এ কাজ করে। তাই ARP spoofing করতে আক্রমণকারীকে একই LAN-এ থাকতে হয়; এর মাধ্যমে নিজের MAC-কে অন্যের IP-র সাথে যুক্ত করে MITM করা যায়।

**ভুল অপশন:** ইন্টারনেটের যেকোনো স্থান থেকে ARP packet router পার হতে পারে না; DNS/web server-এর সাথে ARP spoofing-এর সরাসরি সম্পর্ক নেই।

---

### ৩৬. Which of the following is NOT provided by a digital signature alone?

- **ক. Confidentiality** ✅
- খ. Non-repudiation
- গ. Authentication
- ঘ. Integrity

**ব্যাখ্যা:** Digital signature দেয় **Authentication, Integrity, Non-repudiation**। এটি message এনক্রিপ্ট করে না, তাই **Confidentiality** দেয় না — এর জন্য আলাদাভাবে encryption লাগে।

**ভুল অপশন:** Non-repudiation, Authentication, Integrity — তিনটিই digital signature দেয়।

---

### ৩৭. Why is a DDoS attack harder to stop than a simple DoS attack with IP-based blocking?

- ক. It uses stronger encryption
- **খ. The traffic comes from thousands of different IP addresses** ✅
- গ. It never uses a botnet
- ঘ. It only targets one port

**ব্যাখ্যা:** DoS-এ একটি IP block করলেই আক্রমণ থামে। DDoS-এ হাজার হাজার IP (botnet) থেকে ট্রাফিক আসে, তাই একে একে block করা কার্যত অসম্ভব।

**ভুল অপশন:** DDoS-এর মূল শক্তি encryption নয়; DDoS **সাধারণত botnet ব্যবহার করে** (গ উল্টো বলছে); এক port-এ লক্ষ্য করা এটিকে কঠিন করে না।

---

### ৩৮. Diffie–Hellman key exchange is vulnerable to a MITM attack unless:

- ক. The hash is removed
- খ. It is used over HTTP
- **গ. Authentication is added** ✅
- ঘ. The key is made shorter

**ব্যাখ্যা:** Basic Diffie–Hellman দুই পক্ষের পরিচয় যাচাই করে না, তাই মাঝখানে থাকা আক্রমণকারী দুই পক্ষের সাথে আলাদা key তৈরি করে নিতে পারে। **Authentication** (certificate/digital signature) যুক্ত করলে এ ঝুঁকি দূর হয়।

**ভুল অপশন:** Hash সরালে বা HTTP-তে ব্যবহার করলে বা key ছোট করলে নিরাপত্তা আরও কমে।

---

### ৩৯. Which technique makes pre-computed rainbow table attacks on stored password hashes fail?

- ক. Using a larger monitor
- খ. Using a proxy
- গ. Clearing the cookies
- **ঘ. Adding a random salt before hashing** ✅

**ব্যাখ্যা:** **Salt** হলো প্রতিটি password-এর জন্য আলাদা random মান, যা hash করার আগে যুক্ত করা হয়। এতে একই password-এর hash ভিন্ন হয়, ফলে আগে থেকে তৈরি rainbow table অকার্যকর হয়ে যায়।

**ভুল অপশন:** Monitor, proxy, cookies — স্টোর করা password hash-এর সুরক্ষার সাথে সম্পর্কহীন।

---

### ৪০. A DDoS attack makes a website unreachable but steals no data. It is best classified as:

- **ক. An active attack on availability** ✅
- খ. An active attack on integrity
- গ. A passive attack on availability
- ঘ. A passive attack on confidentiality

**ব্যাখ্যা:** DDoS সেবায় সক্রিয়ভাবে বিঘ্ন ঘটায় (**active**) এবং সেবা অনুপলব্ধ করে (**Availability** লঙ্ঘন)। ডেটা চুরি বা পরিবর্তন হয়নি, তাই Confidentiality/Integrity ক্ষতিগ্রস্ত হয়নি।

**ভুল অপশন:**
- Integrity — ডেটা বদলায়নি।
- Passive — DDoS ট্রাফিক ঢালে, নীরব পর্যবেক্ষণ নয়।
- Confidentiality — কোনো ডেটা ফাঁস হয়নি।
