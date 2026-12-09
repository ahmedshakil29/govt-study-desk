# ch12-Data Center & Cloud - Part 1

# 📘 Data Centre, Cloud Computing and Virtualization — Part 1

### Data Centre Components, Tier Levels, DR/Backup/HA ও Storage Technologies

> **Exam:** Bangladesh Bank Assistant Director (ICT) — Preliminary MCQ (ভুল উত্তরে −0.25)
> **Source:** নিজের জ্ঞান (Uptime Institute, ANSI/TIA-942, ASHRAE, NIST ইত্যাদির সাধারণ মান)
> **Part 1 কভার করে:** Subtopic 1–4 | **Part 2:** Subtopic 5–10 | **Part 3:** Bangladesh Context

---

## 📑 সূচিপত্র

- [Section A: Data Centre Components](#section-a-data-centre-components)
- [Section B: Tier Levels, Standards ও Efficiency](#section-b-tier-levels-standards-ও-efficiency)
- [Section C: Disaster Recovery, Backup ও High Availability](#section-c-disaster-recovery-backup-ও-high-availability)
- [Section D: Storage Technologies](#section-d-storage-technologies)
- [Common Confusions & Exam Traps](#-common-confusions--exam-traps-part-1)
- [Quick Revision ও Mnemonics](#-quick-revision--memory-tricks-part-1)
- [MCQ (20টি)](#-important-mcqs-part-1)

---

# Section A: Data Centre Components

## A.1 Introduction ও Definition

> **Data Centre (DC):** A dedicated facility that houses an organization's critical IT infrastructure — servers, storage, networking equipment — together with the supporting **power, cooling, fire protection and physical security** systems.

বাংলায়: Data Centre হলো এমন একটি বিশেষ ভবন/কক্ষ যেখানে ব্যাংক, সরকার বা কোম্পানির server, storage ও network যন্ত্র **২৪×৭ নিরবচ্ছিন্নভাবে** চালু রাখা হয়। শুধু কম্পিউটার রাখলেই DC হয় না; **বিদ্যুৎ, ঠান্ডা রাখা, আগুন থেকে সুরক্ষা ও নিরাপত্তা**—সব মিলিয়েই DC।

**বাস্তব উদাহরণ:** আপনি ATM থেকে টাকা তুললে বা bKash-এ send money করলে অনুরোধটি শেষ পর্যন্ত কোনো ব্যাংক/MFS-এর Data Centre-র server-এ যায়। DC বন্ধ হলে সেবা বন্ধ।

### DC-এর দুটি ভাগ (concept)

| ভাগ                                           | অন্তর্ভুক্ত                                                         |
| --------------------------------------------- | ------------------------------------------------------------------- |
| **IT Infrastructure** (কাজের যন্ত্র)          | Server, Storage, Network (switch/router/firewall), Rack             |
| **Facility Infrastructure** (সহায়ক ব্যবস্থা) | Power, UPS, Generator, Cooling, Fire suppression, Physical security |

---

## A.2 Servers ও Racks

### Server-এর ধরন

| ধরন            | বর্ণনা                                                     | বৈশিষ্ট্য                                                           |
| -------------- | ---------------------------------------------------------- | ------------------------------------------------------------------- |
| **Tower**      | সাধারণ ডেস্কটপ কেসের মতো                                   | ছোট অফিসে; জায়গা বেশি লাগে, scale করা কঠিন                         |
| **Rack-mount** | Standard 19-inch rack-এ বসে                                | DC-র সবচেয়ে প্রচলিত; **U** এককে মাপা হয়                           |
| **Blade**      | একটি **chassis/enclosure**-এ অনেকগুলো পাতলা server (blade) | সর্বোচ্চ density; power, cooling, networking chassis থেকে share হয় |

### Rack ও U-unit

- **Rack:** server/switch বসানোর ধাতব কাঠামো। Standard প্রস্থ **19 inch**।
- **1U = 1.75 inch (44.45 mm)** উচ্চতা।
- সাধারণ full-size rack: **42U** (সবচেয়ে প্রচলিত)।
- 1U server, 2U server — যত বড় U তত বেশি জায়গা।

```
Rack (42U) — সামনে থেকে দেখলে
┌──────────────────┐
│ 42U  Patch Panel │
│ 41U  Switch      │
│ ...              │
│ 10U  Server 2U   │
│ 08U  Server 1U   │
│ 02U  UPS/PDU     │
└──────────────────┘
```

- **PDU (Power Distribution Unit):** rack-এর ভেতরে বিদ্যুৎ বণ্টন করে (rack-এর "power strip"-এর industrial রূপ)।
- **Cable management, patch panel, KVM** ও rack-এর অংশ।

---

## A.3 Storage ও Network Equipment

| Equipment              | কাজ                                                              |
| ---------------------- | ---------------------------------------------------------------- |
| **Storage array**      | অনেক disk একত্রে data রাখে (DAS/NAS/SAN — Section D)             |
| **Switch (L2/L3)**     | DC-র ভেতরে device যুক্ত করে; **ToR (Top-of-Rack)** switch সাধারণ |
| **Router**             | ভিন্ন network/ISP-র সাথে যুক্ত করে                               |
| **Firewall / IPS**     | traffic filter ও আক্রমণ প্রতিরোধ                                 |
| **Load Balancer**      | অনেক server-এ request ভাগ করে                                    |
| **Structured cabling** | Copper (Cat6/6a), **Fibre (single-mode/multi-mode)**             |

---

## A.4 Power Infrastructure

### Power chain (সবচেয়ে গুরুত্বপূর্ণ)

```mermaid
flowchart LR
    U[Utility / গ্রিড বিদ্যুৎ] --> ATS[ATS<br/>Automatic Transfer Switch]
    G[Generator<br/>Diesel] --> ATS
    ATS --> UPS[UPS<br/>Battery backup]
    UPS --> PDU[PDU]
    PDU --> S[Server / Rack]
```

**কীভাবে কাজ করে:**

1. স্বাভাবিক অবস্থায় **Utility** (বা grid) → ATS → UPS → PDU → Server।
2. Utility বন্ধ হলে **UPS-এর battery** তাৎক্ষণিক বিদ্যুৎ দেয় (কয়েক মিনিট)।
3. ইতোমধ্যে **Generator** চালু হয়; **ATS** স্বয়ংক্রিয়ভাবে উৎস পরিবর্তন করে generator-এ নেয়।
4. Utility ফিরলে ATS আবার utility-তে ফেরে।

> 🔑 **মূল কথা:** UPS = **short-term** (মিনিট) bridge; Generator = **long-term** (ঘণ্টা/দিন, জ্বালানি থাকলে)।

### UPS (Uninterruptible Power Supply)

> **UPS:** A device that provides instantaneous battery-backed power and conditions input power during utility failure.

| ধরন                            | কীভাবে চলে                                           | Transfer time      | ব্যবহার            |
| ------------------------------ | ---------------------------------------------------- | ------------------ | ------------------ |
| **Offline / Standby**          | সাধারণত utility-তে চলে; ব্যর্থ হলে inverter-এ switch | সামান্য (কয়েক ms) | বাসা/ছোট অফিস      |
| **Line-interactive**           | Autotransformer (AVR) দিয়ে voltage ঠিক করে          | খুব অল্প           | ছোট-মাঝারি সার্ভার |
| **Online (Double-conversion)** | সবসময় AC→DC→AC; load সবসময় inverter থেকে           | **শূন্য (0 ms)**   | **Data Centre**    |

⚠️ **Exam trap:** DC-তে সাধারণত **Online double-conversion UPS**। Online UPS সবচেয়ে নিরাপদ কিন্তু **দামি ও কিছুটা কম দক্ষ** (সবসময় দুইবার রূপান্তর হয়)।

### Generator

- সাধারণত **Diesel generator**; কোথাও gas turbine।
- **Fuel storage** (যেমন ২৪–৭২ ঘণ্টার জ্বালানি) ও নিয়মিত load test (**monthly test run**) জরুরি।
- UPS ও generator **একসাথে** দরকার — শুধু UPS দিয়ে দীর্ঘ blackout সামলানো যায় না।

---

## A.5 Cooling

কেন লাগে? Server যে বিদ্যুৎ নেয় তার প্রায় সবটাই **তাপে** রূপান্তরিত হয়; ঠান্ডা না করলে hardware নষ্ট/shutdown।

| ব্যবস্থা                                      | বর্ণনা                                                                              |
| --------------------------------------------- | ----------------------------------------------------------------------------------- |
| **CRAC** (Computer Room Air Conditioner)      | নিজস্ব **compressor** আছে (DX type)                                                 |
| **CRAH** (Computer Room Air Handler)          | **Chilled water** ব্যবহার করে; compressor নেই (বাইরের chiller থেকে ঠান্ডা পানি আসে) |
| **In-row cooling**                            | rack-এর সারির মাঝেই cooling unit — তাপের উৎসের কাছে                                 |
| **Rear-door heat exchanger**                  | rack-এর পেছনের দরজায় coil                                                          |
| **Liquid cooling** (direct-to-chip/immersion) | অধিক power-density (AI/GPU) ক্ষেত্রে                                                |
| **Free cooling / Economizer**                 | বাইরের ঠান্ডা বাতাস/পানি ব্যবহার → বিদ্যুৎ সাশ্রয়                                  |

- **ASHRAE** সুপারিশকৃত server **inlet** তাপমাত্রা সাধারণত **18–27 °C**।
- **আর্দ্রতা:** খুব বেশি → corrosion/condensation; খুব কম → **ESD (static discharge)**।
- **Raised floor:** মেঝের নিচ দিয়ে ঠান্ডা বাতাস চলে; **perforated tile** cold aisle-এ বসে।

> ⚠️ **CRAC vs CRAH:** CRAC = compressor আছে; CRAH = chilled water coil + fan।

---

## A.6 Fire Detection ও Suppression

### Detection

- **Smoke detector**, **VESDA** (Very Early Smoke Detection Apparatus — air sampling, অত্যন্ত আগাম সতর্কতা)।

### Suppression — কেন পানি নয়?

সরাসরি পানি (wet sprinkler) ইলেকট্রনিক যন্ত্র নষ্ট করে ও short-circuit ঘটায়। তাই **clean agent** ব্যবহৃত হয়।

| System                                          | মূল কথা                                                                                                            |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **FM-200 (HFC-227ea)**                          | Clean agent gas; আগুনের **তাপ শোষণ** করে; অবশিষ্ট রাখে না; মানুষের জন্য নির্দিষ্ট মাত্রায় নিরাপদ                  |
| **Novec 1230 (FK-5-1-12)**                      | Clean agent; পরিবেশবান্ধব (খুব কম GWP); তরল আকারে সংরক্ষণ                                                          |
| **Inert gas (Argon, Nitrogen, IG-541/Inergen)** | **অক্সিজেনের মাত্রা কমিয়ে** আগুন নেভায় (মানুষের জন্য সহনীয় সীমায়)                                              |
| **CO₂**                                         | কার্যকর কিন্তু **মানুষের জন্য প্রাণঘাতী** → মানুষ থাকা জায়গায় নয়                                                |
| **Pre-action sprinkler**                        | পাইপ সাধারণত **শুকনো**; দুটি শর্ত (detection + sprinkler head গলা) পূরণ হলে তবে পানি → ভুলবশত পানি ছাড়ার ঝুঁকি কম |
| **Halon**                                       | ওজোন স্তরের ক্ষতি → **Montreal Protocol-এ নিষিদ্ধ/পর্যায়ক্রমে বন্ধ**                                              |

> 🔑 DC-র মূল সুরক্ষা: **VESDA + clean agent (FM-200/Novec/inert gas)**; backup হিসেবে **pre-action sprinkler**।

---

## A.7 Physical Security (Layered / Defence-in-depth)

```
বাইরে ──► [১] Perimeter (fence, gate, guard)
        ──► [২] Building entry (reception, ID/visitor log)
        ──► [৩] Data hall entry (access card + biometric, MANTRAP)
        ──► [৪] Rack-level lock (cabinet key/lock)
```

| উপাদান                             | কাজ                                                                                                  |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Mantrap (airlock)**              | দুই দরজার ছোট কক্ষ; প্রথম দরজা বন্ধ না হলে দ্বিতীয়টি খোলে না → **tailgating/piggybacking** প্রতিরোধ |
| **Biometrics**                     | আঙুলের ছাপ, iris, palm                                                                               |
| **Multi-factor access**            | Card + PIN + Biometric                                                                               |
| **CCTV + log retention**           | নজরদারি ও প্রমাণ                                                                                     |
| **Security guard, visitor escort** | মানবিক নিয়ন্ত্রণ                                                                                    |
| **Rack locks, cable locks**        | সর্বশেষ স্তর                                                                                         |

> ⚠️ **Tailgating** (কারো পেছন পেছন ঢোকা) ঠেকাতে **mantrap** — এটা বারবার আসে।

---

# Section B: Tier Levels, Standards ও Efficiency

## B.1 Uptime Institute Tier Classification

> **Tier Classification System:** Created by the **Uptime Institute** to rate a data centre's infrastructure for **availability/resilience** (Tier I–IV).

### Tier-এর তুলনা (সবচেয়ে গুরুত্বপূর্ণ ছক)

| বিষয়                     | **Tier I**                  | **Tier II**                   | **Tier III**                               | **Tier IV**                        |
| ------------------------- | --------------------------- | ----------------------------- | ------------------------------------------ | ---------------------------------- |
| নাম                       | Basic Capacity              | Redundant Capacity Components | **Concurrently Maintainable**              | **Fault Tolerant**                 |
| Redundancy                | **N** (কোনো redundancy নেই) | **N+1** (component)           | **N+1**                                    | **2N / 2N+1**                      |
| Distribution path         | **একটি**                    | **একটি**                      | **একাধিক** (একটি active, অন্যটি alternate) | **একাধিক সক্রিয়** (একসাথে active) |
| Availability (প্রচলিত)    | **99.671%**                 | **99.741%**                   | **99.982%**                                | **99.995%**                        |
| বার্ষিক downtime (প্রায়) | **28.8 ঘণ্টা**              | **≈22 ঘণ্টা** ⚠️              | **≈1.6 ঘণ্টা**                             | **≈26.3 মিনিট**                    |
| Maintenance-এ shutdown    | লাগে                        | লাগে                          | **লাগে না**                                | লাগে না                            |
| একটি fault-এ              | বন্ধ হতে পারে               | বন্ধ হতে পারে                 | কিছু ক্ষেত্রে ক্ষতি                        | **সহ্য করে**                       |

> ⚠️ **Tier II downtime:** 99.741% থেকে গণনা করলে ≈22.7 ঘণ্টা; অধিকাংশ বইয়ে **22 ঘণ্টা** লেখা থাকে। MCQ-তে "22 ঘণ্টা" থাকলেই সেটি ধরো।
> ⚠️ Uptime Institute আনুষ্ঠানিকভাবে availability % কে Tier-এর শর্ত হিসেবে নির্ধারণ করে না (এগুলো শিল্পে প্রচলিত গড় মান)। পরীক্ষায় ছকের মানই আসে।

### Availability থেকে downtime কীভাবে বের করবে

```
Downtime/বছর = (1 − Availability) × 8760 ঘণ্টা

Tier I  : (1 − 0.99671) × 8760 = 0.00329 × 8760 ≈ 28.8 ঘণ্টা
Tier III: (1 − 0.99982) × 8760 = 0.00018 × 8760 ≈ 1.58 ঘণ্টা ≈ 1.6 ঘণ্টা
Tier IV : (1 − 0.99995) × 8760 = 0.00005 × 8760 ≈ 0.438 ঘণ্টা ≈ 26.3 মিনিট
```

### Concurrent Maintainability vs Fault Tolerance

|                      | **Concurrent Maintainability** (Tier III)                  | **Fault Tolerance** (Tier IV)                         |
| -------------------- | ---------------------------------------------------------- | ----------------------------------------------------- |
| অর্থ                 | **পরিকল্পিত** maintenance-এর সময় IT load বন্ধ করতে হয় না | **অপরিকল্পিত** একটি fault/ব্যর্থতা সহ্য করে চলতে পারে |
| ধরন                  | Planned activity                                           | Unplanned event                                       |
| Path                 | একাধিক, একটি active                                        | একাধিক, **একসাথে active**                             |
| Compartmentalization | নেই                                                        | **আছে** (আগুন/ক্ষতি এক অংশে সীমিত)                    |

---

## B.2 Redundancy Levels (N, N+1, 2N)

> **N** = ঠিক যতটুকু component লাগে পূর্ণ load চালাতে।

| স্তর     | মানে                                      | উদাহরণ (N = 3 UPS)    |
| -------- | ----------------------------------------- | --------------------- |
| **N**    | কোনো অতিরিক্ত নেই; একটি ব্যর্থ = সমস্যা   | 3টি UPS               |
| **N+1**  | N-এর সাথে **একটি** অতিরিক্ত (spare)       | 4টি UPS               |
| **N+2**  | দুটি অতিরিক্ত                             | 5টি UPS               |
| **2N**   | **সম্পূর্ণ দ্বিগুণ**, দুটি স্বাধীন system | 6টি UPS (দুই সেট × 3) |
| **2N+1** | 2N + একটি অতিরিক্ত                        | 7টি UPS               |

> 🔑 **N+1 vs 2N:** N+1 = একটি ব্যাকআপ component; 2N = পুরো system-এর **mirror copy**। 2N বেশি নিরাপদ, বেশি দামি।

---

## B.3 ANSI/TIA-942 ও Uptime Tier-এর পার্থক্য

| বিষয়               | **Uptime Institute Tier**                               | **ANSI/TIA-942**                                               |
| ------------------- | ------------------------------------------------------- | -------------------------------------------------------------- |
| প্রকৃতি             | Classification + **certification** প্রতিষ্ঠান           | **Standard** (telecom infrastructure for data centres)         |
| স্তরের নাম          | **Tier I–IV**                                           | **Rated-1 থেকে Rated-4**                                       |
| পরিধি               | মূলত site infrastructure-এর resilience (power, cooling) | সঙ্গে **cabling, architecture, space, network design** ইত্যাদি |
| Availability লক্ষ্য | প্রায় একই (99.671% → 99.995%)                          | প্রায় একই                                                     |

> ⚠️ **Trap:** TIA-942-তে "Tier" শব্দ নয়, **"Rated"** (Rated-1…Rated-4) — কারণ "Tier" Uptime Institute-এর ব্র্যান্ড। পুরনো TIA-942 সংস্করণে "Tier" ব্যবহৃত হতো।

---

## B.4 PUE ও DCiE (Efficiency)

> **PUE (Power Usage Effectiveness):** Total facility energy ÷ IT equipment energy — DC কতটা কার্যকরভাবে বিদ্যুৎ ব্যবহার করে তার মাপ (The Green Grid)।

```
PUE  = Total Facility Power / IT Equipment Power
DCiE = (IT Equipment Power / Total Facility Power) × 100%  =  (1 / PUE) × 100%
```

- **PUE-এর আদর্শ মান = 1.0** (সব বিদ্যুৎ কেবল IT যন্ত্রে)।
- **PUE ≥ 1 সর্বদা।** মান যত **কম**, দক্ষতা তত **ভালো**।
- DCiE যত **বেশি**, তত ভালো।

### উদাহরণ (ধাপে ধাপে)

> একটি DC মোট **1500 kW** ব্যবহার করে; এর মধ্যে IT load **1000 kW**।

```
PUE  = 1500 / 1000 = 1.5
DCiE = (1000 / 1500) × 100 = 66.67%
Overhead (cooling, UPS loss, lighting) = 1500 − 1000 = 500 kW
```

| PUE     | ব্যাখ্যা (মোটামুটি)                               |
| ------- | ------------------------------------------------- |
| 1.0–1.2 | অত্যন্ত দক্ষ (hyperscale)                         |
| ~1.5    | গড়                                               |
| 2.0+    | অদক্ষ (IT-র প্রতি 1 kW-এর জন্য আরও 1 kW overhead) |

> ⚠️ **Trap:** PUE **কম** = ভালো। ছাত্ররা প্রায়ই উল্টো ভাবে। PUE < 1 অসম্ভব।

---

## B.5 Hot Aisle / Cold Aisle

```
          ← Cold Aisle →      ← Hot Aisle →     ← Cold Aisle →
Rack:   [front][back]  ...  [back][front]
Row 1:   ▓▓▓▓▓▓▓▓▓▓▓       ▓▓▓▓▓▓▓▓▓▓▓
         সামনে ঠান্ডা          পেছনে গরম          সামনে ঠান্ডা
 (Row 1 ও Row 2 পিঠ-পিঠ বসানো: Hot aisle; মুখোমুখি: Cold aisle)
```

- Rack-এর সারি **একটি সারির সামনে অপর সারির সামনে (front-to-front)** → **Cold aisle**।
- **পেছন-পেছন (back-to-back)** → **Hot aisle**।
- Server সামনে থেকে ঠান্ডা বাতাস টানে, পেছনে গরম বাতাস ছাড়ে।
- **Containment:** Cold aisle containment (CAC) বা Hot aisle containment (HAC) দিয়ে গরম-ঠান্ডা বাতাস মেশা বন্ধ → cooling দক্ষতা বাড়ে → **PUE কমে**।
- খালি rack slot-এ **blanking panel** দিতে হয় (বাতাস ফাঁক দিয়ে ঘুরে না যায়)।

---

# Section C: Disaster Recovery, Backup ও High Availability

## C.1 DR Site: Hot / Warm / Cold

> **Disaster Recovery (DR):** মূল site ব্যর্থ হলে ভিন্ন স্থানে সেবা পুনরুদ্ধারের পরিকল্পনা ও অবকাঠামো।

| বিষয়               | **Hot Site**                                        | **Warm Site**                              | **Cold Site**                              |
| ------------------- | --------------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| প্রস্তুতি           | পূর্ণ equipment + **real-time/near-real-time data** | কিছু equipment, data **পর্যায়ক্রমে** sync | শুধু **জায়গা, বিদ্যুৎ, cooling, network** |
| Recovery সময় (RTO) | **মিনিট–ঘণ্টা** (প্রায় তাৎক্ষণিক)                  | **ঘণ্টা–দিন**                              | **দিন–সপ্তাহ**                             |
| ডেটা হারানো (RPO)   | প্রায় শূন্য                                        | কিছু (শেষ sync পর্যন্ত)                    | বেশি (শেষ backup পর্যন্ত)                  |
| খরচ                 | **সর্বোচ্চ**                                        | মাঝারি                                     | **সর্বনিম্ন**                              |
| উদাহরণ              | ব্যাংকের core banking DR                            | মাঝারি ব্যবসা                              | ছোট প্রতিষ্ঠান/কম গুরুত্বের system         |

- **Mirror site:** Hot site-এর চরম রূপ — active-active, দুই site একসাথে চলে।
- DR site সাধারণত **ভৌগোলিকভাবে ভিন্ন অঞ্চলে** (একই বন্যা/ভূমিকম্প/বিদ্যুৎ grid এড়াতে)।

## C.2 RTO বনাম RPO

|              | **RTO**                     | **RPO**                         |
| ------------ | --------------------------- | ------------------------------- |
| পূর্ণ নাম    | Recovery **Time** Objective | Recovery **Point** Objective    |
| প্রশ্ন       | **কত দ্রুত** সেবা ফিরবে?    | **কতটুকু ডেটা** হারানো সহনীয়?  |
| মাপ          | সময় (ডাউনটাইম সীমা)        | সময় (শেষ backup থেকে ব্যবধান)  |
| নির্ধারণ করে | Failover/DR site কত দ্রুত   | **Backup/replication কত ঘন ঘন** |

### উদাহরণ (ধাপে ধাপে)

> একটি ব্যাংক প্রতি **৪ ঘণ্টা** পরপর data backup নেয়। সার্ভার বিকল হলে **২ ঘণ্টার** মধ্যে সেবা চালু করতে হবে।

```
RPO = 4 ঘণ্টা  → সর্বোচ্চ ৪ ঘণ্টার ডেটা হারাতে পারে (backup ব্যবধান)
RTO = 2 ঘণ্টা  → সেবা ২ ঘণ্টার মধ্যে ফেরাতে হবে
```

- RPO কমাতে → backup/replication ঘন ঘন (বা **synchronous replication**)।
- RTO কমাতে → hot site, automatic failover।

> 🔑 **মনে রাখো:** RPO = **P**oint (কোন সময়ের ডেটা পর্যন্ত ফিরব) | RTO = **T**ime (কত সময়ে চালু হবে)।

**Replication:**
| | Synchronous | Asynchronous |
|---|---|---|
| লেখা নিশ্চিত | দুই site-এ লেখা শেষ হলে তবেই ACK | primary-তে লিখেই ACK; পরে replicate |
| RPO | **≈ 0** | > 0 (সামান্য lag) |
| দূরত্ব | সীমিত (latency) | দীর্ঘ দূরত্ব সম্ভব |

---

## C.3 Backup Strategies

| ধরন              | কী ব্যাকআপ হয়                                              | Backup সময়/আকার | Restore                              |
| ---------------- | ----------------------------------------------------------- | ---------------- | ------------------------------------ |
| **Full**         | **সব ডেটা**                                                 | সবচেয়ে বেশি     | **সবচেয়ে দ্রুত** (একটি set)         |
| **Incremental**  | **শেষ যেকোনো backup (full বা incremental)** এর পর পরিবর্তিত | **সবচেয়ে কম**   | সবচেয়ে ধীর (full + সব incremental)  |
| **Differential** | **শেষ Full backup**-এর পর থেকে সব পরিবর্তন                  | ক্রমে বাড়ে      | মাঝারি (full + সর্বশেষ differential) |

### Restore-এর হিসাব (উদাহরণ)

> রবিবার Full; সোম–বুধ প্রতিদিন backup; **বৃহস্পতিবার সকালে** ব্যর্থতা।

```
Incremental  : Full(রবি) + সোম + মঙ্গল + বুধ  = 4টি set
Differential : Full(রবি) + বুধ (সর্বশেষ)       = 2টি set
Full only    : সর্বশেষ Full = 1টি set
```

> ⚠️ **Trap:** Incremental-এর কোনো একটি set নষ্ট হলে পরবর্তী সবকিছু restore অসম্ভব। Differential-এ শুধু Full + সর্বশেষ differential দরকার।

**অন্যান্য:** **Synthetic full**, **Snapshot** (point-in-time, backup-এর বিকল্প নয়), **Hot/Cold backup**, **Offsite/Cloud backup**।

### 3-2-1 Rule

```
3 কপি ডেটা (১টি মূল + ২টি backup)
2 ভিন্ন ধরনের media (যেমন disk + tape/cloud)
1 কপি offsite (ভিন্ন ভৌগোলিক স্থানে)
```

**Variant — 3-2-1-1-0:** আরও **১টি offline/immutable/air-gapped** কপি (ransomware সুরক্ষা) এবং backup যাচাইয়ে **0 error**।

---

## C.4 High Availability, Clustering, Failover

> **High Availability (HA):** Single point of failure (SPOF) দূর করে সিস্টেমকে প্রায় সর্বক্ষণ চালু রাখার নকশা।

### "Nines" টেবিল

| Availability           | বার্ষিক downtime |
| ---------------------- | ---------------- |
| 99% ("two nines")      | 3.65 দিন         |
| 99.9% ("three nines")  | **8.76 ঘণ্টা**   |
| 99.99% ("four nines")  | **52.56 মিনিট**  |
| 99.999% ("five nines") | **5.26 মিনিট**   |

```
Availability = MTBF / (MTBF + MTTR)
MTBF = Mean Time Between Failures | MTTR = Mean Time To Repair
```

### Clustering

> **Cluster:** একাধিক node একত্রে একটি system-এর মতো কাজ করে।

|                  | **Active-Active**        | **Active-Passive**               |
| ---------------- | ------------------------ | -------------------------------- |
| সব node          | সব সক্রিয়, load ভাগ করে | একটি সক্রিয়, অন্যটি **standby** |
| Resource ব্যবহার | বেশি                     | কম (standby অলস)                 |
| Failover         | ক্ষমতা কমে, সেবা চলে     | standby সক্রিয় হয়              |
| জটিলতা           | বেশি                     | কম                               |

- **Heartbeat:** node-গুলো পরস্পরের "জীবিত" অবস্থা জানতে সংকেত পাঠায়।
- **Split-brain:** heartbeat হারালে দুই node নিজেকে primary ভাবে → data corruption। **Quorum/fencing** দিয়ে প্রতিরোধ।

### Failover vs Failback

|                | **Failover**                                         | **Failback**                         |
| -------------- | ---------------------------------------------------- | ------------------------------------ |
| অর্থ           | primary ব্যর্থ → **standby/secondary-তে সরে যাওয়া** | মেরামতের পর **আবার primary-তে ফেরা** |
| স্বয়ংক্রিয়তা | সাধারণত স্বয়ংক্রিয়                                 | সাধারণত পরিকল্পিত/ম্যানুয়াল         |

- **Load Balancer:** request ভাগ করে + ব্যর্থ node বাদ দেয় (health check)। Algorithm: Round Robin, Least Connections ইত্যাদি।
- **SPOF** চিহ্নিত করে redundancy (dual PSU, dual NIC, dual switch, RAID) দিতে হয়।

---

# Section D: Storage Technologies

## D.1 DAS, NAS, SAN

| বিষয়        | **DAS**                                 | **NAS**                    | **SAN**                                                     |
| ------------ | --------------------------------------- | -------------------------- | ----------------------------------------------------------- |
| পূর্ণ নাম    | Direct Attached Storage                 | Network Attached Storage   | Storage Area Network                                        |
| সংযোগ        | সরাসরি **একটি server-এ** (SATA/SAS/USB) | **LAN/IP network** দিয়ে   | **ডেডিকেটেড high-speed network** (Fibre Channel/iSCSI/FCoE) |
| Access level | **Block**                               | **File-level**             | **Block-level**                                             |
| Protocol     | SATA, SAS                               | **NFS, SMB/CIFS**          | **FC, iSCSI, FCoE**                                         |
| Sharing      | সাধারণত একটি host                       | অনেক client ফাইল share     | অনেক server block volume পায়                               |
| ব্যবহার      | ছোট/একক server                          | File share, home directory | Database, virtualization, enterprise DC                     |
| খরচ/জটিলতা   | কম                                      | মাঝারি                     | **বেশি**                                                    |

- **NFS** = Linux/Unix; **SMB/CIFS** = Windows।
- **iSCSI** = SCSI command **IP network**-এ → সস্তা SAN; **Fibre Channel** = দ্রুত, ব্যয়বহুল, ডেডিকেটেড।
- SAN-এ server **OS-এর কাছে disk (raw block)** হিসেবে দেখা যায়; NAS-এ **share/folder** হিসেবে।

> 🔑 **এক লাইনে:** DAS = সরাসরি; NAS = ফাইল share; SAN = block ও দ্রুত network।

---

## D.2 RAID Levels

> **RAID (Redundant Array of Independent/Inexpensive Disks):** একাধিক disk একত্র করে **performance ও/বা fault tolerance** পাওয়া।

| RAID         | কৌশল                              | ন্যূনতম disk | Usable capacity (n disk, প্রতিটি S) | Fault tolerance         | মন্তব্য                    |
| ------------ | --------------------------------- | ------------ | ----------------------------------- | ----------------------- | -------------------------- |
| **0**        | **Striping**                      | 2            | **n × S**                           | **নেই**                 | দ্রুত, ঝুঁকিপূর্ণ          |
| **1**        | **Mirroring**                     | 2            | **n/2 × S** (50%)                   | 1 disk (প্রতি জোড়ায়)  | ডেটা অনুলিপি, সহজ          |
| **5**        | Striping + **distributed parity** | **3**        | **(n−1) × S**                       | **1 disk**              | জনপ্রিয়, write কিছুটা ধীর |
| **6**        | Striping + **double parity**      | **4**        | **(n−2) × S**                       | **2 disk**              | বড় array-তে নিরাপদ        |
| **10 (1+0)** | **Mirror + Stripe**               | **4**        | **n/2 × S** (50%)                   | প্রতি mirror জোড়ায় ≥1 | দ্রুত ও নিরাপদ, ব্যয়বহুল  |

### Capacity উদাহরণ

> 5টি disk, প্রতিটি 2 TB:

```
RAID 0 : 5 × 2        = 10 TB (fault tolerance নেই)
RAID 5 : (5 − 1) × 2  = 8 TB
RAID 6 : (5 − 2) × 2  = 6 TB
RAID 1/10 (জোড়া সংখ্যা লাগে; 4টি নিলে) : 4/2 × 2 = 4 TB
```

- **Parity:** XOR-ভিত্তিক তথ্য; একটি disk গেলে বাকিগুলো থেকে হারানো ডেটা পুনর্গঠন।
- **Hot spare:** অতিরিক্ত disk যা ব্যর্থ disk-এর জায়গা স্বয়ংক্রিয়ভাবে নেয়।
- **Rebuild:** ব্যর্থ disk বদলে ডেটা পুনর্গঠন — এ সময় আরেকটি disk গেলে RAID 5 ধ্বংস।

> ⚠️ **সবচেয়ে বড় Exam Trap: RAID ≠ Backup.** RAID শুধু **disk hardware failure** থেকে বাঁচায়। **ভুলবশত delete, ransomware, corruption, আগুন/চুরি** থেকে নয়। এ জন্য আলাদা backup লাগবে।

---

## D.3 Block vs File vs Object Storage

|            | **Block**                          | **File**                          | **Object**                                                           |
| ---------- | ---------------------------------- | --------------------------------- | -------------------------------------------------------------------- |
| ডেটা সংগঠন | নির্দিষ্ট আকারের **block**         | **Directory/folder hierarchy**    | **Flat namespace**, প্রতিটি object = data + **metadata** + unique ID |
| Access     | SAN (FC/iSCSI), cloud: AWS **EBS** | NAS (NFS/SMB), cloud: AWS **EFS** | **REST API / HTTP** (PUT/GET), AWS **S3**, Azure Blob, GCS           |
| সুবিধা     | কম latency, database/VM-এ ভালো     | সহজ ফাইল share                    | **বিপুল scale**, সস্তা, unstructured data                            |
| ব্যবহার    | Database, VM disk                  | Shared drive                      | Backup, media, log, data lake, archive                               |
| Edit       | block-level in-place update        | ফাইল edit                         | সাধারণত **পুরো object প্রতিস্থাপন** (in-place edit নয়)              |

- **Object storage:** hierarchy নেই; **bucket** + **key** দিয়ে object খোঁজা হয় (ফোল্ডারের মতো দেখালেও আসলে key-prefix)।
- Scalability প্রায় অসীম, **durability** অত্যন্ত বেশি (একাধিক কপি/zone-এ), কিন্তু **কম latency লাগে এমন database-এ** আদর্শ নয়।

---

# ⚠️ Common Confusions & Exam Traps (Part 1)

| #   | Trap                        | সঠিক ধারণা                                                                 |
| --- | --------------------------- | -------------------------------------------------------------------------- |
| 1   | Tier III vs IV              | Tier III = **Concurrently Maintainable**; Tier IV = **Fault Tolerant**     |
| 2   | Tier II single path         | Tier I ও II উভয়েই **একটি** distribution path                              |
| 3   | PUE                         | **কম = ভালো**, আদর্শ **1.0**, 1-এর নিচে সম্ভব নয়                          |
| 4   | TIA-942 শব্দ                | **Rated-1…4**, "Tier" নয়                                                  |
| 5   | UPS vs Generator            | UPS = মিনিটের bridge; Generator = দীর্ঘমেয়াদি                             |
| 6   | CRAC vs CRAH                | CRAC = compressor; CRAH = chilled water                                    |
| 7   | CO₂ suppression             | মানুষের জন্য বিপজ্জনক; DC-তে clean agent/inert gas পছন্দ                   |
| 8   | RTO ↔ RPO                   | RTO = **সময়**; RPO = **ডেটা হারানোর সীমা**                                |
| 9   | Incremental vs Differential | Incremental = শেষ **যেকোনো** backup থেকে; Differential = শেষ **Full** থেকে |
| 10  | RAID ≠ Backup               | RAID backup-এর বিকল্প নয়                                                  |
| 11  | RAID 10 vs RAID 0+1/5       | RAID 10 = mirror-এর উপর stripe; usable 50%                                 |
| 12  | NAS vs SAN                  | NAS = **file**; SAN = **block**                                            |
| 13  | Hot site খরচ                | Hot **সর্বোচ্চ** খরচ, Cold **সর্বনিম্ন**                                   |
| 14  | Failover/Failback           | Failover = standby-তে যাওয়া; Failback = primary-তে ফেরা                   |
| 15  | Hot/Cold aisle              | Rack **front-to-front = Cold aisle**, **back-to-back = Hot aisle**         |

---

# 🧠 Quick Revision & Memory Tricks (Part 1)

### এক লাইনের পার্থক্য

- **Tier I → IV:** Basic → Redundant → **Maintain** → **Fault-tolerant**
- **Availability:** 99.671 → 99.741 → 99.982 → 99.995
- **Downtime:** 28.8 h → 22 h → 1.6 h → 26.3 min
- **Power chain:** **U**tility → **A**TS → **U**PS → **P**DU → Server (মনে রাখো: **"U-A-U-P"** বা "উপরে আছে উপরওয়ালা পাওয়ার")
- **Hot→Cold→Cost:** Hot site = দ্রুত ও দামি; Cold = ধীর ও সস্তা
- **RAID min disk:** **0→2, 1→2, 5→3, 6→4, 10→4**
- **RAID capacity:** 5 → **n−1**, 6 → **n−2**, 1/10 → **n/2**, 0 → **n**

### Mnemonics

- **RAID parity:** "পাঁচে এক, ছয়ে দুই" → RAID 5 = ১ parity, RAID 6 = ২ parity।
- **3-2-1:** "তিন কপি, দুই মাধ্যম, এক বাইরে।"
- **Incremental = Increment (ছোট ছোট ধাপ)**; **Differential = Difference from Full**।
- **NAS = Network (file) | SAN = Block (S for Speed/Storage Area)**।
- **PUE:** "**P**ower **U**sed **E**xtra" — অতিরিক্ত যত কম, তত ভালো (আদর্শ 1)।

---

# 📝 Important MCQs (Part 1)

> **বণ্টন:** Easy ৬ (Q1–6) | Medium ৮ (Q7–14) | Tricky ৬ (Q15–20) | উত্তর: ক, খ, গ, ঘ প্রতিটি ৫টি করে

---

**Q1. (Easy)** একটি standard rack-এ **1U**-এর উচ্চতা কত?
ক) 1.75 inch খ) 2.5 inch গ) 1 inch ঘ) 4.45 inch

✅ **উত্তর: ক**
**ব্যাখ্যা:** 1U = 1.75 inch (44.45 mm)।
❌ খ, গ ভুল মান; ঘ) 4.45 **cm** (44.5 mm) কাছাকাছি কিন্তু inch নয়, এককের ভুল।

---

**Q2. (Easy)** Tier III data centre-এর বার্ষিক সর্বোচ্চ downtime প্রায় কত?
ক) 28.8 ঘণ্টা খ) 1.6 ঘণ্টা গ) 22 ঘণ্টা ঘ) 26.3 মিনিট

✅ **উত্তর: খ**
**ব্যাখ্যা:** Tier III = 99.982% → ≈1.6 ঘণ্টা।
❌ ক) Tier I; গ) Tier II; ঘ) Tier IV।

---

**Q3. (Easy)** PUE-এর সূত্র কোনটি?
ক) IT power ÷ Total facility power খ) Cooling power ÷ IT power গ) Total facility power ÷ IT equipment power ঘ) UPS output ÷ UPS input

✅ **উত্তর: গ**
**ব্যাখ্যা:** PUE = Total facility energy / IT equipment energy; আদর্শ মান 1.0।
❌ ক) এটি **DCiE** (শতাংশে); খ ও ঘ PUE-এর সংজ্ঞা নয়।

---

**Q4. (Easy)** কোন RAID level-এ **fault tolerance নেই**?
ক) RAID 1 খ) RAID 5 গ) RAID 6 ঘ) RAID 0

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** RAID 0 কেবল striping; কোনো redundancy/parity নেই।
❌ ক) mirroring; খ) একটি parity; গ) দুটি parity — সবাই fault tolerant।

---

**Q5. (Easy)** **3-2-1 backup rule**-এর "1" দ্বারা কী বোঝায়?
ক) একটি কপি offsite খ) একটি কপি শুধু একই server-এ গ) একটি tape drive ঘ) এক ঘণ্টার মধ্যে restore

✅ **উত্তর: ক**
**ব্যাখ্যা:** 3 কপি, 2 ভিন্ন media, **1 offsite**।
❌ খ) offsite-এর বিপরীত; গ) tape বাধ্যতামূলক নয়; ঘ) এটি RTO ধারণা।

---

**Q6. (Easy)** Data Centre-এ পানির পরিবর্তে কোনটি clean fire-suppression agent হিসেবে ব্যবহৃত হয়?
ক) Wet pipe sprinkler খ) FM-200 গ) ফোম ঘ) শুকনো বালি

✅ **উত্তর: খ**
**ব্যাখ্যা:** FM-200 (HFC-227ea) অবশিষ্ট না রেখে আগুন নেভায়; ইলেকট্রনিকসের ক্ষতি করে না।
❌ ক) পানি যন্ত্র নষ্ট করে; গ) ও ঘ) যন্ত্রপাতির জন্য অনুপযোগী/ক্ষতিকর।

---

**Q7. (Medium)** কোনো সিস্টেমে প্রতি ৪ ঘণ্টা পরপর data replicate হয়। এতে সর্বোচ্চ ৪ ঘণ্টা কোন metric-এর মান?
ক) RTO খ) MTTR গ) RPO ঘ) MTBF

✅ **উত্তর: গ**
**ব্যাখ্যা:** ডেটা হারানোর সর্বোচ্চ সময়-সীমা = **RPO**।
❌ ক) RTO পুনরুদ্ধারের সময়; খ) গড় মেরামত সময়; ঘ) ব্যর্থতার মধ্যবর্তী গড় সময়।

---

**Q8. (Medium)** রবিবার Full backup; সোম, মঙ্গল, বুধ **incremental**। বৃহস্পতিবার সকালে ব্যর্থতা হলে restore-এ মোট কয়টি backup set লাগবে?
ক) 1 খ) 2 গ) 3 ঘ) 4

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** Full + সোম + মঙ্গল + বুধ = 4। (Differential হলে লাগত Full + বুধ = 2।)
❌ ক) শুধু Full-এ পরবর্তী পরিবর্তন নেই; খ) differential-এর হিসাব; গ) একটি set বাদ পড়েছে।

---

**Q9. (Medium)** কোন DR site-এ শুধু জায়গা, বিদ্যুৎ ও cooling থাকে; hardware ও data আগে থেকে থাকে না?
ক) Cold site খ) Warm site গ) Hot site ঘ) Mirror site

✅ **উত্তর: ক**
**ব্যাখ্যা:** Cold site সবচেয়ে সস্তা, কিন্তু recovery সবচেয়ে ধীর (দিন–সপ্তাহ)।
❌ খ) আংশিক hardware/data থাকে; গ) পূর্ণ প্রস্তুত; ঘ) সক্রিয় সমান্তরাল site।

---

**Q10. (Medium)** **Online (double-conversion) UPS**-এর প্রধান সুবিধা কী?
ক) সবচেয়ে সস্তা খ) Transfer time শূন্য গ) কেবল surge protection ঘ) জ্বালানি ছাড়া অনির্দিষ্টকাল চলে

✅ **উত্তর: খ**
**ব্যাখ্যা:** load সবসময় inverter থেকে চলে, তাই utility ব্যর্থ হলেও switching delay নেই।
❌ ক) বরং ব্যয়বহুল; গ) এটি কেবল surge protector-এর কাজ; ঘ) battery সীমিত সময় চলে।

---

**Q11. (Medium)** RAID 5 array-তে ৫টি 2 TB disk থাকলে usable capacity কত?
ক) 10 TB খ) 6 TB গ) 8 TB ঘ) 4 TB

✅ **উত্তর: গ**
**ব্যাখ্যা:** (n − 1) × S = (5 − 1) × 2 = 8 TB।
❌ ক) RAID 0-এর মান; খ) RAID 6-এর মান; ঘ) ভুল গণনা।

---

**Q12. (Medium)** NAS ব্যবহারকারীকে কোন ধরনের access দেয়?
ক) Fibre Channel block access খ) Raw block device গ) REST API-ভিত্তিক object ঘ) Network-এর মাধ্যমে file-level access (NFS/SMB)

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** NAS file share করে NFS/SMB protocol-এ।
❌ ক, খ) SAN/DAS-এর বৈশিষ্ট্য; গ) object storage।

---

**Q13. (Medium)** **2N redundancy** বলতে কী বোঝায়?
ক) প্রতিটি critical component-এর সম্পূর্ণ দ্বিতীয় সেট খ) একটি অতিরিক্ত component গ) দুটি অতিরিক্ত component ঘ) কোনো redundancy নেই

✅ **উত্তর: ক**
**ব্যাখ্যা:** 2N = সম্পূর্ণ দ্বিগুণ, স্বাধীন দুটি system।
❌ খ) N+1; গ) N+2; ঘ) N।

---

**Q14. (Medium)** Hot aisle/cold aisle layout-এ rack কীভাবে সাজানো হয়?
ক) সব rack একই দিকে মুখ করে খ) Cold aisle-এ front-to-front, hot aisle-এ back-to-back গ) সবসময় back-to-front ঘ) এলোমেলো

✅ **উত্তর: খ**
**ব্যাখ্যা:** সামনের দিক মুখোমুখি → ঠান্ডা বাতাসের aisle; পেছন-পেছন → গরম বাতাসের aisle।
❌ ক, গ) গরম বাতাস পরবর্তী সারির intake-এ ঢুকবে; ঘ) কোনো নকশা নেই।

---

**Q15. (Tricky)** Tier III ও Tier IV সম্পর্কে কোনটি সঠিক?
ক) Tier III fault tolerant খ) Tier IV single distribution path গ) Tier III concurrently maintainable, Tier IV fault tolerant ঘ) Tier II concurrently maintainable

✅ **উত্তর: গ**
**ব্যাখ্যা:** III = planned maintenance-এ বন্ধ লাগে না; IV = অপরিকল্পিত fault সহ্য করে।
❌ ক) fault tolerant = Tier IV; খ) Tier IV একাধিক active path; ঘ) Tier II-তে concurrent maintainability নেই।

---

**Q16. (Tricky)** RAID সম্পর্কে কোনটি সঠিক?
ক) RAID 1 backup-এর সম্পূর্ণ বিকল্প খ) RAID 5 দুটি disk-এর ব্যর্থতা সহ্য করে গ) RAID 0 হলো mirroring ঘ) RAID backup নয়; ভুলবশত delete বা ransomware থেকে রক্ষা করে না

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** RAID শুধু disk hardware failure-এ সুরক্ষা দেয়; মুছে ফেলা/encrypted ডেটা সব disk-এই প্রতিফলিত হয়।
❌ ক) mirror-ও delete কপি করে; খ) RAID 5 একটি; RAID 6 দুটি; গ) RAID 0 = striping।

---

**Q17. (Tricky)** একটি DC-র PUE 1.5 হলে তার DCiE কত?
ক) 66.7% খ) 150% গ) 50% ঘ) 33.3%

✅ **উত্তর: ক**
**ব্যাখ্যা:** DCiE = (1 / PUE) × 100 = (1/1.5) × 100 = 66.67%।
❌ খ) PUE × 100; গ) PUE 2.0-এর মান; ঘ) PUE 3.0-এর মান।

---

**Q18. (Tricky)** ANSI/TIA-942 মানদণ্ডে Uptime-এর "Tier" শব্দের পরিবর্তে কোন শব্দ ব্যবহৃত হয়?
ক) Level খ) Rated গ) Class ঘ) Grade

✅ **উত্তর: খ**
**ব্যাখ্যা:** TIA-942-তে **Rated-1 থেকে Rated-4** (কারণ "Tier" Uptime Institute-এর ব্র্যান্ড)।
❌ ক, গ, ঘ) এ নামে TIA-942-এর স্তর নেই।

---

**Q19. (Tricky)** **Failback** বলতে কী বোঝায়?
ক) Primary ব্যর্থ হলে standby-তে যাওয়া খ) Backup নেওয়া গ) মেরামতের পর আবার primary system-এ ফেরা ঘ) Cluster থেকে node মুছে ফেলা

✅ **উত্তর: গ**
**ব্যাখ্যা:** Failover-এর বিপরীত প্রক্রিয়া = Failback।
❌ ক) এটি Failover; খ) backup প্রক্রিয়া; ঘ) cluster management, failback নয়।

---

**Q20. (Tricky)** Object storage সম্পর্কে নিচের কোন বক্তব্যটি **ভুল**?
ক) Flat namespace ব্যবহার করে খ) প্রতিটি object-এ metadata থাকে গ) REST API দিয়ে access করা যায় ঘ) ফাইল-সিস্টেম hierarchy ও কম-latency in-place block update-এর জন্য আদর্শ

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** এগুলো file/block storage-এর বৈশিষ্ট্য; object storage unstructured, বিপুল ডেটা ও backup/archive-এ ভালো।
❌ ক, খ, গ) সবই object storage-এর সঠিক বৈশিষ্ট্য।

---

_Part 1 সমাপ্ত। পরবর্তী: Part 2 (Cloud, Virtualization, Containers, Network/Storage Virtualization)।_
