# 💾 RAID (Redundant Array of Independent Disks) — Complete Exam Notes

> **Target:** BCS (IT), Bangladesh Bank AD/AP (ICT), Assistant Programmer, Assistant Network Engineer (ANE), Assistant Maintenance Engineer (AME) ও অন্যান্য CSE/IT নিয়োগ পরীক্ষা
> **Subject Area:** Operating System / Computer Architecture / Storage Systems

---

## 📑 সূচিপত্র

1. [Topic Introduction](#1-topic-introduction)
2. [Important Definitions](#2-important-definitions)
3. [Core Concepts: Striping, Mirroring, Parity](#3-core-concepts-striping-mirroring-parity)
4. [RAID Levels (Standard)](#4-raid-levels-standard)
5. [Nested / Hybrid RAID](#5-nested--hybrid-raid)
6. [Important Formulas](#6-important-formulas)
7. [Step-by-Step Examples](#7-step-by-step-examples)
8. [Master Comparison Table](#8-master-comparison-table)
9. [Hardware vs Software RAID](#9-hardware-vs-software-raid)
10. [Advantages & Disadvantages](#10-advantages--disadvantages)
11. [Applications / Real-Life Use](#11-applications--real-life-use)
12. [Common Confusions & Exam Traps](#12-common-confusions--exam-traps)
13. [Important MCQs](#13-important-mcqs)
14. [Quick Revision](#14-quick-revision)

---

## 1. Topic Introduction

একটি মাত্র Hard Disk ব্যবহার করলে দুটি বড় সমস্যা থাকে:

1. **Reliability সমস্যা** — Disk নষ্ট হলে সব Data হারিয়ে যায়।
2. **Performance সমস্যা** — একটি Disk একবারে সীমিত পরিমাণ Data Read/Write করতে পারে।

এই সমস্যা সমাধানের জন্য একাধিক Physical Disk একসাথে যুক্ত করে Operating System-এর কাছে **একটি Logical Disk** হিসেবে উপস্থাপন করা হয়। এই প্রযুক্তির নামই **RAID**।

### 📜 ইতিহাস (Exam-এ আসে)
- **১৯৮৭–৮৮ সালে** University of California, **Berkeley**-র তিন গবেষক **David Patterson, Garth Gibson এবং Randy Katz** এই ধারণা প্রস্তাব করেন।
- তাঁদের বিখ্যাত Paper: *"A Case for Redundant Arrays of Inexpensive Disks (RAID)"* (ACM SIGMOD, 1988)।
- শুরুতে **I = Inexpensive** ছিল; পরে Industry একে **I = Independent** বানায়। Exam-এ দুটোই সঠিক হিসেবে গণ্য হতে পারে, তবে বর্তমান প্রচলিত রূপ **Independent**।

### 🏠 বাস্তব উদাহরণ
ধরো তুমি গুরুত্বপূর্ণ খাতার একটি কপি রাখো (Mirroring), অথবা একটি বড় বইয়ের পাতাগুলো ৪ জন বন্ধুকে ভাগ করে দিয়ে একসাথে পড়াও (Striping — দ্রুত কাজ)। RAID ঠিক এই দুই ধারণাকে Disk-এর ক্ষেত্রে প্রয়োগ করে।

---

## 2. Important Definitions

| Term | English Definition | বাংলা ব্যাখ্যা |
|---|---|---|
| **RAID** | A data storage virtualization technology that combines multiple physical disks into one or more logical units for redundancy, performance, or both. | একাধিক Disk মিলিয়ে একটি Logical Disk বানানো, যাতে Data নিরাপদ থাকে বা Speed বাড়ে (বা দুটোই)। |
| **Striping** | Splitting data into blocks/strips and distributing them across multiple disks. | Data টুকরো করে বিভিন্ন Disk-এ ভাগ করে রাখা। |
| **Mirroring** | Writing identical copies of data to two or more disks. | একই Data হুবহু একাধিক Disk-এ লেখা। |
| **Parity** | Redundant information (usually computed by XOR) used to reconstruct lost data. | XOR দিয়ে হিসাব করা অতিরিক্ত তথ্য, যা দিয়ে হারানো Data পুনর্গঠন করা যায়। |
| **Redundancy** | Extra data stored to tolerate failures. | ব্যর্থতা সামলানোর জন্য অতিরিক্ত তথ্য রাখা। |
| **Fault Tolerance** | Ability of a system to continue operating after component failure. | কোনো অংশ নষ্ট হলেও System চালু থাকার ক্ষমতা। |
| **Stripe Size / Chunk Size** | Size of each data block written to a disk before moving to the next disk. | এক Disk-এ কত বড় Block লিখে পরের Disk-এ যাবে। |
| **Degraded Mode** | State of an array running with a failed disk, still serving data using redundancy. | একটি Disk নষ্ট অবস্থায় Array চলছে, তবে ঝুঁকিতে। |
| **Rebuild** | Process of reconstructing data onto a replacement disk. | নতুন Disk-এ হারানো Data আবার তৈরি করা। |
| **Hot Spare** | A standby disk that automatically replaces a failed disk. | অপেক্ষমাণ অতিরিক্ত Disk, Failure হলে নিজে থেকেই কাজে লাগে। |
| **Hot Swap** | Replacing a disk while the system is running. | System বন্ধ না করেই Disk বদলানো। |
| **Write Penalty** | Number of physical I/O operations required for one logical write. | একটি লেখার জন্য আসলে কতগুলো Disk I/O লাগে। |
| **JBOD** | "Just a Bunch Of Disks" — disks used individually or concatenated, without striping/redundancy. | শুধু Disk জোড়া লাগানো; আসল RAID নয়। |

---

## 3. Core Concepts: Striping, Mirroring, Parity

RAID-এর সব Level এই তিনটি কৌশলের কোনো না কোনো Combination।

### 3.1 Striping (Performance ↑)

```
Data: A1 A2 A3 A4 A5 A6

  Disk 0     Disk 1
 +------+   +------+
 |  A1  |   |  A2  |
 |  A3  |   |  A4  |
 |  A5  |   |  A6  |
 +------+   +------+
```
- দুই Disk একসাথে কাজ করে → Read/Write প্রায় **২ গুণ** দ্রুত।
- কিন্তু **Redundancy নেই** — একটি Disk নষ্ট হলে সব Data নষ্ট।

**Striping-এর ধরন:**
| Type | কোন Level-এ |
|---|---|
| **Bit-level** striping | RAID 2 |
| **Byte-level** striping | RAID 3 |
| **Block-level** striping | RAID 0, 4, 5, 6 |

### 3.2 Mirroring (Reliability ↑)

```
  Disk 0     Disk 1
 +------+   +------+
 |  A1  |   |  A1  |
 |  A2  |   |  A2  |
 |  A3  |   |  A3  |
 +------+   +------+
```
- একটি Disk নষ্ট হলে অন্যটি থেকে Data পাওয়া যায়।
- কিন্তু **Storage-এর ৫০% অপচয়** (2-disk mirror-এ)।

### 3.3 Parity (XOR ভিত্তিক)

XOR-এর মূল বৈশিষ্ট্য:
```
A ⊕ A = 0
A ⊕ 0 = A
যদি P = A ⊕ B ⊕ C  হয়, তবে  B = A ⊕ C ⊕ P
```
অর্থাৎ যেকোনো **একটি** হারানো Block বাকি Block ও Parity-র XOR করে ফেরত পাওয়া যায়।

✅ **Parity-র সুবিধা:** Mirroring-এর চেয়ে কম Storage খরচে Fault Tolerance।
❌ **অসুবিধা:** Write করার সময় Parity হিসাব করতে হয় → Write ধীর।

---

## 4. RAID Levels (Standard)

### 🔹 RAID 0 — Striping (No Redundancy)

```
  Disk 0   Disk 1   Disk 2
  [ A1 ]   [ A2 ]   [ A3 ]
  [ A4 ]   [ A5 ]   [ A6 ]
```
| Property | Value |
|---|---|
| Technique | Block-level striping |
| Minimum Disks | **2** |
| Usable Capacity | **N × S** (100%) |
| Fault Tolerance | **0** (কোনো Disk নষ্ট সহ্য করে না) |
| Read / Write | দুটোই খুব দ্রুত |

- ⚠️ নামে RAID হলেও **Redundant নয়** — এটাই সবচেয়ে বড় Exam Trap।
- N টি Disk-এর RAID 0-তে Failure-এর সম্ভাবনা একটি Disk-এর চেয়ে **বেশি** (যেকোনো একটি নষ্ট হলেই শেষ)।
- **ব্যবহার:** Video editing scratch disk, Gaming, Temporary data — যেখানে Speed জরুরি কিন্তু Data হারালে সমস্যা নেই।

---

### 🔹 RAID 1 — Mirroring

```
  Disk 0   Disk 1
  [ A1 ]   [ A1 ]
  [ A2 ]   [ A2 ]
```
| Property | Value |
|---|---|
| Technique | Mirroring |
| Minimum Disks | **2** |
| Usable Capacity | **S** (2 disk-এ 50%) — সাধারণভাবে N-way mirror-এ 1 disk-এর সমান |
| Fault Tolerance | **N − 1** disk (2-disk-এ 1টি) |
| Read | দ্রুত (দুই Disk থেকে পড়া যায়) |
| Write | একক Disk-এর মতো (দুই জায়গায় লিখতে হয়) |

- Parity হিসাব নেই → Rebuild সহজ ও দ্রুত (শুধু Copy)।
- **ব্যবহার:** OS/Boot drive, ছোট Server, Accounting data।

---

### 🔹 RAID 2 — Bit-level Striping + Hamming Code

| Property | Value |
|---|---|
| Technique | **Bit-level** striping + **Hamming Code** (ECC) |
| Disk Spindle | Synchronized হতে হয় |
| Status | **Obsolete** — বাস্তবে ব্যবহৃত হয় না |

- আধুনিক Hard Disk-এ নিজস্ব ECC থাকায় RAID 2 অপ্রয়োজনীয় হয়ে গেছে।
- Exam-এ প্রশ্ন: **"Which RAID level uses Hamming code?" → RAID 2**

---

### 🔹 RAID 3 — Byte-level Striping + Dedicated Parity

```
  Disk 0   Disk 1   Disk 2   Disk 3 (Parity)
  [ B1 ]   [ B2 ]   [ B3 ]   [ P(1-3) ]
```
| Property | Value |
|---|---|
| Technique | **Byte-level** striping + **dedicated** parity disk |
| Minimum Disks | **3** |
| Capacity | (N − 1) × S |
| Fault Tolerance | 1 disk |

- প্রতিটি Request-এ সব Disk একসাথে কাজ করে → বড় Sequential transfer ভালো, কিন্তু একসাথে অনেক ছোট Request সামলাতে পারে না।
- বর্তমানে প্রায় অপ্রচলিত।

---

### 🔹 RAID 4 — Block-level Striping + Dedicated Parity

```
  Disk 0   Disk 1   Disk 2   Disk 3 (Parity)
  [ A1 ]   [ A2 ]   [ A3 ]   [ Pa ]
  [ B1 ]   [ B2 ]   [ B3 ]   [ Pb ]
  [ C1 ]   [ C2 ]   [ C3 ]   [ Pc ]
```
| Property | Value |
|---|---|
| Technique | **Block-level** striping + **dedicated** parity disk |
| Minimum Disks | **3** |
| Capacity | (N − 1) × S |
| Fault Tolerance | 1 disk |

- ⚠️ **মূল সমস্যা:** প্রতিটি Write-এ একই **Parity Disk** আপডেট করতে হয় → **Parity disk bottleneck**।
- এই সমস্যা সমাধানেই RAID 5 এসেছে।

---

### 🔹 RAID 5 — Block-level Striping + Distributed Parity ⭐ (সবচেয়ে বেশি জিজ্ঞাসিত)

```
  Disk 0   Disk 1   Disk 2   Disk 3
  [ A1 ]   [ A2 ]   [ A3 ]   [ Pa ]
  [ B1 ]   [ B2 ]   [ Pb ]   [ B3 ]
  [ C1 ]   [ Pc ]   [ C2 ]   [ C3 ]
  [ Pd ]   [ D1 ]   [ D2 ]   [ D3 ]
```
| Property | Value |
|---|---|
| Technique | Block-level striping + **distributed** parity |
| Minimum Disks | **3** |
| Capacity | **(N − 1) × S** |
| Fault Tolerance | **1 disk** |
| Read | দ্রুত |
| Write | ধীর (Write penalty = **4**) |

- Parity সব Disk-এ **ঘুরিয়ে ঘুরিয়ে (rotating)** রাখা হয় → কোনো একক Parity bottleneck নেই।
- একটি Disk নষ্ট হলে **Degraded mode**-এ চলে; Rebuild চলাকালীন আরেকটি Disk নষ্ট হলে **সব Data নষ্ট**।
- বড় আকারের Disk-এ Rebuild অনেক সময় নেয় → দ্বিতীয় Failure বা **URE (Unrecoverable Read Error)**-এর ঝুঁকি বাড়ে। এজন্য বড় Array-তে এখন RAID 6 পছন্দ করা হয়।
- **ব্যবহার:** File server, Web server, General-purpose storage, NAS।

---

### 🔹 RAID 6 — Block-level Striping + Double Distributed Parity

```
  Disk 0   Disk 1   Disk 2   Disk 3   Disk 4
  [ A1 ]   [ A2 ]   [ A3 ]   [ Pa ]   [ Qa ]
  [ B1 ]   [ B2 ]   [ Pb ]   [ Qb ]   [ B3 ]
  [ C1 ]   [ Pc ]   [ Qc ]   [ C2 ]   [ C3 ]
```
| Property | Value |
|---|---|
| Technique | Block striping + **two independent parity** (P ও Q) |
| Minimum Disks | **4** |
| Capacity | **(N − 2) × S** |
| Fault Tolerance | **যেকোনো 2 disk** একসাথে |
| Write penalty | **6** |

- P সাধারণত XOR, Q সাধারণত **Reed–Solomon** কোড দিয়ে হিসাব করা হয়।
- RAID 5-এর চেয়ে নিরাপদ, তবে Write আরও ধীর।
- **ব্যবহার:** বড় Archive, Backup server, Enterprise NAS।

---

## 5. Nested / Hybrid RAID

দুটি RAID Level একসাথে মিলিয়ে তৈরি। নিয়ম: **প্রথম সংখ্যা = নিচের স্তর (আগে প্রয়োগ), দ্বিতীয় সংখ্যা = উপরের স্তর।**

### 🔹 RAID 10 (RAID 1+0) — Stripe of Mirrors ⭐

```
              RAID 0 (Stripe)
          ┌──────────┴──────────┐
     RAID 1 (Mirror)      RAID 1 (Mirror)
     ┌────┴────┐          ┌────┴────┐
   Disk0     Disk1      Disk2     Disk3
   [A1]      [A1]       [A2]      [A2]
   [A3]      [A3]       [A4]      [A4]
```
- আগে **Mirror** জোড়া তৈরি, তারপর সেগুলোর ওপর **Stripe**।
- Minimum Disks: **4** (জোড় সংখ্যায়)
- Capacity: **N/2 × S** (50%)
- Fault Tolerance: প্রতিটি Mirror pair থেকে **1টি** করে নষ্ট হতে পারে; একই Pair-এর দুটি নষ্ট হলে Array নষ্ট।
- Speed + Safety দুটোই ভালো, Write penalty মাত্র **2** → **Database server**-এর জন্য আদর্শ।

### 🔹 RAID 01 (RAID 0+1) — Mirror of Stripes

```
              RAID 1 (Mirror)
          ┌──────────┴──────────┐
     RAID 0 (Stripe)      RAID 0 (Stripe)
     ┌────┴────┐          ┌────┴────┐
   Disk0     Disk1      Disk2     Disk3
   [A1]      [A2]       [A1]      [A2]
```
- আগে **Stripe** set, তারপর পুরো Stripe set-এর **Mirror**।
- একটি Disk নষ্ট হলে সেই পুরো Stripe set অকেজো হয়ে যায় → ঝুঁকি বেশি।

### ⚖️ RAID 10 vs RAID 01

| বিষয় | RAID 10 (1+0) | RAID 01 (0+1) |
|---|---|---|
| গঠন | Stripe of Mirrors | Mirror of Stripes |
| প্রথমে কী হয় | Mirroring | Striping |
| Capacity | 50% | 50% |
| Fault tolerance | **বেশি** | কম |
| ১টি Disk নষ্টের পর | শুধু সেই Pair দুর্বল | পুরো একটি Stripe set অকেজো |
| 4-disk-এ ১টি নষ্টের পর পরের Random failure টিকে যাওয়ার সম্ভাবনা | **2/3** | **1/3** |
| Rebuild | শুধু এক Disk Copy | পুরো Stripe set Rebuild |
| পছন্দনীয় | ✅ হ্যাঁ | ❌ কম |

### 🔹 RAID 50 ও RAID 60

| Level | গঠন | Min Disks | Fault Tolerance |
|---|---|---|---|
| **RAID 50 (5+0)** | কয়েকটি RAID 5 group-এর ওপর Striping | **6** | প্রতি RAID 5 group-এ 1টি |
| **RAID 60 (6+0)** | কয়েকটি RAID 6 group-এর ওপর Striping | **8** | প্রতি RAID 6 group-এ 2টি |

---

## 6. Important Formulas

ধরি, **N = Disk সংখ্যা**, **S = প্রতিটি Disk-এর Capacity** (সব Disk সমান হলে)।

```
RAID 0   : Usable = N × S                Efficiency = 100%
RAID 1   : Usable = S  (2-disk mirror)   Efficiency = 1/N  (2-disk-এ 50%)
RAID 3/4 : Usable = (N − 1) × S          Efficiency = (N − 1)/N
RAID 5   : Usable = (N − 1) × S          Efficiency = (N − 1)/N
RAID 6   : Usable = (N − 2) × S          Efficiency = (N − 2)/N
RAID 10  : Usable = (N / 2) × S          Efficiency = 50%
RAID 50  : Usable = (N − G) × S          G = RAID 5 group সংখ্যা
RAID 60  : Usable = (N − 2G) × S         G = RAID 6 group সংখ্যা
```

### ⚠️ ভিন্ন আকারের Disk হলে
Array-তে **সবচেয়ে ছোট Disk-এর Capacity** ধরে হিসাব হয় (প্রচলিত Hardware/Standard RAID-এ):
```
Usable = (Formula-এর Disk সংখ্যা) × S_min
```

### Write Penalty (প্রতি একটি Logical Write-এ Physical I/O)

| RAID Level | Write Penalty | কেন |
|---|---|---|
| RAID 0 | **1** | শুধু Data লেখা |
| RAID 1 / 10 | **2** | দুই Copy লেখা |
| RAID 5 | **4** | Old data Read + Old parity Read + New data Write + New parity Write |
| RAID 6 | **6** | Old data + Old P + Old Q Read, তারপর তিনটিই Write |

### RAID 5 Small Write — Parity Update Formula
```
New Parity = Old Parity ⊕ Old Data ⊕ New Data
```
(এজন্য পুরো Stripe পড়ার দরকার হয় না — "Read-Modify-Write")

### Effective IOPS Formula (Advanced, মাঝে মাঝে আসে)
```
Functional IOPS = (Raw IOPS × Read%) + (Raw IOPS × Write% / Write Penalty)
```

---

## 7. Step-by-Step Examples

### 📝 Example 1: Capacity Calculation

**প্রশ্ন:** 6টি 2 TB Disk দিয়ে বিভিন্ন RAID-এ Usable capacity কত?

| RAID | Calculation | Usable |
|---|---|---|
| RAID 0 | 6 × 2 | **12 TB** |
| RAID 1 (6-way mirror — সব Disk-এ একই Data) | 1 × 2 | **2 TB** |
| RAID 5 | (6 − 1) × 2 | **10 TB** |
| RAID 6 | (6 − 2) × 2 | **8 TB** |
| RAID 10 | (6 / 2) × 2 | **6 TB** |
| RAID 50 (2 group × 3 disk) | (6 − 2) × 2 | **8 TB** |

### 📝 Example 2: Mixed Size Disk

**প্রশ্ন:** 1 TB, 2 TB, 2 TB — তিনটি Disk দিয়ে RAID 5-এ Usable capacity?

```
S_min = 1 TB
Usable = (3 − 1) × 1 TB = 2 TB
```
➡️ বাকি 2 TB (প্রতিটি 2 TB disk থেকে 1 TB) অব্যবহৃত থাকে।

### 📝 Example 3: Parity দিয়ে Data Recovery (XOR)

RAID 5-এ একটি Stripe:
```
D1 = 1010
D2 = 1100
D3 = 0011
```
**Step 1 — Parity হিসাব:**
```
D1 ⊕ D2      = 1010 ⊕ 1100 = 0110
0110 ⊕ D3    = 0110 ⊕ 0011 = 0101
∴ P = 0101
```
**Step 2 — ধরো Disk 2 (D2) নষ্ট হয়ে গেল। পুনর্গঠন:**
```
D2 = D1 ⊕ D3 ⊕ P
   = 1010 ⊕ 0011 ⊕ 0101
   = 1001 ⊕ 0101
   = 1100  ✅ (মূল D2-এর সাথে মিলে গেছে)
```

### 📝 Example 4: RAID 5 Small Write

D2 পরিবর্তন হয়ে **1100 → 1111** হলো। পুরো Stripe না পড়েই নতুন Parity:
```
New P = Old P ⊕ Old D2 ⊕ New D2
      = 0101 ⊕ 1100 ⊕ 1111
      = 1001 ⊕ 1111
      = 0110
```
**যাচাই:** D1 ⊕ New D2 ⊕ D3 = 1010 ⊕ 1111 ⊕ 0011 = 0101 ⊕ 0011 = **0110** ✅

I/O হলো: Old D2 read (1) + Old P read (1) + New D2 write (1) + New P write (1) = **4** → এটাই **RAID 5 Write Penalty = 4**।

### 📝 Example 5: Fault Tolerance যাচাই

8টি Disk-এর RAID 10 (4টি Mirror pair):
- সর্বনিম্ন নিশ্চিত Tolerance: **1 disk** (খারাপ ক্ষেত্রে দ্বিতীয়টি একই pair-এ পড়লে নষ্ট)
- সর্বোচ্চ: **4 disk** (প্রতিটি pair থেকে একটি করে নষ্ট হলে)

### 📝 Example 6: IOPS হিসাব

4টি Disk, প্রতিটি 150 IOPS → Raw IOPS = 600। Workload: 60% Read, 40% Write, RAID 5।
```
Functional IOPS = (600 × 0.6) + (600 × 0.4 / 4)
                = 360 + 60
                = 420 IOPS
```
একই Workload RAID 10-এ: 360 + (240 / 2) = **480 IOPS** → RAID 10 Write-heavy কাজে ভালো।

---

## 8. Master Comparison Table

| Level | Technique | Min Disks | Usable Capacity | Fault Tolerance | Read | Write | Write Penalty |
|---|---|---|---|---|---|---|---|
| **RAID 0** | Block striping | 2 | N × S | **0** | ⭐⭐⭐ | ⭐⭐⭐ | 1 |
| **RAID 1** | Mirroring | 2 | S (50% in 2-disk) | N − 1 | ⭐⭐⭐ | ⭐⭐ | 2 |
| **RAID 2** | Bit striping + Hamming | — (বহু Disk) | — | 1 | — | — | — |
| **RAID 3** | Byte striping + dedicated parity | 3 | (N−1) × S | 1 | ⭐⭐ (sequential) | ⭐ | — |
| **RAID 4** | Block striping + dedicated parity | 3 | (N−1) × S | 1 | ⭐⭐⭐ | ⭐ (parity bottleneck) | 4 |
| **RAID 5** | Block striping + distributed parity | 3 | (N−1) × S | 1 | ⭐⭐⭐ | ⭐⭐ | 4 |
| **RAID 6** | Block striping + dual parity | 4 | (N−2) × S | 2 | ⭐⭐⭐ | ⭐ | 6 |
| **RAID 10** | Stripe of mirrors | 4 | N/2 × S | ≥1 (প্রতি pair-এ 1) | ⭐⭐⭐ | ⭐⭐⭐ | 2 |
| **RAID 50** | Stripe of RAID 5 | 6 | (N−G) × S | প্রতি group-এ 1 | ⭐⭐⭐ | ⭐⭐ | — |
| **RAID 60** | Stripe of RAID 6 | 8 | (N−2G) × S | প্রতি group-এ 2 | ⭐⭐⭐ | ⭐ | — |

### 🎯 কোন কাজে কোন RAID

| প্রয়োজন | উপযুক্ত RAID |
|---|---|
| শুধু Speed, Data হারালে সমস্যা নেই | RAID 0 |
| ছোট System, সর্বোচ্চ Simplicity + Safety | RAID 1 |
| Read-heavy, কম খরচে Redundancy | RAID 5 |
| বড় Disk, 2-disk failure সহ্য প্রয়োজন | RAID 6 |
| Database / Write-heavy + High availability | RAID 10 |
| খুব বড় Enterprise Array | RAID 50 / 60 |

---

## 9. Hardware vs Software RAID

| বিষয় | Hardware RAID | Software RAID | Firmware / Fake RAID |
|---|---|---|---|
| কে Manage করে | ডেডিকেটেড **RAID Controller card** | **Operating System** (যেমন Linux `mdadm`, Windows Storage Spaces) | Motherboard BIOS/UEFI + OS Driver |
| CPU ব্যবহার | নিজস্ব Processor → Host CPU-র লোড কম | Host CPU ব্যবহার করে | Host CPU |
| খরচ | বেশি | কম / বিনামূল্যে | কম |
| Battery-backed cache | সাধারণত থাকে | না | না |
| Portability | Controller নির্ভর (একই মডেল লাগে) | OS নির্ভর, Hardware স্বাধীন | দুর্বল |
| Boot/OS থেকে স্বাধীনতা | OS RAID বুঝতে পারে না, একটি Disk দেখে | OS চালু হলে কাজ করে | মাঝামাঝি |

### 🔧 Related Terms
- **Write-back cache:** Controller cache-এ লিখে সাথে সাথে "done" বলে → দ্রুত, তবে বিদ্যুৎ গেলে ঝুঁকি (তাই **BBU — Battery Backup Unit** লাগে)।
- **Write-through cache:** Disk-এ লেখা শেষ হলে তবেই "done" → নিরাপদ, ধীর।
- **Write hole problem (RAID 5/6):** Data ও Parity লেখার মাঝে বিদ্যুৎ বিচ্ছিন্ন হলে Data-Parity অমিল হয়ে যায়।

---

## 10. Advantages & Disadvantages

### ✅ Advantages
- **High availability:** Disk নষ্ট হলেও System চালু থাকে (RAID 1, 5, 6, 10)।
- **Better performance:** Striping-এর মাধ্যমে Parallel I/O।
- **Large logical volume:** ছোট ছোট Disk মিলিয়ে বড় Volume।
- **Hot swap ও Hot spare** সুবিধায় Downtime কম।

### ❌ Disadvantages
- **RAID is NOT a backup** — ভুলবশত Delete, Virus/Ransomware, File corruption, আগুন বা চুরিতে RAID রক্ষা করে না।
- Redundant level-এ Storage অপচয় (Mirroring-এ 50%)।
- Parity RAID-এ Write ধীর।
- Rebuild সময়সাপেক্ষ ও ঝুঁকিপূর্ণ।
- Hardware RAID ব্যয়বহুল ও Controller-নির্ভর।

---

## 11. Applications / Real-Life Use

| ক্ষেত্র | সাধারণত ব্যবহৃত RAID |
|---|---|
| ব্যাংকের Core Banking Database Server | RAID 10 |
| File Server / NAS (অফিস) | RAID 5 / RAID 6 |
| Web Server | RAID 1 / RAID 5 |
| Video Editing Workstation | RAID 0 (scratch), RAID 5/6 (storage) |
| Data Center বড় Storage Array | RAID 6 / RAID 60 |
| Server-এর OS/Boot Drive | RAID 1 |
| Backup / Archive Server | RAID 6 |

---

## 12. Common Confusions & Exam Traps

| ❌ ভুল ধারণা | ✅ সঠিক তথ্য |
|---|---|
| RAID 0 Data নিরাপদ রাখে | RAID 0-তে **কোনো Redundancy নেই**; Fault tolerance = 0 |
| RAID = Backup | RAID **Backup নয়**; শুধু Disk failure থেকে রক্ষা করে |
| RAID 5 দুটি Disk failure সহ্য করে | RAID 5 → **1টি**, RAID 6 → **2টি** |
| RAID 5-এর Minimum disk 2 | **3** |
| RAID 6-এর Minimum disk 3 | **4** |
| RAID 10 ও RAID 01 একই | RAID 10 = Stripe of mirrors; RAID 01 = Mirror of stripes; **RAID 10 বেশি নির্ভরযোগ্য** |
| RAID 4 ও RAID 5 একই | RAID 4-এ **dedicated** parity disk; RAID 5-এ **distributed** parity |
| RAID 3 ও RAID 4 একই | RAID 3 = **Byte-level**, RAID 4 = **Block-level** striping |
| Hamming code ব্যবহার হয় RAID 3-এ | Hamming code → **RAID 2** |
| JBOD একটি RAID level | JBOD আসলে RAID নয় (striping/redundancy নেই) |
| RAID 1-এ Write speed দ্বিগুণ হয় | RAID 1-এ **Read** দ্রুত হতে পারে, Write একক Disk-এর মতো |
| ভিন্ন আকারের Disk-এর মোট Capacity পুরোটা পাওয়া যায় | Standard RAID-এ **সবচেয়ে ছোট Disk**-এর আকার ধরা হয় |
| Parity মানে Data-র Copy | Parity হলো **XOR হিসাব**, Copy নয় |
| RAID 5-এর Write penalty 2 | RAID 5 → **4**, RAID 6 → **6**, RAID 1/10 → **2** |

### 🧠 মনে রাখার কৌশল
```
"0 → Zero safety"         (RAID 0 = শূন্য নিরাপত্তা)
"1 → One more copy"       (RAID 1 = আরেকটি কপি)
"2 → Hamming (H দুই ধাপ)"  (RAID 2 = Hamming)
"3 → Byte,  4 → Block (dedicated parity)"
"5 → 1 parity spread,  6 → 2 parity spread"
"Min disk: 0/1 → 2, 5 → 3, 6 → 4, 10 → 4, 50 → 6, 60 → 8"
```

---

## 13. Important MCQs

**প্রশ্ন ১.** RAID-এর পূর্ণরূপ কোনটি (বর্তমানে প্রচলিত)?
- ক) Random Array of Inexpensive Disks
- খ) Redundant Array of Independent Disks
- গ) Rapid Access of Integrated Disks
- ঘ) Redundant Access of Internal Drives

✅ **উত্তর: খ) Redundant Array of Independent Disks**
📝 মূল Berkeley paper-এ "Inexpensive" ছিল, পরে Industry "Independent" গ্রহণ করে।

---

**প্রশ্ন ২.** কোন RAID level-এ কোনো Fault tolerance নেই?
- ক) RAID 1
- খ) RAID 5
- গ) RAID 0
- ঘ) RAID 10

✅ **উত্তর: গ) RAID 0**
📝 RAID 0 শুধু Striping করে; একটি Disk নষ্ট হলে পুরো Array-এর Data নষ্ট।

---

**প্রশ্ন ৩.** Disk mirroring কোন RAID level-এর বৈশিষ্ট্য?
- ক) RAID 0
- খ) RAID 1
- গ) RAID 3
- ঘ) RAID 5

✅ **উত্তর: খ) RAID 1**
📝 RAID 1 একই Data একাধিক Disk-এ হুবহু লেখে।

---

**প্রশ্ন ৪.** RAID 5 তৈরি করতে ন্যূনতম কয়টি Disk প্রয়োজন?
- ক) 2
- খ) 3
- গ) 4
- ঘ) 5

✅ **উত্তর: খ) 3**
📝 কমপক্ষে দুটি Data block ও একটি Parity block-এর জন্য 3টি Disk লাগে।

---

**প্রশ্ন ৫.** Which RAID level uses Hamming code for error correction?
- ক) RAID 1
- খ) RAID 2
- গ) RAID 3
- ঘ) RAID 6

✅ **উত্তর: খ) RAID 2**
📝 RAID 2 bit-level striping ও Hamming code ব্যবহার করে; বর্তমানে অপ্রচলিত।

---

**প্রশ্ন ৬.** RAID 4 ও RAID 5-এর মূল পার্থক্য কী?
- ক) RAID 4-এ Mirroring, RAID 5-এ Striping
- খ) RAID 4-এ dedicated parity disk, RAID 5-এ distributed parity
- গ) RAID 4-এ bit-level, RAID 5-এ byte-level striping
- ঘ) RAID 5-এ কোনো parity নেই

✅ **উত্তর: খ)**
📝 RAID 4-এর একক Parity disk Write-এর সময় Bottleneck তৈরি করে; RAID 5 Parity সব Disk-এ ছড়িয়ে দিয়ে এ সমস্যা দূর করে।

---

**প্রশ্ন ৭.** 5টি 4 TB Disk দিয়ে RAID 5 তৈরি করলে Usable capacity কত?
- ক) 20 TB
- খ) 16 TB
- গ) 12 TB
- ঘ) 10 TB

✅ **উত্তর: খ) 16 TB**
📝 (N − 1) × S = (5 − 1) × 4 = 16 TB।

---

**প্রশ্ন ৮.** 6টি 3 TB Disk দিয়ে RAID 6 তৈরি করলে Usable capacity কত?
- ক) 18 TB
- খ) 15 TB
- গ) 12 TB
- ঘ) 9 TB

✅ **উত্তর: গ) 12 TB**
📝 (N − 2) × S = (6 − 2) × 3 = 12 TB।

---

**প্রশ্ন ৯.** RAID 6 একসাথে সর্বোচ্চ কয়টি Disk failure নিশ্চিতভাবে সহ্য করতে পারে?
- ক) 1
- খ) 2
- গ) 3
- ঘ) N − 1

✅ **উত্তর: খ) 2**
📝 RAID 6-এ দুটি স্বাধীন Parity (P ও Q) থাকে।

---

**প্রশ্ন ১০.** RAID 10 সম্পর্কে কোনটি সঠিক?
- ক) Mirror of stripes
- খ) Stripe of mirrors
- গ) Distributed parity ব্যবহার করে
- ঘ) ন্যূনতম 3টি Disk লাগে

✅ **উত্তর: খ) Stripe of mirrors**
📝 RAID 1+0: আগে Mirror pair, তারপর তাদের ওপর Striping; ন্যূনতম 4টি Disk।

---

**প্রশ্ন ১১.** RAID 5-এ একটি Small write-এর Write penalty কত?
- ক) 1
- খ) 2
- গ) 4
- ঘ) 6

✅ **উত্তর: গ) 4**
📝 Old data read, Old parity read, New data write, New parity write = 4টি I/O।

---

**প্রশ্ন ১২.** Parity হিসাব করতে সাধারণত কোন Logical operation ব্যবহৃত হয়?
- ক) AND
- খ) OR
- গ) XOR
- ঘ) NAND

✅ **উত্তর: গ) XOR**
📝 XOR-এর বৈশিষ্ট্য (A ⊕ A = 0) কাজে লাগিয়ে হারানো Block পুনর্গঠন করা যায়।

---

**প্রশ্ন ১৩.** একটি 2-data-disk Parity array-তে D1 = 1011 এবং Parity P = 1101। D2 নষ্ট হয়ে গেলে D2-এর মান কত?
- ক) 1001
- খ) 0010
- গ) 1111
- ঘ) 0110

✅ **উত্তর: ঘ) 0110**
📝 D2 = D1 ⊕ P = 1011 ⊕ 1101 = **0110**। যাচাই: D1 ⊕ D2 = 1011 ⊕ 0110 = 1101 = P ✅

---

**প্রশ্ন ১৪.** RAID সম্পর্কে কোন উক্তিটি **ভুল**?
- ক) RAID 1 Disk failure থেকে রক্ষা করে
- খ) RAID ভুলবশত Delete করা File ফিরিয়ে দিতে পারে
- গ) RAID 0 Performance বাড়ায়
- ঘ) RAID 6 দুটি Disk failure সহ্য করে

✅ **উত্তর: খ)**
📝 RAID Backup নয়; Delete করা File সব Mirror/Parity-তেও সাথে সাথে Delete হয়ে যায়।

---

**প্রশ্ন ১৫.** 1 TB, 2 TB ও 3 TB আকারের তিনটি Disk দিয়ে RAID 5 করলে Usable capacity কত হবে?
- ক) 6 TB
- খ) 4 TB
- গ) 3 TB
- ঘ) 2 TB

✅ **উত্তর: ঘ) 2 TB**
📝 সবচেয়ে ছোট Disk (1 TB) ধরে: (3 − 1) × 1 = 2 TB।

---

**প্রশ্ন ১৬.** ব্যাংকের একটি Write-intensive Database server-এর জন্য সাধারণত কোন RAID level সবচেয়ে উপযুক্ত?
- ক) RAID 0
- খ) RAID 5
- গ) RAID 10
- ঘ) RAID 3

✅ **উত্তর: গ) RAID 10**
📝 RAID 10-এ Write penalty কম (2) এবং Redundancy আছে; RAID 5-এর Parity overhead Write ধীর করে।

---

**প্রশ্ন ১৭.** Failure হওয়ার পর স্বয়ংক্রিয়ভাবে নষ্ট Disk-এর জায়গা নেয় এমন Standby disk-কে কী বলে?
- ক) Hot swap
- খ) Hot spare
- গ) Parity disk
- ঘ) Mirror disk

✅ **উত্তর: খ) Hot spare**
📝 Hot swap হলো চালু অবস্থায় Disk বদলানোর ক্ষমতা; Hot spare হলো অপেক্ষমাণ অতিরিক্ত Disk।

---

**প্রশ্ন ১৮.** Byte-level striping ও dedicated parity disk কোন RAID level ব্যবহার করে?
- ক) RAID 2
- খ) RAID 3
- গ) RAID 4
- ঘ) RAID 5

✅ **উত্তর: খ) RAID 3**
📝 RAID 3 = Byte-level; RAID 4 = Block-level — দুটোতেই dedicated parity।

---

**প্রশ্ন ১৯.** RAID 60 তৈরি করতে ন্যূনতম কয়টি Disk প্রয়োজন?
- ক) 4
- খ) 6
- গ) 8
- ঘ) 10

✅ **উত্তর: গ) 8**
📝 কমপক্ষে দুটি RAID 6 group (প্রতিটিতে 4টি) → 8টি।

---

**প্রশ্ন ২০.** 4-disk RAID 10 ও RAID 01-এ একটি Disk নষ্ট হওয়ার পর পরের Random disk failure-এ Array টিকে থাকার সম্ভাবনা যথাক্রমে —
- ক) 1/3 ও 2/3
- খ) 2/3 ও 1/3
- গ) 1/2 ও 1/2
- ঘ) 1 ও 0

✅ **উত্তর: খ) 2/3 ও 1/3**
📝 RAID 10-এ বাকি 3টির মধ্যে শুধু নষ্ট Disk-এর Mirror partner নষ্ট হলে Array শেষ (1/3 ঝুঁকি)। RAID 01-এ একটি Stripe set আগেই অকেজো; অপর Set-এর 2টির যেকোনোটি নষ্ট হলেই শেষ (2/3 ঝুঁকি)।

---

**প্রশ্ন ২১.** Linux-এ Software RAID তৈরি ও পরিচালনার জন্য কোন Tool ব্যবহৃত হয়?
- ক) fdisk
- খ) mdadm
- গ) mkfs
- ঘ) lvm

✅ **উত্তর: খ) mdadm**
📝 `mdadm` Linux MD (Multiple Device) Software RAID পরিচালনা করে; `lvm` হলো Logical Volume Manager, RAID-এর নিজস্ব Tool নয়।

---

**প্রশ্ন ২২.** RAID 5-এ New Parity হিসাবের সঠিক সূত্র কোনটি?
- ক) New P = Old P ⊕ New Data
- খ) New P = Old Data ⊕ New Data
- গ) New P = Old P ⊕ Old Data ⊕ New Data
- ঘ) New P = Old P AND New Data

✅ **উত্তর: গ)**
📝 Old data-র প্রভাব XOR করে সরিয়ে New data-র প্রভাব যোগ করা হয়।

---

## 14. Quick Revision

### ⚡ One-Line Facts
- **RAID** = Redundant Array of Independent (originally **Inexpensive**) Disks — **Patterson, Gibson, Katz**, UC Berkeley, **1987–88**।
- তিন মূল কৌশল: **Striping** (speed), **Mirroring** (copy), **Parity** (XOR)।
- **RAID 0** → Striping, Min 2, Capacity 100%, Fault tolerance **0**।
- **RAID 1** → Mirroring, Min 2, Capacity 50% (2-disk), Tolerance N−1।
- **RAID 2** → Bit-level + **Hamming code**, Obsolete।
- **RAID 3** → **Byte**-level + dedicated parity, Min 3।
- **RAID 4** → **Block**-level + dedicated parity, Min 3, Parity **bottleneck**।
- **RAID 5** → Block + **distributed** parity, Min **3**, (N−1)×S, Tolerance **1**, Write penalty **4**।
- **RAID 6** → Block + **dual** parity (P+Q), Min **4**, (N−2)×S, Tolerance **2**, Write penalty **6**।
- **RAID 10** → Stripe of mirrors, Min **4**, 50%, Write penalty **2**, Database-এর জন্য সেরা।
- **RAID 01** → Mirror of stripes, RAID 10-এর চেয়ে কম নির্ভরযোগ্য।
- **RAID 50** → Min **6**; **RAID 60** → Min **8**।
- ভিন্ন আকারের Disk → **সবচেয়ে ছোট** Disk অনুযায়ী Capacity।
- **RAID ≠ Backup** ❗
- Hot spare = অপেক্ষমাণ Disk; Hot swap = চালু অবস্থায় বদলানো।
- Degraded mode = একটি Disk নষ্ট অবস্থায় চলমান Array।
- Linux Software RAID Tool = **mdadm**।

### 📋 Ultra-Short Table

| Level | Min | Capacity | Tolerates |
|---|---|---|---|
| 0 | 2 | N | 0 |
| 1 | 2 | 1 | N−1 |
| 5 | 3 | N−1 | 1 |
| 6 | 4 | N−2 | 2 |
| 10 | 4 | N/2 | ≥1 (প্রতি pair-এ 1) |
| 50 | 6 | N−G | প্রতি group-এ 1 |
| 60 | 8 | N−2G | প্রতি group-এ 2 |

---

> 📚 **Reference:** Patterson, Gibson & Katz, *"A Case for Redundant Arrays of Inexpensive Disks (RAID)"*, ACM SIGMOD 1988; Silberschatz, Galvin & Gagne — *Operating System Concepts* (Mass-Storage Structure chapter); SNIA Common RAID Disk Data Format (DDF) definitions.

*✍️ Exam tip: Negative marking থাকলে Capacity/Min disk প্রশ্নে সূত্র দিয়ে নিজে হিসাব করে তবেই উত্তর দাগাবে।*
