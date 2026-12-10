# BB AD (ICT) – Final Short Revision (Part 1)

**Networking · Operating System · DBMS · Computer Architecture**

> 🔥 চিহ্ন = Exam Fact। পরীক্ষার আগের রাতে অন্তত এগুলো দেখে যান।

---

# ১. Networking

## 1.1 OSI & TCP/IP Model

**Definition:** *OSI is a 7-layer reference model that describes how data travels between two systems over a network.*
অর্থাৎ এক computer থেকে আরেক computer-এ data যাওয়ার কাজকে ৭টি ধাপে ভাগ করা হয়েছে।

| # | OSI Layer | কাজ | PDU | Device / Protocol |
|---|---|---|---|---|
| 7 | Application | User-কে network service | Data | HTTP, DNS, SMTP |
| 6 | Presentation | Format, encryption, compression | Data | JPEG, ASCII |
| 5 | Session | Session শুরু, চালু রাখা, শেষ | Data | RPC, NetBIOS |
| 4 | Transport | End-to-end delivery, port | Segment / Datagram | TCP, UDP |
| 3 | Network | Logical (IP) address, routing | Packet | Router, IP, ICMP |
| 2 | Data Link | MAC address, framing, error detection | Frame | Switch, Bridge |
| 1 | Physical | Bit পাঠানো | Bit | Hub, Repeater, Cable |

**TCP/IP Model (4 layer):** Application (OSI 5+6+7) → Transport → Internet (OSI 3) → Network Access (OSI 1+2)

**উদাহরণ:** চিঠি পাঠানো। আপনি চিঠি লিখলেন (Application), খামে ভরলেন (Transport), ঠিকানা দিলেন (Network), পোস্টম্যান নিয়ে গেল (Physical)।

> 🔥 নিচ থেকে মনে রাখুন: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way
> 🔥 Router = Layer 3, Switch = Layer 2, Hub = Layer 1

## 1.2 Subnetting

**Definition:** *Subnetting is dividing one large network into smaller logical networks.*
উদাহরণ: ব্যাংকের HR, IT ও Accounts বিভাগের জন্য আলাদা ছোট network।

**Formula**
- Subnet সংখ্যা = 2^(ধার নেওয়া bit)
- Usable host = 2^(host bit) − 2
- Block size = 256 − Subnet mask-এর interesting octet

| CIDR | Mask | Usable Host |
|---|---|---|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

**Solved:** `192.168.10.100/26`
Block size = 64 → block: 0, 64, 128, 192। 100 পড়ে 64-এর block-এ।
Network = `.64`, Broadcast = `.127`, Host range = `.65 – .126`

> 🔥 Private IP: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
> 🔥 Loopback `127.0.0.1` · APIPA `169.254.0.0/16` · IPv4 = 32 bit, IPv6 = 128 bit, MAC = 48 bit

## 1.3 Different Protocols

**Definition:** *A protocol is a set of rules for communication between devices.* যেমন কথা বলার জন্য একটি common ভাষা।

| Protocol | Port | কাজ |
|---|---|---|
| FTP | 20 (data), 21 (control) | File transfer |
| SSH | 22 | Secure remote login |
| Telnet | 23 | Insecure remote login |
| SMTP | 25 | Email পাঠানো |
| DNS | 53 | Domain name → IP |
| DHCP | 67, 68 | Automatic IP দেওয়া |
| HTTP / HTTPS | 80 / 443 | Web |
| POP3 / IMAP | 110 / 143 | Email গ্রহণ |
| SNMP | 161 | Network monitoring |

- **ARP:** IP → MAC · **RARP:** MAC → IP
- **ICMP:** error message, `ping`
- **TCP vs UDP:** TCP reliable ও connection-oriented (fund transfer)। UDP দ্রুত কিন্তু guarantee নেই (live video)।

> 🔥 TCP 3-way handshake: **SYN → SYN-ACK → ACK**
> 🔥 DHCP process: **DORA** (Discover, Offer, Request, Acknowledge)

## 1.4 CRC (Cyclic Redundancy Check)

**Definition:** *CRC is an error detection method based on modulo-2 (XOR) division.*

**নিয়ম:** Generator n bit হলে data-র শেষে (n−1) টি 0 যোগ করুন → XOR division → remainder-ই CRC।

**Solved:** Data = `100100`, Generator = `1101`
- Data + 000 = `100100000`
- XOR division করলে remainder = `001`
- পাঠানো codeword = `100100001`

Receiver আবার ভাগ করে। Remainder 0 হলে error ধরা পড়েনি।

> 🔥 CRC শুধু **detect** করে, correct করে না। Ethernet-এ CRC-32 ব্যবহৃত হয়।

## 1.5 Hamming Code

**Definition:** *Hamming code is an error-correcting code that can detect and correct a single-bit error.*

**Parity bit সংখ্যা:** `2^r ≥ m + r + 1` (m = data bit)। Parity বসে position 1, 2, 4, 8-এ।

**Solved (even parity):** Data = `1011` → position 3, 5, 6, 7
- P1 (1,3,5,7) = 0
- P2 (2,3,6,7) = 1
- P4 (4,5,6,7) = 0
- Codeword = `0110011`

Position 5 নষ্ট হয়ে `0110111` এলে check bit C4 C2 C1 = `101` = 5। তাই 5 নম্বর bit উল্টে দিলেই ঠিক।

> 🔥 4 data bit → 3 parity bit · d-bit detect করতে distance ≥ d+1, correct করতে ≥ 2d+1

---

# ২. Operating System

## 2.1 Process vs Thread

**Definition:** *A process is a program in execution. A thread is the smallest unit of CPU execution inside a process.*

| বিষয় | Process | Thread |
|---|---|---|
| Memory | আলাদা | Code, data, heap share করে |
| Creation / switching | ধীর | দ্রুত |
| একটি crash করলে | অন্যটি সাধারণত নিরাপদ | পুরো process পড়তে পারে |

**উদাহরণ:** Chrome-এর আলাদা tab অনেক সময় আলাদা process। MS Word-এ typing ও auto-save আলাদা thread।

> 🔥 Thread-এর নিজস্ব: **Stack, Register, Program Counter**
> 🔥 Process state: New → Ready → Running → Waiting → Terminated
> 🔥 Process-এর তথ্য থাকে **PCB**-তে

## 2.2 CPU Scheduling Algorithms

**Definition:** *CPU scheduling decides which ready process gets the CPU next.* যেমন ব্যাংক counter-এ কে আগে সেবা পাবে।

**Formula:** Turnaround = Completion − Arrival · Waiting = Turnaround − Burst

**Example:** P1(arrival 0, burst 5), P2(1, 3), P3(2, 1)

| Algorithm | ক্রম | Avg Waiting | বৈশিষ্ট্য |
|---|---|---|---|
| FCFS | P1, P2, P3 | 3.33 | Convoy effect |
| SJF (non-preemptive) | P1, P3, P2 | 2.67 | Starvation হতে পারে |
| SRTF (preemptive) | P1, P2, P3, P2, P1 | 1.67 | এই তিনটির চেয়ে কম waiting |
| Round Robin (q=2) | P1, P2, P3, P1, P2, P1 | 3.33 | Time-sharing, ভালো response |

> 🔥 Minimum average waiting time: **SJF / SRTF**
> 🔥 Starvation-এর সমাধান: **Aging**
> 🔥 RR-এ quantum খুব বড় হলে FCFS হয়ে যায়

## 2.3 Deadlock & Banker's Algorithm

**Definition:** *Deadlock is a state where processes wait forever for resources held by each other.*
উদাহরণ: সরু ব্রিজে দুই দিক থেকে দুই গাড়ি, কেউ পিছাবে না।

> 🔥 ৪টি শর্ত (একসাথে): **Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait**
> 🔥 Prevention = যেকোনো একটি শর্ত ভাঙা · Avoidance = **Banker's Algorithm**

**Banker's:** resource দেওয়ার আগে দেখে system **safe state**-এ থাকবে কিনা। `Need = Max − Allocation`

**Solved:** মোট resource = 10, Available = 3

| Process | Max | Allocation | Need |
|---|---|---|---|
| P1 | 9 | 3 | 6 |
| P2 | 4 | 2 | 2 |
| P3 | 7 | 2 | 5 |

P2 চলে → Available 5 → P3 চলে → 7 → P1 চলে → 10
**Safe sequence: P2 → P3 → P1**

## 2.4 Paging & Segmentation

**Paging:** *Memory is divided into fixed-size blocks.* Logical memory-র block = **page**, physical memory-র block = **frame**।
**Segmentation:** *Memory is divided into variable-size logical parts* (code, stack, data)।

**উদাহরণ:** Paging = বই সমান পৃষ্ঠায় ভাগ। Segmentation = বই chapter অনুযায়ী ভাগ, একেকটি একেক আকারের।

| বিষয় | Paging | Segmentation |
|---|---|---|
| Size | Fixed | Variable |
| Fragmentation | Internal | External |
| Table | Page table | Segment table (base, limit) |

**Solved:** Page size 1024, logical address 2500 → page 2, offset 452। Page 2 যদি frame 5-এ থাকে: physical = 5×1024 + 452 = **5572**

> 🔥 **TLB** = page table-এর দ্রুত cache

## 2.5 Virtual Memory

**Definition:** *Virtual memory lets a process run even if it is not fully loaded in RAM, using disk space as an extension.*
উদাহরণ: 8 GB RAM-এ 20 GB-এর game চলা।

- **Demand Paging:** দরকার হলেই page আনা হয়
- **Page Fault:** চাওয়া page RAM-এ নেই
- **Thrashing:** কাজের চেয়ে page আনা-নেওয়ায় বেশি সময় যাওয়া

> 🔥 Thrashing-এর সমাধান: Working Set model, multiprogramming degree কমানো

## 2.6 Page Replacement: FIFO, LRU

RAM-এর সব frame ভর্তি হলে কোন page বের হবে?
- **FIFO:** সবচেয়ে আগে যে ঢুকেছে
- **LRU:** সবচেয়ে বেশি সময় যে ব্যবহার হয়নি
- **Optimal:** ভবিষ্যতে সবচেয়ে দেরিতে যে লাগবে

**Solved:** Reference `7 0 1 2 0 3 0 4`, 3 frame

| Algorithm | Page Fault | Hit |
|---|---|---|
| FIFO | 7 | 1 |
| LRU | 6 | 2 |

> 🔥 **Belady's Anomaly:** FIFO-তে frame বাড়লেও fault বাড়তে পারে। LRU ও Optimal-এ হয় না।

## 2.7 RAID

**Definition:** *RAID (Redundant Array of Independent Disks) combines multiple disks for performance and/or fault tolerance.*

| Level | পদ্ধতি | Min Disk | সহ্য করে | Usable (n disk) |
|---|---|---|---|---|
| RAID 0 | Striping | 2 | 0 disk | n |
| RAID 1 | Mirroring | 2 | 1 disk (2-disk set) | n/2 (2-way mirror) |
| RAID 5 | Distributed parity | 3 | 1 disk | n−1 |
| RAID 6 | Double parity | 4 | 2 disk | n−2 |
| RAID 10 | Mirror + Stripe | 4 | প্রতি mirror pair-এ 1টি | n/2 |

**উদাহরণ:** ব্যাংকের database server-এ সাধারণত RAID 10 পছন্দ করা হয় (দ্রুত write + নিরাপত্তা)।

> 🔥 RAID 0-তে কোনো redundancy নেই · **RAID is not a backup**

---

# ৩. DBMS

## 3.1 Keys

| Key | মানে | উদাহরণ (Customer table) |
|---|---|---|
| Super Key | Row unique চেনার যেকোনো set | {ID, Name} |
| Candidate Key | Minimal super key | ID, NID |
| Primary Key | বেছে নেওয়া candidate key | ID |
| Alternate Key | বাকি candidate key | NID |
| Foreign Key | অন্য table-এর key-কে reference | Account.CustomerID |
| Composite Key | একাধিক column মিলে key | (StudentID, CourseID) |

> 🔥 Primary Key: unique + **NOT NULL**। Foreign Key NULL হতে পারে।

## 3.2 Normalization

**Definition:** *Normalization is organizing data to reduce redundancy and anomalies.*
উদাহরণ: প্রতিটি transaction-এ customer-এর ঠিকানা বারবার না লিখে আলাদা table-এ একবার রাখা।

| Form | শর্ত | সহজ কথায় |
|---|---|---|
| 1NF | Atomic value | এক ঘরে একটি মান |
| 2NF | 1NF + no partial dependency | পুরো key-র উপর নির্ভর |
| 3NF | 2NF + no transitive dependency | non-key → non-key নয় |
| BCNF | প্রতিটি determinant super key | 3NF-এর কড়া রূপ |
| 4NF | No multivalued dependency | |

> 🔥 Anomaly ৩টি: **Insert, Update, Delete**

## 3.3 SQL JOIN

| JOIN | ফলাফল |
|---|---|
| INNER | দুই table-এ match করা row |
| LEFT | বামের সব + match |
| RIGHT | ডানের সব + match |
| FULL OUTER | দুই দিকের সব |
| CROSS | m × n combination |
| SELF | নিজের সাথে (employee–manager) |

```sql
SELECT c.name, a.balance
FROM customer c
LEFT JOIN account a ON c.id = a.customer_id;
```
যার account নেই তার balance `NULL` দেখাবে।

## 3.4 Subquery

*A query inside another query.* দ্বিতীয় সর্বোচ্চ salary:

```sql
SELECT MAX(salary) FROM emp
WHERE salary < (SELECT MAX(salary) FROM emp);
```

- **Correlated subquery:** outer query-র প্রতিটি row-এর জন্য চলে (logically)

> 🔥 `WHERE` group করার আগে, `HAVING` group করার পরে
> 🔥 DDL: CREATE, ALTER, DROP, TRUNCATE · DML: INSERT, UPDATE, DELETE · DCL: GRANT, REVOKE · TCL: COMMIT, ROLLBACK

## 3.5 ACID Properties & Transaction

**Definition:** *A transaction is a logical unit of work that is executed completely or not at all.*

**উদাহরণ:** A থেকে B-কে ৫০০০ টাকা পাঠানো।

| Property | মানে | উদাহরণে |
|---|---|---|
| Atomicity | সব অথবা কিছুই না | টাকা কাটলে অবশ্যই জমা হবে |
| Consistency | নিয়ম ঠিক থাকবে | মোট টাকা আগে-পরে সমান |
| Isolation | একে অন্যকে disturb করবে না | একসাথে দুই transfer-এ গোলমাল নেই |
| Durability | Commit হলে স্থায়ী | বিদ্যুৎ গেলেও হারাবে না |

> 🔥 Concurrency সমস্যা: Dirty Read, Non-repeatable Read, Phantom Read, Lost Update
> 🔥 **2PL** (growing, shrinking) serializability নিশ্চিত করে, কিন্তু deadlock হতে পারে

## 3.6 Indexing

**Definition:** *An index is a data structure that speeds up data retrieval.* বইয়ের শেষের সূচিপত্রের মতো।

- **Clustered:** data নিজেই index-এর ক্রমে সাজানো (table-এ ১টি)
- **Non-clustered:** আলাদা structure, একাধিক হতে পারে
- **B+ Tree:** range query-তে ভালো · **Hash:** exact match-এ ভালো

> 🔥 Index SELECT দ্রুত করে, কিন্তু INSERT/UPDATE/DELETE কিছুটা ধীর করে

## 3.7 Trigger, View, Stored Procedure

| বিষয় | Definition | উদাহরণ |
|---|---|---|
| View | *A virtual table based on a query* | Teller শুধু নাম ও account দেখবে |
| Trigger | *Code that runs automatically on an event* | Balance বদলালে audit log |
| Stored Procedure | *Saved SQL program called by name* | মাস শেষে interest হিসাব |

```sql
CREATE VIEW teller_view AS
SELECT name, account_no FROM account;
```

> 🔥 Trigger নিজে নিজে চলে, Procedure-কে `CALL` / `EXEC` করতে হয়

---

# ৪. Computer Architecture

## 4.1 CPU Registers

**Definition:** *A register is a very small, very fast storage inside the CPU.* রান্নার সময় হাতের কাছের বাটির মতো।

| Register | কাজ |
|---|---|
| PC | পরের instruction-এর address |
| IR | বর্তমান instruction |
| MAR | Memory address ধরে |
| MDR / MBR | Memory-র data ধরে |
| Accumulator | ALU-র ফলাফল |
| SP | Stack-এর top |
| Flag | Zero, Carry, Sign, Overflow |

> 🔥 Instruction cycle: **Fetch → Decode → Execute**

## 4.2 RISC vs CISC

| বিষয় | RISC | CISC |
|---|---|---|
| Instruction | কম, সরল, fixed length | বেশি, জটিল, variable |
| Cycle | সাধারণত 1 | একাধিক |
| Memory access | শুধু Load/Store | অনেক instruction পারে |
| Register | বেশি | তুলনামূলক কম |
| Control | Hardwired | Microprogrammed |
| উদাহরণ | ARM (mobile), RISC-V | Intel x86 (PC) |

## 4.3 Cache Memory

**Definition:** *Cache is a small, fast memory between CPU and RAM that stores frequently used data.* পড়ার টেবিলে রাখা দরকারি বই।

- **Locality:** Temporal (আবার লাগবে), Spatial (পাশেরটা লাগবে)
- **Mapping:** Direct, Associative, Set-Associative
- **Write:** Write-through (RAM-এ সাথে সাথে), Write-back (পরে)

**Solved:** Hit ratio 90%, cache 10 ns, RAM 100 ns
- Simultaneous access: 0.9×10 + 0.1×100 = **19 ns**
- Hierarchical access: 10 + 0.1×100 = **20 ns**

> 🔥 L1 সবচেয়ে দ্রুত ও ছোট · Cache = **SRAM**, Main memory = **DRAM** (refresh লাগে)

## 4.4 Memory Hierarchy

`Register → Cache → RAM → SSD → HDD → Optical / Tape`

> 🔥 উপরে গেলে: speed ↑, cost per bit ↑, capacity ↓

## 4.5 Pipelining

**Definition:** *Pipelining overlaps the execution of multiple instructions in stages.* Laundry-তে এক কাপড় শুকানোর সময় আরেকটি ধোয়া।

- Time = (k + n − 1) cycle · Speedup = n×k / (k + n − 1)
- উদাহরণ: 4 stage, 100 instruction → 103 cycle (pipeline ছাড়া 400), speedup ≈ 3.88

> 🔥 Hazard ৩টি: **Structural, Data, Control**
> 🔥 Pipeline **throughput** বাড়ায়, একটি instruction-এর সময় কমায় না

## 4.6 DMA & Interrupt

**Interrupt:** *A signal that makes the CPU pause its current work and handle an event.* পড়ার সময় ফোন বাজার মতো।
**DMA:** *Direct Memory Access transfers data between I/O and memory without CPU handling each byte.* বড় file copy-র দায়িত্ব সহকারীকে দেওয়া।

- I/O পদ্ধতি: **Programmed I/O** (CPU বারবার check করে), **Interrupt-driven**, **DMA**
- Interrupt চালায় **ISR** (Interrupt Service Routine)

> 🔥 DMA mode: Burst, Cycle Stealing, Transparent
> 🔥 **Maskable** interrupt বন্ধ রাখা যায়, **NMI** যায় না

---

➡️ **Part 2:** Programming & DSA, Cyber Security, Digital Electronics, Banking IT & Emerging Tech
