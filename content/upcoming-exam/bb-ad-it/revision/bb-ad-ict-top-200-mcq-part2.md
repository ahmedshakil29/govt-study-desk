# BB AD (ICT) – Top 200 MCQ (Part 2: 51–100)

**বিষয়:** Operating System, DBMS, Computer Architecture

---

## Operating System

### 51. Segmentation divides memory into

- A. Equal sectors
- **B. Variable-size logical units** ✅
- C. Cache lines
- D. Fixed-size frames

**ব্যাখ্যা:** Code, stack, data ইত্যাদি logical ভাগ।

---

### 52. What is the purpose of the TLB?

- A. Detect deadlock
- B. Schedule processes
- **C. Speed up address translation** ✅
- D. Store the whole page table on disk

**ব্যাখ্যা:** TLB সাম্প্রতিক page-frame mapping cache করে রাখে।

---

### 53. With a page size of 1 KB, logical address 3000 lies in which page and offset?

- **A. Page 2, offset 952** ✅
- B. Page 1, offset 976
- C. Page 2, offset 1000
- D. Page 3, offset 0

**ব্যাখ্যা:** 3000 = 2×1024 + 952।

---

### 54. Virtual memory is commonly implemented using

- A. Spooling
- B. Defragmentation
- **C. Demand paging** ✅
- D. Polling

**ব্যাখ্যা:** দরকার হলেই page RAM-এ আনা হয়।

---

### 55. Excessive paging that reduces CPU utilization is called

- A. Swapping
- B. Spooling
- C. Starvation
- **D. Thrashing** ✅

**ব্যাখ্যা:** Process কাজের চেয়ে page fault সামলাতেই ব্যস্ত থাকে।

---

### 56. Belady's anomaly can occur in

- **A. FIFO** ✅
- B. LFU with stack property
- C. LRU
- D. Optimal

**ব্যাখ্যা:** FIFO-তে frame বাড়লেও page fault বাড়তে পারে।

---

### 57. Which page replacement algorithm gives the lowest page fault rate but is impractical?

- A. LRU
- **B. Optimal** ✅
- C. Clock
- D. FIFO

**ব্যাখ্যা:** ভবিষ্যতের reference আগে থেকে জানা সম্ভব নয়।

---

### 58. Reference string 1,2,3,1,4 with 3 initially empty frames under LRU causes how many page faults?

- A. 2
- B. 5
- C. 3
- **D. 4** ✅

**ব্যাখ্যা:** 1,2,3 fault; 1 hit; 4 fault (2 বের হয়)।

---

### 59. Which RAID level provides striping without redundancy?

- A. RAID 1
- B. RAID 6
- **C. RAID 0** ✅
- D. RAID 5

**ব্যাখ্যা:** একটি disk নষ্ট হলেই সব data যায়।

---

### 60. What is the minimum number of disks for RAID 5?

- A. 4
- B. 5
- C. 2
- **D. 3** ✅

**ব্যাখ্যা:** Data ও parity সব disk-এ ছড়ানো থাকে।

---

### 61. Which RAID level tolerates any two simultaneous disk failures?

- **A. RAID 6** ✅
- B. RAID 3
- C. RAID 5
- D. RAID 0

**ব্যাখ্যা:** RAID 6 double parity ব্যবহার করে।

---

### 62. Five 2 TB disks in RAID 5 give how much usable capacity?

- A. 10 TB
- **B. 8 TB** ✅
- C. 5 TB
- D. 6 TB

**ব্যাখ্যা:** (n−1) × size = 4 × 2 = 8 TB।

---

### 63. Which disk scheduling algorithm is also known as the elevator algorithm?

- **A. SCAN** ✅
- B. SSTF
- C. FCFS
- D. Random

**ব্যাখ্যা:** Head এক দিকে যেতে যেতে সেবা দেয়, তারপর ফেরে।

---

### 64. Which Linux command changes file permissions?

- A. grep
- B. ls
- **C. chmod** ✅
- D. chown

**ব্যাখ্যা:** chmod 755 file = owner rwx, অন্যরা r-x।

**ভুল অপশন:** chown ownership বদলায়।

---

### 65. The core part of an operating system is the

- A. Compiler
- B. GUI
- **C. Kernel** ✅
- D. Shell

**ব্যাখ্যা:** Kernel সরাসরি hardware ও resource নিয়ন্ত্রণ করে।

---

## DBMS

### 66. A minimal super key is called a

- A. Foreign key
- B. Surrogate key
- C. Composite key
- **D. Candidate key** ✅

**ব্যাখ্যা:** যার কোনো attribute বাদ দিলে uniqueness থাকে না।

---

### 67. Which constraint does a primary key enforce?

- A. NOT NULL only
- B. Referential only
- C. Unique but nullable
- **D. Unique and NOT NULL** ✅

**ব্যাখ্যা:** Primary key দিয়ে প্রতিটি row আলাদা চেনা যায়।

---

### 68. A foreign key is used to maintain

- **A. Referential integrity** ✅
- B. Atomicity
- C. Domain integrity only
- D. Indexing

**ব্যাখ্যা:** অন্য table-এ না থাকা মান insert আটকায়।

---

### 69. Which normal form requires atomic values?

- A. BCNF
- **B. 1NF** ✅
- C. 2NF
- D. 3NF

**ব্যাখ্যা:** এক cell-এ একাধিক মান থাকবে না।

---

### 70. 2NF removes

- A. Transitive dependency
- **B. Partial dependency** ✅
- C. Multivalued dependency
- D. Join dependency

**ব্যাখ্যা:** Non-key attribute পুরো candidate key-র উপর নির্ভর করবে।

---

### 71. 3NF removes

- **A. Transitive dependency** ✅
- B. Multivalued dependency
- C. Partial dependency only
- D. Repeating groups only

**ব্যাখ্যা:** Non-key থেকে non-key নির্ভরতা বাদ যায়।

---

### 72. In BCNF, for every non-trivial functional dependency X → Y, X must be a

- A. Prime attribute
- B. Non-key attribute
- **C. Super key** ✅
- D. Foreign key

**ব্যাখ্যা:** BCNF হলো 3NF-এর কড়া রূপ।

---

### 73. Which command removes all rows and is classified as DDL?

- A. REVOKE
- B. UPDATE
- C. DELETE
- **D. TRUNCATE** ✅

**ব্যাখ্যা:** TRUNCATE দ্রুত সব row মুছে, structure থাকে।

⚠️ **নোট:** DROP-ও DDL, তবে সেটি পুরো table মুছে ফেলে।

---

### 74. Which clause filters groups?

- **A. HAVING** ✅
- B. DISTINCT
- C. ORDER BY
- D. WHERE

**ব্যাখ্যা:** GROUP BY-এর পরে aggregate condition দিতে HAVING।

---

### 75. Which JOIN returns all rows from the left table?

- A. SELF JOIN
- B. RIGHT OUTER JOIN
- **C. LEFT OUTER JOIN** ✅
- D. INNER JOIN

**ব্যাখ্যা:** Match না থাকলে ডানের column NULL হয়।

---

### 76. Table A has 4 rows and table B has 5 rows. A CROSS JOIN returns

- **A. 20 rows** ✅
- B. 5 rows
- C. 9 rows
- D. 4 rows

**ব্যাখ্যা:** Cartesian product = 4 × 5।

---

### 77. Which operator is used to test for a missing value?

- A. = NULL
- **B. IS NULL** ✅
- C. == NULL
- D. LIKE NULL

**ব্যাখ্যা:** NULL-এর সাথে = তুলনা করলে ফল UNKNOWN হয়।

---

### 78. What does COUNT(column) ignore?

- A. Negative values
- B. Duplicate values
- C. Zero values
- **D. NULL values** ✅

**ব্যাখ্যা:** COUNT(*) সব row গোনে, COUNT(column) NULL বাদ দেয়।

---

### 79. A subquery that references a column of the outer query is a

- A. Nested trigger
- **B. Correlated subquery** ✅
- C. Scalar view
- D. Cross query

**ব্যাখ্যা:** Logically outer query-র প্রতি row-এর জন্য চলে।

---

### 80. Which pattern matches names starting with 'R' in SQL?

- A. LIKE '_R'
- B. = 'R*'
- **C. LIKE 'R%'** ✅
- D. LIKE '%R'

**ব্যাখ্যা:** % যেকোনো সংখ্যক character, _ একটি character।

---

### 81. Which ACID property means all or nothing?

- A. Consistency
- **B. Atomicity** ✅
- C. Durability
- D. Isolation

**ব্যাখ্যা:** Transaction অর্ধেক অবস্থায় থাকবে না।

---

### 82. Which property ensures committed data survives a crash?

- A. Atomicity
- B. Isolation
- **C. Durability** ✅
- D. Consistency

**ব্যাখ্যা:** Log ও stable storage দিয়ে নিশ্চিত করা হয়।

---

### 83. Reading uncommitted data of another transaction is called

- A. Lost update
- B. Phantom read
- C. Non-repeatable read
- **D. Dirty read** ✅

**ব্যাখ্যা:** অন্য transaction rollback করলে পড়া data ভুল হয়।

---

### 84. Which is the highest standard SQL isolation level?

- A. Read uncommitted
- B. Read committed
- **C. Serializable** ✅
- D. Repeatable read

**ব্যাখ্যা:** Transaction যেন একটার পর একটা চলেছে এমন ফল দেয়।

---

### 85. Two-phase locking guarantees

- A. Durability
- **B. Conflict serializability** ✅
- C. Freedom from deadlock
- D. No starvation

**ব্যাখ্যা:** Growing phase-এর পর shrinking phase।

**ভুল অপশন:** 2PL-এ deadlock হতে পারে।

---

### 86. Which command permanently saves a transaction?

- **A. COMMIT** ✅
- B. SAVEPOINT
- C. GRANT
- D. ROLLBACK

**ব্যাখ্যা:** COMMIT-এর পর সাধারণ ROLLBACK আর কাজ করে না।

---

### 87. Which command gives privileges to a user?

- A. REVOKE
- B. ALTER
- C. ALLOW
- **D. GRANT** ✅

**ব্যাখ্যা:** GRANT ও REVOKE হলো DCL।

---

### 88. How many clustered indexes can a table have?

- **A. One** ✅
- B. Zero only
- C. Two
- D. Unlimited

**ব্যাখ্যা:** Data-র physical/logical ক্রম একটিই হতে পারে।

---

### 89. Which index structure is best for range queries?

- A. Hash index
- **B. B+ tree** ✅
- C. Heap file
- D. Bitmap of one row

**ব্যাখ্যা:** Leaf node sorted ও linked থাকে।

---

### 90. A virtual table based on a query result is a

- A. Cursor
- B. Index
- **C. View** ✅
- D. Trigger

**ব্যাখ্যা:** সাধারণ view আলাদা data রাখে না।

⚠️ **নোট:** Materialized view data সংরক্ষণ করে।

---

### 91. Which object executes automatically in response to INSERT, UPDATE or DELETE?

- A. Stored procedure
- **B. Trigger** ✅
- C. Index
- D. View

**ব্যাখ্যা:** Audit log রাখতে খুব ব্যবহৃত।

---

### 92. Which is an advantage of a stored procedure?

- **A. Reusability and reduced network traffic** ✅
- B. Automatic backup
- C. It removes the need for keys
- D. It replaces the DBMS

**ব্যাখ্যা:** Server-এ রাখা logic নাম ধরে call করা যায়।

---

### 93. In an ER diagram, a relationship is represented by a

- A. Triangle only
- B. Ellipse
- C. Rectangle
- **D. Diamond** ✅

**ব্যাখ্যা:** Rectangle = entity, Ellipse = attribute।

---

### 94. The overall logical design of a database is called its

- A. Tuple
- B. Domain
- **C. Schema** ✅
- D. Instance

**ব্যাখ্যা:** কোনো মুহূর্তের data হলো instance।

---

### 95. A row in a relational table is also called a

- **A. Tuple** ✅
- B. Degree
- C. Attribute
- D. Domain

**ব্যাখ্যা:** Row = tuple, column = attribute।

**ভুল অপশন:** Degree হলো column সংখ্যা; row সংখ্যা হলো cardinality।

---

## Computer Architecture

### 96. Which register holds the address of the next instruction?

- A. Instruction Register
- B. Accumulator
- C. MDR
- **D. Program Counter** ✅

**ব্যাখ্যা:** Fetch-এর পর PC বাড়ে।

---

### 97. Which register holds the instruction currently being executed?

- A. SP
- B. PC
- C. MAR
- **D. IR** ✅

**ব্যাখ্যা:** Instruction Register decode-এর জন্য instruction ধরে।

---

### 98. MAR is used to hold

- A. The opcode only
- **B. A memory address** ✅
- C. A status flag
- D. The ALU result

**ব্যাখ্যা:** CPU যে address-এ read/write করবে তা থাকে।

---

### 99. Which unit performs arithmetic and logical operations?

- A. Control Unit
- B. DMA controller
- **C. ALU** ✅
- D. Cache

**ব্যাখ্যা:** Control Unit নির্দেশ দেয়, ALU হিসাব করে।

---

### 100. Which is a typical feature of RISC?

- A. Heavy microprogramming
- B. Variable-length complex instructions
- C. Many complex addressing modes
- **D. Load/store architecture** ✅

**ব্যাখ্যা:** Memory access শুধু load ও store দিয়ে।

---
