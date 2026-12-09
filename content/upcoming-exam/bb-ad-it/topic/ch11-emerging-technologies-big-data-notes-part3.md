# ch11-ET & Big Data - Part 3

# 🚀 Emerging Technologies and Big Data — Part 3

### Blockchain, 5G/6G, Edge/Fog, AR/VR/MR, Metaverse, Digital Twin, 3D Printing, Drone, Robotics, RPA, Quantum, PQC, Green Computing, Digital ও Smart Bangladesh

> **লক্ষ্য:** Bangladesh Bank Assistant Director (ICT) Preliminary MCQ (ভুল উত্তরে −0.25)
> **এই Part-এ আছে:** Section 9–13 + Quick Revision + ২০টি MCQ
> **Source:** নিজের জ্ঞান; শুধু বাংলাদেশের 5G-র সাম্প্রতিক অবস্থা Web থেকে যাচাই করা (২০২৬ সালের সংবাদ-প্রতিবেদন)। যেখানে নিশ্চিত নই সেখানে ⚠️ বা "নিশ্চিত নই" লেখা হয়েছে।

---

## 📑 সূচিপত্র

1. [Blockchain ও DLT](#section-9-blockchain-ও-distributed-ledger-technology-dlt)
2. [5G, 6G, Edge ও Fog Computing](#section-10-5g-6g-edge-ও-fog-computing)
3. [AR, VR, MR, Metaverse ও অন্যান্য](#section-11-ar-vr-mr-metaverse-digital-twin-3d-printing-drone-robotics-rpa)
4. [Quantum Computing ও PQC](#section-12-quantum-computing-ও-post-quantum-cryptography)
5. [Green Computing, E-waste, Digital/Smart Bangladesh](#section-13-green-computing-e-waste-digital-bangladesh-ও-smart-bangladesh)
6. [Quick Revision ও Memory Tricks](#quick-revision-ও-memory-tricks-part-3)
7. [Important MCQs (২০টি)](#important-mcqs--part-3)

---

# Section 9: Blockchain ও Distributed Ledger Technology (DLT)

## 9.1 Introduction

**Definition:** _A Blockchain is a distributed, decentralized, immutable digital ledger that records transactions in cryptographically linked blocks across many nodes._
→ **বিকেন্দ্রীভূত, অপরিবর্তনীয়** ডিজিটাল খতিয়ান; লেনদেনগুলো **hash দিয়ে শৃঙ্খলাবদ্ধ block**-এ সংরক্ষিত।

- **ধারণা:** **Satoshi Nakamoto** (ছদ্মনাম) — Bitcoin whitepaper **২০০৮**; Bitcoin নেটওয়ার্ক চালু **২০০৯** (Genesis Block)।
- **DLT বনাম Blockchain:** **সব Blockchain-ই DLT, কিন্তু সব DLT Blockchain নয়** (যেমন DAG-ভিত্তিক IOTA, Hashgraph)।
- **মূল বৈশিষ্ট্য:** Decentralization, **Immutability**, Transparency, Traceability, Security (Cryptography), Consensus-ভিত্তিক।

## 9.2 Block Structure

```text
┌──────────────── BLOCK ────────────────┐
│ Header:                               │
│   • Previous Block Hash               │
│   • Merkle Root (লেনদেনের hash-গাছ)   │
│   • Timestamp                         │
│   • Nonce, Difficulty (PoW)           │
│ Body:                                 │
│   • Transactions list                 │
└───────────────────────────────────────┘
```

```mermaid
flowchart LR
    G[Genesis Block] --> B1[Block 1<br/>PrevHash=H0]
    B1 --> B2[Block 2<br/>PrevHash=H1]
    B2 --> B3[Block 3<br/>PrevHash=H2]
```

- **Hash:** নির্দিষ্ট দৈর্ঘ্যের "ডিজিটাল আঙুলের ছাপ" (Bitcoin-এ **SHA-256**)। ডেটার ক্ষুদ্র পরিবর্তনে hash সম্পূর্ণ বদলে যায় (**Avalanche effect**)।
- **Immutability-র কারণ:** কোনো block বদলালে তার hash বদলায় → পরের সব block-এর "previous hash" মিলবে না → পরিবর্তন ধরা পড়ে।
- **Genesis Block** = প্রথম block (Previous hash নেই)।
- **Merkle Tree:** লেনদেনের hash জোড়ায় জোড়ায় যুক্ত করে একটি **Merkle Root** — দ্রুত যাচাই।
- **Bitcoin তথ্য:** মোট সর্বোচ্চ **২১ মিলিয়ন** coin; নতুন block প্রায় **১০ মিনিটে**; প্রায় প্রতি **২১০,০০০ block**-এ (≈ ৪ বছর) **Halving**।

## 9.3 Consensus Mechanisms

| Mechanism                                      | কীভাবে কাজ করে                                         | বৈশিষ্ট্য                                                         |
| ---------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------------------- |
| **Proof of Work (PoW)**                        | Miner **কঠিন গাণিতিক ধাঁধা (hash)** সমাধান করে         | **বিপুল বিদ্যুৎ**; ধীর; খুব নিরাপদ — **Bitcoin**                  |
| **Proof of Stake (PoS)**                       | Validator **coin stake** করে; stake অনুযায়ী নির্বাচিত | **কম শক্তি**; দ্রুত — **Ethereum (২০২২ সালের "The Merge"-এর পর)** |
| **Delegated PoS (DPoS)**                       | ভোটে নির্বাচিত delegate যাচাই করে                      | দ্রুত, কম বিকেন্দ্রীভূত                                           |
| **PBFT** (Practical Byzantine Fault Tolerance) | পরিচিত node-দের ভোট; **Byzantine fault** সহনশীল        | **Permissioned** নেটওয়ার্কে                                      |
| **Proof of Authority (PoA)**                   | অনুমোদিত validator                                     | Private chain-এ                                                   |

> **51% Attack:** কেউ নেটওয়ার্কের **অর্ধেকের বেশি** hash power/stake নিয়ন্ত্রণ করলে লেনদেন উল্টে দিতে পারে (**Double spending**)।
> ⚠️ **Trap:** PoW-এ miner "নিজের টাকা" লাগায় না — **কম্পিউটিং শক্তি** লাগায়; PoS-এ **coin** লাগায়।

## 9.4 Types of Blockchain

| Type                        | অংশগ্রহণ                  | নিয়ন্ত্রণ        | উদাহরণ                                                  |
| --------------------------- | ------------------------- | ----------------- | ------------------------------------------------------- |
| **Public (Permissionless)** | যে কেউ                    | কারো একক নয়      | **Bitcoin, Ethereum**                                   |
| **Private (Permissioned)**  | একটি সংস্থার অনুমোদনক্রমে | **একক সংস্থা**    | অভ্যন্তরীণ ব্যাংকিং সিস্টেম                             |
| **Consortium (Federated)**  | কয়েকটি সংস্থার জোট       | **একাধিক সংস্থা** | **Hyperledger Fabric**-ভিত্তিক ব্যাংক জোট, R3 **Corda** |
| **Hybrid**                  | সরকারি + ব্যক্তিগত মিশ্রণ |                   |                                                         |

> **Hyperledger Fabric** (Linux Foundation) = **Permissioned** enterprise blockchain। **Corda** = আর্থিক খাতের জন্য।

## 9.5 Smart Contract

**Definition:** _A smart contract is self-executing code stored on a blockchain that automatically enforces agreed terms when predefined conditions are met._
→ শর্ত পূরণ হলে **স্বয়ংক্রিয়ভাবে** কার্যকর হওয়া কোড; মধ্যস্থতাকারী লাগে না।

- ধারণা: **Nick Szabo** (১৯৯০-এর দশক); জনপ্রিয় করে **Ethereum** (ভাষা: **Solidity**)।
- Ethereum-এ লেনদেন/execution-এর খরচ = **Gas**।
- ঝুঁকি: **কোডের bug অপরিবর্তনীয়** (যেমন The DAO attack, ২০১৬)।

## 9.6 Use Cases beyond Currency

| ক্ষেত্র                    | ব্যবহার                                           |
| -------------------------- | ------------------------------------------------- |
| **Supply Chain**           | পণ্যের উৎস ও চলাচল ট্র্যাকিং (IBM Food Trust)     |
| **Land Record**            | মালিকানার অপরিবর্তনীয় নথি, জালিয়াতি রোধ         |
| **Healthcare**             | রোগীর রেকর্ড নিরাপদে ভাগ, ওষুধ-সরবরাহ যাচাই       |
| **Voting**                 | স্বচ্ছ ও যাচাইযোগ্য ভোট                           |
| **Trade Finance**          | **Letter of Credit (LC)** স্বয়ংক্রিয়, কাগজবিহীন |
| **KYC / Digital Identity** | একবার যাচাই, বহু ব্যাংকে ব্যবহার                  |
| **Cross-border Payment**   | দ্রুত ও কম খরচে আন্তর্জাতিক লেনদেন (যেমন Ripple)  |
| **Education Certificate**  | জাল সনদ রোধ                                       |
| **CBDC / Tokenization**    | ডিজিটাল মুদ্রা, সম্পদের টোকেনাইজেশন               |
| **Insurance**              | Smart contract-এ স্বয়ংক্রিয় দাবি নিষ্পত্তি      |

**সীমাবদ্ধতা:** Scalability (Transactions per second কম), বিদ্যুৎ ব্যয় (PoW), Regulation অনিশ্চয়তা, Privacy বনাম Transparency, Interoperability।

## 9.7 🇧🇩 বাংলাদেশ ও Bangladesh Bank প্রেক্ষাপট

- ICT বিভাগ **"National Blockchain Strategy"** (প্রণীত ~২০২০) তৈরি করেছে। ⚠️ সাল ও নাম স্মৃতি থেকে — নিশ্চিত হতে সরকারি নথি দেখুন।
- **Bangladesh Bank** বারবার সতর্ক করেছে যে **Bitcoin/ক্রিপ্টোকারেন্সি দেশে স্বীকৃত বা বৈধ নয়** (২০১৪ ও ২০১৭ সালের সতর্কবার্তা ইত্যাদি)।
- ⚠️ **নিশ্চিত নই:** Bangladesh Bank-এর CBDC গবেষণা/পাইলটের সর্বশেষ অবস্থা। CBDC (Central Bank Digital Currency) = কেন্দ্রীয় ব্যাংক-ইস্যুকৃত ডিজিটাল মুদ্রা।
- **মনে রাখুন:** Blockchain ≠ Cryptocurrency। প্রযুক্তি (Blockchain) বৈধ-বৈচিত্র্যময়; ক্রিপ্টো লেনদেন আলাদা নিয়ন্ত্রণ-প্রশ্ন।

---

# Section 10: 5G, 6G, Edge ও Fog Computing

## 10.1 Mobile Generations (1G → 6G)

| Gen    | আনুমানিক যুগ       | প্রযুক্তি/বৈশিষ্ট্য                                                    |
| ------ | ------------------ | ---------------------------------------------------------------------- |
| **1G** | ১৯৮০-র দশক         | **Analog** voice (AMPS)                                                |
| **2G** | ১৯৯০-এর দশক        | **Digital** voice + **SMS** (GSM, CDMA); GPRS = 2.5G, **EDGE** = 2.75G |
| **3G** | ২০০০-এর দশক        | **Mobile data**, ভিডিও কল (UMTS/WCDMA)                                 |
| **4G** | ২০১০-এর দশক        | **All-IP**, **LTE**, উচ্চগতি; **OFDMA**; VoLTE                         |
| **5G** | ২০২০-এর দশক        | **eMBB, URLLC, mMTC**; ITU **IMT-2020**                                |
| **6G** | ~২০৩০ (প্রত্যাশিত) | **AI-native**, **Terahertz (THz)**; ITU **IMT-2030** কাঠামো            |

> 🇧🇩 বাংলাদেশে **3G: ২০১৩ (অক্টোবর)**; **4G: ২০১৮ (ফেব্রুয়ারি)**। ⚠️ তারিখ আমার স্মৃতি থেকে।

## 10.2 5G

**Definition:** _5G is the fifth-generation mobile network standard (ITU IMT-2020) offering very high speed, ultra-low latency and massive device connectivity._

### ITU IMT-2020 লক্ষ্যমাত্রা (তাত্ত্বিক)

| Parameter          | মান                                      |
| ------------------ | ---------------------------------------- |
| Peak data rate     | **20 Gbps** (Downlink), 10 Gbps (Uplink) |
| Latency            | প্রায় **1 ms** (URLLC-এর লক্ষ্য)        |
| Connection density | **১০ লক্ষ device / বর্গ কিমি**           |
| Mobility           | ~**500 km/h** পর্যন্ত                    |

### তিনটি প্রধান Use Case

| Use Case  | পূর্ণরূপ                                      | বৈশিষ্ট্য                            | উদাহরণ                                                  |
| --------- | --------------------------------------------- | ------------------------------------ | ------------------------------------------------------- |
| **eMBB**  | **Enhanced Mobile Broadband**                 | **অতি উচ্চ গতি**                     | 4K/8K ভিডিও, AR/VR                                      |
| **URLLC** | **Ultra-Reliable Low-Latency Communications** | **অতি নির্ভরযোগ্য + খুব কম latency** | Self-driving car, Remote surgery, Industrial automation |
| **mMTC**  | **massive Machine-Type Communications**       | **বিপুল সংখ্যক IoT device**          | Smart city, Sensor network                              |

### Spectrum Bands

| Band                     | ফ্রিকোয়েন্সি                    | বৈশিষ্ট্য                                    |
| ------------------------ | -------------------------------- | -------------------------------------------- |
| **Low-band**             | < 1 GHz (যেমন 700 MHz)           | **বেশি কভারেজ**, গতি কম                      |
| **Mid-band (Sub-6 GHz)** | 1–6 GHz (যেমন 2.3, 2.6, 3.5 GHz) | **ভারসাম্য**                                 |
| **High-band (mmWave)**   | 24 GHz+                          | **সর্বোচ্চ গতি, খুব কম রেঞ্জ**, দেয়ালে বাধা |

### মূল 5G প্রযুক্তি

- **Massive MIMO**, **Beamforming**, **Small cells**
- **Network Slicing:** একই ভৌত নেটওয়ার্কে **একাধিক ভার্চুয়াল, স্বতন্ত্র নেটওয়ার্ক** (প্রতিটি আলাদা SLA — যেমন একটি IoT-র জন্য, একটি URLLC-র জন্য)
- **SDN/NFV**-ভিত্তিক; **NSA** (Non-Standalone — 4G core-এর উপর নির্ভর) বনাম **SA** (Standalone — নিজস্ব 5G core)
- **MEC (Multi-access Edge Computing)** — 5G-এর সাথে Edge প্রসেসিং

## 10.3 6G (সংক্ষেপে)

- প্রত্যাশিত বাণিজ্যিক ব্যবহার **~২০৩০**; **THz ব্যান্ড**, **AI-native network**, **Integrated Sensing and Communication**, **Holographic communication**, **Satellite/Non-terrestrial integration**।
- লক্ষ্য: peak গতি **~1 Tbps** ও latency **~0.1 ms** পর্যন্ত — ⚠️ এগুলো **গবেষণা লক্ষ্য**, চূড়ান্ত মান নয়।

## 10.4 🇧🇩 বাংলাদেশে 5G-র অবস্থা (Web থেকে যাচাইকৃত, ডিসেম্বর ২০২৬-এ সংগৃহীত)

| বিষয়                        | তথ্য                                                                                                                                                                                 |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| স্পেক্ট্রাম নিলাম            | **মার্চ ২০২২** — **২.৩ GHz ও ২.৬ GHz** ব্যান্ডে প্রায় **১৯০ MHz**, মোট প্রায় **১.২৩ বিলিয়ন ডলার**                                                                                 |
| প্রথম বাণিজ্যিক (সীমিত) চালু | **১ সেপ্টেম্বর ২০২৫** — **Robi** প্রথমে (ঢাকা, চট্টগ্রাম, সিলেটের নির্বাচিত এলাকা); কয়েক ঘণ্টার মধ্যে **Grameenphone (GP)** ঘোষণা দেয় (GP-র CEO আটটি বিভাগীয় শহরে চালুর কথা বলেন) |
| প্রথম ডেমো                   | ২০১৮ (Robi–Huawei, ২৫ জুলাই); Teletalk-এর পরীক্ষামূলক চালু ২০১৮ (ডিসেম্বর)                                                                                                           |
| জুন ২০২৬                     | সরকারি সূত্রে **৪৪০+ স্থানে** সীমিত পরিসরে 5G সেবা (BSS প্রতিবেদন)                                                                                                                   |
| হ্যান্ডসেট                   | 5G-সক্ষম handset-এর অংশ **৫.৭৪% (আগস্ট ২০২৫) → ৮.২৯% (জুলাই ২০২৬)** (তিন প্রধান অপারেটরের নেটওয়ার্কে)                                                                               |
| Banglalink                   | উপলব্ধ প্রতিবেদনে তারা তখনও পূর্ণ বাণিজ্যিক চালু করেনি বলে জানা যায় — ⚠️ **এর পরের অবস্থা নিশ্চিত নই**                                                                              |
| চ্যালেঞ্জ                    | 5G handset-এর স্বল্পতা, use case অপরিণত, গাইডলাইন প্রণয়নে দেরি, বিনিয়োগ-ব্যয়                                                                                                      |

> ⚠️ **সতর্কতা:** এটি দ্রুত বদলানো তথ্য। পরীক্ষার আগের সপ্তাহে সর্বশেষ সংবাদ (BTRC/অপারেটর) দেখে নিন। MCQ-তে সাধারণত **"প্রথম চালুকারী/সাল/ব্যান্ড"** আসে।

## 10.5 Cloud, Fog ও Edge Computing

|                   | **Cloud**                   | **Fog**                                                                | **Edge**                                                |
| ----------------- | --------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------- |
| অবস্থান           | **কেন্দ্রীয় ডেটা সেন্টার** | **Edge ও Cloud-এর মধ্যবর্তী স্তর** (gateway, router, স্থানীয় সার্ভার) | **ডেটা উৎসের সবচেয়ে কাছে** (device/sensor/এজ নোড নিজে) |
| Latency           | **সবচেয়ে বেশি**            | মাঝারি                                                                 | **সবচেয়ে কম**                                          |
| Processing ক্ষমতা | সর্বাধিক                    | মাঝারি                                                                 | সীমিত                                                   |
| Bandwidth ব্যবহার | বেশি                        | কম                                                                     | **সবচেয়ে কম**                                          |
| উদাহরণ            | AWS, Azure                  | Smart factory gateway, স্মার্ট ট্রাফিক লোকাল নোড                       | Self-driving car-এর অন-বোর্ড কম্পিউটার, Smart camera    |

```mermaid
flowchart TD
    D[IoT Devices / Sensors - Edge] --> F[Fog Nodes - Gateway/Router]
    F --> C[Cloud Data Center]
    D -.সরাসরি লোকাল প্রসেসিং.-> D
```

- **Fog Computing** শব্দটি চালু করে **Cisco (≈২০১২)**।
- **কেন Edge/Fog?** Latency কমানো, Bandwidth সাশ্রয়, গোপনীয়তা, Real-time সিদ্ধান্ত।
- ⚠️ **মতভেদ:** কিছু বইয়ে Fog ও Edge প্রায় সমার্থক ধরা হয়; কিছুতে Fog = "নেটওয়ার্ক স্তর", Edge = "device স্তর"। প্রশ্নে "Cisco" বা "Edge ও Cloud-এর মাঝামাঝি" থাকলে **Fog**।

---

# Section 11: AR, VR, MR, Metaverse, Digital Twin, 3D Printing, Drone, Robotics, RPA

## 11.1 AR, VR, MR, XR

|                       | **AR**                                   | **VR**                                     | **MR**                                             |
| --------------------- | ---------------------------------------- | ------------------------------------------ | -------------------------------------------------- |
| পুরো নাম              | Augmented Reality                        | Virtual Reality                            | Mixed Reality                                      |
| ধারণা                 | **বাস্তব জগতের ওপর** ডিজিটাল তথ্য ওভারলে | **সম্পূর্ণ কৃত্রিম পরিবেশ**                | বাস্তব ও ভার্চুয়াল **মিশে পারস্পরিক ক্রিয়া** করে |
| বাস্তব জগৎ দেখা যায়? | **হ্যাঁ**                                | **না**                                     | **হ্যাঁ**                                          |
| Device                | Smartphone, AR glasses                   | **HMD** (Head-Mounted Display), Controller | HoloLens-ধরনের headset                             |
| উদাহরণ                | **Pokémon GO**, Snapchat filter          | VR gaming, flight simulator                | Microsoft **HoloLens**                             |

- **XR (Extended Reality)** = AR + VR + MR-এর ছাতা শব্দ।
- ⚠️ কিছু উৎসে HoloLens-কে AR হিসেবেও ধরা হয়; MR-এর মূল বৈশিষ্ট্য = **ভার্চুয়াল বস্তু বাস্তব পরিবেশের সাথে anchored ও interactive**।
- ব্যবহার: প্রশিক্ষণ, চিকিৎসা, শিক্ষা, গেমিং, রিটেইল। **ব্যাংকিং:** ভার্চুয়াল শাখা/প্রশিক্ষণ।

## 11.2 Metaverse

**Definition:** স্থায়ী, **শেয়ারকৃত, ত্রিমাত্রিক ভার্চুয়াল জগৎ** যেখানে মানুষ avatar দিয়ে কাজ, খেলা, লেনদেন ও সামাজিক যোগাযোগ করে।

- শব্দটি **Neal Stephenson**-এর উপন্যাস **"Snow Crash" (১৯৯২)**-এ প্রথম।
- সহায়ক প্রযুক্তি: VR/AR, Blockchain (মালিকানা), NFT, AI, 5G/6G, Cloud, Digital Twin।
- Facebook ২০২১ সালে নাম বদলে **Meta** রাখে।

## 11.3 Digital Twin

**Definition:** _A Digital Twin is a virtual replica of a physical object, process or system that is continuously updated with real-time data (via IoT sensors) for monitoring, simulation and prediction._

- ধারণা প্রচলন: **Michael Grieves (২০০২)**; **NASA** এর ব্যবহার (Apollo 13 অভিজ্ঞতা থেকে অনুপ্রাণিত)।
- ব্যবহার: **Predictive maintenance**, Smart factory, Smart city, স্বাস্থ্যসেবা।
- ⚠️ **Simulation ≠ Digital Twin:** Digital Twin-এর **বাস্তব ডেটার সাথে দ্বিমুখী/ধারাবাহিক সংযোগ** থাকে।

## 11.4 3D Printing (Additive Manufacturing)

- **Layer-by-layer** (স্তরে স্তরে) বস্তু তৈরি; ডিজিটাল মডেল (**CAD → STL → Slicer → G-code**)।
- **Additive** (যোগ করে) বনাম **Subtractive** (CNC — কেটে বাদ দিয়ে)।
- পদ্ধতি: **FDM** (প্লাস্টিক ফিলামেন্ট গলিয়ে), **SLA** (তরল resin-কে UV আলোয় শক্ত — **Chuck Hull, ১৯৮৪**), **SLS** (পাউডার লেজারে গলিয়ে)।
- ব্যবহার: Prototype, চিকিৎসা (Prosthetics), Aerospace, নির্মাণ।

## 11.5 Drone (UAV)

- **UAV (Unmanned Aerial Vehicle)** — চালকবিহীন বিমান; দূরনিয়ন্ত্রিত বা স্বায়ত্তশাসিত।
- উপাদান: Frame, Motor, **ESC**, **Flight Controller**, Propeller, Battery, **GPS**, Camera/Sensor।
- ধরন: **Multirotor** (quadcopter, VTOL), **Fixed-wing** (দূরপাল্লা)।
- ব্যবহার: কৃষি (কীটনাশক ছিটানো/নজরদারি), মানচিত্রায়ন, ত্রাণ, ডেলিভারি, নজরদারি। ⚠️ বাংলাদেশে ব্যবহারে অনুমোদন-সংক্রান্ত নিয়মাবলির বিস্তারিত নিয়ে নিশ্চিত নই।

## 11.6 Robotics

- Robot = **Sensor + Controller + Actuator**-যুক্ত যন্ত্র।
- "Robot" শব্দ: **Karel Čapek**-এর নাটক **R.U.R. (১৯২০)**।
- **Asimov-এর তিন সূত্র:** (১) মানুষের ক্ষতি করবে না (২) মানুষের আদেশ মানবে (১ম সূত্র লঙ্ঘন না করলে) (৩) নিজেকে রক্ষা করবে (১ম ও ২য় লঙ্ঘন না করলে)। (পরে "Zeroth law" যোগ — মানবজাতির ক্ষতি নয়)
- ধরন: **Industrial robot**, **Service robot**, **Humanoid**, **Cobot** (মানুষের সাথে সহযোগী), Mobile/Autonomous robot।

## 11.7 RPA (Robotic Process Automation)

**Definition:** _RPA uses software "bots" to mimic human interactions with digital systems (UI-level) and automate repetitive, rule-based tasks._

- **কোনো ভৌত রোবট নয়** — সফটওয়্যার bot।
- **Rule-based, কাঠামোবদ্ধ, পুনরাবৃত্তিমূলক** কাজ; UI-স্তরে কাজ করে (ক্লিক, কপি-পেস্ট, ফর্ম পূরণ)।
- টুল: **UiPath, Automation Anywhere, Blue Prism**।
- ধরন: **Attended** (ব্যবহারকারীর সাথে) বনাম **Unattended** (স্বয়ংক্রিয়)।
- **ব্যাংকিং ব্যবহার:** KYC যাচাই, Account opening, Reconciliation, Loan processing, রিপোর্ট তৈরি।

| RPA বনাম AI                                     |
| ----------------------------------------------- |
| **RPA** = নির্দেশিত নিয়ম অনুসরণ (**শেখে না**)  |
| **AI/ML** = ডেটা থেকে **শেখে ও সিদ্ধান্ত নেয়** |
| **Intelligent Automation** = RPA + AI           |

---

# Section 12: Quantum Computing ও Post-Quantum Cryptography

## 12.1 Quantum Computing Basics

**Definition:** _Quantum computing uses quantum-mechanical phenomena — superposition, entanglement and interference — to process information using qubits._

| ধারণা                   | ব্যাখ্যা                                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| **Classical bit**       | **0 অথবা 1**                                                                                        |
| **Qubit (Quantum bit)** | **0, 1, অথবা দুটির superposition**                                                                  |
| **Superposition**       | একই সময়ে একাধিক অবস্থায় থাকা (মাপার সময় একটি মানে **collapse** করে)                              |
| **Entanglement**        | দুই বা ততোধিক qubit এমনভাবে সংযুক্ত যে একটির মাপের ফল অন্যটির সাথে **সম্পর্কিত**, দূরত্ব নির্বিশেষে |
| **Interference**        | সঠিক উত্তরের সম্ভাবনা বাড়ায়, ভুলের কমায়                                                          |
| **Decoherence**         | পরিবেশের প্রভাবে quantum অবস্থা নষ্ট হওয়া — **প্রধান চ্যালেঞ্জ**                                   |
| **Quantum Gate**        | Hadamard (superposition তৈরি), **CNOT** (entanglement), Pauli-X (NOT-এর মতো)                        |

```text
n টি qubit → 2^n টি অবস্থা একসাথে উপস্থাপন সম্ভব
উদাহরণ: 10 qubit → 2^10 = 1024 অবস্থা;   20 qubit → 2^20 = 1,048,576
```

> ⚠️ **Trap (Entanglement):** এটি দিয়ে **আলোর চেয়ে দ্রুত তথ্য পাঠানো যায় না**; সম্পর্কিত ফল বোঝার জন্য সাধারণ (classical) যোগাযোগও লাগে।
> ⚠️ **Trap:** Quantum computer সব সমস্যায় দ্রুত নয়; নির্দিষ্ট সমস্যায় (factoring, search, simulation) সুবিধা। এটি **classical computer-এর প্রতিস্থাপন নয়**।

### Quantum Supremacy / Advantage

- **Quantum Supremacy:** quantum কম্পিউটার এমন কাজ করে যা সেরা classical supercomputer-এর পক্ষে বাস্তবসম্মত সময়ে সম্ভব নয়। **Google (২০১৯) — Sycamore, ৫৩ qubit** দাবি করে। ⚠️ IBM এই দাবির বিরোধিতা করেছিল — **মতভেদ আছে**।
- **NISQ** = Noisy Intermediate-Scale Quantum (বর্তমান যুগ)।
- Hardware ধরন: **Superconducting** (IBM, Google; প্রায় শূন্য কেলভিনের কাছাকাছি তাপমাত্রা), **Trapped ion** (IonQ), **Photonic**।

## 12.2 Quantum Algorithms ও ক্রিপ্টোগ্রাফির ঝুঁকি

| Algorithm    | উদ্ভাবক/সাল          | কাজ                                                                            | প্রভাব                                                     |
| ------------ | -------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| **Shor's**   | Peter Shor, **১৯৯৪** | বড় সংখ্যার **factorization** ও **discrete logarithm** দ্রুত (polynomial time) | **RSA, ECC, Diffie–Hellman ভেঙে যাবে**                     |
| **Grover's** | Lov Grover, **১৯৯৬** | Unsorted search-এ **quadratic speedup** (O(√N))                                | **Symmetric key-এর কার্যকর শক্তি অর্ধেক**; Hash-ও প্রভাবিত |

```text
Grover প্রভাব:  k-bit symmetric key → কার্যকর নিরাপত্তা ≈ k/2 bit
AES-128 → ≈ 64 bit (দুর্বল);   AES-256 → ≈ 128 bit (এখনও নিরাপদ)
সমাধান: AES-256 ব্যবহার, Hash-এর output দীর্ঘ করা
```

> **"Harvest Now, Decrypt Later":** আজ এনক্রিপ্টেড ডেটা চুরি করে রেখে ভবিষ্যতে quantum computer দিয়ে ডিক্রিপ্ট করার ঝুঁকি — ব্যাংকিং-এর দীর্ঘমেয়াদি গোপন ডেটার জন্য বিশেষ উদ্বেগ।

## 12.3 Post-Quantum Cryptography (PQC)

**Definition:** _PQC consists of classical (non-quantum) cryptographic algorithms designed to be secure against attacks by both classical and quantum computers._

### PQC বনাম QKD (পার্থক্য)

|        | **PQC**                            | **QKD** (Quantum Key Distribution)           |
| ------ | ---------------------------------- | -------------------------------------------- |
| ধরন    | **গাণিতিক (সফটওয়্যার) algorithm** | **কোয়ান্টাম পদার্থবিদ্যা-ভিত্তিক hardware** |
| চলে    | বিদ্যমান কম্পিউটার/নেটওয়ার্কে     | বিশেষ অপটিক্যাল চ্যানেলে                     |
| উদাহরণ | ML-KEM, ML-DSA                     | **BB84** (Bennett & Brassard, ১৯৮৪)          |

### PQC-র প্রধান পরিবার

**Lattice-based** (সবচেয়ে প্রতিশ্রুতিশীল), **Hash-based**, **Code-based**, **Multivariate**, (Isogeny-ভিত্তিক SIKE ২০২২ সালে ভেঙে যায়)।

### NIST PQC Standardization

| ঘটনা           | তথ্য                                                                                                                          |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| ২০১৬           | NIST PQC প্রতিযোগিতা শুরু                                                                                                     |
| ২০২২           | প্রথম নির্বাচিত: **CRYSTALS-Kyber** (KEM), **CRYSTALS-Dilithium**, **FALCON**, **SPHINCS+** (Signature)                       |
| **আগস্ট ২০২৪** | প্রথম তিনটি চূড়ান্ত মান: **FIPS 203 (ML-KEM** ← Kyber), **FIPS 204 (ML-DSA** ← Dilithium), **FIPS 205 (SLH-DSA** ← SPHINCS+) |
| FALCON         | **FN-DSA** নামে মান প্রক্রিয়াধীন (⚠️ চূড়ান্ত অবস্থা নিশ্চিত নই)                                                             |
| ২০২৫           | **HQC** (code-based) ব্যাকআপ KEM হিসেবে নির্বাচিত বলে আমার জানা — ⚠️ বিস্তারিত নিশ্চিত নই                                     |

> **KEM** = Key Encapsulation Mechanism (কী বিনিময়/এনক্যাপসুলেশন); **DSA** = Digital Signature Algorithm।
> **Crypto-agility:** দ্রুত অ্যালগরিদম বদলাতে পারার সক্ষমতা — ব্যাংকের migration পরিকল্পনায় গুরুত্বপূর্ণ।

---

# Section 13: Green Computing, E-waste, Digital Bangladesh ও Smart Bangladesh

## 13.1 Green Computing

**Definition:** _Green Computing (Green IT) is the environmentally responsible and eco-friendly use of computers and related resources — reducing energy use, carbon footprint and e-waste across the product life-cycle._

### নীতি ও অনুশীলন

| ক্ষেত্র                       | পদক্ষেপ                                                          |
| ----------------------------- | ---------------------------------------------------------------- |
| **Energy efficiency**         | **Energy Star** সার্টিফায়েড device; Power management/Sleep mode |
| **Virtualization & Cloud**    | কম ভৌত সার্ভারে বেশি কাজ → বিদ্যুৎ সাশ্রয়                       |
| **Data Centre**               | দক্ষ কুলিং, **Liquid cooling**, নবায়নযোগ্য শক্তি                |
| **Reduce, Reuse, Recycle**    | আয়ু বাড়ানো, পুনর্ব্যবহার, নিরাপদ রিসাইকেল                      |
| **Paperless office**          | e-document, e-filing                                             |
| **Telecommuting/Remote work** | যাতায়াত-জনিত কার্বন কমায়                                       |
| **Eco-design**                | কম বিষাক্ত উপাদান, মডুলার/মেরামতযোগ্য                            |

### PUE (Power Usage Effectiveness)

```text
PUE = Total Facility Energy / IT Equipment Energy
আদর্শ মান = 1.0   (যত কম, তত ভালো; PUE 2.0 মানে IT-এর সমপরিমাণ বিদ্যুৎ অতিরিক্ত খরচ হচ্ছে)
উদাহরণ: মোট 1500 kWh, IT 1000 kWh → PUE = 1.5
```

> **Carbon Footprint:** কার্যক্রমের ফলে নির্গত মোট গ্রিনহাউস গ্যাস (CO₂ সমতুল্য)।
> **Green Banking (Bangladesh Bank):** পরিবেশবান্ধব ব্যাংকিং নীতিমালা চালু হয়েছে (গাইডলাইন ~২০১১; **Sustainable Finance Policy ~২০২০**)। ⚠️ সাল স্মৃতি থেকে — সঠিক সাল পরীক্ষার আগে যাচাই করুন।

## 13.2 E-waste (Electronic Waste)

**Definition:** _E-waste is discarded electrical and electronic equipment — computers, phones, TVs, batteries, etc. — that has reached end of life._

| বিষয়                           | তথ্য                                                                                          |
| ------------------------------- | --------------------------------------------------------------------------------------------- |
| **বিষাক্ত উপাদান**              | **Lead (সীসা), Mercury (পারদ), Cadmium, Arsenic, Chromium, Brominated flame retardants**      |
| ক্ষতি                           | মাটি-পানি দূষণ, স্বাস্থ্যঝুঁকি (বিশেষত অনানুষ্ঠানিক রিসাইকেলিংয়ে)                            |
| **মূল্যবান উপাদান**             | সোনা, রূপা, তামা (**Urban mining**)                                                           |
| **Global E-waste Monitor 2024** | ২০২২ সালে বিশ্বে প্রায় **৬২ মিলিয়ন টন** e-waste; মাত্র প্রায় **২২%** নথিভুক্তভাবে রিসাইকেল |

### আন্তর্জাতিক কাঠামো

| নাম                                             | বিষয়                                               |
| ----------------------------------------------- | --------------------------------------------------- |
| **Basel Convention** (১৯৮৯ গৃহীত; ১৯৯২ কার্যকর) | **বিপজ্জনক বর্জ্যের আন্তঃসীমান্ত চলাচল** নিয়ন্ত্রণ |
| **RoHS** (EU)                                   | ইলেকট্রনিক্সে **বিপজ্জনক পদার্থের ব্যবহার সীমিত**   |
| **WEEE Directive** (EU)                         | e-waste সংগ্রহ ও রিসাইকেল                           |
| **EPR** (Extended Producer Responsibility)      | **উৎপাদকই** পণ্যের জীবনান্তের দায় বহন করে          |

### ব্যবস্থাপনার ধাপ

**Reduce → Reuse → Refurbish → Recycle → Safe Disposal**

> 🇧🇩 বাংলাদেশে **"বিপজ্জনক বর্জ্য (ই-বর্জ্য) ব্যবস্থাপনা বিধিমালা, ২০২১"** প্রণীত (পরিবেশ মন্ত্রণালয়)। ⚠️ সাল ও নাম স্মৃতি থেকে; বাস্তবায়ন-অবস্থা নিশ্চিত নই।

## 13.3 Digital Bangladesh (Vision 2021)

- ২০০৮ সালের নির্বাচনী ইশতেহারে ঘোষিত; লক্ষ্য **২০২১ সালের মধ্যে** প্রযুক্তিনির্ভর সেবা, **"রূপকল্প ২০২১"**।
- **Digital Bangladesh-এর ৪ স্তম্ভ:**
  1. **Human Resource Development** (মানবসম্পদ উন্নয়ন)
  2. **Connecting Citizens** (জনগণকে সংযুক্ত করা)
  3. **Digital Government** (e-Government)
  4. **Promotion of ICT Industry** (ICT শিল্পের বিকাশ)
- **মাইলফলক (উদাহরণ):** **a2i** (Access to Information) কর্মসূচি; **Union Digital Centre (UDC)**; জাতীয় তথ্য বাতায়ন; **৯৯৯** জরুরি সেবা; **Bangabandhu Satellite-1** (উৎক্ষেপণ **১২ মে ২০১৮**, দেশের প্রথম geostationary যোগাযোগ উপগ্রহ); হাই-টেক পার্ক; **Bangla QR**; জাতীয় ডেটা সেন্টার; **SEA-ME-WE** সাবমেরিন ক্যাবল।
- ⚠️ নির্দিষ্ট সাল/সংখ্যা নিয়ে সন্দেহ হলে সরকারি সূত্র দেখুন।

## 13.4 Smart Bangladesh (Vision 2041)

- ঘোষিত: **১২ ডিসেম্বর ২০২২** (Digital Bangladesh Day-তে); লক্ষ্য **২০৪১ সালের মধ্যে উন্নত, স্মার্ট বাংলাদেশ**।
- **Smart Bangladesh-এর ৪ স্তম্ভ:**

| স্তম্ভ               | মূল ধারণা                                                    |
| -------------------- | ------------------------------------------------------------ |
| **Smart Citizen**    | ডিজিটাল-দক্ষ, প্রযুক্তি-সচেতন নাগরিক                         |
| **Smart Economy**    | **ক্যাশলেস**, জ্ঞানভিত্তিক, ই-কমার্স/Fintech-নির্ভর অর্থনীতি |
| **Smart Government** | **কাগজবিহীন, ডেটা-চালিত, স্বচ্ছ** সরকার                      |
| **Smart Society**    | অন্তর্ভুক্তিমূলক, টেকসই, প্রযুক্তি-সমর্থিত সমাজ              |

> ⚠️ **Trap:** Digital Bangladesh-এর ৪ স্তম্ভ (HRD, Connecting Citizens, e-Government, ICT Industry) ≠ Smart Bangladesh-এর ৪ স্তম্ভ (Citizen, Economy, Government, Society)।
> ⚠️ **নিশ্চিত নই:** ২০২৪-পরবর্তী রাজনৈতিক পরিবর্তনের পর নীতির নাম/অগ্রাধিকার কতটা বদলেছে। তবে প্রতিযোগিতামূলক পরীক্ষায় উপরের কাঠামোই সাধারণত জিজ্ঞাসা করা হয়।

## 13.5 Bangladesh Bank-এর প্রেক্ষাপটে প্রাসঙ্গিক উদ্যোগ

| উদ্যোগ                                  | সংক্ষেপে                                                                                             |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **BEFTN**                               | Bangladesh Electronic Funds Transfer Network — ব্যাচ-ভিত্তিক ইলেকট্রনিক ফান্ড ট্রান্সফার (বেতন, বিল) |
| **RTGS**                                | Real Time Gross Settlement — **বড় মূল্যের** তাৎক্ষণিক নিষ্পত্তি                                     |
| **NPSB**                                | National Payment Switch Bangladesh — আন্তঃব্যাংক কার্ড/ডিজিটাল লেনদেন সুইচ                           |
| **MFS**                                 | Mobile Financial Services (bKash, Nagad, Rocket ইত্যাদি)                                             |
| **Bangla QR**                           | **QR-ভিত্তিক আন্তঃঅপারেবল** পেমেন্ট মান                                                              |
| **e-KYC (BFIU গাইডলাইন)**               | ডিজিটাল গ্রাহক শনাক্তকরণ                                                                             |
| **Green Banking / Sustainable Finance** | পরিবেশবান্ধব অর্থায়ন                                                                                |
| **Regulatory Sandbox**                  | নতুন Fintech পরীক্ষার নিয়ন্ত্রিত পরিবেশ (⚠️ বিস্তারিত নিশ্চিত নই)                                   |

> ⚠️ বিভিন্ন সিস্টেমের চালুর সাল নিয়ে আমি নিশ্চিত নই; তাই সেগুলো এখানে বাদ দেওয়া হয়েছে। Fintech/Payment Systems চ্যাপ্টারে বিস্তারিত থাকলে সেখানে দেখুন।

---

# Quick Revision ও Memory Tricks (Part 3)

### এক লাইনের পার্থক্য

| তুলনা                      | সংক্ষেপে                                                                   |
| -------------------------- | -------------------------------------------------------------------------- |
| PoW vs PoS                 | **Computing power** vs **Coin stake**                                      |
| Public vs Private chain    | **যে কেউ** vs **অনুমোদিত**                                                 |
| eMBB / URLLC / mMTC        | **গতি / নির্ভরযোগ্য-কম latency / বিপুল IoT**                               |
| Edge vs Fog vs Cloud       | **Device-এ** vs **মাঝখানে** vs **কেন্দ্রে**                                |
| AR vs VR vs MR             | **ওভারলে** vs **সম্পূর্ণ কৃত্রিম** vs **মিশ্র ও interactive**              |
| Digital Twin vs Simulation | **রিয়েল-টাইম সংযুক্ত** vs **স্বতন্ত্র মডেল**                              |
| 3D Printing vs CNC         | **Additive** vs **Subtractive**                                            |
| RPA vs AI                  | **নিয়ম মানে** vs **শেখে**                                                 |
| Shor vs Grover             | **Factoring (RSA ভাঙে)** vs **Search (key অর্ধেক)**                        |
| PQC vs QKD                 | **Software algorithm** vs **Quantum hardware**                             |
| Digital vs Smart BD        | **২০২১, HRD/Citizens/e-Gov/ICT** vs **২০৪১, Citizen/Economy/Govt/Society** |

### 🧠 Mnemonics

- **Blockchain = "Hash দিয়ে শিকল":** প্রতিটি block-এ **আগের block-এর hash**।
- **5G = "E-U-M":** **e**MBB, **U**RLLC, **m**MTC → (গতি – নির্ভরতা – সংখ্যা)।
- **Shor = "S-Shatters RSA"; Grover = "G-Gives half key"**।
- **Smart BD = C-E-G-S:** **C**itizen, **E**conomy, **G**overnment, **S**ociety।
- **Digital BD = H-C-D-I:** Human resource, Connecting citizens, Digital government, Industry (ICT)।
- **PUE আদর্শ = 1.0।**
- **FIPS 203 = KEM (Kyber); 204 = Signature (Dilithium); 205 = SPHINCS+** → **২০৩ = চাবি, ২০৪ ও ২০৫ = সই।**

### ⚠️ Top Exam Traps

1. **Blockchain ≠ Cryptocurrency**; Bangladesh Bank ক্রিপ্টো **অবৈধ/অস্বীকৃত** বলে সতর্ক করেছে।
2. **Bitcoin = PoW; Ethereum (২০২২-পরে) = PoS।**
3. **Hyperledger Fabric = Permissioned।**
4. **Entanglement দিয়ে FTL যোগাযোগ হয় না।**
5. **Shor → RSA/ECC; Grover → AES-key অর্ধেক (AES-256 নিরাপদ)।**
6. **PQC = classical algorithm; QKD = quantum hardware।**
7. **Fog = Edge ও Cloud-এর মাঝামাঝি, নামকর্তা Cisco।**
8. **3D Printing = Additive।**
9. **RPA কোনো ভৌত রোবট নয়।**
10. **Digital ও Smart Bangladesh-এর স্তম্ভ গুলিয়ে ফেলো না।**
11. বাংলাদেশে প্রথম 5G (সীমিত বাণিজ্যিক) — **Robi, ১ সেপ্টেম্বর ২০২৫** (GP কয়েক ঘণ্টা পরে)।

---

# Important MCQs — Part 3

> **Difficulty:** Easy = ১–৬ | Medium = ৭–১৪ | Tricky = ১৫–২০
> **Answer বণ্টন:** ক = ৫, খ = ৫, গ = ৫, ঘ = ৫

---

**১. (Easy)** Bitcoin-এর whitepaper (২০০৮) কে প্রকাশ করেন?
ক) Vitalik Buterin খ) Satoshi Nakamoto (ছদ্মনাম) গ) Charlie Lee ঘ) Nick Szabo

✅ **উত্তর: খ) Satoshi Nakamoto**
📝 পরিচয় অজানা; নামটি ছদ্মনাম বলে ধরা হয়।
❌ ক) Ethereum-এর সহ-প্রতিষ্ঠাতা। গ) Litecoin-এর স্রষ্টা। ঘ) Smart contract ধারণার প্রবক্তা।

---

**২. (Easy)** 5G-র URLLC-এর পূর্ণরূপ কী?
ক) Ultra-Rapid Local Link Communication খ) Unified Radio Low-Latency Connectivity গ) Ultra-Reliable Long-range Communication ঘ) Ultra-Reliable Low-Latency Communications

✅ **উত্তর: ঘ) Ultra-Reliable Low-Latency Communications**
📝 Self-driving, remote surgery-র মতো ক্ষেত্রে গুরুত্বপূর্ণ।
❌ ক, খ, গ — বানানো/ভুল পূর্ণরূপ।

---

**৩. (Easy)** ITU IMT-2020 অনুযায়ী 5G-র latency-র লক্ষ্যমাত্রা প্রায় কত?
ক) 1 ms খ) 10 ms গ) 50 ms ঘ) 100 ms

✅ **উত্তর: ক) 1 ms**
📝 URLLC-এর লক্ষ্য প্রায় ১ মিলিসেকেন্ড।
❌ খ, গ, ঘ — 4G-র কাছাকাছি বা তার চেয়ে বেশি মান।

---

**৪. (Easy)** একটি qubit সম্পর্কে সঠিক কোনটি?
ক) কেবল 0 হতে পারে খ) কেবল 1 হতে পারে গ) 0 ও 1-এর superposition-এ থাকতে পারে ঘ) কেবল −1 হতে পারে

✅ **উত্তর: গ)**
📝 Classical bit-এর মতো নির্দিষ্ট 0/1 নয়; মাপার আগে superposition।
❌ ক, খ) Classical bit-এর বৈশিষ্ট্য। ঘ) ভিত্তিহীন।

---

**৫. (Easy)** নিচের কোনটি Smart Bangladesh-এর চার স্তম্ভের অন্তর্ভুক্ত নয়?
ক) Smart Citizen খ) Smart Industry গ) Smart Economy ঘ) Smart Government

✅ **উত্তর: খ) Smart Industry**
📝 চার স্তম্ভ: Smart Citizen, Smart Economy, Smart Government, Smart Society।
❌ ক, গ, ঘ — তিনটিই স্তম্ভ।

---

**৬. (Easy)** "Digital Bangladesh" রূপকল্পের লক্ষ্যবর্ষ কোনটি?
ক) 2030 খ) 2041 গ) 2025 ঘ) 2021

✅ **উত্তর: ঘ) 2021**
📝 রূপকল্প ২০২১ = Digital Bangladesh।
❌ খ) Smart Bangladesh (Vision 2041)। ক, গ) অপ্রাসঙ্গিক।

---

**৭. (Medium)** Bitcoin কোন Consensus Mechanism ব্যবহার করে?
ক) Proof of Work খ) Proof of Stake গ) PBFT ঘ) Proof of Authority

✅ **উত্তর: ক) Proof of Work**
📝 Miner hash-ধাঁধা সমাধান করে block যোগ করে।
❌ খ) Ethereum (২০২২-এর পর)। গ, ঘ) Permissioned নেটওয়ার্কে ব্যবহৃত।

---

**৮. (Medium)** Hyperledger Fabric কোন ধরনের Blockchain?
ক) Public, Permissionless খ) সম্পূর্ণ বেনামি ক্রিপ্টো-নেটওয়ার্ক গ) Permissioned (Enterprise/Consortium) ঘ) Quantum Blockchain

✅ **উত্তর: গ) Permissioned**
📝 অংশগ্রহণকারীরা পরিচিত ও অনুমোদিত — Enterprise ব্যবহারে।
❌ ক) Bitcoin/Ethereum-এর ধরন। খ) এর উদ্দেশ্য নয়। ঘ) এমন ধরন নেই।

---

**৯. (Medium)** Shor's Algorithm কোন সমস্যা দ্রুত সমাধান করে RSA-কে ঝুঁকিতে ফেলে?
ক) তালিকা সাজানো খ) Unsorted database search গ) Hash collision ঘ) বড় সংখ্যাকে মৌলিক উৎপাদকে বিশ্লেষণ

✅ **উত্তর: ঘ) Integer factorization**
📝 RSA-র নিরাপত্তা factoring-এর কঠিনতার উপর নির্ভরশীল।
❌ খ) এটি Grover's-এর কাজ। ক, গ) Shor-এর মূল লক্ষ্য নয়।

---

**১০. (Medium)** বাংলাদেশে ই-বর্জ্য ব্যবস্থাপনার জন্য প্রণীত বিধিমালাটি কোন সালের?
ক) ২০০৮ খ) ২০১৫ গ) ২০২১ ঘ) ২০২৪

✅ **উত্তর: গ) ২০২১**
📝 "বিপজ্জনক বর্জ্য (ই-বর্জ্য) ব্যবস্থাপনা বিধিমালা, ২০২১"।
⚠️ সালটি আমার স্মৃতি-ভিত্তিক; পরীক্ষার আগে একবার যাচাই করে নিন।
❌ ক, খ, ঘ — প্রণীত বিধিমালার সাল নয় বলে আমার জানা।

---

**১১. (Medium)** যে প্রযুক্তি ব্যবহারকারীকে Head-Mounted Display-র মাধ্যমে সম্পূর্ণ কৃত্রিম পরিবেশে নিমজ্জিত করে এবং বাস্তব জগৎ আড়াল করে দেয়, সেটি কোনটি?
ক) AR খ) VR গ) MR ঘ) Digital Twin

✅ **উত্তর: খ) VR**
📝 পূর্ণ immersion = Virtual Reality।
❌ ক) বাস্তবের ওপর ওভারলে। গ) বাস্তব ও ভার্চুয়ালের মিশ্র। ঘ) ভৌত বস্তুর ভার্চুয়াল প্রতিলিপি।

---

**১২. (Medium)** 3D Printing-এর অপর নাম কী?
ক) Additive Manufacturing খ) Subtractive Manufacturing গ) Injection Molding ঘ) CNC Milling

✅ **উত্তর: ক) Additive Manufacturing**
📝 স্তরে স্তরে উপাদান যোগ করে বস্তু তৈরি।
❌ খ, ঘ) কেটে/ছেঁটে বাদ দিয়ে তৈরি। গ) ছাঁচে ঢালাই।

---

**১৩. (Medium)** RPA সম্পর্কে সঠিক বিবৃতি কোনটি?
ক) নিজে শেখে ও নতুন নিয়ম তৈরি করে খ) সফটওয়্যার bot দিয়ে মানুষের UI-ভিত্তিক পুনরাবৃত্তিমূলক, নিয়মভিত্তিক কাজ অনুকরণ করে গ) একটি রোবটিক বাহু ঘ) কেবল hardware-ভিত্তিক সিস্টেম

✅ **উত্তর: খ)**
📝 UiPath, Automation Anywhere, Blue Prism — জনপ্রিয় টুল।
❌ ক) এটি AI/ML-এর বৈশিষ্ট্য। গ, ঘ) RPA সফটওয়্যার, ভৌত রোবট নয়।

---

**১৪. (Medium)** Blockchain-এ কোনো block-এর ডেটা বদলালে সহজে ধরা পড়ে কারণ প্রতিটি block-এ সংরক্ষিত থাকে—
ক) পরবর্তী block-এর সম্পূর্ণ ডেটা খ) ব্যবহারকারীর পাসওয়ার্ড গ) পূর্ববর্তী block-এর hash ঘ) কেবল timestamp

✅ **উত্তর: গ) পূর্ববর্তী block-এর hash**
📝 একটি block বদলালে তার hash বদলায়, ফলে পরের block-এর "previous hash" আর মেলে না।
❌ ক) এমন গঠন নয়। খ) Blockchain-এ পাসওয়ার্ড থাকে না। ঘ) শুধু timestamp দিয়ে শৃঙ্খল তৈরি হয় না।

---

**১৫. (Tricky)** Grover's Algorithm বাস্তবায়িত হলে AES-256-এর কার্যকর নিরাপত্তা প্রায় কত bit-এ নেমে আসে?
ক) 128 bit খ) 256 bit গ) 64 bit ঘ) 0 bit

✅ **উত্তর: ক) 128 bit**
📝 Grover: k-bit key → ≈ k/2 bit; ফলে AES-256 ≈ 128 bit (এখনও নিরাপদ), AES-128 ≈ 64 bit।
❌ খ) প্রভাব নেই ধরলে ভুল। গ) এটি AES-128-এর ক্ষেত্রে। ঘ) Shor-ভীতির সাথে গুলিয়ে ফেলা; AES সম্পূর্ণ ভাঙে না।

---

**১৬. (Tricky)** NIST-এর ২০২৪ সালে প্রকাশিত PQC মানগুলোর মধ্যে কোনটি **Key Encapsulation** মেকানিজম?
ক) ML-DSA (FIPS 204) খ) SLH-DSA (FIPS 205) গ) RSA-4096 ঘ) ML-KEM (FIPS 203)

✅ **উত্তর: ঘ) ML-KEM (FIPS 203)**
📝 ML-KEM = CRYSTALS-Kyber-ভিত্তিক; KEM = কী বিনিময়/এনক্যাপসুলেশন।
❌ ক, খ) এগুলো **Digital Signature** মান। গ) RSA quantum-দুর্বল, PQC নয়।

---

**১৭. (Tricky)** Edge device ও Cloud-এর মাঝামাঝি স্তরে (router/gateway/স্থানীয় সার্ভারে) ডেটা প্রসেস করার ধারণাটি সাধারণত কী নামে পরিচিত, যার নামকর্তা হিসেবে Cisco-কে ধরা হয়?
ক) Edge Computing খ) Fog Computing গ) Grid Computing ঘ) Cluster Computing

✅ **উত্তর: খ) Fog Computing**
📝 Fog = Edge ও Cloud-এর মধ্যবর্তী স্তর।
⚠️ কিছু বইয়ে Fog ও Edge প্রায় সমার্থক — প্রশ্নে "মাঝামাঝি/Cisco" থাকলে Fog।
❌ ক) ডেটা উৎসের একদম কাছে/device-এই। গ, ঘ) ভিন্ন ধারণা (সমান্তরাল/বিতরিত কম্পিউটিং)।

---

**১৮. (Tricky)** একজন ব্যবহারকারী headset পরে ভার্চুয়াল বস্তুকে বাস্তব টেবিলের ওপর রেখে হাত দিয়ে নাড়াচাড়া করতে পারছেন, এবং বস্তুটি বাস্তব পরিবেশের সাথে anchored ও interactive। এটি কোন প্রযুক্তির বৈশিষ্ট্য?
ক) MR খ) VR গ) শুধু AR (সাধারণ ওভারলে) ঘ) 3D Printing

✅ **উত্তর: ক) MR (Mixed Reality)**
📝 বাস্তব ও ভার্চুয়ালের পারস্পরিক ক্রিয়া = MR।
⚠️ কিছু উৎসে HoloLens-ধরনের ডিভাইসকে AR-ও বলা হয়।
❌ খ) বাস্তব জগৎ আড়াল করে। গ) সাধারণ AR-এ (যেমন Pokémon GO) মূলত ওভারলে, গভীর interaction নেই। ঘ) সম্পর্কহীন।

---

**১৯. (Tricky)** Quantum Entanglement সম্পর্কে সঠিক কোনটি?
ক) এটি দিয়ে আলোর চেয়ে দ্রুত তথ্য পাঠানো যায় খ) Entangled qubit-গুলো পরস্পর সম্পূর্ণ অনির্ভরশীল গ) এটি কেবল classical bit-এ সম্ভব ঘ) Entangled qubit-এর মাপের ফল পরস্পর সম্পর্কিত, কিন্তু এর দ্বারা এককভাবে আলোর চেয়ে দ্রুত যোগাযোগ সম্ভব নয়

✅ **উত্তর: ঘ)**
📝 সম্পর্কিত ফল পেতে ও বুঝতে classical যোগাযোগ লাগে।
❌ ক) জনপ্রিয় ভুল ধারণা। খ) বিপরীত — সম্পর্কিত। গ) Entanglement quantum ধারণা।

---

**২০. (Tricky)** বাংলাদেশে ১ সেপ্টেম্বর ২০২৫ তারিখে প্রথম সীমিত বাণিজ্যিক 5G চালুর ঘোষণা কোন অপারেটর সবার আগে দেয়?
ক) Teletalk খ) Banglalink গ) Robi ঘ) Grameenphone

✅ **উত্তর: গ) Robi**
📝 Robi আগে চালু করে; কয়েক ঘণ্টা পর Grameenphone অনুসরণ করে।
⚠️ সময়-সংবেদনশীল তথ্য — সর্বশেষ অবস্থা যাচাই করুন।
❌ ক, খ) তখন বাণিজ্যিকভাবে চালু করেনি। ঘ) GP পরে চালু করে (সবার আগে নয়)।

---

> ✅ **Part 3 সমাপ্ত — পুরো Chapter "Emerging Technologies and Big Data" সম্পূর্ণ।**
> 📌 **মোট MCQ:** ৬০টি (প্রতি Part-এ ২০টি)। **পরামর্শ:** ⚠️ চিহ্নিত অংশগুলো (বিশেষত বাংলাদেশের সাল/সাম্প্রতিক তথ্য) পরীক্ষার আগে একবার যাচাই করে নিন।
