# ch12-Data Center & Cloud - Part 3

# 📘 Data Centre, Cloud Computing and Virtualization — Part 3

### Bangladesh Context: National Data Centre, Government Cloud, Bangladesh Bank DC/DR ও Payment Systems

> **Exam:** Bangladesh Bank Assistant Director (ICT) — Preliminary MCQ (ভুল উত্তরে −0.25)
> **Part 3 কভার করে:** Subtopic 11 | **Part 1:** Subtopic 1–4 | **Part 2:** Subtopic 5–10
> **Source:** সরকারি পোর্টাল (BDCCL), প্রধান সংবাদমাধ্যম, Bangladesh Bank-এর ICT Security Guideline সম্পর্কিত প্রতিবেদন ও নিজের জ্ঞান।
> 🔎 **চিহ্নের অর্থ:** ✅ = একাধিক সূত্রে মিলেছে | ⚠️ = সূত্রে মতভেদ/অস্পষ্টতা | **"নিশ্চিত নই"** = নির্ভরযোগ্য সূত্রে নিশ্চিত হইনি, পরীক্ষার আগে যাচাই করো।

> ⚠️ **Outline থেকে সংশোধন:** Outline-এ Kaliakoir National Data Centre-কে "Tier III" লিখেছিলাম। অনুসন্ধানে দেখা গেছে সরকারি পোর্টাল ও অধিকাংশ প্রতিবেদনে এটি **Tier IV (Uptime Institute certified)** হিসেবে বর্ণিত। তাই নিচে **Tier IV** ধরা হয়েছে।

---

## 📑 সূচিপত্র

- [Section K1: National Data Centre (NDC)](#section-k1-national-data-centre-ndc)
- [Section K2: Government Cloud (G-Cloud)](#section-k2-government-cloud-g-cloud)
- [Section K3: Bangladesh Bank ও ব্যাংকিং খাতের DC/DR নীতি](#section-k3-bangladesh-bank-ও-ব্যাংকিং-খাতের-dcdr-নীতি)
- [Section K4: Payment Systems (RTGS, BEFTN, NPSB, MFS, Bangla QR)](#section-k4-payment-systems)
- [Common Confusions & Exam Traps](#-common-confusions--exam-traps-part-3)
- [Quick Revision ও Mnemonics](#-quick-revision--memory-tricks-part-3)
- [MCQ (16টি)](#-important-mcqs-part-3)

---

# Section K1: National Data Centre (NDC)

## K1.1 পরিচিতি

| বিষয়                   | তথ্য                                                                                                              | নিশ্চয়তা |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- | --------- |
| নাম                     | **IV Tier National Data Center (4TDC)**                                                                           | ✅        |
| অবস্থান                 | **Bangabandhu Hi-Tech City, Kaliakoir, Gazipur**                                                                  | ✅        |
| Tier                    | **Tier IV** — Uptime Institute (USA) certified; design ও facility certification-এর দাবি সরকারি/প্রকল্প-সূত্রে আছে | ✅        |
| Uptime (Tier IV-এর মান) | **99.995%** (BDCCL-এর পোর্টালে উল্লিখিত)                                                                          | ✅        |
| Redundancy নকশা         | **2N** কাঠামো (Tier IV নকশা)                                                                                      | ✅        |
| নির্মাণ                 | ২০১৬ সালে শুরু; ২০১৯ সালের জুনে সম্পন্ন                                                                           | ✅        |
| উদ্বোধন                 | **২৮ নভেম্বর ২০১৯**                                                                                               | ✅        |
| অর্থায়ন                | **চীনা** সরকারি concessional loan (China Eximbank); নকশা ও বাস্তবায়নে **ZTE** জড়িত                              | ✅        |
| প্রকল্প বাস্তবায়ন      | **Bangladesh Computer Council (BCC)**, ICT Division                                                               | ✅        |
| পরিচালনা                | **Bangladesh Data Center Company Limited (BDCCL)** — নিবন্ধিত **১৬ সেপ্টেম্বর ২০২০**                              | ✅        |
| আয়তন                   | প্রায় **৭ একর** জমি                                                                                              | ✅        |
| প্রযুক্তি               | **Cloud computing ও G-Cloud** প্রযুক্তির ওপর ভিত্তি                                                               | ✅        |

> 🔑 **Part 1-এর সাথে যোগ:** Tier IV = **Fault Tolerant**, availability **99.995%**, বার্ষিক downtime প্রায় **26.3 মিনিট**, redundancy **2N/2N+1**।

### ⚠️ যেসব তথ্যে সতর্ক থাকবে

| বিষয়                                                   | অবস্থা                                                                                                                                                                                                   |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "বিশ্বের ৭ম বৃহত্তম data centre"                        | সরকারি পোর্টাল ও কিছু প্রতিবেদনে আছে, কিন্তু এটি **প্রচারধর্মী দাবি**; স্বাধীন র‍্যাংকিং **নিশ্চিত নই**। পরীক্ষায় এলে সূত্র-নির্ভর।                                                                     |
| পুরনো **BCC Bhaban (Agargaon)** data centre             | আগের National Data Centre; কিছু সূত্রে **Tier III** বলা হয়। **এখনকার প্রধান NDC = Kaliakoir Tier IV**।                                                                                                  |
| Kaliakoir DC-কে একটি সংবাদে "Tier III, ২৫০ rack" বলা ⚠️ | সূত্রে **মতভেদ**; সম্ভবত অন্য সুবিধা/ধাপ বোঝানো হয়েছে — **নিশ্চিত নই**। MCQ-তে "National Data Centre" দেখলে সাধারণত **Tier IV** উত্তর।                                                                  |
| Jashore Software Technology Park-এ data centre          | অস্তিত্ব উল্লেখ আছে; এর Tier ও **DR হিসেবে ভূমিকা — নিশ্চিত নই**।                                                                                                                                        |
| NDC-তে hosted বেসরকারি/বিদেশি সেবা                      | কিছু প্রতিবেদন অনুযায়ী **Meghna Cloud** (Gennext Technologies) Kaliakoir-এ hosted এবং **Oracle Cloud@Customer Dedicated Region** NDC থেকে hosted হওয়ার কথা বলা হয়েছিল। বর্তমান অবস্থা **নিশ্চিত নই**। |

## K1.2 কেন National Data Centre?

- সরকারি ও জাতীয় গুরুত্বপূর্ণ ডেটা **দেশের ভেতরেই** সংরক্ষণ (**data sovereignty/residency**) এবং বিদেশি hosting-নির্ভরতা কমানো।
- একাধিক মন্ত্রণালয়/সংস্থার জন্য **Shared infrastructure** → খরচ সাশ্রয়।
- **Colocation, hosting, cloud (IaaS/PaaS), DR** সেবা প্রদান।
- Tier IV মান: **Concurrent maintainability + Fault tolerance**, তাই জাতীয় সেবার জন্য নির্ভরযোগ্য।

```mermaid
flowchart LR
    A[ICT Division] --> B[BCC]
    B -->|প্রকল্প বাস্তবায়ন| C[National Data Centre<br/>Kaliakoir - Tier IV]
    D[BDCCL] -->|পরিচালনা ও ব্যবসায়িক সেবা| C
    C --> E[Government Cloud / G-Cloud]
    C --> F[Colocation / Hosting]
```

---

# Section K2: Government Cloud (G-Cloud)

> **Government Cloud:** সরকারি সংস্থাগুলোর জন্য নির্ধারিত **community/private ধরনের cloud** — ভাগাভাগি করা অবকাঠামো, সরকারি নিরাপত্তা-মানদণ্ড ও data residency মেনে।

| বিষয়                                                          | তথ্য                                                                                                                                       |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| ধারণা                                                          | NDC-র **cloud computing ও G-Cloud** প্রযুক্তি ব্যবহার করে সরকারি অফিসে virtual server/storage/hosting প্রদান (সরকারি পোর্টালে উল্লিখিত) ✅ |
| Deployment model (Part 2 থেকে)                                 | সাধারণত **Community / Private cloud** ধরন — সরকারি বিভাগসমূহ share করে                                                                     |
| সুবিধা                                                         | খরচ সাশ্রয়, প্রতিটি অফিসে আলাদা server-room না লাগা, কেন্দ্রীয় নিরাপত্তা/backup, দ্রুত provisioning                                      |
| ঝুঁকি/চ্যালেঞ্জ                                                | Single provider নির্ভরতা, data classification, দক্ষ জনবল, migration                                                                        |
| নির্দিষ্ট "Cloud First" বা "Cloud Policy"-র আনুষ্ঠানিক নাম/বছর | **নিশ্চিত নই**                                                                                                                             |
| G-Cloud সেবার সুনির্দিষ্ট চালুর তারিখ ও সেবা-তালিকা            | **নিশ্চিত নই**                                                                                                                             |

> ⚠️ **Exam hint:** "সরকারি cloud কোন deployment model?" — সবচেয়ে সামঞ্জস্যপূর্ণ উত্তর **Community cloud** (একই ধরনের সংগঠনগুলো share) বা Private; বিকল্পে Public (AWS/Azure) থাকলে সেটি ভুল।

---

# Section K3: Bangladesh Bank ও ব্যাংকিং খাতের DC/DR নীতি

## K3.1 Bangladesh Bank — Guideline on ICT Security

| সংস্করণ     | বছর              | মন্তব্য                                                                                                               |
| ----------- | ---------------- | --------------------------------------------------------------------------------------------------------------------- |
| Version 1.0 | **অক্টোবর ২০০৫** | প্রথম ICT guideline ✅                                                                                                |
| Version 3.0 | **মে ২০১৫**      | Banks ও NBFI-এর জন্য ✅ (Version 2.0-এর বছর **নিশ্চিত নই**)                                                           |
| Version 4.0 | **এপ্রিল ২০২৩**  | সর্বশেষ যাচাইকৃত; Bank, NBFI, **MFS provider, PSP, PSO, White Label ATM/Merchant Acquirer** ইত্যাদিকেও আওতায় নেয় ✅ |

> নতুন সংস্করণ বের হয়েছে কি না **নিশ্চিত নই** — পরীক্ষার আগে BB ওয়েবসাইটে দেখো।

### DC/DR সংক্রান্ত মূল নির্দেশনা

| নির্দেশনা                                                                        | তথ্য                                                              | নিশ্চয়তা                                     |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------- |
| **Business Continuity Plan (BCP) ও Disaster Recovery Plan (DRP)** বাধ্যতামূলক    | ✅                                                                | ✅                                            |
| **Disaster Recovery Site (DRS)** production DC-কে **replicate** করবে             | ✅                                                                | ✅                                            |
| DC ও DRS **ভিন্ন seismic zone**-এ অবস্থান                                        | সাম্প্রতিক নিয়ন্ত্রক-ব্যাখ্যা অনুযায়ী                           | ✅ (সাম্প্রতিক প্রতিবেদন)                     |
| ব্যাংকের DC কমপক্ষে **Tier III**                                                 | সাম্প্রতিক নিয়ন্ত্রক-ব্যাখ্যা অনুযায়ী ("at least Tier Three")   | ⚠️ সূত্র সীমিত; সঠিক ধারা/শব্দ **নিশ্চিত নই** |
| পুরনো guideline-এ DR site production site থেকে কমপক্ষে **১০ কিমি (radius)** দূরে | ✅ (পুরনো প্রতিবেদন; অনেক ব্যাংক এখনো এই শর্ত RFP-তে ব্যবহার করে) | ✅                                            |
| **বছরে অন্তত একবার DR test** ও নথিভুক্তি                                         | ✅                                                                | ✅                                            |
| DR/BCP-তে RTO ও RPO নির্ধারণ                                                     | সাধারণ অনুশীলন; সুনির্দিষ্ট সংখ্যা **নিশ্চিত নই**                 |                                               |

> 🔑 **মূল ধারণা (Part 1-এর সাথে):** DR site = ভৌগোলিকভাবে আলাদা; **Hot/Warm site** ও **RTO/RPO** পরিকল্পনা; **Backup (3-2-1)** ও নিয়মিত **DR drill**।

### Bangladesh Bank-এর নিজস্ব DC/DR

| তথ্য                                                                                                                                                           | অবস্থা                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| একটি সরকারি tender-এ **DC (Motijheel, Dhaka)** ↔ **DRS (Rajshahi)** এবং **Near Data Center (Mirpur, Dhaka)** ↔ **DRS (Rajshahi)** protected link-এর উল্লেখ আছে | ⚠️ tender-এ প্রতিষ্ঠানের নাম স্পষ্ট ছিল না; BB-র HQ Motijheel-এ হওয়ায় **সম্ভবত BB-এর**, কিন্তু **নিশ্চিত নই** |
| BB-এর DC-র Tier মান, RTO/RPO, DR switchover-এর সুনির্দিষ্ট স্থাপনা                                                                                             | **নিশ্চিত নই**                                                                                                  |

## K3.2 ঐতিহাসিক পটভূমি: ২০১৬-র SWIFT cyber heist

- **ফেব্রুয়ারি ২০১৬:** হ্যাকাররা Bangladesh Bank-এর **SWIFT** credential ব্যবহার করে **Federal Reserve Bank of New York**-এ থাকা BB-এর reserve account থেকে জালিয়াতি payment instruction পাঠায়।
- প্রায় **৮১ মিলিয়ন ডলার** ফিলিপাইনের ব্যাংক-ব্যবস্থায় চলে যায় (বড় অংশ উদ্ধার হয়নি) — পরিমাণ সম্পর্কে সংখ্যাটি **সাধারণ সূত্রের গড় তথ্য**।
- **শিক্ষা:** শক্তিশালী network segmentation, SWIFT environment সুরক্ষা, MFA, monitoring, incident response — এই ঘটনা ব্যাংকিং ICT সুরক্ষা-নীতিকে প্রভাবিত করেছে।

---

# Section K4: Payment Systems

## K4.1 সারসংক্ষেপ (সময়রেখা)

| System             | পূর্ণ নাম                                     | চালু (সূত্র-নির্ভর)                                                      | প্রকৃতি                                                                       | ব্যবহার                            |
| ------------------ | --------------------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------- | ---------------------------------- |
| **BACH**           | Bangladesh Automated Clearing House           | **২০১০** ✅                                                              | দুই অংশ: **BACPS** (cheque) + **BEFTN** (EFT)                                 | ঐতিহ্যবাহী clearing                |
| **BACPS**          | Bangladesh Automated Cheque Processing System | ২০১০ ✅                                                                  | Cheque clearing (BACH-এর অংশ)                                                 | চেক                                |
| **BEFTN**          | Bangladesh Electronic Funds Transfer Network  | **২০১১** ✅                                                              | **Batch-ভিত্তিক** (real-time নয়) credit/debit EFT                            | বেতন, বিল, সরকারি/কর্পোরেট payment |
| **NPSB**           | National Payment Switch Bangladesh            | **২০১২** ✅                                                              | **Interoperable switch**: ATM, POS, IBFT (internet banking fund transfer), QR | কার্ড ও retail interoperability    |
| **BD-RTGS**        | Bangladesh Real-Time Gross Settlement         | **২৯ অক্টোবর ২০১৫** ✅                                                   | **Real-time gross** settlement, **high-value/time-critical**                  | আন্তঃব্যাংক বড় লেনদেন             |
| **Bangla QR**      | National interoperable QR standard            | Guideline **জানুয়ারি ২০২১** ✅                                          | একক জাতীয় QR মান                                                             | Merchant ও P2P payment             |
| **IDTP (Binimoy)** | Interoperable Digital Transaction Platform    | ২০২৪-এর মধ্যভাগে বিস্তার ✅ (আনুষ্ঠানিক চালুর সঠিক তারিখ **নিশ্চিত নই**) | Interoperable digital platform                                                | ব্যাংক ও MFS আন্তঃ-সংযোগ           |

> ⚠️ **BACH-এর বছর:** কোনো কোনো সূত্রে BB "২০০৮ সালে BACH স্থাপন" বলেছে (প্রস্তুতি/স্থাপন), আর **কার্যকরভাবে চালু ২০১০ সাল** বলা হয় অধিকাংশ সূত্রে। MCQ-তে বিকল্পে ২০১০ থাকলে সেটি ধরো।

### সাম্প্রতিক পরিবর্তন (সূত্র-নির্ভর)

| ঘটনা                             | তথ্য                                                                                                       |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Nikash-BEFTN**                 | ১২ নভেম্বর ২০২৩ থেকে BB-তৈরি সফটওয়্যার (Nikash-BEFTN) মূল BEFTN-এর জায়গায় ✅                            |
| **RTGS upgrade**                 | নভেম্বর ২০২৪-এ upgrade; ২৪/৭ real-time লেনদেনের লক্ষ্য ✅                                                  |
| **Bangla QR বাধ্যতামূলক**        | ১ জুলাই ২০২৬ থেকে সারাদেশে standardised interoperable Bangla QR বাধ্যতামূলক; proprietary QR প্রতিস্থাপন ✅ |
| **P2P Bangla QR**                | ১ নভেম্বর ২০২৬ থেকে চালু ✅                                                                                |
| **Instant Payment System (IPS)** | পরিকল্পনা/ঘোষণার কথা এসেছে; **চালুর অবস্থা নিশ্চিত নই**                                                    |

## K4.2 RTGS বনাম BEFTN বনাম NPSB (সবচেয়ে গুরুত্বপূর্ণ তুলনা)

| বিষয়        | **RTGS**                                    | **BEFTN**                           | **NPSB**                                            |
| ------------ | ------------------------------------------- | ----------------------------------- | --------------------------------------------------- |
| Settlement   | **Real-time, gross** (প্রতিটি লেনদেন আলাদা) | **Batch** (একসাথে জমা করে clearing) | Switch দিয়ে interoperable routing; settlement BB-এ |
| লেনদেনের মান | **High-value**                              | কম-মাঝারি, বেশি সংখ্যক              | Retail                                              |
| গতি          | **তাৎক্ষণিক**                               | ঘণ্টা-দিন                           | Channel-ভেদে প্রায় তাৎক্ষণিক                       |
| Channel      | আন্তঃব্যাংক/প্রাতিষ্ঠানিক                   | Payroll, বিল, কর                    | **ATM, POS, IBFT, QR**                              |
| উদাহরণ       | ব্যাংক-থেকে-ব্যাংক বড় অঙ্কের ফান্ড         | বেতন, লভ্যাংশ                       | অন্য ব্যাংকের ATM থেকে টাকা তোলা                    |

**Gross বনাম Net settlement (মূল ধারণা):**

- **Gross:** প্রতিটি লেনদেন আলাদাভাবে ও সম্পূর্ণ অঙ্কে settle (RTGS) — ঝুঁকি কম, liquidity বেশি লাগে।
- **Net:** অনেক লেনদেনের পারস্পরিক পাওনা-দেনা মিলিয়ে নিট অঙ্ক settle (batch/ACH ধরনের) — liquidity কম লাগে।

## K4.3 MFS (Mobile Financial Services)

- BB-এর নিয়ন্ত্রণাধীন; প্রধান providers: **bKash, Nagad, Rocket (DBBL), Upay** (সব তালিকা **নিশ্চিত নই**—নতুন entrant থাকতে পারে)।
- সেবা: Cash-in/Cash-out, P2P, bill payment, merchant payment, remittance, বেতন/ভাতা disbursement।
- MFS provider-রা BB-এর **ICT Security Guideline v4.0-এর আওতায়** (ওপরে উল্লিখিত) ✅।
- নিয়ন্ত্রক কাঠামো: **Bangladesh Mobile Financial Services Regulations (২০১৮)** — বছরটি **আমার জ্ঞান থেকে; সূত্রে যাচাই করিনি, নিশ্চিত নই**।
- **Data centre সংযোগ:** MFS provider-দেরও DC/DR, Tier মান, encryption, 2FA, fraud monitoring দরকার — কারণ কোটি কোটি লেনদেন real-time প্রক্রিয়া হয় (Part 1-এর HA/DR ধারণা এখানেই প্রযোজ্য)।

## K4.4 পরীক্ষার জন্য "Bangladesh + DC/Cloud" যোগসূত্র

| ধারণা (Part 1/2)             | Bangladesh প্রেক্ষাপট                                                                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tier IV**                  | National Data Centre, Kaliakoir                                                                                                                           |
| **DR site, different zone**  | BB নির্দেশনা: ব্যাংকের DRS ভিন্ন seismic zone/দূরত্বে (পুরনো: ≥10 km)                                                                                     |
| **RTO/RPO**                  | RTGS/NPSB-র মতো critical system-এ কম RTO/RPO দরকার                                                                                                        |
| **Hot site / Active-Active** | Core banking ও payment switch-এ প্রযোজ্য                                                                                                                  |
| **Community/Private cloud**  | সরকারি G-Cloud                                                                                                                                            |
| **Shared responsibility**    | Public cloud ব্যবহারে ব্যাংকের **data ও identity** দায়িত্ব থাকে; BB-এর outsourcing/cloud নির্দেশনা মানতে হয় (সুনির্দিষ্ট circular নম্বর **নিশ্চিত নই**) |
| **Data residency**           | সংবেদনশীল আর্থিক/সরকারি ডেটা দেশের ভেতরে রাখার প্রবণতা/নির্দেশনা; সুনির্দিষ্ট আইনি ধারা **নিশ্চিত নই**                                                    |

---

# ⚠️ Common Confusions & Exam Traps (Part 3)

| #   | Trap                         | সঠিক ধারণা                                                                                |
| --- | ---------------------------- | ----------------------------------------------------------------------------------------- |
| 1   | National Data Centre-এর Tier | Kaliakoir NDC = **Tier IV** (পুরনো BCC Agargaon DC = Tier III বলে উল্লেখিত)               |
| 2   | Tier IV availability         | **99.995%** (Tier III = 99.982%)                                                          |
| 3   | NDC অবস্থান                  | **Kaliakoir, Gazipur** (Bangabandhu Hi-Tech City)                                         |
| 4   | কে চালায়?                   | **BDCCL** পরিচালনা; **BCC** প্রকল্প বাস্তবায়নকারী                                        |
| 5   | RTGS vs BEFTN                | RTGS = real-time gross, high-value; BEFTN = **batch**                                     |
| 6   | NPSB                         | ATM, POS, IBFT, QR **interoperability**; settlement-এর নাম নয়, **switch**                |
| 7   | BACH-এর অংশ                  | **BACPS + BEFTN** (RTGS বা NPSB নয়)                                                      |
| 8   | RTGS চালু                    | **২০১৫**                                                                                  |
| 9   | DR site                      | production থেকে **আলাদা অঞ্চল** (পুরনো: ≥10 km radius; নতুন ব্যাখ্যা: ভিন্ন seismic zone) |
| 10  | ২০১৬ heist                   | **SWIFT** credential; Fed New York-এ BB-এর account                                        |
| 11  | Bangla QR                    | **একটি জাতীয় interoperable standard**, প্রতিটি ব্যাংকের আলাদা QR নয়                     |
| 12  | "সরকারি cloud"               | সাধারণত **Community/Private** model                                                       |

---

# 🧠 Quick Revision & Memory Tricks (Part 3)

### এক লাইনে

- **NDC** = **Kaliakoir + Tier IV + 99.995% + 2N + 2019 উদ্বোধন + BDCCL**।
- **Payment সময়রেখা:** **BACH ২০১০ → BEFTN ২০১১ → NPSB ২০১২ → RTGS ২০১৫ → Bangla QR guideline ২০২১**
- **BACH = BACPS (চেক) + BEFTN (EFT)**।
- **RTGS = বড় অঙ্ক + তাৎক্ষণিক; BEFTN = ব্যাচ; NPSB = ATM/POS/IBFT/QR।**
- **BB ICT Guideline:** v1.0 (২০০৫) → v3.0 (২০১৫) → v4.0 (২০২৩)।

### Mnemonics

- **"১০-১১-১২-১৫":** BACH-BEFTN-NPSB-RTGS (বছরের শেষ দুই অঙ্ক)।
- **"IV = সর্বোচ্চ ৯৯.৯৯৫":** NDC-তে **চার (IV)** আর **নয়-নয়-নয় পাঁচ**।
- **NPSB = "চারে ইন্টারঅপ":** **A**TM, **P**OS, **I**BFT, **Q**R → **APIQ**।

---

# 📝 Important MCQs (Part 3)

> **বণ্টন:** Easy ৫ (Q1–5) | Medium ৬ (Q6–11) | Tricky ৫ (Q12–16) | উত্তর: ক, খ, গ, ঘ প্রতিটি ৪টি করে

---

**Q1. (Easy)** বাংলাদেশের National Data Centre কোথায় অবস্থিত?
ক) Bangabandhu Hi-Tech City, Kaliakoir, Gazipur খ) Savar, Dhaka গ) Jashore ঘ) Chattogram EPZ

✅ **উত্তর: ক**
**ব্যাখ্যা:** NDC (IV Tier National Data Center) Kaliakoir-এর Bangabandhu Hi-Tech City-তে।
❌ খ, গ, ঘ) NDC-র অবস্থান নয় (Jashore-এ আলাদা Software Technology Park DC আছে বলে উল্লেখিত)।

---

**Q2. (Easy)** Kaliakoir-এর National Data Centre সাধারণত কোন Tier-এর বলে বর্ণিত ও Uptime Institute certified?
ক) Tier II খ) Tier IV গ) Tier I ঘ) Tier III

✅ **উত্তর: খ**
**ব্যাখ্যা:** সরকারি পোর্টাল ও অধিকাংশ প্রতিবেদনে "IV Tier National Data Center", availability 99.995%।
❌ ক, গ) নিম্নস্তর; ঘ) Tier III পুরনো BCC DC বা ভিন্ন সুবিধা সম্পর্কে উল্লেখিত — NDC সম্পর্কে নয়।

---

**Q3. (Easy)** বাংলাদেশে BD-RTGS আনুষ্ঠানিকভাবে কবে চালু হয়?
ক) ২০১০ খ) ২০১২ গ) ২০১৫ ঘ) ২০১৮

✅ **উত্তর: গ**
**ব্যাখ্যা:** ২৯ অক্টোবর ২০১৫-এ উদ্বোধন।
❌ ক) BACH; খ) NPSB; ঘ) ভুল সাল।

---

**Q4. (Easy)** NPSB-এর পূর্ণরূপ কী?
ক) National Payment Settlement Bureau খ) National Payment Standard Bangladesh গ) National Postal Switch Bank ঘ) National Payment Switch Bangladesh

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** NPSB = National Payment Switch Bangladesh।
❌ ক, খ, গ) বানানো/ভুল পূর্ণরূপ।

---

**Q5. (Easy)** উচ্চ-মূল্যের ও সময়-সংবেদনশীল আন্তঃব্যাংক লেনদেন কোন system-এ settle হয়?
ক) RTGS খ) BEFTN গ) NPSB ঘ) BACPS

✅ **উত্তর: ক**
**ব্যাখ্যা:** RTGS = real-time gross settlement, high-value।
❌ খ) batch EFT; গ) retail switch; ঘ) cheque processing।

---

**Q6. (Medium)** Bangladesh Bank-এর নির্দেশনা অনুযায়ী ব্যাংকের DR site কেমন হতে হবে?
ক) Production site-এর একই ভবনে খ) Production site থেকে ভিন্ন অবস্থানে (দূরত্ব/ভিন্ন seismic zone), যা production DC-কে replicate করে গ) কেবল cloud-এ ঘ) অবশ্যই বিদেশে

✅ **উত্তর: খ**
**ব্যাখ্যা:** DRS-এর উদ্দেশ্য একই বিপর্যয়ে দুটি site না হারানো।
❌ ক) একই ভবনে হলে বিপর্যয়ে উভয় যায়; গ, ঘ) বাধ্যতামূলক নয়।

---

**Q7. (Medium)** সাম্প্রতিক নিয়ন্ত্রক-ব্যাখ্যা অনুযায়ী বাংলাদেশে ব্যাংকের Data Centre-এর জন্য কমপক্ষে কোন Tier প্রত্যাশিত? ⚠️
ক) Tier I খ) Tier II গ) Tier III ঘ) Tier IV

✅ **উত্তর: গ**
**ব্যাখ্যা:** সূত্রে "at least Tier Three DC ও ভিন্ন zone-এ DRS" উল্লেখ আছে (সঠিক ধারা **নিশ্চিত নই**)।
❌ ক, খ) নিম্ন মান; ঘ) Tier IV বাধ্যতামূলক বলে সূত্র নেই।

---

**Q8. (Medium)** BEFTN-এর বৈশিষ্ট্য কোনটি?
ক) Real-time gross settlement খ) শুধু ATM লেনদেন গ) শুধু QR payment ঘ) Batch-ভিত্তিক electronic fund transfer (বেতন, বিল ইত্যাদি)

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** BEFTN BACH-এর EFT অংশ; লেনদেন জমা হয়ে batch-এ clear হয়।
❌ ক) RTGS; খ, গ) NPSB-এর channel।

---

**Q9. (Medium)** NPSB কোন কোন channel-এ interoperable লেনদেন সম্ভব করে?
ক) ATM, POS, IBFT ও QR খ) শুধু cheque গ) শুধু SWIFT ঘ) শুধু MFS cash-in

✅ **উত্তর: ক**
**ব্যাখ্যা:** NPSB retail interoperability-র জাতীয় switch।
❌ খ) BACPS; গ) SWIFT আন্তর্জাতিক messaging; ঘ) সীমিত/ভুল।

---

**Q10. (Medium)** BACH-এর দুটি অংশ কী কী?
ক) RTGS ও NPSB খ) BACPS ও BEFTN গ) IDTP ও MFS ঘ) QR ও POS

✅ **উত্তর: খ**
**ব্যাখ্যা:** BACH = Cheque processing (BACPS) + Electronic funds transfer (BEFTN)।
❌ ক, গ, ঘ) আলাদা system।

---

**Q11. (Medium)** Bangladesh Data Center Company Limited (BDCCL) প্রধানত কী পরিচালনা করে?
ক) BB-এর RTGS খ) NPSB গ) National Data Centre (Kaliakoir) ঘ) BTCL network

✅ **উত্তর: গ**
**ব্যাখ্যা:** BDCCL (২০২০ সালে নিবন্ধিত) NDC-র পরিচালক।
❌ ক, খ) Bangladesh Bank-এর; ঘ) ভিন্ন প্রতিষ্ঠান।

---

**Q12. (Tricky)** Bangladesh Bank-এর পুরনো ICT guideline-এ DR site production site থেকে ন্যূনতম কত দূরত্বে (radius) থাকার কথা বলা হয়েছিল?
ক) 1 km খ) 5 km গ) 50 km ঘ) 10 km

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** পুরনো প্রতিবেদনে ও অনেক ব্যাংকের DR RFP-তে ন্যূনতম **10 km radial distance** উল্লেখ।
❌ ক, খ) অনেক কাছে; গ) বাধ্যতামূলক বলে সূত্র নেই (বিশেষজ্ঞরা বেশি দূরত্ব/ভিন্ন seismic zone পছন্দ করেন)।

---

**Q13. (Tricky)** Tier IV National Data Centre-এর প্রত্যাশিত availability কত?
ক) 99.995% খ) 99.982% গ) 99.741% ঘ) 99.671%

✅ **উত্তর: ক**
**ব্যাখ্যা:** Tier IV = 99.995% (≈26.3 মিনিট/বছর downtime); NDC-র জন্য BDCCL একই মান উল্লেখ করেছে।
❌ খ) Tier III; গ) Tier II; ঘ) Tier I।

---

**Q14. (Tricky)** Bangla QR সম্পর্কে কোনটি সঠিক?
ক) প্রতিটি বেসরকারি ব্যাংকের নিজস্ব proprietary QR খ) Bangladesh Bank-নির্দেশিত একক জাতীয় interoperable QR standard, যা proprietary QR প্রতিস্থাপন করে গ) কেবল RTGS-এর অংশ ঘ) শুধু ATM-এ ব্যবহৃত

✅ **উত্তর: খ**
**ব্যাখ্যা:** Guideline জানুয়ারি ২০২১; ১ জুলাই ২০২৬ থেকে বাধ্যতামূলক standardised Bangla QR।
❌ ক) এর বিপরীত; গ, ঘ) ভুল।

---

**Q15. (Tricky)** RTGS ও BEFTN সম্পর্কে কোন বিবৃতিটি সঠিক?
ক) BEFTN real-time gross settlement করে খ) RTGS batch-net প্রক্রিয়া ব্যবহার করে গ) RTGS-এ প্রতিটি লেনদেন আলাদাভাবে ও তাৎক্ষণিক settle হয়; BEFTN batch-ভিত্তিক ঘ) দুটোই শুধু ATM-ভিত্তিক

✅ **উত্তর: গ**
**ব্যাখ্যা:** Gross = পৃথক ও সম্পূর্ণ অঙ্কে settlement; BEFTN batch clearing।
❌ ক, খ) উল্টো; ঘ) ATM-ভিত্তিক নয়।

---

**Q16. (Tricky)** ২০১৬ সালে Bangladesh Bank-এর reserve থেকে অর্থ চুরির cyber ঘটনায় কোন আন্তর্জাতিক messaging network-এর credential অপব্যবহৃত হয়?
ক) NPSB খ) RTGS গ) BEFTN ঘ) SWIFT

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** জালিয়াতি SWIFT instruction পাঠানো হয়েছিল Federal Reserve Bank of New York-এ রাখা BB-এর account-এর বিরুদ্ধে।
❌ ক, খ, গ) দেশীয় payment system; ঘটনার মাধ্যম নয়।

---

## 🔗 যাচাইয়ের জন্য প্রধান সূত্র (নিজে মিলিয়ে নিতে)

- BDCCL সরকারি পোর্টাল (bdccl.portal.gov.bd) — NDC-র Tier ও uptime
- Dhaka Tribune / Daily Star / Financial Express / TBS News / UNB — NDC উদ্বোধন, BB DR নির্দেশনা, payment system সময়রেখা, Bangla QR
- Bangladesh Bank Guideline on ICT Security (v3.0 ২০১৫; v4.0 ২০২৩)
- China AidData প্রকল্প-বিবরণ — NDC-র অর্থায়ন

> **চূড়ান্ত পরামর্শ:** "নিশ্চিত নই" ও ⚠️ চিহ্নিত অংশগুলো পরীক্ষার আগে Bangladesh Bank-এর সর্বশেষ circular/guideline ও BCC/BDCCL-এর অফিসিয়াল সাইটে একবার মিলিয়ে নিও।

---

_সম্পূর্ণ Chapter সমাপ্ত। মোট MCQ: Part 1 (20) + Part 2 (20) + Part 3 (16) = 56টি।_
