# ch08-Banking Technology - Part 4

# ⛓️ Banking Technology — Part 4: Blockchain, CBDC, AI ও Financial Inclusion

> **তথ্য যাচাইয়ের তারিখ:** 6 December 2026
> **চিহ্ন:** ⚠️ = মতভেদ, ব্যতিক্রম বা পরিবর্তনশীল তথ্য

---

## 18. Blockchain Fundamentals

### 18.1 Definition

> **Blockchain:** A distributed, append-only ledger in which records are grouped into blocks and linked using cryptographic hashes.

**DLT vs Blockchain:** সব Blockchain হলো DLT, কিন্তু **সব DLT Blockchain নয়**।

### 18.2 Block Structure

```text
┌── Block N-1 ──┐     ┌──────── Block N ─────────┐
│ Header        │     │ Header                   │
│  Hash = H1    │◄────│  Previous block hash = H1│
│ Transactions  │     │  Merkle root             │
└───────────────┘     │  Timestamp               │
                      │  Difficulty target       │
                      │  Nonce, Version          │
                      │ Transactions             │
                      └──────────────────────────┘
```

- প্রথম Block: **Genesis Block**।
- কোনো পুরোনো Transaction বদলালে তার Hash বদলায়, ফলে পরের Link ভেঙে যায়।
- Blockchain **Tamper-evident/Tamper-resistant**; "কখনোই বদলানো অসম্ভব" বলা ঠিক নয়।

### 18.3 Cryptographic Hash Properties

| Property                    | অর্থ                                                   |
| --------------------------- | ------------------------------------------------------ |
| Deterministic               | একই Input → একই Output                                 |
| Fixed length                | **SHA-256 → 256 bit = 64 hex character**               |
| Pre-image resistance        | Hash থেকে Input বের করা অবাস্তব রকম কঠিন               |
| Second pre-image resistance | নির্দিষ্ট Input-এর সমান Hash-এর অন্য Input পাওয়া কঠিন |
| Collision resistance        | যেকোনো দুটি ভিন্ন Input-এর সমান Hash পাওয়া কঠিন       |
| Avalanche effect            | সামান্য বদলে Output অনেক বদলায়                        |

### 18.4 Merkle Tree

```text
              Root = H(H12 + H34)
             /                    \
     H12 = H(H1+H2)         H34 = H(H3+H4)
       /      \                /      \
     H1       H2             H3       H4
     Tx1      Tx2            Tx3      Tx4
```

- দ্রুত যাচাই: **n** Transaction-এ Proof-এ লাগে প্রায় **log₂n** Hash।

```text
n = 8    → log₂8    = 3  hashes
n = 1024 → log₂1024 = 10 hashes
```

### 18.5 Public vs Private vs Consortium

| বিষয়      | Public                      | Private                               | Consortium                  |
| ---------- | --------------------------- | ------------------------------------- | --------------------------- |
| যোগ দেওয়া | যে কেউ (**Permissionless**) | অনুমতি লাগে                           | নির্বাচিত একাধিক প্রতিষ্ঠান |
| নিয়ন্ত্রণ | Decentralized               | একটি প্রতিষ্ঠান                       | যৌথ                         |
| গতি        | তুলনামূলক ধীর               | দ্রুত                                 | দ্রুত                       |
| Consensus  | PoW, PoS                    | PBFT/Raft ইত্যাদি                     | PBFT ধরনের                  |
| উদাহরণ     | Bitcoin, Ethereum           | অভ্যন্তরীণ Hyperledger Fabric network | R3 Corda-ভিত্তিক ব্যাংক জোট |

⚠️ কিছু বই Consortium-কে Private/Permissioned-এর উপধরন ধরে।

---

## 19. Consensus ও Smart Contract

### 19.1 Consensus

> **Consensus:** The method by which distributed nodes agree on the valid state of the ledger.

| বিষয়              | PoW                     | PoS                                            |
| ------------------ | ----------------------- | ---------------------------------------------- |
| Block তৈরির অধিকার | **Computational work**  | **Stake** (জামানত রাখা Coin) অনুযায়ী নির্বাচন |
| অংশগ্রহণকারী       | Miner                   | Validator                                      |
| শক্তি খরচ          | **খুব বেশি**            | অনেক কম                                        |
| শাস্তি             | অপচয় হওয়া বিদ্যুৎ/খরচ | **Slashing**                                   |
| উদাহরণ             | Bitcoin                 | Ethereum (**The Merge, September 2022** থেকে)  |

| অন্য পদ্ধতি         | মূল ধারণা                                             |
| ------------------- | ----------------------------------------------------- |
| **DPoS**            | ভোটে নির্বাচিত Delegate                               |
| **PoA** (Authority) | অনুমোদিত পরিচিত Validator                             |
| **PBFT**            | `n ≥ 3f + 1` হলে **f** সংখ্যক Byzantine node সহ্য করে |
| **Raft**            | Crash fault tolerant; Byzantine সহ্য করে না           |

**PBFT Calculation:** 10 node হলে:

```text
10 ≥ 3f + 1  →  f ≤ 3
```

### 19.2 PoW Mining

```text
Hash(Block header + Nonce) < Target  না হওয়া পর্যন্ত Nonce বদলাও
```

Solution **খুঁজে পাওয়া কঠিন, যাচাই করা সহজ**।

### 19.3 Attack ও Fork

| Term                | অর্থ                                                                           |
| ------------------- | ------------------------------------------------------------------------------ |
| **51% Attack**      | সংখ্যাগরিষ্ঠ Hash power/stake দিয়ে সাম্প্রতিক Block পুনর্গঠন, Double spending |
| **Double Spending** | একই Coin দুইবার খরচ                                                            |
| **Sybil Attack**    | বহু ভুয়া পরিচয়                                                               |
| **Soft Fork**       | Rule কঠোর হয়; **Backward compatible**                                         |
| **Hard Fork**       | **Backward incompatible**; Chain ভাগ হতে পারে                                  |

⚠️ 51% attacker অন্যের **Private key ছাড়া তার Coin খরচ করতে পারে না**। (PoS-এ বিভিন্ন Protocol-এ 1/3 ও 2/3 Stake সীমাও গুরুত্বপূর্ণ।)

### 19.4 Smart Contract

> **Smart Contract:** A program stored on a blockchain that executes automatically when predefined conditions are met.

- ধারণা দেন **Nick Szabo** (1990-এর দশক)।
- Ethereum-এ ভাষা **Solidity**, চলে **EVM**-এ, খরচ **Gas**।
- বাইরের তথ্য আনে **Oracle**।
- Deploy-এর পর Bug সংশোধন কঠিন; "Smart" মানে AI নয়, আইনি Contract হওয়াও স্বয়ংক্রিয় নয়।

**Banking ব্যবহার:** Trade Finance (L/C), KYC sharing, Syndicated loan, Cross-border payment।

---

## 20. Cryptocurrency

### 20.1 Bitcoin vs Ethereum

| বিষয়      | Bitcoin                                           | Ethereum                                         |
| ---------- | ------------------------------------------------- | ------------------------------------------------ |
| প্রস্তাবক  | **Satoshi Nakamoto** (Whitepaper 2008, চালু 2009) | **Vitalik Buterin** ও সহ-প্রতিষ্ঠাতা (চালু 2015) |
| মূল লক্ষ্য | P2P electronic cash                               | Programmable blockchain                          |
| Coin       | BTC; ক্ষুদ্রতম **Satoshi = 10⁻⁸ BTC**             | ETH; ক্ষুদ্রতম **Wei = 10⁻¹⁸ ETH**               |
| Consensus  | PoW (SHA-256)                                     | **PoS**                                          |
| Supply     | সর্বোচ্চ **21 million**                           | কোনো স্থির Hard cap নেই                          |
| Block সময় | প্রায় **10 minute**                              | প্রায় **12 second**                             |
| হিসাব মডেল | **UTXO**                                          | Account-based                                    |

**Halving:** প্রতি **210,000 block** (প্রায় 4 বছর)-এ Mining reward অর্ধেক। April 2024 থেকে **3.125 BTC**।

```text
50 → 25 (2012) → 12.5 (2016) → 6.25 (2020) → 3.125 (2024)
```

### 20.2 Key ও Wallet

| Term            | অর্থ                                                  |
| --------------- | ----------------------------------------------------- |
| **Private Key** | Sign করার গোপন Key; হারালে সাধারণত অর্থ উদ্ধার অসম্ভব |
| **Public Key**  | Signature যাচাই; Address এটি থেকে তৈরি                |
| **Hot Wallet**  | Internet সংযুক্ত                                      |
| **Cold Wallet** | Offline, বেশি নিরাপদ                                  |
| **Custodial**   | Key তৃতীয় পক্ষের কাছে                                |

⚠️ Wallet-এ Coin "জমা" থাকে না; থাকে Key। Coin-এর হিসাব Ledger-এ।
⚠️ Bitcoin **Pseudonymous**, পুরোপুরি Anonymous নয়।

### 20.3 Stablecoin ও অন্যান্য

- **Stablecoin:** Fiat বা অন্য Asset-এর সাথে মূল্য বাঁধা রাখার চেষ্টা (USDT, USDC)। ধরন: Fiat-backed, Crypto-backed, Algorithmic।
- **Altcoin, Token, NFT** (Non-Fungible Token), **DeFi**।

### 20.4 বাংলাদেশে অবস্থান

- Cryptocurrency **Legal tender নয়**; Bangladesh Bank 2017 থেকে সতর্ক করে আসছে এবং লেনদেন অনুমোদিত নয়।
- ⚠️ বৈদেশিক মুদ্রা ও AML আইনের অধীনে শাস্তির ঝুঁকি আছে। সর্বশেষ কোনো নীতি পরিবর্তন হয়েছে কিনা পরীক্ষার আগে দেখে নিন।

---

## 21. CBDC (Central Bank Digital Currency)

### 21.1 Definition

> **CBDC:** A digital form of central bank money, denominated in the national unit of account, and a **direct liability of the central bank**.

### 21.2 তুলনা 🔥

| বিষয়                      | CBDC                   | Bank Deposit    | MFS e-Money                           | Cryptocurrency     | Stablecoin      |
| -------------------------- | ---------------------- | --------------- | ------------------------------------- | ------------------ | --------------- |
| কার দায়                   | **Central Bank**       | Commercial Bank | Provider (Trust fund দ্বারা সুরক্ষিত) | কারো নয় (Bitcoin) | Issuer          |
| Legal tender/সার্বভৌম অর্থ | হ্যাঁ (আইন অনুযায়ী)   | না              | না                                    | সাধারণত না         | না              |
| Value                      | Stable (জাতীয় মুদ্রা) | Stable          | Stable                                | Volatile           | Peg করার চেষ্টা |
| Blockchain                 | **বাধ্যতামূলক নয়**    | না              | না                                    | হ্যাঁ              | সাধারণত হ্যাঁ   |

### 21.3 Retail vs Wholesale

| বিষয়       | Retail CBDC                 | Wholesale CBDC                    |
| ----------- | --------------------------- | --------------------------------- |
| ব্যবহারকারী | **সাধারণ জনগণ ও ব্যবসা**    | **Bank ও আর্থিক প্রতিষ্ঠান**      |
| উদ্দেশ্য    | দৈনন্দিন Payment, Inclusion | Interbank ও Securities settlement |
| তুলনীয়     | Digital cash                | Central bank reserve-এর নতুন রূপ  |

### 21.4 Token-based vs Account-based

| বিষয়         | Token-based                               | Account-based                          |
| ------------- | ----------------------------------------- | -------------------------------------- |
| যাচাই করা হয় | **Object/Token** বৈধ কিনা (বা Key-এর দখল) | **ব্যক্তির পরিচয়** ও Account মালিকানা |
| তুলনীয়       | Cash                                      | Bank account                           |
| Privacy       | বেশি হওয়ার সুযোগ                         | কম                                     |
| প্রশ্ন        | "এই অর্থ কি আসল?"                         | "আপনি কি সেই ব্যক্তি?"                 |

### 21.5 Distribution Model

| Model                             | গ্রাহকের দাবি কার ওপর  | Retail সেবা                                            |
| --------------------------------- | ---------------------- | ------------------------------------------------------ |
| **Direct** (One-tier)             | Central Bank           | Central Bank নিজে                                      |
| **Indirect** (Two-tier/Synthetic) | **Intermediary**-র ওপর | Intermediary                                           |
| **Hybrid**                        | Central Bank           | Intermediary                                           |
| **Intermediated**                 | Central Bank           | Intermediary; CB শুধু সারসংক্ষেপ/Wholesale record রাখে |

⚠️ Indirect/Synthetic মডেলে গ্রাহকের দাবি সরাসরি Central Bank-এর ওপর নয়, তাই অনেকে একে প্রকৃত CBDC ধরেন না।

### 21.6 Advantages ও Risks

| সুবিধা                      | ঝুঁকি                                           |
| --------------------------- | ----------------------------------------------- |
| Financial inclusion         | **Bank disintermediation** (Deposit সরে যাওয়া) |
| Cash ব্যবস্থাপনা খরচ কমানো  | সংকটে **Digital bank run**                      |
| দ্রুত ও সস্তা Payment       | **Privacy** ও নজরদারি উদ্বেগ                    |
| Cross-border দক্ষতা         | Cyber ও Operational risk                        |
| Programmable payment        | Monetary policy ও Liquidity-তে প্রভাব           |
| Offline payment-এর সম্ভাবনা | Digital literacy ও অবকাঠামোর ঘাটতি              |

**প্রতিকার:** Holding limit, সুদ না দেওয়া, Two-tier model।

### 21.7 Global Examples

| দেশ/অঞ্চল         | নাম                  | অবস্থা                                                      |
| ----------------- | -------------------- | ----------------------------------------------------------- |
| **Bahamas**       | **Sand Dollar**      | Launched, **October 2020**; দেশব্যাপী প্রথম                 |
| **Nigeria**       | **eNaira**           | Launched, October 2021                                      |
| **Jamaica**       | **JAM-DEX**          | Launched, 2022                                              |
| China             | e-CNY (Digital Yuan) | বৃহৎ Pilot; 2026 থেকে কাঠামোয় পরিবর্তন (সুদ প্রদান)        |
| India             | e₹ (Digital Rupee)   | Pilot: Wholesale ও Retail (2022 থেকে)                       |
| Euro area         | Digital Euro         | **এখনও ইস্যু হয়নি**                                        |
| Sweden            | e-krona              | পরীক্ষা/গবেষণা, ইস্যু হয়নি                                 |
| USA               | Digital Dollar       | **January 2025-এর Executive Order** CBDC উদ্যোগ নিষিদ্ধ করে |
| Eastern Caribbean | DCash                | ⚠️ চালু হয়েছিল; প্রথম সংস্করণ পরে বন্ধ হয়                 |

**mBridge:** বহু Central Bank-ভিত্তিক Cross-border wholesale CBDC platform।

### 21.8 Bangladesh Context

- **FY 2022–23 Budget**-এ CBDC-র সম্ভাব্যতা যাচাইয়ের কথা বলা হয়।
- **Bangladesh Bank Working Paper WP 2601 (February 2026):** শক্তিশালী Digital payment ব্যবস্থা থাকায় **এখনই CBDC ইস্যুর পরিকল্পনা করা উচিত নয়**, তবে বৈশ্বিক অগ্রগতির কারণে বিমুখও থাকা উচিত নয়।
- Working Paper গবেষণা মত; **বাংলাদেশে কোনো CBDC চালু হয়নি**।

---

## 22. AI, Big Data ও RPA in Banking

### 22.1 AI vs ML vs Deep Learning

```text
AI ⊃ Machine Learning ⊃ Deep Learning
```

| ML ধরন            | Data      | Banking উদাহরণ                           |
| ----------------- | --------- | ---------------------------------------- |
| **Supervised**    | Labeled   | Loan default prediction                  |
| **Unsupervised**  | Unlabeled | Customer segmentation, Anomaly detection |
| **Reinforcement** | Reward    | Trading strategy                         |

**প্রয়োগ:** Chatbot (NLP), Credit scoring, Fraud detection, AML monitoring, Document processing, Recommendation।

**ঝুঁকি:** Bias, Explainability-র অভাব (Black box), Privacy, Model drift।

### 22.2 Big Data — 5V

| V        | অর্থ           |
| -------- | -------------- |
| Volume   | পরিমাণ         |
| Velocity | গতি            |
| Variety  | ধরন            |
| Veracity | বিশ্বাসযোগ্যতা |
| Value    | উপযোগিতা       |

| Analytics        | প্রশ্ন        |
| ---------------- | ------------- |
| Descriptive      | কী ঘটেছে?     |
| Diagnostic       | কেন ঘটেছে?    |
| **Predictive**   | কী ঘটতে পারে? |
| **Prescriptive** | কী করা উচিত?  |

**Tools:** Hadoop (HDFS, MapReduce), Spark, Kafka। **Data Warehouse** (Structured, Schema-on-write) vs **Data Lake** (Raw, Schema-on-read)।

### 22.3 RPA vs AI 🔥

> **RPA:** Software robots that automate repetitive, rule-based tasks by mimicking human actions in applications.

| বিষয়     | RPA                                     | AI/ML            |
| --------- | --------------------------------------- | ---------------- |
| ভিত্তি    | **Predefined rules**                    | Data থেকে শেখে   |
| Input     | Structured                              | Unstructured-ও   |
| সিদ্ধান্ত | নির্দিষ্ট                               | Probabilistic    |
| উদাহরণ    | Reconciliation, Report তৈরি, Data entry | Fraud prediction |

- **Attended** (কর্মীর সাথে) vs **Unattended** (স্বয়ংক্রিয়)।
- Tools: UiPath, Automation Anywhere, Blue Prism।
- **RPA + AI = Intelligent Automation**। RPA-র "Robot" কোনো Physical machine নয়।

---

## 23. Fraud Detection ও Digital Financial Inclusion

### 23.1 Rule-based vs ML-based

| বিষয়         | Rule-based                          | ML-based                     |
| ------------- | ----------------------------------- | ---------------------------- |
| উদাহরণ        | "5 মিনিটে 3 দেশে ব্যবহার হলে Block" | অতীত Pattern থেকে Risk score |
| নতুন কৌশল ধরা | দুর্বল                              | তুলনামূলক ভালো               |
| ব্যাখ্যা      | সহজ                                 | কঠিন হতে পারে                |

বাস্তবে সাধারণত **Hybrid**। অন্যান্য: Velocity check, Geolocation, Device fingerprinting, Behavioral biometrics।

### 23.2 Confusion Matrix 🔥

|                 | Actual Fraud              | Actual Genuine              |
| --------------- | ------------------------- | --------------------------- |
| **Flagged**     | TP                        | **FP** (ভালো গ্রাহক আটকায়) |
| **Not flagged** | **FN** (জালিয়াতি ফসকায়) | TN                          |

```text
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
Accuracy  = (TP + TN) / Total
F1        = 2 × P × R / (P + R)
```

**উদাহরণ:** মোট 10,000; TP = 80, FP = 120, FN = 20, TN = 9,780

```text
Precision = 80 / 200      = 40%
Recall    = 80 / 100      = 80%
Accuracy  = 9860 / 10000  = 98.6%
F1        = 2×0.4×0.8/1.2 ≈ 53.3%
```

⚠️ Fraud data **Imbalanced**: সবাইকে Genuine বললেও এখানে Accuracy হতো 99%। তাই শুধু Accuracy বিভ্রান্তিকর।

### 23.3 Digital Financial Inclusion

> **Financial Inclusion:** Access to and use of affordable, useful financial services by individuals and businesses.

**চালিকাশক্তি:** MFS, Agent Banking, e-KYC, NID, Bangla QR, G2P payment, Nano loan, Micro-savings, Interoperability।

**বাধা:** Financial ও Digital literacy, Smartphone ও Internet খরচ, Cybersecurity ও Fraud, শহর-গ্রাম ও নারী-পুরুষ বৈষম্য।

| বাংলাদেশ তথ্য (BB Payment Systems Report 2025) | মান             |
| ---------------------------------------------- | --------------- |
| MFS Account (December 2025)                    | প্রায় 25 কোটি  |
| MFS Agent                                      | প্রায় 20 লাখ   |
| Bangla QR Merchant (31 December 2025)          | প্রায় 9.63 লাখ |
| PSP Account-এ পুরুষ:নারী                       | 86:14           |
| 2025-এ রিপোর্ট হওয়া Fraud case                | 81,000-এর বেশি  |

⚠️ **Account সংখ্যা ≠ মানুষের সংখ্যা**; একজনের একাধিক Account থাকে।
⚠️ National Financial Inclusion Strategy-র বর্তমান মেয়াদ ও লক্ষ্যমাত্রা **নিশ্চিত নই**।

---

## ⚠️ Common Confusions & Exam Traps

1. **Blockchain ≠ Bitcoin**; Bitcoin হলো Blockchain-এর একটি প্রয়োগ।
2. **Hashing ≠ Encryption।**
3. **CBDC ≠ Cryptocurrency**; Blockchain ছাড়াও CBDC সম্ভব।
4. **CBDC Central Bank-এর দায়; MFS Balance নয়।**
5. **Retail/Wholesale** = ব্যবহারকারী; **Token/Account** = যাচাই পদ্ধতি; **Direct/Indirect** = বিতরণ ও দাবি।
6. **Ethereum এখন PoS।**
7. **Soft fork backward compatible**, Hard fork নয়।
8. **RPA শেখে না** (মৌলিক RPA)।
9. **Precision-এ FP, Recall-এ FN।**

---

## 📝 MCQ — Part 4

**Q1. [Easy] Each block in a blockchain is linked to the previous block through:**

- ক) the previous block's hash
- খ) an IP address
- গ) a primary key of an RDBMS
- ঘ) a MAC address

✅ **উত্তর: ক**
❌ খ, ঘ: Network identifier; গ: Database ধারণা।

**Q2. [Easy] The maximum supply of Bitcoin is:**

- ক) 100 million
- খ) 21 million
- গ) 18 million
- ঘ) Unlimited

✅ **উত্তর: খ**
❌ ক, গ: ভুল সীমা; ঘ: Hard cap আছে।

**Q3. [Easy] A CBDC is a direct liability of:**

- ক) a commercial bank
- খ) an MFS provider
- গ) the central bank
- ঘ) the miners

✅ **উত্তর: গ**
❌ ক: Deposit; খ: e-Money; ঘ: Miner-এর দায় নয়।

**Q4. [Easy] Which country launched the Sand Dollar?**

- ক) Jamaica
- খ) Nigeria
- গ) China
- ঘ) The Bahamas

✅ **উত্তর: ঘ**
❌ ক: JAM-DEX; খ: eNaira; গ: e-CNY।

**Q5. [Easy] Automating repetitive, rule-based tasks using software bots is:**

- ক) RPA
- খ) Blockchain
- গ) Deep learning
- ঘ) Tokenization

✅ **উত্তর: ক**
❌ খ: Ledger; গ: Neural network; ঘ: Data surrogate।

**Q6. [Easy] A CBDC intended for use only among financial institutions is:**

- ক) Retail CBDC
- খ) Wholesale CBDC
- গ) Stablecoin
- ঘ) e-Money

✅ **উত্তর: খ**
❌ ক: জনগণের; গ: Private issuer; ঘ: Provider-এর ইস্যু।

**Q7. [Medium] Ethereum currently uses which consensus mechanism?**

- ক) Proof of Work
- খ) Raft
- গ) Proof of Stake
- ঘ) Proof of Authority

✅ **উত্তর: গ**
❌ ক: 2022-এর আগে; খ: Private system; ঘ: Public mainnet-এ নয়।

**Q8. [Medium] A SHA-256 digest written in hexadecimal has how many characters?**

- ক) 256
- খ) 32
- গ) 128
- ঘ) 64

✅ **উত্তর: ঘ** — 256 / 4 = 64।
❌ ক: Bit সংখ্যা; খ: Byte সংখ্যা; গ: SHA-512-এর hex দৈর্ঘ্য।

**Q9. [Medium] A change that is NOT backward compatible in a blockchain protocol is a:**

- ক) Hard fork
- খ) Soft fork
- গ) Halving
- ঘ) Merkle proof

✅ **উত্তর: ক**
❌ খ: Compatible; গ: Reward অর্ধেক; ঘ: যাচাই পদ্ধতি।

**Q10. [Medium] The major banking-system risk of a popular retail CBDC is:**

- ক) Cheque forgery
- খ) Disintermediation of bank deposits
- গ) Increase in cash printing
- ঘ) End of AML rules

✅ **উত্তর: খ**
❌ ক: সম্পর্কিত নয়; গ: Cash চাহিদা কমার সম্ভাবনা; ঘ: AML থাকে।

**Q11. [Medium] "What is likely to happen?" is answered by:**

- ক) Descriptive analytics
- খ) Diagnostic analytics
- গ) Predictive analytics
- ঘ) Prescriptive analytics

✅ **উত্তর: গ**
❌ ক: কী ঘটেছে; খ: কেন; ঘ: কী করা উচিত।

**Q12. [Medium] CBDC verified mainly by establishing the identity of the account holder is:**

- ক) Token-based
- খ) Wholesale-only
- গ) Commodity-backed
- ঘ) Account-based

✅ **উত্তর: ঘ**
❌ ক: Object যাচাই; খ: ব্যবহারকারী-শ্রেণি; গ: CBDC শ্রেণিবিভাগ নয়।

**Q13. [Medium] How many hashes are needed in a Merkle proof for a balanced tree of 16 transactions?**

- ক) 4
- খ) 8
- গ) 15
- ঘ) 16

✅ **উত্তর: ক** — log₂16 = 4।
❌ খ: অর্ধেক Leaf; গ: ভেতরের Node সংখ্যা; ঘ: Leaf সংখ্যা।

**Q14. [Medium] Customer segmentation without labeled data is an example of:**

- ক) Supervised learning
- খ) Unsupervised learning
- গ) Reinforcement learning
- ঘ) RPA

✅ **উত্তর: খ**
❌ ক: Label লাগে; গ: Reward-ভিত্তিক; ঘ: Rule automation।

**Q15. [Tricky] With 13 nodes, the maximum number of Byzantine nodes PBFT can tolerate is:**

- ক) 6
- খ) 3
- গ) 4
- ঘ) 5

✅ **উত্তর: গ** — 13 ≥ 3f + 1 → f ≤ 4।
❌ ক: Majority হিসাব; খ: কম ধরা; ঘ: 3×5+1 = 16 > 13।

**Q16. [Tricky] A fraud model has TP=90, FP=60, FN=10. Its precision is:**

- ক) 90%
- খ) 40%
- গ) 10%
- ঘ) 60%

✅ **উত্তর: ঘ** — 90 / (90+60) = 60%।
❌ ক: Recall = 90/100; খ: False অংশ (60/150); গ: Miss rate।

**Q17. [Tricky] Which statement about CBDC is correct?**

- ক) It need not be based on blockchain
- খ) It must be mined using PoW
- গ) It is the same as a stablecoin
- ঘ) Bangladesh has already launched a retail CBDC

✅ **উত্তর: ক**
❌ খ: Mining বাধ্যতামূলক নয়; গ: Issuer ও দায় ভিন্ন; ঘ: চালু হয়নি।

**Q18. [Tricky] In an indirect (synthetic) CBDC model, the end user's claim is on:**

- ক) the central bank directly
- খ) the intermediary
- গ) the miner
- ঘ) the card network

✅ **উত্তর: খ**
❌ ক: Direct/Hybrid; গ, ঘ: দায় বহন করে না।

**Q19. [Tricky] A 51% attacker can most plausibly:**

- ক) create unlimited coins ignoring all protocol rules
- খ) derive every user's private key
- গ) reorganize recent blocks to double-spend their own coins
- ঘ) spend any wallet without a signature

✅ **উত্তর: গ**
❌ ক: Honest node অবৈধ Block বাতিল করে; খ, ঘ: Cryptography ভাঙে না।

**Q20. [Tricky] In fraud detection, a genuine transaction wrongly blocked is a:**

- ক) True positive
- খ) False negative
- গ) True negative
- ঘ) False positive

✅ **উত্তর: ঘ**
❌ ক: আসল Fraud ধরা; খ: Fraud ফসকানো; গ: Genuine ঠিকভাবে পাস।

---

## ⚡ Final Quick Revision

- **Block = Header + Transactions; Link = Previous hash।**
- **PoW = Power, PoS = Stake।**
- **PBFT: 3f + 1।**
- **Bitcoin:** 21 million, 10 minute, 210,000 block halving।
- **Live Retail CBDC trio "B-J-N":** Bahamas, Jamaica, Nigeria।
- **R/W = কে ব্যবহার করে; T/A = কীভাবে যাচাই; D/I/H = কীভাবে বিতরণ।**
- **5V:** Volume, Velocity, Variety, Veracity, Value।
- **P**recision → F**P**; Recall → FN।

✅ **Chapter সমাপ্ত**
