# ch04-DBMS - Part 1

## 📘 Database Management Systems (DBMS) — Exam Notes (Part 1)

> **লক্ষ্য পরীক্ষা:** Bangladesh Bank Assistant Director (ICT), BCS ও সরকারি IT Recruitment (MCQ)
> **এই ফাইলে আছে:** Section 1–6 (DBMS Basics → SQL)
> **Part 2-তে আছে:** Section 7–12 (Normalization → Distributed DB/DW) এবং **সম্পূর্ণ MCQ Section (২০টি)**
> **Negative marking:** প্রতিটি ভুলে **−0.25**, তাই নিশ্চিত না হলে ⚠️ চিহ্নিত অংশ বিশেষ মনোযোগে পড়ো।

**চিহ্ন-ব্যাখ্যা:** ⚠️ = বই/সোর্সে মতভেদ বা ব্যতিক্রম আছে | 🪤 = Exam Trap | 🧠 = Memory Trick

---

## 📑 সূচিপত্র (Part 1)

1. [DBMS Basics](#section-1-dbms-basics)
2. [Data Models](#section-2-data-models)
3. [ER Model](#section-3-er-model)
4. [Relational Model, Keys ও Integrity Constraints](#section-4-relational-model-keys--integrity-constraints)
5. [Relational Algebra](#section-5-relational-algebra)
6. [SQL](#section-6-sql)

---

# Section 1: DBMS Basics

## 1.1 Topic Introduction

**Database (DB):** পরস্পর সম্পর্কিত (related) data-র একটি সংগঠিত সংগ্রহ।
**DBMS (Database Management System):** যে software database তৈরি, সংরক্ষণ, পরিবর্তন, নিয়ন্ত্রণ ও সুরক্ষা করে। যেমন MySQL, PostgreSQL, Oracle, SQL Server।
**Database System = Database + DBMS + Application Programs (+ Users)**

## 1.2 Important Definitions

| Term                                 | Definition (English)                                                      | সহজ বাংলা                                        |
| ------------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------ |
| **Data**                             | Raw facts and figures                                                     | অপ্রক্রিয়াজাত তথ্য                              |
| **Metadata**                         | Data about data                                                           | data-র বর্ণনা (table name, column type ইত্যাদি)  |
| **Data Dictionary / System Catalog** | Repository of metadata                                                    | Metadata জমা থাকে যে জায়গায়                    |
| **Database Schema**                  | Logical description (design) of the database                              | Database-এর কাঠামো/নকশা                          |
| **Database Instance**                | Snapshot of data at a particular moment                                   | কোনো নির্দিষ্ট সময়ে database-এ থাকা প্রকৃত data |
| **Data Independence**                | Ability to change one schema level without changing the next higher level | এক স্তরের পরিবর্তনে উপরের স্তর অপরিবর্তিত থাকা   |
| **DBA**                              | Person responsible for managing the DBMS                                  | Database-এর প্রশাসক                              |

## 1.3 DBMS vs File System

### সমস্যা কেন হয় (File System-এর সীমাবদ্ধতা)

- **Data Redundancy:** একই data একাধিক file-এ জমা থাকে
- **Data Inconsistency:** এক জায়গায় update হলে অন্য জায়গায় হয় না
- **Difficulty in accessing data:** নতুন query-র জন্য নতুন program লিখতে হয়
- **Data Isolation:** data বিভিন্ন file ও format-এ ছড়ানো
- **Integrity problems:** constraint প্রয়োগ কঠিন (program code-এ ঢুকিয়ে দিতে হয়)
- **Atomicity problem:** failure হলে অর্ধেক update থেকে যায়
- **Concurrent access anomalies:** একসাথে একাধিক user-এ ভুল ফল
- **Security problems:** user-ভিত্তিক সূক্ষ্ম নিয়ন্ত্রণ কঠিন

### তুলনা সারণি

| বিষয়               | File System       | DBMS                                |
| ------------------- | ----------------- | ----------------------------------- |
| Redundancy          | বেশি              | কম (নিয়ন্ত্রিত)                    |
| Consistency         | নিশ্চিত নয়       | Constraint দিয়ে নিশ্চিত            |
| Data Independence   | নেই               | আছে                                 |
| Concurrency control | সাধারণত নেই       | আছে                                 |
| Backup/Recovery     | সীমিত, manual     | Built-in                            |
| Security            | দুর্বল            | শক্তিশালী (GRANT/REVOKE)            |
| Query               | Program লিখতে হয় | SQL (declarative)                   |
| Cost/Complexity     | কম                | বেশি (hardware, software, training) |
| উপযোগী              | ছোট, সরল সিস্টেম  | বড়, বহু-ব্যবহারকারী সিস্টেম        |

🪤 **Trap:** DBMS-এর **অসুবিধা** (cost, complexity, performance overhead for small apps) প্রশ্নে এলে "DBMS সব ক্ষেত্রে ভালো" কথাটি ভুল।

## 1.4 Three-Schema Architecture (ANSI-SPARC)

```
 ┌──────────────────────────────────────────────┐
 │  External Level (View Level)                 │  ← User view 1, 2, 3 ... (বহু)
 └───────────────────────┬──────────────────────┘
        External/Conceptual Mapping
 ┌───────────────────────┴──────────────────────┐
 │  Conceptual Level (Logical Level)            │  ← একটি মাত্র; সম্পূর্ণ DB-র logical গঠন
 └───────────────────────┬──────────────────────┘
        Conceptual/Internal Mapping
 ┌───────────────────────┴──────────────────────┐
 │  Internal Level (Physical Level)             │  ← Storage, file structure, index
 └──────────────────────────────────────────────┘
```

| স্তর           | অন্য নাম                         | কী বর্ণনা করে                                      | সংখ্যা   |
| -------------- | -------------------------------- | -------------------------------------------------- | -------- |
| **External**   | View level, User view, Subschema | user কোন অংশ দেখবে                                 | একাধিক   |
| **Conceptual** | Logical level                    | সব entity, attribute, relationship, constraint     | **একটি** |
| **Internal**   | Physical level                   | data কীভাবে disk-এ থাকে (file organization, index) | একটি     |

**Data Abstraction:** জটিলতা লুকিয়ে user-কে শুধু প্রয়োজনীয় অংশ দেখানো। তিন স্তরই abstraction-এর তিনটি level।

## 1.5 Data Independence

| ধরন                            | সংজ্ঞা                                                                  | উদাহরণ                                            | কঠিনতা   |
| ------------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------- | -------- |
| **Physical Data Independence** | **Internal schema** বদলালে **Conceptual schema** অপরিবর্তিত             | নতুন index যোগ, file structure/storage device বদল | **সহজ**  |
| **Logical Data Independence**  | **Conceptual schema** বদলালে **External schema/Application** অপরিবর্তিত | নতুন column বা table যোগ                          | **কঠিন** |

🪤 **Trap:** "কোনটি অর্জন করা কঠিন?" → **Logical Data Independence**। Mapping-এর মাধ্যমে data independence পাওয়া যায়।
🧠 **Trick:** _Physical = নিচের স্তর বদল, Logical = মাঝের স্তর বদল।_ বদলালে ওপরের স্তরে প্রভাব পড়ে না।

## 1.6 Schema vs Instance

| Schema                      | Instance                                               |
| --------------------------- | ------------------------------------------------------ |
| Database-এর **কাঠামো/নকশা** | নির্দিষ্ট মুহূর্তের **প্রকৃত data**                    |
| **Intension**               | **Extension**                                          |
| খুব কম বদলায়               | ঘন ঘন বদলায় (insert/update/delete)                    |
| Variable declaration-এর মতো | Variable-এর value-র মতো                                |
| Database state নামে নয়     | Also called **Database State / Snapshot / Occurrence** |

🧠 Schema = **Blueprint**, Instance = **Building-এ থাকা মানুষ/জিনিস**।

**Types of Schema:** Physical schema (internal), Logical schema (conceptual), **Subschema** (external)।

## 1.7 Database Languages

| Language | পূর্ণরূপ                     | কাজ                          | উদাহরণ                         |
| -------- | ---------------------------- | ---------------------------- | ------------------------------ |
| **DDL**  | Data Definition Language     | Schema সংজ্ঞায়িত/পরিবর্তন   | CREATE, ALTER, DROP            |
| **DML**  | Data Manipulation Language   | Data retrieval ও পরিবর্তন    | SELECT, INSERT, UPDATE, DELETE |
| **DCL**  | Data Control Language        | Access/permission নিয়ন্ত্রণ | GRANT, REVOKE                  |
| **TCL**  | Transaction Control Language | Transaction নিয়ন্ত্রণ       | COMMIT, ROLLBACK, SAVEPOINT    |

- **Procedural DML:** user বলে দেয় _কী_ চাই এবং _কীভাবে_ পাবে (যেমন Relational Algebra)
- **Declarative / Non-procedural DML:** শুধু _কী_ চাই বলে (যেমন **SQL**, Relational Calculus)

## 1.8 DBMS Architecture (Components ও Tiers)

**Main components:**

- **Query Processor:** DDL interpreter, DML compiler, Query optimizer, Query evaluation engine
- **Storage Manager:** Authorization & integrity manager, **Transaction manager**, File manager, **Buffer manager**
- **Disk Storage:** Data files, **Data dictionary**, Indices

**Application Architecture:**

| Architecture | বর্ণনা                                                                  |
| ------------ | ----------------------------------------------------------------------- |
| **1-tier**   | Database ও application একই মেশিনে (local)                               |
| **2-tier**   | Client application সরাসরি DB server-এ যুক্ত (ODBC/JDBC)                 |
| **3-tier**   | Client → Application/Web Server → DB Server (web application-এ প্রচলিত) |

## 1.8a DBA-র কাজ

Schema সংজ্ঞা, storage structure নির্ধারণ, access authorization, backup ও recovery, performance tuning, integrity constraint নির্ধারণ।

## 1.9 Quick Revision (Section 1)

- Conceptual schema **একটি**, External schema **একাধিক**
- Logical independence **কঠিনতর**
- Schema = কাঠামো, Instance = বর্তমান data
- Metadata থাকে **Data Dictionary**-তে
- SQL **declarative**

---

# Section 2: Data Models

## 2.1 Introduction

**Data Model** হলো data কীভাবে সংগঠিত, সংযুক্ত ও প্রক্রিয়া হবে তার গাণিতিক/ধারণাগত কাঠামো।

**স্তর অনুযায়ী ভাগ:**

- **Conceptual (High-level):** ER Model — user-এর ধারণার কাছাকাছি
- **Representational (Implementation):** Relational, Network, Hierarchical
- **Physical (Low-level):** file format, index, access path

## 2.2 Types of Data Models

### Hierarchical Model

- **Tree** structure; প্রতিটি child-এর **শুধু একটি parent**
- **1:N** সম্পর্ক সহজে, **M:N সরাসরি নয়**
- উদাহরণ: **IBM IMS**
- সুবিধা: সরল, দ্রুত parent→child access; অসুবিধা: অনমনীয়, M:N জটিল, redundancy

### Network Model

- **Graph** structure; একটি child-এর **একাধিক parent** থাকতে পারে
- **M:N** সম্পর্ক সমর্থন করে (set ধারণা: owner–member)
- Standard: **CODASYL (DBTG)**
- সুবিধা: নমনীয় সম্পর্ক; অসুবিধা: জটিল, pointer-ভিত্তিক navigation

### Relational Model

- Data **table (relation)** আকারে: row (tuple) ও column (attribute)
- প্রস্তাবক: **E. F. Codd (1970), IBM**
- গাণিতিক ভিত্তি: **Set theory ও predicate logic**
- সবচেয়ে বহুল ব্যবহৃত (SQL এর ভিত্তি)

### Object-Oriented Model

- Data **object** আকারে (attributes + methods), **class, inheritance, encapsulation** সমর্থন
- জটিল data (multimedia, CAD) এর জন্য উপযোগী
- **Object-Relational Model:** Relational + OO বৈশিষ্ট্য (যেমন PostgreSQL-এ কিছু বৈশিষ্ট্য)

### অন্যান্য (সংক্ষেপে)

- **ER Model:** Peter Chen (1976), conceptual design-এর জন্য
- **Semi-structured:** XML, JSON (NoSQL-এ প্রচলিত; Part 2)

## 2.3 তুলনা সারণি

| বৈশিষ্ট্য | Hierarchical | Network       | Relational            | Object-Oriented       |
| --------- | ------------ | ------------- | --------------------- | --------------------- |
| গঠন       | Tree         | Graph         | Table                 | Object/Class          |
| সম্পর্ক   | 1:N          | 1:N, M:N      | সব (Key দ্বারা)       | Reference/Inheritance |
| Parent    | একটিই        | একাধিক        | প্রযোজ্য নয়          | প্রযোজ্য নয়          |
| সংযোগ     | Pointer      | Pointer       | Foreign Key           | Object ID             |
| Query     | Navigational | Navigational  | **Declarative (SQL)** | OQL/Methods           |
| উদাহরণ    | IMS          | IDMS, CODASYL | MySQL, Oracle         | db4o, ObjectDB        |

🪤 **Traps:**

- Hierarchical-এ **M:N সরাসরি সম্ভব নয়** (আলাদা কৌশল লাগে)
- Network model = **Graph**, শুধু "tree" বললে ভুল
- Relational model-এ সম্পর্ক **pointer** দিয়ে নয়, **value-based (key)** দিয়ে
- ER Model implementation model নয়, **conceptual** model

🧠 **Trick:** _H-T-N-G-R-T_: Hierarchical=Tree, Network=Graph, Relational=Table।

---

# Section 3: ER Model

## 3.1 Introduction

**ER (Entity-Relationship) Model**, প্রস্তাবক **Peter Chen (1976)**, database-এর conceptual design-এর জন্য ব্যবহৃত। ER Diagram (ERD) দিয়ে প্রকাশ করা হয়।

## 3.2 Important Definitions

| Term                         | সংজ্ঞা                                                                | চিহ্ন            |
| ---------------------------- | --------------------------------------------------------------------- | ---------------- |
| **Entity**                   | বাস্তব জগতের স্বতন্ত্রভাবে শনাক্তযোগ্য বস্তু/ধারণা (Student, Account) | Rectangle        |
| **Entity Set**               | একই ধরনের entity-র সংগ্রহ                                             | Rectangle        |
| **Attribute**                | Entity-র বৈশিষ্ট্য                                                    | Ellipse          |
| **Relationship**             | Entity-দের মধ্যকার সংযোগ                                              | Diamond          |
| **Weak Entity**              | নিজস্ব primary key নেই; owner entity-র ওপর নির্ভরশীল                  | Double Rectangle |
| **Identifying Relationship** | Weak ও Owner entity-র সম্পর্ক                                         | Double Diamond   |

## 3.3 Types of Attributes

| ধরন                 | ব্যাখ্যা                  | উদাহরণ             | চিহ্ন              |
| ------------------- | ------------------------- | ------------------ | ------------------ |
| **Simple (Atomic)** | ভাঙা যায় না              | Roll               | Ellipse            |
| **Composite**       | উপ-অংশে ভাঙা যায়         | Name → First, Last | Ellipse-এ ellipse  |
| **Single-valued**   | একটি মান                  | Date of Birth      | Ellipse            |
| **Multivalued**     | একাধিক মান                | Phone numbers      | **Double Ellipse** |
| **Derived**         | অন্য attribute থেকে হিসাব | Age (from DOB)     | **Dashed Ellipse** |
| **Key attribute**   | Unique শনাক্তকারী         | Student_ID         | **Underlined**     |
| **Null attribute**  | মান নেই/অজানা             | Middle name        | —                  |

🪤 **Trap:** Derived attribute সাধারণত table-এ **store করা হয় না**; Multivalued attribute আলাদা table পায়।
**Weak entity-র partial key (discriminator):** **dashed underline**।

## 3.4 Relationship: Degree, Cardinality, Participation

**Degree:** অংশগ্রহণকারী entity set সংখ্যা

| Degree | নাম                                                  |
| ------ | ---------------------------------------------------- |
| 1      | Unary (Recursive) — যেমন Employee _manages_ Employee |
| 2      | Binary (সবচেয়ে সাধারণ)                              |
| 3      | Ternary                                              |

**Cardinality Ratio (Mapping Cardinality):**

| ধরন     | অর্থ                              | উদাহরণ                |
| ------- | --------------------------------- | --------------------- |
| **1:1** | একটি A-র সাথে সর্বোচ্চ একটি B     | Person – Passport     |
| **1:N** | একটি A-র সাথে অনেক B; B-র একটিই A | Department – Employee |
| **N:1** | 1:N-এর বিপরীত                     | Employee – Department |
| **M:N** | উভয় দিকে অনেক                    | Student – Course      |

**Participation Constraint:**

- **Total (Mandatory):** প্রতিটি entity অন্তত একটি সম্পর্কে অংশ নেয় → **Double line**
- **Partial (Optional):** কিছু entity অংশ নাও নিতে পারে → Single line

## 3.5 Weak Entity

- নিজস্ব **Primary Key নেই**; **Partial Key (Discriminator)** আছে
- অস্তিত্ব নির্ভর করে **Owner (Strong) Entity**-র ওপর
- সম্পর্কটি **Identifying Relationship**; Weak Entity-র participation **Total**
- **PK = Owner-এর PK + Partial Key**

**উদাহরণ:** `Employee` (strong) – `Dependent` (weak: নাম partial key)।
Dependent-এর PK = (Emp_ID, Dependent_Name)।

## 3.6 ER Diagram উদাহরণ (Mermaid)

```mermaid
erDiagram
    DEPARTMENT ||--o{ EMPLOYEE : employs
    EMPLOYEE ||--o{ DEPENDENT : has
    STUDENT }o--o{ COURSE : enrolls
    EMPLOYEE {
        int emp_id PK
        string name
        int dept_id FK
    }
    DEPENDENT {
        int emp_id PK, FK
        string dep_name PK
    }
```

## 3.7 ER → Relational Table Mapping (গুরুত্বপূর্ণ)

| ER উপাদান                 | Mapping নিয়ম                                                                                               |
| ------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Strong Entity**         | একটি table; Key attribute = Primary Key                                                                     |
| **Composite Attribute**   | শুধু **simple উপ-অংশগুলো** column হয়                                                                       |
| **Multivalued Attribute** | **নতুন table**: (Entity-র PK + attribute), দুটি মিলিয়ে PK                                                  |
| **Derived Attribute**     | সাধারণত **table-এ রাখা হয় না**                                                                             |
| **Weak Entity**           | নতুন table; **PK = Owner PK + Partial Key**; Owner PK = FK (প্রায়ই ON DELETE CASCADE)                      |
| **1:1 Relationship**      | যেকোনো এক পক্ষে **FK** (সাধারণত **total participation**-এর পক্ষে); উভয় পক্ষ total হলে **merge** করা যায়   |
| **1:N Relationship**      | **"N" পক্ষের table-এ FK** (1-পক্ষের PK)                                                                     |
| **M:N Relationship**      | **নতুন table**: উভয় entity-র PK (FK আকারে), দুটি মিলে **Composite PK**; relationship attribute থাকলে এখানে |
| **Ternary Relationship**  | নতুন table: তিন entity-র PK                                                                                 |
| **Unary (Recursive)**     | একই table-এ নিজের PK-র FK (যেমন `manager_id`)                                                               |

### ধাপে ধাপে উদাহরণ

**Student(Roll, Name, Phone\*)** _Phone multivalued_; **Course(CID, Title)**; **Enrolls (M:N, attribute: Grade)**

```sql
Student(Roll PK, Name)
Student_Phone(Roll FK, Phone, PRIMARY KEY (Roll, Phone))   -- multivalued
Course(CID PK, Title)
Enrolls(Roll FK, CID FK, Grade, PRIMARY KEY (Roll, CID))   -- M:N
```

মোট table = **4**।

### Table সংখ্যা গণনার দ্রুত সূত্র

> মোট table = (Entity সংখ্যা) + (M:N relationship সংখ্যা) + (Multivalued attribute সংখ্যা) + (Ternary ও অন্যান্য n-ary relationship)
> 1:N এবং 1:1 relationship সাধারণত **আলাদা table লাগে না** (FK যোগ হয়)।

🪤 **Trap:** "ন্যূনতম table সংখ্যা" প্রশ্নে 1:1 (উভয় total) হলে **merge** করে আরও কমানো যায়; 1:N-এ **FK বসে N-পক্ষে**, 1-পক্ষে নয়।

## 3.8 EER (সংক্ষেপে)

- **Specialization:** Top-down (super → sub class)
- **Generalization:** Bottom-up (sub → super class)
- **Aggregation:** সম্পর্ককে একটি entity হিসেবে ধরা
- **Inheritance:** sub-class, super-class-এর attribute পায়
- **Constraints:** Disjoint/Overlapping, Total/Partial

## 3.9 Common Confusions & Exam Traps (Section 3)

- **Entity vs Entity Set**, **Attribute vs Relationship attribute** আলাদা
- Weak entity-র **নিজস্ব PK নেই**, তবে **table-এ PK আছে** (Owner PK + Partial Key)
- **Degree** = অংশগ্রহণকারী entity সংখ্যা (attribute সংখ্যা নয়; relation-এর degree আলাদা, Section 4)
- Multivalued = **Double Ellipse**, Derived = **Dashed Ellipse**

## 3.10 Quick Revision (Section 3)

🧠 **চিহ্ন:** Rectangle=Entity, Ellipse=Attribute, Diamond=Relationship, Double=Weak/Multivalued, Dashed=Derived, Underline=Key
🧠 **Mapping:** _1:N → N-এ FK; M:N → নতুন table; Multivalued → নতুন table; Weak → Owner PK + Partial Key_

---

# Section 4: Relational Model, Keys & Integrity Constraints

## 4.1 Introduction

Relational model-এ data **Relation (Table)** আকারে থাকে। প্রস্তাবক **E. F. Codd (1970)**।

## 4.2 Terminology

| Formal              | Informal                      |
| ------------------- | ----------------------------- |
| **Relation**        | Table                         |
| **Tuple**           | Row / Record                  |
| **Attribute**       | Column / Field                |
| **Domain**          | Attribute-এর বৈধ মানের সেট    |
| **Degree (Arity)**  | **Attribute (column) সংখ্যা** |
| **Cardinality**     | **Tuple (row) সংখ্যা**        |
| **Relation Schema** | R(A1, A2, ..., An)            |

🪤 **Trap (ঘনঘন আসে):** Degree = **column সংখ্যা**, Cardinality = **row সংখ্যা**। 🧠 _D-C = Column, Cardinality = Count of rows_।

**Relation-এর বৈশিষ্ট্য:**

- Tuple **duplicate হয় না** (set), Tuple-এর **ক্রম গুরুত্বহীন**
- Attribute-এর **ক্রম গুরুত্বহীন**, প্রতিটি attribute-এর **নাম unique**
- Attribute-এর মান **atomic** (1NF-এর প্রাথমিক শর্ত)
- NULL অনুমোদিত (non-key attribute-এ)

## 4.3 Keys

| Key               | সংজ্ঞা                                                  | বৈশিষ্ট্য                                                          |
| ----------------- | ------------------------------------------------------- | ------------------------------------------------------------------ |
| **Super Key**     | যে attribute (সেট) দিয়ে tuple unique শনাক্ত হয়        | Candidate key-র যেকোনো superset; অপ্রয়োজনীয় attribute থাকতে পারে |
| **Candidate Key** | **Minimal** Super Key                                   | এর কোনো প্রকৃত উপসেট super key নয়                                 |
| **Primary Key**   | নির্বাচিত Candidate Key                                 | **Unique + NOT NULL**, **প্রতি relation-এ একটি**                   |
| **Alternate Key** | Primary না হওয়া Candidate Key                          |                                                                    |
| **Foreign Key**   | যে attribute অন্য (বা একই) relation-এর key-কে refer করে | **NULL ও duplicate মান থাকতে পারে**                                |
| **Composite Key** | **একাধিক attribute** মিলে গঠিত key                      |                                                                    |
| **Surrogate Key** | কৃত্রিম key (auto-increment ID)                         | Business অর্থ নেই                                                  |
| **Unique Key**    | Unique constraint                                       | **একাধিক** থাকতে পারে; NULL অনুমোদিত (DBMS ভেদে একাধিক NULL)       |

### সম্পর্ক

```
Super Keys ⊃ Candidate Keys ⊃ Primary Key
Candidate Keys = Primary Key + Alternate Keys
```

### Super Key গণনা (গুরুত্বপূর্ণ সূত্র)

R(A, B, C, D) — মোট attribute n = 4

| অবস্থা                                           | Super key সংখ্যা                         |
| ------------------------------------------------ | ---------------------------------------- |
| শুধু একটি candidate key **A** (single attribute) | 2^(n−1) = 2³ = **8**                     |
| শুধু একটি candidate key **AB**                   | 2^(n−2) = 2² = **4**                     |
| Candidate keys **A** ও **B** (দুটি)              | 8 + 8 − 4 = **12** (Inclusion–Exclusion) |

**সর্বোচ্চ Candidate Key সংখ্যা:** n attribute-এর relation-এ সর্বোচ্চ **C(n, ⌊n/2⌋)**। n = 4 হলে C(4,2) = **6**।

🪤 **Traps:**

- Primary key **NULL হতে পারে না**; Foreign key **NULL হতে পারে** (যদি সেটি PK-এর অংশ না হয়)
- Foreign key **unique হওয়া জরুরি নয়**
- Primary key-তে **একাধিক attribute** থাকলে সেটি **Composite key**, তবে Primary Key সংখ্যা তখনও **একটি**
- সব Candidate Key ও Super Key নয়: **Super Key সবসময় Candidate Key নয়**, কিন্তু **Candidate Key সবসময় Super Key**
- Foreign key সাধারণত **referenced table-এর Primary Key (বা Unique/Candidate Key)**-কে refer করে ⚠️ (সরল পাঠ্যবইয়ে শুধু "Primary Key" লেখা থাকে; SQL-এ Unique key-ও refer করা যায়)

## 4.4 Integrity Constraints

| Constraint                       | বিবরণ                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------- |
| **Domain Constraint**            | Attribute-এর মান তার domain/data type-এর মধ্যে থাকতে হবে (NOT NULL, CHECK, data type) |
| **Key Constraint**               | Key-র মান unique হতে হবে (দুটি tuple-এর key এক নয়)                                   |
| **Entity Integrity**             | **Primary Key NULL হতে পারবে না**                                                     |
| **Referential Integrity**        | Foreign key-র মান হয় **referenced relation-এ আছে এমন মান**, নয়তো **NULL**           |
| **Semantic/Business Constraint** | Trigger/Assertion দিয়ে (যেমন balance ≥ 0)                                            |

### Referential Action (Foreign Key)

| Action                    | ফল                                 |
| ------------------------- | ---------------------------------- |
| **ON DELETE CASCADE**     | Parent মুছলে child row-ও মুছে যায় |
| **ON DELETE SET NULL**    | Child-এর FK NULL হয়               |
| **ON DELETE SET DEFAULT** | Child-এর FK default মান পায়       |
| **RESTRICT / NO ACTION**  | Child থাকলে parent মুছতে বাধা      |

### কোন Operation কোন Constraint ভাঙতে পারে

| Operation  | Domain | Key | Entity | Referential                       |
| ---------- | ------ | --- | ------ | --------------------------------- |
| **Insert** | ✅     | ✅  | ✅     | ✅ (referencing/child table-এ)    |
| **Delete** | ❌     | ❌  | ❌     | ✅ (referenced/parent table থেকে) |
| **Update** | ✅     | ✅  | ✅     | ✅                                |

🪤 **Trap:** Delete কেবল **Referential integrity** ভাঙতে পারে (এবং সেটাও referenced/parent table থেকে delete করলে)।

## 4.5 Quick Revision (Section 4)

- **Degree = columns, Cardinality = rows**
- PK = Unique + NOT NULL, প্রতি table-এ **একটি**
- FK = NULL/duplicate **চলে**
- Candidate Key = **Minimal** Super Key
- Super key সংখ্যা (একটি single-attribute CK): **2^(n−1)**

---

# Section 5: Relational Algebra

## 5.1 Introduction

**Relational Algebra** একটি **procedural query language**; relation নিয়ে কাজ করে এবং ফল হিসেবে **নতুন relation** দেয়। এর ফলাফল সবসময় **set**, তাই **duplicate থাকে না**।

## 5.2 Operators

### Fundamental (Basic) Operators

| Operator              | প্রতীক    | কাজ                                 |
| --------------------- | --------- | ----------------------------------- |
| **Select**            | σ (sigma) | **Row** ফিল্টার (শর্ত অনুযায়ী)     |
| **Project**           | π (pi)    | **Column** নির্বাচন (duplicate বাদ) |
| **Union**             | ∪         | উভয় relation-এর সব tuple           |
| **Set Difference**    | −         | R-এ আছে কিন্তু S-এ নেই              |
| **Cartesian Product** | ×         | সব tuple-জোড়ার সমন্বয়             |
| **Rename**            | ρ (rho)   | নাম বদল                             |

### Derived (Additional) Operators

**Intersection (∩), Join (⋈), Division (÷), Assignment (←), Outer Join, Aggregate (𝒢)**

🧠 **Trick:** মৌলিক ছয়টি = **S P U D C R** (Select, Project, Union, Difference, Cartesian, Rename)।
**Intersection** মৌলিক নয়: `R ∩ S = R − (R − S)`।

### Select ও Project

```
σ_(salary > 50000)(Employee)       -- শর্ত মেনে চলা row
π_(name, salary)(Employee)         -- শুধু name, salary column
π_(name)(σ_(dept='CSE')(Employee)) -- CSE dept-এর নামের তালিকা
```

- Select **commutative:** σ_c1(σ_c2(R)) = σ_c2(σ_c1(R))
- Project-এ ফল tuple সংখ্যা ≤ মূল relation-এর tuple সংখ্যা (duplicate সরে যায়)
- Select-এ **degree অপরিবর্তিত**, Project-এ **cardinality কমতে পারে**

## 5.3 Union Compatibility

Union, Intersection, Difference-এর জন্য দুটি relation-কে **Union-compatible** হতে হবে:

- **একই সংখ্যক attribute**
- **সংশ্লিষ্ট attribute-গুলোর domain সমান**
  (attribute-এর নাম একই হওয়া জরুরি নয়)

## 5.4 Join-এর ধরন

| Join                     | বিবরণ                                                            |
| ------------------------ | ---------------------------------------------------------------- |
| **Theta (θ) Join**       | R ⋈_θ S: যেকোনো শর্তে (<, >, =, ≠…)                              |
| **Equi Join**            | θ-তে শুধু **= **                                                 |
| **Natural Join (⋈)**     | **সমনাম attribute-এ equality**, ফলে common column **একবার** থাকে |
| **Left Outer Join (⟕)**  | বাম relation-এর সব tuple, না মিললে ডান দিকে NULL                 |
| **Right Outer Join (⟖)** | ডান relation-এর সব tuple                                         |
| **Full Outer Join (⟗)**  | উভয় দিকের সব tuple                                              |
| **Semi Join (⋉)**        | R-এর শুধু সেই tuple যাদের S-এ match আছে                          |

**মূল সম্পর্ক:** `R ⋈_θ S = σ_θ(R × S)` (Join = Select + Cartesian Product)

## 5.5 Tuple সংখ্যার সীমা (প্রায়ই আসে)

ধরো R-এ **m** টি tuple, S-এ **n** টি tuple:

| Operation           | ন্যূনতম           | সর্বোচ্চ  |
| ------------------- | ----------------- | --------- |
| **R × S**           | m × n (সর্বদা)    | m × n     |
| **R ∪ S**           | max(m, n)         | m + n     |
| **R ∩ S**           | 0                 | min(m, n) |
| **R − S**           | 0                 | m         |
| **σ(R)**            | 0                 | m         |
| **π(R)**            | 1 (R খালি না হলে) | m         |
| **R ⋈ S (Natural)** | 0                 | m × n     |

**R × S-এর degree = degree(R) + degree(S)**
**Natural Join-এর degree = degree(R) + degree(S) − (common attribute সংখ্যা)**

🪤 **Special case:** Natural join-এ common attribute যদি **S-এর Primary Key** এবং **R-এ Foreign Key (NOT NULL)** হয়, তাহলে ফলাফল tuple সংখ্যা = **ঠিক m (R-এর tuple সংখ্যা)**।

## 5.6 Division (÷)

**ব্যবহার:** "যে সব ... **সবগুলো**-র সাথে সম্পর্কিত" ধরনের query।
R(A, B) ÷ S(B) = সেই সব A, যারা **S-এর প্রতিটি B**-এর সাথে R-এ আছে।

**সূত্র:**

```
R ÷ S = π_A(R) − π_A( (π_A(R) × S) − R )
```

### ধাপে ধাপে উদাহরণ

**Takes(Student, Course):**

| Student | Course |
| ------- | ------ |
| S1      | C1     |
| S1      | C2     |
| S2      | C1     |
| S3      | C1     |
| S3      | C2     |
| S3      | C3     |

**Required(Course):** C1, C2

**Takes ÷ Required** = সেই student যারা **C1 ও C2 উভয়** নিয়েছে

- S1: {C1, C2} ✅
- S2: {C1} ❌ (C2 নেই)
- S3: {C1, C2, C3} ✅ (বাড়তি C3 সমস্যা নয়)

**ফল = {S1, S3}**

🪤 **Trap:** Division-এর ফলে **শুধু A (dividend-এর বাকি attribute)** থাকে, B থাকে না। Degree = degree(R) − degree(S)।

## 5.6a Relational Calculus (সংক্ষেপে)

- **Tuple Relational Calculus (TRC)** ও **Domain Relational Calculus (DRC)** — উভয়ই **declarative**
- Relational Algebra ও (safe) Relational Calculus **সমান প্রকাশক্ষমতা**; এই সমতাকে **Codd's Theorem** বলা হয় (সীমিত তথ্য সম্পর্কে সতর্ক: "Relational completeness" কথাটি এই অর্থে ব্যবহার হয়)।
- **SQL** মূল relational algebra-র চেয়ে বেশি শক্তিশালী (aggregate, ORDER BY, GROUP BY ইত্যাদি আছে)।

## 5.7 Quick Revision (Section 5)

- σ = **row**, π = **column**
- Join = **σ(R×S)**
- Union-compatible = **একই degree + compatible domain**
- Division = **"সবগুলো"** query
- মৌলিক ৬: **σ, π, ∪, −, ×, ρ**

---

# Section 6: SQL

## 6.1 Introduction

**SQL (Structured Query Language):** Relational database-এ data সংজ্ঞায়ন, পরিচালনা ও নিয়ন্ত্রণের standard **declarative** ভাষা। (**Case-insensitive** keywords; string value সাধারণত case-sensitive DBMS ভেদে ভিন্ন।)

## 6.2 SQL Command শ্রেণিবিভাগ

| শ্রেণি  | Command                               | মন্তব্য                                            |
| ------- | ------------------------------------- | -------------------------------------------------- |
| **DDL** | CREATE, ALTER, DROP, TRUNCATE, RENAME | Schema/structure পরিবর্তন; সাধারণত **auto-commit** |
| **DML** | INSERT, UPDATE, DELETE (এবং SELECT\*) | Data পরিবর্তন                                      |
| **DQL** | SELECT                                | ⚠️                                                 |
| **DCL** | GRANT, REVOKE                         | Permission                                         |
| **TCL** | COMMIT, ROLLBACK, SAVEPOINT           | Transaction                                        |

⚠️ **মতভেদ:** **SELECT** কোনো বইয়ে **DML**-এর অংশ, কোনো বইয়ে আলাদা **DQL**। MCQ-তে বিকল্পে DQL না থাকলে **DML** উত্তর ধরা নিরাপদ।
⚠️ **TRUNCATE:** বেশির ভাগ বইয়ে **DDL** (Oracle/MySQL-এ auto-commit, rollback হয় না)। তবে PostgreSQL/SQL Server-এ transaction-এর ভেতরে rollback করা যায়। MCQ-তে সাধারণ উত্তর: **DDL**, rollback করা **যায় না**।

### DELETE vs TRUNCATE vs DROP (খুবই গুরুত্বপূর্ণ)

| বিষয়         | DELETE                  | TRUNCATE                  | DROP                          |
| ------------- | ----------------------- | ------------------------- | ----------------------------- |
| শ্রেণি        | **DML**                 | **DDL**                   | **DDL**                       |
| কী মোছে       | নির্বাচিত বা সব **row** | **সব row**                | **পুরো table (structure সহ)** |
| WHERE ব্যবহার | **হ্যাঁ**               | **না**                    | না                            |
| Rollback      | সম্ভব                   | সাধারণত না (⚠️ DBMS ভেদে) | সাধারণত না                    |
| গতি           | ধীর (row-by-row log)    | দ্রুত                     | দ্রুত                         |
| Trigger       | চলে                     | চলে না                    | —                             |
| Structure     | থাকে                    | থাকে                      | **মুছে যায়**                 |

## 6.3 DDL উদাহরণ

```sql
CREATE TABLE Department (
    dept_id   INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Employee (
    emp_id   INT PRIMARY KEY,
    name     VARCHAR(50) NOT NULL,
    salary   DECIMAL(10,2) CHECK (salary >= 0),
    status   VARCHAR(10) DEFAULT 'ACTIVE',
    dept_id  INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
        ON DELETE SET NULL
);

ALTER TABLE Employee ADD email VARCHAR(80);
ALTER TABLE Employee DROP COLUMN email;
DROP TABLE Employee;
```

## 6.4 Constraints

| Constraint      | কাজ                   | NULL?          | সংখ্যা/table     |
| --------------- | --------------------- | -------------- | ---------------- |
| **NOT NULL**    | NULL নিষিদ্ধ          | ❌             | যত খুশি column-এ |
| **UNIQUE**      | Duplicate নিষিদ্ধ     | ✅ (DBMS ভেদে) | একাধিক           |
| **PRIMARY KEY** | UNIQUE + NOT NULL     | ❌             | **একটি**         |
| **FOREIGN KEY** | Referential integrity | ✅             | একাধিক           |
| **CHECK**       | শর্ত পূরণ বাধ্যতামূলক | —              | একাধিক           |
| **DEFAULT**     | মান না দিলে ডিফল্ট    | —              | —                |

## 6.5 DML উদাহরণ

```sql
INSERT INTO Employee (emp_id, name, salary, dept_id) VALUES (1, 'Rahim', 60000, 10);
UPDATE Employee SET salary = salary * 1.10 WHERE dept_id = 10;
DELETE FROM Employee WHERE emp_id = 1;
```

🪤 **Trap:** `UPDATE`/`DELETE`-এ **WHERE না দিলে সব row** প্রভাবিত হয়।

## 6.6 SELECT-এর গঠন ও Execution Order

```sql
SELECT   dept_id, AVG(salary) AS avg_sal
FROM     Employee
WHERE    status = 'ACTIVE'
GROUP BY dept_id
HAVING   AVG(salary) > 50000
ORDER BY avg_sal DESC;
```

**Logical Execution Order:**

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

🪤 **Trap:** `WHERE`-এ **alias** ব্যবহার করা যায় না (SELECT পরে চলে), কিন্তু `ORDER BY`-এ যায়।

### কিছু Operator

- **LIKE:** `%` = যেকোনো সংখ্যক অক্ষর, `_` = ঠিক **একটি** অক্ষর
- **BETWEEN a AND b:** উভয় প্রান্ত **inclusive**
- **IN, NOT IN, DISTINCT, ORDER BY (ডিফল্ট ASC)**
- **Set Operators:** UNION, INTERSECT, EXCEPT (Oracle-এ **MINUS**)

### UNION vs UNION ALL

| UNION               | UNION ALL          |
| ------------------- | ------------------ |
| Duplicate **বাদ**   | Duplicate **রাখে** |
| ধীর (sorting/dedup) | দ্রুত              |

## 6.7 Aggregate Functions

| Function                | কাজ                         | NULL আচরণ        |
| ----------------------- | --------------------------- | ---------------- |
| **COUNT(\*)**           | মোট row (NULL row সহ)       | গণনায় ধরে       |
| **COUNT(col)**          | NULL নয় এমন মান            | **NULL উপেক্ষা** |
| **COUNT(DISTINCT col)** | আলাদা non-NULL মান          | NULL উপেক্ষা     |
| **SUM, AVG, MIN, MAX**  | যোগ, গড়, ন্যূনতম, সর্বোচ্চ | **NULL উপেক্ষা** |

🪤 **Traps:**

- **COUNT(\*) ≠ COUNT(col)** যদি col-এ NULL থাকে
- **AVG(col)** = SUM(col) / **COUNT(col)** (NULL বাদ দিয়ে), COUNT(\*) দিয়ে নয়
- খালি set-এ: **COUNT = 0**, কিন্তু **SUM/AVG/MIN/MAX = NULL**
- **Aggregate function WHERE-এ চলে না**; শর্ত দিতে **HAVING** লাগে
- GROUP BY ছাড়া `SELECT dept_id, COUNT(*)` ভুল (aggregate ছাড়া column GROUP BY-তে থাকতে হবে)

### WHERE vs HAVING

| WHERE                                  | HAVING                                |
| -------------------------------------- | ------------------------------------- |
| **Row**-এ শর্ত, **grouping-এর আগে**    | **Group**-এ শর্ত, **grouping-এর পরে** |
| Aggregate function ব্যবহার করা যায় না | Aggregate function ব্যবহার করা যায়   |
| GROUP BY ছাড়াও চলে                    | সাধারণত GROUP BY-র সাথে               |

## 6.8 NULL এবং Three-Valued Logic

- NULL মানে **অজানা/অনুপস্থিত** (০ বা ফাঁকা string **নয়**)
- `col = NULL` কখনো সত্য হয় না → ব্যবহার করো **IS NULL / IS NOT NULL**
- তিন মান: **TRUE, FALSE, UNKNOWN**
- `NULL = NULL` → **UNKNOWN**; `NULL + 5` → **NULL**
- WHERE শুধু **TRUE** row রাখে (UNKNOWN বাদ)

🪤 **Big Trap:** `col NOT IN (subquery)` — subquery-র ফলে **NULL** থাকলে **কোনো row-ই ফেরত আসে না**। এ জন্য **NOT EXISTS** নিরাপদ।

## 6.9 Joins

ধরো:

**Emp**

| eid | name | did  |
| --- | ---- | ---- |
| 1   | A    | 10   |
| 2   | B    | 20   |
| 3   | C    | NULL |

**Dept**

| did | dname |
| --- | ----- |
| 10  | HR    |
| 20  | IT    |
| 30  | Sales |

| Join            | SQL                                  | ফল                                              |
| --------------- | ------------------------------------ | ----------------------------------------------- |
| **INNER**       | `Emp E JOIN Dept D ON E.did = D.did` | (A,HR), (B,IT) — **2 row**                      |
| **LEFT OUTER**  | `Emp E LEFT JOIN Dept D ON ...`      | + (C, NULL) — **3 row**                         |
| **RIGHT OUTER** | `Emp E RIGHT JOIN Dept D ON ...`     | + (NULL, Sales) — **3 row**                     |
| **FULL OUTER**  | `FULL JOIN`                          | (A,HR),(B,IT),(C,NULL),(NULL,Sales) — **4 row** |
| **CROSS**       | `CROSS JOIN`                         | 3 × 3 = **9 row**                               |
| **SELF**        | একই table-কে দু'বার alias দিয়ে      | যেমন employee–manager                           |
| **NATURAL**     | সমনাম column-এ স্বয়ংক্রিয় join     | Common column একবার                             |

🪤 **Traps:**

- NULL = NULL দিয়ে join মেলে **না** (C-র কোনো match নেই)
- **Cross join** = Cartesian product (m × n)
- `FULL OUTER JOIN` MySQL-এ সরাসরি নেই (UNION দিয়ে করতে হয়) ⚠️ DBMS-নির্ভর

## 6.10 Subquery

**Subquery (Nested Query):** অন্য query-র ভেতরের query।

| ধরন                              | বিবরণ                                                                               |
| -------------------------------- | ----------------------------------------------------------------------------------- |
| **Non-correlated (Independent)** | Inner query **একবারই** চলে, বাইরের query-র ওপর নির্ভর করে না                        |
| **Correlated**                   | Inner query বাইরের query-র **প্রতিটি row-র জন্য** চলে এবং বাইরের column ব্যবহার করে |

```sql
-- Non-correlated: গড়ের চেয়ে বেশি বেতন
SELECT name FROM Employee
WHERE salary > (SELECT AVG(salary) FROM Employee);

-- Correlated: নিজের dept-এর গড়ের চেয়ে বেশি
SELECT name FROM Employee e
WHERE salary > (SELECT AVG(salary) FROM Employee WHERE dept_id = e.dept_id);

-- EXISTS
SELECT dname FROM Dept d
WHERE EXISTS (SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id);
```

| Operator       | অর্থ                                  |
| -------------- | ------------------------------------- |
| **IN**         | তালিকার যেকোনো মানের সমান             |
| **ANY / SOME** | যেকোনো **একটির** সাথে শর্ত সত্য       |
| **ALL**        | **সবগুলোর** সাথে শর্ত সত্য            |
| **EXISTS**     | Subquery অন্তত **একটি row** দিলে TRUE |

- `> ANY (...)` = সবচেয়ে ছোট মানের চেয়ে বড়; `> ALL (...)` = সবচেয়ে বড় মানের চেয়ে বড়
- Scalar subquery = **একটি মান** ফেরত দেয়
- **Subquery-তে ORDER BY** সাধারণত অনুমোদিত নয় (TOP/LIMIT ছাড়া) ⚠️ DBMS ভেদে

## 6.11 Views

- **View:** এক বা একাধিক table থেকে প্রাপ্ত **virtual table** (শুধু query সংরক্ষিত, data নয়)
- সুবিধা: **Security**, জটিল query সরল করা, **Logical data independence**
- **CREATE VIEW v AS SELECT ...;**
- **Updatable view:** সাধারণত **একটি table** থেকে, **DISTINCT/GROUP BY/aggregate/join নেই** ও base table-এর NOT NULL column অন্তর্ভুক্ত
- **WITH CHECK OPTION:** view-র শর্ত ভাঙে এমন insert/update ঠেকায়
- **Materialized View:** ফলাফল **physically সংরক্ষিত** (data warehouse-এ কাজে লাগে)

| View                       | Materialized View           |
| -------------------------- | --------------------------- |
| Virtual, data সংরক্ষিত নয় | Data physically সংরক্ষিত    |
| প্রতিবার query চলে         | আগে থেকে গণনা, refresh লাগে |

## 6.12 Index

```sql
CREATE INDEX idx_emp_name ON Employee(name);
CREATE UNIQUE INDEX idx_email ON Employee(email);
DROP INDEX idx_emp_name;   -- সিনট্যাক্স DBMS ভেদে ভিন্ন
```

- **Index SELECT দ্রুত করে, কিন্তু INSERT/UPDATE/DELETE ধীর করে** এবং বাড়তি জায়গা নেয়
- **PRIMARY KEY ও UNIQUE** constraint সাধারণত স্বয়ংক্রিয়ভাবে index তৈরি করে
- বিস্তারিত (B-tree, B+ tree, Clustering ইত্যাদি) → **Part 2, Section 10**

## 6.13 DCL ও TCL

```sql
GRANT SELECT, INSERT ON Employee TO user1;
GRANT ALL PRIVILEGES ON Employee TO user2 WITH GRANT OPTION;
REVOKE INSERT ON Employee FROM user1;

COMMIT;
SAVEPOINT sp1;
ROLLBACK TO sp1;
ROLLBACK;
```

- **WITH GRANT OPTION:** প্রাপক অন্যকেও সেই অধিকার দিতে পারে
- **COMMIT** স্থায়ী করে; **ROLLBACK** শেষ commit পর্যন্ত ফিরিয়ে আনে

## 6.14 Common Confusions & Exam Traps (Section 6)

| 🪤 Trap                      | সঠিক ধারণা                                 |
| ---------------------------- | ------------------------------------------ |
| WHERE-এ aggregate ব্যবহার    | **ভুল**; HAVING ব্যবহার করো                |
| `= NULL`                     | **IS NULL** ব্যবহার করো                    |
| COUNT(\*) ও COUNT(col) সমান  | NULL থাকলে **ভিন্ন**                       |
| TRUNCATE-এ WHERE             | **চলে না**                                 |
| DELETE-এ structure মুছে যায় | **না**, শুধু row মোছে                      |
| PRIMARY KEY-তে NULL          | **নিষিদ্ধ**; UNIQUE-এ (DBMS ভেদে) NULL চলে |
| BETWEEN 10 AND 20            | **10 ও 20 উভয় অন্তর্ভুক্ত**               |
| UNION-এ duplicate থাকে       | **থাকে না** (UNION ALL-এ থাকে)             |
| View-তে data জমা থাকে        | **না** (materialized view ছাড়া)           |
| LIKE '\_a%'                  | দ্বিতীয় অক্ষর **a**                       |

## 6.15 Quick Revision (Section 6)

🧠 **DDL = Design** (CREATE, ALTER, DROP, TRUNCATE) | **DML = Data** (INSERT, UPDATE, DELETE) | **DCL = Control** (GRANT, REVOKE) | **TCL = Transaction** (COMMIT, ROLLBACK, SAVEPOINT)
🧠 **Order:** _"From Where Group Have Select Order"_ → FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY
🧠 **Join গণনা:** Inner ≤ Left/Right ≤ Full ≤ Cross (m × n) (সাধারণ ক্ষেত্রে)

- **WHERE = row filter (আগে)**, **HAVING = group filter (পরে)**
- **NOT IN + NULL = বিপদ**, **NOT EXISTS নিরাপদ**

---

## ✅ Part 1 শেষ

**Part 2-তে আসছে:** Functional Dependency ও Normalization, Transaction/ACID, Concurrency Control, Indexing ও Hashing, Backup/Recovery, Distributed DB/NoSQL/Data Warehouse, এবং **২০টি মানসম্মত MCQ** (Easy 30% / Medium 40% / Tricky 30%)।
