# ch08-Banking Technology - Part 2

# 💳 Banking Technology — Part 2: Cards, Security ও Cross-border Payment

> **তথ্য যাচাইয়ের তারিখ:** 6 December 2026
> **চিহ্ন:** ⚠️ = মতভেদ, ব্যতিক্রম বা পরিবর্তনশীল তথ্য

---

## 6. Payment Cards

### 6.1 Debit vs Credit vs Prepaid

| বিষয়        | Debit Card         | Credit Card                    | Prepaid Card                    |
| ------------ | ------------------ | ------------------------------ | ------------------------------- |
| অর্থের উৎস   | নিজের Bank Account | Bank-এর দেওয়া Credit Limit    | আগে Load করা অর্থ               |
| Bank Account | লাগে               | Payment-এর জন্য Credit Account | বাধ্যতামূলক নয় (Issuer-নির্ভর) |
| সুদ          | সাধারণত নেই        | Due সময়মতো পুরো না দিলে       | নেই                             |
| মডেল         | **Pay now**        | **Pay later**                  | **Pay before**                  |

**অন্যান্য:** **Charge Card** (মাস শেষে পুরো বিল দিতে হয়), **Virtual Card** (শুধু Digital Number), **Co-branded Card**, **Dual-currency Card**।

**Credit Card Terms:** Billing Cycle, Statement Date, Due Date, Minimum Due, Interest-free Period, Cash Advance (সাধারণত Interest-free সুবিধা পায় না)।

### 6.2 Card Number (PAN) Structure

> **PAN (Primary Account Number):** The card number that identifies the issuer and the cardholder account.

```text
| IIN / BIN (প্রথম 6 বা 8 digit) | Account identifier | Check digit (শেষ 1) |
  প্রথম digit = MII (Major Industry Identifier)
```

- মান: **ISO/IEC 7812**; PAN সর্বোচ্চ **19 digit**।
- Check digit যাচাই হয় **Luhn Algorithm (Mod 10)** দিয়ে।

| শুরু             | Network                     |
| ---------------- | --------------------------- |
| 4                | Visa                        |
| 51–55, 2221–2720 | Mastercard                  |
| 34, 37           | American Express (15 digit) |
| 62               | UnionPay                    |
| 35               | JCB                         |

### 6.3 Luhn Algorithm — Step by Step

1. ডান দিক থেকে **প্রতি দ্বিতীয় digit** দ্বিগুণ করুন (check digit বাদ দিয়ে তার বাম পাশ থেকে শুরু)।
2. দ্বিগুণ ফল 9-এর বেশি হলে 9 বিয়োগ করুন।
3. সব যোগ করুন।
4. যোগফল **10 দিয়ে বিভাজ্য** হলে Valid।

**উদাহরণ:** `7992739871 3`

```text
Digit     : 7  9  9  2  7  3  9  8  7  1  | 3
Double?   : -  ×  -  ×  -  ×  -  ×  -  ×  | -
Result    : 7  9  9  4  7  6  9  7  7  2  | 3
Sum = 7+9+9+4+7+6+9+7+7+2+3 = 70 → 70 mod 10 = 0 ✅ Valid
```

⚠️ Luhn শুধু **টাইপিং ভুল** ধরে; Card আসল কিনা বা Balance আছে কিনা বলে না। এটি Encryption নয়।

### 6.4 CVV, PIN, OTP

| বিষয়          | CVV/CVC                                     | PIN                | OTP             |
| -------------- | ------------------------------------------- | ------------------ | --------------- |
| কোথায়         | Card-এ ছাপা (CVV2)                          | গ্রাহক মনে রাখেন   | SMS/App-এ আসে   |
| স্থায়িত্ব     | Card-এর মেয়াদ পর্যন্ত (Dynamic CVV ব্যতীত) | বদল না করা পর্যন্ত | একবার/অল্প সময় |
| প্রধান ব্যবহার | **Card-Not-Present**                        | ATM, POS           | Online যাচাই    |

> **PCI DSS:** Authorization-এর পরে **CVV, PIN/PIN block ও Full track data সংরক্ষণ করা নিষিদ্ধ** (Encrypted হলেও)। ব্যতিক্রম: Issuer-এর বৈধ ব্যবসায়িক প্রয়োজন।

---

## 7. Terminals ও Card Technology

### 7.1 ATM, POS, mPOS, CRM

| Device              | কাজ                                                         |
| ------------------- | ----------------------------------------------------------- |
| **ATM**             | Cash withdrawal, Balance, Transfer                          |
| **CDM**             | Cash Deposit Machine                                        |
| **CRM**             | Cash **Recycling** Machine: জমা নেওয়া টাকাই আবার তোলা যায় |
| **POS**             | Merchant-এ Card Payment                                     |
| **mPOS**            | Smartphone/Tablet-যুক্ত ছোট Reader                          |
| **SoftPOS**         | Phone-ই NFC Terminal                                        |
| **White Label ATM** | Non-bank প্রতিষ্ঠান পরিচালিত ATM                            |

### 7.2 Magnetic Stripe vs EMV Chip

> **EMV:** Europay, Mastercard, Visa — chip-based payment card standard.

| বিষয়             | Magnetic Stripe | EMV Chip                                   |
| ----------------- | --------------- | ------------------------------------------ |
| Data              | **Static**      | প্রতি Transaction-এ **Dynamic Cryptogram** |
| Cloning/Skimming  | সহজ             | অনেক কঠিন                                  |
| Processing ক্ষমতা | নেই             | Microprocessor আছে                         |

- Chip Data Authentication: **SDA** (Static), **DDA** (Dynamic), **CDA** (Combined)। SDA সবচেয়ে দুর্বল।
- Online Authorization-এর Cryptogram: **ARQC**।
- **Chip-and-PIN** vs **Chip-and-Signature**।

⚠️ EMV প্রধানত **Card-present** জালিয়াতি কমায়; Online (CNP) জালিয়াতি ঠেকাতে 3-D Secure ও Tokenization লাগে।

### 7.3 Contactless: NFC, RFID, QR

| বিষয়   | NFC                    | RFID                    | QR                      |
| ------- | ---------------------- | ----------------------- | ----------------------- |
| মাধ্যম  | Radio, **13.56 MHz**   | LF/HF/UHF বিভিন্ন Band  | Optical (Camera)        |
| দূরত্ব  | প্রায় 4 cm (খুব কাছে) | কয়েক cm থেকে বহু meter | Camera যতদূর পড়তে পারে |
| যোগাযোগ | **Two-way** সম্ভব      | সাধারণত Tag → Reader    | One-way পড়া            |

- NFC হলো HF RFID-এর একটি বিশেষ রূপ। Contactless Card মান: **ISO/IEC 14443**; Contact Chip: **ISO/IEC 7816**।
- NFC Mode: **Card Emulation, Reader/Writer, Peer-to-Peer**।

| Static QR                               | Dynamic QR                             |
| --------------------------------------- | -------------------------------------- |
| একটিই স্থায়ী Code, গ্রাহক Amount লেখেন | প্রতি Transaction-এ নতুন, Amount যুক্ত |

---

## 8. Card Security

### 8.1 Tokenization vs Encryption vs Hashing

| বিষয়           | Tokenization                                              | Encryption           | Hashing                    |
| --------------- | --------------------------------------------------------- | -------------------- | -------------------------- |
| কী করে          | আসল Data-র বদলে **Surrogate value**                       | Key দিয়ে Ciphertext | নির্দিষ্ট দৈর্ঘ্যের Digest |
| ফেরত পাওয়া     | **Token Vault/নিয়ন্ত্রিত Service** দিয়ে                 | সঠিক Key দিয়ে       | **যায় না (One-way)**      |
| গাণিতিক সম্পর্ক | সাধারণত নেই ⚠️ (Vaultless পদ্ধতিতে Algorithm ব্যবহৃত হয়) | আছে                  | আছে                        |
| উদাহরণ          | Mobile Wallet-এ Card                                      | TLS, AES             | SHA-256                    |

### 8.2 3-D Secure (3DS)

> **3-D Secure:** An authentication protocol for card-not-present (online) transactions.

**Three Domains:**

1. **Issuer Domain**
2. **Acquirer Domain** (Merchant সহ)
3. **Interoperability Domain** (Card Network)

```text
Customer → Merchant (3DS Server) → Directory Server → Issuer (ACS)
                                       ↓
              Low risk: Frictionless  |  High risk: Challenge (OTP/Biometric)
```

- Brand নাম: Visa Secure (আগে Verified by Visa), Mastercard Identity Check।
- নতুন Version: **EMV 3-D Secure (2.x)**।

### 8.3 PCI DSS

> **PCI DSS:** Payment Card Industry Data Security Standard — security requirements for entities that **store, process or transmit** cardholder data.

- পরিচালনা: **PCI SSC** (2006; প্রতিষ্ঠাতা: Visa, Mastercard, American Express, Discover, JCB)।
- বর্তমান Version: **v4.0.1** (পরবর্তী Revision-এর কাজ চলমান)।
- এটি **Industry Standard, আইন নয়**; Contract-এর মাধ্যমে প্রয়োগ হয়।

| Goal                     | Requirement                                                            |
| ------------------------ | ---------------------------------------------------------------------- |
| Secure network ও systems | 1. Network security controls · 2. Secure configurations                |
| Account data protect     | 3. Stored data protect · 4. Transmission-এ strong cryptography         |
| Vulnerability management | 5. Malware থেকে সুরক্ষা · 6. Secure systems ও software                 |
| Access control           | 7. Need-to-know · 8. User identify ও authenticate · 9. Physical access |
| Monitor ও test           | 10. Log ও monitor · 11. নিয়মিত security test                          |
| Security policy          | 12. Organizational policy                                              |

**মনে রাখুন:** **6 Goals, 12 Requirements**।

⚠️ **PCI DSS** (পুরো পরিবেশ) ≠ **PA-DSS** (পুরোনো application standard, বাতিল) ≠ **PCI PTS** (PIN device)।

### 8.4 Card ও Payment Fraud

| Fraud                  | পদ্ধতি                             | প্রতিকার                    |
| ---------------------- | ---------------------------------- | --------------------------- |
| **Skimming**           | Reader বসিয়ে Stripe Data চুরি     | EMV, Anti-skimming          |
| **Shimming**           | Chip Slot-এ পাতলা Device           | Terminal পরীক্ষা, CVV যাচাই |
| **Phishing**           | ভুয়া Email/Website                | সচেতনতা, MFA                |
| **Vishing / Smishing** | Voice call / SMS                   | OTP/PIN কাউকে না বলা        |
| **SIM Swap**           | Number দখল করে OTP নেওয়া          | SIM যাচাই, App-based OTP    |
| **CNP Fraud**          | Card ছাড়া Online ব্যবহার          | 3DS                         |
| **Card Trapping**      | ATM-এ Card আটকানো                  | নজরদারি                     |
| **Jackpotting**        | Malware দিয়ে ATM থেকে নগদ বের করা | Hardening, Disk encryption  |

---

## 9. Card Transaction Flow

### 9.1 Four-Party Model

| পক্ষ                | ভূমিকা                                                                        |
| ------------------- | ----------------------------------------------------------------------------- |
| **Cardholder**      | গ্রাহক                                                                        |
| **Merchant**        | বিক্রেতা                                                                      |
| **Issuer**          | **Cardholder-এর** Bank, Card দেয়                                             |
| **Acquirer**        | **Merchant-এর** Bank, Payment গ্রহণ করায়                                     |
| Card Network/Scheme | Visa, Mastercard, TakaPay: Rule ও Routing (এটিকে "চার পক্ষ"-এর বাইরে ধরা হয়) |

```text
Authorization:
Cardholder → Merchant/POS → Acquirer → Network → Issuer
                                        Approve/Decline ফেরত একই পথে
Clearing   : Transaction detail বিনিময় ও হিসাব
Settlement : Issuer → (Network) → Acquirer → Merchant
```

- **Three-party (Closed-loop):** একই প্রতিষ্ঠান Issuer ও Acquirer (ঐতিহ্যগত American Express)।
- **MDR (Merchant Discount Rate):** Merchant থেকে কাটা মোট Fee।
- **Interchange Fee:** সাধারণত **Acquirer → Issuer**।
- **On-us:** Issuer ও Acquirer একই; **Off-us:** ভিন্ন।
- **Chargeback:** Dispute-এ Transaction-এর অর্থ ফেরত নেওয়ার প্রক্রিয়া। **Refund** Merchant নিজে দেয়।

**MDR Calculation:** বিক্রি Tk 5,000, MDR 1.5% হলে:

```text
Fee            = 5,000 × 0.015 = 75
Merchant পাবে  = 5,000 − 75    = 4,925
```

---

## 10. SWIFT ও Messaging Standards

### 10.1 SWIFT

> **SWIFT:** Society for Worldwide Interbank Financial Telecommunication.

- প্রতিষ্ঠা **1973**; সদরদপ্তর **Belgium (La Hulpe)**; Member-owned Cooperative।
- **SWIFT শুধু Secure Messaging করে; অর্থ রাখে না, Settlement করে না।** 🔥

### 10.2 BIC / SWIFT Code (ISO 9362)

```text
A B C D   B D   D H   X X X
└─Bank─┘ Country Location Branch (optional)
   4        2       2        3
```

দৈর্ঘ্য **8 অথবা 11** character; `XXX` সাধারণত Head/Primary Office। (উদাহরণটি কাল্পনিক।)

### 10.3 MT vs MX

| বিষয়    | MT                        | MX                  |
| -------- | ------------------------- | ------------------- |
| Format   | Text, নির্দিষ্ট Field Tag | **XML**-ভিত্তিক     |
| Standard | SWIFT নিজস্ব              | **ISO 20022**       |
| Data     | সীমিত                     | সমৃদ্ধ ও Structured |

| MT        | কাজ                             | কাছাকাছি MX                  |
| --------- | ------------------------------- | ---------------------------- |
| **MT103** | Single Customer Credit Transfer | `pacs.008`                   |
| **MT202** | Financial Institution Transfer  | `pacs.009`                   |
| **MT940** | Customer Statement              | `camt.053`                   |
| **MT700** | Documentary Credit (L/C) Issue  | (Trade; আলাদা `tsrv` পরিবার) |

**MT Category:** 1xx = Customer Payment, 2xx = FI Transfer, 7xx = L/C ও Guarantee, 9xx = Cash Management।

### 10.4 ISO 20022

| Prefix   | অর্থ                                               | উদাহরণ                                                           |
| -------- | -------------------------------------------------- | ---------------------------------------------------------------- |
| **pain** | Payment **Initiation** (Customer → Bank)           | `pain.001` Credit Transfer Initiation                            |
| **pacs** | Payments **Clearing and Settlement** (Bank ↔ Bank) | `pacs.008`, `pacs.009`, `pacs.002` (Status), `pacs.004` (Return) |
| **camt** | **Cash Management**                                | `camt.053` Statement                                             |
| **acmt** | Account Management                                 | Account opening                                                  |

- Cross-border Payment Instruction-এ SWIFT-এর **MT/MX Coexistence শেষ হয় November 2025**-এ।
- ⚠️ এর মানে **সব MT বাতিল নয়**; Trade Finance (MT7xx)-এর মতো অনেক শ্রেণি এখনও ব্যবহৃত।

### 10.5 ISO 8583 vs ISO 20022

| ISO 8583                               | ISO 20022                               |
| -------------------------------------- | --------------------------------------- |
| **Card** Transaction Message (ATM/POS) | Financial Messaging-এর বিস্তৃত Standard |
| MTI + Bitmap + Data Elements           | XML/অন্যান্য Syntax, Data Model         |

### 10.6 SWIFT gpi

**Global Payments Innovation:** দ্রুততর Cross-border Payment, Fee-র স্বচ্ছতা ও End-to-end Tracking; Tracking ID হলো **UETR** (36-character)।

---

## 11. Correspondent Banking, Cross-border ও Remittance

### 11.1 Correspondent Banking

এক Bank অন্য দেশের Bank-এর হয়ে Payment, FX ইত্যাদি সেবা দেয়।

```text
Sender → Sender's Bank → (Correspondent/Intermediary) → Beneficiary's Bank → Receiver
         SWIFT = বার্তা;  Account debit/credit = অর্থের নিষ্পত্তি
```

### 11.2 Nostro, Vostro, Loro 🔥

ধরুন **Bangladesh-এর Bank A** একটি **USD Account** রাখে **New York-এর Bank B**-তে।

| Term       | কার দৃষ্টিতে  | অর্থ                                                         |
| ---------- | ------------- | ------------------------------------------------------------ |
| **Nostro** | Bank A        | "**Our** money with you" (সাধারণত Foreign Currency)          |
| **Vostro** | Bank B        | "**Your** money with us" (সাধারণত Local Currency, এখানে USD) |
| **Loro**   | তৃতীয় Bank C | "**Their** account with you"                                 |

একই Account, দৃষ্টিকোণ ভেদে নাম আলাদা। **Mirror Account:** Nostro-র হিসাব Bank A নিজের Book-এ রাখে।

### 11.3 IBAN, BIC, Routing Number

| Code                    | কী শনাক্ত করে                       | দৈর্ঘ্য                        |
| ----------------------- | ----------------------------------- | ------------------------------ |
| **BIC/SWIFT**           | **Bank** (International)            | 8/11                           |
| **IBAN** (ISO 13616)    | **Account** (International)         | সর্বোচ্চ **34**; দেশভেদে ভিন্ন |
| **Routing Number (BD)** | Bank **Branch** (Domestic clearing) | **9 digit**                    |

⚠️ বাংলাদেশ IBAN ব্যবহার করে না।

### 11.4 International Payment Systems

| System      | দেশ/অঞ্চল | ধরন                                 |
| ----------- | --------- | ----------------------------------- |
| Fedwire     | USA       | RTGS                                |
| FedNow      | USA       | Instant                             |
| CHIPS       | USA       | Private large-value, Netting-সমৃদ্ধ |
| CHAPS       | UK        | RTGS                                |
| TARGET (T2) | Euro area | RTGS                                |
| UPI         | India     | Instant                             |
| PIX         | Brazil    | Instant                             |

**ACU (Asian Clearing Union):** 1974-এ প্রতিষ্ঠিত, সদরদপ্তর **Tehran**; সদস্য Central Bank-দের মধ্যে Multilateral Net Settlement; **Bangladesh সদস্য**।

### 11.5 Remittance

| Channel              | বৈশিষ্ট্য                                                 |
| -------------------- | --------------------------------------------------------- |
| Bank (SWIFT)         | Formal, Traceable                                         |
| Exchange House / MTO | Western Union, MoneyGram                                  |
| MFS Wallet           | Direct-to-wallet                                          |
| **Hundi / Hawala**   | **Informal ও অবৈধ**; Record থাকে না, রিজার্ভে অর্থ আসে না |

- 2025 পঞ্জিকা বছরে Remittance প্রবাহ **USD 32 billion-এর বেশি** (BB Payment Systems Report 2025)।
- ⚠️ সরকারি নগদ প্রণোদনার বর্তমান হার **নিশ্চিত নই**।

### 11.6 AML/CFT

**Money Laundering-এর 3 ধাপ:**

```text
Placement (অর্থ ব্যবস্থায় ঢোকানো) → Layering (লেনদেনের জাল) → Integration (বৈধ রূপে ফেরত)
```

| বিষয়           | তথ্য                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------ |
| আইন             | Money Laundering Prevention Act, **2012**; Anti-Terrorism Act, **2009**                                      |
| FIU             | **BFIU**                                                                                                     |
| আন্তর্জাতিক মান | **FATF** Recommendations                                                                                     |
| **CTR**         | Cash Transaction Report: নির্ধারিত সীমার (বাংলাদেশে সাধারণত Tk 10 lakh) নগদ লেনদেন ⚠️ সর্বশেষ Circular দেখুন |
| **STR/SAR**     | সন্দেহজনক লেনদেন, **অঙ্ক যাই হোক**                                                                           |
| CDD / EDD       | সাধারণ / উচ্চ-ঝুঁকির বাড়তি যাচাই                                                                            |

**Structuring (Smurfing):** Reporting সীমা এড়াতে অর্থ ছোট ভাগ করা।

---

## ⚠️ Common Confusions & Exam Traps

1. **Issuer = Cardholder-এর Bank; Acquirer = Merchant-এর Bank।**
2. **SWIFT অর্থ পাঠায় না, বার্তা পাঠায়।**
3. **Tokenization ≠ Encryption।**
4. **EMV → Card-present; 3DS → Card-not-present।**
5. **BIC bank চেনায়, IBAN account চেনায়।**
6. **ISO 8583 = Card; ISO 20022 = বিস্তৃত Financial Message; ISO 27001 = ISMS।**
7. **pain = Customer থেকে initiation; pacs = Bank-to-bank; camt = Reporting/Cash management।**
8. **Nostro আমার টাকা অন্যের কাছে; Vostro অন্যের টাকা আমার কাছে।**
9. **Authorization হলেই Settlement হয়ে যায় না।**

---

## 📝 MCQ — Part 2

**Q1. [Easy] Which bank issues the card to a cardholder?**

- ক) Issuer bank
- খ) Acquirer bank
- গ) Correspondent bank
- ঘ) Central bank

✅ **উত্তর: ক**
❌ খ: Merchant-এর Bank; গ: অন্য Bank-এর হয়ে সেবা; ঘ: Card দেয় না।

**Q2. [Easy] EMV stands for:**

- ক) Electronic Money Value
- খ) Europay, Mastercard, Visa
- গ) Encrypted Merchant Verification
- ঘ) European Monetary Value

✅ **উত্তর: খ**
❌ ক, গ, ঘ: বানানো পূর্ণরূপ।

**Q3. [Easy] SWIFT primarily provides:**

- ক) Final settlement of funds
- খ) Credit rating
- গ) Secure financial messaging
- ঘ) Card issuing

✅ **উত্তর: গ**
❌ ক: Settlement হয় Account/RTGS-এ; খ: Rating agency; ঘ: Issuer-এর কাজ।

**Q4. [Easy] Our bank's foreign currency account maintained with a bank abroad is called:**

- ক) Vostro
- খ) Loro
- গ) Escrow
- ঘ) Nostro

✅ **উত্তর: ঘ**
❌ ক: অপর Bank-এর দৃষ্টি; খ: তৃতীয় পক্ষ; গ: শর্তাধীন Account।

**Q5. [Easy] The Luhn algorithm is used to:**

- ক) validate the check digit of a card number
- খ) encrypt the PIN
- গ) generate an OTP
- ঘ) authorize available balance

✅ **উত্তর: ক**
❌ খ: Encryption নয়; গ: HOTP/TOTP; ঘ: Issuer করে।

**Q6. [Medium] Which protocol adds cardholder authentication to online card payments?**

- ক) EMV contact chip
- খ) 3-D Secure
- গ) ISO 7816
- ঘ) MICR

✅ **উত্তর: খ**
❌ ক: Card-present; গ: Chip Card মান; ঘ: Cheque।

**Q7. [Medium] How many principal requirements does PCI DSS have?**

- ক) 6
- খ) 10
- গ) 12
- ঘ) 14

✅ **উত্তর: গ**
❌ ক: Goal সংখ্যা; খ, ঘ: ভুল।

**Q8. [Medium] The length of a BIC is:**

- ক) 9 or 12
- খ) 16 or 19
- গ) 6 or 8
- ঘ) 8 or 11

✅ **উত্তর: ঘ**
❌ ক: 9 হলো BD Routing; খ: PAN-এর প্রচলিত/সর্বোচ্চ দৈর্ঘ্য; গ: BIN।

**Q9. [Medium] Which ISO 20022 message is used for an FI-to-FI customer credit transfer?**

- ক) pacs.008
- খ) pain.001
- গ) camt.053
- ঘ) pacs.002

✅ **উত্তর: ক**
❌ খ: Customer-initiated; গ: Statement; ঘ: Status report।

**Q10. [Medium] Replacing a PAN with a surrogate value that has no exploitable meaning is:**

- ক) Hashing
- খ) Tokenization
- গ) Steganography
- ঘ) Compression

✅ **উত্তর: খ**
❌ ক: One-way digest; গ: Data লুকানো; ঘ: আকার কমানো।

**Q11. [Medium] NFC operates at:**

- ক) 125 kHz
- খ) 2.4 GHz
- গ) 13.56 MHz
- ঘ) 900 MHz

✅ **উত্তর: গ**
❌ ক: LF RFID; খ: Wi-Fi/Bluetooth; ঘ: UHF/GSM অঞ্চল।

**Q12. [Medium] In money laundering, creating complex transactions to hide the source is:**

- ক) Placement
- খ) Integration
- গ) Structuring only
- ঘ) Layering

✅ **উত্তর: ঘ**
❌ ক: প্রথম প্রবেশ; খ: বৈধ রূপে ফেরত; গ: সীমা এড়ানোর কৌশল।

**Q13. [Tricky] After authorization, which data may a merchant retain if properly protected?**

- ক) PAN
- খ) CVV2
- গ) PIN block
- ঘ) Full track data

✅ **উত্তর: ক** — প্রয়োজনে PAN অপাঠযোগ্য করে রাখা যায়।
❌ খ, গ, ঘ: Sensitive Authentication Data; সংরক্ষণ নিষিদ্ধ।

**Q14. [Tricky] Bank X in Dhaka keeps a USD account with Bank Y in New York. From Bank Y's view it is:**

- ক) Nostro
- খ) Vostro
- গ) Loro
- ঘ) Mirror

✅ **উত্তর: খ**
❌ ক: Bank X-এর দৃষ্টি; গ: তৃতীয় Bank-এর উল্লেখ; ঘ: Bank X-এর Book-এর ছায়া হিসাব।

**Q15. [Tricky] Which statement about EMV chip cards is correct?**

- ক) They eliminate all online card fraud
- খ) They store data only on a magnetic stripe
- গ) They generate transaction-specific cryptograms that hinder counterfeit use
- ঘ) They replace the issuer's authorization

✅ **উত্তর: গ**
❌ ক: CNP fraud থাকে; খ: Chip আছে; ঘ: Authorization তবুও লাগে।

**Q16. [Tricky] A sale of Tk 8,000 has MDR 1.25%. The merchant receives:**

- ক) Tk 7,990
- খ) Tk 8,100
- গ) Tk 7,875
- ঘ) Tk 7,900

✅ **উত্তর: ঘ** — 8,000 × 0.0125 = 100; 8,000 − 100 = 7,900।
❌ ক: 10 কাটা; খ: Fee যোগ করা; গ: 125 কাটা।

**Q17. [Tricky] Which is NOT identified by an IBAN or its structure?**

- ক) The real-time available balance
- খ) Country code
- গ) Check digits
- ঘ) Basic bank account number

✅ **উত্তর: ক**
❌ খ, গ, ঘ: IBAN-এর অংশ।

**Q18. [Tricky] A suspicious transaction of a very small amount should be:**

- ক) ignored because it is below the CTR limit
- খ) reported as a suspicious transaction
- গ) reported only after one year
- ঘ) reported only to the card network

✅ **উত্তর: খ** — STR অঙ্কের ওপর নির্ভর করে না।
❌ ক: CTR সীমা STR-এ প্রযোজ্য নয়; গ: বিলম্ব নয়; ঘ: Authority হলো BFIU।

---

## ⚡ Quick Revision & Memory Tricks

- **I-Issuer = "I have the card"; Acquirer = merchant-এর পক্ষে "acquire"।**
- **BIC: 4-2-2-3** (Bank, Country, Location, Branch)।
- **pain → pacs → camt:** শুরু → নিষ্পত্তি → রিপোর্ট।
- **PCI DSS: 6 goals, 12 requirements।**
- **N-V-L:** Nostro = ours, Vostro = yours, Loro = theirs।
- **PLI:** Placement → Layering → Integration।
- **NFC:** 13.56 MHz, ~4 cm।

➡️ **পরবর্তী:** Part 3 — Digital ও Open Banking, Regulation, Reserve Heist
