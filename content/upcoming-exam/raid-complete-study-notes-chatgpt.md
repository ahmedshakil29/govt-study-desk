# RAID (Redundant Array of Independent Disks)
## Exam-Oriented Chapter Notes

> **এই নোটের উদ্দেশ্য:** RAID কী, কেন ব্যবহার করা হয়, RAID Level 0, 1, 5, 6, 10 কীভাবে কাজ করে, Capacity Calculation, সুবিধা-অসুবিধা এবং পরীক্ষায় আসার মতো MCQ সহজ বাংলায় শেখা।

---

## 1. RAID কী?

**RAID = Redundant Array of Independent Disks**

**Definition (English):** RAID is a data-storage technology that combines multiple physical disk drives into one logical unit to improve performance, reliability, data availability, or a combination of these.

**সহজ বাংলা ব্যাখ্যা:** একাধিক Hard Disk বা SSD-কে একসাথে ব্যবহার করে এমন একটি Storage System তৈরি করাকে RAID বলে। RAID-এর ধরন অনুযায়ী Data দ্রুত Read/Write করা যায়, Disk নষ্ট হলেও Data পাওয়া যেতে পারে, অথবা দুটো সুবিধাই পাওয়া যায়।

### RAID কেন ব্যবহার করা হয়?

1. **Performance:** একাধিক Disk-এ একসাথে কাজ ভাগ করে দিলে Data Read/Write দ্রুত হতে পারে।
2. **Redundancy:** অতিরিক্ত Data বা Parity Information রেখে Disk Failure-এর পর Data পুনরুদ্ধার করা যায়।
3. **Availability:** কিছু RAID Level-এ একটি বা একাধিক Disk নষ্ট হলেও System চালু রাখা সম্ভব।
4. **Capacity Management:** একাধিক Disk-কে একটি Logical Storage হিসেবে ব্যবহার করা যায়।

> **গুরুত্বপূর্ণ:** সব RAID Level Data Protection দেয় না। বিশেষ করে RAID 0-তে কোনো Redundancy নেই। RAID-কে Backup-এর বিকল্প ভাবা যাবে না।

---

## 2. RAID-এর গুরুত্বপূর্ণ Terms

| Term | সহজ ব্যাখ্যা |
|---|---|
| Disk / Drive | Data সংরক্ষণের Physical Device; যেমন HDD বা SSD |
| Array | RAID-এ একসাথে ব্যবহৃত Disk-গুলোর সমষ্টি |
| Striping | Data-কে ছোট ছোট Block-এ ভাগ করে একাধিক Disk-এ রাখা |
| Mirroring | একই Data-এর Copy একাধিক Disk-এ রাখা |
| Parity | Data পুনরুদ্ধারে সাহায্য করার জন্য সংরক্ষিত অতিরিক্ত গণনাভিত্তিক তথ্য |
| Redundancy | মূল Data ছাড়াও Recovery-তে সাহায্যকারী অতিরিক্ত তথ্য বা Copy |
| Fault Tolerance | নির্দিষ্ট সংখ্যক Disk নষ্ট হলেও Data/Service সচল রাখার ক্ষমতা |
| Hot Spare | Array-এর কোনো Disk নষ্ট হলে ব্যবহারের জন্য প্রস্তুত রাখা অতিরিক্ত Disk |
| Rebuild | নষ্ট বা বদলানো Disk-এর Data Redundant তথ্য থেকে আবার তৈরি করার প্রক্রিয়া |

### 2.1 Striping কী?

Striping-এ Data-কে Block-এ ভাগ করে একাধিক Disk-এ ছড়িয়ে রাখা হয়।

**উদাহরণ:**

```text
Data: A1  A2  A3  A4

Disk 1: [A1] [A3]
Disk 2: [A2] [A4]
```

দুটি Disk একসাথে কাজ করায় Read/Write Performance বাড়তে পারে। তবে শুধু Striping থাকলে Disk Failure থেকে Data Protection পাওয়া যায় না।

### 2.2 Mirroring কী?

Mirroring-এ একই Data একাধিক Disk-এ রাখা হয়।

```text
             Same Data
                 |
          +------+------+
          |             |
       Disk 1         Disk 2
       [A B C]         [A B C]
```

একটি Disk নষ্ট হলে অন্য Disk-এ থাকা Copy ব্যবহার করা যায়।

### 2.3 Parity কী?

Parity হলো Data থেকে গণনা করে তৈরি করা অতিরিক্ত তথ্য, যা Disk Failure-এর পর হারানো Data পুনর্গঠনে সাহায্য করে।

সহজ ধারণা:

```text
Data blocks + Parity information
              |
      Recovery possible
```

RAID 5-এ Distributed Single Parity এবং RAID 6-এ Distributed Double Parity ব্যবহৃত হয়। বাস্তবে Parity হিসাব আরও নির্দিষ্ট নিয়মে করা হয়।

---

## 3. RAID Levels

## 3.1 RAID 0 — Striping

**কাজ:** Data Block-কে ভাগ করে একাধিক Disk-এ ছড়িয়ে রাখা।

```text
             RAID 0 (2 Disks)

       Disk 1              Disk 2
     +--------+          +--------+
     |  A1    |          |  A2    |
     +--------+          +--------+
     |  A3    |          |  A4    |
     +--------+          +--------+
     |  A5    |          |  A6    |
     +--------+          +--------+

       Data blocks are striped across disks
```

- Minimum Disk: **2**
- Technique: **Striping**
- Fault Tolerance: **0 Disk**
- Redundancy: **নেই**
- Usable Capacity (সমান আকারের Disk হলে): সব Disk-এর Capacity-এর যোগফল
- Performance: সাধারণত Read/Write Performance ভালো

**সুবিধা:**
- একাধিক Disk একসাথে কাজ করায় Performance বাড়তে পারে।
- সব Disk-এর Capacity ব্যবহার করা যায়।

**অসুবিধা:**
- কোনো Redundancy নেই।
- একটি Disk নষ্ট হলেও পুরো Array-এর Data হারিয়ে যেতে পারে।

**মনে রাখবে:** RAID 0 = Speed, but No Protection.

---

## 3.2 RAID 1 — Mirroring

**কাজ:** একই Data দুই বা তার বেশি Disk-এ Copy করে রাখা।

```text
               RAID 1

          Same Data: A B C
                 |
          +------+------+
          |             |
       Disk 1         Disk 2
     +--------+     +--------+
     | A B C  |     | A B C  |
     +--------+     +--------+
       Mirror          Mirror
```

- Minimum Disk: **2**
- Technique: **Mirroring**
- Fault Tolerance: দুইটি সমান Disk-এর Mirror Pair-এ সাধারণত **1 Disk**
- Redundancy: আছে
- Usable Capacity (দুইটি সমান Disk হলে): মোট Capacity-এর প্রায় 50%

**উদাহরণ:** 2টি 1 TB Disk দিয়ে RAID 1 করলে Usable Capacity হবে প্রায় 1 TB। অন্য 1 TB Disk-এ একই Data-এর Mirror Copy থাকবে।

**সুবিধা:**
- একটি Disk নষ্ট হলেও অন্য Disk থেকে Data পাওয়া যায়।
- Recovery তুলনামূলক সহজ।

**অসুবিধা:**
- একই Data একাধিক Disk-এ রাখতে হয়, তাই Usable Capacity কমে যায়।
- এটি Backup-এর বিকল্প নয়।

**মনে রাখবে:** RAID 1 = Mirroring = Same Data Copy.

---

## 3.3 RAID 2 — Bit-Level Striping with Hamming Code

- Data Bit Level-এ একাধিক Disk-এ ভাগ করা হয়।
- Error Correction-এর জন্য Hamming Code ব্যবহার করা হয়।
- Minimum Disk সংখ্যা নির্দিষ্টভাবে Implementation-এর ওপর নির্ভর করে।
- আধুনিক সাধারণ Storage System-এ RAID 2 প্রায় ব্যবহার হয় না।

**মনে রাখবে:** RAID 2 = Bit-level Striping + Hamming Code.

---

## 3.4 RAID 3 — Byte-Level Striping with Dedicated Parity

- Data Byte Level-এ একাধিক Disk-এ ভাগ করা হয়।
- একটি Dedicated Disk-এ Parity রাখা হয়।
- একটি Disk Failure সহ্য করতে পারে।
- Dedicated Parity Disk-এর কারণে একসাথে অনেক ছোট I/O Operation-এ সীমাবদ্ধতা তৈরি হতে পারে।
- বর্তমানে খুব কম ব্যবহৃত হয়।

**মনে রাখবে:** RAID 3 = Byte-level Striping + Dedicated Parity.

---

## 3.5 RAID 4 — Block-Level Striping with Dedicated Parity

- Data Block Level-এ একাধিক Disk-এ ভাগ করা হয়।
- একটি Dedicated Disk-এ Parity রাখা হয়।
- একটি Disk Failure সহ্য করতে পারে।
- Dedicated Parity Disk Write Bottleneck তৈরি করতে পারে।
- বর্তমানে RAID 5-এর তুলনায় কম ব্যবহৃত।

**মনে রাখবে:** RAID 4 = Block-level Striping + Dedicated Parity.

---

## 3.6 RAID 5 — Striping with Distributed Parity

**কাজ:** Data Block একাধিক Disk-এ ভাগ করে রাখা হয় এবং Parity Information সব Disk-এ Distributed থাকে।

```text
                 RAID 5 (3 Disks)

       Disk 1        Disk 2        Disk 3
     +---------+   +---------+   +---------+
     |   A1    |   |   A2    |   | Parity  |
     +---------+   +---------+   +---------+
     |   A3    |   | Parity  |   |   A4    |
     +---------+   +---------+   +---------+
     | Parity  |   |   A5    |   |   A6    |
     +---------+   +---------+   +---------+

        Parity is distributed across the disks
```

- Minimum Disk: **3**
- Technique: **Block-level Striping + Distributed Single Parity**
- Fault Tolerance: **1 Disk**
- Usable Capacity: **(N − 1) × Smallest Disk Capacity**
- Read Performance: সাধারণত ভালো
- Write Performance: Parity Calculation-এর কারণে কিছু Overhead থাকে

**উদাহরণ:** 3টি 1 TB Disk দিয়ে RAID 5 করলে:

- Raw Capacity = 3 × 1 TB = 3 TB
- Usable Capacity = (3 − 1) × 1 TB = **2 TB**
- Parity-এর জন্য 1 TB সমপরিমাণ Capacity ব্যবহৃত হয়।

**সুবিধা:**
- একটি Disk নষ্ট হলেও Array থেকে Data পাওয়া যায়।
- RAID 1-এর তুলনায় Capacity Utilization ভালো।
- Read Performance সাধারণত ভালো।

**অসুবিধা:**
- একসাথে 2টি Disk নষ্ট হলে সাধারণ RAID 5 Array Data হারাতে পারে।
- Write Operation-এ Parity Calculation-এর Overhead থাকে।
- Rebuild চলাকালে Array বেশি ঝুঁকিতে থাকে।

**মনে রাখবে:** RAID 5 = Distributed Parity = 1 Disk Failure Tolerance.

---

## 3.7 RAID 6 — Striping with Double Distributed Parity

**কাজ:** RAID 5-এর মতো Data Striping করা হয়, তবে দুটি Independent Parity Information রাখা হয়।

```text
                  RAID 6 (4 Disks)

       Disk 1        Disk 2        Disk 3        Disk 4
     +---------+   +---------+   +---------+   +---------+
     |   A1    |   |   A2    |   | Parity P|   | Parity Q|
     +---------+   +---------+   +---------+   +---------+
     |   A3    |   | Parity P|   | Parity Q|   |   A4    |
     +---------+   +---------+   +---------+   +---------+
     | Parity P|   | Parity Q|   |   A5    |   |   A6    |
     +---------+   +---------+   +---------+   +---------+

        Two parity blocks are distributed across the disks
```

- Minimum Disk: **4**
- Technique: **Block-level Striping + Double Distributed Parity**
- Fault Tolerance: **2 Disks**
- Usable Capacity: **(N − 2) × Smallest Disk Capacity**
- RAID 5-এর তুলনায় বেশি Disk Failure Protection দেয়।
- Double Parity-এর কারণে Write Overhead বেশি হতে পারে।

**উদাহরণ:** 4টি 1 TB Disk দিয়ে RAID 6 করলে:

- Raw Capacity = 4 TB
- Usable Capacity = (4 − 2) × 1 TB = **2 TB**
- 2 TB সমপরিমাণ Capacity Parity-এর জন্য ব্যবহৃত হয়।

**মনে রাখবে:** RAID 6 = Double Parity = 2 Disk Failure Tolerance.

---

## 3.8 RAID 10 (RAID 1+0) — Mirroring + Striping

**কাজ:** প্রথমে Disk-গুলোকে Mirror Pair করা হয়, এরপর Pair-গুলোর মধ্যে Striping করা হয়।

```text
                    RAID 10

                 RAID 0 (Striping)
                  /             \
                 /               \
          Mirror Pair 1       Mirror Pair 2
           /       \           /       \
        Disk 1   Disk 2     Disk 3   Disk 4
        +----+   +----+     +----+   +----+
        | A1 |   | A1 |     | A2 |   | A2 |
        +----+   +----+     +----+   +----+
        | A3 |   | A3 |     | A4 |   | A4 |
        +----+   +----+     +----+   +----+
```

- Minimum Disk: **4**
- Technique: **Mirroring + Striping**
- Usable Capacity (সমান আকারের Disk হলে): মোট Capacity-এর প্রায় 50%
- Performance: ভালো
- Fault Tolerance: কোন Mirror Pair-এর কোন Disk নষ্ট হয়েছে তার ওপর নির্ভর করে।

**উদাহরণ:** 4টি 1 TB Disk দিয়ে RAID 10 করলে Usable Capacity প্রায় 2 TB।

**সুবিধা:**
- ভালো Read/Write Performance পাওয়া যায়।
- Mirror Pair থাকার কারণে Data Protection পাওয়া যায়।
- RAID 5/6-এর মতো Parity Calculation প্রয়োজন হয় না।

**অসুবিধা:**
- মোট Capacity-এর প্রায় অর্ধেক Mirror Copy-এর জন্য ব্যবহৃত হয়।
- RAID 5-এর তুলনায় একই সংখ্যক Disk-এ Usable Capacity কম হতে পারে।

**মনে রাখবে:** RAID 10 = RAID 1 + RAID 0 = Mirroring + Striping.

> RAID 10-এ একাধিক Disk নষ্ট হলেও Array টিকে থাকতে পারে, যদি প্রতিটি Mirror Pair থেকে সর্বোচ্চ একটি করে Disk নষ্ট হয়। একই Mirror Pair-এর উভয় Disk নষ্ট হলে Data হারানোর ঝুঁকি থাকে।

---

## 4. RAID Level Comparison Table

| RAID Level | Technique | Minimum Disks | Disk Failure Tolerance | Redundancy |
|---|---|---:|---:|---|
| RAID 0 | Striping | 2 | 0 | No |
| RAID 1 | Mirroring | 2 | সাধারণত 1 (2-disk mirror) | Yes |
| RAID 2 | Bit Striping + Hamming Code | Implementation-dependent | Error-correction design-dependent | Yes |
| RAID 3 | Byte Striping + Dedicated Parity | সাধারণত 3+ | 1 | Yes |
| RAID 4 | Block Striping + Dedicated Parity | সাধারণত 3+ | 1 | Yes |
| RAID 5 | Block Striping + Distributed Parity | 3 | 1 | Yes |
| RAID 6 | Block Striping + Double Distributed Parity | 4 | 2 | Yes |
| RAID 10 | Mirroring + Striping | 4 | Pair arrangement-dependent | Yes |

---

## 5. RAID Capacity Calculation

Capacity Calculation পরীক্ষায় খুব গুরুত্বপূর্ণ।

ধরি, প্রতিটি Disk-এর Capacity একই এবং প্রতিটি Disk-এর Capacity = **S**, মোট Disk = **N**।

| RAID | Usable Capacity Formula |
|---|---|
| RAID 0 | N × S |
| RAID 1 (2-disk mirror) | S |
| RAID 5 | (N − 1) × S |
| RAID 6 | (N − 2) × S |
| RAID 10 | (N ÷ 2) × S |

> **Note:** Disk-এর Capacity আলাদা হলে সাধারণত সবচেয়ে ছোট Disk-এর Capacity (S) ধরে হিসাব করা হয়। RAID Controller বা Software Implementation অনুযায়ী কিছু পার্থক্য হতে পারে।

### Example 1: RAID 5

প্রশ্ন: 4টি 2 TB Disk দিয়ে RAID 5 তৈরি করলে Usable Capacity কত?

**সমাধান:**

Formula:

`Usable Capacity = (N − 1) × S`

এখানে,

- N = 4
- S = 2 TB

`= (4 − 1) × 2`

`= 3 × 2`

`= 6 TB`

**উত্তর: 6 TB**

### Example 2: RAID 6

প্রশ্ন: 5টি 1 TB Disk দিয়ে RAID 6 তৈরি করলে Usable Capacity কত?

`= (N − 2) × S`

`= (5 − 2) × 1`

`= 3 TB`

**উত্তর: 3 TB**

### Example 3: RAID 10

প্রশ্ন: 6টি 2 TB Disk দিয়ে RAID 10 তৈরি করলে Usable Capacity কত?

`= (N ÷ 2) × S`

`= (6 ÷ 2) × 2`

`= 6 TB`

**উত্তর: 6 TB**

---

## 6. RAID 0 vs RAID 1 vs RAID 5 vs RAID 6 vs RAID 10

| বিষয় | RAID 0 | RAID 1 | RAID 5 | RAID 6 | RAID 10 |
|---|---|---|---|---|---|
| Main Idea | Speed | Copy | Single Parity | Double Parity | Speed + Mirror |
| Striping | Yes | No (basic mirror) | Yes | Yes | Yes |
| Mirroring | No | Yes | No | No | Yes |
| Parity | No | No | Single | Double | No |
| Minimum Disk | 2 | 2 | 3 | 4 | 4 |
| Failure Tolerance | 0 | 1 in 2-disk mirror | 1 | 2 | Pair-dependent |
| Capacity Efficiency | High | 50% | Good | Lower than RAID 5 | 50% |

---

## 7. গুরুত্বপূর্ণ সুবিধা ও সীমাবদ্ধতা

### RAID-এর সুবিধা

- Performance উন্নত করতে পারে।
- কিছু RAID Level Disk Failure-এর পরও Data Availability বজায় রাখে।
- একাধিক Disk-কে একটি Logical Storage হিসেবে ব্যবহার করা যায়।
- Server ও Enterprise Storage-এ Reliability বাড়াতে সাহায্য করে।

### RAID-এর সীমাবদ্ধতা

- RAID Setup ও Management জটিল হতে পারে।
- Redundancy থাকলে Usable Capacity কমে যায়।
- Disk Rebuild করতে সময় লাগে।
- RAID Controller বা একাধিক Disk একসাথে নষ্ট হলে Data Loss হতে পারে।
- RAID ভুলভাবে Configure করলে Data হারানোর ঝুঁকি থাকে।

### RAID vs Backup

| RAID | Backup |
|---|---|
| Disk Failure-এর সময় Availability বজায় রাখতে সাহায্য করে | হারানো বা নষ্ট Data পুনরুদ্ধারে সাহায্য করে |
| একই System/Array-এ থাকে | আলাদা Device বা Location-এ রাখা যায় |
| ভুল করে File Delete করলে RAID সাধারণত তা ফিরিয়ে দিতে পারে না | আগের Backup থেকে File ফিরিয়ে আনা যায় |
| Backup-এর বিকল্প নয় | Data Recovery-এর গুরুত্বপূর্ণ ব্যবস্থা |

**মনে রাখবে:** RAID protects against certain disk failures; Backup protects data against a wider range of loss scenarios.

---

## 8. Exam Quick Revision

- RAID-এর পূর্ণরূপ: **Redundant Array of Independent Disks**
- RAID 0: **Striping**
- RAID 1: **Mirroring**
- RAID 2: **Bit-level Striping + Hamming Code**
- RAID 3: **Byte-level Striping + Dedicated Parity**
- RAID 4: **Block-level Striping + Dedicated Parity**
- RAID 5: **Distributed Single Parity**
- RAID 6: **Distributed Double Parity**
- RAID 10: **Mirroring + Striping**
- RAID 0 কোনো Disk Failure সহ্য করতে পারে না।
- RAID 5 একটি Disk Failure সহ্য করতে পারে।
- RAID 6 দুটি Disk Failure সহ্য করতে পারে।
- RAID 5-এর Minimum Disk = **3**
- RAID 6-এর Minimum Disk = **4**
- RAID 10-এর Minimum Disk = **4**
- RAID 1-এ একই Data-এর Copy রাখা হয়।
- RAID 5-এ Parity Distributed থাকে।
- RAID 6-এ Double Parity থাকে।
- RAID Backup-এর বিকল্প নয়।

### মনে রাখার সহজ কৌশল

| Level | মনে রাখার শব্দ |
|---|---|
| RAID 0 | Striping / Speed |
| RAID 1 | Mirroring / Copy |
| RAID 5 | Single Parity / 1 Failure |
| RAID 6 | Double Parity / 2 Failures |
| RAID 10 | Mirror + Striping |

---

# 9. MCQ Practice (15 Questions)

**প্রথমে নিজে উত্তর দেওয়ার চেষ্টা করো।** সব প্রশ্নের উত্তর ও ব্যাখ্যা শেষে দেওয়া হয়েছে।

### Questions

**1. What is the full form of RAID?**

- A. Random Array of Independent Data
- B. Redundant Array of Independent Disks
- C. Reliable Access of Internal Drives
- D. Readable Array of Integrated Devices

**2. Which RAID level uses Striping without Parity or Mirroring?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**3. Which RAID level uses Mirroring?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**4. Which RAID level can tolerate the failure of two disks?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**5. What is the minimum number of disks required for RAID 5?**

- A. 2
- B. 3
- C. 4
- D. 5

**6. What is the minimum number of disks required for RAID 6?**

- A. 2
- B. 3
- C. 4
- D. 5

**7. Which RAID level combines Mirroring and Striping?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 10

**8. Which RAID level has no fault tolerance?**

- A. RAID 0
- B. RAID 1
- C. RAID 5
- D. RAID 6

**9. In RAID 5, parity information is —**

- A. Stored on only one dedicated disk
- B. Distributed across the disks
- C. Not stored
- D. Stored only in RAM

**10. Which RAID level uses Double Distributed Parity?**

- A. RAID 1
- B. RAID 3
- C. RAID 5
- D. RAID 6

**11. Four 1 TB disks are configured in RAID 5. What is the usable capacity?**

- A. 1 TB
- B. 2 TB
- C. 3 TB
- D. 4 TB

**12. Five 2 TB disks are configured in RAID 6. What is the usable capacity?**

- A. 4 TB
- B. 5 TB
- C. 6 TB
- D. 10 TB

**13. Four 2 TB disks are configured in RAID 10. What is the usable capacity?**

- A. 2 TB
- B. 4 TB
- C. 6 TB
- D. 8 TB

**14. Which RAID level uses Hamming Code for error correction?**

- A. RAID 0
- B. RAID 1
- C. RAID 2
- D. RAID 5

**15. Which statement about RAID is correct?**

- A. RAID always replaces the need for Backup.
- B. Every RAID level can tolerate at least one disk failure.
- C. RAID 0 provides data redundancy.
- D. RAID can improve performance or availability depending on the RAID level.

---

## 10. MCQ Answer Key with Explanation

| Q. | Correct Answer | Explanation |
|---:|---|---|
| 1 | **B** | RAID = Redundant Array of Independent Disks. |
| 2 | **A — RAID 0** | RAID 0 Striping ব্যবহার করে, কিন্তু Parity বা Mirroring নেই। |
| 3 | **B — RAID 1** | RAID 1-এ একই Data একাধিক Disk-এ রাখা হয়। |
| 4 | **D — RAID 6** | RAID 6 Double Parity-এর কারণে 2টি Disk Failure সহ্য করতে পারে। |
| 5 | **B — 3** | RAID 5-এর Minimum 3টি Disk প্রয়োজন। |
| 6 | **C — 4** | RAID 6-এর Minimum 4টি Disk প্রয়োজন। |
| 7 | **D — RAID 10** | RAID 10 হলো Mirroring ও Striping-এর সমন্বয়। |
| 8 | **A — RAID 0** | RAID 0-তে কোনো Redundancy নেই। |
| 9 | **B** | RAID 5-এ Parity Information সব Disk-এ Distributed থাকে। |
| 10 | **D — RAID 6** | RAID 6 Double Distributed Parity ব্যবহার করে। |
| 11 | **C — 3 TB** | (4 − 1) × 1 TB = 3 TB। |
| 12 | **C — 6 TB** | (5 − 2) × 2 TB = 6 TB। |
| 13 | **B — 4 TB** | (4 ÷ 2) × 2 TB = 4 TB। |
| 14 | **C — RAID 2** | RAID 2 Bit-level Striping-এর সঙ্গে Hamming Code ব্যবহার করে। |
| 15 | **D** | RAID Level অনুযায়ী Performance বা Availability উন্নত হতে পারে; RAID Backup-এর বিকল্প নয়। |

---

## 11. শেষ মুহূর্তের Revision Test

| প্রশ্ন | উত্তর |
|---|---|
| Striping কোন RAID? | RAID 0 |
| Mirroring কোন RAID? | RAID 1 |
| Single Distributed Parity কোন RAID? | RAID 5 |
| Double Distributed Parity কোন RAID? | RAID 6 |
| Mirror + Striping কোন RAID? | RAID 10 |
| 1 Disk Failure সহ্য করে কোনটি? | RAID 5 |
| 2 Disk Failure সহ্য করে কোনটি? | RAID 6 |
| Hamming Code কোন RAID? | RAID 2 |
| RAID 5 Minimum Disk? | 3 |
| RAID 6 Minimum Disk? | 4 |
| RAID 10 Minimum Disk? | 4 |
| RAID কি Backup-এর বিকল্প? | না |

**Study Tip:** প্রথমে RAID 0, 1, 5, 6 ও 10 ভালোভাবে বুঝে নাও। এরপর RAID 2, 3 ও 4-এর বিশেষ বৈশিষ্ট্যগুলো মনে রাখো। Capacity Formula দিয়ে অন্তত ৩টি অঙ্ক অনুশীলন করো।
