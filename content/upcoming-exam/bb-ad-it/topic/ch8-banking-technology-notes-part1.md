# ch08-Banking Technology - Part 1

# 🏦 Banking Technology — Part 1: Fintech, CBS ও Payment Systems

> **Target:** Bangladesh Bank AD (ICT), BCS, সরকারি IT Recruitment
> **তথ্য যাচাইয়ের তারিখ:** 6 December 2026। Limit, Fee, Timing বারবার বদলায়; পরীক্ষার আগে Bangladesh Bank Circular মিলিয়ে নিন।
> **চিহ্ন:** ⚠️ = সূত্রভেদে মতভেদ বা পরিবর্তনশীল তথ্য

---

## 1. Fintech

### 1.1 Definition

> **Fintech (Financial Technology):** The use of technology to deliver, improve or automate financial services.

সহজ কথায়, প্রযুক্তি দিয়ে আর্থিক সেবাকে দ্রুত, সস্তা ও সহজলভ্য করাই Fintech। উদাহরণ: bKash-এ টাকা পাঠানো, App থেকে Loan, Online Insurance।

### 1.2 বিবর্তন

| পর্যায়     | সময় (আনুমানিক) | বৈশিষ্ট্য                                       |
| ----------- | --------------- | ----------------------------------------------- |
| Fintech 1.0 | 1866–1967       | Telegraph, Transatlantic Cable; Analog অবকাঠামো |
| Fintech 2.0 | 1967–2008       | **ATM (1967)**, SWIFT (1973), Internet Banking  |
| Fintech 3.0 | 2008-পরবর্তী    | Startup, Mobile App, Blockchain, MFS            |

### 1.3 Fintech-এর প্রধান Area

| Area                 | কাজ                                           | উদাহরণ                              |
| -------------------- | --------------------------------------------- | ----------------------------------- |
| **Digital Payments** | Electronic মাধ্যমে অর্থ পরিশোধ                | MFS, Card, QR                       |
| **Digital Lending**  | Online আবেদন, Algorithm-ভিত্তিক Loan          | Nano Loan                           |
| **P2P Lending**      | Platform-এর মাধ্যমে ব্যক্তি থেকে ব্যক্তিকে ঋণ | LendingClub (শুরুর মডেল)            |
| **Crowdfunding**     | বহু মানুষের ছোট অর্থে Fund সংগ্রহ             | Kickstarter                         |
| **InsurTech**        | Insurance-এ প্রযুক্তি                         | Online Claim, Usage-based Insurance |
| **RegTech**          | প্রতিষ্ঠানকে **Regulation মানতে** সাহায্য     | Automated AML/KYC Screening         |
| **SupTech**          | **Regulator/Supervisor**-এর তদারকির প্রযুক্তি | Central Bank-এর Data Analytics      |
| **WealthTech**       | Investment ও Wealth Management                | Robo-advisor                        |
| **Neobank**          | Branch-বিহীন, App-ভিত্তিক Banking             | Revolut, Chime                      |
| **BNPL**             | Buy Now, Pay Later                            | Installment Checkout                |
| **Embedded Finance** | Non-financial App-এর ভেতরে আর্থিক সেবা        | Ride App-এ Wallet                   |

**Digital Lending-এর ধাপ:**

```text
Application → e-KYC → Credit Scoring → Approval → Disbursement → Repayment/Monitoring
```

**Crowdfunding-এর ধরন:** Donation-based, Reward-based, **Equity-based** (বিনিময়ে Share), **Debt-based** (সুদসহ ফেরত)।

### 1.4 Neobank vs Digital Bank vs Traditional Bank

| বিষয়   | Traditional Bank | Digital Bank           | Neobank                                                        |
| ------- | ---------------- | ---------------------- | -------------------------------------------------------------- |
| Branch  | আছে              | সাধারণত নেই            | নেই                                                            |
| License | Full Banking     | নিজস্ব Banking License | অনেক ক্ষেত্রে **নিজস্ব License নেই**, Partner Bank ব্যবহার করে |
| Channel | Branch + Digital | Digital                | App-first                                                      |

⚠️ কিছু বইয়ে Neobank ও Digital Bank সমার্থক হিসেবে ব্যবহৃত হয়। MCQ-তে "licence ছাড়া partner bank-এর ওপর নির্ভরশীল" থাকলে **Neobank** ধরবেন।

**বাংলাদেশ প্রেক্ষাপট (Digital Bank):**

- Digital Bank-এর License দেওয়া হয় **Bank Company Act, 1991**-এর অধীনে।
- **August 2025** সংশোধনীতে Minimum Paid-up Capital **Tk 125 crore থেকে Tk 300 crore** করা হয়েছে।
- **September 2026**-এ Bangladesh Bank Board প্রাথমিক অনুমোদন পর্যায়ে রাখে: **bKash Digital Bank, Boost (Robi/Axiata), DK Digital Bank (Bhutan), Nova (VEON ও Square)** এবং আগে থেকে থাকা **Kori**-র LoI।
- এগুলো **চূড়ান্ত License নয়**; বর্তমান পর্যায় পরীক্ষার আগে যাচাই করুন।

---

## 2. Core Banking System (CBS)

### 2.1 Definition

> **CBS:** A centralized system that processes banking transactions and lets customers be served from any branch.

**CORE = Centralized Online Real-time Exchange (বা Environment)** ⚠️ দুই রকম পূর্ণরূপই বইয়ে পাওয়া যায়।

মূল ধারণা: গ্রাহক কোনো নির্দিষ্ট Branch-এর নয়, **Bank-এর গ্রাহক** (Anywhere Banking)।

### 2.2 Architecture

```text
 Channels:  Branch | ATM | POS | Internet Banking | Mobile App | Agent
                              │
                      Middleware / API Layer
                              │
                     Core Banking Application
        (CIF, Accounts/CASA, Loans, Deposits, GL, Trade Finance)
                              │
                    Central Database (Data Centre)
                              │  Replication
                    Disaster Recovery Site (DRS)
```

### 2.3 প্রধান Module

| Module                              | কাজ                                    |
| ----------------------------------- | -------------------------------------- |
| **CIF** (Customer Information File) | গ্রাহকের একক Master Record             |
| **CASA**                            | Current Account ও Savings Account      |
| Loan                                | Disbursement, Interest, Classification |
| Deposit                             | FDR, DPS                               |
| **GL** (General Ledger)             | সব Accounting-এর কেন্দ্র               |
| Trade Finance                       | L/C, Guarantee                         |

**CBS Software-এর উদাহরণ:** Temenos T24 (Transact), Oracle FLEXCUBE, Infosys Finacle, TCS BaNCS। বাংলাদেশে দেশীয় সমাধানের মধ্যে LEADS-এর BankUltimus উল্লেখযোগ্য। ⚠️ কোন Bank এখন কোনটি ব্যবহার করে তা বদলায়, তাই নিশ্চিত নই।

### 2.4 Centralized vs Decentralized Branch Banking

| বিষয়            | Decentralized (পুরোনো) | CBS (Centralized)                         |
| ---------------- | ---------------------- | ----------------------------------------- |
| Database         | প্রতি Branch-এ আলাদা   | কেন্দ্রীয়                                |
| Anywhere Banking | সম্ভব নয়              | সম্ভব                                     |
| Update           | Day-end-এ মেলানো       | Real-time                                 |
| ঝুঁকি            | এক Branch-এ সীমিত      | **Single Point of Failure**, তাই DR জরুরি |

### 2.5 DC, DRS, RPO, RTO

| Term                                   | অর্থ                                           | প্রশ্ন যা উত্তর দেয়          |
| -------------------------------------- | ---------------------------------------------- | ----------------------------- |
| **DC**                                 | প্রধান Data Centre                             | —                             |
| **DRS**                                | Disaster Recovery Site                         | DC অচল হলে কোথায় চলবে?       |
| **RPO** (Recovery **Point** Objective) | সর্বোচ্চ গ্রহণযোগ্য **Data Loss** (সময়ে মাপা) | কতটুকু Data হারানো চলবে?      |
| **RTO** (Recovery **Time** Objective)  | সর্বোচ্চ গ্রহণযোগ্য **Downtime**               | কত সময়ে System চালু হতে হবে? |

**উদাহরণ:** Backup হয় রাত 12টায়, Crash হয় ভোর 4টায়, System চালু হয় সকাল 6টায়।

```text
Actual data loss = 12:00 → 04:00 = 4 ঘণ্টা   (RPO-এর সাথে তুলনীয়)
Actual downtime  = 04:00 → 06:00 = 2 ঘণ্টা   (RTO-এর সাথে তুলনীয়)
```

| Replication      | বৈশিষ্ট্য                                                                   |
| ---------------- | --------------------------------------------------------------------------- |
| **Synchronous**  | দুই Site-এ লেখা নিশ্চিত হলে Commit; RPO প্রায় শূন্য; দূরত্বে Latency বাড়ে |
| **Asynchronous** | আগে Primary-তে Commit; দ্রুত; কিছু Data Loss সম্ভব                          |

---

## 3. Payment System

### 3.1 Definitions

> **Payment System:** A set of instruments, procedures and rules for transferring funds between participants.

| ধাপ            | অর্থ                                                          |
| -------------- | ------------------------------------------------------------- |
| **Payment**    | অর্থ পরিশোধের Instruction                                     |
| **Clearing**   | Instruction আদান-প্রদান, যাচাই ও কার কত দেনা তা **হিসাব** করা |
| **Settlement** | প্রকৃত অর্থ স্থানান্তর করে দায় **চূড়ান্তভাবে মেটানো**       |

```text
Initiation → Authentication/Authorization → Clearing → Settlement → Notification
```

### 3.2 Gross vs Net Settlement

| বিষয়              | RTGS (Gross)              | DNS (Deferred Net Settlement) |
| ------------------ | ------------------------- | ----------------------------- |
| Settlement         | প্রতিটি Transaction আলাদা | অনেকগুলো মিলিয়ে নিট অঙ্ক     |
| সময়               | সঙ্গে সঙ্গে (Continuous)  | নির্দিষ্ট Session/Cycle শেষে  |
| Liquidity প্রয়োজন | **বেশি**                  | কম                            |
| Settlement Risk    | **কম**                    | বেশি                          |
| Finality           | তাৎক্ষণিক ও Irrevocable   | Cycle শেষে                    |

**Netting Calculation:**

```text
A → B : 100 কোটি
B → C :  80 কোটি
C → A :  50 কোটি

Gross মোট       = 100 + 80 + 50 = 230 কোটি
A-এর নিট        = পাবে 50 − দেবে 100 = −50 (দেবে)
B-এর নিট        = পাবে 100 − দেবে 80 = +20 (পাবে)
C-এর নিট        = পাবে 80 − দেবে 50 = +30 (পাবে)
Net settlement   = 50 কোটি  (যাচাই: −50 + 20 + 30 = 0)
```

### 3.3 Payment System-এর ধরন

| Type                               | বৈশিষ্ট্য                                                              |
| ---------------------------------- | ---------------------------------------------------------------------- |
| **RTGS**                           | Large-value, Real-time, Gross, সাধারণত Central Bank পরিচালিত           |
| **ACH** (Automated Clearing House) | **Batch** processing, Bulk ও Retail, Net settlement (Salary, Dividend) |
| **Card Payment**                   | Card Network-এর মাধ্যমে Authorization, পরে Clearing ও Settlement       |
| **Mobile Payment**                 | Phone/Wallet ব্যবহার                                                   |
| **Instant (Fast) Payment**         | 24/7, কয়েক সেকেন্ডে প্রাপকের কাছে অর্থ (UPI, PIX, FedNow)             |

| Large Value Payment System (LVPS) | Retail Payment System           |
| --------------------------------- | ------------------------------- |
| কম সংখ্যা, বড় অঙ্ক               | বেশি সংখ্যা, ছোট অঙ্ক           |
| RTGS                              | ACH, Card, MFS, Instant Payment |
| Systemically important            | দৈনন্দিন লেনদেন                 |

⚠️ **Instant Payment ≠ RTGS।** Instant Payment-এ গ্রাহক সঙ্গে সঙ্গে টাকা পান, কিন্তু Bank-গুলোর মধ্যে Settlement পরে Net ভিত্তিতেও হতে পারে।

### 3.4 গুরুত্বপূর্ণ Risk

| Risk              | অর্থ                                                           |
| ----------------- | -------------------------------------------------------------- |
| Credit Risk       | অপর পক্ষ দায় মেটাতে পারল না                                   |
| Liquidity Risk    | সময়মতো যথেষ্ট অর্থ নেই                                        |
| Operational Risk  | System, মানুষ বা প্রক্রিয়ার ব্যর্থতা                          |
| Systemic Risk     | একজনের ব্যর্থতা পুরো ব্যবস্থায় ছড়ানো                         |
| **Herstatt Risk** | FX settlement risk: এক মুদ্রা দেওয়া হলো, অন্যটি পাওয়া গেল না |

---

## 4. Payment Instruments

### 4.1 Classification

- **Cash:** Note ও Coin
- **Paper-based:** Cheque, Pay Order, Demand Draft
- **Electronic:** EFT, Card, e-Money, Mobile Wallet, QR

### 4.2 Cheque

> বাংলাদেশে Cheque নিয়ন্ত্রিত হয় **Negotiable Instruments Act, 1881** দ্বারা।

**তিন পক্ষ:** **Drawer** (যিনি লেখেন), **Drawee** (যে Bank পরিশোধ করে), **Payee** (যিনি পান)।

| প্রযুক্তি     | পূর্ণরূপ ও কাজ                                                   |
| ------------- | ---------------------------------------------------------------- |
| **MICR**      | Magnetic Ink Character Recognition; চৌম্বক কালিতে লেখা Code পড়া |
| **OCR**       | Optical Character Recognition; ছবি থেকে অক্ষর চেনা               |
| **CTS / CIT** | Cheque Truncation: কাগজের বদলে **Image ও Data** পাঠানো           |

### 4.3 Cheque vs Pay Order vs Demand Draft

| বিষয়           | Cheque         | Pay Order                         | Demand Draft                             |
| --------------- | -------------- | --------------------------------- | ---------------------------------------- |
| ইস্যু করে       | Account holder | Bank                              | Bank                                     |
| Bounce সম্ভাবনা | আছে            | কার্যত নেই                        | কার্যত নেই                               |
| ব্যবহার         | সাধারণ লেনদেন  | সাধারণত **একই শহর/Clearing area** | সাধারণত **ভিন্ন শহরের** Branch-এ প্রদেয় |

### 4.4 Credit Transfer vs Direct Debit

| বিষয়    | Credit Transfer | Direct Debit                    |
| -------- | --------------- | ------------------------------- |
| ধরন      | **Push**        | **Pull**                        |
| শুরু করে | Payer           | Payee (Payer-এর পূর্ব অনুমতিতে) |
| উদাহরণ   | Salary পাঠানো   | Loan EMI কেটে নেওয়া            |

### 4.5 e-Money

> **e-Money:** Electronically stored monetary value issued against receipt of funds.

MFS/PSP Wallet-এর Balance হলো e-Money। এর বিপরীতে সমপরিমাণ অর্থ Scheduled Bank-এর **Trust cum Settlement Account**-এ সংরক্ষিত থাকে।

---

## 5. Bangladesh Payment Systems

### 5.1 এক নজরে

```text
                     Bangladesh Bank
   ┌───────────────┬───────────┴──────────┬─────────────┐
  BACH            BD-RTGS               NPSB        (আসছে) IIPS
   ├─ BACPS (Cheque)   Large value       ATM, POS, IBFT,
   └─ BEFTN (EFT)      Real-time gross   QR, Interoperability
```

| System      | চালু                | মূল বৈশিষ্ট্য                       |
| ----------- | ------------------- | ----------------------------------- |
| **BACPS**   | 2010                | Cheque Image Clearing               |
| **BEFTN**   | 2011                | দেশের প্রথম Paperless Interbank EFT |
| **NPSB**    | 2012                | National Switch                     |
| **BD-RTGS** | **29 October 2015** | Large value, Real-time gross        |
| **TakaPay** | November 2023       | National Card Scheme                |

### 5.2 BACPS

- **BACH-এর অংশ**; **Cheque Imaging and Truncation (CIT)** ব্যবহার করে।
- দুই Session: **High Value (HV)** = **Tk 5 lakh বা তার বেশি**; **Regular Value (RV)**।
- HV: Bank ও গ্রাহক উভয়ের জন্য **T+0**। RV: Bank-এর জন্য T+0, গ্রাহকের জন্য **T+1**।
- ⚠️ Tk 5 lakh-এর বেশি Cheque-ও HV Session বন্ধের পর RV-তে দেওয়া যায়।
- ⚠️ Cut-off Time বদলায়। December 2026-এর Circular অনুযায়ী **10 December 2026 থেকে**: HV presentment 12:00 pm, return 3:00 pm; RV presentment 12:30 pm, return 5:00 pm।

### 5.3 BEFTN

- **Credit ও Debit** দুই ধরনের EFT সমর্থন করে।
- **Batch** ভিত্তিক; দিনে **তিনটি Session**।
- ব্যবহার: Salary, Dividend, Social Safety Net, Utility Bill, EMI, Remittance বিতরণ।
- 2025-এ National Platform-গুলোর মধ্যে **সংখ্যায়** EFT Credit সবচেয়ে বেশি (প্রায় 55%)।

### 5.4 BD-RTGS

- Customer-এর BDT Transaction-এর **Minimum Tk 1,00,000**।
- **Government Payment ও Foreign Currency** Transaction-এ Minimum নেই।
- System Rules-এ নির্দিষ্ট সর্বোচ্চ সীমা নেই; Bank নিজস্ব Channel Limit দিতে পারে। ⚠️ কিছু Bank/ওয়েবসাইটে ব্যক্তিগত Online সীমা (যেমন Tk 5 lakh) দেখা যায়, সেটি System-এর সীমা নয়।
- Settlement **Final ও Irrevocable**।
- Message Standard: **ISO 20022** (যেমন `pacs.008`, `pacs.009`)।
- Supported Currency (System Rules): BDT, USD, GBP, EUR, CAD, JPY।
- 2025-এ National Platform-গুলোর **মূল্যের** প্রায় **66%** RTGS-এ।

### 5.5 NPSB

- বিভিন্ন Bank-এর **ATM, POS, IBFT, Bangla QR**-এর মধ্যে Interoperability দেয়।
- **1 November 2025** থেকে Bank, MFS, PSP-এর মধ্যে Interoperable Transaction Live হয়।
- IBFT Limit ও Interoperability Fee পরিবর্তনশীল। বর্তমান সঠিক হার: **নিশ্চিত নই**, সর্বশেষ Circular দেখুন।

### 5.6 IDTP (Binimoy) ও IIPS

| বিষয়            | IDTP "Binimoy"                             | IIPS                                                 |
| ---------------- | ------------------------------------------ | ---------------------------------------------------- |
| পূর্ণরূপ         | Interoperable Digital Transaction Platform | Inclusive Instant Payment System                     |
| সময়             | November 2022 চালু                         | **Target: July 2027** (এখনও চালু হয়নি)              |
| অবস্থা           | **বন্ধ**                                   | উন্নয়নাধীন                                          |
| প্রযুক্তি/সহযোগী | ICT Division-এর উদ্যোগ                     | **Mojaloop** (open source), Gates Foundation সহায়তা |

⚠️ Binimoy স্থগিতের ঘোষণা সংবাদে August 2025-এ আসে; Bangladesh Bank-এর Payment Systems Report 2025 বলছে কার্যক্রম কার্যত বন্ধ হয় **November 2025**-এ।
⚠️ IIPS-এর পূর্ণরূপ কোথাও "Interoperable Instant Payment System" লেখা হয়; সাম্প্রতিক সংবাদে **Inclusive**।

### 5.7 TakaPay

- Bangladesh-এর **National Card Scheme** (Visa/Mastercard-নির্ভরতা কমাতে)।
- November 2023-এ Magnetic Stripe দিয়ে শুরু; **June 2024** থেকে Chip-based Debit Card।
- Transaction **NPSB** দিয়ে Route হয়; **EMV** মানের Chip, **Contactless** ও 2FA সমর্থন।
- Payment Systems Report 2025 অনুযায়ী **17টি Bank** ইস্যু করছে।

### 5.8 Bangla QR

- দেশের **Interoperable QR Standard** (EMVCo QR মানভিত্তিক)।
- Guideline: January 2021; Pilot: **Motijheel, 18 January 2023**।
- **15 December 2025** থেকে Instant Settlement অনুমোদিত।
- **1 July 2026** থেকে বাধ্যতামূলক।
- Transaction NPSB-র মাধ্যমে যায়।
- ⚠️ MDR (Merchant Discount Rate) ও ছোট লেনদেনে Charge ছাড় সাম্প্রতিক Circular-এ বদলেছে; বর্তমান হার **নিশ্চিত নই**।

### 5.9 MFS (Mobile Financial Services)

- বাংলাদেশের মডেল শুরুতে **Bank-led**; নিয়ন্ত্রণ: **Bangladesh MFS Regulations, 2022**।
- প্রথম MFS: **Dutch-Bangla Bank** (March 2011), পরে নাম **Rocket**।
- **bKash:** 2011; **BRAC Bank**-এর Subsidiary।
- **Nagad:** 2019; **Bangladesh Post Office**-এর সঙ্গে যুক্ত DFS। August 2024 থেকে Bangladesh Bank Administrator নিয়োগ করে; এ নিয়ে আদালতে মামলা ও পরবর্তী পরিবর্তন আছে, বর্তমান ব্যবস্থাপনা অবস্থা **নিশ্চিত নই**।
- December 2025: প্রায় **25 কোটি MFS Account** ও **20 লাখ Agent**।

| Service            | অর্থ                          |
| ------------------ | ----------------------------- |
| Cash-in / Cash-out | নগদ ↔ e-Money                 |
| P2P                | Person to Person (Send Money) |
| P2M                | Merchant Payment              |
| P2G / G2P          | সরকারকে Fee / সরকার থেকে ভাতা |
| B2P                | Salary                        |

**Access প্রযুক্তি:** **USSD** (`*247#`, `*167#`, `*322#`; Internet লাগে না) এবং Smartphone App।

| বিষয়              | MFS     | PSP Wallet           | Mobile Banking |
| ------------------ | ------- | -------------------- | -------------- |
| Bank Account লাগে? | না      | না                   | **হ্যাঁ**      |
| অর্থ               | e-Money | e-Money              | Bank Deposit   |
| Agent Cash-out     | ব্যাপক  | সীমিত/অনুমোদন-নির্ভর | সাধারণত নয়    |

---

## ⚠️ Common Confusions & Exam Traps

1. **BEFTN ≠ Real-time।** এটি Batch; Real-time হলো RTGS ও NPSB।
2. **RTGS-এর Tk 1 lakh Minimum** সব ক্ষেত্রে নয়; Government ও FC Transaction ব্যতিক্রম।
3. **BACH-এর দুই অংশ** BACPS ও BEFTN; **RTGS ও NPSB BACH-এর অংশ নয়।**
4. **Clearing ≠ Settlement।**
5. **RPO = Data, RTO = Time (downtime)।**
6. **RegTech** প্রতিষ্ঠানের Compliance; **SupTech** Regulator-এর তদারকি।
7. **Direct Debit = Pull**, Credit Transfer = Push।
8. **Binimoy** বর্তমান Interoperability মাধ্যম নয়; তা এখন **NPSB** দিয়ে।
9. **IIPS** পরিকল্পিত, চালু ধরে নেবেন না।

---

## 📝 MCQ — Part 1

**Q1. [Easy] BACH consists of which two systems?**

- ক) BACPS ও BEFTN
- খ) RTGS ও NPSB
- গ) BEFTN ও RTGS
- ঘ) BACPS ও NPSB

✅ **উত্তর: ক** — Bangladesh Automated Clearing House-এর দুই অংশ Cheque (BACPS) ও EFT (BEFTN)।
❌ খ: দুটিই আলাদা System; গ: RTGS BACH-এ নেই; ঘ: NPSB আলাদা Switch।

**Q2. [Easy] Which is a "pull" payment?**

- ক) Credit transfer
- খ) Direct debit
- গ) Send Money
- ঘ) Salary EFT credit

✅ **উত্তর: খ** — Payee টাকা টেনে নেয়।
❌ ক, গ, ঘ: সবই Payer-শুরু করা Push।

**Q3. [Easy] বাংলাদেশে BD-RTGS চালু হয় কবে?**

- ক) 2010
- খ) 2012
- গ) 2015
- ঘ) 2023

✅ **উত্তর: গ** — 29 October 2015।
❌ ক: BACPS; খ: NPSB; ঘ: TakaPay ও Bangla QR Pilot-এর বছর।

**Q4. [Easy] Technology used by financial institutions mainly to comply with regulations is called:**

- ক) SupTech
- খ) InsurTech
- গ) WealthTech
- ঘ) RegTech

✅ **উত্তর: ঘ** — Regulatory Technology।
❌ ক: Regulator-এর তদারকি; খ: Insurance; গ: Investment।

**Q5. [Easy] বাংলাদেশের National Card Scheme কোনটি?**

- ক) TakaPay
- খ) Bangla QR
- গ) Binimoy
- ঘ) NexusPay

✅ **উত্তর: ক** — Bangladesh Bank-এর Card Scheme।
❌ খ: QR Standard; গ: বন্ধ হওয়া IDTP; ঘ: DBBL-এর App।

**Q6. [Medium] In CBS, RPO of zero means:**

- ক) Zero downtime
- খ) No acceptable data loss
- গ) No backup needed
- ঘ) Recovery in zero cost

✅ **উত্তর: খ** — RPO Data Loss-এর সীমা।
❌ ক: সেটি RTO = 0; গ: বরং Synchronous Replication লাগে; ঘ: Cost-এর সাথে সম্পর্কিত সংজ্ঞা নয়।

**Q7. [Medium] Compared with deferred net settlement, RTGS:**

- ক) needs less liquidity
- খ) has higher settlement risk
- গ) needs more liquidity but lowers settlement risk
- ঘ) settles only at day end

✅ **উত্তর: গ** — প্রতিটি লেনদেনের পূর্ণ অর্থ লাগে, ঝুঁকি কমে।
❌ ক, খ: উল্টো; ঘ: Continuous Settlement।

**Q8. [Medium] BACPS-এ High Value Cheque বলতে বোঝায়:**

- ক) Tk 1 lakh বা বেশি
- খ) Tk 2 lakh বা বেশি
- গ) Tk 10 lakh বা বেশি
- ঘ) Tk 5 lakh বা বেশি

✅ **উত্তর: ঘ** — HV সীমা Tk 5 lakh।
❌ ক: RTGS-এর Minimum; খ, গ: HV সীমা নয়।

**Q9. [Medium] Which technology reads the code line printed with magnetic ink on a cheque?**

- ক) MICR
- খ) OCR
- গ) OMR
- ঘ) NFC

✅ **উত্তর: ক** — Magnetic Ink Character Recognition।
❌ খ: Optical; গ: Mark/Bubble পড়ে; ঘ: Contactless Communication।

**Q10. [Medium] বাংলাদেশে প্রথম MFS চালু করে কোন প্রতিষ্ঠান?**

- ক) BRAC Bank (bKash)
- খ) Dutch-Bangla Bank
- গ) Bangladesh Post Office (Nagad)
- ঘ) Islami Bank (mCash)

✅ **উত্তর: খ** — March 2011, বর্তমান Rocket।
❌ ক: DBBL-এর পরে; গ: 2019; ঘ: পরে।

**Q11. [Medium] IIPS of Bangladesh Bank is being built using:**

- ক) Hyperledger Fabric
- খ) Visa Direct
- গ) Mojaloop
- ঘ) SWIFT gpi

✅ **উত্তর: গ** — Open-source Mojaloop, Gates Foundation সহায়তা।
❌ ক: Permissioned Blockchain; খ: Visa-র Service; ঘ: Cross-border Tracking।

**Q12. [Medium] The balance in an MFS wallet is best described as:**

- ক) Central Bank Digital Currency
- খ) Cryptocurrency
- গ) Fixed deposit
- ঘ) e-Money

✅ **উত্তর: ঘ** — অর্থের বিপরীতে Electronic Value।
❌ ক: CBDC Central Bank-এর দায়; খ: Decentralized নয়; গ: মেয়াদি আমানত নয়।

**Q13. [Tricky] Which RTGS transaction can be below Tk 1,00,000?**

- ক) Government VAT/Tax payment
- খ) Personal BDT transfer
- গ) Ordinary corporate vendor payment
- ঘ) Salary transfer by a private firm

✅ **উত্তর: ক** — Government Payment-এ Minimum নেই।
❌ খ, গ, ঘ: সাধারণ BDT Customer Transaction-এ Tk 1 lakh Minimum।

**Q14. [Tricky] A→B 60, B→C 90, C→A 40 (কোটি)। Multilateral netting-এ মোট settlement amount কত?**

- ক) 190
- খ) 50
- গ) 30
- ঘ) 90

✅ **উত্তর: খ** — A = 40−60 = −20; B = 60−90 = −30; C = 90−40 = +50। মোট প্রদেয় 20+30 = **50**।
❌ ক: Gross অঙ্ক; গ: শুধু B-এর দেনা; ঘ: বৃহত্তম একক লেনদেন।

**Q15. [Tricky] Backup 10 pm; failure 3 am; service restored 4 am. Actual data loss window is:**

- ক) 1 ঘণ্টা
- খ) 6 ঘণ্টা
- গ) 5 ঘণ্টা
- ঘ) 4 ঘণ্টা

✅ **উত্তর: গ** — 10 pm → 3 am = 5 ঘণ্টা।
❌ ক: Downtime; খ: Backup থেকে Restore পর্যন্ত; ঘ: ভুল হিসাব।

**Q16. [Tricky] Which statement is correct?**

- ক) BEFTN settles each transaction instantly on a gross basis
- খ) NPSB is a part of BACH
- গ) Binimoy is currently the main interoperability platform
- ঘ) Instant payment may credit the payee immediately while interbank settlement happens later

✅ **উত্তর: ঘ** — Instant Payment-এ Deferred Settlement সম্ভব।
❌ ক: BEFTN Batch; খ: NPSB আলাদা; গ: Binimoy বন্ধ।

**Q17. [Tricky] Herstatt risk is associated with:**

- ক) Foreign exchange settlement
- খ) ATM skimming
- গ) Password reuse
- ঘ) Cheque forgery

✅ **উত্তর: ক** — Time zone পার্থক্যে এক পক্ষের মুদ্রা না পাওয়ার ঝুঁকি।
❌ খ, গ: Security Fraud; ঘ: Instrument Fraud।

**Q18. [Tricky] For a customer, a Regular Value cheque in BACPS is settled on:**

- ক) T+0
- খ) T+1
- গ) T+2
- ঘ) Weekly

✅ **উত্তর: খ** — Bank-এর জন্য T+0, গ্রাহকের জন্য T+1।
❌ ক: HV-তে গ্রাহকের T+0; গ, ঘ: প্রযোজ্য নয়।

---

## ⚡ Quick Revision & Memory Tricks

- **"B-B in BACH":** BACPS + BEFTN।
- **সাল:** 10 BACPS → 11 BEFTN ও MFS → 12 NPSB → 15 RTGS → 23 TakaPay।
- **RPO = Point (Data), RTO = Time (Downtime)।**
- **RTGS:** Real-time, Gross, Tk 1 lakh, Irrevocable।
- **BEFTN:** Batch, Credit + Debit, 3 Session।
- **NPSB:** ATM + POS + IBFT + QR।
- **Drawer লেখে, Drawee দেয়, Payee পায়।**

➡️ **পরবর্তী:** Part 2 — Cards, Security, SWIFT ও Cross-border Payment
