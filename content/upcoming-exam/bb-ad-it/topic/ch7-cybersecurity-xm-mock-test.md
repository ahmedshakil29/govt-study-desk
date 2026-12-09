# ch07-Security - Part 5

# 📝 Cybersecurity, Secure Programming and Data Security — Mixed Mock Test

> **পরীক্ষা:** Bangladesh Bank Assistant Director (ICT) Preliminary-র আদলে
> **প্রশ্ন:** ৫০টি MCQ | **মান:** প্রতিটি ১ | **Negative marking:** ভুল উত্তরে **−০.২৫** | **সময়:** ৫০ মিনিট
> **কভার:** Part 1 + 2 + 3-এর সব Section (নতুন প্রশ্ন, আগের ৬০টি MCQ-র পুনরাবৃত্তি নয়)
> **Difficulty:** Easy ১৫ · Medium ২০ · Tricky ১৫ | **উত্তর বিতরণ:** ক=১৩, খ=১২, গ=১৩, ঘ=১২

---

## ⏱️ কীভাবে দেবে

1. **টাইমার ৫০ মিনিটে** সেট করো; উত্তরমালা (নিচে) না দেখে সব প্রশ্ন করো।
2. নিশ্চিত না হলে **অন্তত ২টি option বাদ দিয়ে** তারপর সিদ্ধান্ত নাও।
3. শেষে নিজের স্কোর: `Score = সঠিক − (০.২৫ × ভুল)`।

**Negative marking-এর হিসাব (প্রত্যাশিত মান প্রতি প্রশ্নে):**

| অনুমানের আগে বাদ দিতে পেরেছ | সঠিক হওয়ার সম্ভাবনা | প্রত্যাশিত মান                           |
| --------------------------- | -------------------- | ---------------------------------------- |
| কোনো option না (৪টির মধ্যে) | ১/৪                  | ০.২৫ − ০.১৮৭৫ = **+০.০৬** (প্রায় শূন্য) |
| ১টি বাদ (৩টির মধ্যে)        | ১/৩                  | **+০.১৭**                                |
| ২টি বাদ (২টির মধ্যে)        | ১/২                  | **+০.৩৮**                                |

> **সিদ্ধান্ত:** পুরোপুরি অন্ধকারে থাকলে ছেড়ে দেওয়া নিরাপদ; ১–২টি option বাদ দিতে পারলে অনুমান করা লাভজনক।

---

# 📋 প্রশ্নপত্র

**১.** কোন প্রযুক্তি **Non-repudiation** নিশ্চিত করে?

- ক) শুধু Hash function
- খ) Digital signature
- গ) Firewall
- ঘ) RAID

**২.** ব্যাংকে একজন লেনদেন তৈরি করে এবং অন্যজন অনুমোদন করে — এটি কোন নিরাপত্তা নীতির উদাহরণ?

- ক) Separation of Duties
- খ) Least Privilege
- গ) Defense in Depth
- ঘ) Security by Obscurity

**৩.** CVSS v3 স্কোর **৯.৩** হলে severity কী?

- ক) Low
- খ) Medium
- গ) High
- ঘ) Critical

**৪.** Ransomware ফাইল encrypt করে ব্যবহারের অযোগ্য করে দিলে মূলত কোন নিরাপত্তা-উপাদান আঘাতপ্রাপ্ত হয়?

- ক) Confidentiality
- খ) Non-repudiation
- গ) Availability
- ঘ) Authenticity

**৫.** ব্যবহারকারী সঠিক URL টাইপ করলেও DNS poisoning-এর কারণে ভুয়া সাইটে পৌঁছে যায়। এই আক্রমণের নাম কী?

- ক) Pharming
- খ) Smishing
- গ) Whaling
- ঘ) Baiting

**৬.** যে virus প্রতিবার **নিজের code নতুন করে পুনর্লিখন** করে signature বদলায় (শুধু decryptor নয়), সেটি কোনটি?

- ক) Boot sector virus
- খ) Polymorphic virus
- গ) Metamorphic virus
- ঘ) Macro virus

**৭.** Nmap-এর কোন scan handshake সম্পূর্ণ না করে SYN+ACK পেলে RST পাঠিয়ে সংযোগ বন্ধ করে দেয়?

- ক) TCP Connect scan
- খ) SYN (Half-open/Stealth) scan
- গ) UDP scan
- ঘ) Ping sweep

**৮.** Packet sniffing কোন ধরনের আক্রমণ?

- ক) Masquerade
- খ) Replay
- গ) Denial of Service
- ঘ) Passive attack

**৯.** আক্রমণকারী একটি **সাধারণ password** বহু account-এ চেষ্টা করছে (lockout এড়াতে)। এটি কী?

- ক) Password spraying
- খ) Brute force
- গ) Rainbow table
- ঘ) Pass-the-hash

**১০.** Replay attack প্রতিরোধের জন্য সবচেয়ে উপযুক্ত কৌশল কোনটি?

- ক) Password-এ salt যোগ
- খ) Nonce, timestamp ও sequence number ব্যবহার
- গ) অব্যবহৃত port বন্ধ
- ঘ) Hash-এর দৈর্ঘ্য বাড়ানো

**১১.** Caesar cipher-এ shift = 5 হলে plaintext `ABC`-এর ciphertext কী?

- ক) EFG
- খ) GHI
- গ) FGH
- ঘ) FHI

**১২.** Vigenère cipher-এ plaintext `DOG` ও key `BAD` হলে ciphertext কী?

- ক) EOJ
- খ) EPJ
- গ) FOJ
- ঘ) EOK

**১৩.** Playfair cipher কোন আকারের matrix ব্যবহার করে?

- ক) 4×4
- খ) 6×6
- গ) 26×26
- ঘ) 5×5 (I/J একসাথে)

**১৪.** AES-256-এ round সংখ্যা কত?

- ক) 10
- খ) 14
- গ) 12
- ঘ) 16

**১৫.** RSA-তে p = 5, q = 11, e = 3 হলে private exponent **d** কত?

- ক) 13
- খ) 7
- গ) 27
- ঘ) 3

**১৬.** ECC-র নিরাপত্তা কোন গাণিতিক সমস্যার কাঠিন্যের ওপর নির্ভর করে?

- ক) Elliptic Curve Discrete Logarithm Problem
- খ) Integer factorization
- গ) Hash collision
- ঘ) Birthday paradox

**১৭.** একটি নির্দিষ্ট digital certificate বাতিল হয়েছে কিনা তা **real-time-এ query** করে জানার প্রোটোকল কোনটি?

- ক) CRL
- খ) X.509
- গ) RA
- ঘ) OCSP

**১৮.** 3-key 3DES-এর **কার্যকর নিরাপত্তা** (meet-in-the-middle বিবেচনায়) প্রায় কত bit?

- ক) 168
- খ) 112
- গ) 56
- ঘ) 256

**১৯.** SHA-256-এর output দৈর্ঘ্য কত?

- ক) 128 bit
- খ) 160 bit
- গ) 256 bit
- ঘ) 512 bit

**২০.** HTTPS-এর default port কোনটি?

- ক) 443
- খ) 80
- গ) 22
- ঘ) 21

**২১.** IPsec-এর **Tunnel mode** সম্পর্কে সঠিক কোনটি?

- ক) শুধু payload encrypt করে, মূল IP header অপরিবর্তিত থাকে
- খ) শুধু TCP port সুরক্ষিত করে
- গ) কখনো ESP ব্যবহার করে না
- ঘ) পুরো মূল IP packet encapsulate করে নতুন IP header যোগ করে; site-to-site VPN-এ ব্যবহৃত

**২২.** **Perfect Forward Secrecy** নিশ্চিত করে কোন key exchange?

- ক) Static RSA
- খ) Static Diffie-Hellman
- গ) Ephemeral ECDHE
- ঘ) শুধু password-ভিত্তিক

**২৩.** SSH-এর ওপর ভিত্তি করে চলা নিরাপদ ফাইল ট্রান্সফার প্রোটোকল কোনটি?

- ক) FTPS
- খ) SFTP
- গ) TFTP
- ঘ) FTP

**২৪.** নিচের কোনটি প্রকৃত **Multi-Factor Authentication**?

- ক) Password + মোবাইলে পাঠানো OTP
- খ) Password + PIN
- গ) Password + নিরাপত্তা-প্রশ্নের উত্তর
- ঘ) দুটি ভিন্ন password

**২৫.** Biometric সিস্টেমে কোন মান যত **কম**, সিস্টেম তত নির্ভুল?

- ক) Threshold
- খ) Template size
- গ) Enrollment time
- ঘ) EER (Equal/Crossover Error Rate)

**২৬.** Kerberos ticket-এ timestamp থাকে বলে কোনটি **অত্যাবশ্যক**?

- ক) সব ক্লায়েন্টের static IP
- খ) নেটওয়ার্কের সব ডিভাইসে ঘড়ি সমন্বয় (NTP)
- গ) HTTPS বাধ্যতামূলক করা
- ঘ) DNS-এর জন্য আলাদা server

**২৭.** **Biba model**-এর নিয়ম কোনটি?

- ক) No read up, no write down
- খ) No read up, no write up
- গ) No read down, no write up
- ঘ) No read down, no write down

**২৮.** কোন ডিভাইস traffic-এর পথে **inline** বসে আক্রমণ স্বয়ংক্রিয়ভাবে block করতে পারে?

- ক) IPS
- খ) সাধারণ IDS
- গ) SIEM
- ঘ) Honeypot

**২৯.** যে proxy **server-এর সামনে** বসে load balancing, SSL termination করে এবং server-এর পরিচয় আড়াল করে, তার নাম কী?

- ক) Forward proxy
- খ) Honeypot
- গ) NAC
- ঘ) Reverse proxy

**৩০.** আক্রমণ ঘটেছে, কিন্তু IDS কোনো alert দেয়নি — এটিকে কী বলে?

- ক) False positive
- খ) False negative
- গ) True positive
- ঘ) True negative

**৩১.** বিভিন্ন উৎসের log সংগ্রহ করে correlation ও real-time alert দেওয়ার সিস্টেম কোনটি?

- ক) SIEM
- খ) DLP
- গ) HSM
- ঘ) CASB

**৩২.** Cookie-র **HttpOnly** flag-এর কাজ কী?

- ক) Cookie শুধু HTTPS-এ পাঠানো
- খ) Cross-site অনুরোধে cookie না পাঠানো
- গ) JavaScript-কে cookie পড়তে না দেওয়া
- ঘ) Cookie-র মান encrypt করা

**৩৩.** Memory-র ঠিকানা এলোমেলো করে buffer overflow exploit কঠিন করার কৌশল কোনটি?

- ক) DEP
- খ) Stack canary
- গ) Fuzzing
- ঘ) ASLR

**৩৪.** OWASP Top 10:**2025**-এ **SSRF** কীভাবে অন্তর্ভুক্ত?

- ক) এখনও স্বতন্ত্রভাবে A10
- খ) A01 Broken Access Control-এর অন্তর্ভুক্ত
- গ) Injection-এর অন্তর্ভুক্ত
- ঘ) তালিকা থেকে বাদ

**৩৫.** STRIDE-এর **T (Tampering)** কোন নিরাপত্তা-বৈশিষ্ট্য লঙ্ঘন করে?

- ক) Integrity
- খ) Confidentiality
- গ) Availability
- ঘ) Authentication

**৩৬.** **Data in transit** সুরক্ষার জন্য সবচেয়ে উপযুক্ত কোনটি?

- ক) BitLocker
- খ) TDE
- গ) TLS/HTTPS
- ঘ) Data masking

**৩৭.** **HSM** সম্পর্কে সঠিক কোনটি?

- ক) Key সরল text-এ ফাইলে রাখে
- খ) শুধু software library
- গ) কেবল hashing করে
- ঘ) Tamper-resistant hardware-এ key তৈরি ও সংরক্ষণ করে; key বাইরে বেরোয় না

**৩৮.** রবিবার Full backup; সোম, মঙ্গল, বুধ প্রতিদিন **Incremental** backup। বৃহস্পতিবার সকালে ডেটা নষ্ট। Restore-এ কয়টি backup সেট লাগবে?

- ক) ২টি
- খ) ৪টি
- গ) ৩টি
- ঘ) ৫টি

**৩৯.** **SSD**-এর ডেটা নিরাপদে নিশ্চিহ্ন করার উপযুক্ত পদ্ধতি কোনটি?

- ক) Degaussing
- খ) Quick format
- গ) Cryptographic erase বা physical destruction
- ঘ) Recycle bin খালি করা

**৪০.** GDPR-এ সর্বোচ্চ জরিমানা কত?

- ক) €২০ মিলিয়ন বা বিশ্বব্যাপী বার্ষিক টার্নওভারের ৪% (যেটি বেশি)
- খ) €১ মিলিয়ন
- গ) শুধু টার্নওভারের ১০%
- ঘ) €২ মিলিয়ন স্থির

**৪১.** **ISO/IEC 27001:2022**-এর Annex A-তে মোট control কয়টি?

- ক) ১১৪
- খ) ৯৩
- গ) ১৩৩
- ঘ) ৮০

**৪২.** SANS-এর Incident Response (PICERL)-এর **শেষ ধাপ** কোনটি?

- ক) Eradication
- খ) Containment
- গ) Recovery
- ঘ) Lessons Learned

**৪৩.** **RPO** কী নির্দেশ করে?

- ক) সর্বোচ্চ সহনীয় ডেটা-হারানোর সময়কাল
- খ) সেবা পুনরুদ্ধারের লক্ষ্যমাত্রা সময়
- গ) ব্যবসা সর্বোচ্চ কতক্ষণ বন্ধ থাকতে পারে
- ঘ) Backup ফাইলের আকার

**৪৪.** Business Continuity Planning-এর **প্রথম ও মূল ধাপ** কোনটি?

- ক) Hot site নির্মাণ
- খ) Full interruption test
- গ) Business Impact Analysis (BIA)
- ঘ) Backup tape কেনা

**৪৫.** **Chain of custody** কী?

- ক) প্রমাণের hash মান
- খ) প্রমাণ encrypt করার পদ্ধতি
- গ) Forensic tool-এর লাইসেন্স
- ঘ) প্রমাণ কে, কখন, কোথায় হস্তান্তর করেছে তার অবিচ্ছিন্ন রেকর্ড

**৪৬.** **Nessus** কী ধরনের tool?

- ক) Packet sniffer
- খ) Vulnerability scanner
- গ) Password cracker
- ঘ) Firewall

**৪৭.** Cyber Kill Chain-এ আক্রমণকারী exploit ও malware জুড়ে ক্ষতিকর payload তৈরি করে — এটি কোন ধাপ?

- ক) Weaponization
- খ) Delivery
- গ) Installation
- ঘ) Reconnaissance

**৪৮.** ICT Act, 2006 অনুযায়ী Certifying Authority-দের licence প্রদান ও তদারকি করেন কে?

- ক) BTRC
- খ) Bangladesh Bank
- গ) Controller of Certifying Authorities (CCA)
- ঘ) NCSA

**৪৯.** ২০২৬ সালে বাংলাদেশের জাতীয় সংসদে পাস হওয়া সাইবার আইনের নাম কী?

- ক) সাইবার নিরাপত্তা আইন, ২০২৬
- খ) ডিজিটাল নিরাপত্তা আইন, ২০২৬
- গ) সাইবার সুরক্ষা আইন, ২০২৬
- ঘ) সাইবার সুরক্ষা অধ্যাদেশ, ২০২৬

**৫০.** উচ্চমূল্যের জরুরি আন্তঃব্যাংক লেনদেন real-time-এ ও প্রতিটি লেনদেন আলাদাভাবে (gross) নিষ্পত্তি করে কোন ব্যবস্থা?

- ক) BEFTN
- খ) NPSB
- গ) MFS
- ঘ) RTGS

---

---

# ✅ উত্তরমালা (পরীক্ষা শেষ হলে খুলবে)

| ১   | ২   | ৩   | ৪   | ৫   | ৬   | ৭   | ৮   | ৯   | ১০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| খ   | ক   | ঘ   | গ   | ক   | গ   | খ   | ঘ   | ক   | খ   |

| ১১  | ১২  | ১৩  | ১৪  | ১৫  | ১৬  | ১৭  | ১৮  | ১৯  | ২০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| গ   | ক   | ঘ   | খ   | গ   | ক   | ঘ   | খ   | গ   | ক   |

| ২১  | ২২  | ২৩  | ২৪  | ২৫  | ২৬  | ২৭  | ২৮  | ২৯  | ৩০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ঘ   | গ   | খ   | ক   | ঘ   | খ   | গ   | ক   | ঘ   | খ   |

| ৩১  | ৩২  | ৩৩  | ৩৪  | ৩৫  | ৩৬  | ৩৭  | ৩৮  | ৩৯  | ৪০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ক   | গ   | ঘ   | খ   | ক   | গ   | ঘ   | খ   | গ   | ক   |

| ৪১  | ৪২  | ৪৩  | ৪৪  | ৪৫  | ৪৬  | ৪৭  | ৪৮  | ৪৯  | ৫০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| খ   | ঘ   | ক   | গ   | ঘ   | খ   | ক   | গ   | গ   | ঘ   |

---

# 📖 ব্যাখ্যা ও ভুল Option-এর কারণ

| #   | Level  | Section | উত্তর ও ব্যাখ্যা                                                                                                                                                                                              |
| --- | ------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ১   | Easy   | P1-S1   | **খ) Digital signature** — private key দিয়ে sign হয়, তাই প্রেরক অস্বীকার করতে পারে না। ক) Hash-এ key/পরিচয় নেই; গ) নেটওয়ার্ক ফিল্টার; ঘ) disk redundancy।                                                 |
| ২   | Medium | P1-S1   | **ক) Separation of Duties** (Maker–Checker)। খ) ন্যূনতম অনুমতি; গ) স্তরভিত্তিক নিরাপত্তা; ঘ) গোপনীয়তার ওপর ভরসা।                                                                                             |
| ৩   | Tricky | P1-S1   | **ঘ) Critical** (৯.০–১০.০)। গ) High = ৭.০–৮.৯; খ) Medium = ৪.০–৬.৯; ক) Low = ০.১–৩.৯।                                                                                                                         |
| ৪   | Easy   | P1-S2   | **গ) Availability** — ফাইল ব্যবহারযোগ্য থাকে না (double extortion-এ Confidentiality-ও আক্রান্ত হয়, কিন্তু মূল প্রভাব Availability)। খ), ঘ) এখানে অপ্রাসঙ্গিক।                                                |
| ৫   | Medium | P1-S2   | **ক) Pharming** — DNS স্তরে redirect; user-কে ক্লিক করাতে হয় না। খ) SMS; গ) শীর্ষ কর্মকর্তা; ঘ) লোভ দেখানো (যেমন infected USB)।                                                                              |
| ৬   | Tricky | P1-S2   | **গ) Metamorphic** — পুরো code পুনর্লিখন। খ) Polymorphic শুধু decryptor/encryption বদলায়; ক), ঘ) সংক্রমণের স্থান অনুযায়ী ধরন।                                                                               |
| ৭   | Medium | P1-S3   | **খ) SYN scan** (half-open/stealth)। ক) পূর্ণ handshake করে (log-এ ধরা পড়ে); গ) UDP port; ঘ) কোন host চালু তা দেখা।                                                                                          |
| ৮   | Easy   | P1-S3   | **ঘ) Passive** — শুধু পর্যবেক্ষণ। ক), খ), গ) সবই Active (বদলায়/ব্যাহত করে)।                                                                                                                                  |
| ৯   | Tricky | P1-S3   | **ক) Password spraying** — ১ password, বহু account। খ) Brute force = ১ account, বহু password; গ) আগে-গণনা-করা hash table; ঘ) hash চুরি করে সরাসরি authenticate।                                               |
| ১০  | Medium | P1-S3   | **খ) Nonce/Timestamp/Sequence number**। ক) salt rainbow table-এর প্রতিরোধ; গ), ঘ) সম্পর্কহীন।                                                                                                                 |
| ১১  | Easy   | P1-S4   | **গ) FGH** — A+5=F, B+5=G, C+5=H। ক) shift ৪; খ) shift ৬; ঘ) ভুল বিন্যাস।                                                                                                                                     |
| ১২  | Tricky | P1-S4   | **ক) EOJ** — D(3)+B(1)=4→E; O(14)+A(0)=14→O; G(6)+D(3)=9→J। অন্য option-এ অক্ষরের যোগফল ভুল।                                                                                                                  |
| ১৩  | Medium | P1-S4   | **ঘ) 5×5** (I/J একসাথে, digraph substitution)। ক), খ) অমিল; গ) 26×26 = Vigenère-এর table।                                                                                                                     |
| ১৪  | Easy   | P2-S5   | **খ) 14** — AES-128→10, AES-192→12, AES-256→14। ক) AES-128; গ) AES-192; ঘ) AES-এ নেই।                                                                                                                         |
| ১৫  | Tricky | P2-S5   | **গ) 27** — n=55, φ=40; ৩×২৭=৮১=২×৪০+১ ✔। ক) ৩×১৩=৩৯ ≢ ১; খ) ৩×৭=২১ ≢ ১; ঘ) ৩×৩=৯ ≢ ১।                                                                                                                        |
| ১৬  | Medium | P2-S5   | **ক) ECDLP**। খ) এটি RSA-র; গ), ঘ) hash-এর আক্রমণ ধারণা।                                                                                                                                                      |
| ১৭  | Medium | P2-S5   | **ঘ) OCSP** — একটি certificate-এর real-time অবস্থা। ক) CRL = পুরো তালিকা (periodic); খ) certificate-এর ফরম্যাট; গ) Registration Authority।                                                                    |
| ১৮  | Tricky | P2-S5   | **খ) 112 bit**। ক) 168 হলো key দৈর্ঘ্য, কার্যকর নিরাপত্তা নয়; গ) DES; ঘ) 3DES-এ নেই।                                                                                                                         |
| ১৯  | Easy   | P2-S5   | **গ) 256 bit** (৬৪ hex)। ক) MD5; খ) SHA-1; ঘ) SHA-512।                                                                                                                                                        |
| ২০  | Easy   | P2-S6   | **ক) 443**। খ) HTTP; গ) SSH; ঘ) FTP control।                                                                                                                                                                  |
| ২১  | Medium | P2-S6   | **ঘ)** Tunnel mode = পুরো মূল packet + নতুন IP header (site-to-site)। ক) এটি Transport mode; খ) অসঙ্গত; গ) ESP-ও ব্যবহার করা যায়।                                                                            |
| ২২  | Tricky | P2-S6   | **গ) Ephemeral ECDHE** — প্রতি session-এ নতুন key। ক), খ) static key ফাঁস হলে অতীতের session খোলা যায়; ঘ) key exchange নয়।                                                                                  |
| ২৩  | Medium | P2-S6   | **খ) SFTP** (SSH, port 22)। ক) FTP + TLS; গ) অনিরাপদ, UDP 69; ঘ) plaintext।                                                                                                                                   |
| ২৪  | Easy   | P2-S7   | **ক) Password + OTP** (Know + Have)। খ), গ), ঘ) সবই একই factor (Know) — MFA নয়।                                                                                                                              |
| ২৫  | Medium | P2-S7   | **ঘ) EER/CER** — FAR = FRR যে বিন্দুতে; কম হলে ভালো। ক), খ), গ) নির্ভুলতার একক মাপ নয়।                                                                                                                       |
| ২৬  | Tricky | P2-S7   | **খ) Clock synchronization** (সাধারণত ≤ ৫ মিনিট skew)। ক), গ), ঘ) সম্পর্কহীন।                                                                                                                                 |
| ২৭  | Tricky | P2-S7   | **গ) No read down, no write up** (integrity)। ক) Bell–LaPadula (confidentiality); খ), ঘ) ভুল সমন্বয়।                                                                                                         |
| ২৮  | Easy   | P2-S8   | **ক) IPS** — inline ও preventive। খ) IDS সাধারণত passive/out-of-band; গ) log বিশ্লেষণ; ঘ) decoy।                                                                                                              |
| ২৯  | Medium | P2-S8   | **ঘ) Reverse proxy**। ক) Forward proxy client-এর পক্ষে; খ) decoy; গ) Network Access Control।                                                                                                                  |
| ৩০  | Tricky | P2-S8   | **খ) False negative** — আক্রমণ মিস; সবচেয়ে বিপজ্জনক। ক) নিরীহ ট্রাফিকে alert; গ) আক্রমণে alert; ঘ) নিরীহে alert নেই।                                                                                         |
| ৩১  | Easy   | P2-S8   | **ক) SIEM**। খ) DLP ডেটা ফাঁস রোধ; গ) HSM key সুরক্ষা; ঘ) CASB cloud নীতি প্রয়োগ।                                                                                                                            |
| ৩২  | Medium | P3-S9   | **গ)** HttpOnly = JavaScript cookie পড়তে পারে না (XSS-এ cookie চুরি কমায়)। ক) Secure flag; খ) SameSite; ঘ) অসঙ্গত।                                                                                          |
| ৩৩  | Medium | P3-S9   | **ঘ) ASLR**। ক) DEP data অঞ্চলে code চলা বন্ধ করে; খ) canary return address রক্ষা করে; গ) fuzzing = test কৌশল।                                                                                                |
| ৩৪  | Tricky | P3-S9   | **খ)** ২০২৫-এ SSRF → A01 Broken Access Control-এ মিশেছে। ক) ২০২১-এ A10 ছিল; গ), ঘ) ভুল।                                                                                                                       |
| ৩৫  | Medium | P3-S9   | **ক) Integrity**। খ) Information Disclosure; গ) DoS; ঘ) Spoofing।                                                                                                                                             |
| ৩৬  | Easy   | P3-S10  | **গ) TLS/HTTPS**। ক) FDE (rest); খ) database encryption (rest); ঘ) masking ডেটা আড়াল, transit নয়।                                                                                                           |
| ৩৭  | Medium | P3-S10  | **ঘ)** HSM-এ key hardware-এর ভেতরে থাকে। ক), খ), গ) HSM-এর বৈশিষ্ট্য নয়।                                                                                                                                     |
| ৩৮  | Tricky | P3-S10  | **খ) ৪টি** = Full + সোম + মঙ্গল + বুধ। গ) Full ভুলে গেলে ৩ হয় (ফাঁদ); Differential হলে লাগত মাত্র ২টি।                                                                                                       |
| ৩৯  | Medium | P3-S10  | **গ)** SSD-তে crypto erase/secure erase/ধ্বংস। ক) Degaussing শুধু চৌম্বকীয় media-য়; খ), ঘ) ডেটা অবশিষ্ট থাকে।                                                                                               |
| ৪০  | Medium | P3-S11  | **ক) €২০M বা ৪% (যেটি বেশি)**। খ), ঘ) ছোট স্থির অঙ্ক; গ) ১০% নয়।                                                                                                                                             |
| ৪১  | Medium | P3-S11  | **খ) ৯৩** (৪ theme)। ক) ১১৪ = ২০১৩ সংস্করণ; গ), ঘ) ভুল।                                                                                                                                                       |
| ৪২  | Easy   | P3-S11  | **ঘ) Lessons Learned**। ক), খ), গ) মাঝের ধাপ (Containment → Eradication → Recovery)।                                                                                                                          |
| ৪৩  | Easy   | P3-S11  | **ক)** RPO = সহনীয় ডেটা-হারানোর সময়। খ) RTO; গ) MTD; ঘ) অপ্রাসঙ্গিক।                                                                                                                                        |
| ৪৪  | Tricky | P3-S11  | **গ) BIA**। ক), খ), ঘ) পরবর্তী ধাপের কাজ বা অপ্রাসঙ্গিক।                                                                                                                                                      |
| ৪৫  | Medium | P3-S12  | **ঘ) Chain of custody**। ক) integrity যাচাই; খ), গ) ভিন্ন বিষয়।                                                                                                                                              |
| ৪৬  | Easy   | P3-S12  | **খ) Vulnerability scanner**। ক) Wireshark; গ) John/Hashcat; ঘ) ভিন্ন।                                                                                                                                        |
| ৪৭  | Tricky | P3-S12  | **ক) Weaponization** (২য় ধাপ)। খ) পাঠানো; গ) ইনস্টল; ঘ) তথ্য সংগ্রহ (১ম ধাপ)।                                                                                                                                |
| ৪৮  | Medium | P3-S13  | **গ) CCA**। ক) টেলিকম নিয়ন্ত্রক; খ) কেন্দ্রীয় ব্যাংক; ঘ) জাতীয় সাইবার সুরক্ষা এজেন্সি।                                                                                                                     |
| ৪৯  | Tricky | P3-S13  | **গ) সাইবার সুরক্ষা আইন, ২০২৬** (সংবাদ অনুযায়ী ১০ এপ্রিল ২০২৬ পাস; ২০২৫-এর অধ্যাদেশ রহিত)। ক) ২০২৩-এর নাম "নিরাপত্তা"; খ) ২০১৮-র নাম; ঘ) অধ্যাদেশ ২০২৫-এ। ⚠️ আইনি তথ্য দ্রুত বদলায়, পরীক্ষার আগে যাচাই করো। |
| ৫০  | Easy   | P3-S13  | **ঘ) RTGS**। ক) BEFTN = batch ACH; খ) NPSB = আন্তঃব্যাংক switch; গ) MFS = মোবাইল আর্থিক সেবা।                                                                                                                 |

---

# 📊 স্কোর ও বিশ্লেষণ

**তোমার ফল:** সঠিক = \_**\_ · ভুল = \_\_** · বাদ = \_**\_
\*\*Final Score = সঠিক − (ভুল × ০.২৫) = \_\_** / ৫০\*\*

| স্কোর      | মূল্যায়ন                                       |
| ---------- | ----------------------------------------------- |
| ৪২+        | অত্যন্ত ভালো — Trap অংশে চোখ বুলিয়ে ধরে রাখো   |
| ৩৫–৪১.৯    | ভালো — ভুল প্রশ্নের Section আবার পড়ো           |
| ২৮–৩৪.৯    | মাঝারি — দুর্বল Part পুনরায় পড়ে আবার Test দাও |
| ২৮-এর নিচে | মূল Notes (বিশেষ করে ⚠️ Exam Traps) আবার পড়ো   |

**কোন প্রশ্ন ভুল হলে কোথায় ফিরবে:**

| প্রশ্ন নং | বিষয়                                        | ফিরে যাও             |
| --------- | -------------------------------------------- | -------------------- |
| ১–৪       | Security Fundamentals, ransomware            | Part 1 — Section 1–2 |
| ৫–১০      | Malware, Social engineering, Network attacks | Part 1 — Section 2–3 |
| ১১–১৩     | Classical cipher                             | Part 1 — Section 4   |
| ১৪–১৯     | Modern crypto, Hash, PKI                     | Part 2 — Section 5   |
| ২০–২৩     | TLS, IPsec, SSH, port                        | Part 2 — Section 6   |
| ২৪–২৭     | Authentication, Access control               | Part 2 — Section 7   |
| ২৮–৩১     | Firewall, IDS/IPS, Proxy, SIEM               | Part 2 — Section 8   |
| ৩২–৩৫     | Secure programming, OWASP, STRIDE            | Part 3 — Section 9   |
| ৩৬–৩৯     | Data security, Backup, Key management        | Part 3 — Section 10  |
| ৪০–৪৪     | GDPR, ISO, IR, BCP/DR                        | Part 3 — Section 11  |
| ৪৫–৪৭     | Forensics, Pen test, Kill chain              | Part 3 — Section 12  |
| ৪৮–৫০     | Bangladesh আইন ও Payment system              | Part 3 — Section 13  |
