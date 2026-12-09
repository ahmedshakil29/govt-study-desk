# ch06-OS - Part 2

# Operating Systems — Exam Notes (Part 2)

**Bangladesh Bank Assistant Director (ICT) | BCS | সরকারি IT Recruitment**
**Part 2 কভার করে:** (5) CPU Scheduling → (6) Process Synchronization → (7) Deadlock → (8) Memory Management

> 📌 প্রতিটি ভুল উত্তরে **0.25** কাটা যায়। তাই **Calculation-এর ধাপ, Differences ও Exam Traps** বেশি গুরুত্ব পেয়েছে।
> ⚠️ চিহ্নিত অংশে বই/সোর্সে মতভেদ আছে।

---

# 5. CPU Scheduling

## 5.1 Topic Introduction

**CPU Scheduling** is the method by which the OS decides which process in the **Ready Queue** will be allocated the CPU next.

- Multiprogramming-এ CPU-কে সবসময় ব্যস্ত রাখাই লক্ষ্য।
- **CPU–I/O Burst Cycle:** Process-এর কাজ CPU Burst ও I/O Burst পালাক্রমে ঘটে।
- **I/O-bound** Process: ছোট CPU Burst, বেশি I/O। **CPU-bound** Process: বড় CPU Burst।
- **Short-term Scheduler** CPU Scheduling করে; **Dispatcher** নির্বাচিত Process-কে CPU দেয় (Context switch, User mode-এ ফেরা, সঠিক জায়গা থেকে শুরু)। Dispatcher-এর সময় = **Dispatch Latency**।

### Preemptive vs Non-Preemptive

| বিষয়             | **Non-Preemptive**                                      | **Preemptive**                             |
| ----------------- | ------------------------------------------------------- | ------------------------------------------ |
| CPU কখন ছাড়া হয় | Process **নিজে ছাড়লে** (শেষ বা I/O)                    | OS **জোর করে** কেড়ে নিতে পারে             |
| Overhead          | কম                                                      | **বেশি** (Context switch)                  |
| Response          | ধীর হতে পারে                                            | ভালো                                       |
| উদাহরণ            | FCFS, Non-preemptive SJF, Non-preemptive Priority, HRRN | **SRTF, Preemptive Priority, Round Robin** |

> CPU Scheduling-এর সিদ্ধান্ত যে ৪ ক্ষেত্রে হয়: (১) Running → Waiting, (২) Running → Ready, (৩) Waiting → Ready, (৪) Process শেষ। **শুধু (১) ও (৪)** হলে Non-preemptive; (২) বা (৩)-ও হলে Preemptive।

## 5.2 Scheduling Terms ও Formulas

| শব্দ                      | অর্থ                                     |
| ------------------------- | ---------------------------------------- |
| **Arrival Time (AT)**     | Ready Queue-তে ঢোকার সময়                |
| **Burst Time (BT)**       | CPU-তে মোট প্রয়োজনীয় সময়              |
| **Completion Time (CT)**  | শেষ হওয়ার সময়                          |
| **Turnaround Time (TAT)** | Submit থেকে শেষ পর্যন্ত মোট সময়         |
| **Waiting Time (WT)**     | Ready Queue-তে অপেক্ষার মোট সময়         |
| **Response Time (RT)**    | AT থেকে **প্রথমবার CPU পাওয়া** পর্যন্ত  |
| **Throughput**            | প্রতি একক সময়ে শেষ হওয়া Process সংখ্যা |
| **CPU Utilization**       | CPU কত % ব্যস্ত                          |

```
TAT = CT − AT
WT  = TAT − BT
RT  = (প্রথমবার CPU পাওয়ার সময়) − AT

Average TAT = (ΣTAT) / n
Average WT  = (ΣWT) / n

Optimize:  Maximize → CPU Utilization, Throughput
           Minimize → TAT, WT, Response Time
```

> ❗ **Non-preemptive** Algorithm-এ **WT = RT** (একবার CPU পেলে শেষ পর্যন্ত চলে)। **Preemptive**-এ RT ≠ WT সাধারণত।

## 5.3 FCFS (First Come First Served)

- **Non-preemptive**; Arrival Order অনুযায়ী; **FIFO Queue** দিয়ে বাস্তবায়ন।
- ❌ **Convoy Effect:** ছোট Process-রা একটি বড় CPU-bound Process-এর পেছনে আটকে থাকে → Average WT বেশি, Utilization কমে।
- Starvation **নেই**।

## 5.4 SJF (Shortest Job First) ও SRTF

- **SJF (Non-preemptive):** যেটির পরবর্তী CPU Burst সবচেয়ে ছোট, সেটি আগে।
- **SRTF (Shortest Remaining Time First):** **Preemptive SJF** — নতুন Process এলে তার Burst বর্তমান Process-এর **অবশিষ্ট সময়ের চেয়ে ছোট** হলে Preempt।
- ✅ নির্দিষ্ট Process-সেটের জন্য **Minimum Average Waiting Time** দেয় (**Provably Optimal**)।
- ❌ পরবর্তী Burst আগে থেকে জানা **অসম্ভব** → **অনুমান (Exponential Averaging)**:

```
τ(n+1) = α · t(n) + (1 − α) · τ(n)
t(n) = n-তম প্রকৃত Burst,  τ(n) = অনুমিত মান,  0 ≤ α ≤ 1
```

- ❌ **Starvation:** বড় Job বারবার পিছিয়ে যেতে পারে।
- Tie হলে সাধারণত **FCFS (আগে আসা)** নিয়ম।

## 5.5 Priority Scheduling

- প্রতি Process-এর একটি **Priority**; সর্বোচ্চ Priority আগে। **Preemptive বা Non-preemptive** হতে পারে।
- ⚠️ **কনভেনশন:** সাধারণত **ছোট সংখ্যা = উচ্চ Priority** (প্রশ্নে বলা না থাকলে এটাই ধরা হয়); প্রশ্নে স্পষ্ট দেখে নিন।
- SJF = Priority Scheduling-এর বিশেষ রূপ (Priority = পরবর্তী Burst-এর বিপরীত)।
- ❌ **Starvation (Indefinite Blocking):** নিম্ন Priority Process কখনো CPU না-ও পেতে পারে।
- ✅ সমাধান: **Aging** — অপেক্ষার সময়ের সাথে Priority ধীরে ধীরে বাড়ানো।

## 5.6 Round Robin (RR)

- **Preemptive FCFS + Time Quantum (Time Slice)**। **Time-sharing**-এর জন্য ডিজাইন করা।
- প্রতি Process সর্বোচ্চ **q** সময় পায়; না শেষ হলে Ready Queue-র **শেষে** যায়।
- n টি Process, Quantum q হলে কোনো Process-কে পরবর্তী পালার জন্য **(n−1)·q**-এর বেশি অপেক্ষা করতে হয় না।
- **Starvation নেই।** Response Time ভালো।
- Time Quantum-এর প্রভাব:

| Quantum       | ফল                                                 |
| ------------- | -------------------------------------------------- |
| **খুব বড়**   | **FCFS-এর মতো আচরণ**                               |
| **খুব ছোট**   | Context-switch Overhead বেশি (Processor Sharing)   |
| প্রচলিত নিয়ম | ~**80%** CPU Burst Quantum-এর চেয়ে ছোট হওয়া ভালো |

## 5.7 HRRN (সংক্ষেপে)

```
Response Ratio = (Waiting Time + Burst Time) / Burst Time
```

- **Non-preemptive**; সর্বোচ্চ Ratio আগে। **Starvation নেই** (অপেক্ষা বাড়লে Ratio বাড়ে — Aging-এর মতো)।

## 5.8 Multilevel Queue (MLQ) ও Multilevel Feedback Queue (MLFQ)

| বিষয়                    | **MLQ**                                                  | **MLFQ**                                                            |
| ------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------- |
| Queue                    | একাধিক, **আলাদা** (যেমন System, Interactive, Batch)      | একাধিক                                                              |
| Process Queue-তে         | **স্থায়ীভাবে নির্দিষ্ট**                                | **এক Queue থেকে অন্য Queue-তে যেতে পারে**                           |
| Queue-র মধ্যে Scheduling | স্থির Priority বা Time-slice                             | স্থির                                                               |
| প্রতি Queue-র Algorithm  | ভিন্ন হতে পারে (যেমন Foreground = RR, Background = FCFS) | ভিন্ন হতে পারে                                                      |
| Starvation               | নিম্ন Queue-র হতে পারে                                   | **Aging দিয়ে** কমানো যায় (দীর্ঘ অপেক্ষায় উপরের Queue-তে Promote) |
| নমনীয়তা                 | কম                                                       | **সবচেয়ে সাধারণ ও নমনীয়**                                         |

**MLFQ-এর প্যারামিটার:** Queue সংখ্যা, প্রতি Queue-র Algorithm, Promote/Demote করার নিয়ম, নতুন Process কোন Queue-তে ঢুকবে তার নিয়ম।
**নীতি:** বেশি CPU ব্যবহার করলে **নিচের Queue-তে Demote**; I/O-bound ও Interactive Process উপরের Queue-তে থাকে।

> 🐧 **Linux:** Kernel 2.6.23 থেকে **CFS (Completely Fair Scheduler)**; পরে (Kernel 6.6 থেকে) **EEVDF**-এ পরিবর্তন — পরীক্ষায় সাধারণত **CFS** আসে। 🪟 **Windows:** Priority-based **Preemptive** Scheduling, **32** Priority Level (0–31)।

## 5.9 📐 Step-by-Step Calculation

### উদাহরণ ১: FCFS, SJF, SRTF (একই ডেটা)

| Process | AT  | BT  |
| ------- | --- | --- |
| P1      | 0   | 7   |
| P2      | 2   | 4   |
| P3      | 4   | 1   |
| P4      | 5   | 4   |

#### (ক) FCFS

```
Gantt:
|     P1      |   P2   |P3|   P4   |
0             7        11 12       16
```

| Process | CT  | TAT = CT−AT | WT = TAT−BT |
| ------- | --- | ----------- | ----------- |
| P1      | 7   | 7           | 0           |
| P2      | 11  | 9           | 5           |
| P3      | 12  | 8           | 7           |
| P4      | 16  | 11          | 7           |

**Average TAT = 35/4 = 8.75 | Average WT = 19/4 = 4.75**

#### (খ) SJF (Non-preemptive)

- t=0: শুধু P1 আছে → P1 চলে 0–7।
- t=7: P2(4), P3(1), P4(4) অপেক্ষায় → সবচেয়ে ছোট **P3** (7–8)।
- t=8: P2 ও P4 দুটিরই BT 4 → **Tie → আগে আসা P2** (8–12), তারপর P4 (12–16)।

```
Gantt:
|     P1      |P3|   P2   |   P4   |
0             7  8        12       16
```

| Process | CT  | TAT | WT  |
| ------- | --- | --- | --- |
| P1      | 7   | 7   | 0   |
| P2      | 12  | 10  | 6   |
| P3      | 8   | 4   | 3   |
| P4      | 16  | 11  | 7   |

**Average TAT = 32/4 = 8 | Average WT = 16/4 = 4**

#### (গ) SRTF (Preemptive SJF)

- t=0: P1 চলে। t=2: P2 আসে (BT 4); P1-এর অবশিষ্ট 5 > 4 → **Preempt, P2 চলে**।
- t=4: P3 আসে (BT 1); P2-এর অবশিষ্ট 2 > 1 → **Preempt, P3 চলে** (4–5), শেষ।
- t=5: P4 আসে (BT 4)। অপেক্ষায়: P1(5), P2(2), P4(4) → **P2** (5–7)।
- t=7: P1(5), P4(4) → **P4** (7–11)। তারপর **P1** (11–16)।

```
Gantt:
|P1 | P2 |P3| P2 |   P4   |    P1     |
0   2    4  5    7        11          16
```

| Process | CT  | TAT | WT  |
| ------- | --- | --- | --- |
| P1      | 16  | 16  | 9   |
| P2      | 7   | 5   | 1   |
| P3      | 5   | 1   | 0   |
| P4      | 11  | 6   | 2   |

**Average TAT = 28/4 = 7 | Average WT = 12/4 = 3** ✅ (সবচেয়ে কম)
**Response Time:** P1 = 0, P2 = 0, P3 = 0, P4 = 7−5 = **2**

| Algorithm | Avg WT | Avg TAT |
| --------- | ------ | ------- |
| FCFS      | 4.75   | 8.75    |
| SJF (NP)  | 4      | 8       |
| **SRTF**  | **3**  | **7**   |

### উদাহরণ ২: Priority (Non-preemptive, সবাই AT = 0, ছোট সংখ্যা = উচ্চ Priority)

| Process | BT  | Priority |
| ------- | --- | -------- |
| P1      | 10  | 3        |
| P2      | 1   | 1        |
| P3      | 2   | 4        |
| P4      | 1   | 5        |
| P5      | 5   | 2        |

ক্রম (Priority অনুযায়ী): P2 → P5 → P1 → P3 → P4

```
Gantt:
|P2|   P5    |       P1        | P3 |P4|
0  1         6                 16   18 19
```

WT: P2 = 0, P5 = 1, P1 = 6, P3 = 16, P4 = 18 → **Average WT = 41/5 = 8.2**
TAT (AT=0 বলে = CT): 1, 6, 16, 18, 19 → **Average TAT = 60/5 = 12**

### উদাহরণ ৩: Round Robin (Time Quantum = 2, Arrival সহ)

| Process | AT  | BT  |
| ------- | --- | --- |
| P1      | 0   | 5   |
| P2      | 1   | 3   |
| P3      | 2   | 1   |
| P4      | 3   | 2   |

**ধাপ (Queue ট্র্যাকিং):**

- t=0: Queue [P1]। P1 চলে 0–2 (অবশিষ্ট 3)।
- t=2: ইতিমধ্যে P2 (t=1), P3 (t=2) এসেছে। **নতুন আসা Process আগে, Preempt হওয়া P1 পরে** → Queue [P2, P3, P1]।
- P2 চলে 2–4 (অবশিষ্ট 1)। P4 এসেছে t=3 → Queue [P3, P1, P4]; t=4-এ P2 যোগ → [P3, P1, P4, P2]।
- P3 চলে 4–5 (শেষ)। P1 চলে 5–7 (অবশিষ্ট 1) → Queue [P4, P2, P1]।
- P4 চলে 7–9 (শেষ)। P2 চলে 9–10 (শেষ)। P1 চলে 10–11 (শেষ)।

```
Gantt:
|P1|P2|P3|P1|P4|P2|P1|
0  2  4  5  7  9  10 11
```

| Process | CT  | TAT | WT  |
| ------- | --- | --- | --- |
| P1      | 11  | 11  | 6   |
| P2      | 10  | 9   | 6   |
| P3      | 5   | 3   | 2   |
| P4      | 9   | 6   | 4   |

**Average TAT = 29/4 = 7.25 | Average WT = 18/4 = 4.5**
যাচাই: মোট Burst = 5+3+1+2 = 11 = শেষ সময় ✅

### উদাহরণ ৪: RR (সবাই AT = 0): P1 = 24, P2 = 3, P3 = 3; Quantum = 4

```
|P1 |P2|P3|P1 |P1 |P1 |P1 |P1 |
0   4  7  10 14 18 22 26 30
```

CT: P1 = 30, P2 = 7, P3 = 10 → WT: P1 = 6, P2 = 4, P3 = 7 → **Average WT = 17/3 ≈ 5.67**
(তুলনা: একই ডেটা **FCFS**-এ Average WT = (0+24+27)/3 = **17**)

> ⚠️ **RR-এ Tie নিয়ম:** একই মুহূর্তে নতুন Process আসা ও Quantum শেষ হলে **নতুন Process আগে Queue-তে** — এটিই প্রচলিত। প্রশ্নে ভিন্ন নিয়ম বলা থাকলে সেটি মানুন।

## 5.10 📊 Comparison Table

| Algorithm       | Preemptive? | Starvation? | Avg WT      | বিশেষত্ব                        |
| --------------- | ----------- | ----------- | ----------- | ------------------------------- |
| **FCFS**        | ❌          | ❌          | বেশি        | **Convoy Effect**               |
| **SJF**         | ❌          | ✅          | **ন্যূনতম** | Burst অনুমান দরকার              |
| **SRTF**        | ✅          | ✅          | **ন্যূনতম** | Overhead বেশি                   |
| **Priority**    | উভয়        | ✅          | —           | **Aging** দিয়ে সমাধান          |
| **Round Robin** | ✅          | ❌          | মাঝারি      | **Time Quantum**, ভালো Response |
| **HRRN**        | ❌          | ❌          | ভালো        | (W+S)/S                         |
| **MLQ**         | —           | ✅          | —           | Queue স্থির                     |
| **MLFQ**        | ✅          | Aging-এ কমে | —           | Queue বদলানো যায়               |

## 5.11 ❗ Common Confusions & Exam Traps (CPU Scheduling)

1. **Convoy Effect = FCFS**; **Starvation = SJF/SRTF/Priority**; **RR-এ Starvation নেই।**
2. **Minimum Average WT = SJF/SRTF** (Provably Optimal)।
3. **WT ≠ TAT ≠ RT**: TAT = CT − AT; WT = TAT − BT; RT = প্রথম CPU − AT।
4. **Non-preemptive-এ WT = RT।**
5. **Time Quantum খুব বড় → FCFS**; **খুব ছোট → Context-switch Overhead।**
6. **Idle Time:** পরবর্তী Process না এলে Gantt Chart-এ **Idle** থাকে — CT হিসাবে ধরুন।
7. SJF-এ **Burst অগ্রিম জানা অসম্ভব**, তাই অনুমান (Exponential Averaging) ব্যবহৃত হয়।
8. **Priority: ছোট সংখ্যা = উচ্চ Priority** (প্রশ্নে স্পষ্ট না হলে)।
9. **Preemptive Priority**-তে নতুন উচ্চতর Priority Process আসামাত্র CPU কেড়ে নেয়।
10. **Aging** Starvation-এর সমাধান, Deadlock-এর নয়।

## 5.12 ⚡ Quick Revision (CPU Scheduling)

- **Formula:** `TAT = CT − AT`, `WT = TAT − BT`, `RT = First CPU − AT`।
- **একলাইনে:** FCFS = Convoy | SJF = Optimal | SRTF = Preemptive SJF | Priority = Aging | RR = Time-sharing | MLFQ = Feedback।
- **Mnemonic (Starvation-প্রবণ):** **"SPS"** = **S**JF, **P**riority, **S**RTF।

---

# 6. Process Synchronization

## 6.1 Topic Introduction

**Process Synchronization** হলো Cooperating Process-দের Shared Data-তে এমনভাবে Access নিয়ন্ত্রণ করা, যাতে **Data Consistency** বজায় থাকে।

### Race Condition

**Race Condition** occurs when several processes access and manipulate the same data concurrently and the outcome depends on the **particular order** of access.

**উদাহরণ:** Shared `counter = 5`। Producer `counter++` ও Consumer `counter--` একসাথে।

```
counter++ (মেশিন স্তরে):          counter-- (মেশিন স্তরে):
  R1 = counter                       R2 = counter
  R1 = R1 + 1                        R2 = R2 − 1
  counter = R1                       counter = R2

ভুল Interleaving:
  P: R1 = counter     (R1 = 5)
  P: R1 = R1 + 1      (R1 = 6)
  C: R2 = counter     (R2 = 5)
  C: R2 = R2 − 1      (R2 = 4)
  P: counter = R1     (counter = 6)
  C: counter = R2     (counter = 4)   ← সঠিক মান 5 হওয়ার কথা
```

> 🏦 **Banking উদাহরণ:** একই Account থেকে একই সময়ে দুটি Withdrawal Request এলে Balance পড়া–হিসাব–লেখার মাঝে Interleaving হলে **Lost Update** হয়। Core Banking/DBMS-এ এটি ঠেকাতে **Lock/Transaction Isolation** ব্যবহৃত হয়।

## 6.2 Critical Section Problem

**Critical Section (CS):** Process-এর যে অংশে Shared Resource/Data অ্যাক্সেস করা হয়।

```
do {
    [ Entry Section ]      ← অনুমতি চাওয়া
        Critical Section
    [ Exit Section ]       ← অনুমতি ছাড়া
        Remainder Section
} while (true);
```

### CS Problem-এর সমাধানের ৩টি শর্ত

| শর্ত                 | অর্থ                                                                                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Mutual Exclusion** | একসময়ে **শুধু একটি** Process CS-তে থাকবে                                                                                                                          |
| **Progress**         | CS খালি থাকলে এবং কেউ প্রবেশ চাইলে, কে ঢুকবে সেই সিদ্ধান্ত **অনির্দিষ্টকালের জন্য স্থগিত করা যাবে না**; Remainder Section-এ থাকা Process এই সিদ্ধান্তে অংশ নেবে না |
| **Bounded Waiting**  | প্রবেশের অনুরোধের পর থেকে অন্যদের CS-তে ঢোকার সংখ্যার **একটি সীমা** থাকবে (**Starvation নেই**)                                                                     |

> ❗ **Mutual Exclusion ও Progress** বাধ্যতামূলক; **Bounded Waiting** Starvation এড়ায়। সমাধান Process-এর **Speed বা CPU সংখ্যা সম্পর্কে ধারণা করবে না**।

## 6.3 Software ও Hardware Solutions

### Peterson's Solution (শুধু **২টি Process**)

```
// Process Pi  (j = অন্য Process)
do {
    flag[i] = true;          // আমি ঢুকতে চাই
    turn = j;                // আগে তুমি যাও
    while (flag[j] && turn == j);   // অপেক্ষা (busy wait)
        // CRITICAL SECTION
    flag[i] = false;
        // REMAINDER SECTION
} while (true);
```

- ✅ **তিনটি শর্তই** পূরণ করে।
- ⚠️ শুধু **২টি Process**; আধুনিক CPU-তে Instruction Reordering-এর কারণে **Memory Barrier ছাড়া নির্ভরযোগ্য নয়**।

### Hardware Support

| পদ্ধতি                     | বিবরণ                                                      |
| -------------------------- | ---------------------------------------------------------- |
| **Disable Interrupts**     | শুধু **Uniprocessor**-এ কাজ করে; Multiprocessor-এ অকার্যকর |
| **Test-and-Set (TAS)**     | **Atomic** Instruction: পুরনো মান ফেরত দেয় ও `true` লিখে  |
| **Compare-and-Swap (CAS)** | Atomic: মান প্রত্যাশিত হলে তবেই নতুন মান লেখে              |

```
boolean test_and_set(boolean *target) {
    boolean rv = *target;
    *target = true;
    return rv;
}

do {
    while (test_and_set(&lock)) ;   // spin
        // CRITICAL SECTION
    lock = false;
        // REMAINDER SECTION
} while (true);
```

- সাধারণ TAS **Mutual Exclusion** দেয়, কিন্তু **Bounded Waiting নিশ্চিত করে না**।
- **Spinlock:** Lock পাওয়া পর্যন্ত **Busy Waiting** (CPU Cycle নষ্ট); Multiprocessor-এ **খুব ছোট CS**-এর জন্য উপযোগী।

## 6.4 Semaphore

**Semaphore** is an integer variable accessed only through two **atomic** operations: **wait (P)** and **signal (V)**. (Dijkstra; P = _proberen_, V = _verhogen_)

```
wait(S):   while (S <= 0) ;    // অপেক্ষা
           S--;

signal(S): S++;
```

| প্রকার                 | মান                             | ব্যবহার                                  |
| ---------------------- | ------------------------------- | ---------------------------------------- |
| **Binary Semaphore**   | **0 বা 1**                      | Mutual Exclusion (Mutex-এর মতো)          |
| **Counting Semaphore** | **যেকোনো অঋণাত্মক পূর্ণসংখ্যা** | N-টি সমরূপ Resource-এর Access নিয়ন্ত্রণ |

**Busy Waiting এড়াতে (Block/Wakeup Implementation):** `wait()`-এ মান নেতিবাচক হলে Process **Waiting Queue**-তে Block হয়; `signal()` একটিকে Ready করে। এই Implementation-এ ঋণাত্মক মান = অপেক্ষারত Process-এর সংখ্যা।

**প্রচলিত Initial Value:**

- Mutual Exclusion → `mutex = 1`
- Producer–Consumer → `empty = N`, `full = 0`

**Semaphore-এর ঝুঁকি:** `wait`/`signal`-এর ক্রম ভুল হলে **Deadlock** বা Mutual Exclusion ভঙ্গ। ভুলে `signal` বাদ গেলে Starvation/Deadlock।

> 📐 **Counting Semaphore Numerical:** মান 10; 6টি `wait` ও 4টি `signal` সম্পন্ন → **10 − 6 + 4 = 8**।

### 📊 Mutex vs Semaphore

| বিষয়     | **Mutex**                          | **Semaphore**                                  |
| --------- | ---------------------------------- | ---------------------------------------------- |
| ধরন       | **Locking** Mechanism              | **Signaling** Mechanism                        |
| Ownership | ✅ **যে Lock করে, সেই Unlock করে** | ❌ **নেই** — যেকোনো Process `signal` করতে পারে |
| মান       | Binary (locked/unlocked)           | Binary বা **Counting**                         |
| উদ্দেশ্য  | একটি Resource-এ Mutual Exclusion   | একাধিক Resource/Event Synchronization          |

> ⚠️ কিছু বইয়ে **Binary Semaphore ও Mutex-কে সমতুল্য** ধরা হয়। MCQ-তে "Ownership আছে" থাকলে **Mutex**।

## 6.5 Monitor

**Monitor** is a high-level synchronization construct: shared data + procedures, where **only one process can be active inside the monitor at a time**।

- Mutual Exclusion **স্বয়ংক্রিয়** (Programmer-কে `wait/signal` ক্রম নিয়ে ভাবতে হয় না)।
- **Condition Variables** (`x.wait()`, `x.signal()`) দিয়ে শর্তভিত্তিক অপেক্ষা।
- উদাহরণ: **Java-র `synchronized`**।

| বিষয়              | **Semaphore `signal()`**       | **Monitor `x.signal()`** |
| ------------------ | ------------------------------ | ------------------------ |
| অপেক্ষারত না থাকলে | মান **বাড়ে** (স্মৃতি থাকে)    | **কোনো প্রভাব নেই**      |
| Mutual Exclusion   | Programmer-কে নিশ্চিত করতে হয় | **Monitor নিজে**         |

> **Priority Inversion:** নিম্ন Priority Process একটি Lock ধরে রাখলে ও উচ্চ Priority Process তার জন্য অপেক্ষা করলে, মধ্যম Priority Process নিম্নটিকে Preempt করে উচ্চটিকে দীর্ঘক্ষণ আটকে দেয়। সমাধান: **Priority Inheritance**। (বিখ্যাত ঘটনা: **Mars Pathfinder**, 1997)

## 6.6 Classic Synchronization Problems

### (ক) Bounded-Buffer (Producer–Consumer) Problem

Semaphore: `mutex = 1`, `empty = N`, `full = 0`

```
// Producer                     // Consumer
do {                            do {
   produce item                    wait(full);
   wait(empty);                    wait(mutex);
   wait(mutex);                    remove item from buffer
   add item to buffer              signal(mutex);
   signal(mutex);                  signal(empty);
   signal(full);                   consume item
} while (true);                 } while (true);
```

- `empty` = খালি Slot সংখ্যা; `full` = ভরা Slot সংখ্যা; `mutex` = Buffer-এ Mutual Exclusion।
- ❗ **Trap:** Producer-এ `wait(mutex)` কে `wait(empty)`-এর **আগে** দিলে, Buffer ভরা থাকলে Producer `mutex` ধরে `empty`-তে Block হয়, Consumer `mutex` পায় না → **Deadlock**।

### (খ) Readers–Writers Problem

- **একাধিক Reader** একসাথে পড়তে পারে; **Writer** পুরো Exclusive Access চায়।
- Semaphore: `rw_mutex = 1`, `mutex = 1`, Shared `read_count = 0`।

| ধরন                    | নীতি                                                                      | সমস্যা                |
| ---------------------- | ------------------------------------------------------------------------- | --------------------- |
| **First R–W Problem**  | Reader-কে অগ্রাধিকার (Writer-এর জন্য অপেক্ষারত না হলেও Reader ঢুকতে পারে) | **Writer Starvation** |
| **Second R–W Problem** | Writer-কে অগ্রাধিকার                                                      | **Reader Starvation** |

### (গ) Dining Philosophers Problem

- **৫ জন** Philosopher ও **৫টি Chopstick** (প্রতিটি Semaphore = 1)। খেতে **২টি** Chopstick (বাম ও ডান) লাগে।
- ❌ Naive সমাধান: সবাই আগে বামটি তুললে → সবাই ডানটির জন্য অপেক্ষা → **Deadlock**।
- ✅ সমাধান:
  1. একসাথে **সর্বোচ্চ ৪ জনকে** বসতে দেওয়া
  2. **দুটি Chopstick একসাথে** (Atomic ভাবে CS-এর ভেতরে) তোলা
  3. **অসমমিত (Asymmetric):** বেজোড় → আগে বাম; জোড় → আগে ডান
  4. **Monitor** ব্যবহার
- Deadlock-মুক্ত হলেও **Starvation** সম্ভব হতে পারে।

> **Sleeping Barber Problem:** আরেকটি ক্লাসিক (Customer–Barber Synchronization)।

## 6.7 📊 Quick Comparison

| বিষয়                 | সমাধান              | Bounded Waiting       |
| --------------------- | ------------------- | --------------------- |
| Peterson              | ২ Process, Software | ✅                    |
| Test-and-Set (সাধারণ) | Hardware            | ❌                    |
| Semaphore             | OS/Library Support  | Implementation নির্ভর |
| Monitor               | Language-level      | ✅ (সাধারণত)          |

## 6.8 ❗ Exam Traps (Process Synchronization)

1. CS-এর ৩ শর্ত: **Mutual Exclusion, Progress, Bounded Waiting** — **Hold and Wait** এর অংশ নয় (সেটি Deadlock-এর)।
2. **Peterson = মাত্র ২টি Process।**
3. **Test-and-Set Bounded Waiting দেয় না।**
4. **Disable Interrupt শুধু Uniprocessor-এ** কাজ করে।
5. **Mutex-এ Ownership আছে; Semaphore-এ নেই।**
6. **Spinlock = Busy Waiting।**
7. **Producer–Consumer-এ `wait(mutex)`-এর আগে `wait(empty/full)` লাগাতে হয়** — উল্টালে Deadlock।
8. **Dining Philosophers-এ Chopstick = ৫টি**, ১০টি নয়।
9. **First Readers–Writers → Writer Starve; Second → Reader Starve।**
10. **Binary Semaphore-এর মান শুধু 0 বা 1; Counting Semaphore ঋণাত্মক হয় না** (সাধারণ সংজ্ঞায়)।

## 6.9 ⚡ Quick Revision (Process Synchronization)

- **CS শর্ত Mnemonic:** **"M-P-B"** = Mutual exclusion, Progress, Bounded waiting।
- **P = wait (কমায়), V = signal (বাড়ায়)।**
- Producer–Consumer: **mutex = 1, empty = N, full = 0**।

---

# 7. Deadlock

## 7.1 Topic Introduction

**Deadlock** is a situation where a set of processes are blocked because each process is holding a resource and waiting for another resource held by some other process in the set.

**Resource ব্যবহারের ধাপ:** **Request → Use → Release**।

> 🏦 **Banking উদাহরণ:** Transaction T1 Account A লক করে B চায়; T2 Account B লক করে A চায় → **Deadlock**। DBMS সাধারণত Deadlock **Detect করে একটি Transaction Rollback (Victim)** করে; ঠেকাতে **সবসময় একই ক্রমে Lock** নেওয়া হয় (Lock Ordering)।

## 7.2 Deadlock-এর ৪টি আবশ্যক শর্ত (Coffman Conditions)

**চারটি শর্ত একসাথে সত্য হলেই** Deadlock সম্ভব:

| #   | শর্ত                 | অর্থ                                                             |
| --- | -------------------- | ---------------------------------------------------------------- |
| 1   | **Mutual Exclusion** | অন্তত একটি Resource শেয়ার করা যায় না (একসময়ে একজন)            |
| 2   | **Hold and Wait**    | Process কিছু Resource ধরে রেখে অন্য Resource-এর জন্য অপেক্ষা করে |
| 3   | **No Preemption**    | Resource জোর করে কেড়ে নেওয়া যায় না; Process নিজে ছাড়লে তবেই  |
| 4   | **Circular Wait**    | P0→P1→…→Pn→P0 চক্রাকার অপেক্ষা                                   |

> **Mnemonic:** **"M-H-N-C"** = **M**utual, **H**old & wait, **N**o preemption, **C**ircular wait।

## 7.3 Resource Allocation Graph (RAG)

```
P → R   : Request Edge (P, R চাইছে)
R → P   : Assignment Edge (R, P-কে দেওয়া হয়েছে)
Process = বৃত্ত (○);  Resource = আয়তক্ষেত্র (□), ভেতরের বিন্দু = Instance

উদাহরণ (Deadlock):  P1 → R2 → P2 → R1 → P1
```

| অবস্থা                                         | সিদ্ধান্ত                                                      |
| ---------------------------------------------- | -------------------------------------------------------------- |
| Cycle **নেই**                                  | **Deadlock নেই**                                               |
| Cycle আছে ও **প্রতি Resource-এর ১টি Instance** | **Deadlock নিশ্চিত** (আবশ্যক ও পর্যাপ্ত)                       |
| Cycle আছে ও **একাধিক Instance**                | **Deadlock হতেও পারে, নাও পারে** (আবশ্যক, কিন্তু পর্যাপ্ত নয়) |

## 7.4 Deadlock Handling-এর ৪টি পদ্ধতি

1. **Ignore** — **Ostrich Algorithm** (সমস্যাটি নেই ধরে নেওয়া); **UNIX/Linux ও Windows** সাধারণত এটি অনুসরণ করে (কারণ Deadlock বিরল, প্রতিরোধ ব্যয়বহুল)
2. **Prevention** — ৪ শর্তের অন্তত একটি **ভাঙা**
3. **Avoidance** — Request অনুমোদনের আগে **নিরাপদ কি না যাচাই**
4. **Detection & Recovery** — ঘটতে দিয়ে **ধরা ও সারানো**

## 7.5 Deadlock Prevention

| শর্ত                 | কীভাবে ভাঙা হয়                                                             | অসুবিধা                                          |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------ |
| **Mutual Exclusion** | Resource Sharable করা (যেমন Read-only File), **Spooling**                   | Printer ইত্যাদি সরানো যায় না; সবসময় সম্ভব নয়  |
| **Hold and Wait**    | **সব Resource একসাথে** চাওয়া, বা কিছু না ধরা অবস্থায় চাওয়া               | **Low Utilization, Starvation**                  |
| **No Preemption**    | Request ব্যর্থ হলে **ধরে রাখা Resource ছেড়ে দেওয়া**; অথবা কেড়ে নেওয়া    | শুধু State সংরক্ষণযোগ্য Resource-এ (CPU, Memory) |
| **Circular Wait**    | Resource-এর **মোট ক্রম (Ordering)** নির্ধারণ; **ক্রমবর্ধমান ক্রমে** Request | ✅ **সবচেয়ে ব্যবহারিক**                         |

## 7.6 Deadlock Avoidance

**আগে থেকে তথ্য দরকার:** প্রতি Process-এর **সর্বোচ্চ প্রয়োজন (Max)**।

- **Safe State:** এমন একটি **Safe Sequence <P1, P2, …, Pn>** আছে যেখানে প্রতিটি Pi-র বাকি প্রয়োজন, বর্তমান Available + আগের সব Pj (j < i)-এর হাতে থাকা Resource দিয়ে মেটানো যায়।
- **Safe State → Deadlock নেই।**
- **Unsafe State → Deadlock-এর সম্ভাবনা** (অবশ্যম্ভাবী নয়)।
- **Deadlock State ⊂ Unsafe State**।

```
+-------------------------------+
|  Unsafe State                 |
|     +---------------+         |
|     |  Deadlock     |         |
|     +---------------+         |
|  Safe State (আলাদা)           |
+-------------------------------+
```

| Algorithm                         | কখন                                 |
| --------------------------------- | ----------------------------------- |
| **RAG Algorithm** (Claim Edge সহ) | প্রতি Resource-এর **একটি Instance** |
| **Banker's Algorithm** (Dijkstra) | **একাধিক Instance**                 |

### Banker's Algorithm — ডেটা Structure

n = Process সংখ্যা, m = Resource Type সংখ্যা

| Structure            | অর্থ                                 |
| -------------------- | ------------------------------------ |
| **Available[m]**     | প্রতি Type-এর বর্তমানে খালি Instance |
| **Max[n][m]**        | প্রতি Process-এর সর্বোচ্চ চাহিদা     |
| **Allocation[n][m]** | বর্তমানে বরাদ্দ                      |
| **Need[n][m]**       | **বাকি চাহিদা**                      |

```
Need = Max − Allocation
```

### Safety Algorithm

1. `Work = Available`; সব `Finish[i] = false`
2. এমন `i` খুঁজুন যেখানে `Finish[i] = false` এবং `Need[i] ≤ Work`
3. পেলে: `Work = Work + Allocation[i]`; `Finish[i] = true`; ধাপ ২-এ ফিরুন
4. সব `Finish[i] = true` হলে **Safe**, নইলে **Unsafe**

Complexity: **O(m × n²)**

### Resource-Request Algorithm (Pi, Request[i])

1. `Request ≤ Need` না হলে → ত্রুটি (সর্বোচ্চ ছাড়িয়েছে)
2. `Request ≤ Available` না হলে → **অপেক্ষা**
3. **অনুমানভাবে বরাদ্দ:** `Available −= Request`; `Allocation += Request`; `Need −= Request`
4. **Safety Algorithm চালান** → Safe হলে বরাদ্দ **চূড়ান্ত**, নইলে **ফিরিয়ে নিয়ে অপেক্ষা**

## 7.7 📐 Banker's Algorithm — ধাপে ধাপে Numerical

**৫টি Process (P0–P4), ৩টি Resource Type A, B, C (মোট: A=10, B=5, C=7)**

| Process | Allocation (A B C) | Max (A B C) |
| ------- | ------------------ | ----------- |
| P0      | 0 1 0              | 7 5 3       |
| P1      | 2 0 0              | 3 2 2       |
| P2      | 3 0 2              | 9 0 2       |
| P3      | 2 1 1              | 2 2 2       |
| P4      | 0 0 2              | 4 3 3       |

**Available:** মোট − Σ Allocation

- A: 10 − (0+2+3+2+0 = 7) = **3**
- B: 5 − (1+0+0+1+0 = 2) = **3**
- C: 7 − (0+0+2+1+2 = 5) = **2**
  → **Available = (3, 3, 2)**

**Need = Max − Allocation:**

| Process | Need (A B C) |
| ------- | ------------ |
| P0      | 7 4 3        |
| P1      | 1 2 2        |
| P2      | 6 0 0        |
| P3      | 0 1 1        |
| P4      | 4 3 1        |

**Safety পরীক্ষা (i = 0 থেকে স্ক্যান):** `Work = (3,3,2)`

| ধাপ | Process        | Need ≤ Work? | নতুন Work = Work + Allocation   |
| --- | -------------- | ------------ | ------------------------------- |
| 1   | P0 (7,4,3)     | ❌ 7 > 3     | —                               |
| 1   | **P1 (1,2,2)** | ✅           | (3,3,2)+(2,0,0) = **(5,3,2)**   |
| 2   | P0 (7,4,3)     | ❌           | —                               |
| 2   | P2 (6,0,0)     | ❌ 6 > 5     | —                               |
| 2   | **P3 (0,1,1)** | ✅           | (5,3,2)+(2,1,1) = **(7,4,3)**   |
| 3   | **P0 (7,4,3)** | ✅ (সমান)    | (7,4,3)+(0,1,0) = **(7,5,3)**   |
| 4   | **P2 (6,0,0)** | ✅           | (7,5,3)+(3,0,2) = **(10,5,5)**  |
| 5   | **P4 (4,3,1)** | ✅           | (10,5,5)+(0,0,2) = **(10,5,7)** |

**ফল: সিস্টেম SAFE ✅** — **Safe Sequence = <P1, P3, P0, P2, P4>**
যাচাই: শেষ Work (10, 5, 7) = মোট Resource ✅

> অন্য বৈধ Safe Sequence-ও থাকে, যেমন **<P1, P3, P4, P0, P2>** — Safe Sequence **একাধিক** হতে পারে।

### Resource Request উদাহরণ: P1 অনুরোধ করে (1, 0, 2)

1. `Request (1,0,2) ≤ Need[P1] (1,2,2)` ✅
2. `Request (1,0,2) ≤ Available (3,3,2)` ✅
3. অনুমানভাবে বরাদ্দ:
   - Available = (3,3,2) − (1,0,2) = **(2,3,0)**
   - Allocation[P1] = (2,0,0)+(1,0,2) = **(3,0,2)**
   - Need[P1] = (1,2,2)−(1,0,2) = **(0,2,0)**
4. Safety: Work = (2,3,0)
   - P1 (0,2,0) ≤ ✅ → Work = (5,3,2)
   - P3 (0,1,1) ≤ ✅ → Work = (7,4,3)
   - P0 (7,4,3) ≤ ✅ → Work = (7,5,3)
   - P2 (6,0,0) ≤ ✅ → Work = (10,5,5)
   - P4 (4,3,1) ≤ ✅ → Work = (10,5,7)

**ফল: Safe → অনুরোধ মঞ্জুর ✅** (Safe Sequence: <P1, P3, P0, P2, P4>)

## 7.8 Deadlock Detection ও Recovery

### Detection

| অবস্থা                             | পদ্ধতি                                                                                 |
| ---------------------------------- | -------------------------------------------------------------------------------------- |
| **প্রতি Resource-এর ১টি Instance** | **Wait-for Graph** (RAG থেকে Resource-নোড বাদ); **Cycle = Deadlock**; Complexity O(n²) |
| **একাধিক Instance**                | Banker's-এর মতো **Detection Algorithm** (Available, Allocation, Request)               |

**কতবার চালাতে হবে?** নির্ভর করে (১) Deadlock কতবার ঘটে, (২) কতগুলো Process প্রভাবিত।

### Recovery

| পদ্ধতি                  | বিবরণ                                                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Process Termination** | (ক) **সব** Deadlocked Process বাতিল (ব্যয়বহুল); (খ) **একটি একটি করে** বাতিল যতক্ষণ না Cycle ভাঙে (প্রতিবার Detection লাগে) |
| **Resource Preemption** | **Victim** নির্বাচন → **Rollback** → **Starvation এড়াতে** একই Process বারবার Victim হওয়া ঠেকানো                           |

Victim নির্বাচনের মানদণ্ড: Priority, এ পর্যন্ত কতটা কাজ হয়েছে, কতগুলো Resource ধরে আছে, কত বাকি।

## 7.9 📊 Deadlock vs Starvation

| বিষয়            | **Deadlock**                          | **Starvation**                                  |
| ---------------- | ------------------------------------- | ----------------------------------------------- |
| অবস্থা           | একাধিক Process **পরস্পরের জন্য আটকে** | একটি Process **অনির্দিষ্টকাল** Resource পায় না |
| সব Process আটকে? | হ্যাঁ (Cycle-এ থাকা সবাই)             | না, শুধু ভুক্তভোগী                              |
| ৪ শর্ত           | সবগুলো প্রযোজ্য                       | সম্পর্কহীন                                      |
| সমাধান           | Prevention/Avoidance/Detection        | **Aging**                                       |

> **Livelock:** Process-রা অবিরাম অবস্থা বদলায় কিন্তু **কোনো অগ্রগতি হয় না**; (Deadlock-এ Process Block থাকে, Livelock-এ **ব্যস্ত কিন্তু নিষ্ফল**)।

## 7.10 📐 গুরুত্বপূর্ণ Formula: Deadlock-মুক্ত থাকতে ন্যূনতম Resource

n টি Process, প্রত্যেকের একই Type-এর **সর্বোচ্চ m_i** Instance লাগে:

```
Deadlock-free থাকার জন্য ন্যূনতম R = Σ (m_i − 1) + 1

সমান m হলে:  R = n × (m − 1) + 1
```

**উদাহরণ:** ৩টি Process, প্রতিটির সর্বোচ্চ ৪টি লাগে → R = 3×(4−1)+1 = **10**।
যুক্তি: R = 9 হলে সবাই 3টি করে ধরে বসে থাকতে পারে (Σ=9), সবাই ১টি চায় → **Deadlock**। R = 10 হলে অন্তত একজন চতুর্থটি পায়।

## 7.11 ❗ Common Confusions & Exam Traps (Deadlock)

1. **৪টি শর্তই একসাথে** থাকতে হবে; "Preemption" শর্ত **নয়** — শর্তটি **No Preemption**।
2. **Unsafe ≠ Deadlock** (Unsafe হলে Deadlock-এর ঝুঁকি, নিশ্চিত নয়)।
3. **একাধিক Instance-এ Cycle = Deadlock নিশ্চিত নয়**; **একক Instance-এ নিশ্চিত**।
4. **Avoidance-এ আগে থেকে Max চাহিদা জানা জরুরি** (Banker's)।
5. **Need = Max − Allocation** (Allocation − Max নয়)।
6. **Prevention** = শর্ত ভেঙে ঘটতে না দেওয়া; **Avoidance** = ঘটার সম্ভাবনা দেখে এড়ানো।
7. **Circular Wait Prevention = Resource Ordering।**
8. **Ostrich Algorithm = Deadlock উপেক্ষা**; Linux/Windows সাধারণত এটিই করে।
9. **Banker's Algorithm একাধিক Instance**-এর জন্য; **RAG Algorithm একক Instance**-এর জন্য।
10. **Safe Sequence একাধিক হতে পারে।**

## 7.12 ⚡ Quick Revision (Deadlock)

- **৪ শর্ত:** **M-H-N-C**।
- **Safe State = Deadlock নেই; Deadlock ⊂ Unsafe State।**
- **Need = Max − Allocation | Min R = n(m−1)+1।**
- Single instance → **Cycle = Deadlock**; Multiple → **Cycle = শুধু সম্ভাবনা**।

---

# 8. Memory Management

## 8.1 Topic Introduction

**Memory Management** হলো Main Memory-র বণ্টন, সুরক্ষা ও দক্ষ ব্যবহারের OS-কাজ। CPU শুধু Main Memory ও Register সরাসরি Access করতে পারে — তাই Program চালাতে হলে Memory-তে আনতে হয়।

### Address Binding (Instruction/Data কখন Memory Address পায়)

| সময়                     | বৈশিষ্ট্য                                                                                     |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| **Compile Time**         | Memory-র অবস্থান আগে জানা থাকলে **Absolute Code**; অবস্থান বদলাতে Recompile                   |
| **Load Time**            | **Relocatable Code**; Load-এর সময় Address ঠিক হয়                                            |
| **Execution (Run) Time** | Process চলাকালীন Memory-তে সরানো যায়; **Hardware (MMU) সাপোর্ট** দরকার — আধুনিক OS-এর পদ্ধতি |

### Logical vs Physical Address

| বিষয়       | **Logical (Virtual) Address** | **Physical Address**       |
| ----------- | ----------------------------- | -------------------------- |
| কে তৈরি করে | **CPU**                       | **Memory Unit (MMU-র ফল)** |
| কে দেখে     | Program/User                  | Memory Hardware            |
| সীমা        | Logical Address Space         | Physical Address Space     |
| রূপান্তর    | **MMU** দ্বারা                | —                          |

```
Physical Address = Logical Address + Relocation (Base) Register
সুরক্ষা:  Logical Address < Limit Register হতে হবে, নইলে Trap
```

- **MMU (Memory Management Unit):** Run-time-এ Logical → Physical Address রূপান্তরকারী Hardware।
- **Compile/Load-time Binding-এ Logical = Physical; Execution-time Binding-এ Logical ≠ Physical।**

### Swapping, Dynamic Loading/Linking

- **Swapping:** Process সাময়িকভাবে **Backing Store (Disk)**-এ নামিয়ে (**Swap out/Roll out**) আবার আনা (**Swap in/Roll in**) — Physical Memory-র চেয়ে বেশি Process চালানো সম্ভব হয়।
- **Dynamic Loading:** Routine **ডাকা হলে তবেই** Load।
- **Dynamic Linking:** Linking **Run-time**-এ; **Shared Library (DLL / .so)**।

## 8.2 Contiguous Memory Allocation

প্রতি Process Memory-র **একটি অবিচ্ছিন্ন (Contiguous) অংশ** পায়।

| প্রকার                              | বর্ণনা                                                                      |
| ----------------------------------- | --------------------------------------------------------------------------- |
| **Fixed (Static) Partitioning**     | Partition সংখ্যা ও আকার **আগে থেকে নির্দিষ্ট** → **Internal Fragmentation** |
| **Variable (Dynamic) Partitioning** | Process-এর **চাহিদা অনুযায়ী** Partition → **External Fragmentation**       |

### Hole Allocation Strategy (Dynamic Storage Allocation)

| কৌশল          | নীতি                                | বৈশিষ্ট্য                                                  |
| ------------- | ----------------------------------- | ---------------------------------------------------------- |
| **First Fit** | **প্রথম** পর্যাপ্ত বড় Hole         | **দ্রুততম**                                                |
| **Best Fit**  | **সবচেয়ে ছোট পর্যাপ্ত** Hole       | পুরো List খুঁজতে হয়; **খুব ছোট অব্যবহার্য Hole** তৈরি হয় |
| **Worst Fit** | **সবচেয়ে বড়** Hole                | পুরো List খুঁজতে হয়; সাধারণত **সবচেয়ে খারাপ**            |
| **Next Fit**  | শেষ বরাদ্দের জায়গা থেকে খোঁজা শুরু | First Fit-এর রূপ                                           |

> সাধারণ সিদ্ধান্ত: **First Fit ও Best Fit সময় ও Utilization-এ Worst Fit-এর চেয়ে ভালো**; First Fit সাধারণত দ্রুত।

### 📐 Numerical: First/Best/Worst Fit

**Memory-তে Hole (ক্রমানুসারে):** 100K, 500K, 200K, 300K, 600K
**Process (ক্রমানুসারে):** 212K, 417K, 112K, 426K

**First Fit:**

- 212K → **500K** Hole (বাকি 288K)
- 417K → **600K** Hole (বাকি 183K) (100 ও 288 যথেষ্ট নয়)
- 112K → 100 ❌, **288K** ✅ (বাকি 176K)
- 426K → Hole: 100, 176, 200, 300, 183 → **কোনোটিই ≥ 426 নয় → অপেক্ষা ❌**

**Best Fit:**

- 212K → সবচেয়ে ছোট ≥212 = **300K** (বাকি 88K)
- 417K → সবচেয়ে ছোট ≥417 = **500K** (বাকি 83K)
- 112K → সবচেয়ে ছোট ≥112 = **200K** (বাকি 88K)
- 426K → সবচেয়ে ছোট ≥426 = **600K** (বাকি 174K) ✅ **সব Process বরাদ্দ**

**Worst Fit:**

- 212K → সবচেয়ে বড় = **600K** (বাকি 388K)
- 417K → সবচেয়ে বড় = **500K** (বাকি 83K)
- 112K → সবচেয়ে বড় = **388K** (বাকি 276K)
- 426K → Hole: 100, 83, 200, 300, 276 → **কোনোটিই নয় → অপেক্ষা ❌**

**ফল: এই ডেটায় Best Fit-ই সব Process বরাদ্দ করতে পেরেছে।** (⚠️ এটি শুধু এই উদাহরণের ফল; সাধারণ ক্ষেত্রে কোনোটি সর্বদা শ্রেষ্ঠ নয়।)

## 8.3 Fragmentation

| বিষয়   | **Internal Fragmentation**                | **External Fragmentation**                        |
| ------- | ----------------------------------------- | ------------------------------------------------- |
| সংজ্ঞা  | বরাদ্দ Block-এর **ভেতরে** অব্যবহৃত অংশ    | মোট খালি জায়গা যথেষ্ট, কিন্তু **অবিচ্ছিন্ন নয়** |
| কখন হয় | **Fixed Partitioning, Paging** (শেষ Page) | **Variable Partitioning, Segmentation**           |
| সমাধান  | ছোট Partition/Page আকার                   | **Compaction, Paging, Segmentation**              |

- **Compaction:** ছড়ানো Hole একত্র করা; **শুধু Execution-time Binding-এ** সম্ভব (Process সরাতে হয়); ব্যয়বহুল।
- **50-Percent Rule:** N টি বরাদ্দ Block-এর জন্য আরও প্রায় **0.5N** Block Fragmentation-এ হারায় (≈ **১/৩ Memory অব্যবহার্য**)।
- Paging-এ গড় Internal Fragmentation ≈ **প্রতি Process-এ আধা Page**।

## 8.4 Paging

**Paging** is a non-contiguous memory allocation scheme: **Physical Memory → fixed-size Frames; Logical Memory → same-size Pages**।

```
Logical Address (m বিট) = [ Page Number (p) | Page Offset (d) ]

Page Size = 2^n  →  Offset = n বিট
Page Number বিট = m − n

Logical Address Space = 2^m,   Number of Pages = 2^(m−n)
```

- **Page Table:** প্রতি Process-এর, Page Number → Frame Number মানচিত্র। **PTBR (Page-Table Base Register)** এটির অবস্থান ধরে রাখে।
- **Page Size সর্বদা 2-এর ঘাত** (সহজ বিট-বিভাজনের জন্য)।
- ✅ **External Fragmentation নেই**; ❌ **Internal Fragmentation আছে।**
- **Valid–Invalid Bit:** Page Process-এর Address Space-এ আছে কি না।
- **Shared Pages:** Reentrant (Read-only) Code একাধিক Process শেয়ার করে।
- Paging **User-এর কাছে স্বচ্ছ (Invisible)**।

```
CPU → [p | d] → Page Table[p] = f → [f | d] → Physical Memory
```

### 📐 Numerical ১: Address Translation

**Logical Address = 16 বিট; Page Size = 1 KB; Physical Memory = 32 KB**

- Offset = log₂(1 KB) = log₂(2¹⁰) = **10 বিট**
- Page Number = 16 − 10 = **6 বিট** → মোট Page = 2⁶ = **64**
- Physical Address = log₂(32 KB) = **15 বিট** → Frame = 2¹⁵ / 2¹⁰ = **32টি** → Frame Number = **5 বিট**
- Page Table Entry = **64টি**

**Translate:** Logical Address = **3000**, Page 2 → Frame 7 (Page Table অনুযায়ী)

- Page Number = ⌊3000 / 1024⌋ = **2**
- Offset = 3000 − 2×1024 = 3000 − 2048 = **952**
- Physical Address = 7 × 1024 + 952 = 7168 + 952 = **8120**

### 📐 Numerical ২: Page Table Size

**32-বিট Logical Address, Page Size = 4 KB, Page Table Entry = 4 byte**

- Offset = 12 বিট; Page Number = 32 − 12 = **20 বিট** → Entry = 2²⁰ = **1 M**
- Page Table Size = 2²⁰ × 4 byte = **4 MB** (প্রতি Process)

> বড় Page Table কমাতে: **Hierarchical (Multilevel) Paging, Hashed Page Table, Inverted Page Table**।
> **Two-level Paging-এ TLB Miss হলে Memory Access = 3** (২ Page Table + ১ Data)।

## 8.5 Segmentation

**Segmentation** is a memory management scheme that supports the **user's view** of memory: a program is a collection of **variable-sized segments** (main, functions, stack, symbol table, library)।

```
Logical Address = < Segment Number (s), Offset (d) >

Segment Table: প্রতি Entry = (Base, Limit)
যদি d < Limit  →  Physical Address = Base + d
নইলে          →  Trap (Addressing Error)
```

### 📐 Numerical: Segment Table

| Segment | Base | Limit |
| ------- | ---- | ----- |
| 0       | 1400 | 1000  |
| 1       | 6300 | 400   |
| 2       | 4300 | 400   |
| 3       | 3200 | 1100  |
| 4       | 4700 | 1000  |

- **(2, 53):** 53 < 400 ✅ → 4300 + 53 = **4353**
- **(3, 852):** 852 < 1100 ✅ → 3200 + 852 = **4052**
- **(0, 1222):** 1222 > 1000 ❌ → **Trap (Segment Limit লঙ্ঘন)**

- ✅ **Internal Fragmentation নেই**; ❌ **External Fragmentation আছে।**
- ✅ Protection ও Sharing সহজ (Segment-ভিত্তিক)।

### 📊 Paging vs Segmentation

| বিষয়              | **Paging**            | **Segmentation**                    |
| ------------------ | --------------------- | ----------------------------------- |
| ভাগের আকার         | **স্থির** (Page)      | **পরিবর্তনশীল** (Segment)           |
| ভাগ করে কে         | **OS/Hardware**       | **Programmer/Compiler** (User-view) |
| User-এর কাছে       | **অদৃশ্য**            | **দৃশ্যমান**                        |
| Fragmentation      | **Internal**          | **External**                        |
| Address            | (Page No, Offset)     | (Segment No, Offset)                |
| Table              | Page Table (Frame No) | Segment Table (Base, Limit)         |
| Sharing/Protection | কঠিন                  | **সহজ**                             |
| গতি                | তুলনামূলক দ্রুত       | ধীর হতে পারে                        |

> **Segmented Paging (Paged Segmentation):** প্রতি Segment-কে আবার Page-এ ভাগ করা — External Fragmentation এড়ায়, Segmentation-এর সুবিধাও রাখে (MULTICS, Intel x86-এ ধারণা)।

## 8.6 TLB (Translation Look-aside Buffer) ও EAT

প্রতিটি Memory Access-এ Paging **দুবার** Memory যায় (১. Page Table, ২. Data) — ধীর। সমাধান: **TLB**।

**TLB** is a small, very fast **associative (content-addressable) hardware cache** that holds recently used Page Table entries (**Page No → Frame No**)।

- **TLB Hit:** Page TLB-তে পাওয়া গেল → সরাসরি Frame, **১টি** Memory Access।
- **TLB Miss:** Page Table-এ যেতে হয় (+ TLB আপডেট) → **২টি** Memory Access (একক-স্তর Page Table)।
- সাধারণ আকার: **৩২–১০২৪ Entry**।
- **ASID (Address-Space Identifier):** প্রতি Process শনাক্ত করে → Context Switch-এ TLB **Flush** করতে হয় না; ASID না থাকলে Flush লাগে।
- **Hit Ratio (h):** Page TLB-তে পাওয়ার সম্ভাবনা।

### Effective Access Time (EAT)

```
TLB Search Time = t,  Memory Access Time = m,  Hit Ratio = h

EAT = h × (t + m) + (1 − h) × (t + 2m)          [একক-স্তর Page Table]

(TLB Search Time উপেক্ষা করলে)
EAT = h × m + (1 − h) × 2m
```

> ⚠️ কিছু বইয়ে TLB Search Time **উপেক্ষা** করা হয়। প্রশ্নে TLB Time দেওয়া থাকলে **প্রথম সূত্র** ব্যবহার করুন।

### 📐 Numerical

**TLB Time = 20 ns, Memory Time = 100 ns, Hit Ratio = 80%**

- Hit: 20 + 100 = **120 ns**
- Miss: 20 + 100 + 100 = **220 ns**
- **EAT = 0.8 × 120 + 0.2 × 220 = 96 + 44 = 140 ns**

**একই ডেটা, Hit Ratio = 98%:**

- EAT = 0.98 × 120 + 0.02 × 220 = 117.6 + 4.4 = **122 ns**

**TLB Time উপেক্ষা করলে (h = 80%, m = 100 ns):**

- EAT = 0.8 × 100 + 0.2 × 200 = 80 + 40 = **120 ns**

## 8.7 🏦 Bangladesh / Banking Context

- Data Centre-র Server-এ **বড় RAM** ও **Swap Space** ব্যবহৃত; Virtualization-এ একাধিক VM Physical Memory ভাগ করে নেয় (Hypervisor Memory Management করে)।
- Banking Application-এ **Memory Leak/Exhaustion** সার্ভিস ধীর করে বা Crash ঘটায়; তাই Memory Monitoring গুরুত্বপূর্ণ।

## 8.8 ❗ Common Confusions & Exam Traps (Memory Management)

1. **Paging → Internal Fragmentation; Segmentation → External Fragmentation।**
2. **Paging User-এর কাছে অদৃশ্য; Segmentation User-view অনুযায়ী।**
3. **Page Size 2-এর ঘাত।**
4. **Logical Address CPU তৈরি করে; Physical Address Memory Unit দেখে।**
5. **Compaction শুধু Execution-time Binding-এ সম্ভব।**
6. **Best Fit ≠ সর্বদা শ্রেষ্ঠ** — ক্ষুদ্র অব্যবহার্য Hole তৈরি করে; **Worst Fit সাধারণত খারাপ**।
7. **TLB Miss মানে Page Fault নয়** — Page Table-এ Entry পাওয়া যেতে পারে।
8. **Segment Offset ≥ Limit হলে Trap।**
9. EAT-এ **Miss = t + 2m** (একক-স্তর); TLB Time উপেক্ষা-করা সূত্র ভিন্ন।
10. **Context Switch-এ ASID না থাকলে TLB Flush।**

## 8.9 ⚡ Quick Revision (Memory Management)

- **Paging = Fixed + Internal | Segmentation = Variable + External।**
- **Offset বিট = log₂(Page Size); Page No বিট = Address বিট − Offset বিট।**
- **EAT = h(t+m) + (1−h)(t+2m)।**
- **First = প্রথম | Best = ছোটতম পর্যাপ্ত | Worst = বৃহত্তম।**

---

# 9. 📝 Important MCQs (Part 2) — 20টি

> **Difficulty:** Easy 6 | Medium 8 | Tricky 6 — **উত্তর বণ্টন:** ক=5, খ=5, গ=5, ঘ=5

**Q1. (Easy)** Convoy Effect কোন CPU Scheduling Algorithm-এ দেখা যায়?
ক) SJF খ) FCFS গ) Round Robin ঘ) Preemptive Priority
**✅ উত্তর: খ) FCFS**
_ব্যাখ্যা:_ একটি বড় CPU-bound Process-এর পেছনে ছোট Process-রা আটকে থাকে।
❌ ক) SJF ছোট Job আগে দেয়। ❌ গ) RR-এ Time Quantum আছে। ❌ ঘ) Priority-তে Starvation হয়, Convoy নয়।

**Q2. (Medium)** একটি নির্দিষ্ট Process-সেটের জন্য সর্বনিম্ন Average Waiting Time দেয় কোন Algorithm?
ক) FCFS খ) Round Robin গ) Shortest Job First ঘ) Longest Job First
**✅ উত্তর: গ) Shortest Job First (SJF/SRTF)**
_ব্যাখ্যা:_ SJF Provably Optimal।
❌ ক) FCFS-এ Convoy Effect-এ WT বেশি। ❌ খ) RR-এ Context-switch ও পালাক্রমে WT বাড়ে। ❌ ঘ) বড় Job আগে দিলে WT সবচেয়ে খারাপ।

**Q3. (Medium)** P1 (BT=24), P2 (BT=3), P3 (BT=3) সবাই t=0-তে এসেছে এবং FCFS-এ P1, P2, P3 ক্রমে চলে। Average Waiting Time কত?
ক) 3 খ) 17 গ) 27 ঘ) 51
**✅ উত্তর: খ) 17**
_ব্যাখ্যা:_ WT = 0, 24, 27 → মোট 51 → 51/3 = 17।
❌ ক) 3 কোনো Process-এর BT। ❌ গ) 27 শুধু P3-র WT। ❌ ঘ) 51 হলো মোট (Average নয়)।

**Q4. (Medium)** কোন Scheduling Algorithm-এ Starvation **হয় না**?
ক) SJF খ) SRTF গ) Priority (Preemptive) ঘ) Round Robin
**✅ উত্তর: ঘ) Round Robin**
_ব্যাখ্যা:_ প্রতিটি Process পালা পায়; কেউ (n−1)·q-এর বেশি অপেক্ষা করে না।
❌ ক, খ) বড় Job পিছিয়ে যেতে পারে। ❌ গ) নিম্ন Priority Process-এর Starvation।

**Q5. (Tricky)** AT/BT: P1(0,7), P2(2,4), P3(4,1), P4(5,4)। **SRTF**-এ Average Waiting Time কত?
ক) 3 খ) 4 গ) 4.75 ঘ) 8.75
**✅ উত্তর: ক) 3**
_ব্যাখ্যা:_ Gantt: P1(0–2), P2(2–4), P3(4–5), P2(5–7), P4(7–11), P1(11–16)। WT = 9, 1, 0, 2 → 12/4 = 3।
❌ খ) 4 হলো Non-preemptive SJF-এর। ❌ গ) 4.75 হলো FCFS-এর। ❌ ঘ) 8.75 হলো FCFS-এর Average TAT।

**Q6. (Easy)** Critical Section সমস্যার সমাধানের শর্ত নিচের কোনটি **নয়**?
ক) Mutual Exclusion খ) Progress গ) Bounded Waiting ঘ) Hold and Wait
**✅ উত্তর: ঘ) Hold and Wait**
_ব্যাখ্যা:_ Hold and Wait হলো Deadlock-এর একটি শর্ত।
❌ ক, খ, গ — তিনটিই CS সমাধানের বৈধ শর্ত।

**Q7. (Medium)** একটি Counting Semaphore-এর প্রাথমিক মান 10। 6টি `wait()` ও 4টি `signal()` সম্পন্ন হলে মান কত?
ক) 0 খ) 4 গ) 8 ঘ) 12
**✅ উত্তর: গ) 8**
_ব্যাখ্যা:_ 10 − 6 + 4 = 8।
❌ ক) 0 — ভুল হিসাব। ❌ খ) 4 — শুধু `wait` ধরলে (10−6)। ❌ ঘ) 12 — `signal` যোগ করে `wait` বাদ।

**Q8. (Tricky)** Bounded-Buffer সমস্যায় (`mutex=1, empty=N, full=0`) Producer যদি `wait(empty)`-এর **আগে** `wait(mutex)` চালায় এবং Buffer ভরা থাকে, তবে কী হতে পারে?
ক) Buffer Overflow খ) Deadlock গ) Race Condition ঘ) কিছুই হবে না
**✅ উত্তর: খ) Deadlock**
_ব্যাখ্যা:_ Producer `mutex` ধরে `empty`-তে Block; Consumer `mutex` না পেয়ে `empty` বাড়াতে পারে না।
❌ ক) Overflow ঘটে না, Producer Block হয়। ❌ গ) Mutual Exclusion বজায় থাকে। ❌ ঘ) ক্রম ভুল হওয়ায় সমস্যা হবেই।

**Q9. (Tricky)** Dining Philosophers সমস্যায় Deadlock এড়ানোর একটি বৈধ উপায় কোনটি?
ক) একসাথে সর্বোচ্চ ৪ জনকে টেবিলে বসতে দেওয়া খ) সবাইকে আগে বাম Chopstick তুলতে বলা গ) Time Quantum বাড়ানো ঘ) FIFO Page Replacement ব্যবহার
**✅ উত্তর: ক)**
_ব্যাখ্যা:_ ৫ জন বসলে সবাই বামটি তুলে Deadlock হয়; ৪ জন হলে অন্তত একজন দুটি Chopstick পায়।
❌ খ) এটিই Deadlock ঘটায়। ❌ গ) CPU Scheduling-সংক্রান্ত। ❌ ঘ) Memory Management-সংক্রান্ত।

**Q10. (Medium)** Mutex ও Semaphore-এর সঠিক পার্থক্য কোনটি?
ক) Semaphore-এ Ownership আছে, Mutex-এ নেই খ) Mutex Counting হতে পারে গ) Mutex-এ যে Lock করে সেই Unlock করে; Semaphore একটি Signaling Mechanism ঘ) দুটোই সম্পূর্ণ একই
**✅ উত্তর: গ)**
_ব্যাখ্যা:_ Mutex = Ownership-যুক্ত Locking; Semaphore = Ownership ছাড়া Signaling।
❌ ক) উল্টো বলা হয়েছে। ❌ খ) Counting Semaphore-এর বৈশিষ্ট্য। ❌ ঘ) (⚠️ কিছু বইয়ে Binary Semaphore ≈ Mutex ধরা হলেও Ownership-এ পার্থক্য আছে)।

**Q11. (Easy)** নিচের কোনটি Deadlock-এর আবশ্যক শর্ত **নয়**?
ক) Mutual Exclusion খ) Hold and Wait গ) Circular Wait ঘ) Preemption
**✅ উত্তর: ঘ) Preemption**
_ব্যাখ্যা:_ শর্তটি **No** Preemption। Preemption থাকলে Deadlock ভাঙা যায়।
❌ ক, খ, গ — তিনটিই Coffman-এর শর্ত।

**Q12. (Easy)** Deadlock সামলানোর "Ostrich Algorithm" বলতে কী বোঝায়?
ক) Deadlock-কে উপেক্ষা করা খ) Deadlock Detect করে Rollback করা গ) Resource Ordering আরোপ ঘ) Safe State যাচাই
**✅ উত্তর: ক) Deadlock উপেক্ষা করা**
_ব্যাখ্যা:_ সমস্যা নেই ধরে নেওয়া; UNIX/Linux/Windows-এর সাধারণ পদ্ধতি।
❌ খ) Detection & Recovery। ❌ গ) Circular Wait Prevention। ❌ ঘ) Avoidance (Banker's)।

**Q13. (Medium)** Resource Allocation Graph-এ প্রতি Resource Type-এ **একাধিক Instance** থাকলে একটি Cycle কী নির্দেশ করে?
ক) নিশ্চিত Deadlock খ) Deadlock-এর সম্ভাবনা (আবশ্যক, পর্যাপ্ত নয়) গ) নিশ্চিত Safe State ঘ) Starvation
**✅ উত্তর: খ)**
_ব্যাখ্যা:_ অন্য Process Resource ছাড়লে Cycle ভাঙতে পারে।
❌ ক) এটি একক Instance-এর ক্ষেত্রে সত্য। ❌ গ) Cycle আছে মানে Safe নিশ্চিত নয়। ❌ ঘ) Starvation ভিন্ন ধারণা।

**Q14. (Tricky)** Available = (3,3,2) এবং Need: P0(7,4,3), P1(1,2,2), P2(6,0,0), P3(0,1,1), P4(4,3,1); Allocation: P0(0,1,0), P1(2,0,0), P2(3,0,2), P3(2,1,1), P4(0,0,2)। কোনটি একটি **Safe Sequence**?
ক) <P0, P1, P2, P3, P4> খ) <P4, P3, P2, P1, P0> গ) <P2, P0, P1, P3, P4> ঘ) <P1, P3, P0, P2, P4>
**✅ উত্তর: ঘ)**
_ব্যাখ্যা:_ P1 (Work 3,3,2 → 5,3,2); P3 (→ 7,4,3); P0 (→ 7,5,3); P2 (→ 10,5,5); P4 (→ 10,5,7) — সবাই শেষ।
❌ ক) P0 প্রথমে: Need (7,4,3) > Work (3,3,2)। ❌ খ) P4 প্রথমে: Need A = 4 > 3। ❌ গ) P2 প্রথমে: Need A = 6 > 3।

**Q15. (Medium)** ৩টি Process-এর প্রতিটির একই Type-এর সর্বোচ্চ ৪টি Resource Instance লাগে। Deadlock কখনো না ঘটার জন্য ন্যূনতম কতটি Instance দরকার?
ক) 10 খ) 9 গ) 7 ঘ) 12
**✅ উত্তর: ক) 10**
_ব্যাখ্যা:_ R = n(m−1)+1 = 3×3+1 = 10।
❌ খ) 9 হলে সবাই ৩টি করে ধরে Deadlock হতে পারে। ❌ গ) 7 আরও কম। ❌ ঘ) 12 যথেষ্ট, কিন্তু ন্যূনতম নয়।

**Q16. (Easy)** Internal Fragmentation কোন স্কিমে হয়?
ক) Segmentation খ) Variable (Dynamic) Partitioning গ) Paging ঘ) Compaction
**✅ উত্তর: গ) Paging**
_ব্যাখ্যা:_ শেষ Page পুরো ভরে না → Frame-এর ভেতরে অপচয়।
❌ ক) Segmentation-এ External। ❌ খ) Variable Partitioning-এ External। ❌ ঘ) Compaction একটি সমাধান-পদ্ধতি।

**Q17. (Easy)** Hole: 100K, 500K, 200K, 300K, 600K। **Best Fit**-এ 212K Process কোন Hole-এ যাবে?
ক) 500K খ) 300K গ) 600K ঘ) 200K
**✅ উত্তর: খ) 300K**
_ব্যাখ্যা:_ সবচেয়ে ছোট পর্যাপ্ত Hole (≥212K) = 300K।
❌ ক) 500K First Fit-এর উত্তর। ❌ গ) 600K Worst Fit-এর উত্তর। ❌ ঘ) 200K < 212K, যথেষ্ট নয়।

**Q18. (Medium)** Page Size = 1 KB। Logical Address 3000 → Page 2, Page Table-এ Page 2 → Frame 7। Physical Address কত?
ক) 3000 খ) 7168 গ) 8120 ঘ) 7952
**✅ উত্তর: গ) 8120**
_ব্যাখ্যা:_ Offset = 3000 − 2048 = 952; 7×1024 + 952 = 8120।
❌ ক) রূপান্তর ছাড়া মান। ❌ খ) 7168 শুধু Frame-এর শুরু (Offset বাদ)। ❌ ঘ) 7×1000 ধরে ভুল হিসাব।

**Q19. (Tricky)** TLB Search = 20 ns, Memory Access = 100 ns, Hit Ratio = 80%। (একক-স্তর Page Table) EAT কত?
ক) 140 ns খ) 120 ns গ) 136 ns ঘ) 220 ns
**✅ উত্তর: ক) 140 ns**
_ব্যাখ্যা:_ 0.8×(20+100) + 0.2×(20+200) = 96 + 44 = 140।
❌ খ) 120 — TLB Time উপেক্ষা করা সূত্রের ফল। ❌ গ) 136 — ভুল হিসাব। ❌ ঘ) 220 শুধু Miss-এর সময়।

**Q20. (Tricky)** Segment 0-এর Base = 1400, Limit = 1000। Logical Address (0, 1222) দিলে কী হবে?
ক) Physical Address = 2622 খ) Physical Address = 1222 গ) Page Fault ঘ) Trap (Segment Limit লঙ্ঘন)
**✅ উত্তর: ঘ) Trap (Addressing Error)**
_ব্যাখ্যা:_ Offset 1222 > Limit 1000 → Hardware Trap।
❌ ক) Base + Offset (1400+1222) শুধু বৈধ Offset-এ প্রযোজ্য। ❌ খ) Base যোগ হয় না — ভুল। ❌ গ) Page Fault Paging/Virtual Memory-র ধারণা।

---

# 10. ✅ Part 2 — Last-Minute Revision Sheet

| বিষয়                 | মনে রাখুন                                             |
| --------------------- | ----------------------------------------------------- |
| TAT / WT / RT         | **CT−AT / TAT−BT / প্রথম CPU−AT**                     |
| Convoy Effect         | **FCFS**                                              |
| Minimum Avg WT        | **SJF / SRTF**                                        |
| Starvation-প্রবণ      | **SJF, SRTF, Priority** (সমাধান **Aging**)            |
| Starvation নেই        | **FCFS, Round Robin, HRRN**                           |
| RR, Quantum বড়       | **FCFS-এর মতো**                                       |
| MLQ vs MLFQ           | **স্থির Queue vs Queue বদলানো যায়**                  |
| CS-এর শর্ত            | **Mutual Exclusion, Progress, Bounded Waiting**       |
| Peterson              | **২ Process**                                         |
| Mutex vs Semaphore    | **Ownership আছে vs নেই**                              |
| P vs V                | **wait কমায় / signal বাড়ায়**                       |
| Dining Philosophers   | **৫ জন, ৫ Chopstick; সর্বোচ্চ ৪ জন = Deadlock-মুক্ত** |
| Deadlock ৪ শর্ত       | **Mutual, Hold & Wait, No Preemption, Circular Wait** |
| RAG একক Instance      | **Cycle = Deadlock**                                  |
| Need                  | **Max − Allocation**                                  |
| Safe vs Unsafe        | **Safe = Deadlock নেই; Unsafe = ঝুঁকি**               |
| Min Resource          | **R = n(m−1)+1**                                      |
| Paging / Segmentation | **Fixed+Internal / Variable+External**                |
| Offset বিট            | **log₂(Page Size)**                                   |
| EAT                   | **h(t+m) + (1−h)(t+2m)**                              |
| Segment Check         | **Offset < Limit** নইলে Trap                          |

---

_➡️ পরবর্তী: **Part 3** (Subtopic 9–12: Virtual Memory, File System, Disk Scheduling ও RAID, Linux ও Windows Basics)।_
