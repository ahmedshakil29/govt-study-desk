# ch04-DBMS - Part 2

## 📘 Database Management Systems (DBMS) — Exam Notes (Part 2)

> **লক্ষ্য পরীক্ষা:** Bangladesh Bank Assistant Director (ICT), BCS ও সরকারি IT Recruitment (MCQ)
> **এই ফাইলে আছে:** Section 7–12 (Normalization → Distributed DB/NoSQL/Data Warehouse) + **২০টি MCQ**
> **Part 1-এ ছিল:** Section 1–6 (DBMS Basics → SQL)
> **Negative marking:** প্রতিটি ভুলে **−0.25**, তাই ⚠️ চিহ্নিত অংশে বিশেষ সতর্ক থাকো।

**চিহ্ন-ব্যাখ্যা:** ⚠️ = মতভেদ/ব্যতিক্রম/নিশ্চিত নই | 🪤 = Exam Trap | 🧠 = Memory Trick

---

## 📑 সূচিপত্র (Part 2)

7. [Functional Dependency ও Normalization](#section-7-functional-dependency--normalization)
8. [Transactions, ACID, Schedules, Serializability](#section-8-transactions-acid-schedules--serializability)
9. [Concurrency Control ও Deadlock](#section-9-concurrency-control--deadlock)
10. [Indexing ও Hashing](#section-10-indexing--hashing)
11. [Backup ও Recovery](#section-11-backup--recovery)
12. [Distributed DB, NoSQL, Data Warehouse](#section-12-distributed-db-nosql--data-warehouse)
13. [Important MCQs (২০টি)](#important-mcqs)
14. [Final Quick Revision Sheet](#final-quick-revision-sheet)

---

# Section 7: Functional Dependency & Normalization

## 7.1 Introduction

**Normalization** হলো relation-কে এমনভাবে ভেঙে সাজানো, যাতে **redundancy ও anomaly কমে** এবং data integrity বজায় থাকে। এর ভিত্তি **Functional Dependency (FD)**।

## 7.2 Important Definitions

| Term                              | সংজ্ঞা                                                                      |
| --------------------------------- | --------------------------------------------------------------------------- |
| **Functional Dependency (X → Y)** | দুটি tuple-এর X-এর মান সমান হলে Y-এর মানও সমান হতে হবে (X **determines** Y) |
| **Trivial FD**                    | X → Y যেখানে **Y ⊆ X** (যেমন AB → A)                                        |
| **Non-trivial FD**                | Y ⊄ X                                                                       |
| **Completely non-trivial**        | X ∩ Y = ∅                                                                   |
| **Prime Attribute**               | **যেকোনো Candidate Key-র** অংশ attribute                                    |
| **Non-prime Attribute**           | কোনো Candidate Key-র অংশ নয়                                                |
| **Partial Dependency**            | Non-prime attribute, Candidate Key-র **প্রকৃত উপসেটের** ওপর নির্ভরশীল       |
| **Transitive Dependency**         | X → Y এবং Y → Z থেকে X → Z (Y কোনো key নয়, Z non-prime)                    |
| **Anomalies**                     | Insertion, Deletion, Update anomaly                                         |

## 7.3 Armstrong's Axioms

| Axiom            | নিয়ম                     |
| ---------------- | ------------------------- |
| **Reflexivity**  | Y ⊆ X হলে X → Y           |
| **Augmentation** | X → Y হলে XZ → YZ         |
| **Transitivity** | X → Y এবং Y → Z হলে X → Z |

**Derived (Secondary) Rules:**

| Rule                             | নিয়ম                     |
| -------------------------------- | ------------------------- |
| **Union**                        | X → Y ও X → Z হলে X → YZ  |
| **Decomposition (Projectivity)** | X → YZ হলে X → Y ও X → Z  |
| **Pseudotransitivity**           | X → Y ও WY → Z হলে WX → Z |
| **Composition**                  | X → Y ও Z → W হলে XZ → YW |

- Armstrong's axioms **Sound** (শুধু বৈধ FD দেয়) এবং **Complete** (সব বৈধ FD তৈরি করা যায়)।
  🪤 **Trap:** `X → Y` ও `X → Z` থেকে `X → YZ` (Union) বৈধ। কিন্তু **`XY → Z` থেকে `X → Z` বৈধ নয়**।

## 7.4 Attribute Closure (X⁺)

**Algorithm:** result = X; যতক্ষণ নতুন attribute যোগ হয়, ততক্ষণ প্রতিটি FD (A → B)-তে A ⊆ result হলে B যোগ করো।

### উদাহরণ

R(A, B, C, D, E); F = { A → B, BC → D, B → C, D → E }

- A⁺: A → {A}; A→B → {A,B}; B→C → {A,B,C}; BC→D → {A,B,C,D}; D→E → {A,B,C,D,E}
- **A⁺ = {A,B,C,D,E} = সব attribute** ⇒ **A একটি Candidate Key**
- B⁺ = {B,C,D,E} (A নেই) ⇒ B Key নয়

### Candidate Key নির্ণয়ের দ্রুত নিয়ম

1. যে attribute **কোনো FD-র ডান পাশে নেই**, সেটি **সব Candidate Key-তে থাকবেই** (এখানে A)
2. যে attribute **শুধু ডান পাশে** আছে, সেটি **কোনো Candidate Key-তে নেই**
3. (১)-এর attribute-গুলোর closure সব attribute দিলে সেটিই একমাত্র Candidate Key; নইলে অন্য attribute যোগ করে চেষ্টা করো

## 7.5 Equivalence ও Canonical Cover

- দুটি FD সেট **F ও G equivalent** যদি **F⁺ = G⁺** (F ⊆ G⁺ এবং G ⊆ F⁺)
- **Canonical (Minimal) Cover** তৈরির ধাপ:
  1. সব FD-র **ডান পাশ একটি attribute**-এ ভাঙো
  2. বাম পাশ থেকে **extraneous attribute** বাদ দাও
  3. **Redundant FD** বাদ দাও

## 7.6 Normal Forms

### 1NF — First Normal Form

- সব attribute-এর মান **atomic**; **multivalued/composite/repeating group** নেই
- Relational model-এর সংজ্ঞাই 1NF ধরে নেয়

### 2NF — Second Normal Form

- **1NF + কোনো Partial Dependency নেই**
- অর্থাৎ প্রতিটি non-prime attribute **পুরো Candidate Key**-র ওপর নির্ভরশীল
- **উদাহরণ:** `Enroll(StudentID, CourseID, StudentName, Grade)`, Key = (StudentID, CourseID)
  `StudentID → StudentName` **partial dependency** ⇒ 2NF নয়
  **সমাধান:** `Student(StudentID, StudentName)` ও `Enroll(StudentID, CourseID, Grade)`

### 3NF — Third Normal Form

- **2NF + কোনো Transitive Dependency নেই**
- **আনুষ্ঠানিক শর্ত:** প্রতিটি non-trivial FD `X → A`-তে হয় **X একটি Super Key**, নয়তো **A একটি Prime Attribute**
- **উদাহরণ:** `Emp(EmpID, DeptID, DeptName)`; `EmpID → DeptID → DeptName` (transitive)
  **সমাধান:** `Emp(EmpID, DeptID)` ও `Dept(DeptID, DeptName)`

### BCNF — Boyce-Codd Normal Form

- প্রতিটি non-trivial FD `X → Y`-তে **X অবশ্যই Super Key**
- BCNF হলো 3NF-এর **কঠোরতর** রূপ (prime attribute-এর ছাড় **নেই**)

### 4NF — Fourth Normal Form

- **BCNF + কোনো non-trivial Multivalued Dependency (MVD) নেই**, যেখানে MVD-র বাম পাশ Super Key নয়
- **MVD (X →→ Y):** একটি X-এর জন্য Y-এর একাধিক মান, যা অন্য attribute-এর মানের ওপর নির্ভর করে না
- **উদাহরণ:** `Person(Name, Phone, Hobby)`; `Name →→ Phone`, `Name →→ Hobby` ⇒ 4NF নয়
  **সমাধান:** `PersonPhone(Name, Phone)` ও `PersonHobby(Name, Hobby)`

### (সচেতনতার জন্য) 5NF

- **Join Dependency**-ভিত্তিক; **PJNF (Project-Join Normal Form)** নামেও পরিচিত। 4NF-এর পরের ধাপ।

## 7.7 Normal Form তুলনা

| NF       | শর্ত                                        | যা দূর করে                      |
| -------- | ------------------------------------------- | ------------------------------- |
| **1NF**  | Atomic value                                | Multivalued/composite attribute |
| **2NF**  | 1NF + no partial dependency                 | Partial dependency              |
| **3NF**  | 2NF + no transitive dependency (বা A prime) | Transitive dependency           |
| **BCNF** | প্রতিটি determinant = Super Key             | বাকি FD-জনিত redundancy         |
| **4NF**  | BCNF + MVD শুধু Super Key দ্বারা            | Multivalued dependency          |

```
1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF
(উচ্চতর NF মানেই নিচের সব NF পূরণ)
```

## 7.8 Lossless Join ও Dependency Preservation

| ধারণা                           | বিবরণ                                                                           |
| ------------------------------- | ------------------------------------------------------------------------------- |
| **Lossless-join decomposition** | R → R1, R2: ভাঙার পর **natural join করলে মূল R ফিরে আসে** (spurious tuple নেই)  |
| **শর্ত (দুই ভাগে)**             | **R1 ∩ R2 → R1** অথবা **R1 ∩ R2 → R2** (common attribute অন্তত একটির Super Key) |
| **Dependency Preserving**       | মূল FD-গুলো ভাঙা relation-গুলোর মধ্যে থেকেই যাচাই করা যায়                      |

🪤 **Traps:**

- **3NF:** সবসময় **lossless + dependency-preserving** decomposition সম্ভব
- **BCNF:** সবসময় **lossless** সম্ভব, কিন্তু **dependency-preserving নাও হতে পারে**
- **দুই attribute-এর যেকোনো relation** সবসময় **BCNF-এ** থাকে
- সব attribute **prime** হলে relation অন্তত **3NF-এ**
- Candidate Key একটি **single attribute** হলে partial dependency অসম্ভব ⇒ relation **অন্তত 2NF-এ**

### Highest Normal Form নির্ণয় — ধাপে ধাপে উদাহরণ

R(A, B, C); F = { AB → C, C → B }

1. Candidate Key: AB⁺ = {A,B,C} ✅; AC⁺: AC, C→B ⇒ ABC ✅ ⇒ **Keys = AB, AC**
2. Prime = {A, B, C}; Non-prime = কোনোটিই নেই
3. 2NF ✅ (non-prime নেই), 3NF ✅ (সব attribute prime)
4. BCNF: `C → B`-তে C **Super Key নয়** ❌
   ⇒ **Highest = 3NF (BCNF নয়)**

## 7.9 Normalization-এর সুবিধা ও Denormalization

- সুবিধা: redundancy কম, anomaly কম, integrity বেশি
- অসুবিধা: বেশি table ⇒ বেশি **join** ⇒ query ধীর হতে পারে
- **Denormalization:** read-performance-এর জন্য ইচ্ছাকৃত redundancy (যেমন **data warehouse**)

## 7.10 Common Confusions & Exam Traps (Section 7)

- **Partial dependency শুধু composite key-তে** সম্ভব; **Transitive dependency** non-prime → non-prime
- **3NF vs BCNF পার্থক্য** তখনই দেখা যায় যখন **prime attribute অন্য attribute-কে determine** করে
- **1NF ভাঙে** multivalued/composite attribute; **2NF ভাঙে** partial dependency; **3NF ভাঙে** transitive dependency
- **MVD ≠ FD**: MVD-তে "একাধিক মান" নির্ধারণ হয়

## 7.11 Quick Revision (Section 7)

🧠 **"The key, the whole key, and nothing but the key"** — 2NF = পুরো key, 3NF = শুধু key
🧠 **1NF Atomic → 2NF Partial → 3NF Transitive → BCNF Superkey → 4NF MVD**

- Closure দিয়ে Key নির্ণয়: ডান পাশে না থাকা attribute অবশ্যই Key-তে
- BCNF: dependency preserve নাও করতে পারে; 3NF: সবসময় করে

---

# Section 8: Transactions, ACID, Schedules & Serializability

## 8.1 Introduction

**Transaction:** database-এ কার্যকর হওয়া একটি **logical কাজের একক**, যা এক বা একাধিক read/write operation নিয়ে গঠিত এবং database-কে এক consistent অবস্থা থেকে আরেক consistent অবস্থায় নেয়।
উদাহরণ: A থেকে B-কে 500 টাকা Transfer = `read(A); A=A−500; write(A); read(B); B=B+500; write(B)`

## 8.2 ACID Properties

| Property        | অর্থ                                                       | দায়িত্বে থাকে                                           |
| --------------- | ---------------------------------------------------------- | -------------------------------------------------------- |
| **A**tomicity   | সবটা হবে, নয়তো কিছুই না ("all or nothing")                | **Recovery Manager (Transaction management)**            |
| **C**onsistency | Transaction-এর আগে ও পরে database **consistent** থাকবে     | **Application programmer + DBMS (integrity constraint)** |
| **I**solation   | একসাথে চলা transaction একে অপরের মধ্যবর্তী অবস্থা দেখবে না | **Concurrency Control Manager**                          |
| **D**urability  | **Commit-এর পর** ফলাফল স্থায়ী, crash হলেও হারাবে না       | **Recovery Manager**                                     |

🪤 **Trap:** টাকা Transfer-এ A ও B-র মোট টাকা অপরিবর্তিত থাকা = **Consistency**। Failure-এর পর অর্ধেক কাজ ফেরত নেওয়া = **Atomicity**।
⚠️ **Consistency-র দায়িত্ব:** বইভেদে "programmer/application" অথবা "DBMS" বলা হয়; MCQ-তে সাধারণত **application programmer** উত্তর ধরা হয়।
🧠 **ACID:** Atomicity→Recovery, Isolation→Concurrency, Durability→Recovery।

## 8.3 Transaction States

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PartiallyCommitted: শেষ statement সম্পন্ন
    PartiallyCommitted --> Committed: সফলভাবে disk-এ লেখা
    Active --> Failed: ত্রুটি
    PartiallyCommitted --> Failed: ত্রুটি
    Failed --> Aborted: Rollback
    Committed --> [*]
    Aborted --> [*]
```

| State                   | বিবরণ                                                     |
| ----------------------- | --------------------------------------------------------- |
| **Active**              | Execution চলছে                                            |
| **Partially Committed** | শেষ statement চলার পর; এখনও disk-এ নিশ্চিত নয়            |
| **Committed**           | সফল সমাপ্তি, ফল স্থায়ী                                   |
| **Failed**              | স্বাভাবিক execution আর সম্ভব নয়                          |
| **Aborted**             | Rollback হয়ে পূর্বাবস্থায়; এরপর **restart** বা **kill** |

## 8.4 Schedule

- **Schedule:** একাধিক transaction-এর operation-গুলোর **ক্রম** (প্রতিটি transaction-এর ভেতরের ক্রম অক্ষুণ্ণ)
- **Serial Schedule:** একটি transaction **সম্পূর্ণ শেষ** হওয়ার পর পরেরটি শুরু (interleaving নেই)
- **Non-serial (Concurrent) Schedule:** operation পর্যায়ক্রমে মিশে থাকে

**গণনা:**

- n টি transaction-এর **serial schedule = n!**
- Transaction T1 (n1 operation) ও T2 (n2 operation)-এর **মোট সম্ভাব্য schedule** = (n1 + n2)! / (n1! × n2!)

## 8.5 Serializability

**Serializable Schedule:** যে non-serial schedule-এর ফল **কোনো একটি serial schedule-এর সমান**।

### Conflict Serializability

**Conflicting operations:** **ভিন্ন transaction**-এর দুটি operation, **একই data item**-এ, এবং **অন্তত একটি write**:
`R–W`, `W–R`, `W–W` (শুধু **R–R conflict নয়**)

**Precedence (Serialization) Graph পরীক্ষা:**

1. প্রতিটি transaction = একটি node
2. Ti-র operation, Tj-র conflicting operation-এর **আগে** হলে edge **Ti → Tj**
3. **Cycle নেই ⇒ Conflict Serializable** (topological order = সমতুল্য serial order)
4. **Cycle আছে ⇒ Conflict Serializable নয়**

**উদাহরণ:** S: `r1(X); r2(X); w1(X); w2(X)`

- r2(X) → w1(X): **T2 → T1**
- r1(X) → w2(X): **T1 → T2**
- Cycle (T1 ⇄ T2) ⇒ **Conflict Serializable নয়** (Lost update পরিস্থিতি)

### View Serializability

দুটি schedule **view equivalent** যদি: (১) **Initial read** একই, (২) **Updated read (Wi → Rj)** একই, (৩) **Final write** একই।

- **Conflict serializable ⊂ View serializable**: প্রতিটি conflict serializable schedule view serializable, **উল্টোটি সত্য নয়**
- View serializable কিন্তু conflict serializable নয়— এমন schedule-এ সাধারণত **Blind write** (read ছাড়া write) থাকে
- View serializability পরীক্ষা **NP-complete**

## 8.6 Recoverability

| ধরন                   | শর্ত                                                                 |
| --------------------- | -------------------------------------------------------------------- |
| **Recoverable**       | Tj যদি Ti-র লেখা data পড়ে, তবে **Ti আগে commit** করবে, তারপর Tj     |
| **Cascadeless (ACA)** | Transaction **শুধু committed data** পড়ে ⇒ cascading rollback হয় না |
| **Strict**            | Uncommitted data **পড়া ও লেখা—দুটোই** নিষিদ্ধ                       |

```
Strict ⊂ Cascadeless ⊂ Recoverable ⊂ All schedules
```

🪤 **Trap:** Serializable হলেই recoverable হবে— এমন নয়। **Serializability ও Recoverability আলাদা ধারণা**।

## 8.7 Quick Revision (Section 8)

- **R–R conflict নয়**; **W–W, R–W, W–R conflict**
- **Cycle ⇒ non-serializable**
- n টি transaction ⇒ **n! serial schedule**
- **Strict ⊂ ACA ⊂ Recoverable**
- Conflict-serializable ⇒ View-serializable (উল্টো নয়)

---

# Section 9: Concurrency Control & Deadlock

## 9.1 Concurrency সমস্যা

| সমস্যা                                  | বিবরণ                                       | Conflict ধরন       |
| --------------------------------------- | ------------------------------------------- | ------------------ |
| **Dirty Read** (Uncommitted dependency) | Commit হয়নি এমন data পড়া                  | **W–R**            |
| **Unrepeatable Read**                   | একই transaction-এ দুবার পড়ে ভিন্ন মান      | **R–W**            |
| **Lost Update**                         | এক transaction-এর update অন্যটি মুছে ফেলে   | **W–W**            |
| **Phantom Read**                        | একই query দুবার চালালে নতুন row দেখা/হারানো | Insert/Delete-জনিত |

### SQL Isolation Levels

| Level                | Dirty Read | Non-repeatable Read | Phantom |
| -------------------- | ---------- | ------------------- | ------- |
| **Read Uncommitted** | সম্ভব      | সম্ভব               | সম্ভব   |
| **Read Committed**   | ❌         | সম্ভব               | সম্ভব   |
| **Repeatable Read**  | ❌         | ❌                  | সম্ভব   |
| **Serializable**     | ❌         | ❌                  | ❌      |

⚠️ কিছু DBMS (যেমন MySQL InnoDB)-এর Repeatable Read-এ phantom অনেকাংশে প্রতিরোধ হয়; উপরের সারণি **SQL standard** অনুযায়ী।

## 9.2 Locking

| Lock                           | নাম                                  | ব্যবহার     |
| ------------------------------ | ------------------------------------ | ----------- |
| **Shared (S) / Read lock**     | একাধিক transaction একসাথে পড়তে পারে | `lock-S(X)` |
| **Exclusive (X) / Write lock** | একবারে একটি transaction              | `lock-X(X)` |

**Compatibility Matrix:**

| বর্তমান ↓ / অনুরোধ → | S   | X   |
| -------------------- | --- | --- |
| **S**                | ✅  | ❌  |
| **X**                | ❌  | ❌  |

শুধু **S–S** compatible।
**Lock conversion:** Upgrade (S → X) ও Downgrade (X → S)

## 9.3 Two-Phase Locking (2PL)

```
Locks সংখ্যা
   ▲        Lock Point
   │          ╱╲
   │        ╱    ╲
   │      ╱        ╲
   │    ╱            ╲
   └──╱────────────────╲────► সময়
     Growing Phase   Shrinking Phase
```

- **Growing phase:** শুধু lock **নেওয়া**, ছাড়া নয়
- **Shrinking phase:** শুধু lock **ছাড়া**, নেওয়া নয়
- প্রথম unlock-এর পরে আর কোনো lock নেওয়া যাবে না
- **2PL ⇒ Conflict Serializability নিশ্চিত**
- 🪤 **2PL-এ Deadlock হতে পারে** এবং **Cascading rollback হতে পারে**

| 2PL ধরন                       | বৈশিষ্ট্য                                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Basic 2PL**                 | উপরের নিয়ম                                                                                             |
| **Strict 2PL**                | **সব Exclusive lock commit/abort পর্যন্ত ধরে রাখে** ⇒ **Strict (cascadeless) schedule**; deadlock সম্ভব |
| **Rigorous 2PL**              | **সব lock (S ও X)** commit/abort পর্যন্ত ধরে রাখে ⇒ commit order-এ serializable                         |
| **Conservative (Static) 2PL** | শুরুতেই **সব lock একসাথে** নেয় ⇒ **Deadlock-free**, কিন্তু বাস্তবে কঠিন                                |

🧠 **Strict = X lock ধরে রাখে; Rigorous = সব lock ধরে রাখে; Conservative = শুরুতেই সব নেয়।**

## 9.4 Timestamp Ordering

- প্রতিটি transaction Ti পায় **Timestamp TS(Ti)** (ছোট TS = বয়সে বড়/পুরনো)
- প্রতিটি data item X-এর **R_TS(X)** (সর্বশেষ read-কারীর TS) ও **W_TS(X)** (সর্বশেষ write-কারীর TS)

**Basic Timestamp Ordering Rules:**

| অপারেশন         | শর্ত             | ফল                                                       |
| --------------- | ---------------- | -------------------------------------------------------- |
| **Ti read(X)**  | TS(Ti) < W_TS(X) | **Rollback Ti**                                          |
|                 | অন্যথায়         | Execute; R_TS(X) = max(R_TS(X), TS(Ti))                  |
| **Ti write(X)** | TS(Ti) < R_TS(X) | **Rollback Ti**                                          |
|                 | TS(Ti) < W_TS(X) | **Rollback Ti** (Thomas Write Rule-এ: write **উপেক্ষা**) |
|                 | অন্যথায়         | Execute; W_TS(X) = TS(Ti)                                |

- **Conflict serializable নিশ্চিত**, **Deadlock-free** (কোনো waiting নেই)
- সমস্যা: **Starvation**, **cascading rollback** (basic TO recoverable নাও হতে পারে)
- **Thomas Write Rule:** অপ্রচলিত (obsolete) write উপেক্ষা করে; এতে **view serializable** (কিন্তু conflict serializable নয় এমন) schedule-ও অনুমোদিত হয়

### অন্যান্য কৌশল (সংক্ষেপে)

- **Optimistic (Validation-based):** Read → Validation → Write (conflict কম হলে কার্যকর)
- **MVCC (Multi-Version Concurrency Control):** একাধিক সংস্করণ রেখে read-কে write আটকাতে না দেওয়া (PostgreSQL ইত্যাদি)

## 9.5 Deadlock

**Deadlock:** দুই বা ততোধিক transaction পরস্পরের ধরে রাখা lock-এর জন্য **চিরকাল অপেক্ষা** করে।

**চারটি প্রয়োজনীয় শর্ত (Coffman):**

1. **Mutual Exclusion** 2. **Hold and Wait** 3. **No Preemption** 4. **Circular Wait**

**Wait-for Graph:** Ti → Tj মানে Ti, Tj-র lock-এর জন্য অপেক্ষারত। **Cycle ⇒ Deadlock**।

```
T1 ──waits for──► T2
 ▲                 │
 └──waits for──────┘    ⇒ Deadlock
```

### Deadlock Prevention (Timestamp-based)

| Scheme         | ধরন            | পুরনো (older, ছোট TS) Ti, নতুন (younger) Tj-র lock চাইলে | নতুন Ti, পুরনো Tj-র lock চাইলে |
| -------------- | -------------- | -------------------------------------------------------- | ------------------------------ |
| **Wait-Die**   | Non-preemptive | **Ti অপেক্ষা করে (Wait)**                                | **Ti মরে (Die/Rollback)**      |
| **Wound-Wait** | Preemptive     | **Ti, Tj-কে আঘাত করে (Wound) — Tj rollback**             | **Ti অপেক্ষা করে (Wait)**      |

- Rollback হওয়া transaction **আগের Timestamp-সহ** restart হয় (starvation এড়াতে)
- 🧠 **Wait-Die: "পুরনো অপেক্ষা করে, নতুন মরে"**
- 🧠 **Wound-Wait: "পুরনো আঘাত করে, নতুন অপেক্ষা করে"**

### Detection ও Recovery

- **Wait-for graph** পর্যায়ক্রমে পরীক্ষা, cycle পেলে একটি **Victim** নির্বাচন
- Victim নির্বাচনে বিবেচ্য: **rollback খরচ কম**, কত lock ধরা আছে, বারবার victim হওয়া (starvation)
- **Timeout-based** পদ্ধতিও প্রচলিত

| Deadlock                     | Starvation                                       |
| ---------------------------- | ------------------------------------------------ |
| পরস্পর অপেক্ষা, কেউ এগোয় না | একটি transaction বারবার বঞ্চিত হয়, অন্যরা এগোয় |

## 9.6 Common Confusions & Exam Traps (Section 9)

- 🪤 **2PL deadlock-free নয়**; **Conservative 2PL deadlock-free**
- 🪤 **Timestamp ordering deadlock-free**, কিন্তু starvation সম্ভব
- 🪤 **Strict 2PL cascadeless**, তবে deadlock হতে পারে
- 🪤 Wait-Die ও Wound-Wait **দুটোই deadlock প্রতিরোধ** করে; **detection নয়**
- **Shared lock-এ শুধু read**, **Exclusive lock-এ read ও write**

## 9.7 Quick Revision (Section 9)

- **2PL = growing + shrinking**, serializability নিশ্চিত
- **Wait-for graph-এ cycle = deadlock**
- **Wait-Die:** old waits | **Wound-Wait:** old wounds
- **TO:** TS(T) < W_TS বা R_TS (লেখার সময়) ⇒ rollback

---

# Section 10: Indexing & Hashing

## 10.1 Introduction

**Index** হলো একটি অতিরিক্ত data structure, যা search-key-র ভিত্তিতে record দ্রুত খুঁজে পেতে সাহায্য করে (বইয়ের সূচিপত্রের মতো)।

## 10.2 Index-এর ধরন (Ordered Indexing)

| Index                | কোন field-এ                                        | বৈশিষ্ট্য                                                       |
| -------------------- | -------------------------------------------------- | --------------------------------------------------------------- |
| **Primary Index**    | File-টি যে **key field**-এ **sorted**, সেই field-এ | **Sparse** (প্রতি block-এ একটি entry); প্রতি file-এ **একটি**    |
| **Clustering Index** | File-টি যে **non-key field**-এ sorted              | প্রতিটি **distinct value-র জন্য একটি entry**; প্রতি file-এ একটি |
| **Secondary Index**  | **Non-ordering** field-এ (key বা non-key)          | **Dense** (প্রতি record-এর জন্য entry); **একাধিক** থাকতে পারে   |

| Dense Index                          | Sparse Index                                        |
| ------------------------------------ | --------------------------------------------------- |
| **প্রতিটি search-key**-এর জন্য entry | শুধু **কিছু** key-র জন্য (সাধারণত block-প্রতি একটি) |
| দ্রুত search, বেশি জায়গা            | কম জায়গা, সামান্য ধীর                              |
| Secondary index-এ প্রয়োজন           | Primary index-এ সাধারণ                              |

🪤 **Traps:**

- একটি file **একাধিক ordering-এ sorted হতে পারে না**, তাই **Primary/Clustering index সর্বোচ্চ একটি**
- **Secondary index সবসময় dense**
- Multilevel Index: index-এর ওপর index (ISAM-এর ভিত্তি)

### Block Access হিসাব (ধাপে ধাপে উদাহরণ)

r = 30,000 record; Record size R = 100 byte; Block size B = 1024 byte

1. Blocking factor bfr = ⌊1024/100⌋ = **10**
2. File block সংখ্যা b = ⌈30000/10⌉ = **3000**
3. **Binary search** (index ছাড়া) = ⌈log₂ 3000⌉ = **12** block access (log₂3000 ≈ 11.55)
4. Primary index: entry = key 9 byte + pointer 6 byte = 15 byte ⇒ bfr_index = ⌊1024/15⌋ = **68**
5. Index block সংখ্যা = ⌈3000/68⌉ = **45** (3000/68 ≈ 44.1)
6. Index-এ binary search = ⌈log₂ 45⌉ = 6, **+1** (data block) = **7 block access**

## 10.3 B-tree ও B+ tree

### B-tree (order m)

- **Balanced multiway search tree**; সব leaf **একই level**-এ
- প্রতি node-এ **সর্বোচ্চ m child, (m−1) key**
- **Root ছাড়া internal node-এ ন্যূনতম ⌈m/2⌉ child**; root-এ ন্যূনতম **২ child** (leaf না হলে)
- **Internal node-এও record pointer থাকে**

**সূত্র (h = level সংখ্যা, root = level 1) ⚠️:**

- সর্বোচ্চ key = **m^h − 1**
- ন্যূনতম key = **2⌈m/2⌉^(h−1) − 1**
  ⚠️ **Height-এর সংজ্ঞা** (root = 0 নাকি 1) বইভেদে আলাদা, তাই প্রশ্নে সংজ্ঞা দেখে নাও।

### B+ tree

- **সব data/record pointer শুধু leaf node-এ**
- **Internal node-এ শুধু routing key** (সূচক হিসেবে)
- **Leaf node-গুলো linked list**-এ যুক্ত ⇒ **Range query ও sequential access দ্রুত**
- Internal node-এ record pointer না থাকায় **fan-out বেশি**, tree-র **height কম**
- Search-এর সময় সবসময় **leaf পর্যন্ত** যেতে হয় (সময় প্রায় সমান)
- DBMS-এ **সবচেয়ে বহুল ব্যবহৃত index structure**

### B vs B+ তুলনা

| বিষয়           | B-tree                    | B+ tree                      |
| --------------- | ------------------------- | ---------------------------- |
| Record pointer  | **সব node-এ**             | **শুধু leaf-এ**              |
| Leaf linking    | নেই                       | **আছে (linked)**             |
| Key পুনরাবৃত্তি | নেই                       | internal key leaf-এও থাকে    |
| Range query     | ধীর                       | **দ্রুত**                    |
| Fan-out         | কম                        | **বেশি**                     |
| Search সময়     | কখনো internal node-এই শেষ | **সবসময় leaf পর্যন্ত**      |
| ব্যবহার         | কম                        | **বেশি (DBMS, file system)** |

### Order নির্ণয়ের উদাহরণ (B+ tree)

Block = 1024 byte, key = 10 byte, block pointer = 6 byte, record pointer = 8 byte

- **Internal node:** p × 6 + (p−1) × 10 ≤ 1024 ⇒ 16p ≤ 1034 ⇒ **p = 64**
- **Leaf node:** p_leaf × (10 + 8) + 6 (next pointer) ≤ 1024 ⇒ 18p ≤ 1018 ⇒ **p_leaf = 56**
  ⚠️ B+ tree-র "order"-এর সংজ্ঞা বইভেদে ভিন্ন (internal pointer সংখ্যা নাকি leaf key সংখ্যা); সংজ্ঞা প্রশ্নে দেওয়া থাকলে সেটাই অনুসরণ করো।

## 10.4 Hashing in DB

**Hash function:** `h(K) → bucket address`, যেমন `h(K) = K mod M`

- **সুবিধা:** **Equality search (=)**-এ প্রায় O(1)
- **অসুবিধা:** **Range query (<, >, BETWEEN)** ও ordering-এ **অনুপযুক্ত**

| Hashing                  | বিবরণ                                                                                                                                                      |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Static Hashing**       | Bucket সংখ্যা **স্থির**; overflow হলে **chaining (overflow bucket)** বা open addressing                                                                    |
| **Dynamic Hashing**      | File বাড়ার সাথে bucket সংখ্যা বদলায়                                                                                                                      |
| ├ **Extendible Hashing** | **Directory** ব্যবহার; **Global depth** ও **Local depth**; bucket উপচে পড়লে split, প্রয়োজনে directory **দ্বিগুণ**; directory size = **2^(global depth)** |
| └ **Linear Hashing**     | **Directory নেই**; bucket **রৈখিক (linear) ক্রমে** split হয়                                                                                               |

🪤 **Trap:** Hash index-এ **range query ভালো চলে না**; সেজন্য range-এর জন্য **B+ tree** ভালো।

## 10.5 Index সম্পর্কিত গুরুত্বপূর্ণ তথ্য

- Index **read দ্রুত করে, write (insert/update/delete) ধীর করে**
- **Bitmap index:** কম distinct value-র column (যেমন gender) ও data warehouse-এ উপযোগী
- **Composite index:** একাধিক column-এ (বাম থেকে ডানে prefix নিয়ম গুরুত্বপূর্ণ)

## 10.6 Quick Revision (Section 10)

- **Primary = sorted key (sparse)**, **Clustering = sorted non-key**, **Secondary = unsorted (dense)**
- **B+ tree:** data শুধু leaf-এ, leaf linked ⇒ range query ভালো
- **Hash:** equality ভালো, range খারাপ
- Index search cost ≈ **log + 1** block access

---

# Section 11: Backup & Recovery

## 11.1 Introduction

**Recovery** মানে failure-এর পরে database-কে **শেষ consistent অবস্থায়** ফিরিয়ে আনা। এটি **Atomicity ও Durability** নিশ্চিত করে।

## 11.2 Failure-এর ধরন

| Failure                 | বিবরণ                                                                     |
| ----------------------- | ------------------------------------------------------------------------- |
| **Transaction failure** | Logical error (যেমন divide by zero) বা System error (যেমন deadlock)       |
| **System crash**        | Power cut, OS/software bug — **volatile memory (RAM)** হারায়, disk অক্ষত |
| **Disk failure**        | Disk crash/head crash — **non-volatile storage** ক্ষতিগ্রস্ত              |

**Storage ধরন:** **Volatile** (RAM, cache), **Non-volatile** (disk, SSD, tape), **Stable** (বহু কপি/RAID দিয়ে কাল্পনিকভাবে অবিনশ্বর)।

## 11.3 Log-based Recovery

**Log (Journal):** সব update-এর ক্রমিক রেকর্ড, **stable storage**-এ সংরক্ষিত।

**Log record-এর ধরন:**

```
<T, start>
<T, X, old_value, new_value>     -- update record
<T, commit>
<T, abort>
```

### Write-Ahead Logging (WAL)

- **Data disk-এ লেখার আগে ওই update-এর log record আগে disk-এ লিখতে হবে**
- Commit-এর আগে **সব log record** stable storage-এ যেতে হবে

### Update ধরন ও Recovery কৌশল

|                 | Deferred Update                | Immediate Update            |
| --------------- | ------------------------------ | --------------------------- |
| Database update | **Commit-এর পরে**              | **Commit-এর আগেও** হতে পারে |
| Log-এ রাখে      | শুধু **new value**             | **old ও new value**         |
| Crash হলে       | শুধু **REDO** (committed গুলো) | **UNDO + REDO**             |
| অন্য নাম        | **NO-UNDO / REDO**             | **UNDO / REDO**             |

- **Crash-এর সময় commit হওয়া ⇒ REDO**; **commit হয়নি ⇒ UNDO** (deferred-এ শুধু উপেক্ষা)

## 11.4 Checkpoint

- নির্দিষ্ট বিরতিতে **সব log record ও modified buffer disk-এ লিখে** `<checkpoint>` record বসানো
- **উদ্দেশ্য:** recovery-র সময় **পুরো log স্ক্যান** না করে শুধু শেষ checkpoint থেকে শুরু করা

### উদাহরণ (Immediate update)

Log ক্রম:

```
<T1 start> <T1 commit> <T2 start> <checkpoint>
<T3 start> <T2 commit> <T4 start> <T4 commit> ✖ CRASH
```

| Transaction | অবস্থা                                 | কাজ         |
| ----------- | -------------------------------------- | ----------- |
| **T1**      | checkpoint-এর **আগেই** commit          | **কিছু না** |
| **T2**      | checkpoint-এর আগে শুরু, **পরে commit** | **REDO**    |
| **T3**      | checkpoint-এর পরে শুরু, **commit নেই** | **UNDO**    |
| **T4**      | checkpoint-এর পরে শুরু ও commit        | **REDO**    |

🪤 **Trap:** Checkpoint-এর আগে commit হওয়া transaction-এর জন্য **recovery-তে কিছুই করতে হয় না**।

## 11.4a ARIES (সংক্ষেপে)

- WAL-ভিত্তিক; **Steal / No-Force** buffer policy
- **তিন ধাপ:** **Analysis → Redo (repeating history) → Undo**
- **Steal:** uncommitted page disk-এ লেখা যায় | **No-Force:** commit-এ সব page জোর করে disk-এ লিখতে হয় না

## 11.5 Shadow Paging

- Database কে **page**-এ ভাগ; **Page Table** দুটি: **Shadow (পুরনো) page table** ও **Current page table**
- Transaction চলার সময় **শুধু Current page table** আপডেট হয়; পরিবর্তিত page-এর **নতুন কপি** তৈরি হয়
- **Commit:** Current page table-ই **নতুন Shadow page table** হয় (একটি atomic pointer পরিবর্তন)
- **Crash:** Current table **বাতিল**, Shadow table দিয়ে পুরনো অবস্থা ফিরে পাওয়া

| সুবিধা                         | অসুবিধা                                 |
| ------------------------------ | --------------------------------------- |
| **Log লাগে না** (সরল recovery) | **Data fragmentation**                  |
| **Undo/Redo লাগে না**          | **Garbage collection** দরকার            |
| দ্রুত recovery                 | **Concurrent transaction** সামলানো কঠিন |
|                                | Page table copy-র overhead              |

## 11.6 Backup ধরন

| Backup             | বিবরণ                                | Restore                                  |
| ------------------ | ------------------------------------ | ---------------------------------------- |
| **Full**           | পুরো database                        | শুধু Full                                |
| **Incremental**    | **শেষ যেকোনো backup**-এর পর পরিবর্তন | Full + **সব Incremental** (ক্রমানুযায়ী) |
| **Differential**   | **শেষ Full backup**-এর পর পরিবর্তন   | Full + **শেষ Differential**              |
| **Hot (Online)**   | Database চালু অবস্থায়               | —                                        |
| **Cold (Offline)** | Database বন্ধ রেখে                   | —                                        |

- 🪤 Incremental backup **ছোট ও দ্রুত**, কিন্তু restore **ধীর**; Differential-এর restore **দ্রুততর**
- **Disk failure-এ:** সর্বশেষ backup + log দিয়ে restore (Redo)

**DR (Disaster Recovery) পরিভাষা:** **RPO (Recovery Point Objective)** = সর্বোচ্চ কত সময়ের data হারানো সহনীয়; **RTO (Recovery Time Objective)** = কত সময়ের মধ্যে সিস্টেম ফিরতে হবে।

🇧🇩 **বাংলাদেশ প্রেক্ষাপট:** ব্যাংক ও আর্থিক প্রতিষ্ঠানে **Data Centre (DC) ও Disaster Recovery (DR) Site** রাখা এবং নিয়মিত backup ও DR drill সংক্রান্ত নির্দেশনা Bangladesh Bank-এর **ICT Security Guideline**-এ আছে বলে জানি। ⚠️ নির্দিষ্ট ধারা/সংস্করণ/সংখ্যা নিশ্চিত নই, তাই MCQ-র জন্য শুধু ধারণাগুলো (DC/DR, backup, RPO/RTO) মনে রাখো।

## 11.7 Quick Revision (Section 11)

- **WAL:** আগে log, পরে data
- **Deferred = REDO only**; **Immediate = UNDO + REDO**
- **Checkpoint-এর আগে commit ⇒ কিছুই করতে হয় না**
- **Shadow paging:** log লাগে না, কিন্তু fragmentation ও concurrency সমস্যা
- ARIES: **Analysis → Redo → Undo**

---

# Section 12: Distributed DB, NoSQL & Data Warehouse

## 12.1 Distributed Database

**Distributed Database (DDB):** logically সম্পর্কিত, কিন্তু **network-এর মাধ্যমে একাধিক site-এ ছড়ানো** database; পরিচালনা করে **DDBMS**।

| ধরন               | বিবরণ                         |
| ----------------- | ----------------------------- |
| **Homogeneous**   | সব site-এ **একই DBMS**        |
| **Heterogeneous** | বিভিন্ন site-এ **ভিন্ন DBMS** |

### Fragmentation (ভাগ করা)

| ধরন                | বিবরণ                                                        | Operator           |
| ------------------ | ------------------------------------------------------------ | ------------------ |
| **Horizontal**     | **Row (tuple)** ভিত্তিক ভাগ                                  | **Selection (σ)**  |
| **Vertical**       | **Column** ভিত্তিক ভাগ (প্রতিটিতে **Primary key** রাখতে হয়) | **Projection (π)** |
| **Hybrid (Mixed)** | দুটির সমন্বয়                                                | σ ও π              |

**Fragmentation-এর শর্ত:** **Completeness** (কোনো data হারাবে না), **Reconstruction** (জোড়া লাগালে মূল relation ফিরবে: horizontal-এ **Union**, vertical-এ **Join**), **Disjointness**।

### Replication

| ধরন                     | বিবরণ                             |
| ----------------------- | --------------------------------- |
| **Full replication**    | প্রতিটি site-এ **পুরো** DB-র কপি  |
| **Partial replication** | কিছু অংশের কপি                    |
| **No replication**      | কোনো কপি নেই (শুধু fragmentation) |

- সুবিধা: **Availability ও read-performance বেশি**; অসুবিধা: **update-এ consistency বজায় রাখা কঠিন**

### Transparency

**Location, Fragmentation, Replication, Network, Failure, Concurrency** transparency।

### Distributed Commit: 2PC (Two-Phase Commit)

1. **Phase 1 (Prepare/Voting):** Coordinator সবাইকে "prepare" পাঠায়; participant **Yes/No** ভোট দেয়
2. **Phase 2 (Commit/Abort):** **সবাই Yes ⇒ Global Commit**; **একজনও No ⇒ Global Abort**

- সমস্যা: **Blocking** (coordinator crash করলে participant আটকে যেতে পারে); **3PC** এটি কমায়

## 12.2 NoSQL

**NoSQL = "Not Only SQL"**: **non-relational**, সাধারণত **schema-flexible**, **horizontal scaling (scale-out)** ও বিপুল/বৈচিত্র্যময় data-র জন্য উপযোগী।

| ধরন                             | Data model           | উদাহরণ                    | ব্যবহার                        |
| ------------------------------- | -------------------- | ------------------------- | ------------------------------ |
| **Key-Value**                   | Key → Value          | **Redis, DynamoDB, Riak** | Cache, session store           |
| **Document**                    | JSON/BSON document   | **MongoDB, CouchDB**      | Content management, catalog    |
| **Column-family (Wide-column)** | Column-ভিত্তিক group | **Cassandra, HBase**      | বিপুল write, analytics         |
| **Graph**                       | Node + Edge          | **Neo4j**                 | Social network, recommendation |

### CAP Theorem

**Consistency (C)**, **Availability (A)**, **Partition Tolerance (P)**: একটি distributed system-এ **network partition ঘটলে C ও A-র মধ্যে একটি বেছে নিতে হয়** (তিনটি একসাথে পূর্ণ মাত্রায় নয়)।

| সমন্বয় | অর্থ                                                          |
| ------- | ------------------------------------------------------------- |
| **CP**  | Consistency + Partition tolerance (Availability ত্যাগ)        |
| **AP**  | Availability + Partition tolerance (Strong consistency ত্যাগ) |
| **CA**  | Partition ছাড়া (প্রায় single-node ধারণা)                    |

⚠️ **কোন DBMS কোন বর্গে** (CP/AP) — উৎস ও configuration ভেদে আলাদা (যেমন MongoDB, HBase সাধারণত **CP**; Cassandra সাধারণত **AP**, তবে tunable)। MCQ-তে বইয়ের শ্রেণিবিন্যাস অনুসরণ করো।
**প্রস্তাবক:** Eric Brewer (conjecture); পরে Gilbert ও Lynch প্রমাণ করেন।

### ACID vs BASE

| ACID (RDBMS)                                  | BASE (অনেক NoSQL)                                                     |
| --------------------------------------------- | --------------------------------------------------------------------- |
| Atomicity, Consistency, Isolation, Durability | **B**asically **A**vailable, **S**oft state, **E**ventual consistency |
| Strong consistency                            | **Eventual consistency**                                              |
| Vertical scaling প্রধান                       | Horizontal scaling প্রধান                                             |

### SQL vs NoSQL

| বিষয়       | SQL (RDBMS)          | NoSQL                    |
| ----------- | -------------------- | ------------------------ |
| Schema      | **স্থির (fixed)**    | **নমনীয়/schema-less**   |
| Scaling     | সাধারণত **Vertical** | সাধারণত **Horizontal**   |
| Query       | SQL (join সমর্থন)    | ভিন্ন API; join সীমিত    |
| Consistency | ACID                 | প্রায়ই BASE             |
| উপযোগী      | **ব্যাংকিং, লেনদেন** | বিপুল, অ-কাঠামোবদ্ধ data |

## 12.3 Data Warehouse (DW)

**Bill Inmon-এর সংজ্ঞা:** **Subject-oriented, Integrated, Time-variant, Non-volatile** data-র সংগ্রহ, যা ব্যবস্থাপনার **সিদ্ধান্ত গ্রহণে** সহায়তা করে।

| বৈশিষ্ট্য            | অর্থ                                                    |
| -------------------- | ------------------------------------------------------- |
| **Subject-oriented** | বিষয়ভিত্তিক (Sales, Customer), অ্যাপ্লিকেশনভিত্তিক নয় |
| **Integrated**       | বিভিন্ন উৎসের data একত্রিত ও একরূপ                      |
| **Time-variant**     | **ঐতিহাসিক** data, সময়ভিত্তিক                          |
| **Non-volatile**     | Data **update/delete হয় না**, শুধু load ও read         |

🧠 **S-I-T-N**: Subject, Integrated, Time-variant, Non-volatile।

**Data Mart:** DW-র **ছোট, বিভাগ-ভিত্তিক** অংশ (যেমন শুধু Sales)।

## 12.4 OLTP vs OLAP

| বিষয়       | **OLTP**                               | **OLAP**                          |
| ----------- | -------------------------------------- | --------------------------------- |
| পূর্ণরূপ    | Online Transaction Processing          | Online Analytical Processing      |
| উদ্দেশ্য    | **দৈনন্দিন লেনদেন**                    | **বিশ্লেষণ ও সিদ্ধান্ত গ্রহণ**    |
| Data        | **বর্তমান**, বিস্তারিত                 | **ঐতিহাসিক**, সংক্ষেপিত           |
| Operation   | সংক্ষিপ্ত **read/write**               | জটিল **read-heavy** query         |
| Schema      | **Normalized** (ER)                    | **Denormalized** (Star/Snowflake) |
| ব্যবহারকারী | কেরানি, টেলার, গ্রাহক                  | বিশ্লেষক, ব্যবস্থাপক              |
| Size        | তুলনামূলক ছোট (GB)                     | বিশাল (TB+)                       |
| Response    | মিলিসেকেন্ড                            | সেকেন্ড-মিনিট                     |
| ACID        | **অত্যন্ত গুরুত্বপূর্ণ**               | কম গুরুত্বপূর্ণ                   |
| উদাহরণ      | ATM, **Core Banking**, ই-কমার্স অর্ডার | Sales trend, Risk reporting       |

**OLAP Operations:** **Roll-up** (বিস্তারিত থেকে সংক্ষিপ্ত), **Drill-down** (সংক্ষিপ্ত থেকে বিস্তারিত), **Slice** (একটি dimension-এ কাটা), **Dice** (একাধিক dimension-এ কাটা), **Pivot** (rotate)।
**OLAP ধরন:** **ROLAP** (relational), **MOLAP** (multidimensional), **HOLAP** (hybrid)।

## 12.5 ETL

```mermaid
flowchart LR
    A[Source Systems<br/>OLTP, Files, APIs] --> B[Extract]
    B --> C[Staging Area]
    C --> D[Transform<br/>Clean, Integrate, Aggregate]
    D --> E[Load]
    E --> F[(Data Warehouse)]
    F --> G[OLAP / BI / Reports]
```

| ধাপ           | কাজ                                                      |
| ------------- | -------------------------------------------------------- |
| **Extract**   | বিভিন্ন উৎস থেকে data সংগ্রহ                             |
| **Transform** | **Cleansing, format একীকরণ, deduplication, aggregation** |
| **Load**      | Warehouse-এ লোড (Full/Incremental)                       |

- **ELT:** আগে Load, পরে warehouse-এর ভেতরে Transform (আধুনিক cloud DW-তে প্রচলিত)

## 12.6 DW Schema

### Star Schema

```
            ┌────────────┐
            │ Dim_Time   │
            └─────┬──────┘
┌──────────┐      │      ┌──────────────┐
│Dim_Branch├──────┼──────┤ Dim_Customer │
└──────────┘      │      └──────────────┘
            ┌─────┴──────┐
            │ FACT_Sales │  ← কেন্দ্রে Fact table
            └─────┬──────┘
            ┌─────┴──────┐
            │ Dim_Product│
            └────────────┘
```

| উপাদান              | বিবরণ                                                              |
| ------------------- | ------------------------------------------------------------------ |
| **Fact Table**      | **Measure/মেট্রিক** (পরিমাণ, মূল্য) + **Dimension-এর Foreign Key** |
| **Dimension Table** | **বর্ণনামূলক** attribute (নাম, তারিখ, শাখা)                        |

| Star Schema                      | Snowflake Schema                             |
| -------------------------------- | -------------------------------------------- |
| Dimension table **Denormalized** | Dimension table **Normalized** (আরও ভাগ করা) |
| **কম join, দ্রুত query**         | বেশি join, ধীর                               |
| বেশি জায়গা                      | **কম জায়গা**                                |
| সরল                              | জটিল                                         |

- **Fact Constellation (Galaxy) Schema:** **একাধিক fact table** একই dimension ভাগ করে নেয়

## 12.7 Data Mining (সংক্ষেপে)

DW-র data থেকে **pattern/জ্ঞান আবিষ্কার** (Classification, Clustering, Association rule)।

## 12.8 🇧🇩 বাংলাদেশ ও Bangladesh Bank প্রেক্ষাপট

- **Core Banking** ও **payment systems** (যেমন **RTGS, BEFTN, NPSB, MFS**) মূলত **OLTP** ধরনের, যেখানে **ACID, concurrency control ও recovery** অপরিহার্য
- সরাসরি লেনদেনের data থেকে **নিয়ন্ত্রক প্রতিবেদন, ঝুঁকি বিশ্লেষণ ও পর্যবেক্ষণ** করতে **Data Warehouse/OLAP** প্রয়োজন
- ব্যাংকিং ডেটা-কেন্দ্রে **replication ও DR site** (Distributed ধারণা) ব্যবহৃত হয়
- ⚠️ Bangladesh Bank-এর নির্দিষ্ট DW/EDW প্রকল্পের নাম বা বিবরণ আমি নিশ্চিত নই; তাই MCQ-তে শুধু **OLTP বনাম OLAP ধারণাগত পার্থক্য** মনে রাখাই নিরাপদ।
- **RTGS:** বড় অঙ্কের real-time gross settlement; **BEFTN:** batch-ভিত্তিক electronic funds transfer; **NPSB:** National Payment Switch Bangladesh (আন্তঃব্যাংক কার্ড/ATM/POS লেনদেনের switch); **MFS:** Mobile Financial Services (যেমন bKash, Nagad)

## 12.9 Common Confusions & Exam Traps (Section 12)

- 🪤 **Data warehouse non-volatile**: update/delete হয় না (OLTP-র সাথে গুলিয়ো না)
- 🪤 **Star schema denormalized**, **Snowflake normalized**
- 🪤 **CAP-এ "pick any 2" সরলীকরণ**: আসলে **partition ঘটলে C ও A-র মধ্যে বেছে নিতে হয়**
- 🪤 **Vertical fragmentation-এ Primary key রাখতে হয়** (reconstruction-এর জন্য)
- 🪤 **NoSQL মানে SQL নেই—এমন নয়**; "Not Only SQL"
- 🪤 **Fact table-এ measure ও FK**, **Dimension table-এ বর্ণনামূলক data**

## 12.10 Quick Revision (Section 12)

- **Horizontal = rows (σ)**, **Vertical = columns (π)**
- **NoSQL ৪ ধরন:** Key-Value, Document, Column-family, Graph
- **CAP:** partition-এ C বনাম A
- **BASE:** Basically Available, Soft state, Eventual consistency
- **DW = S-I-T-N**, **OLTP = লেনদেন, OLAP = বিশ্লেষণ**
- **ETL: Extract → Transform → Load**

---

# Important MCQs

> **মোট ২০টি** | **Easy ৬টি (৩০%) • Medium ৮টি (৪০%) • Tricky ৬টি (৩০%)**
> উত্তর বণ্টন: **ক = ৫, খ = ৫, গ = ৫, ঘ = ৫**
> প্রতিটি উত্তর নিজে যাচাই করা হয়েছে; গণনামূলক প্রশ্নগুলো ধাপে ধাপে মিলিয়ে নেওয়া।

## 🟢 Easy (Q1–Q6)

**Q1.** Three-schema architecture-এর কোন স্তর data **physically কীভাবে সংরক্ষিত** তা বর্ণনা করে?
ক) External level
খ) Conceptual level
গ) Logical level
ঘ) Internal level

**উত্তর: ঘ) Internal level**
**ব্যাখ্যা:** Internal (Physical) level file structure, index ও storage বর্ণনা করে।
ক) External: user view; খ) Conceptual: পুরো DB-র logical গঠন; গ) Logical = Conceptual-এর অন্য নাম, তাই physical সংরক্ষণ নয়।

---

**Q2.** কোন data model-এ প্রতিটি child node-এর **শুধু একটি parent** থাকে এবং গঠন **tree**-এর মতো?
ক) Hierarchical
খ) Network
গ) Relational
ঘ) Object-Oriented

**উত্তর: ক) Hierarchical**
**ব্যাখ্যা:** Hierarchical model-এ tree গঠন ও একক parent নিয়ম।
খ) Network-এ একাধিক parent সম্ভব (graph); গ) Relational table-ভিত্তিক; ঘ) OO object ও class-ভিত্তিক।

---

**Q3.** ER diagram-এ **Weak Entity** কোন চিহ্ন দিয়ে দেখানো হয়?
ক) Single rectangle
খ) Double rectangle
গ) Double ellipse
ঘ) Dashed rectangle

**উত্তর: খ) Double rectangle**
**ব্যাখ্যা:** Weak entity = double rectangle, identifying relationship = double diamond।
ক) Strong entity; গ) Multivalued attribute; ঘ) এটি প্রচলিত চিহ্ন নয় (dashed ellipse = derived attribute)।

---

**Q4.** একটি relation-এর **Cardinality** বলতে কী বোঝায়?
ক) Column (attribute) সংখ্যা
খ) Key সংখ্যা
গ) Tuple (row) সংখ্যা
ঘ) Constraint সংখ্যা

**উত্তর: গ) Tuple (row) সংখ্যা**
**ব্যাখ্যা:** Cardinality = row সংখ্যা; Degree = column সংখ্যা।
ক) এটি Degree; খ) ও ঘ) এগুলোর সঙ্গে cardinality-র সম্পর্ক নেই।

---

**Q5.** নিচের কোনটি **DML** command **নয়**?
ক) INSERT
খ) UPDATE
গ) DELETE
ঘ) CREATE

**উত্তর: ঘ) CREATE**
**ব্যাখ্যা:** CREATE একটি **DDL** command (structure তৈরি করে)।
ক), খ), গ) সবই data পরিবর্তনকারী **DML**।

---

**Q6.** একটি transaction-এর সব operation হয় সম্পূর্ণ সম্পন্ন হবে, নয়তো একটিও হবে না— এটি কোন ACID property?
ক) Atomicity
খ) Consistency
গ) Isolation
ঘ) Durability

**উত্তর: ক) Atomicity**
**ব্যাখ্যা:** "All or nothing" = Atomicity।
খ) Consistency: DB এক valid অবস্থা থেকে আরেক valid অবস্থায় যাওয়া; গ) Isolation: concurrent transaction আলাদা থাকা; ঘ) Durability: commit-এর পর স্থায়িত্ব।

---

## 🟡 Medium (Q7–Q14)

**Q7.** R-এ 50 টি এবং S-এ 30 টি tuple আছে (Union-compatible)। **R ∪ S**-এ **সর্বোচ্চ ও সর্বনিম্ন** tuple সংখ্যা কত?
ক) 80 ও 30
খ) 80 ও 50
গ) 50 ও 30
ঘ) 1500 ও 50

**উত্তর: খ) 80 ও 50**
**ব্যাখ্যা:** Union-এ সর্বোচ্চ = m + n = 80 (কোনো মিল না থাকলে); সর্বনিম্ন = max(m, n) = 50 (S ⊆ R হলে)।
ক) সর্বনিম্ন 30 ভুল, কারণ R-এর সব tuple ফলে থাকে; গ) সর্বোচ্চ 80, 50 নয়; ঘ) 1500 হলো Cartesian product (50×30)।

---

**Q8.** R(A, B, C, D)-তে **A ও B** আলাদাভাবে Candidate Key। মোট **Super Key** কতটি?
ক) 8
খ) 10
গ) 12
ঘ) 14

**উত্তর: গ) 12**
**ব্যাখ্যা:** A-যুক্ত Super Key = 2³ = 8; B-যুক্ত = 8; উভয় (A ও B) যুক্ত = 2² = 4। Inclusion–Exclusion: 8 + 8 − 4 = **12**।
ক) শুধু একটি key গুনলে 8 পাওয়া যায়; খ) ও ঘ) কোনো সঠিক হিসাবে আসে না।

---

**Q9.** R(A, B, C, D) এবং F = { A → B, B → C, C → D }। **B⁺** কত?
ক) {B}
খ) {B, C}
গ) {A, B, C, D}
ঘ) {B, C, D}

**উত্তর: ঘ) {B, C, D}**
**ব্যাখ্যা:** B → C দিয়ে C যোগ; C → D দিয়ে D যোগ। A কোনো FD-র ডান পাশে নেই, তাই B⁺-এ A আসে না।
ক) B → C উপেক্ষা; খ) C → D উপেক্ষা; গ) A ব্যুৎপন্ন হয় না, A শুধু A⁺-তে আছে।

---

**Q10.** R(A, B, C) এবং F = { AB → C, C → B }। R-এর **সর্বোচ্চ Normal Form** কোনটি?
ক) 3NF, কিন্তু BCNF নয়
খ) BCNF
গ) 2NF, কিন্তু 3NF নয়
ঘ) 1NF

**উত্তর: ক) 3NF, কিন্তু BCNF নয়**
**ব্যাখ্যা:** Candidate Key = AB ও AC, সব attribute prime ⇒ 3NF ও 2NF সত্য। কিন্তু C → B-তে C Super Key নয় ⇒ BCNF নয়।
খ) C → B BCNF ভাঙে; গ) Non-prime attribute নেই, তাই 3NF ভাঙে না; ঘ) এটি সর্বনিম্ন, কিন্তু উচ্চতর NF-ও পূরণ হয়।

---

**Q11.** Table-এর `salary` column-এ মান: 10, 20, NULL, 30। `SELECT COUNT(*), COUNT(salary), AVG(salary)` -এর ফল কী?
ক) 4, 4, 15
খ) 3, 3, 20
গ) 4, 3, 20
ঘ) 4, 3, 15

**উত্তর: গ) 4, 3, 20**
**ব্যাখ্যা:** COUNT(\*) = 4 (NULL row সহ); COUNT(salary) = 3 (NULL বাদ); AVG = (10+20+30)/3 = 20।
ক) COUNT(salary)=4 ভুল; খ) COUNT(\*)=3 ভুল; ঘ) AVG=15 হতো 60/4 ধরলে, কিন্তু AVG NULL উপেক্ষা করে।

---

**Q12.** **Wait-Die** scheme-এ T1 (TS = 5) এমন lock চায়, যা T2 (TS = 10) ধরে রেখেছে। কী ঘটবে?
ক) T1 abort (die) হবে
খ) T1 অপেক্ষা করবে
গ) T2 abort হবে
ঘ) দুটিই abort হবে

**উত্তর: খ) T1 অপেক্ষা করবে**
**ব্যাখ্যা:** ছোট TS = পুরনো। T1 পুরনো, তাই Wait-Die-তে **পুরনো অপেক্ষা করে**।
ক) নতুন transaction মরে, পুরনো নয়; গ) T2-কে abort করানো Wound-Wait-এর আচরণ; ঘ) কোনো scheme-ই দুটিকে একসাথে abort করে না।

---

**Q13.** Schedule S: `r1(X); r2(X); w1(X); w2(X)`। এ সম্পর্কে সঠিক কোনটি?
ক) Conflict serializable নয়
খ) Conflict serializable, সমতুল্য serial order T1 → T2
গ) Conflict serializable, সমতুল্য serial order T2 → T1
ঘ) এটি একটি serial schedule

**উত্তর: ক) Conflict serializable নয়**
**ব্যাখ্যা:** r2(X) → w1(X) থেকে T2 → T1; r1(X) → w2(X) থেকে T1 → T2। Precedence graph-এ **cycle** ⇒ non-serializable।
খ) ও গ) Cycle থাকলে কোনো serial order মেলে না; ঘ) Operation মিশে আছে, তাই serial নয়।

---

**Q14.** নিচের কোনটি **B+ tree-এর বৈশিষ্ট্য, B-tree-এর নয়**?
ক) Balanced tree
খ) Multiway search tree
গ) Search সময় O(log n)
ঘ) সব record pointer leaf node-এ থাকে এবং leaf গুলো linked

**উত্তর: ঘ) সব record pointer leaf node-এ থাকে এবং leaf গুলো linked**
**ব্যাখ্যা:** এটিই B+ tree-কে আলাদা করে এবং range query দ্রুত করে।
ক), খ), গ) দুটি tree-তেই সত্য।

---

## 🔴 Tricky (Q15–Q20)

**Q15.** Table A-তে x-এর মান 2, 3। Table B-তে y-এর মান 1, NULL। `SELECT x FROM A WHERE x NOT IN (SELECT y FROM B)`-এর ফল কী?
ক) 2 ও 3
খ) একটি NULL row
গ) কোনো row নয়
ঘ) Error

**উত্তর: গ) কোনো row নয়**
**ব্যাখ্যা:** `2 NOT IN (1, NULL)` = `2<>1 AND 2<>NULL` = TRUE AND UNKNOWN = **UNKNOWN**; WHERE শুধু TRUE রাখে ⇒ কোনো row ফেরে না।
ক) NULL না থাকলে এটি হতো; খ) এভাবে NULL row তৈরি হয় না; ঘ) Query বৈধ, error নেই।

---

**Q16.** একটি ER diagram-এ তিনটি entity E1, E2, E3। E1–E2 সম্পর্ক **M:N**, E2–E3 সম্পর্ক **1:N**, E1-এ একটি **multivalued attribute** আছে। ন্যূনতম table সংখ্যা কত?
ক) 4
খ) 5
গ) 6
ঘ) 3

**উত্তর: খ) 5**
**ব্যাখ্যা:** 3 (entity) + 1 (M:N relationship) + 1 (multivalued attribute) = 5; 1:N সম্পর্ক শুধু FK যোগ করে, আলাদা table লাগে না।
ক) M:N বা multivalued বাদ পড়েছে; গ) 1:N-এর জন্য বাড়তি table ধরা ভুল; ঘ) কেবল entity গুনলে হয়।

---

**Q17.** **Two-Phase Locking (2PL)** সম্পর্কে সঠিক কোনটি?
ক) 2PL সবসময় deadlock-free
খ) 2PL-এ cascading rollback কখনো হয় না
গ) 2PL conflict serializability নিশ্চিত করে, তবে deadlock সম্ভব
ঘ) 2PL শুধু serial schedule তৈরি করে

**উত্তর: গ) 2PL conflict serializability নিশ্চিত করে, তবে deadlock সম্ভব**
**ব্যাখ্যা:** Basic 2PL-এ serializability নিশ্চিত, কিন্তু deadlock ও cascading rollback সম্ভব।
ক) শুধু Conservative 2PL deadlock-free; খ) Strict 2PL-ই cascadeless, basic নয়; ঘ) 2PL concurrent (non-serial) schedule-ও অনুমোদন করে।

---

**Q18.** **Shadow paging** সম্পর্কে নিচের কোনটি **সঠিক নয়**?
ক) Commit-এর সময় current page table-ই নতুন shadow page table হয়
খ) Concurrent transaction সহজে ও কার্যকরভাবে সামলানো যায়
গ) Crash হলে current page table বাতিল করে shadow table ব্যবহার করা হয়
ঘ) Garbage collection ও data fragmentation-এর সমস্যা আছে

**উত্তর: খ) Concurrent transaction সহজে ও কার্যকরভাবে সামলানো যায়**
**ব্যাখ্যা:** Shadow paging-এ **concurrent transaction সামলানো কঠিন**, এটি এর পরিচিত অসুবিধা; তাই বিবৃতি খ ভুল।
ক), গ), ঘ) তিনটিই সঠিক বিবৃতি।

---

**Q19.** **CAP theorem** অনুযায়ী network partition ঘটলে একটি distributed system-কে কী বেছে নিতে হয়?
ক) Consistency অথবা Availability— একটি বেছে নিতে হয়
খ) Consistency ও Availability উভয় পুরোপুরি বজায় রাখা যায়
গ) Partition tolerance ত্যাগ করে বাকি দুটি রাখা যায়
ঘ) কোনোটিই ত্যাগ করতে হয় না

**উত্তর: ক) Consistency অথবা Availability— একটি বেছে নিতে হয়**
**ব্যাখ্যা:** বাস্তব distributed system-এ partition অনিবার্য, তাই partition-এর সময় C ও A-র মধ্যে trade-off করতে হয়।
খ) এটি CAP-এর বিপরীত; গ) নেটওয়ার্কে partition এড়ানো যায় না বলে P ত্যাগ বাস্তবসম্মত নয়; ঘ) CAP ঠিক এই trade-off-ই বলে।

---

**Q20.** Data warehouse-এর **Star schema** সম্পর্কে সঠিক কোনটি?
ক) Dimension table গুলো সম্পূর্ণ normalized
খ) Snowflake schema-তে dimension table denormalized থাকে
গ) Fact table-এ শুধু বর্ণনামূলক (descriptive) attribute থাকে
ঘ) কেন্দ্রে একটি fact table থাকে এবং চারপাশে (সাধারণত denormalized) dimension table গুলো foreign key দিয়ে যুক্ত

**উত্তর: ঘ) কেন্দ্রে একটি fact table থাকে এবং চারপাশে (সাধারণত denormalized) dimension table গুলো foreign key দিয়ে যুক্ত**
**ব্যাখ্যা:** Star schema = কেন্দ্রে fact table + denormalized dimension table; এতে join কম, query দ্রুত।
ক) Star-এ dimension সাধারণত denormalized; খ) Snowflake-এ dimension **normalized**; গ) Fact table-এ **measure ও FK** থাকে, বর্ণনা থাকে dimension-এ।

---

### ✅ MCQ উত্তর-সারণি (দ্রুত যাচাই)

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | ঘ     | 6   | ক     | 11  | গ     | 16  | খ     |
| 2   | ক     | 7   | খ     | 12  | খ     | 17  | গ     |
| 3   | খ     | 8   | গ     | 13  | ক     | 18  | খ     |
| 4   | গ     | 9   | ঘ     | 14  | ঘ     | 19  | ক     |
| 5   | ঘ     | 10  | ক     | 15  | গ     | 20  | ঘ     |

**গণনা:** ক = ৫ (Q2, 6, 10, 13, 19) | খ = ৫ (Q3, 7, 12, 16, 18) | গ = ৫ (Q4, 8, 11, 15, 17) | ঘ = ৫ (Q1, 5, 9, 14, 20)

---

# Final Quick Revision Sheet

## ⚡ এক লাইনের পার্থক্য (পুরো Chapter)

| তুলনা                                | এক লাইনের উত্তর                                                                                 |
| ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Physical vs Logical independence     | Internal বদলালে conceptual অপরিবর্তিত (সহজ) vs Conceptual বদলালে external অপরিবর্তিত (**কঠিন**) |
| Degree vs Cardinality                | Column সংখ্যা vs Row সংখ্যা                                                                     |
| Super vs Candidate key               | যেকোনো unique সেট vs **Minimal** unique সেট                                                     |
| PK vs UNIQUE                         | NOT NULL + একটি/table vs NULL সম্ভব + একাধিক                                                    |
| WHERE vs HAVING                      | Row filter (আগে) vs Group filter (পরে)                                                          |
| DELETE vs TRUNCATE vs DROP           | DML row মোছে vs DDL সব row মোছে vs DDL table সহ মোছে                                            |
| 3NF vs BCNF                          | Prime-এর ছাড় আছে vs Determinant অবশ্যই Super Key                                               |
| Conflict vs View serializable        | Cycle-ভিত্তিক পরীক্ষা (সহজ) vs NP-complete                                                      |
| Strict vs Rigorous 2PL               | শুধু X lock ধরে রাখে vs **সব** lock ধরে রাখে                                                    |
| Wait-Die vs Wound-Wait               | পুরনো অপেক্ষা করে vs পুরনো আঘাত করে                                                             |
| B-tree vs B+ tree                    | সব node-এ data pointer vs **শুধু leaf-এ**, leaf linked                                          |
| Deferred vs Immediate update         | REDO only vs UNDO + REDO                                                                        |
| Incremental vs Differential          | শেষ backup-এর পর vs শেষ Full-এর পর                                                              |
| Horizontal vs Vertical fragmentation | Row (σ) vs Column (π, PK সহ)                                                                    |
| Star vs Snowflake                    | Denormalized dimension vs Normalized dimension                                                  |
| OLTP vs OLAP                         | লেনদেন, normalized vs বিশ্লেষণ, denormalized                                                    |
| ACID vs BASE                         | Strong consistency vs Eventual consistency                                                      |

## 🧠 Memory Tricks (সংকলন)

- **Schema = Blueprint, Instance = বর্তমান data**
- **Normalization:** _1NF Atomic → 2NF Partial → 3NF Transitive → BCNF Superkey → 4NF MVD_
- **SQL order:** _From Where Group Have Select Order_
- **Wait-Die:** পুরনো **W**ait করে | **Wound-Wait:** পুরনো **W**ound করে
- **DW = S-I-T-N:** Subject, Integrated, Time-variant, Non-volatile
- **ACID ↔ Component:** Atomicity/Durability → Recovery, Isolation → Concurrency control

## 🎯 নেগেটিভ মার্কিং থেকে বাঁচার চূড়ান্ত চেকলিস্ট

1. **Degree ≠ Cardinality** (column বনাম row)
2. **R–R conflict নয়**; cycle থাকলে non-serializable
3. **2PL deadlock-free নয়**; Timestamp ordering deadlock-free
4. **NOT IN + NULL ⇒ কোনো row নয়**
5. **COUNT(\*) ≠ COUNT(col)** (NULL থাকলে)
6. **BCNF dependency preserve নাও করতে পারে; 3NF সবসময় করে**
7. **Hash ⇒ range query নয়; B+ tree ⇒ range query ভালো**
8. **DW non-volatile; OLTP-এ update ঘন ঘন**
9. **CAP: partition-এ C বনাম A**
10. **Checkpoint-এর আগে commit হলে recovery-তে কিছুই করতে হয় না**

---

## ✅ Part 2 শেষ — DBMS Chapter সম্পূর্ণ

**ফাইল সূচি:**

- `dbms-notes-part1.md` — Section 1–6
- `dbms-notes-part2.md` — Section 7–12 + ২০টি MCQ + Final Revision

**⚠️ নিশ্চিত নই / মতভেদ (সারসংক্ষেপ):** SELECT-এর শ্রেণি (DML/DQL), TRUNCATE-এর rollback, B+ tree order ও B-tree height-এর সংজ্ঞা, কোন NoSQL DB CP/AP, Bangladesh Bank-এর নির্দিষ্ট ICT Guideline ধারা ও DW প্রকল্প।
