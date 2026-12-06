# BB AD (ICT) EXAM TWO — প্রশ্ন, সঠিক উত্তর ও ব্যাখ্যা

মোট প্রশ্ন: ৪০টি | বিষয়: DBMS ও SQL

## PDF-এর ভুল ও সমস্যাযুক্ত প্রশ্ন

আপলোড করা PDF-টি একটি **ফাঁকা কুইজ পেজ** (ANSWERED 0/40)। এতে কোনো উত্তর চিহ্নিত বা answer key নেই। তাই "PDF-এর ভুল উত্তর" দেখানোর সুযোগ নেই। নিচের টেবিলে যেসব প্রশ্নের **প্রশ্ন বা অপশনে ত্রুটি, অস্পষ্টতা বা মতভেদ** আছে সেগুলো দেওয়া হলো।

| প্রশ্ন | সমস্যা | এখানে চিহ্নিত উত্তর |
|---|---|---|
| ৪ | "frails security" অস্বাভাবিক ইংরেজি (সম্ভবত "frail" অর্থাৎ দুর্বল) | গ |
| ৬ | DBMS image, text, graph-ও রাখতে পারে | গ (Table) |
| ১০ | ক ও খ অসম্পূর্ণ সংজ্ঞা, আংশিক সত্য মনে হতে পারে | ঘ |
| ১৩ | "In this query" বলা হলেও এটি query নয়, relation schema | ঘ (ID) |
| ১৭ | WHERE ছাড়া DELETE-ও সব row মুছে structure রাখে | গ (TRUNCATE) |
| ১৮ | BCNF-এও transitive dependency থাকে না | গ (3NF) |
| ২৬ | Relational model-ও set theory-ভিত্তিক | ক (Network) |
| ২৯ | ক "Cartesian product" ও ঘ "Product" একই operation | ক |
| ৩১ | বাস্তব DBMS-এ ৫টি statement-ই চলে, কিন্তু "১–৫ সবগুলো" অপশন নেই | খ (সবচেয়ে গ্রহণযোগ্য) |
| ৩২ | LIKE ও BETWEEN অনেক documentation-এ logical operator | ঘ (পরীক্ষার প্রচলিত উত্তর), কঠোর অর্থে ক |
| ৩৫ | শুধু একটি instance দেখে key প্রমাণ করা যায় না, উত্তর নিয়ে মতভেদ আছে | খ |
| ৩৬ | Natural join-এ projection-ও লাগে | গ |
| ৩৭ | JOIN আসলে operation বা clause, আলাদা command নয় | গ |
| ৩৮ | নতুন notation-এ triangle-এর বদলে অন্য চিহ্নও ব্যবহৃত হয় | ঘ |
| ৪০ | Unstructured data-র জন্য আধুনিক পছন্দ BLOB/CLOB, যা অপশনে নেই | ক (RAW) |

## এক নজরে উত্তরমালা

| ১–১০ | ১১–২০ | ২১–৩০ | ৩১–৪০ |
|---|---|---|---|
| ১-গ | ১১-ঘ | ২১-খ | ৩১-খ ⚠️ |
| ২-ক | ১২-খ | ২২-ঘ | ৩২-ঘ ⚠️ |
| ৩-গ | ১৩-ঘ | ২৩-ক | ৩৩-ঘ |
| ৪-গ | ১৪-ক | ২৪-ক | ৩৪-ঘ |
| ৫-খ | ১৫-খ | ২৫-খ | ৩৫-খ ⚠️ |
| ৬-গ | ১৬-ঘ | ২৬-ক ⚠️ | ৩৬-গ |
| ৭-ঘ | ১৭-গ | ২৭-গ | ৩৭-গ |
| ৮-ঘ | ১৮-গ | ২৮-গ | ৩৮-ঘ |
| ৯-ক | ১৯-গ | ২৯-ক ⚠️ | ৩৯-খ |
| ১০-ঘ | ২০-খ | ৩০-ঘ | ৪০-ক ⚠️ |

---

### ১. What is the primary function of a Database Management System (DBMS)?

- ক. Managing software installation
- খ. Data processing
- **গ. Data storage and retrieval** ✅
- ঘ. Computer networking

**ব্যাখ্যা:** অর্থ: DBMS-এর প্রধান কাজ কী? DBMS হলো এমন software যা data সুসংগঠিতভাবে **সংরক্ষণ (store)** করে এবং প্রয়োজনে দ্রুত **পুনরুদ্ধার (retrieve)** করতে দেয়। Update, security, backup, concurrency control ইত্যাদি সব কাজ এই মূল কাজকে ঘিরে। উদাহরণ: MySQL-এ `INSERT` দিয়ে data রাখা হয়, `SELECT` দিয়ে আনা হয়।

**ভুল অপশন:**
- ক: Software installation-এর কাজ operating system বা package manager-এর।
- খ: Data processing একটি বড় ও সাধারণ ধারণা, যা যেকোনো application করতে পারে। এটি DBMS-এর সবচেয়ে নির্দিষ্ট সংজ্ঞা নয়।
- ঘ: Computer networking আলাদা বিষয় (router, protocol ইত্যাদি)।

---

### ২. Which of the following is NOT a characteristic of a DBMS?

- **ক. Data redundancy** ✅
- খ. Data integrity
- গ. Data security
- ঘ. Data independence

**ব্যাখ্যা:** অর্থ: কোনটি DBMS-এর বৈশিষ্ট্য নয়? **Data redundancy** মানে একই data অপ্রয়োজনে একাধিক জায়গায় রাখা। এটি পুরনো file system-এর সমস্যা। DBMS normalization-এর মাধ্যমে redundancy **কমায়**। উদাহরণ: প্রতিটি order-এর সাথে customer-এর ঠিকানা বারবার না রেখে আলাদা Customer table-এ একবার রাখা হয়।

**ভুল অপশন:**
- খ: Integrity মানে data-র সঠিকতা ও সামঞ্জস্য, যা constraint দিয়ে নিশ্চিত হয়।
- গ: Security আসে user, privilege, `GRANT`/`REVOKE` দিয়ে।
- ঘ: Data independence মানে এক স্তরের schema বদলালেও উপরের স্তর অক্ষত থাকা (physical ও logical independence)।

---

### ৩. Which of the following is NOT a component of DBMS?

- ক. Query Processor
- খ. Database Engine
- **গ. Database Table** ✅
- ঘ. Indexing Engine

**ব্যাখ্যা:** অর্থ: কোনটি DBMS-এর component নয়? DBMS-এর component হলো software-এর কার্যকরী অংশ, যেগুলো কোনো কাজ করে। **Table** হলো database-এর ভেতরে data রাখার একটি logical object, DBMS software-এর অংশ নয়।

**ভুল অপশন:**
- ক: Query Processor query parse, optimize ও execute করে।
- খ: Database (Storage) Engine data পড়া, লেখা ও transaction সামলায়।
- ঘ: Index তৈরি ও ব্যবস্থাপনার অংশ storage manager-এর ভেতরে থাকে।

---

### ৪. Which one is not true for DBMS?

- ক. DBMS ensures data accuracy
- খ. DBMS is designed to handle large volumes of data
- **গ. DBMS provides frails security** ✅
- ঘ. DBMS allows multiple users and applications

**ব্যাখ্যা:** অর্থ: DBMS সম্পর্কে কোনটি সত্য নয়? **Frail** মানে দুর্বল বা ভঙ্গুর। DBMS দুর্বল নয়, বরং শক্তিশালী security দেয়: authentication, authorization, view, encryption ও auditing।

⚠️ **নোট:** "frails security" ব্যাকরণগতভাবে অস্বাভাবিক। সঠিক রূপ হবে "frail security"। অর্থ থেকে উত্তর স্পষ্ট।

**ভুল অপশন:**
- ক: Constraint ও validation দিয়ে accuracy বজায় রাখা হয়, তাই বক্তব্যটি সত্য।
- খ: Index, partition ইত্যাদি দিয়ে বিপুল data সামলানো যায়, তাই সত্য।
- ঘ: Concurrency control-এর কারণে বহু user ও application একসাথে কাজ করতে পারে, তাই সত্য।

---

### ৫. ______ is a database management system which supports multiple users concurrently.

- ক. distributed database system
- **খ. multiuser database system** ✅
- গ. single-user database system
- ঘ. centralized database system

**ব্যাখ্যা:** অর্থ: যে DBMS একই সময়ে (concurrently) একাধিক user-কে সেবা দেয় তাকে কী বলে? User-সংখ্যার ভিত্তিতে DBMS দুই প্রকার: **single-user** ও **multiuser**। প্রশ্নের সংজ্ঞাটি সরাসরি multiuser-এর। উদাহরণ: Oracle, MySQL, PostgreSQL। এখানে locking বা MVCC দিয়ে concurrency নিয়ন্ত্রণ হয়।

**ভুল অপশন:**
- ক: Distributed system-এর ভিত্তি হলো data **একাধিক site-এ ছড়িয়ে থাকা**, user-সংখ্যা নয়।
- গ: Single-user-এ একবারে একজন কাজ করে।
- ঘ: Centralized system-এর ভিত্তি হলো data **এক জায়গায় থাকা**। এটি single-user বা multiuser দুটোই হতে পারে।

---

### ৬. In which of the following formats data is stored in the database management system?

- ক. Image
- খ. Text
- **গ. Table** ✅
- ঘ. Graph

**ব্যাখ্যা:** অর্থ: DBMS-এ data কোন format-এ রাখা হয়? সবচেয়ে প্রচলিত **Relational model**-এ data row (tuple) ও column (attribute) নিয়ে গঠিত **table (relation)** আকারে থাকে।

⚠️ **নোট:** প্রশ্নটি relational DBMS ধরে করা। Graph database (যেমন Neo4j) graph আকারে data রাখে, আর DBMS-এ image ও text-ও সংরক্ষণ করা যায়।

**ভুল অপশন:**
- ক, খ: Image ও text হলো data-র ধরন, সংগঠনের মূল কাঠামো নয়।
- ঘ: Graph শুধু graph database-এর কাঠামো।

---

### ৭. Which of the following is a component of the DBMS?

- ক. Data
- খ. Data Languages
- গ. Data Manager
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** অর্থ: কোনটি DBMS-এর component? প্রচলিত পাঠ্যবই অনুযায়ী DBMS environment-এর উপাদানের মধ্যে আছে:
- **Data:** যা সংরক্ষণ করা হয়।
- **Data Languages:** DDL (`CREATE`), DML (`INSERT`, `UPDATE`), DCL (`GRANT`), TCL (`COMMIT`)।
- **Data Manager:** database access ও storage নিয়ন্ত্রণকারী module।

তিনটিই উপাদান, তাই "সবগুলো"।

**ভুল অপশন:** ক, খ, গ আলাদাভাবে সঠিক হলেও অসম্পূর্ণ।

---

### ৮. The core components of an ER model are:

- ক. Entities
- খ. Attributes
- গ. Relationships
- **ঘ. All of the mentioned** ✅

**ব্যাখ্যা:** অর্থ: ER model-এর মূল উপাদান কী কী? **Peter Chen ১৯৭৬ সালে** Entity-Relationship model প্রস্তাব করেন।
- **Entity:** বাস্তব বস্তু বা ধারণা, যেমন Student। চিহ্ন: rectangle।
- **Attribute:** entity-র বৈশিষ্ট্য, যেমন name, id। চিহ্ন: ellipse।
- **Relationship:** entity-গুলোর সম্পর্ক, যেমন Student *enrolls in* Course। চিহ্ন: diamond।

**ভুল অপশন:** ক, খ, গ প্রত্যেকটি একটি করে উপাদান মাত্র।

---

### ৯. Which one is not a true statement?

- **ক. Attribute is a connection between entities** ✅
- খ. ER diagrams represent the E-R model in a database, making them easy to convert into relations
- গ. These diagrams serve the purpose of real-world modeling of objects
- ঘ. All of the above

**ব্যাখ্যা:** অর্থ: কোন বক্তব্যটি সত্য নয়? Entity-গুলোর মধ্যে সংযোগ হলো **Relationship**। **Attribute** হলো entity বা relationship-এর বৈশিষ্ট্য। তাই ক ভুল বক্তব্য।

**ভুল অপশন:**
- খ: সত্য বক্তব্য। ER diagram থেকে সহজে table তৈরি করা যায়।
- গ: সত্য বক্তব্য। ER diagram বাস্তব জগতের বস্তু model করে।
- ঘ: খ ও গ সত্য, তাই "সবগুলো অসত্য" হতে পারে না।

---

### ১০. Which statement is true?

- ক. A candidate Key is a set of attributes that can uniquely identify a tuple
- খ. A primary Key is a set of attributes that can uniquely identify a tuple in a relation
- গ. A super Key uniquely identifies each tuple and cannot have NULL values
- **ঘ. A Foreign Key is an attribute in one relation that refers to the primary key of another relation** ✅

**ব্যাখ্যা:** অর্থ: কোন বক্তব্যটি সত্য? **Foreign key** এমন attribute যা অন্য relation-এর primary key-কে reference করে referential integrity রক্ষা করে। উদাহরণ: `Employee.dept_id` → `Department.dept_id`।

Key-গুলোর সম্পর্ক:
- **Super key:** যে attribute set tuple-কে unique-ভাবে চেনায়।
- **Candidate key:** **minimal** super key।
- **Primary key:** নির্বাচিত candidate key, যা NULL হতে পারে না।

⚠️ **নোট:** ক ও খ আক্ষরিক অর্থে আংশিক সত্য মনে হতে পারে, কিন্তু ঘ-ই সবচেয়ে সম্পূর্ণ সংজ্ঞা। Foreign key একাধিক attribute নিয়েও হতে পারে, candidate (unique) key-কে বা একই table-কেও reference করতে পারে।

**ভুল অপশন:**
- ক: "Minimal" শর্তটি বাদ পড়েছে। এটি আসলে super key-র সংজ্ঞা।
- খ: Primary key যে নির্বাচিত **minimal** candidate key এবং NOT NULL, তা বলা হয়নি।
- গ: NULL না থাকার বাধ্যতা primary key-র (entity integrity)। যেকোনো super key-র সংজ্ঞায় এটি নেই।

---

### ১১. Which of the following is not an example of DBMS?

- ক. MySQL
- খ. Microsoft Access
- গ. IBM DB2
- **ঘ. Google** ✅

**ব্যাখ্যা:** অর্থ: কোনটি DBMS-এর উদাহরণ নয়? **Google** একটি প্রতিষ্ঠান ও search engine, DBMS নয়। (Google-এর Bigtable বা Spanner database আছে, কিন্তু "Google" নিজে নয়।)

**ভুল অপশন:**
- ক: MySQL একটি open-source RDBMS, বর্তমানে Oracle-এর মালিকানায়।
- খ: Microsoft Access একটি desktop DBMS।
- গ: IBM DB2 হলো IBM-এর RDBMS।

---

### ১২. Which of the following is not an integrity constraint?

- ক. Not null
- **খ. Positive** ✅
- গ. Unique
- ঘ. Check 'predicate'

**ব্যাখ্যা:** অর্থ: কোনটি integrity constraint নয়? SQL-এর standard constraint: `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`। **POSITIVE** নামে কোনো constraint নেই। ধনাত্মক মান বাধ্য করতে লিখতে হয়: `salary INT CHECK (salary > 0)`।

**ভুল অপশন:**
- ক: `NOT NULL` ফাঁকা মান আটকায়।
- গ: `UNIQUE` duplicate মান আটকায়।
- ঘ: `CHECK (predicate)` শর্ত পূরণ বাধ্যতামূলক করে।

---

### ১৩. Student(ID, name, dept name, tot_credit). In this query which attributes form the primary key?

- ক. Name
- খ. Dept
- গ. tot_credit
- **ঘ. ID** ✅

**ব্যাখ্যা:** অর্থ: এই relation-এ কোন attribute primary key? প্রতিটি student-এর **ID** অনন্য ও NOT NULL, তাই এটি primary key। উদাহরণটি Silberschatz-Korth-Sudarshan-এর *Database System Concepts* বইয়ের university schema-র মতো।

⚠️ **নোট:** "In this query" বলা হলেও এটি query নয়, একটি relation schema।

**ভুল অপশন:**
- ক: একই নামের একাধিক student থাকতে পারে।
- খ: এক department-এ বহু student থাকে।
- গ: বহু student-এর total credit সমান হতে পারে।

---

### ১৪. The ______ operation performs a set union of two 'similarly structured' tables.

- **ক. Union** ✅
- খ. Join
- গ. Product
- ঘ. Intersect

**ব্যাখ্যা:** অর্থ: "একই গঠনের" দুটি table-এর set union করে কোন operation? **Union (R ∪ S)** দুই relation-এর সব tuple একত্র করে এবং duplicate বাদ দেয়। শর্ত (**union compatibility**): (১) attribute সংখ্যা সমান, (২) সংশ্লিষ্ট attribute-এর domain মিল থাকতে হবে।

উদাহরণ: `SELECT id FROM A UNION SELECT id FROM B;`

**ভুল অপশন:**
- খ: Join সম্পর্কিত column-এর ভিত্তিতে row জোড়া দেয়।
- গ: Product প্রতিটি row-কে অন্য table-এর প্রতিটি row-এর সাথে জোড়ে।
- ঘ: Intersect শুধু **সাধারণ** tuple দেয়।

---

### ১৫. The ______ provides a set of operations that take one or more relations as input and return a relation as an output.

- ক. Schematic representation
- **খ. Relational algebra** ✅
- গ. Scheme diagram
- ঘ. Relation flow

**ব্যাখ্যা:** অর্থ: কোনটি এমন operation-সমষ্টি দেয় যা relation নিয়ে relation ফেরত দেয়? **Relational algebra** (E. F. Codd-এর relational model-এর অংশ, ১৯৭০-এর দশক)। মৌলিক operation: σ (select), π (project), ∪ (union), − (difference), × (product), ρ (rename)। Output-ও relation হওয়ায় operation একটির ভেতরে আরেকটি বসানো যায় (closure property)।

**ভুল অপশন:**
- ক: Schematic representation শুধু চিত্ররূপ।
- গ: Schema diagram table ও key-র কাঠামো দেখায়, কোনো operation দেয় না।
- ঘ: "Relation flow" কোনো প্রতিষ্ঠিত DBMS পরিভাষা নয়।

---

### ১৬. Which statement is not true for functional dependency?

- ক. A functional dependency is denoted as X -> Y
- খ. It is the foundation of database normalization
- গ. It describes a relationship between two sets
- **ঘ. A many-to-many relationship is a functional dependency** ✅

**ব্যাখ্যা:** অর্থ: Functional dependency (FD) সম্পর্কে কোনটি সত্য নয়? `X → Y` মানে X-এর প্রতিটি মানের জন্য Y-এর **ঠিক একটি** মান থাকে। অর্থাৎ সম্পর্কটি many-to-one বা one-to-one। **Many-to-many**-তে এক X-এর বহু Y থাকে, তাই তা FD নয়।

উদাহরণ: `student_id → name` একটি FD। কিন্তু student ও course-এর সম্পর্ক many-to-many, তাই `student_id → course_id` খাটে না।

**ভুল অপশন:**
- ক: সত্য, এটিই FD-র notation।
- খ: সত্য, 2NF, 3NF, BCNF সবই FD-ভিত্তিক।
- গ: সত্য, FD দুটি **attribute set**-এর সম্পর্ক।

---

### ১৭. In SQL, which command is used to remove all rows from a table but keep its structure?

- ক. DELETE
- খ. DROP
- **গ. TRUNCATE** ✅
- ঘ. REMOVE

**ব্যাখ্যা:** অর্থ: Table-এর structure রেখে সব row মুছতে কোন command? `TRUNCATE TABLE Student;` সব row একসাথে সরায়, কিন্তু column ও constraint অক্ষত থাকে।

| বিষয় | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| ধরন | DML | DDL | DDL |
| WHERE | চলে | চলে না | চলে না |
| Structure | থাকে | থাকে | মুছে যায় |
| গতি (সব row মুছতে) | তুলনামূলক ধীর | দ্রুত | পুরো table সরে যায় |

⚠️ **নোট:** `DELETE FROM Student;` (WHERE ছাড়া) করলেও সব row মুছে structure থাকে। তবে "সব row সরানো"-র জন্য নির্দিষ্ট command হিসেবে TRUNCATE-ই প্রত্যাশিত উত্তর। Rollback-এর আচরণ DBMS অনুযায়ী ভিন্ন।

**ভুল অপশন:**
- ক: DELETE মূলত শর্তসাপেক্ষে row মোছার command।
- খ: DROP table-এর structure-সহ সব মুছে দেয়।
- ঘ: `REMOVE` নামে table-এর row মোছার কোনো standard SQL command নেই।

---

### ১৮. Which normal form removes transitive dependency?

- ক. 1NF
- খ. 2NF
- **গ. 3NF** ✅
- ঘ. BCNF

**ব্যাখ্যা:** অর্থ: কোন normal form transitive dependency দূর করে? Transitive dependency: `A → B` এবং `B → C` হলে non-key C পরোক্ষভাবে key A-র উপর নির্ভরশীল। উদাহরণ: `emp_id → dept_id → dept_name`। সমাধান: `Department(dept_id, dept_name)` আলাদা table করা।

ক্রম:
- **1NF:** সব মান atomic।
- **2NF:** 1NF + partial dependency নেই।
- **3NF:** 2NF + non-prime attribute-এর transitive dependency নেই।
- **BCNF:** প্রতিটি non-trivial FD `X → Y`-তে X super key।

⚠️ **নোট:** BCNF 3NF-এর চেয়ে কঠোর, তাই এতেও transitive dependency থাকে না। তবে যে স্তরে এটি **প্রথম** দূর করা হয় তা 3NF।

**ভুল অপশন:**
- ক: 1NF শুধু repeating group বা multivalued মান সরায়।
- খ: 2NF partial dependency সরায়।
- ঘ: BCNF-এর বিশেষ লক্ষ্য প্রতিটি determinant-কে super key করা।

---

### ১৯. Which of the following ensures that transactions are processed reliably?

- ক. Normalization
- খ. Indexing
- **গ. ACID properties** ✅
- ঘ. Deadlock

**ব্যাখ্যা:** অর্থ: কোনটি transaction নির্ভরযোগ্যভাবে সম্পন্ন হওয়া নিশ্চিত করে?
- **A — Atomicity:** সব হবে, নয়তো কিছুই না।
- **C — Consistency:** database এক বৈধ অবস্থা থেকে আরেক বৈধ অবস্থায় যায়।
- **I — Isolation:** concurrent transaction পরস্পরকে বিঘ্নিত করে না।
- **D — Durability:** commit হওয়া পরিবর্তন crash-এর পরও থাকে।

উদাহরণ: ব্যাংকে টাকা transfer-এ debit হলে credit-ও হতে হবে, নাহলে rollback।

**ঘটনাক্রম:** Transaction ধারণা নিয়ে Jim Gray কাজ করেন। **ACID** শব্দটি **১৯৮৩ সালে** Theo Härder ও Andreas Reuter চালু করেন।

**ভুল অপশন:**
- ক: Normalization redundancy কমায়।
- খ: Indexing search দ্রুত করে।
- ঘ: Deadlock একটি সমস্যা, কোনো নিশ্চয়তা নয়।

---

### ২০. Which SQL clause is used to group rows that have the same values in specified columns?

- ক. ORDER BY
- **খ. GROUP BY** ✅
- গ. HAVING
- ঘ. DISTINCT

**ব্যাখ্যা:** অর্থ: নির্দিষ্ট column-এ একই মানের row-গুলোকে দলবদ্ধ করতে কোন clause? **GROUP BY**। সাধারণত aggregate function-এর সাথে ব্যবহৃত হয়।

```sql
SELECT dept, COUNT(*)
FROM Employee
GROUP BY dept
HAVING COUNT(*) > 5;
```

**ভুল অপশন:**
- ক: ORDER BY ফলাফল sort করে।
- গ: HAVING গঠিত group-এর উপর শর্ত দেয়, group তৈরি করা এর কাজ নয়।
- ঘ: DISTINCT duplicate row বাদ দেয়।

---

### ২১. In relational databases, what does a foreign key represent?

- ক. A unique identifier within the same table
- **খ. A reference to a primary key in another table** ✅
- গ. A composite key within the same table
- ঘ. A key that has NULL values

**ব্যাখ্যা:** অর্থ: Foreign key কী নির্দেশ করে? এটি অন্য table-এর primary key-র reference, যা **referential integrity** নিশ্চিত করে।

```sql
FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
```

Foreign key-র মান হয় referenced table-এ থাকতে হবে, নয়তো NULL হতে হবে (যদি অনুমোদিত হয়)। Self-referencing foreign key-ও সম্ভব, যেমন `manager_id` → একই table-এর `emp_id`।

**ভুল অপশন:**
- ক: এটি primary বা unique key-র বর্ণনা।
- গ: Composite key মানে একাধিক column মিলে গঠিত key।
- ঘ: NULL থাকা foreign key-র সংজ্ঞা নয়।

---

### ২২. Which of the following is NOT a valid SQL aggregate function?

- ক. SUM()
- খ. COUNT()
- গ. AVG()
- **ঘ. UPDATE()** ✅

**ব্যাখ্যা:** অর্থ: কোনটি SQL aggregate function নয়? Aggregate function অনেক row থেকে একটি মান দেয়: `SUM`, `COUNT`, `AVG`, `MIN`, `MAX`। **UPDATE** হলো data পরিবর্তনের DML statement।

উদাহরণ: `UPDATE Employee SET salary = salary + 1000;`

**ভুল অপশন:**
- ক: SUM() যোগফল দেয়।
- খ: COUNT() সংখ্যা গোনে।
- গ: AVG() গড় দেয়।

---

### ২৩. Deadlock in a database occurs when:

- **ক. Two transactions wait for each other's locked resources** ✅
- খ. A transaction runs indefinitely
- গ. Indexing fails in a database
- ঘ. Data is normalized incorrectly

**ব্যাখ্যা:** অর্থ: Database-এ deadlock কখন হয়? যখন দুই বা ততোধিক transaction চক্রাকারে একে অন্যের lock করা resource-এর জন্য অপেক্ষা করে।

| সময় | T1 | T2 |
|---|---|---|
| ১ | A lock করে | |
| ২ | | B lock করে |
| ৩ | B চায় (অপেক্ষা) | |
| ৪ | | A চায় (অপেক্ষা) |

Deadlock-এর চার শর্ত (Coffman conditions): mutual exclusion, hold and wait, no preemption, circular wait। DBMS **wait-for graph**-এ cycle খুঁজে একটি transaction rollback করে।

**ভুল অপশন:**
- খ: দীর্ঘ সময় চলা transaction মানেই deadlock নয়।
- গ: Index ব্যর্থতার সাথে deadlock-এর সংজ্ঞার সম্পর্ক নেই।
- ঘ: ভুল normalization anomaly তৈরি করে, deadlock-এর সংজ্ঞা এটি নয়।

---

### ২৪. Which of the following statements about indexes is TRUE?

- **ক. Index improves query performance but slows down updates/inserts** ✅
- খ. Indexes always decrease database size
- গ. Indexes remove duplicate rows
- ঘ. Indexes are used only for foreign keys

**ব্যাখ্যা:** অর্থ: Index সম্পর্কে কোনটি সত্য? Index (সাধারণত **B+ tree** বা hash) বইয়ের সূচিপত্রের মতো কাজ করে, ফলে search দ্রুত হয়। কিন্তু `INSERT`, `DELETE` বা indexed column `UPDATE` করলে index-ও হালনাগাদ করতে হয়, তাই write ধীর হয়।

উদাহরণ: `CREATE INDEX idx_name ON Employee(name);`

**ভুল অপশন:**
- খ: Index অতিরিক্ত জায়গা নেয়, তাই size বাড়ে।
- গ: Index row মোছে না। Unique index শুধু নতুন duplicate আটকায়।
- ঘ: যেকোনো উপযুক্ত column-এ index করা যায়।

---

### ২৫. What is the Cartesian product of two relations R(A,B) with 3 rows and S(C,D) with 4 rows?

- ক. 7
- **খ. 12** ✅
- গ. 16
- ঘ. 24

**ব্যাখ্যা:** অর্থ: R-এ ৩টি ও S-এ ৪টি row থাকলে Cartesian product-এ কয়টি row হবে? Cartesian product (R × S)-এ R-এর **প্রতিটি** row S-এর **প্রতিটি** row-এর সাথে জোড়া হয়।

**সমাধান:**

সূত্র:

|R × S| = |R| × |S|

degree(R × S) = degree(R) + degree(S)

ধাপ ১: R-এর row সংখ্যা

|R| = 3

ধাপ ২: S-এর row সংখ্যা

|S| = 4

ধাপ ৩: Product-এর row সংখ্যা

|R × S| = 3 × 4

|R × S| = 12

ধাপ ৪: Column সংখ্যা

degree = 2 + 2

degree = 4, অর্থাৎ (A, B, C, D)

**যাচাই:**

R-এর row: r1, r2, r3

S-এর row: s1, s2, s3, s4

r1 → (r1,s1), (r1,s2), (r1,s3), (r1,s4) = ৪টি

r2 → (r2,s1), (r2,s2), (r2,s3), (r2,s4) = ৪টি

r3 → (r3,s1), (r3,s2), (r3,s3), (r3,s4) = ৪টি

মোট = 4 + 4 + 4 = 12 ✔

SQLite-এ `CROSS JOIN` চালিয়েও ১২টি row ও ৪টি column পাওয়া গেছে।

**ভুল অপশন:**
- ক: 7 = 3 + 4, যোগ করা ভুল।
- গ: 16 = 4 × 4, ভুল row সংখ্যা ধরা।
- ঘ: 24 = 12 × 2, অতিরিক্ত গুণ।

---

### ২৬. SET concept is used in:

- **ক. Network Model** ✅
- খ. Hierarchical Model
- গ. Relational Model
- ঘ. None of these

**ব্যাখ্যা:** অর্থ: SET ধারণা কোথায় ব্যবহৃত হয়? **Network (CODASYL) model**-এ "set type" হলো একটি নির্দিষ্ট পরিভাষা ও construct। এটি এক **owner** record type ও **member** record type-এর মধ্যে one-to-many সম্পর্ক প্রকাশ করে। উদাহরণ: Department (owner) → Employee (member)।

**ঘটনাক্রম:** Charles Bachman network model-এর পথিকৃৎ (IDS, ১৯৬০-এর দশক)। **CODASYL** consortium ১৯৬৯ সালে এর specification প্রকাশ করে।

⚠️ **নোট:** Relational model-ও গাণিতিক **set theory**-র উপর প্রতিষ্ঠিত। কিন্তু MCQ-তে "SET concept" বলতে সাধারণত network model-এর set construct বোঝানো হয়। প্রশ্নকর্তা set theory বোঝালে গ নিয়ে বিতর্ক হতে পারে।

**ভুল অপশন:**
- খ: Hierarchical model-এ tree কাঠামোয় parent-child সম্পর্ক থাকে (যেমন IBM IMS)।
- গ: এখানে মূল construct হলো relation (table), "set type" নয়।
- ঘ: ক সঠিক হওয়ায় প্রযোজ্য নয়।

---

### ২৭. Relational Algebra is:

- ক. Data Definition Language
- খ. Meta Language
- **গ. Procedural Query Language** ✅
- ঘ. None of the above

**ব্যাখ্যা:** অর্থ: Relational algebra কী ধরনের ভাষা? এটি **procedural**: কী data চাই এবং **কীভাবে (কোন ক্রমে operation)** পেতে হবে, দুটোই বলতে হয়। উদাহরণ: π_name(σ_salary>50000(Employee)) — আগে select, পরে project।

বিপরীতে **Relational calculus** non-procedural (declarative): শুধু কী চাই তা বলা হয়।

**ভুল অপশন:**
- ক: DDL schema তৈরি ও পরিবর্তন করে (`CREATE`, `ALTER`)।
- খ: Meta language হলো অন্য ভাষা বর্ণনা করার ভাষা।
- ঘ: গ সঠিক।

---

### ২৮. Key to represent the relationship between tables is called:

- ক. Primary key
- খ. Secondary Key
- **গ. Foreign Key** ✅
- ঘ. None of these

**ব্যাখ্যা:** অর্থ: Table-গুলোর সম্পর্ক প্রকাশকারী key কোনটি? **Foreign key** এক table-কে অন্য table-এর key-র সাথে যুক্ত করে। উদাহরণ: `Orders.customer_id` → `Customer.customer_id`।

**ভুল অপশন:**
- ক: Primary key নিজ table-এর row চেনায়।
- খ: Secondary key সাধারণত search বা বিকল্প access-এর জন্য ব্যবহৃত হয়।
- ঘ: গ সঠিক।

---

### ২৯. ______ produces the relation that has attributes of R1 and R2.

- **ক. Cartesian product** ✅
- খ. Difference
- গ. Intersection
- ঘ. Product

**ব্যাখ্যা:** অর্থ: কোন operation-এর ফলে R1 ও R2 দুটিরই attribute থাকে? **Cartesian product (R1 × R2)**-এর ফলাফলে দুই relation-এর সব attribute পাশাপাশি থাকে। উদাহরণ: R1(A,B) × R2(C,D) = Result(A,B,C,D)।

⚠️ **নোট:** অপশনের ত্রুটি আছে। Relational algebra-তে **"Product" (ঘ) ও "Cartesian product" (ক) একই operation**। তাই ক ও ঘ দুটিই তাত্ত্বিকভাবে সঠিক। পূর্ণ নাম হিসেবে ক চিহ্নিত করা হলো, তবে ঘ-ও গ্রহণযোগ্য হওয়া উচিত।

**ভুল অপশন:**
- খ: Difference (R1 − R2)-এর ফলাফল union-compatible schema-তেই থাকে, দুই table-এর attribute জোড়া হয় না।
- গ: Intersection-ও একই schema রাখে, শুধু সাধারণ tuple দেয়।

---

### ৩০. Which of the following is a valid SQL type?

- ক. CHARACTER
- খ. NUMERIC
- গ. FLOAT
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** অর্থ: কোনটি বৈধ SQL data type? তিনটিই SQL standard-এর type:
- `CHARACTER(n)` বা `CHAR(n)`: নির্দিষ্ট দৈর্ঘ্যের string।
- `NUMERIC(p,s)`: নির্দিষ্ট precision ও scale-এর সংখ্যা।
- `FLOAT(p)`: আনুমানিক (floating point) সংখ্যা।

PostgreSQL 16-এ তিনটি type দিয়েই table তৈরি করা গেছে।

**ভুল অপশন:** ক, খ, গ আলাদাভাবে বৈধ হলেও অসম্পূর্ণ উত্তর।

---

### ৩১. Which of the following statements are syntactically valid SQL expressions? (1) SELECT NAME FROM EMPLOYEE; (2) SELECT * FROM EMPLOYEE WHERE SALARY = NULL; (3) SELECT * FROM EMPLOYEE WHERE NAME LIKE 'A%'; (4) SELECT * FROM EMPLOYEE WHERE SALARY BETWEEN 30000 AND 50000; (5) SELECT NULL FROM EMPLOYEE;

- ক. 1, 2, 3 and 4 only
- **খ. 1, 3, 4 and 5 only** ✅
- গ. 1, 2 and 5 only
- ঘ. 1, 3 and 5 only

**ব্যাখ্যা:** অর্থ: কোন statement-গুলো syntax অনুযায়ী বৈধ?
- (1) সাধারণ projection, বৈধ।
- (2) `SALARY = NULL`: বাস্তব DBMS-এ চলে, কিন্তু তুলনার ফল সবসময় **UNKNOWN**, তাই কোনো row আসে না। সঠিক রূপ `SALARY IS NULL`।
- (3) `LIKE 'A%'`: A দিয়ে শুরু নাম, বৈধ।
- (4) `BETWEEN 30000 AND 50000`: দুই প্রান্তসহ range, বৈধ।
- (5) `SELECT NULL`: প্রতিটি row-এর জন্য একটি NULL দেয়।

প্রশ্নকর্তা (2)-কে অবৈধ ধরেছেন বলে অপশন থেকে বোঝা যায়, কারণ NULL-এর সাথে `=` ব্যবহার ভুল পদ্ধতি।

⚠️ **নোট:** PostgreSQL 16 ও SQLite-এ পরীক্ষায় **(2)-সহ পাঁচটিই syntax error ছাড়া চলেছে**। (2) শুধু **যুক্তিগতভাবে** ভুল (০টি row)। অর্থাৎ বাস্তব DBMS অনুযায়ী সঠিক উত্তর হওয়া উচিত "১–৫ সবগুলো", যা অপশনে নেই। কঠোর ISO SQL ব্যাকরণে `NULL` literal কোথায় বসতে পারে তা আরও সীমিত, তাই প্রশ্নটি বিতর্কযোগ্য। প্রদত্ত অপশনের মধ্যে খ সবচেয়ে গ্রহণযোগ্য।

**ভুল অপশন:**
- ক: (5)-কে বাদ দিয়ে (2)-কে রাখা হয়েছে।
- গ: স্পষ্টভাবে বৈধ (3) ও (4) বাদ পড়েছে।
- ঘ: বৈধ (4) বাদ পড়েছে।

---

### ৩২. Which of the following is a comparison operator in SQL?

- ক. =
- খ. LIKE
- গ. BETWEEN
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** অর্থ: কোনটি SQL-এর comparison operator? ব্যাপক অর্থে WHERE clause-এ মান তুলনা করে এমন সবই comparison:
- `=`: সমান কি না।
- `LIKE`: pattern-এর সাথে মিল।
- `BETWEEN`: range-এর মধ্যে কি না (দুই প্রান্তসহ)।

পরীক্ষার প্রচলিত উত্তর হিসেবে "সবগুলো" চিহ্নিত করা হলো।

⚠️ **নোট:** শ্রেণিবিভাগে মতভেদ আছে। **Microsoft SQL Server documentation-এ LIKE ও BETWEEN "logical operators"-এর তালিকায়**, আর comparison operator হলো `=`, `<>`, `<`, `>` ইত্যাদি। সেই কঠোর অর্থে উত্তর **ক**। প্রশ্নের উৎস বা পাঠ্যবই কোন শ্রেণিবিভাগ মানে তা দেখে নেওয়া ভালো।

**ভুল অপশন:** ব্যাপক অর্থে ক, খ, গ একা অসম্পূর্ণ।

---

### ৩৩. A set of possible data values is called:

- ক. attribute
- খ. degree
- গ. tuple
- **ঘ. domain** ✅

**ব্যাখ্যা:** অর্থ: সম্ভাব্য data মানের সমষ্টিকে কী বলে? **Domain** হলো একটি attribute যে সব মান নিতে পারে তার সেট। উদাহরণ: `gender` attribute-এর domain {Male, Female, Other}; `marks`-এর domain ০ থেকে ১০০।

**ভুল অপশন:**
- ক: Attribute হলো column।
- খ: Degree হলো relation-এর attribute সংখ্যা।
- গ: Tuple হলো একটি row।

---

### ৩৪. A data dictionary is a special file that contains:

- ক. The name of all fields in all files
- খ. The width of all fields in all files
- গ. The data type of all fields in all files
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** অর্থ: Data dictionary-তে কী থাকে? Data dictionary (system catalog) হলো **metadata**, অর্থাৎ data সম্পর্কে data। এতে field-এর নাম, width, data type, constraint, table, index, user permission ইত্যাদি থাকে। উদাহরণ: MySQL-এর `information_schema`।

**ভুল অপশন:** ক, খ, গ প্রত্যেকটি metadata-র একটি অংশ মাত্র।

---

### ৩৫. An instance of relational schema R(A,B,C) has distinct values of A, including NULL values. Which one of the following is true?

- ক. A is a candidate key
- **খ. A is not a candidate key** ✅
- গ. A is a Primary Key
- ঘ. Both A and C

**ব্যাখ্যা:** অর্থ: R-এর একটি instance-এ A-র মানগুলো distinct, তবে NULL-ও আছে। কোনটি সত্য? যে তত্ত্বে key attribute-এ NULL অনুমোদিত নয়, সেখানে NULL থাকা A দিয়ে প্রতিটি tuple নিশ্চিতভাবে চেনা যায় না। তাই A-কে candidate key ধরা হয় না, primary key তো নয়ই। এছাড়া key হলো **schema-র বৈশিষ্ট্য**, একটি instance-এ মান distinct দেখলেই key প্রমাণ হয় না।

⚠️ **নোট:** এই প্রশ্নে মতভেদ আছে।
- Testbook-এর উত্তর: A candidate key **নয়** (খ)।
- GateOverflow-এ কেউ বলেছেন A candidate key **হতে পারে** (distinct, তবে NULL থাকায় primary key নয়)। আরেকজনের মতে শুধু instance দেখে কিছুই নিশ্চিত বলা যায় না।
- SQL-এ `UNIQUE` column-এ NULL রাখা যায়।

NULL-যুক্ত attribute candidate key হতে পারে না, এই প্রচলিত ধারণা ধরে খ চিহ্নিত করা হলো।

**ভুল অপশন:**
- ক: NULL থাকায় এবং কেবল instance থেকে key নিশ্চিত করা যায় না।
- গ: Primary key কখনো NULL হতে পারে না (entity integrity)। এটি নিশ্চিতভাবে ভুল।
- ঘ: ইংরেজি অক্ষরের ক্রমে "A and C" মানে সম্ভবত প্রথম ও তৃতীয় অপশন (ক ও গ)। গ ভুল হওয়ায় এটিও ভুল।

---

### ৩৬. The natural join is equal to:

- ক. Cartesian Product
- খ. Combination of Union and Cartesian product
- **গ. Combination of selection and Cartesian product** ✅
- ঘ. Combination of projection and Cartesian product

**ব্যাখ্যা:** অর্থ: Natural join কিসের সমতুল্য? Natural join তিন ধাপে হয়:
1. **Cartesian product** (R × S)
2. **Selection:** সাধারণ নামের attribute-গুলোর মান সমান এমন row বাছাই
3. **Projection:** duplicate column বাদ

সূত্র: R ⋈ S = π_L(σ_(R.d = S.d)(R × S))

⚠️ **নোট:** সম্পূর্ণ সংজ্ঞায় **projection-ও** লাগে। তবে join-এর মূল পরিচয় selection + Cartesian product, তাই অপশনগুলোর মধ্যে গ সঠিক।

**ভুল অপশন:**
- ক: শুধু product-এ মিল থাকা row বাছাই হয় না।
- খ: Union-এর কোনো ভূমিকা নেই।
- ঘ: Selection ছাড়া matching row পাওয়া যায় না।

---

### ৩৭. A data manipulation command that combines the records from one or more tables is called:

- ক. SELECT
- খ. PROJECT
- **গ. JOIN** ✅
- ঘ. PRODUCT

**ব্যাখ্যা:** অর্থ: এক বা একাধিক table-এর record একত্র করার data manipulation command কোনটি? **JOIN** সম্পর্কিত column-এর ভিত্তিতে record জোড়া দেয়। প্রকার: INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF।

```sql
SELECT e.name, d.dept_name
FROM Employee e
JOIN Department d ON e.dept_id = d.dept_id;
```

⚠️ **নোট:** SQL-এ JOIN আলাদা command নয়, `SELECT` statement-এর `FROM` অংশের একটি operation। "One or more tables" কথাটি self join-কেও অন্তর্ভুক্ত করে।

**ভুল অপশন:**
- ক: SELECT data তুলে আনে, record জোড়ার নির্দিষ্ট operation হলো JOIN।
- খ: PROJECT নির্দিষ্ট column বাছাই করে।
- ঘ: PRODUCT শর্ত ছাড়া সব সম্ভাব্য জোড়া বানায়।

---

### ৩৮. In E-R diagram generalisation is represented by:

- ক. Ellipse
- খ. Dashed ellipse
- গ. Rectangle
- **ঘ. Triangle** ✅

**ব্যাখ্যা:** অর্থ: ER diagram-এ generalization কোন চিহ্নে দেখানো হয়? প্রচলিত notation-এ **ISA লেখা triangle** দিয়ে। Generalization হলো bottom-up পদ্ধতি: কয়েকটি entity-র সাধারণ বৈশিষ্ট্য নিয়ে একটি উচ্চতর entity তৈরি। উদাহরণ: Car ও Truck → Vehicle। এর বিপরীত **specialization** (top-down)।

⚠️ **নোট:** কিছু আধুনিক বইয়ে hollow arrow, আর EER notation-এ circle ব্যবহৃত হয়। MCQ-তে প্রত্যাশিত উত্তর triangle।

**ভুল অপশন:**
- ক: Ellipse = attribute।
- খ: Dashed ellipse = derived attribute।
- গ: Rectangle = entity set।

---

### ৩৯. A table joined with itself is called:

- ক. Join
- **খ. Self Join** ✅
- গ. Outer Join
- ঘ. Equal Join

**ব্যাখ্যা:** অর্থ: কোনো table নিজের সাথে join হলে তাকে কী বলে? **Self join**। দুটি ভিন্ন alias ব্যবহার করতে হয়।

```sql
SELECT e.name AS employee, m.name AS manager
FROM Employee e
JOIN Employee m ON e.manager_id = m.emp_id;
```

**ভুল অপশন:**
- ক: Join সাধারণ নাম, নির্দিষ্ট নয়।
- গ: Outer join মিল না থাকা row-ও রাখে।
- ঘ: Equi join `=` শর্তভিত্তিক join, একই table হওয়া শর্ত নয়।

---

### ৪০. ______ data type can store unstructured data.

- **ক. RAW** ✅
- খ. CHAR
- গ. NUMERIC
- ঘ. VARCHAR

**ব্যাখ্যা:** অর্থ: কোন data type unstructured data রাখতে পারে? Oracle-এর **RAW** type **raw binary data** রাখে, যার byte-গুলো Oracle text হিসেবে ব্যাখ্যা করে না। তাই অপশনগুলোর মধ্যে এটিই উপযুক্ত। Syntax: `RAW(size)`। সর্বোচ্চ size 2000 byte (`STANDARD`) বা 32767 byte (`EXTENDED`)।

⚠️ **নোট:** বড় unstructured data (ছবি, video, document)-র জন্য আধুনিক পছন্দ **BLOB / CLOB**, যা অপশনে নেই। RAW মূলত Oracle-নির্দিষ্ট ও ছোট আকারের binary data-র জন্য।

**ভুল অপশন:**
- খ: CHAR নির্দিষ্ট দৈর্ঘ্যের character data।
- গ: NUMERIC কেবল সংখ্যা।
- ঘ: VARCHAR পরিবর্তনশীল দৈর্ঘ্যের character data। Binary data-র জন্য নয়।

---

## যাচাইয়ের উৎস

- প্রশ্ন ২৫, ৩১: SQLite-এ query চালানো হয়েছে। প্রশ্ন ৩০, ৩১: PostgreSQL 16-এ চালানো হয়েছে।
- প্রশ্ন ২৬: [Network model — Wikipedia](https://en.wikipedia.org/wiki/Network_model)
- প্রশ্ন ৩২: [Logical Operators — Microsoft Learn](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/logical-operators-transact-sql)
- প্রশ্ন ৩৫: [Testbook](https://testbook.com/question-answer/an-instance-of-relational-schema-ra-b-c-has-di--600050c06de0c3052d6ba5be), [GateOverflow](https://gateoverflow.in/351586/Nielit-scientist-b-2020-november-96)
- প্রশ্ন ৪০: [Oracle Data Types](https://docs.oracle.com/en/database/oracle/oracle-database/18/sqlqr/Data-Types.html)
- বাকি প্রশ্নগুলো DBMS-এর প্রতিষ্ঠিত পাঠ্যবইয়ের ধারণা অনুযায়ী যাচাই করা, এগুলোর জন্য আলাদা web search করা হয়নি।
