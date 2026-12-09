# ch07-Security - Part 1

# 🔐 Cybersecurity, Secure Programming and Data Security — Part 1

> **Target:** Bangladesh Bank Assistant Director (ICT) Preliminary MCQ | BCS | Govt IT Recruitment
> **Part 1 কভার করে:** Section 1 (Security Fundamentals) · Section 2 (Malware ও Social Engineering) · Section 3 (Network Attacks) · Section 4 (Cryptography Basics)
> **Source:** নিজের জ্ঞান থেকে। যেখানে বই/সোর্সে মতভেদ আছে সেখানে ⚠️ চিহ্ন দেওয়া হয়েছে।
> **মনে রাখবে:** 0.25 negative marking আছে — তাই যে বিষয়ে ১০০% নিশ্চিত নও, সেখানে Difference ও Trap অংশ বেশি পড়ো।

---

## 📑 সূচিপত্র

1. [Section 1: Security Fundamentals](#section-1-security-fundamentals)
2. [Section 2: Malware ও Social Engineering](#section-2-malware-ও-social-engineering)
3. [Section 3: Network Attacks](#section-3-network-attacks)
4. [Section 4: Cryptography Basics](#section-4-cryptography-basics)
5. [Part 1 Important MCQs (20টি)](#part-1-important-mcqs)
6. [Part 1 Quick Revision](#part-1-quick-revision)

---

# Section 1: Security Fundamentals

## 1.1 Topic Introduction

**Information Security (InfoSec)** হলো তথ্য ও তথ্য-ব্যবস্থাকে অননুমোদিত access, ব্যবহার, প্রকাশ, পরিবর্তন ও ধ্বংস থেকে রক্ষা করার প্রক্রিয়া।
**Cybersecurity** মূলত cyberspace (network, computer, internet-connected system)-এর নিরাপত্তা। InfoSec তুলনামূলক বড় ধারণা (কাগজের তথ্যও এর মধ্যে পড়ে)।

## 1.2 CIA Triad

> **CIA Triad** is the core model of information security: **C**onfidentiality, **I**ntegrity, **A**vailability.

| উপাদান              | অর্থ (বাংলা) | কী নিশ্চিত করে                           | সাধারণ Control                                      | লঙ্ঘনের উদাহরণ                |
| ------------------- | ------------ | ---------------------------------------- | --------------------------------------------------- | ----------------------------- |
| **Confidentiality** | গোপনীয়তা    | শুধু অনুমোদিত ব্যক্তি তথ্য দেখতে পারবে   | Encryption, Access control, MFA                     | Data leak, Sniffing           |
| **Integrity**       | অখণ্ডতা      | তথ্য অননুমোদিতভাবে বদলায়নি              | Hash, Digital signature, Checksum, Version control  | ব্যাংক ব্যালেন্স গোপনে বদলানো |
| **Availability**    | প্রাপ্যতা    | প্রয়োজনের সময় সিস্টেম/তথ্য পাওয়া যাবে | Redundancy, Backup, Load balancing, DDoS protection | DoS/DDoS, Ransomware          |

```
            Confidentiality
                 /\
                /  \
               /    \
              /  CIA \
             /________\
        Integrity    Availability
```

### DAD Triad (CIA-এর বিপরীত)

| CIA             | বিপরীত (DAD)                |
| --------------- | --------------------------- |
| Confidentiality | **D**isclosure              |
| Integrity       | **A**lteration              |
| Availability    | **D**enial (বা Destruction) |

### CIA-এর বাইরে গুরুত্বপূর্ণ ধারণা

| Term                                    | অর্থ                                                   | Control/Technique                   |
| --------------------------------------- | ------------------------------------------------------ | ----------------------------------- |
| **Authenticity**                        | তথ্য/ব্যবহারকারী আসলেই দাবি করা উৎস থেকে এসেছে         | Digital certificate, Authentication |
| **Non-repudiation** (অস্বীকার-অযোগ্যতা) | প্রেরক পরে বলতে পারবে না "আমি পাঠাইনি"                 | **Digital signature**, Audit log    |
| **Accountability** (দায়বদ্ধতা)         | প্রতিটি কাজ নির্দিষ্ট ব্যবহারকারীর সাথে যুক্ত করা যায় | Logging, Auditing                   |
| **Privacy**                             | ব্যক্তিগত তথ্যের ওপর ব্যক্তির নিয়ন্ত্রণ               | Data protection law (যেমন GDPR)     |

> **Parkerian Hexad:** CIA + Possession/Control + Authenticity + Utility (ছয় উপাদান)।

### ⚠️ Exam Traps — CIA

- **Integrity ≠ Confidentiality।** Hash দিয়ে integrity যাচাই হয়, গোপনীয়তা নয়।
- **Encryption** মূলত **Confidentiality** দেয়; Integrity নিজে থেকে দেয় না।
- **Digital signature** দেয় **Integrity + Authentication + Non-repudiation** (Confidentiality নয়)।
- **Ransomware** শুধু Confidentiality নয়, প্রধানত **Availability**-এর ওপর আঘাত (ফাইল লক)।

---

## 1.3 AAA Framework

| ধাপ                       | প্রশ্ন                | ব্যাখ্যা         | উদাহরণ                       |
| ------------------------- | --------------------- | ---------------- | ---------------------------- |
| **Identification**        | "তুমি কে বলছ?"        | পরিচয় দাবি      | Username                     |
| **Authentication**        | "প্রমাণ করো"          | পরিচয় যাচাই     | Password, OTP, Fingerprint   |
| **Authorization**         | "তুমি কী করতে পারবে?" | অনুমতি নির্ধারণ  | ফাইল read-only, admin access |
| **Accounting** (Auditing) | "তুমি কী করেছ?"       | কার্যক্রম রেকর্ড | Login time, command log      |

**সঠিক ক্রম:** Identification → Authentication → Authorization → Accounting।

| AAA Protocol | Transport | Port                                   | মন্তব্য                                                          |
| ------------ | --------- | -------------------------------------- | ---------------------------------------------------------------- |
| **RADIUS**   | UDP       | **1812** (auth), **1813** (accounting) | Authentication ও Authorization একসাথে; শুধু password encrypt করে |
| **TACACS+**  | TCP       | **49**                                 | Cisco-র; AAA আলাদা করা যায়; পুরো packet body encrypt            |
| **Diameter** | TCP/SCTP  | 3868                                   | RADIUS-এর উত্তরসূরি                                              |

> ⚠️ **নোট:** RADIUS-এর পুরনো (legacy) port 1645/1646 ছিল; আধুনিক standard 1812/1813।
> ⚠️ কিছু বইয়ে "Accounting" ও "Auditing" সমার্থক ধরা হয়; কিছুতে Auditing আলাদা (পর্যালোচনা) ধরা হয়। MCQ-তে "Accounting" থাকলে AAA-এর তৃতীয় A ধরবে।

---

## 1.4 Threat, Vulnerability, Risk, Exploit, Attack

| Term              | সংজ্ঞা                                                                           | উদাহরণ                                   |
| ----------------- | -------------------------------------------------------------------------------- | ---------------------------------------- |
| **Asset**         | সুরক্ষার যোগ্য মূল্যবান কিছু                                                     | Database, Server, Customer data          |
| **Threat**        | ক্ষতির সম্ভাব্য কারণ/উৎস                                                         | Hacker, Malware, বন্যা, Insider          |
| **Vulnerability** | সিস্টেমের দুর্বলতা                                                               | Unpatched software, Weak password        |
| **Exploit**       | Vulnerability কাজে লাগানোর code/technique                                        | Buffer overflow exploit code             |
| **Attack**        | Threat-এর বাস্তব প্রয়োগ (সক্রিয় প্রচেষ্টা)                                     | SQL injection চালানো                     |
| **Risk**          | Threat কোনো vulnerability কাজে লাগিয়ে asset-এর ক্ষতি করার **সম্ভাবনা ও প্রভাব** | "Unpatched server-এ ransomware-এর ঝুঁকি" |
| **Zero-day**      | Vendor-এর জানা নেই/patch নেই এমন vulnerability                                   | —                                        |

### Risk Formula

```
Risk = Threat × Vulnerability × Asset Value
অথবা (সরলভাবে)
Risk = Likelihood × Impact
```

> ⚠️ বিভিন্ন বইয়ে formula ভিন্ন আকারে আছে। MCQ-তে "Threat × Vulnerability × Asset (Impact)" বা "Likelihood × Impact" দুটোই গ্রহণযোগ্য; option-এ যেটা আছে সেটা মেলাও।

### Quantitative Risk Analysis (Calculation)

```
SLE (Single Loss Expectancy) = Asset Value (AV) × Exposure Factor (EF)
ALE (Annualized Loss Expectancy) = SLE × ARO (Annualized Rate of Occurrence)
```

**উদাহরণ:** Server-এর মূল্য ৫,০০,০০০ টাকা, একটি incident-এ ২০% ক্ষতি, বছরে ০.৫ বার ঘটে।

- SLE = 5,00,000 × 0.20 = **1,00,000**
- ALE = 1,00,000 × 0.5 = **50,000 টাকা/বছর**
- **সিদ্ধান্ত:** যদি control-এর বার্ষিক খরচ ALE-এর চেয়ে কম হয়, তাহলে control সাধারণত লাভজনক।

### Risk Treatment (Risk Response)

| কৌশল                  | ব্যাখ্যা                   | উদাহরণ                     |
| --------------------- | -------------------------- | -------------------------- |
| **Avoid**             | ঝুঁকিপূর্ণ কাজটাই বন্ধ করা | ঝুঁকিপূর্ণ service বন্ধ    |
| **Mitigate / Reduce** | ঝুঁকি কমানো                | Firewall, patching         |
| **Transfer / Share**  | তৃতীয় পক্ষে হস্তান্তর     | **Insurance**, outsourcing |
| **Accept**            | ঝুঁকি মেনে নেওয়া          | কম ক্ষতির ঝুঁকি            |

> **Residual risk** = Control প্রয়োগের পরও অবশিষ্ট ঝুঁকি।

### Vulnerability Scoring

- **CVE** (Common Vulnerabilities and Exposures): vulnerability-র unique ID (যেমন CVE-2021-44228)।
- **CVSS** (Common Vulnerability Scoring System): স্কোর **0.0–10.0**।

| CVSS v3.x Severity | Score      |
| ------------------ | ---------- |
| None               | 0.0        |
| Low                | 0.1 – 3.9  |
| Medium             | 4.0 – 6.9  |
| High               | 7.0 – 8.9  |
| Critical           | 9.0 – 10.0 |

### Threat Actor-এর ধরন

Script kiddie (অদক্ষ, ready tool ব্যবহার) · Hacktivist (রাজনৈতিক/সামাজিক উদ্দেশ্য) · Insider (ভেতরের লোক) · Organized crime (আর্থিক লাভ) · Nation-state / **APT** (Advanced Persistent Threat — দীর্ঘমেয়াদি, লক্ষ্যভিত্তিক)।

---

## 1.5 Security Controls

| ধরন (Function)   | কাজ                         | উদাহরণ                      |
| ---------------- | --------------------------- | --------------------------- |
| **Preventive**   | ঘটনা ঠেকায়                 | Firewall, Lock, Encryption  |
| **Detective**    | ঘটনা শনাক্ত করে             | IDS, CCTV, Log review       |
| **Corrective**   | ক্ষতি সারায়                | Patch, Antivirus quarantine |
| **Deterrent**    | নিরুৎসাহিত করে              | Warning sign, Policy        |
| **Recovery**     | স্বাভাবিক অবস্থায় ফেরায়   | Backup restore, DR site     |
| **Compensating** | মূল control না থাকলে বিকল্প | Manual approval             |

**ক্যাটাগরি অনুযায়ী:** **Administrative** (policy, training) · **Technical/Logical** (firewall, encryption) · **Physical** (lock, guard, CCTV)।

---

## 1.6 Security Policy, Standard, Procedure, Guideline, Baseline

| Term          | বৈশিষ্ট্য                                                    | বাধ্যতামূলক?    | স্তর                           |
| ------------- | ------------------------------------------------------------ | --------------- | ------------------------------ |
| **Policy**    | সংস্থার উচ্চ-স্তরের লক্ষ্য ও নিয়ম ("কী ও কেন")              | **হ্যাঁ**       | সর্বোচ্চ (management অনুমোদিত) |
| **Standard**  | নির্দিষ্ট প্রযুক্তিগত মান (যেমন "password কমপক্ষে ১২ অক্ষর") | **হ্যাঁ**       | মাঝারি                         |
| **Baseline**  | ন্যূনতম নিরাপত্তা কনফিগারেশন                                 | হ্যাঁ           | মাঝারি                         |
| **Procedure** | ধাপে ধাপে কাজের নির্দেশনা ("কীভাবে")                         | হ্যাঁ           | নিম্ন (বিস্তারিত)              |
| **Guideline** | পরামর্শ/সুপারিশ                                              | **না (ঐচ্ছিক)** | নমনীয়                         |

> **একলাইনে:** Policy = **কেন/কী**, Procedure = **কীভাবে**, Guideline = **পরামর্শ** (mandatory নয়)।

---

## 1.7 মূল নিরাপত্তা নীতি (Principles)

| Principle                          | অর্থ                                                                                                                 |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Defense in Depth**               | একাধিক স্তরের নিরাপত্তা (layered security); একটি ব্যর্থ হলে অন্যটি রক্ষা করে                                         |
| **Least Privilege**                | কাজের জন্য **ন্যূনতম** অনুমতি দেওয়া                                                                                 |
| **Need to Know**                   | যতটুকু জানা প্রয়োজন ততটুকুই তথ্য দেওয়া                                                                             |
| **Separation of Duties (SoD)**     | একজনের হাতে পুরো প্রক্রিয়া না দেওয়া (যেমন payment তৈরি ও অনুমোদন আলাদা ব্যক্তি) — **ব্যাংকে অত্যন্ত গুরুত্বপূর্ণ** |
| **Job Rotation / Mandatory Leave** | জালিয়াতি ধরার সুযোগ বাড়ায়                                                                                         |
| **Fail-safe / Fail-secure**        | ব্যর্থ হলে নিরাপদ অবস্থায় যাওয়া                                                                                    |
| **Security by Obscurity**          | গোপনীয়তার ওপর ভরসা — **নির্ভরযোগ্য নয়** (Kerckhoffs-এর বিরোধী)                                                     |
| **Zero Trust**                     | "Never trust, always verify" — network-এর ভেতরের হলেও বিশ্বাস নয়                                                    |
| **Four-eyes principle**            | গুরুত্বপূর্ণ লেনদেনে দুজনের অনুমোদন (Maker–Checker)                                                                  |

---

# Section 2: Malware ও Social Engineering

## 2.1 Malware Introduction

> **Malware (Malicious Software):** ক্ষতিকর উদ্দেশ্যে তৈরি সফটওয়্যার, যা সিস্টেমের ক্ষতি, তথ্য চুরি বা অননুমোদিত নিয়ন্ত্রণ নিতে ব্যবহৃত হয়।

## 2.2 Malware-এর ধরন

| Malware                        | মূল বৈশিষ্ট্য                                                                        | নিজে ছড়ায়?                | Host দরকার?                   |
| ------------------------------ | ------------------------------------------------------------------------------------ | --------------------------- | ----------------------------- |
| **Virus**                      | অন্য program/file-এ নিজেকে যুক্ত করে; **user action** (file চালানো) লাগে             | হ্যাঁ (file-এর মাধ্যমে)     | **হ্যাঁ**                     |
| **Worm**                       | **Standalone**; network দিয়ে **স্বয়ংক্রিয়ভাবে** ছড়ায়                            | **হ্যাঁ**                   | **না**                        |
| **Trojan Horse**               | বৈধ software সেজে থাকে; **নিজে replicate করে না**                                    | **না**                      | না (নিজেই একটি program)       |
| **Ransomware**                 | ফাইল encrypt/lock করে মুক্তিপণ চায়                                                  | কখনো (WannaCry worm-এর মতো) | —                             |
| **Spyware**                    | গোপনে তথ্য সংগ্রহ ও পাঠায়                                                           | না                          | —                             |
| **Adware**                     | অযাচিত বিজ্ঞাপন দেখায়                                                               | না                          | —                             |
| **Rootkit**                    | নিজের ও অন্য malware-এর **অস্তিত্ব লুকায়**, privileged (root/admin) access ধরে রাখে | না                          | OS/kernel/firmware স্তরে থাকে |
| **Botnet**                     | সংক্রমিত "zombie/bot" device-এর নেটওয়ার্ক, **C&C server** থেকে নিয়ন্ত্রিত          | —                           | —                             |
| **Logic Bomb**                 | নির্দিষ্ট শর্তে (তারিখ/ঘটনা) সক্রিয় হয় (**Time bomb** = সময়ভিত্তিক)               | না                          | —                             |
| **Keylogger**                  | কীবোর্ড চাপ রেকর্ড করে (software/hardware)                                           | না                          | —                             |
| **Backdoor**                   | স্বাভাবিক authentication এড়িয়ে গোপন প্রবেশপথ                                       | না                          | —                             |
| **RAT** (Remote Access Trojan) | দূর থেকে পূর্ণ নিয়ন্ত্রণ                                                            | না                          | —                             |
| **Fileless malware**           | Disk-এ ফাইল না রেখে memory/PowerShell-এ চলে                                          | —                           | —                             |
| **Scareware**                  | ভুয়া সতর্কবার্তা দিয়ে কিছু কেনাতে/ইনস্টল করাতে বাধ্য করে                           | না                          | —                             |
| **Cryptojacking**              | অন্যের CPU দিয়ে গোপনে cryptocurrency mining                                         | না                          | —                             |

### Virus-এর উপধরন

| ধরন                   | বৈশিষ্ট্য                                               |
| --------------------- | ------------------------------------------------------- |
| **Boot sector virus** | Boot sector/MBR সংক্রমিত করে                            |
| **File infector**     | Executable (.exe, .com) সংক্রমিত করে                    |
| **Macro virus**       | Word/Excel macro-তে থাকে                                |
| **Polymorphic**       | প্রতিবার **encryption/decryptor বদলে** signature বদলায় |
| **Metamorphic**       | প্রতিবার **নিজের code পুনর্লিখন** করে (আরও জটিল)        |
| **Stealth**           | Antivirus থেকে লুকাতে চেষ্টা করে                        |
| **Multipartite**      | একাধিক উপায়ে (boot + file) সংক্রমিত করে                |

### Virus vs Worm vs Trojan (সবচেয়ে গুরুত্বপূর্ণ তুলনা)

| বিষয়             | Virus                       | Worm                                                      | Trojan                             |
| ----------------- | --------------------------- | --------------------------------------------------------- | ---------------------------------- |
| Host file দরকার   | হ্যাঁ                       | **না**                                                    | না                                 |
| User action দরকার | সাধারণত হ্যাঁ               | **না**                                                    | হ্যাঁ (user-কে ধোঁকা দিয়ে চালানো) |
| Self-replication  | হ্যাঁ                       | **হ্যাঁ**                                                 | **না**                             |
| ছড়ানোর মাধ্যম    | File sharing, USB           | **Network**                                               | Download/Email attachment          |
| ক্ষতির ধরন        | File নষ্ট                   | Bandwidth শেষ, network ধীর                                | Backdoor, data চুরি                |
| বিখ্যাত উদাহরণ    | Brain, CIH, Melissa (macro) | **Morris (1988), ILOVEYOU, Code Red, Conficker, Stuxnet** | Zeus, Emotet (Trojan হিসেবে শুরু)  |

### বিখ্যাত ঘটনা (সংক্ষেপে)

| ঘটনা                   | মূল তথ্য                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| **Morris Worm (1988)** | ইন্টারনেটে ছড়ানো প্রথম বিখ্যাত worm                                                       |
| **WannaCry (2017)**    | Ransomware + worm-এর মতো ছড়ায়; Windows **SMB** vulnerability **EternalBlue** ব্যবহার করে |
| **NotPetya (2017)**    | Ransomware-এর ছদ্মবেশে destructive malware                                                 |
| **Stuxnet (2010)**     | Industrial control system (ICS/SCADA) লক্ষ্য করা worm                                      |
| **Mirai (2016)**       | IoT device নিয়ে botnet; বড় DDoS (Dyn আক্রমণ)                                             |
| **Zeus**               | ব্যাংকিং Trojan                                                                            |

> ⚠️ **"প্রথম ভাইরাস" নিয়ে মতভেদ:** **Creeper** (1971, ARPANET-এ self-replicating experimental program), **Elk Cloner** (1982, Apple II), **Brain** (1986, প্রথম IBM PC virus বলে পরিচিত)। প্রশ্নে "প্রথম PC virus" থাকলে সাধারণত **Brain**; "প্রথম self-replicating program" থাকলে সাধারণত **Creeper**। নিশ্চিত না হলে এই প্রশ্ন ছেড়ে দেওয়াই নিরাপদ।

### Botnet কীভাবে কাজ করে

```
Attacker (Botmaster)
        |
        v
  C&C Server (Command & Control)
   /    |     |     \
Bot1  Bot2  Bot3 ... BotN   (Zombie computers / IoT)
   \    |     |     /
        v
    Victim Server  ← DDoS / Spam / Credential theft
```

### Ransomware-এর ধরন

- **Crypto ransomware:** ফাইল encrypt করে (WannaCry)।
- **Locker ransomware:** পুরো device লক করে।
- **Double extortion:** ফাইল encrypt + চুরি করা তথ্য ফাঁসের হুমকি।
- **প্রতিরোধ:** Offline/immutable **backup**, patching, email filtering। মুক্তিপণ দেওয়া সুপারিশ করা হয় না (ফাইল ফেরত পাওয়ার নিশ্চয়তা নেই)।

### ⚠️ Exam Traps — Malware

- "**Worm-কে host file লাগে**" ❌ — Virus-কে লাগে, Worm-কে লাগে না।
- "**Trojan নিজে ছড়ায়**" ❌ — Trojan self-replicate করে না।
- Rootkit-এর কাজ ransom চাওয়া নয় ❌ — কাজ **লুকানো ও privilege ধরে রাখা**।
- Spyware ≠ Adware: Spyware **তথ্য চুরি**, Adware **বিজ্ঞাপন**।
- Polymorphic vs Metamorphic: Polymorphic = **decryptor/encryption বদলায়**, Metamorphic = **পুরো code নতুন করে লেখে**।
- Logic bomb নিজে ছড়ায় না; শর্ত পূরণে "বিস্ফোরিত" হয়।

---

## 2.3 Social Engineering

> **Social Engineering:** প্রযুক্তি নয়, **মানুষের মনস্তত্ত্ব** (বিশ্বাস, ভয়, লোভ, তাড়া, কর্তৃত্ব) কাজে লাগিয়ে তথ্য আদায় বা প্রবেশাধিকার পাওয়া। **"মানুষই সবচেয়ে দুর্বল সংযোগ (weakest link)"।**

| আক্রমণ                              | মাধ্যম               | বৈশিষ্ট্য                                                                                   |
| ----------------------------------- | -------------------- | ------------------------------------------------------------------------------------------- |
| **Phishing**                        | Email                | ব্যাপকভাবে ভুয়া email পাঠিয়ে credential/টাকা আদায়                                        |
| **Spear Phishing**                  | Email                | **নির্দিষ্ট ব্যক্তি/সংস্থাকে** লক্ষ্য করে, personalised                                     |
| **Whaling**                         | Email                | **শীর্ষ কর্মকর্তা (CEO/CFO)** লক্ষ্য                                                        |
| **Vishing**                         | **Voice call (ফোন)** | ফোনে ব্যাংক কর্মকর্তা সেজে OTP/PIN চাওয়া                                                   |
| **Smishing**                        | **SMS**              | SMS-এ ভুয়া লিংক/বার্তা                                                                     |
| **Pharming**                        | DNS/hosts file       | **DNS poisoning/ম্যালওয়্যার** দিয়ে ব্যবহারকারীকে ভুয়া সাইটে পাঠানো (user ক্লিক না করলেও) |
| **Clone Phishing**                  | Email                | আগের বৈধ email-এর হুবহু কপি, লিংক বদলে                                                      |
| **BEC** (Business Email Compromise) | Email                | কর্মকর্তার email সেজে টাকা স্থানান্তরের নির্দেশ                                             |
| **Pretexting**                      | যেকোনো               | বানানো গল্প/পরিস্থিতি তৈরি করে তথ্য আদায়                                                   |
| **Baiting**                         | Physical/Digital     | লোভ দেখানো — যেমন রাস্তায় রাখা **infected USB**                                            |
| **Quid pro quo**                    | ফোন/সরাসরি           | "সাহায্যের বিনিময়ে তথ্য" (ভুয়া IT support)                                                |
| **Tailgating**                      | Physical             | অনুমতি ছাড়া অনুমোদিত ব্যক্তির পেছনে ঢোকা                                                   |
| **Piggybacking**                    | Physical             | অনুমোদিত ব্যক্তির **সম্মতিতে/সহায়তায়** ঢোকা                                               |
| **Shoulder surfing**                | Physical             | কাঁধের ওপর দিয়ে PIN/password দেখা                                                          |
| **Dumpster diving**                 | Physical             | ফেলে দেওয়া কাগজ/ডিভাইস থেকে তথ্য সংগ্রহ                                                    |
| **Watering hole**                   | Web                  | লক্ষ্য গোষ্ঠীর নিয়মিত ভিজিট করা সাইট সংক্রমিত করা                                          |
| **Evil twin**                       | Wi-Fi                | বৈধ Wi-Fi-এর মতো ভুয়া hotspot                                                              |

> ⚠️ **Tailgating vs Piggybacking:** কিছু সোর্স দুটিকে সমার্থক ধরে; কিছু সোর্সে পার্থক্য: Tailgating = অনুমতি **ছাড়া**, Piggybacking = অনুমতি **সহ**। MCQ-তে উভয় option থাকলে প্রশ্নের শব্দ ("without consent/with consent") দেখো।

### Phishing চেনার লক্ষণ

জরুরি তাড়া ("এখনই ক্লিক করুন") · সন্দেহজনক URL/sender · বানান ভুল · সাধারণ সম্বোধন ("Dear Customer") · অপ্রত্যাশিত attachment · ব্যাংক কখনো **OTP/PIN/Password** চায় না।

### প্রতিরোধ

Security awareness training · MFA · Email filtering/**SPF, DKIM, DMARC** (email spoofing রোধে) · লিংকে hover করে যাচাই · সন্দেহজনক USB না লাগানো · Physical access control (badge, mantrap)।

### 🏦 Bangladesh প্রেক্ষাপট

**Mobile Financial Services (MFS)** — bKash, Nagad, Rocket-এ ভুয়া কলে **OTP/PIN** চাওয়া (**vishing**), ভুয়া SMS লিংক (**smishing**), ভুয়া Facebook পেজ/লটারির প্রলোভন — খুব প্রচলিত। নিয়ম: **PIN/OTP কাউকে বলা যায় না**, এমনকি কোম্পানির কর্মীকেও নয়।

### ⚠️ Exam Traps — Social Engineering

- **Smishing = SMS**, **Vishing = Voice** (দুটি উল্টে দেওয়া হয়)।
- **Whaling = বড় কর্তা**, **Spear = নির্দিষ্ট ব্যক্তি**, **Phishing = ব্যাপক**।
- **Pharming** user-কে ভুল ঠিকানায় পাঠায় (DNS স্তরে), user-কে ধোঁকা দেওয়ার দরকার হয় না — **Phishing-এ user-কে নিজে ক্লিক করতে হয়**।
- Social engineering আক্রমণে **প্রযুক্তির বদলে মানুষ** লক্ষ্য।

---

# Section 3: Network Attacks

## 3.1 Active vs Passive Attack

| বিষয়        | **Passive Attack**                                                         | **Active Attack**                                             |
| ------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------- |
| ক্রিয়া      | শুধু **পর্যবেক্ষণ/আড়ি পাতা**, তথ্য বদলায় না                              | তথ্য/সিস্টেম **পরিবর্তন বা ব্যাহত** করে                       |
| প্রধান হুমকি | **Confidentiality**                                                        | **Integrity, Availability, Authenticity**                     |
| শনাক্তকরণ    | **কঠিন**                                                                   | তুলনামূলক সহজ                                                 |
| কৌশল         | **Prevention** (encryption)                                                | **Detection ও Recovery**                                      |
| উদাহরণ       | Sniffing, Eavesdropping, **Traffic analysis**, Release of message contents | **Masquerade, Replay, Modification, DoS**, MITM (সক্রিয় অংশ) |

## 3.2 DoS বনাম DDoS

| বিষয়    | **DoS**          | **DDoS**                 |
| -------- | ---------------- | ------------------------ |
| উৎস      | **একটি** system  | **অনেক** system (botnet) |
| প্রতিরোধ | IP block সহজ     | কঠিন (বিতরিত উৎস)        |
| লক্ষ্য   | **Availability** | **Availability**         |

### DDoS-এর শ্রেণি

| ধরন                             | লক্ষ্য                              | উদাহরণ                                           |
| ------------------------------- | ----------------------------------- | ------------------------------------------------ |
| **Volumetric**                  | Bandwidth শেষ করা                   | UDP flood, ICMP flood, **DNS/NTP amplification** |
| **Protocol (State-exhaustion)** | Server/firewall-এর connection table | **SYN flood**, Ping of Death, Smurf              |
| **Application layer (L7)**      | Web application resource            | HTTP flood, **Slowloris**                        |

### বিখ্যাত DoS Attack

| Attack                    | কীভাবে কাজ করে                                                                                                               |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **SYN Flood**             | বহু **SYN** পাঠায়, কিন্তু handshake-এর শেষ **ACK দেয় না** → server-এ **half-open connection** জমে ও backlog queue ভরে যায় |
| **Smurf**                 | **Spoofed source IP (victim-এর)** দিয়ে **broadcast address**-এ **ICMP Echo Request** পাঠায়; সব host victim-কে reply পাঠায় |
| **Fraggle**               | Smurf-এর **UDP** সংস্করণ                                                                                                     |
| **Ping of Death**         | **65,535 bytes-এর বেশি** oversized IP packet (fragment করে) → reassemble-এ buffer overflow/crash                             |
| **Teardrop**              | **Overlapping fragment offset** দিয়ে reassembly-তে crash                                                                    |
| **LAND**                  | **Source IP = Destination IP** (এবং port একই) packet                                                                         |
| **Slowloris**             | **অসম্পূর্ণ HTTP header** ধীরে ধীরে পাঠিয়ে connection খুলে রাখা                                                             |
| **DNS/NTP Amplification** | ছোট request → **বড় response** victim-এর কাছে (reflection + amplification)                                                   |

```
SYN Flood — স্বাভাবিক TCP 3-way handshake বনাম আক্রমণ

স্বাভাবিক:   Client ──SYN──▶ Server
             Client ◀─SYN+ACK─ Server
             Client ──ACK──▶ Server      ✔ Connection established

আক্রমণ:      Attacker ──SYN──▶ Server
             Attacker ◀─SYN+ACK─ Server   (Server অপেক্ষা করে)
             Attacker ✘ (ACK পাঠায় না)   → Half-open জমে → Server দখলে
```

**SYN Flood প্রতিরোধ:** **SYN cookies**, backlog বাড়ানো, timeout কমানো, rate limiting।

### ⚠️ Exam Traps — DoS

- **SYN flood** bandwidth নয়, **connection table/resource** শেষ করে।
- **Smurf = ICMP + Broadcast + Spoofed IP**; **Fraggle = UDP**।
- **Ping of Death = oversized packet**; **Teardrop = overlapping fragments** (দুটি মেলাবে না)।
- **DoS-এ single source; DDoS-এ multiple sources।**

---

## 3.3 Man-in-the-Middle (MITM)

> আক্রমণকারী দুই পক্ষের যোগাযোগের মাঝখানে বসে তথ্য **পড়ে/বদলায়** — উভয় পক্ষ ভাবে তারা সরাসরি কথা বলছে।

```
Client ◀──────▶ [ Attacker ] ◀──────▶ Server
        (মনে করে সরাসরি)     (মাঝখানে পড়ে/বদলায়)
```

**কৌশল:** ARP poisoning, DNS spoofing, Rogue/Evil-twin Wi-Fi, **SSL stripping** (HTTPS-কে HTTP-তে নামানো), Session hijacking।
**প্রতিরোধ:** **HTTPS/TLS + valid certificate**, **HSTS**, VPN, Certificate pinning, Mutual authentication, Dynamic ARP Inspection।

## 3.4 Spoofing

| ধরন                              | কী জাল করা হয় | প্রতিরোধ                                   |
| -------------------------------- | -------------- | ------------------------------------------ |
| **IP spoofing**                  | Source IP      | Ingress/Egress filtering (RFC 2827/BCP 38) |
| **MAC spoofing**                 | MAC address    | Port security                              |
| **ARP spoofing**                 | ARP reply      | Dynamic ARP Inspection (DAI), static ARP   |
| **DNS spoofing/cache poisoning** | DNS response   | **DNSSEC**                                 |
| **Email spoofing**               | From address   | **SPF, DKIM, DMARC**                       |
| **Caller ID spoofing**           | ফোন নম্বর      | —                                          |
| **Website spoofing**             | ভুয়া সাইট     | Certificate যাচাই                          |

## 3.5 Sniffing

> **Sniffing:** নেটওয়ার্কে চলমান packet ধরে বিশ্লেষণ। **Passive** হতে পারে। Tool: **Wireshark, tcpdump**। NIC-কে **promiscuous mode**-এ রাখতে হয়।

- **Hub** পরিবেশে সব packet সবাই দেখে → sniffing সহজ।
- **Switch** পরিবেশে সাধারণত সম্ভব নয়, তাই attacker **MAC flooding (CAM table overflow)** বা **ARP poisoning** ব্যবহার করে।
- **প্রতিরোধ:** **Encryption (HTTPS, SSH, VPN)**, switch ব্যবহার, port security।

## 3.6 ARP Poisoning (ARP Spoofing)

> **ARP (Address Resolution Protocol)** IP address থেকে MAC address বের করে। ARP-এ **authentication নেই**, তাই জাল (gratuitous) ARP reply পাঠিয়ে victim-এর ARP cache বিষাক্ত করা যায়।

```
স্বাভাবিক:   PC ──"192.168.1.1-এর MAC কী?"──▶ Network
             PC ◀──Gateway-র আসল MAC──────── Gateway

আক্রমণ:      Attacker: "192.168.1.1-এর MAC হলো আমার (AA:AA..)" (জাল ARP reply)
             → PC-র ট্রাফিক Attacker-এর কাছে যায় → MITM / DoS
```

**প্রতিরোধ:** **Dynamic ARP Inspection (DAI)**, static ARP entry, port security, VLAN segmentation, encrypted protocol।

> ⚠️ ARP কোন layer-এ? সাধারণত **Layer 2 ও Layer 3-এর মাঝামাঝি** বলা হয় (কিছু বইয়ে Data Link, কিছুতে Network layer)। MCQ-তে সরাসরি এলে প্রশ্নের প্রেক্ষাপট/বইয়ের উত্তর দেখো।

## 3.7 Port Scanning

> **Port scanning:** লক্ষ্য host-এর কোন port খোলা/কোন service চলছে তা খুঁজে বের করা (**Reconnaissance** ধাপ)। জনপ্রিয় tool: **Nmap**।

| Scan ধরন                           | কীভাবে কাজ করে                                                        |
| ---------------------------------- | --------------------------------------------------------------------- |
| **TCP Connect scan**               | পূর্ণ 3-way handshake সম্পন্ন করে (log-এ ধরা পড়ে)                    |
| **SYN scan (Half-open / Stealth)** | SYN পাঠায়; SYN+ACK এলে RST পাঠিয়ে বন্ধ করে (handshake শেষ করে না)   |
| **FIN / NULL / Xmas scan**         | অস্বাভাবিক flag দিয়ে firewall এড়ানোর চেষ্টা; **Xmas = FIN+PSH+URG** |
| **UDP scan**                       | UDP port খোঁজে (ধীর)                                                  |
| **Ping sweep**                     | কোন host চালু আছে তা দেখা                                             |

- Port: **Open / Closed / Filtered**।
- **Banner grabbing / OS fingerprinting:** service/OS-এর তথ্য জানা।
- **প্রতিরোধ:** Firewall, IDS/IPS, অপ্রয়োজনীয় port বন্ধ।

## 3.8 Password আক্রমণ

| আক্রমণ                  | বর্ণনা                                                                 | প্রতিরোধ                                            |
| ----------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| **Brute force**         | সম্ভাব্য সব সমন্বয় চেষ্টা                                             | Account lockout, rate limiting, দীর্ঘ password, MFA |
| **Dictionary**          | সাধারণ শব্দের তালিকা দিয়ে চেষ্টা                                      | জটিল/random password                                |
| **Hybrid**              | Dictionary + পরিবর্তন (যেমন password → P@ssw0rd1)                      | জটিলতা                                              |
| **Rainbow table**       | **আগে থেকে গণনা করা hash→password table**                              | **Salt** ব্যবহার, শক্ত hash                         |
| **Credential stuffing** | অন্য সাইটে ফাঁস হওয়া user/password পুনঃব্যবহার                        | MFA, প্রতি সাইটে ভিন্ন password                     |
| **Password spraying**   | **অল্প সংখ্যক সাধারণ password** অনেক account-এ চেষ্টা (lockout এড়াতে) | MFA, monitoring                                     |
| **Keylogging**          | টাইপ রেকর্ড                                                            | Antimalware, virtual keyboard                       |
| **Pass-the-Hash**       | Hash চুরি করে সরাসরি authenticate                                      | Credential Guard, ভালো privilege ব্যবস্থাপনা        |

## 3.9 অন্যান্য গুরুত্বপূর্ণ আক্রমণ

| আক্রমণ                | ব্যাখ্যা                                         | প্রতিরোধ                                             |
| --------------------- | ------------------------------------------------ | ---------------------------------------------------- |
| **Replay**            | বৈধ message ধরে পরে আবার পাঠানো                  | **Nonce, Timestamp, Sequence number**, session token |
| **Session Hijacking** | বৈধ session ID চুরি করে ব্যবহারকারী সেজে যাওয়া  | HTTPS, secure/HttpOnly cookie, session timeout       |
| **Session Fixation**  | আক্রমণকারী আগেই session ID ঠিক করে দেয়          | Login-এর পর নতুন session ID                          |
| **DNS Poisoning**     | DNS cache-এ ভুল তথ্য                             | DNSSEC                                               |
| **MAC Flooding**      | Switch-এর CAM table ভরিয়ে hub-এর মতো আচরণ করানো | Port security                                        |
| **VLAN Hopping**      | এক VLAN থেকে অন্য VLAN-এ প্রবেশ                  | Trunk port কনফিগার, native VLAN বদল                  |
| **Birthday attack**   | Hash **collision** খোঁজা (birthday paradox)      | শক্ত/দীর্ঘ hash (SHA-256+)                           |
| **Wardriving**        | গাড়ি/হেঁটে খোলা Wi-Fi খোঁজা                     | WPA2/WPA3                                            |

### ⚠️ Exam Traps — Network Attacks

- **Sniffing = Passive**; **Replay/MITM modification/DoS = Active**।
- **Rainbow table-কে হারায় Salt**; Brute force-কে হারায় **lockout + MFA**।
- **Password spraying ≠ Brute force:** Spraying-এ **একটি password, অনেক user**; Brute force-এ **একটি user, অনেক password**।
- **Port scanning নিজে ক্ষতি করে না** — এটি তথ্য সংগ্রহ (reconnaissance)।
- **Reflection/Amplification** আক্রমণে source IP **spoofed** থাকে।

---

# Section 4: Cryptography Basics

## 4.1 মূল পরিভাষা

| Term              | অর্থ                                           |
| ----------------- | ---------------------------------------------- |
| **Cryptography**  | তথ্য গোপন করার বিজ্ঞান/কৌশল                    |
| **Cryptanalysis** | Key ছাড়া cipher ভাঙার বিজ্ঞান                 |
| **Cryptology**    | Cryptography + Cryptanalysis                   |
| **Plaintext**     | মূল, পাঠযোগ্য বার্তা                           |
| **Ciphertext**    | Encrypt করার পর অপাঠযোগ্য বার্তা               |
| **Encryption**    | Plaintext → Ciphertext                         |
| **Decryption**    | Ciphertext → Plaintext                         |
| **Key**           | Encryption/Decryption-এ ব্যবহৃত গোপন মান       |
| **Cipher**        | Encryption/Decryption-এর algorithm             |
| **Key space**     | সম্ভাব্য সব key-এর সংখ্যা (n-bit key → **2ⁿ**) |

```
Plaintext ──[Encryption Algorithm + Key]──▶ Ciphertext ──[Decryption Algorithm + Key]──▶ Plaintext
```

> **Cipher বনাম Code:** Cipher **অক্ষর/বিট স্তরে** কাজ করে; Code **পুরো শব্দ/বাক্যকে** প্রতীক দিয়ে বদলায়।

### Cryptography-র লক্ষ্য

Confidentiality · Integrity · Authentication · Non-repudiation।

### Cryptanalytic Attack-এর ধরন

| Attack                 | আক্রমণকারী কী জানে                                    |
| ---------------------- | ----------------------------------------------------- |
| **Ciphertext-only**    | শুধু ciphertext                                       |
| **Known-plaintext**    | কিছু plaintext–ciphertext জোড়া                       |
| **Chosen-plaintext**   | নিজের পছন্দের plaintext encrypt করাতে পারে            |
| **Chosen-ciphertext**  | নিজের পছন্দের ciphertext decrypt করাতে পারে           |
| **Brute force**        | সব key চেষ্টা (গড়ে **2ⁿ⁻¹** চেষ্টা)                  |
| **Frequency analysis** | অক্ষরের ব্যবহার-হার বিশ্লেষণ (Classical cipher ভাঙতে) |

> **Encoding ≠ Encryption:** Base64/ASCII/URL encoding-এ **কোনো গোপন key নেই** — এগুলো নিরাপত্তা দেয় না।

## 4.2 দুটি মূল নীতি

### Kerckhoffs' Principle (1883)

> **একটি cryptosystem-এর নিরাপত্তা শুধু key-এর গোপনীয়তার ওপর নির্ভর করবে, algorithm জানা থাকলেও সিস্টেম নিরাপদ থাকতে হবে।** (Shannon-এর ভাষায়: _"The enemy knows the system."_) → **Security by obscurity-র বিরোধী।**

### Shannon-এর Confusion ও Diffusion

| ধারণা         | অর্থ                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------ |
| **Confusion** | Key ও ciphertext-এর সম্পর্ক জটিল করা (**Substitution** দিয়ে)                                    |
| **Diffusion** | Plaintext-এর প্রভাব ciphertext-এর অনেক অংশে ছড়িয়ে দেওয়া (**Permutation/Transposition** দিয়ে) |

> **Avalanche effect:** ইনপুটের **১ বিট** বদলালে আউটপুটের **অনেক বিট** বদলে যাওয়া (ভালো cipher/hash-এর বৈশিষ্ট্য)।

## 4.3 Classical Cipher-এর শ্রেণিবিভাগ

```
Classical Ciphers
├── Substitution (অক্ষর বদলে অন্য অক্ষর)
│   ├── Monoalphabetic ── Caesar, Atbash, ROT13, Affine
│   ├── Polyalphabetic ── Vigenère, Beaufort, One-Time Pad, Enigma
│   └── Polygraphic    ── Playfair (digraph), Hill (matrix)
└── Transposition (অক্ষরের **অবস্থান** বদলায়, অক্ষর একই)
    └── Rail Fence, Columnar, Route
```

| তুলনা               | Substitution                                    | Transposition                    |
| ------------------- | ----------------------------------------------- | -------------------------------- |
| কী বদলায়           | **অক্ষর**                                       | **অক্ষরের অবস্থান**              |
| Frequency           | বদলে যায় (monoalphabetic-এ সংরক্ষিত প্যাটার্ন) | **অক্ষরের frequency অপরিবর্তিত** |
| Diffusion/Confusion | **Confusion**                                   | **Diffusion**                    |

### (ক) Caesar Cipher (Shift cipher)

```
Encryption:  C = (P + k) mod 26
Decryption:  P = (C − k) mod 26
```

- জুলিয়াস সিজার সাধারণত **k = 3** ব্যবহার করতেন।
- **Key space = 25** (বা 26 ধরলে identity সহ) → brute force-এ সহজেই ভাঙে।
- **ROT13** = Caesar-এর k = 13 (দুবার প্রয়োগে মূল text ফেরত আসে)।

**উদাহরণ ১:** `HELLO`, k = 3

- H(7)+3=10→**K**, E(4)+3=7→**H**, L(11)+3=14→**O**, L→**O**, O(14)+3=17→**R**
- **Ciphertext = KHOOR**

**উদাহরণ ২ (Decryption):** `WKLV`, k = 3

- W(22)−3=19→**T**, K(10)−3=7→**H**, L(11)−3=8→**I**, V(21)−3=18→**S**
- **Plaintext = THIS**

> অক্ষর-সংখ্যা: A=0, B=1, …, Z=25।

### (খ) Atbash ও Affine

- **Atbash:** বর্ণমালা উল্টে বসানো (A↔Z, B↔Y)।
- **Affine:** `C = (a·P + b) mod 26`, যেখানে **a অবশ্যই 26-এর সাথে coprime** → a-এর সম্ভাব্য মান **12টি** {1,3,5,7,9,11,15,17,19,21,23,25}; মোট key = 12 × 26 = **312**।

### (গ) Monoalphabetic Substitution (সাধারণ)

- যেকোনো বর্ণমালা-বিন্যাস key হতে পারে → key space = **26! ≈ 4 × 10²⁶**।
- তবু **frequency analysis**-এ সহজে ভাঙে (ইংরেজিতে সবচেয়ে বেশি আসে **E**)।

### (ঘ) Vigenère Cipher (Polyalphabetic)

> Keyword বারবার লিখে প্রতিটি অক্ষরের জন্য আলাদা Caesar shift প্রয়োগ।

```
C = (P + K) mod 26      P = (C − K) mod 26
```

**উদাহরণ:** Plaintext = `ATTACK`, Key = `LEMON` (পুনরাবৃত্তি: L E M O N L)

| P            | A     | T     | T     | A     | C     | K     |
| ------------ | ----- | ----- | ----- | ----- | ----- | ----- |
| K            | L     | E     | M     | O     | N     | L     |
| P (সংখ্যা)   | 0     | 19    | 19    | 0     | 2     | 10    |
| K (সংখ্যা)   | 11    | 4     | 12    | 14    | 13    | 11    |
| যোগফল mod 26 | 11    | 23    | 31→5  | 14    | 15    | 21    |
| **C**        | **L** | **X** | **F** | **O** | **P** | **V** |

**Ciphertext = LXFOPV**

- Frequency analysis-কে কঠিন করে, কিন্তু **Kasiski examination** ও **Index of Coincidence** দিয়ে ভাঙা যায় (key দৈর্ঘ্য অনুমান করে)।
- Key যত লম্বা, তত নিরাপদ; key = message দৈর্ঘ্য ও random হলে → OTP।

### (ঙ) Playfair Cipher (Digraph substitution)

- **5×5 matrix** (keyword দিয়ে শুরু, **I/J একসাথে**), plaintext **দুই-অক্ষরের জোড়ায়** (digraph) ভাগ করা হয়; একই অক্ষরের জোড়ায় মাঝে **X** বসে।
- আবিষ্কারক: **Charles Wheatstone** (প্রচার: Lord Playfair)।

| অবস্থা            | নিয়ম (Encryption)                           |
| ----------------- | -------------------------------------------- |
| একই **সারি**      | প্রতিটি অক্ষর **ডানে** সরে                   |
| একই **কলাম**      | প্রতিটি অক্ষর **নিচে** সরে                   |
| ভিন্ন সারি ও কলাম | **আয়তক্ষেত্রের** বিপরীত কোণ (নিজের সারিতেই) |

**Key = MONARCHY** matrix:

```
M O N A R
C H Y B D
E F G I/J K
L P Q S T
U V W X Z
```

**উদাহরণ:** `ME` → M ও E একই **কলামে** (কলাম ১) → নিচে: M→**C**, E→**L** → **CL**।

### (চ) Hill Cipher

- **Polygraphic**; matrix গুণ ব্যবহার করে (`C = K·P mod 26`); key matrix অবশ্যই **mod 26-এ invertible**।
- Known-plaintext আক্রমণে দুর্বল (linear)।

### (ছ) Rail Fence Cipher (Transposition)

**উদাহরণ:** `WEAREDISCOVERED`, **2 rails** (জিগজ্যাগ)

- Rail 1 (বেজোড় অবস্থান): W, A, E, I, C, V, R, D → `WAEICVRD`
- Rail 2 (জোড় অবস্থান): E, R, D, S, O, E, E → `ERDSOEE`
- **Ciphertext = WAEICVRDERDSOEE**

### (জ) One-Time Pad (OTP / Vernam cipher)

> একমাত্র cipher যা প্রমাণিতভাবে **Perfect Secrecy** দেয় (Shannon)।

**শর্ত (সবকটি অবশ্যই):**

1. Key **সত্যিকারের random**।
2. Key-এর দৈর্ঘ্য **message-এর সমান বা বড়**।
3. Key **শুধু একবারই** ব্যবহার (reuse করলে → ভাঙা সম্ভব)।
4. Key সম্পূর্ণ গোপন।

**উদাহরণ:** `HELLO` + Key `XMCKL`

- H(7)+X(23)=30 mod 26=4→**E**
- E(4)+M(12)=16→**Q**
- L(11)+C(2)=13→**N**
- L(11)+K(10)=21→**V**
- O(14)+L(11)=25→**Z**
- **Ciphertext = EQNVZ**

> **দুর্বলতা:** Key বিতরণ ও ব্যবস্থাপনা অবাস্তব। বাইনারি OTP-তে **XOR** ব্যবহৃত হয়।

### Cipher-এর Key Space তুলনা

| Cipher                   | Key space / বৈশিষ্ট্য                               |
| ------------------------ | --------------------------------------------------- |
| Caesar                   | **25**                                              |
| Affine                   | **312**                                             |
| Monoalphabetic (general) | **26!**                                             |
| Vigenère                 | Key দৈর্ঘ্যের ওপর নির্ভর                            |
| OTP                      | সবচেয়ে নিরাপদ (perfect secrecy), কিন্তু অব্যবহারিক |

## 4.4 Steganography বনাম Cryptography

| বিষয়          | **Cryptography**                                 | **Steganography**                                   |
| -------------- | ------------------------------------------------ | --------------------------------------------------- |
| কী লুকায়      | বার্তার **অর্থ**                                 | বার্তার **অস্তিত্ব**                                |
| ফলাফল          | অপাঠযোগ্য ciphertext (সবাই জানে গোপন বার্তা আছে) | স্বাভাবিক দেখতে carrier (image/audio/video)         |
| উদাহরণ         | AES, RSA                                         | **LSB (Least Significant Bit)** image-এ তথ্য লুকানো |
| একসাথে ব্যবহার | সম্ভব (আগে encrypt, পরে hide)                    |                                                     |

> **Watermarking** = কপিরাইট প্রমাণে লুকানো চিহ্ন; **Steganography** = গোপন যোগাযোগ।

### ⚠️ Exam Traps — Cryptography Basics

- **Playfair = Substitution (digraph)** — Transposition নয়।
- **Rail Fence = Transposition**; **Vigenère = Polyalphabetic substitution**।
- **Caesar = Monoalphabetic**; frequency analysis-এ ভাঙে।
- **OTP** তখনই unbreakable যখন key **random + সমান দৈর্ঘ্য + একবারই ব্যবহার**।
- **Encoding (Base64) গোপনীয়তা দেয় না।**
- **Steganography ≠ Encryption।**
- **Kerckhoffs:** algorithm গোপন রাখা নয়, **key গোপন রাখা**।

---

# Part 1 Important MCQs

> **মোট ২০টি** | Difficulty: Easy 6 · Medium 8 · Tricky 6 | উত্তর বিতরণ: ক=5, খ=5, গ=5, ঘ=5

### প্রশ্ন ১ _(Easy · Section 1)_

CIA triad-এর "A" দ্বারা কী বোঝায়?

- ক) Availability
- খ) Authentication
- গ) Authorization
- ঘ) Accountability

**✅ উত্তর: ক) Availability**
**ব্যাখ্যা:** CIA = Confidentiality, Integrity, **Availability**।
**ভুল option:** খ/গ ‍AAA-এর অংশ, CIA-র নয়; ঘ) Accountability আলাদা নিরাপত্তা-ধারণা।

---

### প্রশ্ন ২ _(Easy · Section 1)_

User সফলভাবে login করার পর সে কোন কোন resource ব্যবহার করতে পারবে তা নির্ধারণ করা হয় কোন ধাপে?

- ক) Identification
- খ) Accounting
- গ) Authorization
- ঘ) Authentication

**✅ উত্তর: গ) Authorization**
**ব্যাখ্যা:** Authorization = "তুমি কী করতে পারবে" (permission নির্ধারণ)।
**ভুল option:** ক) শুধু পরিচয় দাবি; খ) কাজের রেকর্ড রাখা; ঘ) পরিচয় যাচাই।

---

### প্রশ্ন ৩ _(Medium · Section 1)_

Information security-তে **Risk**-এর সবচেয়ে সঠিক সংজ্ঞা কোনটি?

- ক) System-এর যেকোনো দুর্বলতা
- খ) Threat কোনো vulnerability কাজে লাগিয়ে asset-এর ক্ষতি করার সম্ভাবনা ও তার প্রভাব
- গ) Attack-এর পর সিস্টেম পুনরুদ্ধার করার প্রক্রিয়া
- ঘ) ক্ষতিকর software-এর অস্তিত্ব

**✅ উত্তর: খ)**
**ব্যাখ্যা:** Risk = Likelihood × Impact (Threat × Vulnerability × Asset)।
**ভুল option:** ক) এটি Vulnerability; গ) Recovery; ঘ) Malware/Threat-এর বর্ণনা।

---

### প্রশ্ন ৪ _(Medium · Section 1 · Calculation)_

একটি server-এর মূল্য ৫,০০,০০০ টাকা; একটি incident-এ ২০% ক্ষতি হয় এবং এটি বছরে ০.৫ বার ঘটে। **ALE** কত?

- ক) ১,০০,০০০ টাকা
- খ) ২,৫০,০০০ টাকা
- গ) ২৫,০০০ টাকা
- ঘ) ৫০,০০০ টাকা

**✅ উত্তর: ঘ) ৫০,০০০ টাকা**
**ব্যাখ্যা:** SLE = 5,00,000 × 0.20 = 1,00,000; ALE = SLE × ARO = 1,00,000 × 0.5 = **50,000**।
**ভুল option:** ক) এটি SLE (ARO গুণ করা হয়নি); খ) ও গ) ভুল গুণফল।

---

### প্রশ্ন ৫ _(Easy · Section 2)_

কোন malware **host file ছাড়াই** network-এর মাধ্যমে নিজে নিজে ছড়িয়ে পড়ে?

- ক) Virus
- খ) Worm
- গ) Trojan
- ঘ) Spyware

**✅ উত্তর: খ) Worm**
**ব্যাখ্যা:** Worm standalone ও self-replicating।
**ভুল option:** ক) Virus-এর host file লাগে; গ) Trojan replicate করে না; ঘ) Spyware তথ্য চুরি করে, ছড়ানো তার মূল বৈশিষ্ট্য নয়।

---

### প্রশ্ন ৬ _(Easy · Section 2)_

**SMS**-এর মাধ্যমে প্রতারণামূলক লিংক পাঠিয়ে তথ্য হাতানোকে কী বলে?

- ক) Smishing
- খ) Vishing
- গ) Pharming
- ঘ) Whaling

**✅ উত্তর: ক) Smishing**
**ব্যাখ্যা:** Smishing = SMS + Phishing।
**ভুল option:** খ) ফোন কল (voice); গ) DNS ভিত্তিক redirect; ঘ) শীর্ষ কর্মকর্তাকে লক্ষ্য।

---

### প্রশ্ন ৭ _(Tricky · Section 2)_

নিচের কোন বিবৃতিটি **সঠিক**?

- ক) Trojan নিজে replicate করে worm-এর মতো ছড়ায়
- খ) Ransomware-এর মূল কাজ গোপনে তথ্য পাঠানো
- গ) Logic bomb সবসময় network দিয়ে স্বয়ংক্রিয়ভাবে ছড়ায়
- ঘ) Rootkit নিজের ও অন্য malware-এর উপস্থিতি লুকিয়ে privileged access ধরে রাখে

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Rootkit-এর মূল কাজ লুকানো ও privilege বজায় রাখা।
**ভুল option:** ক) Trojan replicate করে না; খ) এটি Spyware-এর কাজ, Ransomware ফাইল লক করে মুক্তিপণ চায়; গ) Logic bomb শর্ত পূরণে সক্রিয় হয়, ছড়ানো তার বৈশিষ্ট্য নয়।

---

### প্রশ্ন ৮ _(Tricky · Section 2)_

2017 সালে বিশ্বজুড়ে ছড়ানো **WannaCry** ransomware কোন vulnerability কাজে লাগিয়ে worm-এর মতো ছড়িয়েছিল?

- ক) Heartbleed
- খ) Shellshock
- গ) EternalBlue (Windows SMB)
- ঘ) Log4Shell

**✅ উত্তর: গ) EternalBlue (Windows SMB)**
**ব্যাখ্যা:** WannaCry Windows-এর SMB vulnerability (EternalBlue) ব্যবহার করেছিল।
**ভুল option:** ক) Heartbleed = OpenSSL-এর bug; খ) Shellshock = Bash-এর bug; ঘ) Log4Shell = Log4j (2021)।

---

### প্রশ্ন ৯ _(Medium · Section 3)_

**SYN flood** আক্রমণে আক্রমণকারী কী করে?

- ক) অতিরিক্ত বড় ICMP packet পাঠায়
- খ) Broadcast address-এ spoofed ICMP echo পাঠায়
- গ) SYN পাঠায় কিন্তু handshake-এর শেষ ACK দেয় না, ফলে server-এর half-open connection জমে যায়
- ঘ) জাল ARP reply পাঠায়

**✅ উত্তর: গ)**
**ব্যাখ্যা:** Half-open connection-এ server-এর backlog queue ভরে বৈধ client-কে সেবা দিতে পারে না।
**ভুল option:** ক) Ping of Death; খ) Smurf; ঘ) ARP poisoning।

---

### প্রশ্ন ১০ _(Easy · Section 3)_

**ARP poisoning** সাধারণত কোন আক্রমণ সম্ভব করে?

- ক) Buffer overflow
- খ) Man-in-the-Middle
- গ) SQL injection
- ঘ) Ransomware

**✅ উত্তর: খ) Man-in-the-Middle**
**ব্যাখ্যা:** জাল ARP reply-তে ট্রাফিক আক্রমণকারীর মাধ্যমে ঘুরে যায়।
**ভুল option:** ক), গ) application-স্তরের দুর্বলতা; ঘ) malware প্রকার।

---

### প্রশ্ন ১১ _(Medium · Section 3)_

নিচের কোনটি **Passive attack**?

- ক) Packet sniffing (eavesdropping)
- খ) Replay attack
- গ) Masquerade
- ঘ) DoS

**✅ উত্তর: ক) Packet sniffing**
**ব্যাখ্যা:** Passive attack শুধু পর্যবেক্ষণ করে, তথ্য বদলায় না।
**ভুল option:** খ), গ), ঘ) সবই Active attack।

---

### প্রশ্ন ১২ _(Tricky · Section 3)_

**Ping of Death** আক্রমণের বৈশিষ্ট্য কোনটি?

- ক) 64-byte-এর ছোট ICMP packet-এর বন্যা
- খ) Victim-এর IP spoof করে broadcast-এ ICMP পাঠানো
- গ) Overlapping fragment offset-যুক্ত packet পাঠানো
- ঘ) 65,535 bytes-এর বেশি oversized IP packet (fragment হয়ে) পাঠানো, যা reassemble-এ crash ঘটায়

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Oversized ping packet reassembly-তে buffer overflow ঘটাতে পারে।
**ভুল option:** ক) স্বাভাবিক ping flood; খ) Smurf; গ) Teardrop।

---

### প্রশ্ন ১৩ _(Medium · Section 3)_

**Rainbow table** আক্রমণ প্রতিরোধে সবচেয়ে কার্যকর পদ্ধতি কোনটি?

- ক) Username দীর্ঘ করা
- খ) Port block করা
- গ) CAPTCHA ব্যবহার
- ঘ) প্রতিটি password-এ আলাদা **salt** যোগ করে hashing

**✅ উত্তর: ঘ) Salt সহ hashing**
**ব্যাখ্যা:** Salt থাকলে আগে থেকে গণনা করা hash table অকার্যকর হয়।
**ভুল option:** ক) ও খ) hash cracking-এর সাথে অপ্রাসঙ্গিক; গ) CAPTCHA online automation ঠেকায়, offline hash cracking নয়।

---

### প্রশ্ন ১৪ _(Easy · Section 4)_

Caesar cipher-এ shift = 3 হলে plaintext `CAT`-এর ciphertext কী?

- ক) FDW
- খ) FCW
- গ) EDW
- ঘ) DEW

**✅ উত্তর: ক) FDW**
**ব্যাখ্যা:** C(2)+3=5→F; A(0)+3=3→D; T(19)+3=22→W।
**ভুল option:** খ), গ), ঘ) অক্ষরের shift ভুল।

---

### প্রশ্ন ১৫ _(Tricky · Section 4)_

নিচের কোনটি **Transposition cipher**?

- ক) Caesar
- খ) Vigenère
- গ) Rail Fence
- ঘ) Playfair

**✅ উত্তর: গ) Rail Fence**
**ব্যাখ্যা:** Rail Fence অক্ষরের **অবস্থান** বদলায়, অক্ষর বদলায় না।
**ভুল option:** ক) Monoalphabetic substitution; খ) Polyalphabetic substitution; ঘ) Playfair digraph **substitution** (প্রায়ই ভুল হয়)।

---

### প্রশ্ন ১৬ _(Medium · Section 4)_

One-Time Pad-এ **perfect secrecy** পেতে কোন শর্ত অবশ্যই মানতে হবে?

- ক) Key ছোট ও পুনরাবৃত্তিমূলক হতে হবে
- খ) Key সত্যিকারের random, message-এর সমান দৈর্ঘ্যের এবং শুধু একবার ব্যবহৃত
- গ) Key public থাকতে হবে
- ঘ) Key সবসময় 56-bit হতে হবে

**✅ উত্তর: খ)**
**ব্যাখ্যা:** তিনটি শর্ত: random + সমান দৈর্ঘ্য + একবার ব্যবহার।
**ভুল option:** ক) পুনরাবৃত্তি হলে ভাঙা যায়; গ) key গোপন রাখতে হয়; ঘ) 56-bit হলো DES-এর key size, OTP-র সাথে সম্পর্ক নেই।

---

### প্রশ্ন ১৭ _(Tricky · Section 4 · Calculation)_

Vigenère cipher-এ plaintext `ATTACK` এবং key `LEMON` হলে ciphertext কী?

- ক) LEMONA
- খ) LXFOPV
- গ) LXFOPW
- ঘ) KXFOPV

**✅ উত্তর: খ) LXFOPV**
**ব্যাখ্যা:** Key পুনরাবৃত্তি L-E-M-O-N-L: A+L=L, T+E=X, T+M=F, A+O=O, C+N=P, K+L=V।
**ভুল option:** ক) key নিজেই লেখা; গ) শেষ অক্ষরে ভুল (K+L=21=V, W নয়); ঘ) প্রথম অক্ষরে ভুল।

---

### প্রশ্ন ১৮ _(Medium · Section 4)_

**Kerckhoffs' principle** অনুযায়ী কোনটি সঠিক?

- ক) Algorithm গোপন রাখলেই system নিরাপদ
- খ) Key সবার জানা থাকা উচিত
- গ) Hash function অবশ্যই reversible হতে হবে
- ঘ) Algorithm জানা থাকলেও system-এর নিরাপত্তা নির্ভর করবে শুধু key-এর গোপনীয়তার ওপর

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Security by obscurity নির্ভরযোগ্য নয়; key গোপন থাকলেই নিরাপত্তা।
**ভুল option:** ক) নীতির বিপরীত; খ) key গোপন রাখতে হয়; গ) Hash one-way।

---

### প্রশ্ন ১৯ _(Medium · Section 4)_

Steganography ও Cryptography-র মূল পার্থক্য কোনটি?

- ক) Steganography বার্তার **অস্তিত্ব** লুকায়, Cryptography বার্তার **অর্থ** লুকায়
- খ) Steganography বার্তার অর্থ লুকায়, Cryptography বার্তার অস্তিত্ব লুকায়
- গ) দুটি সম্পূর্ণ একই
- ঘ) Steganography শুধু key দিয়ে data encrypt করে

**✅ উত্তর: ক)**
**ব্যাখ্যা:** Steganography-তে বার্তা image/audio-র ভেতরে লুকানো থাকে (যেমন LSB)।
**ভুল option:** খ) উল্টো; গ) আলাদা; ঘ) এটি Cryptography-র বর্ণনা।

---

### প্রশ্ন ২০ _(Tricky · Section 3)_

**Smurf attack**-এ victim-কে কীভাবে flood করা হয়?

- ক) TCP SYN packet-এ random port ব্যবহার করে
- খ) অসম্পূর্ণ HTTP header ধীরে ধীরে পাঠিয়ে
- গ) Victim-এর spoofed IP থেকে network-এর broadcast address-এ ICMP Echo Request পাঠায়, ফলে সব host victim-কে reply করে
- ঘ) Open DNS resolver দিয়ে ছোট query-র বিশাল response পাঠিয়ে

**✅ উত্তর: গ)**
**ব্যাখ্যা:** Smurf = ICMP + Broadcast + Spoofed source IP।
**ভুল option:** ক) SYN/port scan জাতীয়; খ) Slowloris; ঘ) DNS amplification (ভিন্ন কৌশল)।

---

## ✅ উত্তরমালা (Quick Key)

| ১   | ২   | ৩   | ৪   | ৫   | ৬   | ৭   | ৮   | ৯   | ১০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ক   | গ   | খ   | ঘ   | খ   | ক   | ঘ   | গ   | গ   | খ   |

| ১১  | ১২  | ১৩  | ১৪  | ১৫  | ১৬  | ১৭  | ১৮  | ১৯  | ২০  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ক   | ঘ   | ঘ   | ক   | গ   | খ   | খ   | ঘ   | ক   | গ   |

---

# Part 1 Quick Revision

## 🧠 এক লাইনের পার্থক্য

| তুলনা                           | সারকথা                                                          |
| ------------------------------- | --------------------------------------------------------------- |
| Virus vs Worm                   | Virus-এর **host লাগে**, Worm **standalone**                     |
| Worm vs Trojan                  | Worm **নিজে ছড়ায়**, Trojan **ছড়ায় না**                      |
| Vishing vs Smishing             | Vishing = **Voice**, Smishing = **SMS**                         |
| Phishing vs Pharming            | Phishing = user-কে **ধোঁকা**, Pharming = **DNS দিয়ে redirect** |
| Spear vs Whaling                | Spear = **নির্দিষ্ট ব্যক্তি**, Whaling = **বড় কর্তা**          |
| DoS vs DDoS                     | একক উৎস vs **বহু উৎস (botnet)**                                 |
| Smurf vs Fraggle                | **ICMP** vs **UDP**                                             |
| Ping of Death vs Teardrop       | **Oversized** packet vs **Overlapping** fragments               |
| Passive vs Active               | **পড়ে** vs **বদলায়/ব্যাহত করে**                               |
| Brute force vs Spraying         | **১ user, অনেক password** vs **১ password, অনেক user**          |
| Substitution vs Transposition   | **অক্ষর বদলায়** vs **অবস্থান বদলায়**                          |
| Cryptography vs Steganography   | **অর্থ লুকায়** vs **অস্তিত্ব লুকায়**                          |
| Policy vs Guideline             | **বাধ্যতামূলক** vs **ঐচ্ছিক**                                   |
| Threat vs Vulnerability vs Risk | **উৎস** vs **দুর্বলতা** vs **সম্ভাবনা × প্রভাব**                |

## 🎯 Memory Tricks

- **CIA → "গোপন, অবিকৃত, সহজলভ্য"** (Confidentiality, Integrity, Availability)।
- **AAA → "আমি কে → প্রমাণ → অনুমতি → হিসাব"**: Identification → Authentication → Authorization → Accounting।
- **Risk নির্ণয়ে SLE → ALE:** `SLE = AV × EF`, `ALE = SLE × ARO` ("**সলে** আগে, **আলে** পরে")।
- **Whaling = তিমি = বড় মাছ (CEO)।**
- **Vishing = V for Voice**; **Smishing = S for SMS।**
- **Worm = ঘুরে বেড়ায় (network)**, **Virus = আশ্রয় খোঁজে (host)**, **Trojan = ছদ্মবেশী (কাঠের ঘোড়া)।**
- **SYN flood = ACK ফাঁকি**; **Smurf = Broadcast + ICMP**।
- **Rail Fence = Reorder (position)**; **Playfair = Pairs (digraph substitution)।**
- **OTP = "3R": Random, Right-length, Once।**

## 🔢 Calculation Cheat-sheet

```
Caesar:   C = (P + k) mod 26   |  P = (C − k) mod 26      (A=0 … Z=25)
Vigenère: C = (P + K) mod 26
Affine:   C = (a·P + b) mod 26   [gcd(a,26)=1 → a এর ১২টি মান; key = 12×26 = 312]
OTP:      C = (P + K) mod 26   (বা binary XOR)
n-bit key space = 2ⁿ ;  Brute force গড় চেষ্টা = 2ⁿ⁻¹
SLE = AV × EF ;   ALE = SLE × ARO
```

## ✔️ Part 1 শেষ করার Checklist

- [ ] CIA ও DAD বলতে পারি
- [ ] Identification / Authentication / Authorization / Accounting আলাদা করতে পারি
- [ ] Virus-Worm-Trojan টেবিল মুখস্থ
- [ ] Phishing-এর ৫টি ভ্যারিয়েন্ট (Spear, Whaling, Vishing, Smishing, Pharming) পার্থক্যসহ জানি
- [ ] SYN flood, Smurf, Ping of Death, Teardrop আলাদা করতে পারি
- [ ] Caesar, Vigenère, OTP ও Rail Fence হাতে calculate করতে পারি
- [ ] Kerckhoffs' principle ও Confusion/Diffusion জানি

---

> 📌 **পরবর্তী:** Part 2 — Section 5 (Modern Cryptography), Section 6 (SSL/TLS, VPN, IPsec, SSH), Section 7 (Authentication & Access Control), Section 8 (Firewall, IDS/IPS, DMZ, WAF, SIEM)।
