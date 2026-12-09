# ch05-OS - Part 3

# Operating Systems — Exam Notes (Part 3)

**Bangladesh Bank Assistant Director (ICT) | BCS | সরকারি IT Recruitment**
**Part 3 কভার করে:** (9) Virtual Memory → (10) File System → (11) Disk Scheduling ও RAID → (12) Linux ও Windows Basics

> 📌 প্রতিটি ভুল উত্তরে **0.25** কাটা যায়। তাই **Calculation, Differences ও Exam Traps**-এ বেশি জোর।
> ⚠️ চিহ্নিত অংশে বই/সোর্সে মতভেদ আছে।

---

# 9. Virtual Memory

## 9.1 Topic Introduction

**Virtual Memory** is a technique that allows the execution of processes that are **not completely in physical memory**, by separating logical memory from physical memory.

**সুবিধা:**

- Program Physical Memory-র চেয়ে **বড়** হতে পারে
- একসাথে **বেশি Process** চালানো যায় (Degree of Multiprogramming বাড়ে)
- Program লোডে কম I/O লাগে
- Logical Address Space খুব বড় দেখানো সম্ভব

> Virtual Memory সাধারণত **Demand Paging** দিয়ে বাস্তবায়িত হয় (Demand Segmentation-ও সম্ভব)।

## 9.2 Demand Paging

**Demand Paging:** Page **শুধু তখনই Memory-তে আনা হয় যখন সেটি প্রয়োজন (Reference) হয়** — একে **Lazy Swapper / Pager**ও বলে।

- **Pure Demand Paging:** Process শুরুতে **একটি Page-ও Memory-তে থাকে না**; প্রথম Instruction-এই Page Fault।
- **Valid–Invalid Bit** (Page Table-এ):
  - **Valid (v):** Page বৈধ **এবং** Memory-তে আছে
  - **Invalid (i):** Page হয় **অবৈধ**, নয়তো **বৈধ কিন্তু Disk-এ (Memory-তে নেই)**
- **Page Fault:** Invalid-বিট সেট করা Page Access করলে ঘটা **Trap**।

### Page Fault Handling — ধাপে ধাপে

```
1. CPU একটি Page Reference করে → Invalid বিট → OS-এ Trap (Page Fault)
2. OS অভ্যন্তরীণ Table (PCB) দেখে: Reference বৈধ কি না?
      অবৈধ → Process Terminate
      বৈধ কিন্তু Memory-তে নেই → চলুন
3. একটি Free Frame খোঁজা
4. Disk থেকে প্রয়োজনীয় Page ওই Frame-এ পড়ার (Read) নির্দেশ
5. I/O শেষে Page Table আপডেট (Valid বিট = v, Frame No বসানো)
6. যে Instruction-এ Fault হয়েছিল সেটি আবার শুরু (Restart)
```

> ❗ Page Fault একটি **Exception (Fault)** — **ত্রুটি নয়**; এটি স্বাভাবিক ঘটনা। Instruction **পুনরায় চালানো** হয় (Part 1-এর Fault ধারণা)।
> **Minimum Page Fault = Process-এর ব্যবহৃত ভিন্ন ভিন্ন (Distinct) Page-এর সংখ্যা** (Compulsory/Cold Miss)।

### Page Fault সহ Effective Access Time (EAT)

```
EAT = (1 − p) × ma + p × (Page Fault Service Time)

p  = Page Fault Rate (0 ≤ p ≤ 1)
ma = Memory Access Time
```

**📐 Numerical:** ma = 200 ns; Page Fault Service Time = 8 ms = 8,000,000 ns; p = 1/1000 = 0.001

```
EAT = (1 − 0.001) × 200 + 0.001 × 8,000,000
    = 199.8 + 8000
    = 8199.8 ns ≈ 8.2 μs
```

→ স্বাভাবিকের (200 ns) চেয়ে প্রায় **৪০ গুণ ধীর**।

**মাত্র 10% ধীরগতি সহ্য করতে হলে:** EAT ≤ 220 ns

```
200 + 7,999,800 × p ≤ 220  →  p ≤ 20 / 7,999,800 ≈ 2.5 × 10⁻⁶
```

(প্রায় প্রতি **4,00,000** Access-এ ১টির বেশি Page Fault নয়)

> **Copy-on-Write (COW):** `fork()`-এ Page কপি না করে শেয়ার; কেউ লিখলে তবেই কপি। **Memory-Mapped File:** File-কে Memory-র অংশ হিসেবে Access।

## 9.3 Page Replacement

**কখন দরকার:** Page Fault হলো, কিন্তু **কোনো Free Frame নেই** → একটি **Victim Page** বের করে নতুনটি আনতে হয়।

**ধাপ:** Disk-এ Page খুঁজে বের করা → Victim নির্বাচন → (**Modify/Dirty Bit = 1** হলে Victim Disk-এ লেখা, **0** হলে সরাসরি বাদ) → নতুন Page আনা → Table আপডেট → Restart।

> **Dirty (Modify) Bit** পরিবর্তিত Page-ই কেবল Disk-এ লিখে I/O কমায়।

### Algorithm-সমূহ

| Algorithm                 | নীতি                                                                        | বৈশিষ্ট্য                                                                   |
| ------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **FIFO**                  | **সবচেয়ে পুরনো** Page বাদ                                                  | সহজ; **Belady's Anomaly ঘটতে পারে**                                         |
| **Optimal (OPT/MIN)**     | **ভবিষ্যতে সবচেয়ে দেরিতে** ব্যবহৃত হবে এমন Page বাদ                        | **সর্বনিম্ন Page Fault**; বাস্তবে অসম্ভব (ভবিষ্যৎ জানা), **তুলনার মানদণ্ড** |
| **LRU**                   | **সবচেয়ে আগে ব্যবহৃত (Least Recently Used)** Page বাদ                      | ভালো আনুমানিকতা; **Stack Algorithm — Belady নেই**                           |
| **Second Chance (Clock)** | FIFO + **Reference Bit**: বিট 1 হলে বিট 0 করে **দ্বিতীয় সুযোগ**, 0 হলে বাদ | LRU-র সস্তা আনুমানিক রূপ                                                    |
| **LFU / MFU**             | সবচেয়ে কম/বেশি ব্যবহৃত (Count ভিত্তিক)                                     | কম প্রচলিত                                                                  |

**Enhanced Second Chance:** (Reference, Modify) জোড়া → ৪টি শ্রেণি; **(0,0)** সবচেয়ে ভালো Victim।

### 📐 Step-by-Step Example (৩টি Frame)

**Reference String:** `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1` (মোট ২০টি)

#### (ক) FIFO (Frame-এর ক্রম: পুরনো → নতুন)

| #   | Ref | Frames          | ফল    |
| --- | --- | --------------- | ----- |
| 1   | 7   | [7]             | F     |
| 2   | 0   | [7,0]           | F     |
| 3   | 1   | [7,0,1]         | F     |
| 4   | 2   | [0,1,2] (7 বাদ) | F     |
| 5   | 0   | [0,1,2]         | **H** |
| 6   | 3   | [1,2,3] (0 বাদ) | F     |
| 7   | 0   | [2,3,0] (1 বাদ) | F     |
| 8   | 4   | [3,0,4] (2 বাদ) | F     |
| 9   | 2   | [0,4,2] (3 বাদ) | F     |
| 10  | 3   | [4,2,3] (0 বাদ) | F     |
| 11  | 0   | [2,3,0] (4 বাদ) | F     |
| 12  | 3   | [2,3,0]         | **H** |
| 13  | 2   | [2,3,0]         | **H** |
| 14  | 1   | [3,0,1] (2 বাদ) | F     |
| 15  | 2   | [0,1,2] (3 বাদ) | F     |
| 16  | 0   | [0,1,2]         | **H** |
| 17  | 1   | [0,1,2]         | **H** |
| 18  | 7   | [1,2,7] (0 বাদ) | F     |
| 19  | 0   | [2,7,0] (1 বাদ) | F     |
| 20  | 1   | [7,0,1] (2 বাদ) | F     |

**FIFO: Page Fault = 15, Hit = 5**

#### (খ) Optimal

| #     | Ref     | Frames  | ফল (কেন বাদ)                     |
| ----- | ------- | ------- | -------------------------------- |
| 1–3   | 7, 0, 1 | [7,0,1] | F, F, F                          |
| 4     | 2       | [2,0,1] | F (7 আর লাগবে না/সবচেয়ে দেরিতে) |
| 5     | 0       | [2,0,1] | H                                |
| 6     | 3       | [2,0,3] | F (1 সবচেয়ে দেরিতে)             |
| 7     | 0       | [2,0,3] | H                                |
| 8     | 4       | [2,4,3] | F (0 সবচেয়ে দেরিতে)             |
| 9     | 2       | [2,4,3] | H                                |
| 10    | 3       | [2,4,3] | H                                |
| 11    | 0       | [2,0,3] | F (4 আর লাগবে না)                |
| 12–13 | 3, 2    | [2,0,3] | H, H                             |
| 14    | 1       | [2,0,1] | F (3 আর লাগবে না)                |
| 15–17 | 2, 0, 1 | [2,0,1] | H, H, H                          |
| 18    | 7       | [7,0,1] | F (2 আর লাগবে না)                |
| 19–20 | 0, 1    | [7,0,1] | H, H                             |

**Optimal: Page Fault = 9** ✅ (সর্বনিম্ন)

#### (গ) LRU (Frame-এর ক্রম: LRU → MRU)

| #     | Ref     | Frames          | ফল      |
| ----- | ------- | --------------- | ------- |
| 1–3   | 7, 0, 1 | [7,0,1]         | F, F, F |
| 4     | 2       | [0,1,2] (7 বাদ) | F       |
| 5     | 0       | [1,2,0]         | H       |
| 6     | 3       | [2,0,3] (1 বাদ) | F       |
| 7     | 0       | [2,3,0]         | H       |
| 8     | 4       | [3,0,4] (2 বাদ) | F       |
| 9     | 2       | [0,4,2] (3 বাদ) | F       |
| 10    | 3       | [4,2,3] (0 বাদ) | F       |
| 11    | 0       | [2,3,0] (4 বাদ) | F       |
| 12    | 3       | [2,0,3]         | H       |
| 13    | 2       | [0,3,2]         | H       |
| 14    | 1       | [3,2,1] (0 বাদ) | F       |
| 15    | 2       | [3,1,2]         | H       |
| 16    | 0       | [1,2,0] (3 বাদ) | F       |
| 17    | 1       | [2,0,1]         | H       |
| 18    | 7       | [0,1,7] (2 বাদ) | F       |
| 19–20 | 0, 1    | [7,0,1]         | H, H    |

**LRU: Page Fault = 12**

| Algorithm   | Page Fault (3 Frame) |
| ----------- | -------------------- |
| **Optimal** | **9** (সবচেয়ে কম)   |
| **LRU**     | 12                   |
| **FIFO**    | 15 (সবচেয়ে বেশি)    |

### Belady's Anomaly

**Belady's Anomaly:** Frame সংখ্যা **বাড়ালে** Page Fault কমার বদলে **বেড়ে যাওয়া**।

**ক্লাসিক উদাহরণ (FIFO):** Reference String: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`

| Frame সংখ্যা | FIFO Page Fault       |
| ------------ | --------------------- |
| **3**        | **9**                 |
| **4**        | **10** ⬆️ (আরও বেশি!) |

(যাচাই — ৩ Frame: 1,2,3,4,1,2,5 → ৭টি Fault, 1,2 Hit, 3,4 Fault, 5 Hit ⇒ মোট 9। ৪ Frame: 1,2,3,4 → ৪ Fault, 1,2 Hit, 5,1,2,3,4,5 → ৬ Fault ⇒ মোট 10।)

- **ঘটে:** **FIFO**-তে (এবং FIFO-ভিত্তিক কিছু Algorithm-এ)।
- **ঘটে না:** **LRU ও Optimal**-এ — এরা **Stack Algorithm** (n Frame-এর Page-সেট সবসময় (n+1) Frame-এর সেটের উপসেট)।

## 9.4 Frame Allocation ও Replacement-এর পরিধি

| বিষয়                       | বিবরণ                                                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Equal Allocation**        | সব Process-কে সমান Frame                                                                              |
| **Proportional Allocation** | Process-এর **আকার** অনুযায়ী Frame                                                                    |
| **Global Replacement**      | যেকোনো Process-এর Frame থেকে Victim — Throughput ভালো, কিন্তু Process-এর Page Fault অন্যের উপর নির্ভর |
| **Local Replacement**       | শুধু **নিজের** Frame থেকে — কার্যকারিতা অনুমানযোগ্য                                                   |

## 9.5 Thrashing, Locality ও Working Set

**Thrashing** হলো এমন অবস্থা যেখানে Process **Execution-এর চেয়ে Paging-এ বেশি সময়** ব্যয় করে।

```
Process-এর Frame কম → ঘন ঘন Page Fault → Page-in/out-এ ব্যস্ত
→ CPU Utilization কমে → OS ভাবে "CPU অলস"
→ Degree of Multiprogramming বাড়ায় (আরও Process আনে)
→ Frame আরও কমে → Thrashing আরও বাড়ে ⟲
```

- **Locality of Reference:** Process সময়ের একটি মুহূর্তে সীমিত কয়েকটি Page-ই ব্যবহার করে (**Temporal** ও **Spatial Locality**)।
- **Working-Set Model:** `WS(t, Δ)` = সাম্প্রতিক **Δ** সংখ্যক Reference-এ ব্যবহৃত Page-সমূহ। যদি **Σ WSS > মোট Frame** হয় → Thrashing; তখন একটি Process **Suspend** করা হয়।
- **Page-Fault Frequency (PFF):** Fault হার উপরের সীমা পেরোলে Frame বাড়ানো, নিচের সীমার নিচে নামলে কমানো।

**Thrashing সমাধান:** Degree of Multiprogramming **কমানো**, **Local Replacement**, Working Set/PFF, বেশি RAM।

### Page Size-এর প্রভাব

| বিষয়                  | ছোট Page              | বড় Page     |
| ---------------------- | --------------------- | ------------ |
| Internal Fragmentation | **কম**                | বেশি         |
| Page Table আকার        | **বড়**               | ছোট          |
| I/O Overhead           | বেশি (বেশি Operation) | কম           |
| Locality-র ব্যবহার     | ভালো                  | তুলনামূলক কম |

## 9.6 ❗ Common Confusions & Exam Traps (Virtual Memory)

1. **Belady's Anomaly = FIFO**; **LRU/Optimal-এ হয় না** (Stack Algorithm)।
2. **Optimal সবচেয়ে কম Fault দেয়, কিন্তু বাস্তবায়নযোগ্য নয়।**
3. **Page Fault ≠ TLB Miss** (TLB Miss-এ Page Table-এ Entry পাওয়া যেতে পারে)।
4. **Thrashing-এ CPU Utilization কমে** — OS ভুল করে Multiprogramming বাড়ালে আরও খারাপ।
5. **Minimum Fault = Distinct Page সংখ্যা।**
6. **Demand Paging = প্রয়োজন হলেই Page আনা (Lazy)।**
7. **Second Chance = FIFO + Reference Bit।**
8. **Dirty Bit = 0 হলে Victim Disk-এ লিখতে হয় না।**
9. **Reference String-এর Frame সংখ্যা বাড়লে Fault সাধারণত কমে — ব্যতিক্রম শুধু Belady (FIFO)।**

## 9.7 ⚡ Quick Revision (Virtual Memory)

- **Fault Order (উদাহরণে):** OPT (9) < LRU (12) < FIFO (15)।
- **EAT = (1−p)·ma + p·fault_time।**
- **Belady:** 1,2,3,4,1,2,5,1,2,3,4,5 → **3 Frame = 9, 4 Frame = 10 (FIFO)**।
- **Thrashing সমাধান:** Multiprogramming **কমাও**, বাড়াও না।

---

# 10. File System

## 10.1 File: ধারণা, Attributes, Operations

**File** is a named collection of related information stored on secondary storage।

**Attributes (Metadata):** Name, Identifier (inode no.), Type, Location, Size, Protection (Permission), Time/Date/User (Creation, Modification, Access)।

**Operations:** Create, Write, Read, **Reposition (Seek)**, Delete, Truncate; **Open()/Close()**।

- **Open-File Table:** **System-wide** টেবিল (সব Process-এর জন্য) + **Per-process** টেবিল।
- **File Locking:** Shared (Reader) / Exclusive (Writer) Lock।

**File Access Methods:** **Sequential** (ক্রমানুসারে), **Direct/Random** (সরাসরি Block নম্বরে), **Indexed**।

### File Types

| ধরন         | উদাহরণ                 |
| ----------- | ---------------------- |
| Executable  | `.exe`, `.com`, `.bin` |
| Source code | `.c`, `.java`, `.py`   |
| Text        | `.txt`, `.doc`         |
| Archive     | `.zip`, `.tar`, `.rar` |
| Multimedia  | `.mp3`, `.mp4`, `.jpg` |

**UNIX/Linux-এ ফাইলের ধরন:** Regular (`-`), Directory (`d`), Symbolic Link (`l`), Character Device (`c`), Block Device (`b`), Socket (`s`), Named Pipe (`p`)।

## 10.2 File Allocation Methods

### (ক) Contiguous Allocation

- প্রতি File **অবিচ্ছিন্ন Block-সমষ্টি** পায়। Directory-তে **Start Block + Length**।
- ✅ **Sequential ও Direct Access দুটোই দ্রুত**; Seek কম।
- ❌ **External Fragmentation**, File বড় হওয়ার সমস্যা, আকার আগে জানা দরকার; **Compaction** লাগে।

### (খ) Linked Allocation

- প্রতি Block-এ **পরবর্তী Block-এর Pointer**; Directory-তে প্রথম (ও শেষ) Block।
- ✅ **External Fragmentation নেই**, File সহজে বাড়ে।
- ❌ **শুধু Sequential Access** (Direct নয়), Pointer-এর জন্য জায়গা নষ্ট, **Reliability** কম (একটি Pointer নষ্ট হলে বাকি File হারায়)।
- **FAT** হলো এর উন্নত রূপ: Pointer আলাদা **Table**-এ।

### (গ) Indexed Allocation

- একটি **Index Block** ফাইলের সব Block-এর Pointer ধরে।
- ✅ **Direct Access সম্ভব**, **External Fragmentation নেই**।
- ❌ Index Block-এর Overhead (ছোট File-এও আস্ত Block)।
- বড় File-এ: **Linked Index, Multilevel Index, Combined Scheme (UNIX inode)**।

### 📊 তুলনা

| বিষয়                  | **Contiguous** | **Linked** | **Indexed**     |
| ---------------------- | -------------- | ---------- | --------------- |
| Sequential Access      | ✅ দ্রুত       | ✅         | ✅              |
| Direct Access          | ✅             | ❌         | ✅              |
| External Fragmentation | ✅ **আছে**     | ❌ নেই     | ❌ নেই          |
| File বাড়ানো           | কঠিন           | সহজ        | সহজ             |
| Overhead               | কম             | Pointer    | **Index Block** |
| Reliability            | ভালো           | কম         | ভালো            |

## 10.3 Directory Structure

| প্রকার              | বর্ণনা                                                   | সমস্যা/সুবিধা                                                  |
| ------------------- | -------------------------------------------------------- | -------------------------------------------------------------- |
| **Single-Level**    | সব File **একটি** Directory-তে                            | **নামের দ্বন্দ্ব (Naming Problem)**, Grouping নেই              |
| **Two-Level**       | প্রতি User-এর আলাদা Directory (UFD) + Master (MFD)       | User আলাদা; কিন্তু **Sharing/Sub-grouping কঠিন**               |
| **Tree-Structured** | Root + Subdirectory; **Absolute/Relative Path**          | **সবচেয়ে প্রচলিত** (Windows, Linux)                           |
| **Acyclic Graph**   | Subdirectory/File **শেয়ার** (Link দিয়ে), **Cycle নেই** | একাধিক Path (Aliasing); **Deletion সমস্যা (Dangling Pointer)** |
| **General Graph**   | Cycle অনুমোদিত                                           | Infinite Loop; **Garbage Collection** দরকার                    |

- **Absolute Path:** Root থেকে (যেমন `/home/user/a.txt`, `C:\Users\a.txt`)। **Relative Path:** বর্তমান Directory থেকে।
- **Mounting:** একটি File System-কে Directory Tree-র কোনো **Mount Point**-এ যুক্ত করা।

## 10.4 File System-এর ধরন: FAT, exFAT, NTFS, ext4

### FAT (File Allocation Table)

- **Linked Allocation + Table** পদ্ধতি; Table Disk-এর শুরুতে।
- **FAT12** (12-বিট Entry, Floppy), **FAT16** (16-বিট), **FAT32** (32-বিট Entry, বাস্তবে 28-বিট ব্যবহৃত)।
- **FAT32:** ফাইলের সর্বোচ্চ আকার **4 GB (4 GiB − 1 byte)**; Volume তাত্ত্বিক ~**2 TB** (⚠️ Windows-এর নিজস্ব Format Tool **32 GB** পর্যন্ত Volume-এ সীমিত)।
- **Journaling/Permission/Encryption নেই।**

### exFAT

- Flash Drive/SD Card-এর জন্য; **4 GB-এর বেশি File** সমর্থন; FAT32-এর চেয়ে হালকা (NTFS-এর চেয়ে সহজ)।

### NTFS (New Technology File System)

- Windows NT-র **ডিফল্ট** File System; **Master File Table (MFT)** প্রতিটি File-এর Record রাখে।
- বৈশিষ্ট্য: **Journaling** (Metadata), **File/Folder Permission (ACL)**, **Encryption (EFS)**, **Compression**, **Disk Quota**, **Hard Link**, **Alternate Data Streams**, বড় File/Volume।

### ext4 (Fourth Extended File System)

- বহু **Linux** Distribution-এর ডিফল্ট; **Journaling**, **Extents**, ext2/ext3-এর সাথে Backward Compatible।
- **সর্বোচ্চ ফাইল 16 TB; Volume 1 EB** (তাত্ত্বিক)।
- ext2 = Journaling নেই; **ext3 = Journaling সহ**; ext4 = আরও উন্নত।
- অন্যান্য: **XFS** (RHEL-এর ডিফল্ট), **Btrfs**, **ZFS**; macOS: **APFS**।

> **Journaling:** Metadata পরিবর্তন আগে একটি **Log (Journal)**-এ লিখে তারপর প্রয়োগ → **Crash-এর পর দ্রুত ও নিরাপদ Recovery**।

### 📊 তুলনা

| বৈশিষ্ট্য           | **FAT32** | **exFAT**     | **NTFS**     | **ext4**     |
| ------------------- | --------- | ------------- | ------------ | ------------ |
| OS                  | সর্বজনীন  | Win/Mac/Linux | **Windows**  | **Linux**    |
| Journaling          | ❌        | ❌            | ✅           | ✅           |
| 4 GB+ File          | ❌        | ✅            | ✅           | ✅           |
| Permission/ACL      | ❌        | সীমিত         | ✅           | ✅ (POSIX)   |
| Encryption (নিজস্ব) | ❌        | ❌            | ✅ (EFS)     | ✅ (fscrypt) |
| ব্যবহার             | পুরনো USB | Flash/SD      | Windows Disk | Linux Disk   |

## 10.5 inode (Index Node) — UNIX/Linux

**inode** হলো প্রতিটি File/Directory-র **Metadata** ধরে রাখা Data Structure।

| inode-এ **থাকে**                                                       | inode-এ **থাকে না**                                                     |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| File **Type** ও **Permission (Mode)**                                  | ❌ **File-এর নাম** (নাম থাকে **Directory Entry**-তে: নাম → inode নম্বর) |
| **Owner (UID), Group (GID)**                                           | ❌ **File-এর আসল Data** (Data Block-এ থাকে)                             |
| **Size**                                                               |                                                                         |
| **Timestamps:** atime (Access), mtime (Modify), ctime (inode পরিবর্তন) |                                                                         |
| **Link Count**                                                         |                                                                         |
| **Data Block-এর Pointer**                                              |                                                                         |

**Classic UNIX inode Pointer:** **12 Direct + 1 Single Indirect + 1 Double Indirect + 1 Triple Indirect**।

**📐 Numerical:** Block = 4 KB, Pointer = 4 byte → একটি Block-এ **4096/4 = 1024** Pointer।

```
Direct          = 12 × 4 KB          = 48 KB
Single Indirect = 1024 × 4 KB        = 4 MB
Double Indirect = 1024² × 4 KB       = 4 GB
Triple Indirect = 1024³ × 4 KB       = 4 TB

সর্বোচ্চ ফাইল ≈ 4 TB + 4 GB + 4 MB + 48 KB ≈ 4.004 TB
```

> কমান্ড: `ls -i` (inode নম্বর), `stat file`, `df -i` (inode ব্যবহার)।
> ❗ **inode সংখ্যা সীমিত** (File System তৈরির সময় ঠিক হয়)। প্রচুর **ছোট ফাইল** থাকলে **Disk-এ জায়গা থাকলেও inode শেষ** → _"No space left on device"_।

### Hard Link vs Soft (Symbolic) Link

| বিষয়              | **Hard Link**                                     | **Soft (Symbolic) Link**                         |
| ------------------ | ------------------------------------------------- | ------------------------------------------------ |
| কী                 | একই **inode**-এর আরেকটি **নাম** (Directory Entry) | **আলাদা ফাইল** (নিজস্ব inode) যাতে **Path** লেখা |
| inode নম্বর        | **মূল ফাইলের সমান**                               | **আলাদা**                                        |
| মূল ফাইল মুছলে     | ✅ **Data অক্ষত** (Link Count > 0)                | ❌ **Dangling Link** (নষ্ট)                      |
| অন্য File System-এ | ❌ **পারে না**                                    | ✅ পারে                                          |
| Directory-তে       | ❌ সাধারণত না                                     | ✅ পারে                                          |
| কমান্ড             | `ln file link`                                    | `ln -s file link`                                |
| Windows            | `mklink /H`                                       | `mklink`                                         |

> Data মুছে যায় যখন **Link Count = 0** এবং কোনো Process Open রাখেনি।

## 10.6 🏦 Banking Context

- Windows Server-এ সাধারণত **NTFS**; Linux Server-এ **ext4/XFS**। Journaling File System **Crash-এ ডেটা নিরাপত্তা** বাড়ায় — Banking System-এ গুরুত্বপূর্ণ।
- **Backup, Access Permission, Audit Log** File System-স্তরেই নিয়ন্ত্রিত হয়।

## 10.7 ❗ Common Confusions & Exam Traps (File System)

1. **inode-এ File-এর নাম থাকে না।**
2. **Hard Link: একই inode; Soft Link: আলাদা inode।**
3. **Hard Link মূল ফাইল মুছলেও কাজ করে; Soft Link নষ্ট হয়।**
4. **Hard Link অন্য File System-এ যায় না।**
5. **Linked Allocation-এ Direct Access নেই; Indexed-এ আছে।**
6. **Contiguous-এ External Fragmentation।**
7. **FAT32 = 4 GB File Limit; Journaling নেই।**
8. **NTFS = Windows; ext4 = Linux।**
9. **Tree-structured Directory সবচেয়ে প্রচলিত।**
10. **Disk-এ জায়গা আছে অথচ "No space left" → inode শেষ হতে পারে।**

## 10.8 ⚡ Quick Revision (File System)

- **Allocation:** Contiguous = **দ্রুত + External Frag** | Linked = **Sequential + No Direct** | Indexed = **Direct + Index Overhead**।
- **inode:** **Metadata আছে, নাম ও Data নেই।**
- **Hard = same inode | Soft = path।**
- **FAT32 = 4 GB | NTFS = Windows | ext4 = Linux।**

---

# 11. Disk Scheduling ও RAID

## 11.1 Disk-এর গঠন ও সময়

**Hard Disk:** একাধিক **Platter**, প্রতিটিতে **Track** (বৃত্তাকার পথ), Track-এ **Sector**; একই ব্যাসার্ধের Track-সমষ্টি = **Cylinder**; **Read/Write Head** Arm-এ বসানো।

| সময়                   | অর্থ                                                        |
| ---------------------- | ----------------------------------------------------------- |
| **Seek Time**          | Head-কে নির্দিষ্ট **Cylinder/Track**-এ নেওয়ার সময়         |
| **Rotational Latency** | Platter ঘুরে নির্দিষ্ট **Sector** Head-এর নিচে আসার অপেক্ষা |
| **Transfer Time**      | Data আসলে পড়া/লেখার সময়                                   |

```
Disk Access Time = Seek Time + Rotational Latency + Transfer Time

গড় Rotational Latency = ½ × (এক পাক ঘোরার সময়)
```

**📐 উদাহরণ:** 7200 RPM → এক পাক = 60/7200 s = **8.33 ms** → গড় Latency = **4.17 ms**।

> **Seek Time সবচেয়ে বড় উপাদান** — Disk Scheduling এটি কমাতেই চায়।
> ❗ **SSD-তে Seek/Rotational Latency নেই** (যান্ত্রিক অংশ নেই) → Disk-Scheduling-এর SCAN/SSTF ধরনের Algorithm-এর সুবিধা তেমন নেই।

## 11.2 Disk Scheduling Algorithms

**লক্ষ্য:** মোট **Head Movement (Seek Time) কমানো**; Disk Bandwidth বাড়ানো।

| Algorithm             | নীতি                                                                                       | বৈশিষ্ট্য                                                  |
| --------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| **FCFS**              | অনুরোধের ক্রমে                                                                             | **ন্যায্য, Starvation নেই**; কিন্তু অতিরিক্ত Head Movement |
| **SSTF**              | বর্তমান Head থেকে **সবচেয়ে কাছের** Request                                                | SJF-এর মতো; **Starvation সম্ভব**; Optimal নয়              |
| **SCAN (Elevator)**   | Head এক প্রান্ত পর্যন্ত যায় সব Request সেবা দিয়ে, তারপর **উল্টোদিকে**                    | মাঝের Track বেশি সুবিধা পায়                               |
| **C-SCAN (Circular)** | শুধু **একদিকে** সেবা; প্রান্তে পৌঁছে **দ্রুত শুরুতে ফেরে** (ফেরার সময় সেবা নেই)           | **আরও সমান Wait Time**; Track-কে বৃত্তাকার ধরা হয়         |
| **LOOK**              | SCAN-এর মতো, কিন্তু **শেষ Request পর্যন্ত** গিয়েই ঘুরে যায় (Disk-এর প্রান্ত পর্যন্ত নয়) | SCAN-এর চেয়ে ভালো                                         |
| **C-LOOK**            | C-SCAN-এর মতো, কিন্তু শেষ Request পর্যন্ত গিয়ে শুরুর **প্রথম Request-এ** ফেরে             | C-SCAN-এর চেয়ে ভালো                                       |

### 📐 Numerical (সব Algorithm)

**Cylinder: 0–199। Request Queue:** `98, 183, 37, 122, 14, 124, 65, 67` | **Head: 53**

#### (ক) FCFS

```
53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67
= 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2
= 640 Cylinder
```

#### (খ) SSTF

```
53 → 65 (12) → 67 (2) → 37 (30) → 14 (23) → 98 (84) → 122 (24) → 124 (2) → 183 (59)
= 12 + 2 + 30 + 23 + 84 + 24 + 2 + 59
= 236 Cylinder
```

(67 থেকে: 37 দূরত্ব 30, 98 দূরত্ব 31 → **37** কাছের।)

#### (গ) SCAN (প্রথমে **0-এর দিকে**)

```
53 → 37 → 14 → 0   (53)
0 → 65 → 67 → 98 → 122 → 124 → 183   (183)
= 53 + 183 = 236 Cylinder
```

> প্রথমে **199-এর দিকে** গেলে: 53 → 199 (146) তারপর 199 → 14 (185) = **331**।

#### (ঘ) C-SCAN (প্রথমে **199-এর দিকে**)

```
53 → 65 → 67 → 98 → 122 → 124 → 183 → 199   (146)
199 → 0 (ফেরা, 199)
0 → 14 → 37   (37)
= 146 + 199 + 37 = 382 Cylinder   (ফেরার দূরত্ব ধরে)
= 183 Cylinder                      (ফেরার দূরত্ব ধরলে না)
```

> ⚠️ **মতভেদ:** বইভেদে "ফেরার দূরত্ব" গণনায় ধরা/না-ধরা হয়। প্রশ্নে স্পষ্ট না থাকলে সাধারণত **ধরা হয় (382)**।

#### (ঙ) LOOK (প্রথমে **0-এর দিকে**)

```
53 → 37 → 14   (39)
14 → 65 → 67 → 98 → 122 → 124 → 183   (169)
= 39 + 169 = 208 Cylinder
```

> প্রথমে **উপরের দিকে** গেলে: 53 → 183 (130) তারপর 183 → 14 (169) = **299**।

#### (চ) C-LOOK (প্রথমে **উপরের দিকে**)

```
53 → 65 → 67 → 98 → 122 → 124 → 183   (130)
183 → 14 (ফেরা, 169)
14 → 37   (23)
= 130 + 169 + 23 = 322 Cylinder   (ফেরার দূরত্ব ধরে)
= 153 Cylinder                      (ধরলে না)
```

### সারসংক্ষেপ (Head = 53)

| Algorithm                  | মোট Head Movement |
| -------------------------- | ----------------- |
| FCFS                       | **640**           |
| SSTF                       | **236**           |
| SCAN (0-এর দিকে আগে)       | **236**           |
| C-SCAN (উপরে আগে, ফেরা সহ) | **382**           |
| LOOK (0-এর দিকে আগে)       | **208**           |
| C-LOOK (উপরে আগে, ফেরা সহ) | **322**           |

## 11.3 RAID (Redundant Array of Independent/Inexpensive Disks)

**RAID** একাধিক Physical Disk-কে একটি Logical Unit হিসেবে জুড়ে **Performance ও/বা Reliability** বাড়ায়।

**তিনটি মূল কৌশল:**

- **Striping:** Data Disk জুড়ে ভাগ → **গতি বাড়ে**
- **Mirroring:** Data-র **হুবহু কপি** → **নির্ভরযোগ্যতা**
- **Parity:** **XOR** Parity দিয়ে হারানো Data পুনরুদ্ধার

### RAID Level তুলনা

| Level             | নীতি                                    | ন্যূনতম Disk | Fault Tolerance              | Usable Capacity | মন্তব্য/ব্যবহার                        |
| ----------------- | --------------------------------------- | ------------ | ---------------------------- | --------------- | -------------------------------------- |
| **RAID 0**        | Striping                                | 2            | ❌ **নেই**                   | **N**           | সর্বোচ্চ গতি; একটি Disk গেলে সব হারায় |
| **RAID 1**        | Mirroring                               | 2            | **১টি Disk** (প্রতি জোড়ায়) | **N/2** (৫০%)   | OS/ছোট গুরুত্বপূর্ণ Data               |
| **RAID 5**        | Block Striping + **Distributed Parity** | **3**        | **১টি Disk**                 | **N − 1**       | File Server; পড়া ভালো, লেখা ধীর       |
| **RAID 6**        | Striping + **Dual Distributed Parity**  | **4**        | **২টি Disk**                 | **N − 2**       | বড় Array, উচ্চ নির্ভরযোগ্যতা          |
| **RAID 10 (1+0)** | **Mirror করে তারপর Stripe**             | **4**        | প্রতি Mirror জোড়ায় **১টি** | **N/2**         | **Database, উচ্চ I/O + নিরাপত্তা**     |

**অন্যান্য:** RAID 2 (Bit-level, Hamming Code), RAID 3 (Byte-level Striping, **Dedicated Parity Disk**), RAID 4 (**Block-level**, Dedicated Parity Disk)। RAID 5-এ Parity **সব Disk-এ ছড়ানো** (Bottleneck নেই)।

### 📐 Capacity Numerical: ৪টি 2 TB Disk

| Level            | Usable Capacity        |
| ---------------- | ---------------------- |
| RAID 0           | 4 × 2 = **8 TB**       |
| RAID 1 / RAID 10 | (4 × 2)/2 = **4 TB**   |
| RAID 5           | (4 − 1) × 2 = **6 TB** |
| RAID 6           | (4 − 2) × 2 = **4 TB** |

### গুরুত্বপূর্ণ ধারণা

- **RAID 5 Write Penalty:** একটি ছোট Write-এ **৪টি I/O** (পুরনো Data ও Parity পড়া + নতুন Data ও Parity লেখা); **RAID 6**-এ ৬টি।
- **Hot Spare:** অপেক্ষায় থাকা অতিরিক্ত Disk, Failure-এ স্বয়ংক্রিয়ভাবে **Rebuild** শুরু।
- **Hardware RAID** (RAID Controller) vs **Software RAID** (OS দিয়ে)।
- ❗ **RAID ≠ Backup:** RAID শুধু Disk Failure থেকে বাঁচায়; **মুছে ফেলা, Virus/Ransomware, ভুল পরিবর্তন, আগুন/বন্যা** থেকে নয়।

> 🏦 **Data Centre/Banking:** Database ও Transaction-ভারী কাজে সাধারণত **RAID 10**; Archive/File Storage-এ **RAID 5/6**; তবে **Backup ও DR (Disaster Recovery) Site** আলাদাভাবে অপরিহার্য।

## 11.4 ❗ Common Confusions & Exam Traps (Disk/RAID)

1. **Access Time = Seek + Rotational Latency + Transfer।**
2. **SSTF-এ Starvation সম্ভব; FCFS-এ নেই।**
3. **SSTF সবসময় Optimal নয়।**
4. **SCAN = Elevator; LOOK শেষ Request পর্যন্ত, প্রান্ত পর্যন্ত নয়।**
5. **C-SCAN/C-LOOK = একদিকে সেবা, ফেরার সময় সেবা নেই।**
6. **C-SCAN সমান Wait Time দেয়।**
7. **RAID 0 = কোনো Redundancy নেই** (নামে "Redundant" থাকলেও)।
8. **RAID 5 → N−1; RAID 6 → N−2; RAID 1/10 → N/2।**
9. **RAID 5 ন্যূনতম 3 Disk; RAID 6 ও RAID 10 ন্যূনতম 4।**
10. **RAID Backup নয়।**
11. **RAID 10 = Mirror-এর উপর Stripe (1+0)।**

## 11.5 ⚡ Quick Revision (Disk/RAID)

- **Head Movement (উদাহরণ):** FCFS 640 → SSTF/SCAN 236 → LOOK 208।
- **RAID মনে রাখুন:** **0 = গতি, 1 = কপি, 5 = ১ Parity, 6 = ২ Parity, 10 = Mirror+Stripe**।
- **ন্যূনতম Disk:** **2-2-3-4-4** (RAID 0, 1, 5, 6, 10)।

---

# 12. Linux ও Windows Basics

## 12.1 Linux: পরিচিতি

- **Linux Kernel** তৈরি করেন **Linus Torvalds (1991)**; **GNU Project (Richard Stallman)**-এর টুলসহ মিলে **GNU/Linux**।
- **UNIX-like**, **Open Source (GPL লাইসেন্স)**, **Multi-user, Multitasking**, **Case-sensitive**।
- **Kernel: Monolithic (Modular)**। **Android** Linux Kernel-ভিত্তিক।
- **Distribution (Distro):** Kernel + Tools + Package Manager।

| Distro পরিবার | উদাহরণ                                      | Package Manager       | Package ফরম্যাট |
| ------------- | ------------------------------------------- | --------------------- | --------------- |
| **Debian**    | Debian, **Ubuntu**, Linux Mint              | **apt** (`dpkg`)      | `.deb`          |
| **Red Hat**   | **RHEL**, Fedora, CentOS Stream, Rocky/Alma | **yum / dnf** (`rpm`) | `.rpm`          |
| **SUSE**      | openSUSE, SLES                              | **zypper**            | `.rpm`          |
| **Arch**      | Arch, Manjaro                               | **pacman**            | —               |

> **Package Manager:** Software ইনস্টল/আপডেট/মোছা এবং **Dependency** সামলায়। (`sudo apt install nginx`, `sudo dnf install httpd`)

## 12.2 Linux Directory Structure (FHS)

```
/                  ← Root (সবকিছুর শুরু)
├── bin   ├── sbin   ├── etc   ├── home   ├── root
├── var   ├── tmp    ├── usr   ├── lib    ├── dev
├── proc  ├── sys    ├── mnt   ├── media  ├── boot  ├── opt
```

| Directory        | কাজ                                                                 |
| ---------------- | ------------------------------------------------------------------- |
| **/**            | **Root Directory** (সবকিছুর মূল)                                    |
| **/bin**         | জরুরি **User কমান্ড** (`ls`, `cp`, `cat`)                           |
| **/sbin**        | **System Admin কমান্ড** (`fdisk`, `reboot`)                         |
| **/etc**         | **Configuration ফাইল** (`/etc/passwd`, `/etc/shadow`, `/etc/fstab`) |
| **/home**        | সাধারণ **User-দের Home** (`/home/rakib`)                            |
| **/root**        | **root User-এর Home** (≠ `/`)                                       |
| **/var**         | **পরিবর্তনশীল Data**: Log (`/var/log`), Mail, Spool                 |
| **/tmp**         | **অস্থায়ী** ফাইল                                                   |
| **/usr**         | User Program, Library, Document                                     |
| **/lib**         | **Shared Library**                                                  |
| **/dev**         | **Device ফাইল** (`/dev/sda`)                                        |
| **/proc**        | **Virtual FS** — চলমান Process ও Kernel তথ্য (`/proc/cpuinfo`)      |
| **/sys**         | Kernel/Device তথ্য (Virtual)                                        |
| **/mnt, /media** | **Mount Point** (অস্থায়ী/Removable)                                |
| **/boot**        | **Kernel ও Bootloader (GRUB)** ফাইল                                 |
| **/opt**         | ঐচ্ছিক/তৃতীয়-পক্ষ Software                                         |

> **"Everything is a file"** — Device, Directory, Process-তথ্যও ফাইলের রূপে।
> **Device নাম:** `/dev/sda` (১ম Disk), `/dev/sda1` (১ম Partition), `/dev/sdb`।

## 12.3 গুরুত্বপূর্ণ Linux Commands

| ক্যাটাগরি       | কমান্ড                                                             | কাজ                             |
| --------------- | ------------------------------------------------------------------ | ------------------------------- |
| **নেভিগেশন**    | `pwd`                                                              | বর্তমান Directory দেখা          |
|                 | `ls`, `ls -l`, `ls -a`                                             | তালিকা / বিস্তারিত / লুকানো সহ  |
|                 | `cd`                                                               | Directory বদল (`cd ..`, `cd ~`) |
| **ফাইল/Dir**    | `mkdir`, `rmdir`                                                   | তৈরি / খালি Dir মোছা            |
|                 | `touch`                                                            | খালি ফাইল তৈরি/Timestamp বদল    |
|                 | `cp`, `mv`, `rm` (`rm -r` Directory সহ)                            | কপি / সরানো-নাম বদল / মোছা      |
| **দেখা**        | `cat`, `less`, `more`, `head`, `tail`                              | ফাইলের বিষয়বস্তু               |
| **খোঁজা**       | `grep`                                                             | Text Pattern খোঁজা              |
|                 | `find`                                                             | ফাইল খোঁজা                      |
| **Permission**  | `chmod`, `chown`, `chgrp`                                          | Permission / মালিক / গ্রুপ বদল  |
| **Process**     | `ps` (`ps aux`), `top`, `kill` (`kill -9 PID`), `jobs`, `bg`, `fg` | Process দেখা/নিয়ন্ত্রণ         |
| **Disk**        | `df` (`df -h`)                                                     | **Disk-এর Filesystem ব্যবহার**  |
|                 | `du` (`du -sh`)                                                    | **Directory/ফাইলের আকার**       |
|                 | `mount`, `umount`                                                  | File System Mount/Unmount       |
| **Link**        | `ln` / `ln -s`                                                     | **Hard / Soft Link**            |
| **Archive**     | `tar -cvf a.tar dir/`                                              | Archive তৈরি                    |
|                 | `tar -xvf a.tar`                                                   | Extract                         |
|                 | `tar -czvf a.tar.gz dir/`                                          | gzip সহ                         |
| **ব্যবহারকারী** | `sudo`, `su`, `whoami`, `passwd`, `useradd`                        |                                 |
| **সিস্টেম**     | `uname -a`, `free`, `uptime`, `date`, `man`, `history`             |                                 |
| **নেটওয়ার্ক**  | `ping`, `ifconfig`/`ip a`, `ssh`, `scp`, `netstat`/`ss`            |                                 |
| **সার্ভিস**     | `systemctl start/stop/status nginx`                                | systemd দিয়ে Service           |

**Pipe ও Redirection:**

```
ls | grep txt        # Pipe: আগের আউটপুট পরের ইনপুট
echo hi > f.txt      # Overwrite
echo hi >> f.txt     # Append
cmd < input.txt      # Input
cmd 2> err.log       # Error Redirect
```

> **Wildcard:** `*` (যেকোনো), `?` (একটি অক্ষর)। **`rm -rf /`** ভয়ংকর (সব মুছতে পারে)।

## 12.4 Linux File Permission

`ls -l` আউটপুট:

```
-rwxr-xr--  1  rakib  dev  4096  Dec 06  script.sh
│└┬┘└┬┘└┬┘
│ │  │  └── Others  (r--)
│ │  └───── Group   (r-x)
│ └──────── Owner   (rwx)
└────────── ফাইলের ধরন
```

| প্রথম অক্ষর | অর্থ                     |
| ----------- | ------------------------ |
| `-`         | Regular File             |
| `d`         | Directory                |
| `l`         | Symbolic Link            |
| `c` / `b`   | Character / Block Device |

**বিট মান:** **r = 4, w = 2, x = 1** (না থাকলে 0)

```
rwx = 4+2+1 = 7      r-x = 4+0+1 = 5
rw- = 4+2+0 = 6      r-- = 4+0+0 = 4
```

### 📐 Numerical

- `chmod 754 file` → Owner **7 (rwx)**, Group **5 (r-x)**, Others **4 (r--)** → `rwxr-xr--`
- `chmod 755` → `rwxr-xr-x` (সাধারণ Script/Directory)
- `chmod 644` → `rw-r--r--` (সাধারণ ফাইল)
- `chmod 600` → `rw-------` (গোপন Key)
- `chmod 777` → সবাইকে সব অনুমতি (ঝুঁকিপূর্ণ)
- **Symbolic:** `chmod u+x file` (Owner-কে Execute), `chmod go-w file`, `chmod a+r file`
- `-rw-r-----` = 6-4-0 = **640**

**`umask` (ডিফল্ট Permission মাস্ক):**

```
নতুন ফাইল = 666 − umask      নতুন Directory = 777 − umask
umask 022 → ফাইল 644 (rw-r--r--),  Directory 755 (rwxr-xr-x)
```

**Directory Permission:** `r` = তালিকা দেখা (`ls`), `w` = ভেতরে ফাইল তৈরি/মোছা, `x` = ভেতরে ঢোকা (`cd`)।

**বিশেষ Permission:** **SUID (4)** — মালিকের অধিকারে চলে (`/usr/bin/passwd`); **SGID (2)**; **Sticky Bit (1)** — শুধু মালিক নিজের ফাইল মুছতে পারে (`/tmp`, `drwxrwxrwt`)।

## 12.5 Shell ও অন্যান্য Linux ধারণা

**Shell** হলো **Command Interpreter** — User ও Kernel-এর মধ্যে Interface (CLI)।

| Shell                   | বর্ণনা                                               |
| ----------------------- | ---------------------------------------------------- |
| **bash**                | **Bourne Again Shell** — অধিকাংশ Linux-এর **ডিফল্ট** |
| **sh**                  | মূল **Bourne Shell**                                 |
| **zsh**                 | উন্নত (macOS-এর ডিফল্ট, Catalina থেকে)               |
| **csh/tcsh, ksh, fish** | অন্যান্য                                             |

- **Prompt:** সাধারণ User → `$`; **root** → `#`।
- **root User:** **UID 0**, সর্বোচ্চ ক্ষমতা। **`sudo`** দিয়ে সাময়িকভাবে।
- **User তথ্য:** `/etc/passwd` (অ্যাকাউন্ট), **`/etc/shadow`** (এনক্রিপ্টেড পাসওয়ার্ড), `/etc/group`।
- **Linux Boot:** BIOS/UEFI → **GRUB** → Kernel → **systemd (PID 1)** (Part 1 দেখুন)।
- **Environment Variable:** `PATH`, `HOME`, `USER`; `echo $PATH`।
- **cron/crontab:** নির্ধারিত সময়ে কাজ চালানো।
- **Log:** `/var/log` (যেমন `/var/log/syslog`, `/var/log/auth.log`/`secure`)।

## 12.6 Windows Basics

- **Microsoft Windows** — **Proprietary (Closed Source)**, **Windows NT** পরিবার; Kernel **Hybrid**; ডিফল্ট FS **NTFS**; **Drive Letter** (C:, D:); Path-এ **Backslash `\`**; **Case-insensitive (Case-preserving)**।
- Server সংস্করণ: **Windows Server** (2016/2019/2022/2025)।

### গুরুত্বপূর্ণ Windows উপাদান

| উপাদান                                 | বিবরণ                                                                                      |
| -------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Registry**                           | Windows ও Application-এর **Configuration-এর Hierarchical Database**; Editor: **`regedit`** |
| **Task Manager**                       | Process, Performance, Startup দেখা/বন্ধ করা; **`Ctrl+Shift+Esc`**                          |
| **Windows Services**                   | Background-এ চলা প্রোগ্রাম; **`services.msc`**                                             |
| **Event Viewer**                       | System/Application/Security **Log**; `eventvwr`                                            |
| **Device Manager**                     | Hardware ও Driver; `devmgmt.msc`                                                           |
| **Control Panel / Settings**           | সিস্টেম কনফিগারেশন                                                                         |
| **Windows Update, Microsoft Defender** | আপডেট, অ্যান্টি-ম্যালওয়্যার                                                               |
| **BitLocker**                          | **Full-disk Encryption**                                                                   |
| **UAC (User Account Control)**         | Admin অনুমতির আগে সতর্কতা                                                                  |
| **Safe Mode**                          | ন্যূনতম Driver নিয়ে চালু (সমস্যা সমাধানে)                                                 |

**Registry-র পাঁচটি Root Key (Hive):**

- **HKEY_LOCAL_MACHINE (HKLM)** — মেশিন-ব্যাপী
- **HKEY_CURRENT_USER (HKCU)** — বর্তমান User
- **HKEY_CLASSES_ROOT (HKCR)** — ফাইল-সংযুক্তি
- **HKEY_USERS (HKU)** — সব User-এর Profile
- **HKEY_CURRENT_CONFIG (HKCC)** — বর্তমান Hardware প্রোফাইল

### Command Prompt vs PowerShell

| বিষয়       | **Command Prompt (cmd.exe)**                       | **PowerShell**                                                              |
| ----------- | -------------------------------------------------- | --------------------------------------------------------------------------- |
| ধরন         | পুরনো **Text-ভিত্তিক** Shell                       | আধুনিক, **Object-ভিত্তিক** Shell + Scripting Language                       |
| Pipeline    | **Text** পাঠায়                                    | **.NET Object** পাঠায়                                                      |
| কমান্ড      | `dir`, `cd`, `copy`, `del`, `ipconfig`, `tasklist` | **Cmdlet (Verb-Noun):** `Get-Process`, `Get-Service`, `Set-ExecutionPolicy` |
| Script      | `.bat`, `.cmd`                                     | `.ps1`                                                                      |
| ক্ষমতা      | সীমিত                                              | **শক্তিশালী** (Admin, Automation, Remote)                                   |
| প্ল্যাটফর্ম | Windows                                            | Windows ও (PowerShell 7+) **Cross-platform**                                |

**কিছু CMD কমান্ড:** `ipconfig`, `ping`, `tasklist`, `taskkill`, `chkdsk` (Disk পরীক্ষা), `sfc /scannow` (System File Checker), `netstat`।

### Active Directory (AD) — সংক্ষেপে

- Microsoft-এর **Directory Service**; **Windows Domain**-এ **কেন্দ্রীয়** User/Computer/Resource **Authentication ও Authorization**।
- **Domain Controller (DC):** AD চালানো Server।
- **Group Policy (GPO)**, **Kerberos** (Authentication), **LDAP** (Directory Protocol)।
- **Windows Server**-এর অংশ; বড় প্রতিষ্ঠান/ব্যাংকের অভ্যন্তরীণ নেটওয়ার্কে সাধারণ।

## 12.7 📊 Linux vs Windows

| বিষয়            | **Linux**                                 | **Windows**                     |
| ---------------- | ----------------------------------------- | ------------------------------- |
| লাইসেন্স         | **Open Source (GPL), সাধারণত বিনামূল্যে** | **Proprietary, সাধারণত পেইড**   |
| Kernel           | **Monolithic (Modular)**                  | **Hybrid (NT)**                 |
| ডিফল্ট FS        | **ext4 / XFS**                            | **NTFS**                        |
| Case Sensitivity | **Case-sensitive**                        | Case-insensitive                |
| Path             | `/` (Forward slash)                       | `\` (Backslash)                 |
| Device/Drive     | `/dev/sda`, একটি Root Tree                | `C:`, `D:` Drive Letter         |
| Admin            | **root**                                  | **Administrator**               |
| GUI              | ঐচ্ছিক (CLI বেশি)                         | সমন্বিত                         |
| Package          | apt/yum/dnf                               | Windows Installer/Store/winget  |
| Shell            | bash, zsh                                 | cmd, **PowerShell**             |
| সার্ভারে         | **খুবই প্রচলিত** (Web, DB, Cloud)         | AD, Exchange, File/App Server   |
| Customization    | **উচ্চ**                                  | সীমিত                           |
| Malware ঝুঁকি    | তুলনামূলক কম (Desktop-এ ব্যবহারকারী কম)   | **বেশি** (বহুল ব্যবহারের কারণে) |

## 12.8 🏦 Banking / Bangladesh Context

- **Server OS:** Banking ও Data Centre-এ **Linux (RHEL, Ubuntu Server)** ও **Windows Server** দুটোই ব্যবহৃত; **Windows Server + Active Directory** অভ্যন্তরীণ User ও Access Management-এ; **Linux** Web/Application/Database Server-এ।
- **Security Hardening:** অপ্রয়োজনীয় Service বন্ধ, **Patch/Update**, **Least Privilege (কম ক্ষমতা)**, শক্ত পাসওয়ার্ড, **Log Monitoring (`/var/log`, Event Viewer)**।
- **Virtualization/Cloud:** Hypervisor-এর উপর একাধিক Linux/Windows VM।

## 12.9 ❗ Common Confusions & Exam Traps (Linux/Windows)

1. **`/root` ≠ `/`** — `/root` হলো root User-এর Home; `/` হলো Root Directory।
2. **`/etc` = Configuration; `/var` = পরিবর্তনশীল (Log); `/proc` = Virtual (Process তথ্য)।**
3. **`ln` = Hard Link; `ln -s` = Soft Link।**
4. **`chmod 755` ≠ `chmod 775`**; **r=4, w=2, x=1**।
5. **নতুন ফাইলের ডিফল্ট `666 − umask`; Directory-র `777 − umask`।** (umask 022 → ফাইল **644**)
6. **`df` = Disk Free (Filesystem); `du` = Disk Usage (ফাইল/Dir আকার)।**
7. **`kill -9` = SIGKILL (জোর করে)।**
8. **Linux Case-sensitive; Windows Case-insensitive।**
9. **PowerShell Object-ভিত্তিক; CMD Text-ভিত্তিক।**
10. **Registry = Windows-এর Configuration Database; Linux-এ সমতুল্য `/etc` ফাইল।**
11. **Windows Kernel = Hybrid; Linux = Monolithic।**
12. **GNU (Stallman) ও Linux Kernel (Torvalds) আলাদা প্রজেক্ট।**

## 12.10 ⚡ Quick Revision (Linux/Windows)

- **Permission:** **r=4, w=2, x=1**; `755`/`644`/`777`।
- **umask 022 → ফাইল 644, Dir 755।**
- **Directory:** `/etc` কনফিগ | `/var` লগ | `/home` ইউজার | `/dev` ডিভাইস | `/proc` প্রসেস।
- **Windows:** Registry (`regedit`) | Services (`services.msc`) | Task Manager (`Ctrl+Shift+Esc`)।
- **AD = Domain-এ কেন্দ্রীয় Authentication।**

---

# 13. 📝 Important MCQs (Part 3) — 20টি

> **Difficulty:** Easy 6 | Medium 8 | Tricky 6 — **উত্তর বণ্টন:** ক=5, খ=5, গ=5, ঘ=5

**Q1. (Easy)** Demand Paging-এ কোনো Page Memory-তে আনা হয়—
ক) যখন সেটি প্রথমবার প্রয়োজন (Reference) হয় খ) Process শুরুর আগেই সব Page গ) যখন Disk পূর্ণ হয় ঘ) প্রতিটি Context Switch-এ
**✅ উত্তর: ক)**
_ব্যাখ্যা:_ Demand Paging "Lazy" — প্রয়োজন না হলে Page আনা হয় না।
❌ খ) এটি Pre-paging/সম্পূর্ণ Load। ❌ গ) Disk-পূর্ণ হওয়ার সাথে সম্পর্ক নেই। ❌ ঘ) Context Switch-এর সাথে সম্পর্কহীন।

**Q2. (Medium)** Reference String `7,0,1,2,0,3,0,4,2,3,0,3,2,1,2,0,1,7,0,1` এবং ৩টি Frame-এ **FIFO** Page Replacement-এ Page Fault কত?
ক) 9 খ) 12 গ) 15 ঘ) 20
**✅ উত্তর: গ) 15**
_ব্যাখ্যা:_ ২০টির মধ্যে ৫টি Hit (পজিশন 5, 12, 13, 16, 17) → 20 − 5 = 15 Fault।
❌ ক) 9 হলো **Optimal**-এর। ❌ খ) 12 হলো **LRU**-র। ❌ ঘ) 20 হলে একটিও Hit হতো না।

**Q3. (Medium)** Frame সংখ্যা বাড়ালে Page Fault **বেড়ে যাওয়া** (Belady's Anomaly) কোন Algorithm-এ ঘটতে পারে?
ক) LRU খ) Optimal গ) FIFO ঘ) Stack-ভিত্তিক সব Algorithm
**✅ উত্তর: গ) FIFO**
_ব্যাখ্যা:_ FIFO Stack Algorithm নয়।
❌ ক) LRU Stack Algorithm। ❌ খ) Optimal Stack Algorithm। ❌ ঘ) Stack Algorithm-এ Belady ঘটে না।

**Q4. (Medium)** Thrashing বলতে কী বোঝায়?
ক) CPU অতিরিক্ত গরম হওয়া খ) Deadlock-এর একটি রূপ গ) Process-কে প্রয়োজনের চেয়ে বেশি Frame দেওয়া ঘ) Process Execution-এর চেয়ে Paging-এ বেশি সময় ব্যয় করা, ফলে CPU Utilization কমে যাওয়া
**✅ উত্তর: ঘ)**
_ব্যাখ্যা:_ Frame অপর্যাপ্ত হলে ঘন ঘন Page Fault।
❌ ক) Hardware-সংক্রান্ত, সম্পর্কহীন। ❌ খ) Deadlock-এ Process Block থাকে, Paging-এ ব্যস্ত নয়। ❌ গ) বেশি Frame হলে Thrashing কমে।

**Q5. (Tricky)** Memory Access Time = 200 ns; Page Fault Service Time = 8 ms; Page Fault Rate p = 1/1000। EAT কত?
ক) 200 ns খ) প্রায় 8.2 μs (8199.8 ns) গ) 8 ms ঘ) প্রায় 8.2 ms
**✅ উত্তর: খ)**
_ব্যাখ্যা:_ EAT = 0.999 × 200 + 0.001 × 8,000,000 = 199.8 + 8000 = 8199.8 ns।
❌ ক) Page Fault উপেক্ষা। ❌ গ) এটি শুধু Fault Service Time। ❌ ঘ) এককে (ms/μs) গোলমাল — মান 8.2 **μs**।

**Q6. (Medium)** UNIX/Linux-এর inode-এ নিচের কোনটি **থাকে না**?
ক) Owner (UID) খ) File Size গ) File-এর নাম ঘ) Data Block-এর Pointer
**✅ উত্তর: গ) File-এর নাম**
_ব্যাখ্যা:_ নাম থাকে Directory Entry-তে (নাম → inode নম্বর)।
❌ ক, খ, ঘ — তিনটিই inode-এর Metadata।

**Q7. (Tricky)** একটি ফাইলের Hard Link ও Soft Link তৈরির পর **মূল ফাইলটি মুছে ফেললে** কী ঘটে?
ক) দুটোই আগের মতো কাজ করে খ) দুটোই নষ্ট হয় গ) Hard Link নষ্ট, Soft Link কাজ করে ঘ) Hard Link-এ Data অক্ষত থাকে, Soft Link Dangling হয়
**✅ উত্তর: ঘ)**
_ব্যাখ্যা:_ Hard Link একই inode — Link Count > 0 থাকলে Data থাকে। Soft Link শুধু Path, লক্ষ্য নেই।
❌ ক) Soft Link নষ্ট হয়। ❌ খ) Hard Link নষ্ট হয় না। ❌ গ) উল্টো বলা হয়েছে।

**Q8. (Medium)** কোন File Allocation Method-এ **Direct Access সম্ভব এবং External Fragmentation নেই**?
ক) Contiguous খ) Indexed গ) Linked ঘ) কোনোটিই নয়
**✅ উত্তর: খ) Indexed**
_ব্যাখ্যা:_ Index Block থেকে যেকোনো Block সরাসরি পাওয়া যায়।
❌ ক) Contiguous-এ External Fragmentation আছে। ❌ গ) Linked-এ Direct Access নেই। ❌ ঘ) Indexed উভয় শর্ত পূরণ করে।

**Q9. (Easy)** FAT32 File System-এ একটি ফাইলের সর্বোচ্চ আকার প্রায় কত?
ক) 2 GB খ) 4 GB গ) 16 GB ঘ) 2 TB
**✅ উত্তর: খ) 4 GB (4 GiB − 1 byte)**
_ব্যাখ্যা:_ FAT32-এর ফাইল-সাইজ সীমা 32-বিট Size ফিল্ডের কারণে।
❌ ক) 2 GB পুরনো FAT16 Volume-সীমা। ❌ গ) 16 GB ভুল। ❌ ঘ) ~2 TB Volume-এর তাত্ত্বিক সীমা, ফাইলের নয়।

**Q10. (Tricky)** একটি Linux Server-এ `df -h`-এ প্রচুর খালি জায়গা দেখা যাচ্ছে, কিন্তু নতুন ফাইল তৈরিতে "No space left on device" আসছে। সবচেয়ে সম্ভাব্য কারণ?
ক) inode শেষ হয়ে গেছে খ) Swap Space খালি গ) RAM বেশি ব্যবহৃত ঘ) Kernel Panic
**✅ উত্তর: ক)**
_ব্যাখ্যা:_ প্রচুর ছোট ফাইলে inode ফুরিয়ে যায় (`df -i` দিয়ে যাচাই)।
❌ খ) Swap-এর সাথে ফাইল তৈরির সম্পর্ক নেই। ❌ গ) RAM ভরা এই ত্রুটি দেয় না। ❌ ঘ) Kernel Panic হলে সিস্টেম থেমে যায়।

**Q11. (Easy)** Disk Access Time সঠিকভাবে কোনটি?
ক) Seek Time + Transfer Time খ) Rotational Latency + Transfer Time গ) Seek Time + Rotational Latency ঘ) Seek Time + Rotational Latency + Transfer Time
**✅ উত্তর: ঘ)**
_ব্যাখ্যা:_ তিনটি উপাদানের যোগফল।
❌ ক, খ, গ — একটি উপাদান বাদ পড়েছে।

**Q12. (Medium)** Cylinder 0–199; Request: 98, 183, 37, 122, 14, 124, 65, 67; Head = 53। **FCFS**-এ মোট Head Movement কত?
ক) 236 খ) 640 গ) 322 ঘ) 208
**✅ উত্তর: খ) 640**
_ব্যাখ্যা:_ 45+85+146+85+108+110+59+2 = 640।
❌ ক) 236 SSTF/SCAN-এর। ❌ গ) 322 C-LOOK-এর। ❌ ঘ) 208 LOOK-এর।

**Q13. (Tricky)** একই Request Queue, Head = 53, Head প্রথমে **0-এর দিকে** যাচ্ছে। **LOOK**-এ মোট Head Movement কত?
ক) 208 খ) 236 গ) 299 ঘ) 331
**✅ উত্তর: ক) 208**
_ব্যাখ্যা:_ 53→14 = 39; 14→183 = 169; মোট 208 (0 পর্যন্ত যায় না)।
❌ খ) 236 SCAN-এর (0 পর্যন্ত যায়)। ❌ গ) 299 LOOK, কিন্তু আগে **উপরের দিকে** গেলে। ❌ ঘ) 331 SCAN, আগে উপরের দিকে গেলে।

**Q14. (Medium)** ৪টি 2 TB Disk দিয়ে **RAID 5** Array-এর Usable Capacity কত?
ক) 8 TB খ) 4 TB গ) 2 TB ঘ) 6 TB
**✅ উত্তর: ঘ) 6 TB**
_ব্যাখ্যা:_ (N−1) × 2 TB = 3 × 2 = 6 TB।
❌ ক) 8 TB RAID 0-এর। ❌ খ) 4 TB RAID 1/6/10-এর। ❌ গ) 2 TB একটি Disk-এর সমান।

**Q15. (Easy)** Disk Mirroring ব্যবহৃত হয় কোন RAID Level-এ?
ক) RAID 0 খ) RAID 5 গ) RAID 1 ঘ) RAID 6
**✅ উত্তর: গ) RAID 1**
_ব্যাখ্যা:_ Data-র হুবহু কপি।
❌ ক) RAID 0 Striping, Redundancy নেই। ❌ খ, ঘ) Parity ব্যবহার করে।

**Q16. (Easy)** Linux Kernel-এর স্রষ্টা কে?
ক) Linus Torvalds খ) Dennis Ritchie গ) Richard Stallman ঘ) Bill Gates
**✅ উত্তর: ক) Linus Torvalds**
_ব্যাখ্যা:_ 1991 সালে তিনি Kernel তৈরি করেন।
❌ খ) Ritchie C ও UNIX-এর সহ-স্রষ্টা। ❌ গ) Stallman GNU Project শুরু করেন। ❌ ঘ) Gates Microsoft-এর সহ-প্রতিষ্ঠাতা।

**Q17. (Medium)** `chmod 754 file` চালালে ফাইলের Permission কী হবে?
ক) rwxr-xr-x খ) rwxrwxr-- গ) rw-r-xr-- ঘ) rwxr-xr--
**✅ উত্তর: ঘ) rwxr-xr--**
_ব্যাখ্যা:_ 7 = rwx, 5 = r-x, 4 = r--।
❌ ক) এটি 755। ❌ খ) এটি 774। ❌ গ) এটি 654।

**Q18. (Easy)** Linux-এ System Configuration ফাইল সাধারণত কোন Directory-তে থাকে?
ক) /bin খ) /var গ) /etc ঘ) /dev
**✅ উত্তর: গ) /etc**
_ব্যাখ্যা:_ `/etc/passwd`, `/etc/fstab` ইত্যাদি।
❌ ক) /bin জরুরি কমান্ড। ❌ খ) /var পরিবর্তনশীল Data/Log। ❌ ঘ) /dev Device ফাইল।

**Q19. (Tricky)** Windows PowerShell সম্পর্কে কোন তথ্যটি সঠিক?
ক) Object-ভিত্তিক Pipeline ও Verb-Noun Cmdlet ব্যবহার করে খ) শুধু Text পাঠায়, Batch-ফাইলের সমতুল্য গ) Active Directory-র একটি অংশ ঘ) শুধু Linux-এর Shell
**✅ উত্তর: ক)**
_ব্যাখ্যা:_ যেমন `Get-Process` Object ফেরত দেয়।
❌ খ) এটি Command Prompt-এর বৈশিষ্ট্য। ❌ গ) AD আলাদা Directory Service। ❌ ঘ) এটি Windows-এর (এবং PowerShell 7+ Cross-platform)।

**Q20. (Tricky)** `umask 022` সেট থাকলে নতুন তৈরি সাধারণ **ফাইলের** ডিফল্ট Permission কত?
ক) 755 খ) 644 গ) 666 ঘ) 022
**✅ উত্তর: খ) 644**
_ব্যাখ্যা:_ ফাইলের ভিত্তি 666; 666 − 022 = 644।
❌ ক) 755 নতুন **Directory**-র ডিফল্ট। ❌ গ) 666 Mask প্রয়োগের আগের মান। ❌ ঘ) 022 নিজেই Mask।

---

# 14. ✅ Part 3 — Last-Minute Revision Sheet

| বিষয়                         | মনে রাখুন                                                    |
| ----------------------------- | ------------------------------------------------------------ |
| Demand Paging                 | **প্রয়োজনে তবেই Page আনা (Lazy)**                           |
| Page Fault ধাপ                | Trap → বৈধ? → Free Frame → Disk Read → Table আপডেট → Restart |
| EAT (Fault সহ)                | **(1−p)·ma + p·fault_time**                                  |
| Fault ক্রম (উদাহরণ)           | **OPT 9 < LRU 12 < FIFO 15**                                 |
| Belady                        | **FIFO**; 1,2,3,4,1,2,5,1,2,3,4,5 → **3F=9, 4F=10**          |
| Stack Algorithm               | **LRU, Optimal** (Belady নেই)                                |
| Thrashing                     | **Paging-এ বেশি সময়; Multiprogramming কমাও**                |
| Contiguous / Linked / Indexed | **Ext.Frag / No Direct / Direct+Index Overhead**             |
| Directory                     | **Tree-structured = সবচেয়ে প্রচলিত**                        |
| inode                         | **Metadata; নাম ও Data নেই**                                 |
| Hard vs Soft                  | **Same inode vs Path; Hard অন্য FS-এ নয়**                   |
| FAT32                         | **4 GB File Limit, Journaling নেই**                          |
| ext4 / NTFS                   | **Linux / Windows (Journaling)**                             |
| Disk Access Time              | **Seek + Rotational Latency + Transfer**                     |
| Head Movement (53)            | **FCFS 640, SSTF 236, SCAN 236, LOOK 208**                   |
| RAID Capacity                 | **R0=N, R1/R10=N/2, R5=N−1, R6=N−2**                         |
| RAID ন্যূনতম Disk             | **2-2-3-4-4**                                                |
| RAID ≠                        | **Backup নয়**                                               |
| Permission                    | **r=4 w=2 x=1; 754 = rwxr-xr--**                             |
| umask 022                     | **ফাইল 644, Directory 755**                                  |
| Linux Dir                     | `/etc` কনফিগ, `/var` লগ, `/proc` প্রসেস, `/root` ≠ `/`       |
| Windows                       | **Registry, Services, Task Manager, AD**                     |
| PowerShell                    | **Object-ভিত্তিক, Cmdlet**                                   |

---

## 🎯 সম্পূর্ণ Chapter-এর চূড়ান্ত পরামর্শ

1. **Calculation ঝালাই:** FCFS/SJF/SRTF/RR Gantt, Banker's Algorithm, FIFO/LRU/Optimal, Disk Scheduling, EAT, Page Table/inode Size।
2. **Differences:** Process vs Thread, Paging vs Segmentation, Mutex vs Semaphore, Hard vs Soft Link, RAID Level-সমূহ, Linux vs Windows।
3. **Trap-সমূহ বারবার পড়ুন:** Zombie/Orphan, Unsafe ≠ Deadlock, Belady, inode-এ নাম নেই, RAID ≠ Backup।
4. তিনটি Part মিলিয়ে মোট **৬০টি MCQ** একবার নিজে সমাধান করে দেখুন।

_📚 Operating Systems চ্যাপ্টার সম্পূর্ণ (Part 1 + Part 2 + Part 3)।_
