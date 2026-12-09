# ch08-Banking Technology - Part 3

# 🌐 Banking Technology — Part 3: Digital Banking, Open Banking ও Regulation

> **তথ্য যাচাইয়ের তারিখ:** 6 December 2026
> **চিহ্ন:** ⚠️ = মতভেদ, ব্যতিক্রম বা পরিবর্তনশীল তথ্য

---

## 12. Digital Banking

> **Digital Banking:** Delivery of banking services through digital channels.

### 12.1 Channel Comparison

| বিষয়    | Internet Banking      | Mobile App Banking | SMS Banking             | USSD Banking          |
| -------- | --------------------- | ------------------ | ----------------------- | --------------------- |
| মাধ্যম   | Web Browser           | Smartphone App     | Text Message            | `*...#` Code          |
| Internet | লাগে                  | লাগে               | লাগে না                 | লাগে না               |
| Session  | আছে                   | আছে                | নেই (Store-and-forward) | **Real-time session** |
| Phone    | যেকোনো Browser device | Smartphone         | Basic phone চলে         | Basic phone চলে       |

### 12.2 Agent Banking

> **Agent Banking:** Limited banking services through contracted agents on behalf of a bank.

- ⚠️ বাংলাদেশে Guideline-এর সাল কোনো সূত্রে **2012**, কোনোটিতে **2013**।
- প্রথম চালু করে **Bank Asia, January 2014**।
- Prudential Guidelines: **2017**।
- সেবা: Account খোলা, Cash deposit/withdrawal, Remittance বিতরণ, Utility bill।
- সাধারণত Agent **নিজে স্বাধীনভাবে Loan অনুমোদন বা Cheque book ইস্যু করে না, Foreign currency ব্যবসাও করে না**।

| বিষয়    | Agent Banking     | MFS Agent        | Sub-branch           |
| -------- | ----------------- | ---------------- | -------------------- |
| Account  | **Bank Account**  | MFS Wallet       | Bank Account         |
| পরিচালনা | চুক্তিবদ্ধ Agent  | চুক্তিবদ্ধ Agent | Bank-এর নিজস্ব কর্মী |
| যাচাই    | সাধারণত Biometric | PIN              | Branch পদ্ধতি        |

### 12.3 Authentication

| Factor                   | উদাহরণ             |
| ------------------------ | ------------------ |
| **Knowledge** (যা জানেন) | Password, PIN      |
| **Possession** (যা আছে)  | Phone, Card, Token |
| **Inherence** (যা আপনি)  | Fingerprint, Face  |

- **2FA/MFA** = **ভিন্ন শ্রেণির** একাধিক Factor। 🔥 Password + Security Question = **2FA নয়**।
- ATM: Card (Possession) + PIN (Knowledge) = 2FA।
- **Authentication** (আপনি কে) → **Authorization** (কী করতে পারবেন) → **Accounting/Audit** (কী করলেন)।
- **Maker–Checker:** একজন Entry দেন, অন্যজন অনুমোদন (Segregation of Duties)।

**Biometric Error:**

| Term        | অর্থ                                |
| ----------- | ----------------------------------- |
| **FAR**     | ভুল ব্যক্তিকে গ্রহণ (বেশি বিপজ্জনক) |
| **FRR**     | সঠিক ব্যক্তিকে প্রত্যাখ্যান         |
| **EER/CER** | যেখানে FAR = FRR; **কম হলে ভালো**   |

---

## 13. e-KYC ও Digital Onboarding

### 13.1 KYC vs e-KYC

| বিষয়  | Paper KYC      | e-KYC                              |
| ------ | -------------- | ---------------------------------- |
| যাচাই  | হাতে, কাগজে    | NID database-এর সাথে Electronic    |
| সময়   | দিন            | মিনিট                              |
| পরিচয় | Signature, ছবি | **Fingerprint অথবা Face matching** |

- নিয়ন্ত্রক: **BFIU**। প্রথম e-KYC Guideline: **BFIU Circular 25, January 2020**।
- দুই ধরন: **Simplified e-KYC** (কম ঝুঁকি, সীমিত লেনদেন) ও **Regular e-KYC**।
- **March 2026**-এ সংশোধিত Guideline প্রকাশিত হয়েছে; Insurance ও Capital Market Intermediary-দের জন্য পৃথক Guideline (BFIU Circular 29) **31 December 2026**-এর মধ্যে বাস্তবায়নযোগ্য।
- ⚠️ Bank/MFS-এর Simplified e-KYC-র বর্তমান Transaction সীমা **নিশ্চিত নই**।

### 13.2 Digital Onboarding Steps

```mermaid
flowchart LR
A[NID capture + OCR] --> B[Customer data]
B --> C[Biometric / Face match]
C --> D[Liveness check]
D --> E[Sanction screening + Risk grading]
E -->|Pass| F[Account opened]
E -->|Fail| G[Manual review / Reject]
```

| প্রযুক্তি                | কাজ                                        |
| ------------------------ | ------------------------------------------ |
| **OCR**                  | NID থেকে লেখা পড়া                         |
| **Face Matching**        | Selfie ও NID ছবি মেলানো (1:1)              |
| **Liveness Detection**   | জীবন্ত মানুষ কিনা (ছবি/Video spoof ঠেকানো) |
| **Verification (1:1)**   | দাবিকৃত পরিচয় সত্য কিনা                   |
| **Identification (1:N)** | অনেকের মধ্যে কে                            |

---

## 14. Open Banking, API Banking ও Sandbox

### 14.1 Definitions

> **Open Banking:** A model where banks share customer data or initiate payments for authorized third parties through APIs, **with customer consent**.

> **API:** Application Programming Interface — a defined way for software systems to communicate.

```text
Customer ──consent──► Third-Party Provider ──API──► Bank
                          ◄── token ── (OAuth 2.0)
```

### 14.2 AISP vs PISP

| বিষয়    | AISP                                 | PISP                                |
| -------- | ------------------------------------ | ----------------------------------- |
| পূর্ণরূপ | Account Information Service Provider | Payment Initiation Service Provider |
| কাজ      | Account তথ্য **পড়া ও একত্র করা**    | গ্রাহকের পক্ষে **Payment শুরু করা** |
| Access   | Read                                 | Payment initiation                  |

- **PSD2** = EU-র **Revised Payment Services Directive**; Open Banking ও **Strong Customer Authentication (SCA)**-কে আইনি ভিত্তি দেয়।

### 14.3 API ধারণা

| বিষয়              | অর্থ                                                             |
| ------------------ | ---------------------------------------------------------------- |
| **REST**           | HTTP-ভিত্তিক Architectural style; GET, POST, PUT, DELETE         |
| **SOAP**           | XML-ভিত্তিক Protocol                                             |
| **OAuth 2.0**      | **Authorization** framework; Password শেয়ার ছাড়াই সীমিত Access |
| **OpenID Connect** | OAuth-এর ওপর **Authentication** layer                            |
| **API Gateway**    | Routing, Rate limit, Security                                    |

| API ধরন     | কার জন্য               |
| ----------- | ---------------------- |
| Private     | প্রতিষ্ঠানের ভেতরে     |
| Partner     | নির্বাচিত Partner      |
| Open/Public | যোগ্য বাইরের Developer |

### 14.4 Open Banking vs BaaS vs Open Finance

| Model            | মূল ধারণা                                                     |
| ---------------- | ------------------------------------------------------------- |
| **Open Banking** | Third party গ্রাহকের Bank data/payment-এ Access পায়          |
| **BaaS**         | Licensed Bank তার Service **অন্য Brand-কে** ব্যবহার করতে দেয় |
| **Open Finance** | Banking ছাড়িয়ে Insurance, Investment ইত্যাদি                |

**বাংলাদেশ:** BB-র Payment Systems Report 2025 Open Banking সক্ষম করাকে চলমান সংস্কার-লক্ষ্য হিসেবে উল্লেখ করেছে। পূর্ণাঙ্গ Open Banking Regulation কার্যকর আছে কিনা: **নিশ্চিত নই**।

### 14.5 Regulatory Sandbox

> **Regulatory Sandbox:** A controlled environment where innovations are tested with real users under limited scope and regulator supervision.

- প্রথম প্রভাবশালী উদাহরণ: **UK FCA (2016)**।
- বৈশিষ্ট্য: সীমিত সময়, সীমিত গ্রাহক, Exit plan, Consumer protection।
- বাংলাদেশে BB-র **RFFO (Regulatory Fintech Facilitation Office)** Fintech উদ্যোগে সহায়তা করে; 2025-এর শেষে Smartphone-on-credit Pilot চালায়।

| Sandbox                                           | Pilot               | Innovation Hub         |
| ------------------------------------------------- | ------------------- | ---------------------- |
| Regulator-নিয়ন্ত্রিত পরীক্ষা, কিছু শিথিলতা সম্ভব | সীমিত পরিসরে চালানো | পরামর্শ ও দিকনির্দেশনা |

⚠️ Security Sandbox (Malware আলাদা করে চালানো) ও Regulatory Sandbox **এক নয়**।

---

## 15. PSP ও PSO Licensing (Bangladesh)

### 15.1 আইনি কাঠামো

| আইন/বিধি                                     | তথ্য                                                                         |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| Bangladesh Bank Order, 1972                  | Section 7A(e): Payment system বিষয়ক ক্ষমতা                                  |
| BPSS Regulations                             | 2009, সংস্কার **2014**                                                       |
| **Payment and Settlement Systems Act, 2024** | Licensing, Supervision, **Settlement Finality**, Consumer protection, শাস্তি |

- **অনুমোদন ছাড়া Payment service বা Payment system পরিচালনা দণ্ডনীয়।**
- তদারকি: Payment Systems Department-গুলো এবং **December 2025**-এ গঠিত **Payment Systems Supervision Department (PSSD)**।

### 15.2 PSP vs PSO 🔥

| বিষয়                                | PSP (Payment Service Provider)     | PSO (Payment System Operator)                                    |
| ------------------------------------ | ---------------------------------- | ---------------------------------------------------------------- |
| মূল কাজ                              | **Customer-facing** সেবা, e-Wallet | **Infrastructure** পরিচালনা                                      |
| উদাহরণ ভূমিকা                        | Wallet, e-Money                    | Payment gateway, Switch, Merchant acquiring, White-label ATM/POS |
| e-Money                              | অনুমতি অনুযায়ী ইস্যু করতে পারে    | সাধারণত নয়                                                      |
| গ্রাহকের অর্থ                        | **Trust cum Settlement Account**   | Settlement ব্যবস্থার নিয়ম অনুযায়ী                              |
| Minimum paid-up capital (BPSSR 2014) | **Tk 20 crore**                    | **Tk 50 lakh** ⚠️                                                |
| সংখ্যা (Report 2025)                 | **9**                              | **12** (1 switching, 2 white-label acquirer, 9 gateway)          |

⚠️ BB পরে Capital পুনর্নির্ধারণ করতে পারে; কিছু সাম্প্রতিক বেসরকারি সূত্রে PSO-র জন্য ভিন্ন (বেশি) অঙ্ক দেখা যায়। বর্তমান অঙ্ক **নিশ্চিত নই**; পরীক্ষায় প্রচলিত BPSSR 2014 অঙ্ক মনে রেখে সর্বশেষ Circular মিলিয়ে নিন। PSP ও PSO-র সংখ্যাও বদলায়।

### 15.3 Payment Gateway vs Aggregator vs Switch

| Component              | কাজ                                                |
| ---------------------- | -------------------------------------------------- |
| **Payment Gateway**    | Online payment data নিরাপদে গ্রহণ ও পাঠানো         |
| **Payment Aggregator** | একটি Master ব্যবস্থার অধীনে বহু Merchant যুক্ত করা |
| **Payment Processor**  | Transaction প্রযুক্তিগতভাবে Process                |
| **Switch**             | বিভিন্ন প্রতিষ্ঠানের মধ্যে Route                   |

---

## 16. Bangladesh Bank ICT Initiatives ও Guidelines

### 16.1 ICT Security Guideline

- Version 1.0: **October 2005**।
- **Version 4.0: April 2023** (Bank ও Financial Institution-এর জন্য)।
- বিষয়: ICT Governance, Risk Management, Infrastructure ও Data Centre, Access Control, BCP/DR, Vendor/Outsourcing, IS Audit ইত্যাদি।

### 16.2 Cybersecurity Framework, Version 1.0 (2026) 🔥 নতুন

| বিষয়                 | তথ্য                                                   |
| --------------------- | ------------------------------------------------------ |
| জারি                  | **29 March 2026**                                      |
| প্রযোজ্য              | Scheduled Bank, Finance Company, **MFS, PSP, PSO**     |
| বাস্তবায়নের শেষ সময় | **31 December 2026**                                   |
| ভিত্তি                | NIST CSF, ISO 27001, BB ICT Security Guideline ইত্যাদি |

⚠️ Function/Pillar সংখ্যা নিয়ে সংবাদসূত্রে ভিন্নতা আছে। একাধিক সূত্রে ছয়টি: **Identify, Protect, Detect, Respond, Recover, Reporting**। অন্যত্র Governance-সহ NIST ধাঁচের বর্ণনা বা "7 pillar" বলা হয়েছে। মূল Circular দেখে নিন।

**তুলনা: NIST CSF 2.0-এর 6 Function:** **Govern, Identify, Protect, Detect, Respond, Recover**।

### 16.3 CIA Triad

| নীতি                | অর্থ                   | Control                    | ভঙ্গের উদাহরণ  |
| ------------------- | ---------------------- | -------------------------- | -------------- |
| **Confidentiality** | শুধু অনুমোদিতরা দেখবে  | Encryption, Access control | Data leak      |
| **Integrity**       | অননুমোদিত পরিবর্তন নয় | Hash, Digital signature    | Balance বদলানো |
| **Availability**    | প্রয়োজনে পাওয়া যাবে  | Redundancy, DR             | DDoS           |

অতিরিক্ত: **Non-repudiation** (অস্বীকার করতে না পারা), Digital Signature দিয়ে।

### 16.4 BCP vs DRP vs Cyber Resilience

| বিষয়                | পরিধি                                                        |
| -------------------- | ------------------------------------------------------------ |
| **BCP**              | দুর্যোগেও **পুরো ব্যবসা** চালু রাখা                          |
| **DRP**              | **IT system ও data** পুনরুদ্ধার (BCP-র অংশ)                  |
| **Cyber Resilience** | আক্রমণ **অনুমান, সহ্য, পুনরুদ্ধার ও মানিয়ে নেওয়ার** ক্ষমতা |
| **Cybersecurity**    | আক্রমণ থেকে সুরক্ষা                                          |
| **BIA**              | কোন কাজ কত জরুরি, বিশ্লেষণ; RPO/RTO ঠিক করার ভিত্তি          |

| DR Site  | প্রস্তুতি           | Recovery | খরচ       |
| -------- | ------------------- | -------- | --------- |
| **Hot**  | সচল ও হালনাগাদ      | দ্রুততম  | সর্বোচ্চ  |
| **Warm** | আংশিক               | মাঝারি   | মাঝারি    |
| **Cold** | শুধু জায়গা/বিদ্যুৎ | ধীরতম    | সর্বনিম্ন |

### 16.5 Incident Response ও অন্যান্য

- ধাপ (SANS): **Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned**
- **SOC** (পর্যবেক্ষণ কেন্দ্র), **SIEM** (Log বিশ্লেষণ), **CIRT/CSIRT** (Incident response দল)।
- জাতীয়: **BGD e-GOV CIRT** (Bangladesh Computer Council-এর অধীনে)।
- **ISO/IEC 27001** = ISMS; **ISO 22301** = Business Continuity।
- Cyber আইনের ক্রম: Digital Security Act 2018 → Cyber Security Act 2023 → Cyber Security Ordinance 2025। ⚠️ কিছু সূত্রে April 2026-এ **Cyber Security Act 2026** পাসের তথ্য আছে; যাচাই করে নিন।

### 16.6 উল্লেখযোগ্য ডিজিটাল উদ্যোগ

BACPS (2010), BEFTN (2011), MFS (2011), NPSB (2012), BD-RTGS (2015), Bangla QR (2023), TakaPay (2023), NPSB Interoperability (November 2025), Cashless Bangladesh, IIPS (লক্ষ্য 2027)।

**Cashless Bangladesh লক্ষ্য (Report 2025):** পরবর্তী এক দশকে **80% লেনদেন Digital**। ⚠️ আগের ঘোষণাগুলোতে ভিন্ন লক্ষ্যমাত্রা ও সময় ছিল।

---

## 17. Case Study: Bangladesh Bank Reserve Heist (2016)

### 17.1 মূল তথ্য

| বিষয়                 | তথ্য                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------ |
| সময়                  | **4–5 February 2016** (সময় অঞ্চলভেদে)                                                     |
| লক্ষ্য Account        | **Federal Reserve Bank of New York**-এ BB-র Account                                        |
| মাধ্যম                | BB-র System আপস করে **ভুয়া SWIFT Payment Instruction**                                    |
| চুরি হওয়া            | **USD 101 million** (5টি Instruction)                                                      |
| Philippines           | **USD 81 million**, **RCBC**-র চারটি Account, পরে Casino খাতে                              |
| Sri Lanka             | **USD 20 million**, বানান ভুলে সন্দেহ; **ফেরত পাওয়া গেছে**                                |
| Philippines থেকে ফেরত | প্রায় **USD 15 million**                                                                  |
| মামলা                 | **15 March 2016**, Motijheel থানা; তদন্তে **CID**                                          |
| সর্বশেষ               | তদন্ত প্রতিবেদন বারবার পিছিয়েছে; November 2026-এ পরবর্তী তারিখ **30 December 2026** ধার্য |

⚠️ চেষ্টাকৃত Instruction ও অঙ্ক: বহুল প্রচলিত তথ্য **35টি, প্রায় USD 951 million**; কিছু সাম্প্রতিক সংবাদে **70টি, প্রায় USD 1.94 billion**।
⚠️ US কর্তৃপক্ষ আক্রমণটিকে North Korea-সংশ্লিষ্ট **Lazarus Group**-এর সাথে যুক্ত করেছে; বাংলাদেশের মামলার তদন্ত এখনও নিষ্পন্ন হয়নি।

### 17.2 Attack Chain

```text
Network-এ অনুপ্রবেশ (Phishing/Malware)
 → দীর্ঘ পর্যবেক্ষণ, Credential সংগ্রহ
 → SWIFT সংযুক্ত পরিবেশে Malware (Alliance Access-এর যাচাই ও Record বদল)
 → ভুয়া Payment message
 → Confirmation printout ব্যাহত করা
 → Weekend ও ছুটির সুযোগ
 → অর্থ স্থানান্তর ও Laundering
```

**সময়ের কৌশল:** বাংলাদেশে শুক্র-শনিবার ছুটি, New York-এ শনি-রবি, Philippines-এ 8 February ছিল Chinese New Year-এর ছুটি।

### 17.3 দুর্বলতা ও শিক্ষা

| দুর্বলতা (বিভিন্ন প্রতিবেদনে আলোচিত) | করণীয়                                     |
| ------------------------------------ | ------------------------------------------ |
| SWIFT পরিবেশের অপর্যাপ্ত পৃথকীকরণ    | **Network segmentation**, নিবেদিত Firewall |
| দুর্বল পর্যবেক্ষণ                    | SIEM, 24/7 SOC                             |
| Credential আপস                       | **MFA**, Privileged access management      |
| অস্বাভাবিক Payment ধরতে বিলম্ব       | Transaction anomaly detection              |
| ছুটিতে যোগাযোগের ফাঁক                | জরুরি যোগাযোগ ও Stop-payment ব্যবস্থা      |

- ⚠️ **SWIFT-এর কেন্দ্রীয় Network হ্যাক হয়েছে বলে প্রমাণ নেই**; আপস হয়েছিল **ব্যবহারকারী প্রান্তের (BB) পরিবেশ**।
- পরবর্তীতে SWIFT **Customer Security Programme (CSP)** চালু করে।

---

## ⚠️ Common Confusions & Exam Traps

1. **PSP = সেবা (Wallet); PSO = অবকাঠামো (Gateway/Switch)।**
2. **OAuth = Authorization**, Authentication নয়।
3. **AISP পড়ে, PISP Payment শুরু করে।**
4. **দুটি Password = 2FA নয়।**
5. **DRP হলো BCP-র অংশ**, উল্টো নয়।
6. **Reserve Heist-এ অর্থ ছিল New York Fed-এ**, ঢাকার ভল্টে নয়।
7. **$101m চুরি; $81m Philippines; $20m Sri Lanka।**
8. **ICT Security Guideline v4.0 (2023)** এবং **Cybersecurity Framework v1.0 (2026)** আলাদা দলিল।
9. **Agent Banking ≠ MFS Agent।**

---

## 📝 MCQ — Part 3

**Q1. [Easy] Which is an inherence authentication factor?**

- ক) Fingerprint
- খ) PIN
- গ) Smart card
- ঘ) Password

✅ **উত্তর: ক**
❌ খ, ঘ: Knowledge; গ: Possession।

**Q2. [Easy] Which channel works on a basic phone with a real-time menu and no internet?**

- ক) Mobile app banking
- খ) USSD banking
- গ) Internet banking
- ঘ) Open banking

✅ **উত্তর: খ**
❌ ক, গ: Internet লাগে; ঘ: API model।

**Q3. [Easy] বাংলাদেশে Agent Banking প্রথম চালু করে:**

- ক) Dutch-Bangla Bank
- খ) BRAC Bank
- গ) Bank Asia
- ঘ) Sonali Bank

✅ **উত্তর: গ** — January 2014।
❌ ক: প্রথম MFS; খ: bKash-এর মূল Bank; ঘ: প্রথম Agent Banking নয়।

**Q4. [Easy] In the CIA triad, a DDoS attack mainly affects:**

- ক) Confidentiality
- খ) Integrity
- গ) Non-repudiation
- ঘ) Availability

✅ **উত্তর: ঘ**
❌ ক: তথ্য ফাঁস; খ: পরিবর্তন; গ: Triad-এর অংশ নয়।

**Q5. [Easy] Controlled live testing of a fintech innovation under regulator supervision is a:**

- ক) Regulatory sandbox
- খ) Honeypot
- গ) Cold site
- ঘ) Clearing house

✅ **উত্তর: ক**
❌ খ: আক্রমণকারী ফাঁদ; গ: DR site; ঘ: Clearing প্রতিষ্ঠান।

**Q6. [Medium] A provider that only aggregates account information with consent is:**

- ক) PISP
- খ) AISP
- গ) PSO
- ঘ) Acquirer

✅ **উত্তর: খ**
❌ ক: Payment শুরু করে; গ: Infrastructure; ঘ: Merchant bank।

**Q7. [Medium] OAuth 2.0 is mainly a framework for:**

- ক) Data compression
- খ) Disk encryption
- গ) Delegated authorization
- ঘ) Cheque truncation

✅ **উত্তর: গ**
❌ ক, খ, ঘ: OAuth-এর কাজ নয়।

**Q8. [Medium] The primary law for payment system licensing in Bangladesh is:**

- ক) Negotiable Instruments Act, 1881
- খ) Money Laundering Prevention Act, 2012
- গ) Companies Act, 1994
- ঘ) Payment and Settlement Systems Act, 2024

✅ **উত্তর: ঘ**
❌ ক: Cheque ইত্যাদি; খ: AML; গ: Company নিবন্ধন।

**Q9. [Medium] The implementation deadline of BB Cybersecurity Framework v1.0 is:**

- ক) 31 December 2026
- খ) 30 June 2026
- গ) 31 December 2027
- ঘ) 1 July 2027

✅ **উত্তর: ক**
❌ খ: Bangla QR প্রতিস্থাপনের সময়সীমা; গ: ভুল; ঘ: IIPS লক্ষ্য July 2027-এর সাথে বিভ্রান্তিকর।

**Q10. [Medium] Which DR site offers the fastest recovery?**

- ক) Cold site
- খ) Hot site
- গ) Warm site
- ঘ) Empty leased space

✅ **উত্তর: খ**
❌ ক, ঘ: সরঞ্জাম প্রস্তুত নয়; গ: আংশিক প্রস্তুত।

**Q11. [Medium] In the 2016 heist, how much reached accounts in the Philippines?**

- ক) USD 101 million
- খ) USD 20 million
- গ) USD 81 million
- ঘ) USD 951 million

✅ **উত্তর: গ**
❌ ক: মোট চুরি; খ: Sri Lanka; ঘ: চেষ্টাকৃত অঙ্কের প্রচলিত হিসাব।

**Q12. [Medium] Which check helps detect that a photo is being shown instead of a live person?**

- ক) OCR
- খ) Checksum
- গ) Sanction screening
- ঘ) Liveness detection

✅ **উত্তর: ঘ**
❌ ক: লেখা পড়া; খ: Data ভুল ধরা; গ: নিষিদ্ধ তালিকা যাচাই।

**Q13. [Tricky] Which combination is true two-factor authentication?**

- ক) ATM card and PIN
- খ) Password and PIN
- গ) Fingerprint and face
- ঘ) Password and security question

✅ **উত্তর: ক** — Possession + Knowledge।
❌ খ, ঘ: দুটিই Knowledge; গ: দুটিই Inherence।

**Q14. [Tricky] Under BPSSR 2014, which minimum paid-up capital was set for a PSP?**

- ক) Tk 50 lakh
- খ) Tk 20 crore
- গ) Tk 125 crore
- ঘ) Tk 300 crore

✅ **উত্তর: খ**
❌ ক: PSO; গ: Digital bank-এর আগের অঙ্ক; ঘ: Digital bank-এর সংশোধিত অঙ্ক।

**Q15. [Tricky] Which is the best statement about the 2016 heist?**

- ক) Cash was physically removed from BB's vault
- খ) SWIFT itself settled and stored the stolen reserve
- গ) Fraudulent payment messages were sent after the user's environment was compromised
- ঘ) All the money sent abroad was recovered

✅ **উত্তর: গ**
❌ ক: Cyber heist; খ: SWIFT অর্থ রাখে না; ঘ: Philippines-এর বড় অংশ ফেরত আসেনি।

**Q16. [Tricky] Which function was added in NIST CSF 2.0?**

- ক) Detect
- খ) Recover
- গ) Protect
- ঘ) Govern

✅ **উত্তর: ঘ**
❌ ক, খ, গ: আগের Version-এও ছিল।

**Q17. [Tricky] A biometric system with lower EER is generally:**

- ক) more accurate
- খ) less accurate
- গ) free from all false rejection
- ঘ) not using any threshold

✅ **উত্তর: ক**
❌ খ: উল্টো; গ: Error থাকে; ঘ: Threshold লাগে।

**Q18. [Tricky] Which entity role is most closely associated with a PSO?**

- ক) Accepting term deposits from the public
- খ) Operating a payment switch or gateway infrastructure
- গ) Issuing banknotes
- ঘ) Rating bond issuers

✅ **উত্তর: খ**
❌ ক: Bank/FI; গ: Central Bank; ঘ: Rating agency।

---

## ⚡ Quick Revision & Memory Tricks

- **PSP-র P = People-facing; PSO-র O = Operator (backbone)।**
- **K-P-I:** Know, Possess, Inherit।
- **AISP = Information, PISP = Payment।**
- **Heist:** 101 = 81 (Philippines) + 20 (Sri Lanka, ফেরত)।
- **DR:** Hot > Warm > Cold (গতি ও খরচ)।
- **Guideline:** ICT v4.0 → 2023; Cyber Framework v1.0 → 2026।

➡️ **পরবর্তী:** Part 4 — Blockchain, Cryptocurrency, CBDC, AI ও Financial Inclusion
