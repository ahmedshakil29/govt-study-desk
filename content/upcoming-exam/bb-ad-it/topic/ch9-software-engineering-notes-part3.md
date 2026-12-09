# ch09-SE - Part 3

# 🛠️ Software Engineering — Part 3

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Notes**
**এই Part-এ আছে:** Metrics ও Estimation → Configuration Management, Git, Maintenance → Quality, SQA, CMMI, ISO, Risk, Project Management

> ⚠️ **চিহ্নের অর্থ:** যেখানে বই বা Standard-ভেদে মতভেদ আছে, সেখানে ⚠️ দিয়ে দুই পক্ষই দেখানো হয়েছে।
> 🎯 **Negative marking (০.২৫)** আছে, তাই Trap ও Difference অংশ মনোযোগ দিয়ে পড়ো।
> 🧮 এই Part-এর সব Calculation (COCOMO, FP, Halstead, PERT/CPM, EVM) আলাদাভাবে কোড চালিয়ে মিলিয়ে নেওয়া হয়েছে।

---

## 📑 সূচিপত্র

8. [Software Metrics ও Estimation](#৮-software-metrics-ও-estimation)
9. [Configuration Management, Git, Software Maintenance](#৯-configuration-management-git-software-maintenance)
10. [Quality, SQA, CMMI, ISO, Risk, Project Management](#১০-quality-sqa-cmmi-iso-risk-project-management)
11. [Quick Revision ও Memory Tricks](#১১-quick-revision-ও-memory-tricks)
12. [Important MCQs (20টি)](#১২-important-mcqs-২০টি)

---

# ৮. Software Metrics ও Estimation

## ৮.১ Measure, Metric, Indicator

| শব্দ          | অর্থ                                                         | উদাহরণ                                    |
| ------------- | ------------------------------------------------------------ | ----------------------------------------- |
| **Measure**   | কোনো বৈশিষ্ট্যের একক মান                                     | একটি Module-এ ৫০০ LOC                     |
| **Metric**    | Measure-গুলোর ভিত্তিতে একটি বৈশিষ্ট্যের **পরিমাপের মানদণ্ড** | Defects/KLOC                              |
| **Indicator** | এক বা একাধিক Metric-এর সমন্বয়ে **অন্তর্দৃষ্টি** দেয়        | Defect Density বাড়ছে মানে Quality সমস্যা |

| Metric-এর শ্রেণি    | কী মাপে                           | উদাহরণ                                   |
| ------------------- | --------------------------------- | ---------------------------------------- |
| **Product Metrics** | Product-এর আকার, জটিলতা, Quality  | LOC, FP, Cyclomatic Complexity, Halstead |
| **Process Metrics** | Process-এর কার্যকারিতা            | Defect Removal Efficiency, Cycle Time    |
| **Project Metrics** | Project-এর Effort, Cost, Schedule | Person-Months, Productivity              |

## ৮.২ LOC (Lines of Code)

**LOC / SLOC:** Source Code-এর লাইন সংখ্যা। বড় হলে **KLOC** (হাজার লাইন)।

**LOC-ভিত্তিক Derived Metric:**

| Metric                   | সূত্র              |
| ------------------------ | ------------------ |
| Productivity             | LOC / Person-Month |
| Quality (Defect Density) | Defects / KLOC     |
| Cost                     | Cost / LOC         |
| Documentation            | Pages / KLOC       |

| সুবিধা                             | অসুবিধা                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------ |
| সহজ, সরল গণনা                      | **Programming Language-এর উপর নির্ভরশীল**                                |
| Tool দিয়ে স্বয়ংক্রিয় গণনা সম্ভব | **সংক্ষিপ্ত (High-level) Language-কে অন্যায্যভাবে কম Productive দেখায়** |
| Estimation Model-এর (COCOMO) ইনপুট | **শুরুতে (Requirement ধাপে) অনুমান করা কঠিন**                            |
|                                    | Code-এর মান বা জটিলতা বোঝায় না                                          |

⚠️ **Physical vs Logical LOC:** Physical LOC = Comment ও ফাঁকা লাইনসহ সব লাইন; Logical LOC = কার্যকর Statement-এর সংখ্যা। সংজ্ঞা বইভেদে ভিন্ন হতে পারে।

## ৮.৩ Function Point (FP)

**Function Point Analysis:** **Allan Albrecht (IBM, ১৯৭৯)**। Software-এর **ব্যবহারকারীর দৃষ্টিকোণ থেকে কার্যকারিতার আকার** মাপে। **Programming Language-নিরপেক্ষ**।

### পাঁচটি Information Domain Value (Component)

| #   | Component                          | অর্থ                                                                   |
| --- | ---------------------------------- | ---------------------------------------------------------------------- |
| 1   | **External Inputs (EI)**           | ব্যবহারকারী/অন্য System থেকে আসা Input (Form, Data Entry)              |
| 2   | **External Outputs (EO)**          | System থেকে বাইরে যাওয়া Output (Report, Message)                      |
| 3   | **External Inquiries (EQ)**        | Input-Output জোড়ায় **অনলাইন Query** (Data পরিবর্তন না করে তথ্য দেখা) |
| 4   | **Internal Logical Files (ILF)**   | System-এর ভেতরে রক্ষিত **Logical Data Group** (Table/File)             |
| 5   | **External Interface Files (EIF)** | অন্য System-এর রক্ষিত ও **এই System ব্যবহার করে** এমন Data             |

### জটিলতা অনুযায়ী Weight (Pressman/IFPUG)

| Component | Simple | Average | Complex |
| --------- | ------ | ------- | ------- |
| **EI**    | 3      | **4**   | 6       |
| **EO**    | 4      | **5**   | 7       |
| **EQ**    | 3      | **4**   | 6       |
| **ILF**   | 7      | **10**  | 15      |
| **EIF**   | 5      | **7**   | 10      |

⚠️ **মতভেদ:** কিছু (বিশেষ করে ভারতীয় ও বাংলাদেশি) পাঠ্যবইয়ে সরল Weight ব্যবহৃত হয়: **Inputs×4, Outputs×5, Inquiries×4, Files×10, Interfaces×10**। এখানে Interface-এর Weight **১০** (IFPUG Average-এ **৭**)। প্রশ্নে Weight না দেওয়া থাকলে বইয়ের Weight অনুসরণ করো।

### FP-এর সূত্র

```
UFP (Unadjusted FP) = Σ (Count × Weight)

VAF (Value Adjustment Factor) = 0.65 + 0.01 × TDI
   যেখানে TDI (Total Degree of Influence) = ১৪টি General System Characteristic-এর রেটিংয়ের যোগফল
   প্রতিটি GSC-এর রেটিং: 0 (প্রভাব নেই) থেকে 5 (অত্যন্ত প্রভাব)
   তাই TDI-এর পরিসর: 0–70, VAF-এর পরিসর: 0.65–1.35

FP = UFP × VAF
```

### ধাপে ধাপে Calculation উদাহরণ

**দেওয়া আছে:** EI = 20, EO = 12, EQ = 8, ILF = 6, EIF = 4 (সব Average জটিলতা), TDI = 42।

| Component | Count | Weight (Average) | গুণফল   |
| --------- | ----- | ---------------- | ------- |
| EI        | 20    | 4                | 80      |
| EO        | 12    | 5                | 60      |
| EQ        | 8     | 4                | 32      |
| ILF       | 6     | 10               | 60      |
| EIF       | 4     | 7                | 28      |
| **UFP**   |       |                  | **260** |

```
VAF = 0.65 + 0.01 × 42 = 0.65 + 0.42 = 1.07
FP  = 260 × 1.07 = 278.2
```

| সুবিধা                                    | অসুবিধা                                      |
| ----------------------------------------- | -------------------------------------------- |
| **Language-নিরপেক্ষ**                     | **GSC রেটিং Subjective** (ব্যক্তিভেদে ভিন্ন) |
| **Requirement/Design ধাপেই** অনুমান সম্ভব | গণনায় অভিজ্ঞতা লাগে                         |
| ব্যবহারকারীর কাছে বোধগম্য                 | FP-র **সরাসরি ভৌত অর্থ নেই**                 |
|                                           | Real-time/Embedded System-এ কম উপযোগী        |

**সম্পর্কিত ধারণা:** **Feature Point** (Jones; Algorithm-এর জটিলতা যোগ করে, Real-time System-এর জন্য), **Object Points** (COCOMO II-এ প্রাথমিক ধাপে), **Use Case Points**।

## ৮.৪ COCOMO (Constructive Cost Model)

**নির্মাতা:** **Barry Boehm, ১৯৮১** (বই: _Software Engineering Economics_)। **LOC-ভিত্তিক Algorithmic Cost Estimation Model**।

### তিনটি Level

| Level                   | বর্ণনা                                                             |
| ----------------------- | ------------------------------------------------------------------ |
| **Basic COCOMO**        | শুধু আকার (KLOC) থেকে দ্রুত মোটামুটি অনুমান                        |
| **Intermediate COCOMO** | Basic + **১৫টি Cost Driver** (Effort Adjustment Factor, EAF)       |
| **Detailed COCOMO**     | Intermediate + **Phase-ভিত্তিক** ও Module/Subsystem স্তরে বিশ্লেষণ |

### তিনটি Project Mode

| Mode              | বৈশিষ্ট্য                                          | আকার (প্রচলিত)           | উদাহরণ                                            |
| ----------------- | -------------------------------------------------- | ------------------------ | ------------------------------------------------- |
| **Organic**       | ছোট দল, পরিচিত পরিবেশ, **নমনীয়** Requirement      | ~২–৫০ KLOC               | Payroll, সরল Inventory System                     |
| **Semi-detached** | মাঝারি দল, **মিশ্র অভিজ্ঞতা**, মাঝামাঝি Constraint | ~৫০–৩০০ KLOC             | Compiler, Database System, Transaction Processing |
| **Embedded**      | **কঠোর Hardware/Software/Operational Constraint**  | সাধারণত ৩০০ KLOC-এর বেশি | Real-time System, Avionics, ATM Controller        |

⚠️ **মতভেদ:** KLOC-এর সীমা বইভেদে সামান্য ভিন্ন হতে পারে। মূল পার্থক্য আকারে নয়, **সীমাবদ্ধতা ও দলের অভিজ্ঞতায়**।

### Basic COCOMO-র সূত্র

```
Effort (E)      = a × (KLOC)^b            [Person-Months]
Dev. Time (D)   = c × (E)^d               [Months]
People (N)      = E / D                    [Persons]
```

| Mode              | a       | b        | c   | d        |
| ----------------- | ------- | -------- | --- | -------- |
| **Organic**       | **2.4** | **1.05** | 2.5 | **0.38** |
| **Semi-detached** | **3.0** | **1.12** | 2.5 | **0.35** |
| **Embedded**      | **3.6** | **1.20** | 2.5 | **0.32** |

### ধাপে ধাপে Calculation উদাহরণ (৩২ KLOC, Organic)

```
E = 2.4 × (32)^1.05
  = 2.4 × 38.05
  ≈ 91.3 Person-Months

D = 2.5 × (91.3)^0.38
  ≈ 2.5 × 5.55
  ≈ 13.9 Months

N = E / D = 91.3 / 13.9 ≈ 6.6 Persons (≈ 7 জন)
```

**একই ৩২ KLOC-এর তিন Mode-এর তুলনা:**

| Mode          | Effort (PM) | Time (Months) | People |
| ------------- | ----------- | ------------- | ------ |
| Organic       | **91.3**    | 13.9          | 6.6    |
| Semi-detached | **145.5**   | 14.3          | 10.2   |
| Embedded      | **230.4**   | 14.3          | 16.2   |

> **অন্তর্দৃষ্টি:** একই আকারে Constraint যত কঠিন, Effort তত বেশি। কিন্তু **Development Time তুলনামূলকভাবে কাছাকাছি** থাকে।

### Intermediate COCOMO

```
Effort = a × (KLOC)^b × EAF           (EAF = ১৫টি Cost Driver-এর গুণফল)
```

| Mode          | a (**Intermediate**) | b    |
| ------------- | -------------------- | ---- |
| Organic       | **3.2**              | 1.05 |
| Semi-detached | **3.0**              | 1.12 |
| Embedded      | **2.8**              | 1.20 |

> **Trap:** Basic-এর `a` (2.4, 3.0, 3.6) এবং Intermediate-এর `a` (3.2, 3.0, 2.8) আলাদা। শুধু **Semi-detached-এর `a = 3.0`** দুটোতেই এক।

**উদাহরণ:** ৩২ KLOC Organic, EAF = 1.15 → E = 3.2 × 32^1.05 × 1.15 = 3.2 × 38.05 × 1.15 ≈ **140.0 PM** (EAF ছাড়া ≈ 121.8 PM)।

**১৫টি Cost Driver (৪ শ্রেণি):**

| শ্রেণি        | Driver                                                                                                                                                |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Product**   | RELY (Reliability), DATA (Database size), CPLX (Complexity)                                                                                           |
| **Computer**  | TIME (Execution time constraint), STOR (Storage constraint), VIRT (Virtual machine volatility), TURN (Turnaround time)                                |
| **Personnel** | ACAP (Analyst capability), AEXP (Application experience), PCAP (Programmer capability), VEXP (Virtual machine experience), LEXP (Language experience) |
| **Project**   | MODP (Modern programming practices), TOOL (Software tools), SCED (Schedule constraint)                                                                |

### COCOMO II (সংক্ষেপে)

| মডেল                        | কখন                        | Size ইনপুট          |
| --------------------------- | -------------------------- | ------------------- |
| **Application Composition** | প্রাথমিক Prototype ধাপ     | **Object Points**   |
| **Early Design**            | Architecture-র আগে         | **Function Points** |
| **Post-Architecture**       | Architecture ঠিক হওয়ার পর | **KSLOC** (বা FP)   |

- COCOMO II-এ **Scale Factor** (৫টি) ও **Effort Multiplier** (Post-Architecture-এ ১৭টি)।
- সূত্র: `Effort = A × (Size)^E × ΠEM`, যেখানে `E = B + 0.01 × ΣSF` (প্রচলিত ক্যালিব্রেশনে A ≈ 2.94, B = 0.91)।

### অন্যান্য Estimation Technique

| Technique                         | সংক্ষেপে                                                 |
| --------------------------------- | -------------------------------------------------------- |
| **Expert Judgment / Delphi**      | বিশেষজ্ঞদের বেনামী পুনরাবৃত্ত মতামত থেকে ঐকমত্য (Delphi) |
| **Analogy**                       | অতীতের অনুরূপ Project-এর সাথে তুলনা                      |
| **Putnam (SLIM) Model**           | **Rayleigh-Norden Curve**-ভিত্তিক Effort বন্টন           |
| **Bottom-up (WBS-ভিত্তিক)**       | ছোট Task-এর অনুমান যোগ করা                               |
| **Three-point (PERT) Estimation** | (O + 4M + P) / 6                                         |

## ৮.৫ Cyclomatic Complexity

**Cyclomatic Complexity V(G):** **Thomas McCabe, ১৯৭৬**। Program-এর **যুক্তিগত (Logical) জটিলতা** এবং **Independent Path-এর সংখ্যা** মাপে (Control Flow Graph থেকে)।

### তিনটি সূত্র (সব সমান উত্তর দেবে)

```
1)  V(G) = E − N + 2P          (E = Edge, N = Node, P = Connected Component; একটি Program-এ P = 1)
2)  V(G) = Decision (Predicate) Node-এর সংখ্যা + 1
3)  V(G) = Region-এর সংখ্যা     (Bounded Region + বাইরের ১টি Region)
```

### ধাপে ধাপে উদাহরণ

```c
1. read(n);
2. if (n > 0)
3.     while (n > 0)
4.         n = n - 1;
5. print(n);
6. end
```

```mermaid
flowchart TD
    N1[1: read n] --> N2{2: if n > 0}
    N2 -->|true| N3{3: while n > 0}
    N2 -->|false| N5[5: print n]
    N3 -->|true| N4[4: n = n - 1]
    N4 --> N3
    N3 -->|false| N5
    N5 --> N6[6: end]
```

| সূত্র        | হিসাব                           | ফল    |
| ------------ | ------------------------------- | ----- |
| E − N + 2P   | Edge = ৭, Node = ৬ → 7 − 6 + 2  | **3** |
| Decision + 1 | `if` ও `while` = ২টি → 2 + 1    | **3** |
| Region       | ২টি Bounded Region + ১টি বাইরের | **3** |

**V(G) = 3**, অর্থাৎ **৩টি Independent Path**, এবং Branch Coverage-র জন্য **ন্যূনতম ৩টি Test Case**।

**Compound Condition:** `if (a && b)` সাধারণত **২টি** Decision ধরা হয় (প্রতিটি সরল শর্ত আলাদা)। `switch`-এ প্রতিটি `case` Label (default বাদে) **+১**।

### V(G)-র ব্যাখ্যা

| V(G)      | জটিলতা                              | ঝুঁকি              |
| --------- | ----------------------------------- | ------------------ |
| **1–10**  | সরল Program                         | নিম্ন; পরীক্ষা সহজ |
| **11–20** | মাঝারি জটিল                         | মাঝারি             |
| **21–50** | জটিল                                | উচ্চ               |
| **> 50**  | অত্যন্ত জটিল (প্রায় অপরীক্ষণযোগ্য) | অতি উচ্চ           |

> **নিয়ম:** প্রতি Module-এ সাধারণত **V(G) ≤ 10** রাখা উচিত।

## ৮.৬ Halstead Metrics

**Maurice Halstead, ১৯৭৭**। Program-এর **Operator ও Operand-এর সংখ্যা** থেকে হিসাব।

| প্রতীক | অর্থ                            |
| ------ | ------------------------------- |
| n₁     | **Distinct** Operator-এর সংখ্যা |
| n₂     | **Distinct** Operand-এর সংখ্যা  |
| N₁     | **মোট** Operator-এর সংখ্যা      |
| N₂     | **মোট** Operand-এর সংখ্যা       |

| Metric                   | সূত্র                                   |
| ------------------------ | --------------------------------------- |
| **Vocabulary (n)**       | n₁ + n₂                                 |
| **Length (N)**           | N₁ + N₂                                 |
| **Estimated Length (N̂)** | n₁ log₂ n₁ + n₂ log₂ n₂                 |
| **Volume (V)**           | N × log₂ n                              |
| **Difficulty (D)**       | (n₁ / 2) × (N₂ / n₂)                    |
| **Effort (E)**           | D × V                                   |
| **Time (T)**             | E / 18 সেকেন্ড (**Stroud number = 18**) |
| **Delivered Bugs (B)**   | V / 3000 (প্রচলিত সূত্র)                |

**উদাহরণ:** n₁ = 10, n₂ = 7, N₁ = 30, N₂ = 20।

```
n = 10 + 7 = 17
N = 30 + 20 = 50
V = 50 × log₂(17) = 50 × 4.087 ≈ 204.4
D = (10/2) × (20/7) = 5 × 2.857 ≈ 14.29
E = D × V ≈ 14.29 × 204.4 ≈ 2919.6
T = E / 18 ≈ 162.2 সেকেন্ড
B = V / 3000 ≈ 0.068
```

## ৮.৭ অন্যান্য গুরুত্বপূর্ণ Metric

### Reliability Metrics

| Metric                                | অর্থ                                       |
| ------------------------------------- | ------------------------------------------ |
| **MTTF** (Mean Time To Failure)       | Failure ঘটার গড় সময় (মেরামতযোগ্য না হলে) |
| **MTTR** (Mean Time To Repair)        | মেরামতে গড় সময়                           |
| **MTBF** (Mean Time Between Failures) | **MTBF = MTTF + MTTR**                     |
| **POFOD**                             | Probability of Failure On Demand           |
| **ROCOF**                             | Rate of Occurrence of Failure              |
| **Availability**                      | **MTTF / (MTTF + MTTR) × 100%**            |

**উদাহরণ:** MTTF = 200 ঘণ্টা, MTTR = 10 ঘণ্টা → MTBF = 210 ঘণ্টা; Availability = 200 / 210 ≈ **95.24%**।

⚠️ **মতভেদ:** কিছু বই Availability-র সূত্রে MTBF/(MTBF+MTTR) ব্যবহার করে। প্রশ্নে সংজ্ঞা দেখে সূত্র বাছাই করো।

### Defect-সম্পর্কিত

| Metric                              | সূত্র                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------- |
| **Defect Density**                  | Defects / KLOC                                                                        |
| **DRE (Defect Removal Efficiency)** | E / (E + D) যেখানে E = Delivery-র আগে পাওয়া ত্রুটি, D = Delivery-র পরে পাওয়া ত্রুটি |

### CK Metrics (Object-Oriented, Chidamber & Kemerer, ৬টি)

| Metric   | অর্থ                        |
| -------- | --------------------------- |
| **WMC**  | Weighted Methods per Class  |
| **DIT**  | Depth of Inheritance Tree   |
| **NOC**  | Number of Children          |
| **CBO**  | Coupling Between Objects    |
| **RFC**  | Response For a Class        |
| **LCOM** | Lack of Cohesion of Methods |

## ⚠️ ৮.৮ Common Confusions ও Exam Traps (Subtopic 8)

- ❌ "FP Programming Language-এর উপর নির্ভর করে" → ✅ FP **Language-নিরপেক্ষ**; LOC নির্ভরশীল।
- ❌ "VAF = 1 + 0.01 × TDI" → ✅ **VAF = 0.65 + 0.01 × TDI** (পরিসর 0.65–1.35)।
- ❌ "FP-তে ১৫টি GSC" → ✅ **১৪টি** General System Characteristic; COCOMO Intermediate-এ **১৫টি** Cost Driver।
- ❌ "Basic ও Intermediate COCOMO-র `a` একই" → ✅ Organic: Basic **2.4**, Intermediate **3.2**।
- ❌ "Embedded Mode = সবচেয়ে কম Effort" → ✅ Embedded-এ **Effort সবচেয়ে বেশি** (a = 3.6, b = 1.20)।
- ❌ "COCOMO FP-ভিত্তিক" → ✅ COCOMO (Basic/Intermediate) **KLOC-ভিত্তিক**; COCOMO II-এর Early Design ধাপে FP আসে।
- ❌ "Cyclomatic Complexity = Decision সংখ্যা" → ✅ **Decision + 1**।
- ❌ "McCabe-এর সূত্র E + N − 2" → ✅ **E − N + 2P**।
- ❌ "V(G) বেশি = ভালো Code" → ✅ বেশি V(G) = **বেশি জটিল, বেশি ঝুঁকি**।
- ❌ "Halstead Volume = N + log₂ n" → ✅ **V = N × log₂ n**।
- ❌ "MTBF = MTTF − MTTR" → ✅ **MTBF = MTTF + MTTR**।
- ❌ "LOC Requirement ধাপেই নির্ভুল জানা যায়" → ✅ শুরুতে অনুমান করা **কঠিন**।

---

# ৯. Configuration Management, Git, Software Maintenance

## ৯.১ Software Configuration Management (SCM)

**SCM:** Software-এর পরিবর্তন **শনাক্ত, নিয়ন্ত্রণ ও নথিবদ্ধ** করার Umbrella Activity, যাতে **অখণ্ডতা (Integrity) ও ট্রেসযোগ্যতা** বজায় থাকে। **উদ্দেশ্য:** পরিবর্তন অনিয়ন্ত্রিত বিশৃঙ্খলা না হয়ে নিয়ন্ত্রিত প্রক্রিয়ায় ঘটা।

### SCM-এর প্রধান কাজ

| #   | কাজ                                             | অর্থ                                                      |
| --- | ----------------------------------------------- | --------------------------------------------------------- |
| 1   | **Configuration Identification**                | কোন Item নিয়ন্ত্রণে থাকবে তা শনাক্ত ও নামকরণ             |
| 2   | **Version Control**                             | Item-এর বিভিন্ন Version পরিচালনা                          |
| 3   | **Change Control**                              | পরিবর্তনের অনুরোধ মূল্যায়ন, অনুমোদন ও বাস্তবায়ন         |
| 4   | **Configuration Auditing**                      | নিশ্চিত করা যে পরিবর্তন সঠিকভাবে হয়েছে ও Baseline মেনেছে |
| 5   | **Configuration Status Reporting (Accounting)** | কী, কখন, কে বদলাল তার নথি                                 |

⚠️ **মতভেদ:** Pressman এই **৫টি** কাজ বলেন। IEEE সংজ্ঞায় সাধারণত **৪টি** (Identification, Control, Status Accounting, Audit), যেখানে Version Control ও Change Control মিলে "Control"। সংখ্যা এলে বইয়ের ধরন দেখো।

### মূল পরিভাষা

| শব্দ                                  | অর্থ                                                                                                                                     |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **SCI (Software Configuration Item)** | SCM-এর আওতাধীন যেকোনো Work Product: Source Code, SRS, Design Doc, Test Plan, User Manual                                                 |
| **Baseline**                          | **আনুষ্ঠানিকভাবে Review ও অনুমোদিত** Work Product, যা পরবর্তী উন্নয়নের ভিত্তি এবং **শুধু Formal Change Control**-এর মাধ্যমে বদলানো যায় |
| **Version**                           | Item-এর একটি নির্দিষ্ট রূপ (সময়ের সাথে বিবর্তন)                                                                                         |
| **Variant**                           | একই সময়ে সমান্তরালে থাকা ভিন্ন রূপ (ভিন্ন Platform/Customer-এর জন্য)                                                                    |
| **Release**                           | Customer-কে বিতরণযোগ্য Version                                                                                                           |
| **CCB (Change Control Board)**        | পরিবর্তনের অনুরোধ অনুমোদন/বাতিলের দায়িত্বপ্রাপ্ত দল                                                                                     |
| **Repository**                        | সব SCI ও তাদের ইতিহাসের সংরক্ষণস্থল                                                                                                      |

**সাধারণ Baseline:** **Functional** (SRS অনুমোদিত), **Allocated** (Design অনুমোদিত), **Product** (চূড়ান্ত Product)।

### Change Control Process

```mermaid
flowchart LR
    A[Change Request] --> B[Impact Evaluation]
    B --> C{CCB Decision}
    C -->|Rejected| D[Notify Requester]
    C -->|Approved| E[Implement Change]
    E --> F[Test and Verify]
    F --> G[Update Baseline and Release]
    G --> H[Report and Audit]
```

## ৯.২ Version Control System (VCS)

**VCS:** ফাইলের পরিবর্তনের **ইতিহাস রেকর্ড** করে, পুরনো Version ফিরিয়ে আনতে ও একাধিক Developer-এর সহযোগিতায় সাহায্য করে।

### Centralized (CVCS) বনাম Distributed (DVCS)

| বিষয়                   | **Centralized VCS**                 | **Distributed VCS**                                |
| ----------------------- | ----------------------------------- | -------------------------------------------------- |
| উদাহরণ                  | **SVN (Subversion), CVS, Perforce** | **Git, Mercurial**                                 |
| Repository              | **একটি কেন্দ্রীয় Server**          | **প্রতি Developer-এর কাছে পূর্ণ Repository-র কপি** |
| Offline কাজ             | সীমিত                               | **Offline-এ Commit, Log, Branch সম্ভব**            |
| Single Point of Failure | **আছে** (Server নষ্ট হলে সমস্যা)    | **কম** (অনেক কপি আছে)                              |
| Branching               | তুলনামূলক ভারী                      | **হালকা ও দ্রুত**                                  |
| গতি                     | Server-নির্ভর                       | অধিকাংশ কাজ **Local**-এ, দ্রুত                     |

## ৯.৩ Git Basics

**Git:** **Linus Torvalds** তৈরি করেন **২০০৫ সালে** (Linux Kernel Development-এর জন্য)। এটি একটি **Distributed Version Control System**।

> **Git বনাম GitHub:** **Git = VCS টুল** (Command Line); **GitHub = Git Repository হোস্টিং প্ল্যাটফর্ম** (Pull Request, Issues, Fork সহ)। অন্যান্য: GitLab, Bitbucket।

### Git-এর তিনটি এলাকা ও তিনটি অবস্থা

```
Working Directory ──git add──► Staging Area (Index) ──git commit──► Local Repository (.git)
                                                                          │  ▲
                                                                  git push│  │git pull / fetch
                                                                          ▼  │
                                                                   Remote Repository (origin)
```

| অবস্থা        | অর্থ                                 |
| ------------- | ------------------------------------ |
| **Modified**  | ফাইল বদলেছে, এখনও Stage হয়নি        |
| **Staged**    | পরবর্তী Commit-এর জন্য চিহ্নিত       |
| **Committed** | Local Repository-তে নিরাপদে সংরক্ষিত |

**Commit ID:** Git প্রতিটি Commit-কে **SHA-1 Hash** (৪০ Hexadecimal অক্ষর) দিয়ে শনাক্ত করে।

### গুরুত্বপূর্ণ Git Command

| Command                                | কাজ                                                               |
| -------------------------------------- | ----------------------------------------------------------------- |
| `git init`                             | নতুন Local Repository তৈরি                                        |
| `git clone <url>`                      | Remote Repository-র **পূর্ণ কপি** Local-এ নামানো                  |
| `git status`                           | বর্তমান অবস্থা (Modified/Staged/Untracked) দেখা                   |
| `git add <file>`                       | ফাইল **Staging Area**-তে যোগ                                      |
| `git commit -m "msg"`                  | Staged পরিবর্তন **Local Repository-তে সংরক্ষণ**                   |
| `git log`                              | Commit-এর ইতিহাস                                                  |
| `git diff`                             | পরিবর্তনের পার্থক্য                                               |
| `git branch`                           | Branch তালিকা/তৈরি                                                |
| `git checkout <branch>` / `git switch` | Branch বদলানো (`checkout -b` তৈরি করে বদলায়)                     |
| `git merge <branch>`                   | অন্য Branch-এর পরিবর্তন বর্তমান Branch-এ একত্র                    |
| `git rebase <branch>`                  | Commit-গুলো অন্য Branch-এর মাথায় নতুন করে বসানো                  |
| `git push`                             | Local Commit **Remote**-এ পাঠানো                                  |
| `git pull`                             | Remote থেকে আনা **এবং** Merge (`fetch + merge`)                   |
| `git fetch`                            | Remote-এর পরিবর্তন **নামিয়ে আনা, Merge ছাড়া**                   |
| `git stash`                            | অসম্পূর্ণ (Uncommitted) পরিবর্তন **সাময়িকভাবে তুলে রাখা**        |
| `git tag`                              | নির্দিষ্ট Commit-এ Label (যেমন Release v1.0)                      |
| `git reset`                            | HEAD/Staging সরিয়ে আগের অবস্থায় যাওয়া (ইতিহাস বদলাতে পারে)     |
| `git revert`                           | নির্দিষ্ট Commit-কে **বাতিল করে নতুন Commit** তৈরি (ইতিহাস অক্ষত) |

**অন্যান্য শব্দ:** **HEAD** = বর্তমান Commit/Branch-এর নির্দেশক; **origin** = Remote-এর ডিফল্ট নাম; **`.gitignore`** = Track হবে না এমন ফাইলের তালিকা। **Fork** ও **Pull Request** Git-এর নিজস্ব Command নয়, এগুলো **GitHub/GitLab-এর ফিচার**।

> ডিফল্ট Branch-এর নাম ঐতিহাসিকভাবে `master`, আধুনিক Platform-এ সাধারণত `main`।

```mermaid
gitGraph
    commit
    commit
    branch feature
    checkout feature
    commit
    commit
    checkout main
    merge feature
```

### গুরুত্বপূর্ণ তুলনা

| তুলনা                 | পার্থক্য                                                                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **fetch বনাম pull**   | `fetch` শুধু Remote-এর তথ্য নামায়, **Working Branch বদলায় না**; `pull` = `fetch` + `merge` (বা Rebase), **Branch বদলে দেয়**                                 |
| **merge বনাম rebase** | Merge **ইতিহাস অক্ষত রাখে** (Merge Commit তৈরি হতে পারে); Rebase **ইতিহাস সরলরেখায় সাজায়** (Commit নতুন হয়)। **Shared/Public Branch-এ Rebase করা উচিত নয়** |
| **reset বনাম revert** | Reset **পিছিয়ে যায়** (ইতিহাস বদলাতে পারে); Revert **নতুন Commit দিয়ে বাতিল** করে (নিরাপদ, Shared Branch-এ উপযুক্ত)                                          |
| **clone বনাম fork**   | Clone = Local কপি; Fork = **নিজের Account-এ Remote কপি** (GitHub ফিচার)                                                                                        |
| **add বনাম commit**   | Add = **Stage করা**; Commit = **Repository-তে স্থায়ীভাবে সংরক্ষণ**                                                                                            |

**Merge Conflict:** দুটি Branch-এ **একই লাইন** ভিন্নভাবে বদলালে Git নিজে মেলাতে পারে না। **হাতে সমাধান** করে আবার Commit করতে হয়। Conflict Marker: `<<<<<<<`, `=======`, `>>>>>>>`।

**Branching Strategy:** **Git Flow** (`main`, `develop`, `feature`, `release`, `hotfix`), **GitHub Flow** (সরল: `main` + Feature Branch + PR), **Trunk-based Development** (ছোট, ঘন ঘন Merge)।

## ৯.৪ Software Maintenance

**Software Maintenance:** Software **Delivery-র পরে** ত্রুটি সংশোধন, Performance উন্নয়ন বা পরিবর্তিত পরিবেশে মানানো। এটি সাধারণত **Software Life Cycle-এর সবচেয়ে ব্যয়বহুল ধাপ** (সাধারণত মোট খরচের বড় অংশ, প্রায়শই ৬০%-এর বেশি বলা হয়)।

### Maintenance-এর চার ধরন (ISO/IEC 14764)

| ধরন            | উদ্দেশ্য                                                  | উদাহরণ                                   |
| -------------- | --------------------------------------------------------- | ---------------------------------------- |
| **Corrective** | **ত্রুটি (Bug) সংশোধন**                                   | Crash বা ভুল হিসাব ঠিক করা               |
| **Adaptive**   | **পরিবেশ পরিবর্তনে** মানানো (OS, Hardware, আইন, Platform) | নতুন OS Version-এ চালানো; নতুন Tax নিয়ম |
| **Perfective** | **নতুন Feature যোগ ও Performance/Usability উন্নয়ন**      | নতুন Report, দ্রুততর Search              |
| **Preventive** | **ভবিষ্যৎ সমস্যা প্রতিরোধ ও Maintainability বাড়ানো**     | Refactoring, Documentation আপডেট         |

**আনুমানিক অনুপাত (Lientz ও Swanson, ১৯৮০; প্রচলিত ধারণা):** Perfective ≈ ৫০%, Adaptive ≈ ২৫%, Corrective ≈ ২০%, Preventive ≈ ৫%।
⚠️ সংখ্যাগুলো সমীক্ষাভেদে ভিন্ন, **ক্রম (Perfective সর্বোচ্চ)** মনে রাখাই নিরাপদ।

⚠️ **মতভেদ:** কিছু বই Refactoring/Restructuring-কে **Perfective**-এর অংশ ধরে। ISO 14764 ও Pressman-এর ধারণায় Maintainability উন্নয়ন **Preventive**। প্রশ্নে "ভবিষ্যৎ Maintenance সহজ করতে" থাকলে **Preventive**।

### Lehman-এর সূত্র (Software Evolution)

| #    | সূত্র                                                                               |
| ---- | ----------------------------------------------------------------------------------- |
| I    | **Continuing Change**: ব্যবহৃত Software ক্রমাগত পরিবর্তন না করলে ক্রমে অকার্যকর হয় |
| II   | **Increasing Complexity**: পরিবর্তনের সাথে জটিলতা বাড়ে, চেষ্টা না করলে             |
| III  | **Self-regulation**: Evolution Process নিজে নিজে নিয়ন্ত্রিত প্রবণতা দেখায়         |
| IV   | **Conservation of Organisational Stability**: কাজের গড় হার প্রায় স্থির            |
| V    | **Conservation of Familiarity**: Release-এ পরিবর্তন সীমিত রাখা দরকার                |
| VI   | **Continuing Growth**: কার্যকারিতা ক্রমাগত বাড়াতে হয়                              |
| VII  | **Declining Quality**: খাপ না খাওয়ালে Quality কমে                                  |
| VIII | **Feedback System**: Evolution একটি Multi-level Feedback System                     |

### Reverse Engineering, Re-engineering ও সম্পর্কিত ধারণা

| শব্দ                    | অর্থ                                                                                                |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| **Reverse Engineering** | বিদ্যমান Code/System **বিশ্লেষণ করে Design বা Specification পুনরুদ্ধার**                            |
| **Restructuring**       | কার্যকারিতা না বদলে Code/Data-র **গঠন উন্নত** করা (**Refactoring** এর কাছাকাছি)                     |
| **Forward Engineering** | উচ্চ স্তরের Design থেকে নতুন Code তৈরি                                                              |
| **Re-engineering**      | **Reverse Engineering + (Restructuring) + Forward Engineering**, বিদ্যমান System নতুন রূপে পুনর্গঠন |

**Re-engineering Process (Pressman):** Inventory Analysis → Document Restructuring → **Reverse Engineering** → Code Restructuring → Data Restructuring → **Forward Engineering**।

> **Legacy System:** পুরনো কিন্তু ব্যবসায়ের জন্য গুরুত্বপূর্ণ System। প্রতিস্থাপন ঝুঁকিপূর্ণ হলে Re-engineering বা ধাপে ধাপে আধুনিকায়ন করা হয়।
> 🏦 **Banking প্রেক্ষাপট (সাধারণ পর্যবেক্ষণ):** পুরনো Core Banking System প্রায়ই Legacy; পুরো প্রতিস্থাপনের ঝুঁকি বেশি বলে Adaptive/Perfective Maintenance ও ধাপে ধাপে Migration প্রচলিত।

## ⚠️ ৯.৫ Common Confusions ও Exam Traps (Subtopic 9)

- ❌ "Baseline যেকোনো কপি" → ✅ Baseline = **আনুষ্ঠানিকভাবে অনুমোদিত**, শুধু **Formal Change Control** দিয়ে বদলানো যায়।
- ❌ "git pull শুধু Download করে" → ✅ `git pull` = **fetch + merge**; শুধু Download করে **fetch**।
- ❌ "Git = GitHub" → ✅ Git **টুল**, GitHub **হোস্টিং সার্ভিস**।
- ❌ "git add Repository-তে সংরক্ষণ করে" → ✅ `add` **Stage** করে; `commit` **সংরক্ষণ** করে।
- ❌ "Fork একটি Git Command" → ✅ Fork **GitHub/GitLab-এর ফিচার**।
- ❌ "Git একটি Centralized VCS" → ✅ **Distributed**।
- ❌ "Rebase সবসময় নিরাপদ" → ✅ **Shared Branch-এ নয়**, কারণ ইতিহাস বদলে যায়।
- ❌ "git revert আগের অবস্থায় ফেরে (ইতিহাস মুছে)" → ✅ Revert **নতুন Commit** বানিয়ে বাতিল করে।
- ❌ "নতুন OS-এ মানানো = Corrective" → ✅ **Adaptive**।
- ❌ "নতুন Feature যোগ = Adaptive" → ✅ **Perfective**।
- ❌ "Preventive = Bug Fix" → ✅ Bug Fix = **Corrective**; Preventive = **ভবিষ্যৎ-মুখী Maintainability উন্নয়ন**।
- ❌ "Reverse Engineering = Re-engineering" → ✅ Reverse = **বিশ্লেষণ করে Design পুনরুদ্ধার**; Re-engineering = **পুনর্গঠন** (Reverse + Forward)।

---

# ১০. Quality, SQA, CMMI, ISO, Risk, Project Management

## ১০.১ Software Quality

**Quality-র সংজ্ঞা:**

- **Juran:** _Fitness for use_ (ব্যবহারের উপযুক্ততা)
- **Crosby:** _Conformance to requirements_ (চাহিদা মেনে চলা)
- **Pressman:** কার্যকর Software Process প্রয়োগ করে তৈরি **উপযোগী Product**, যা ব্যবহারকারী ও Producer উভয়ের জন্য মূল্য আনে।

### McCall-এর Quality Model (১১টি Factor, ৩ শ্রেণি)

| শ্রেণি                              | Factor                                                         |
| ----------------------------------- | -------------------------------------------------------------- |
| **Product Operation** (পরিচালনা)    | **Correctness, Reliability, Efficiency, Integrity, Usability** |
| **Product Revision** (সংশোধন)       | **Maintainability, Flexibility, Testability**                  |
| **Product Transition** (স্থানান্তর) | **Portability, Reusability, Interoperability**                 |

**Mnemonic:** Operation (৫) = **CREIU**; Revision (৩) = **MFT**; Transition (৩) = **PRI**।

### ISO/IEC 9126 (২০০১) — ৬টি Characteristic

| #   | Characteristic      |
| --- | ------------------- |
| 1   | **Functionality**   |
| 2   | **Reliability**     |
| 3   | **Usability**       |
| 4   | **Efficiency**      |
| 5   | **Maintainability** |
| 6   | **Portability**     |

**Mnemonic: FRUEMP**। **Security** ৯১২৬-এ আলাদা মূল Characteristic নয়; এটি **Functionality-র উপ-বৈশিষ্ট্য**।

### ISO/IEC 25010 (SQuaRE, ২০১১) — ৯১২৬-এর উত্তরসূরি

**Product Quality Model — ৮টি Characteristic:** Functional Suitability, Performance Efficiency, Compatibility, Usability, Reliability, **Security**, Maintainability, Portability।
**Quality in Use Model:** Effectiveness, Efficiency, Satisfaction, Freedom from Risk, Context Coverage।

⚠️ **সংস্করণভেদ:** ২০১১ সংস্করণে **৮টি**। ২০২৩-এর হালনাগাদ সংস্করণে কিছু নাম ও Characteristic বদলেছে (আমার জানা মতে Safety যুক্ত হয়েছে এবং Usability/Portability-র নাম পরিবর্তিত); এর সঠিক বিবরণে **নিশ্চিত নই**। পরীক্ষায় সাধারণত **২০১১-র ৮টি** আসে।

### FURPS (Hewlett-Packard)

**F**unctionality, **U**sability, **R**eliability, **P**erformance, **S**upportability।

## ১০.২ SQA (Software Quality Assurance)

**SQA:** Software Process জুড়ে প্রযোজ্য **Umbrella Activity**, যা নিশ্চিত করে Software নির্ধারিত Standard ও Quality মান পূরণ করছে।

**SQA-এর কার্যক্রম:** Standard স্থাপন, **Review ও Audit**, Testing, Defect সংগ্রহ ও বিশ্লেষণ, Change Management, Training, Vendor/Security/Risk Management। **SQA Plan:** IEEE 730।

### QA বনাম QC

| বিষয়     | **QA (Quality Assurance)**    | **QC (Quality Control)**      |
| --------- | ----------------------------- | ----------------------------- |
| ফোকাস     | **Process**                   | **Product**                   |
| প্রকৃতি   | **প্রতিরোধমূলক (Preventive)** | **শনাক্তকরণমূলক (Detective)** |
| কখন       | পুরো Development জুড়ে        | সাধারণত Product তৈরির পর      |
| কার্যক্রম | Standard, Audit, Training     | **Testing**, Inspection       |
| প্রশ্ন    | "ঠিকভাবে বানাচ্ছি তো?"        | "যা বানালাম তা ঠিক আছে তো?"   |

### Review-এর ধরন

| ধরন                              | আনুষ্ঠানিকতা           | বৈশিষ্ট্য                                                                                                                                         |
| -------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Informal Review / Desk Check** | সবচেয়ে কম             | Peer নিজে বা অনানুষ্ঠানিকভাবে দেখে                                                                                                                |
| **Walkthrough**                  | অনানুষ্ঠানিক           | **Author নেতৃত্ব দেয়**, Peer-দের সামনে ব্যাখ্যা করে; শিক্ষা ও ত্রুটি সন্ধান                                                                      |
| **Technical Review (FTR)**       | আনুষ্ঠানিক             | প্রযুক্তিগত বিশেষজ্ঞদের Peer Review; Pressman-এ ৩–৫ জন, প্রস্তুতি ও সভা প্রতিটি সাধারণত ২ ঘণ্টার মধ্যে                                            |
| **Inspection**                   | **সবচেয়ে আনুষ্ঠানিক** | **Fagan (১৯৭৬, IBM)**; **Moderator, Author, Reader, Recorder, Inspector**; Entry/Exit Criteria; Metric সংগ্রহ; **ত্রুটি খোঁজায় সবচেয়ে কার্যকর** |

> **Review = Static Verification** (Code না চালিয়ে)।

### Quality-র অন্যান্য ধারণা

| ধারণা                   | সংক্ষেপে                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **PDCA (Deming Cycle)** | **P**lan → **D**o → **C**heck → **A**ct                                                                                        |
| **Six Sigma**           | Defect কমানোর পদ্ধতি; **DMAIC** (Define, Measure, Analyze, Improve, Control); লক্ষ্য **৩.৪ Defects per Million Opportunities** |
| **TQM**                 | সংগঠনব্যাপী Quality-র সংস্কৃতি                                                                                                 |
| **Cost of Quality**     | **Prevention + Appraisal + Failure** (Internal ও External Failure)                                                             |

## ১০.৩ CMMI (Capability Maturity Model Integration)

**CMMI:** প্রতিষ্ঠানের **Process-এর পরিপক্কতা (Maturity)** মূল্যায়ন ও উন্নয়নের কাঠামো। উদ্ভাবক **SEI (Software Engineering Institute), Carnegie Mellon University**। মূল **CMM (১৯৯১)** থেকে **CMMI (২০০২)** এসেছে।

### Staged Representation — ৫টি Maturity Level

| Level | নাম                        | বৈশিষ্ট্য                                                                                                   |
| ----- | -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **1** | **Initial**                | **অগোছালো (Ad hoc), অপ্রত্যাশিত**; সাফল্য ব্যক্তির বীরত্বের উপর নির্ভর                                      |
| **2** | **Managed**                | **Project-স্তরে ব্যবস্থাপনা**; Requirement, Planning, Tracking, SQA, SCM; Process পরিকল্পিত ও নীতি অনুযায়ী |
| **3** | **Defined**                | **সংগঠন-ব্যাপী Standard Process**, Tailoring; **সক্রিয় (Proactive)**                                       |
| **4** | **Quantitatively Managed** | **পরিমাণগত লক্ষ্য**, Statistical Process Control, Metric-নির্ভর                                             |
| **5** | **Optimizing**             | **নিরন্তর Process উন্নয়ন**, উদ্ভাবন, Defect Prevention                                                     |

### ⚠️ CMM বনাম CMMI (বিখ্যাত Trap)

| Level | মূল **CMM** (১৯৯১–৯৩) | **CMMI** (Staged)          |
| ----- | --------------------- | -------------------------- |
| 1     | Initial               | Initial                    |
| 2     | **Repeatable**        | **Managed**                |
| 3     | Defined               | Defined                    |
| 4     | **Managed**           | **Quantitatively Managed** |
| 5     | Optimizing            | Optimizing                 |

> **মনে রাখো:** "Repeatable" শুধু মূল CMM-এ; CMMI-এ নেই। CMM-এর Level 4 "Managed" আর CMMI-এর Level 2 "Managed" **ভিন্ন জিনিস**।

### Continuous Representation

প্রতিটি **Process Area** আলাদাভাবে **Capability Level 0–5** পায়: **0 Incomplete, 1 Performed, 2 Managed, 3 Defined, 4 Quantitatively Managed, 5 Optimizing**।

| তুলনা    | Staged                                          | Continuous                                        |
| -------- | ----------------------------------------------- | ------------------------------------------------- |
| ফল       | পুরো প্রতিষ্ঠানের **একটি Maturity Level (1–5)** | প্রতিটি Process Area-র **Capability Level (0–5)** |
| নমনীয়তা | কম, নির্ধারিত ক্রম                              | বেশি, পছন্দমতো Area উন্নয়ন                       |

### মূল CMM-এর Key Process Area (KPA) — কয়েকটি

| Level | উদাহরণ KPA                                                                                                                                                       |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **2** | Requirements Management, Project Planning, Project Tracking & Oversight, **SQA**, **SCM**, Subcontract Management                                                |
| **3** | Organization Process Focus/Definition, Training Program, Integrated Software Management, Software Product Engineering, Intergroup Coordination, **Peer Reviews** |
| **4** | Quantitative Process Management, Software Quality Management                                                                                                     |
| **5** | **Defect Prevention**, Technology Change Management, Process Change Management                                                                                   |

⚠️ **সংস্করণভেদ:** CMMI-DEV v1.3-এ **২২টি Process Area**। CMMI v2.0 (২০১৮)-এ কাঠামো ও পরিভাষা (Practice Area) বদলেছে এবং Maturity Level-এর পরিসর **0–5** দেখানো হয়। প্রশ্নে সংস্করণ উল্লেখ না থাকলে **৫-স্তর Staged মডেল** ধরো।

## ১০.৪ ISO ও IEEE Standard

| Standard                  | বিষয়                                                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **ISO 9001**              | **Quality Management System (QMS)**-এর আবশ্যিক শর্ত (যেকোনো প্রতিষ্ঠান); সর্বশেষ প্রচলিত সংস্করণ ISO 9001:2015 |
| **ISO 9000**              | QMS-এর মৌলিক ধারণা ও পরিভাষা                                                                                   |
| **ISO/IEC/IEEE 90003**    | Software-এর ক্ষেত্রে ISO 9001 প্রয়োগের নির্দেশিকা                                                             |
| **ISO/IEC 12207**         | **Software Life Cycle Processes**                                                                              |
| **ISO/IEC 25010**         | **SQuaRE:** Software Product Quality Model (৯১২৬-এর উত্তরসূরি)                                                 |
| **ISO/IEC 29110**         | **খুব ছোট প্রতিষ্ঠান (VSE, সাধারণত ২৫ জন পর্যন্ত)**-এর Software Life Cycle Profile                             |
| **ISO/IEC 15504 (SPICE)** | **Software Process Assessment**; পরে **ISO/IEC 33000 সিরিজ** দ্বারা প্রতিস্থাপিত                               |
| **ISO/IEC 27001**         | **Information Security Management System (ISMS)**                                                              |
| **ISO/IEC 20000**         | **IT Service Management**                                                                                      |
| **ISO/IEC 14764**         | **Software Maintenance**                                                                                       |
| **ISO/IEC/IEEE 29148**    | **Requirements Engineering** (IEEE 830-এর উত্তরসূরি)                                                           |
| **ISO/IEC/IEEE 29119**    | **Software Testing**                                                                                           |
| **ISO 31000**             | **Risk Management** নির্দেশিকা                                                                                 |
| **IEEE 830**              | SRS (পুরনো; ২৯১৪৮ দ্বারা প্রতিস্থাপিত)                                                                         |
| **IEEE 730**              | SQA Plan                                                                                                       |
| **IEEE 1016**             | Software Design Description                                                                                    |
| **IEEE 1058**             | Software Project Management Plan                                                                               |

> **নিশ্চিত নই (সংস্করণ/সাল):** ISO 9001-এর নতুন সংস্করণ ২০২৬ সালে প্রকাশের কথা শোনা গেছে, তবে প্রকাশিত হয়েছে কি না **নিশ্চিত নই**। পরীক্ষায় সাধারণত Standard-এর **বিষয়** (9001 = QMS, 27001 = ISMS, 12207 = Life Cycle) জিজ্ঞেস করা হয়, সংস্করণ-সাল নয়।
> 🏦 **Banking প্রেক্ষাপট:** ব্যাংক ও Payment System-এ **ISO/IEC 27001 (তথ্য নিরাপত্তা)** ও **ISO/IEC 20000 (IT সেবা)** বিশেষভাবে প্রাসঙ্গিক।

## ১০.৫ Risk Management

**Risk:** ভবিষ্যতে ঘটতে পারে এমন **অনিশ্চিত ঘটনা**, যার **নেতিবাচক প্রভাব** আছে। **Problem (Issue)** ইতিমধ্যে ঘটে যাওয়া ঘটনা।

### Risk-এর শ্রেণি

| ধরন                | উদাহরণ                                                                |
| ------------------ | --------------------------------------------------------------------- |
| **Project Risk**   | Schedule, Budget, Resource, Staff, Customer সংক্রান্ত                 |
| **Technical Risk** | Design, Implementation, Interface, Technology সংক্রান্ত               |
| **Business Risk**  | Market Risk, Strategic Risk, Sales Risk, Management Risk, Budget Risk |

**Pressman-এর শ্রেণি:** **Known** (বিশ্লেষণে ধরা পড়ে), **Predictable** (অভিজ্ঞতা থেকে অনুমেয়), **Unpredictable** (আগে থেকে অনুমান কঠিন)।

### Risk Management-এর ধাপ

```mermaid
flowchart LR
    A[Risk Identification] --> B[Risk Analysis / Assessment]
    B --> C[Risk Planning / Prioritization]
    C --> D[Risk Monitoring]
    D --> A
```

⚠️ **মতভেদ:** **Sommerville:** Identification → Analysis → Planning → Monitoring। **Pressman:** Identification → **Projection (Estimation)** → Assessment → **Refinement**, ফল **RMMM Plan** (Risk Mitigation, Monitoring and Management)।

### Risk Exposure ও কৌশল

```
Risk Exposure (RE) = Probability (P) × Loss / Impact (L)
```

**উদাহরণ:** P = 0.4, L = ৫০,০০০ টাকা → **RE = ২০,০০০ টাকা**। অন্য উদাহরণ: P = 0.3, L = ২,০০,০০০ টাকা → RE = **৬০,০০০ টাকা**।

| কৌশল                 | অর্থ                                               |
| -------------------- | -------------------------------------------------- |
| **Avoidance**        | কার্যক্রম পাল্টে ঝুঁকি এড়ানো                      |
| **Mitigation**       | **ঘটার আগে** সম্ভাবনা বা প্রভাব **কমানো**          |
| **Transfer**         | তৃতীয় পক্ষকে স্থানান্তর (Insurance, Outsourcing)  |
| **Acceptance**       | ঝুঁকি মেনে নেওয়া                                  |
| **Contingency Plan** | ঝুঁকি **ঘটে গেলে** কী করা হবে তার বিকল্প পরিকল্পনা |

> **Trap:** **Mitigation = ঘটার আগে (প্রতিরোধ)**; **Contingency = ঘটার পরে (বিকল্প)**।

**Boehm-এর Top-10 Risk উদাহরণ:** Personnel Shortfalls, অবাস্তব Schedule/Budget, ভুল Function/UI তৈরি, Gold Plating, অবিরাম Requirement পরিবর্তন, External Component-এ ব্যর্থতা ইত্যাদি।

## ১০.৬ Project Management Basics

**Project Management:** সীমিত সময়, খরচ ও Resource-এ Project-এর লক্ষ্য অর্জনের পরিকল্পনা, সংগঠন, পরিচালনা ও নিয়ন্ত্রণ।

**Pressman-এর ৪ P:** **People, Product, Process, Project**।
**Triple Constraint:** **Scope, Time, Cost** (কেন্দ্রে Quality)।

### WBS (Work Breakdown Structure)

Project-এর পুরো কাজকে **Deliverable-ভিত্তিক Hierarchical ভাবে ছোট ছোট Task-এ ভাঙা**। এটি Estimation, Scheduling ও দায়িত্ব বণ্টনের ভিত্তি।

### Gantt Chart

**Henry Gantt**-এর **Bar Chart**: অনুভূমিক অক্ষে **সময়**, উল্লম্ব অক্ষে **Task**। প্রতিটি Task-এর **শুরু, শেষ, সময়কাল, Overlap ও অগ্রগতি** দেখায়।

| সুবিধা                      | অসুবিধা                                            |
| --------------------------- | -------------------------------------------------- |
| সরল, বোঝা সহজ               | **Task-এর নির্ভরতা (Dependency) স্পষ্ট দেখায় না** |
| Schedule ও অগ্রগতি দৃশ্যমান | বড় Project-এ জটিল                                 |
|                             | **Critical Path সরাসরি দেখায় না**                 |

### PERT বনাম CPM

| বিষয়               | **PERT**                                | **CPM**                                   |
| ------------------- | --------------------------------------- | ----------------------------------------- |
| পূর্ণরূপ            | Program Evaluation and Review Technique | Critical Path Method                      |
| সময়ের অনুমান       | **তিনটি অনুমান** (Probabilistic)        | **একটি নির্দিষ্ট অনুমান** (Deterministic) |
| ফোকাস               | **Event-ভিত্তিক**                       | **Activity-ভিত্তিক**                      |
| উপযুক্ত             | অনিশ্চিত, গবেষণা/নতুন Project           | পরিচিত, পুনরাবৃত্তিমূলক Project (নির্মাণ) |
| Time-Cost Trade-off | সাধারণত নেই                             | **আছে (Crashing)**                        |
| উদ্ভব               | US Navy, Polaris (১৯৫৮)                 | DuPont (১৯৫৭)                             |

### PERT-এর তিন-অনুমান সূত্র

```
O = Optimistic, M = Most likely, P = Pessimistic

Expected Time (te)  = (O + 4M + P) / 6
Standard Deviation  = (P − O) / 6
Variance (σ²)       = ((P − O) / 6)²
```

**উদাহরণ:** O = 2, M = 5, P = 14 → te = (2 + 20 + 14)/6 = **6.0**; σ = (14 − 2)/6 = **2**; Variance = **4**।

### সময়সীমার সম্ভাবনা (Z-Score)

Critical Path-এর মোট Expected Time (TE) = **14**, Critical Path-এর Variance-এর যোগফল = **4** (σ = 2)। ১৬ দিনে শেষ হওয়ার সম্ভাবনা:

```
Z = (T − TE) / σ = (16 − 14) / 2 = 1.0   →   P ≈ 0.8413 = প্রায় 84.13%
```

### CPM — Critical Path, Float ও Slack

- **Critical Path:** Network-এর **দীর্ঘতম** পথ; **Project-এর ন্যূনতম সময়** এটিই ঠিক করে
- **Forward Pass:** ES (Earliest Start), **EF = ES + Duration**
- **Backward Pass:** LF (Latest Finish), **LS = LF − Duration**
- **Slack/Float = LS − ES = LF − EF**
- **Critical Activity-র Slack = 0**

**ধাপে ধাপে উদাহরণ:**

| Activity | Duration | পূর্ববর্তী |
| -------- | -------- | ---------- |
| A        | 3        | —          |
| B        | 4        | A          |
| C        | 2        | A          |
| D        | 5        | B          |
| E        | 3        | C          |
| F        | 2        | D, E       |

```mermaid
flowchart LR
    S((Start)) --> A[A:3]
    A --> B[B:4]
    A --> C[C:2]
    B --> D[D:5]
    C --> E[E:3]
    D --> F[F:2]
    E --> F
    F --> Z((End))
```

| Activity | ES  | EF  | LS  | LF  | Slack |
| -------- | --- | --- | --- | --- | ----- |
| A        | 0   | 3   | 0   | 3   | **0** |
| B        | 3   | 7   | 3   | 7   | **0** |
| C        | 3   | 5   | 7   | 9   | 4     |
| D        | 7   | 12  | 7   | 12  | **0** |
| E        | 5   | 8   | 9   | 12  | 4     |
| F        | 12  | 14  | 12  | 14  | **0** |

**পথ:** A–B–D–F = 3+4+5+2 = **14**; A–C–E–F = 3+2+3+2 = 10।
**Critical Path = A–B–D–F, Project Duration = 14 একক**; C ও E-র Slack = 4।

### Earned Value Management (EVM)

| সংক্ষেপ                | অর্থ                                |
| ---------------------- | ----------------------------------- |
| **BAC**                | Budget At Completion (মোট বাজেট)    |
| **PV (Planned Value)** | এ পর্যন্ত **পরিকল্পিত** কাজের মূল্য |
| **EV (Earned Value)**  | এ পর্যন্ত **সম্পন্ন** কাজের মূল্য   |
| **AC (Actual Cost)**   | এ পর্যন্ত **প্রকৃত খরচ**            |

| সূত্র               | অর্থ                        |
| ------------------- | --------------------------- |
| **SV = EV − PV**    | ঋণাত্মক = Schedule-এর পিছনে |
| **CV = EV − AC**    | ঋণাত্মক = Budget ছাড়িয়েছে |
| **SPI = EV / PV**   | < 1 = Schedule-এর পিছনে     |
| **CPI = EV / AC**   | < 1 = Budget ছাড়িয়েছে     |
| **EAC = BAC / CPI** | শেষে মোট খরচের অনুমান       |

**উদাহরণ:** BAC = ১,০০,০০০; PV = ৪০,০০০; EV = ৩০,০০০; AC = ৩৫,০০০।
SV = −১০,০০০, CV = −৫,০০০, SPI = 0.75, CPI ≈ 0.857, EAC ≈ ১,১৬,৬৬৭ → **Schedule-এর পিছনে এবং Budget ছাড়িয়ে**।

### অন্যান্য গুরুত্বপূর্ণ ধারণা

| ধারণা                        | সংক্ষেপে                                                                                                   |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Brooks' Law**              | **"দেরি হওয়া Software Project-এ লোক বাড়ালে আরও দেরি হয়"** (Fred Brooks, _The Mythical Man-Month_, ১৯৭৫) |
| **Rayleigh-Norden Curve**    | সময়ের সাথে Staff-এর পরিবর্তনের নমুনা (Putnam Model-এর ভিত্তি)                                             |
| **Chief Programmer Team**    | একজন প্রধান Programmer-এর নেতৃত্বে দল                                                                      |
| **Egoless Programming**      | Code দলের সম্পদ, সমালোচনা ব্যক্তি-নিরপেক্ষ (Weinberg)                                                      |
| **Crashing / Fast Tracking** | Schedule কমানোর কৌশল (বাড়তি Resource / কাজ সমান্তরালে)                                                    |

## ⚠️ ১০.৭ Common Confusions ও Exam Traps (Subtopic 10)

- ❌ "CMMI Level 2 = Repeatable" → ✅ **Repeatable মূল CMM-এ**; CMMI Level 2 = **Managed**।
- ❌ "CMMI Level 3 = Managed" → ✅ Level 3 = **Defined**।
- ❌ "Level 4 = Managed (CMMI)" → ✅ CMMI Level 4 = **Quantitatively Managed**।
- ❌ "Level 5 = Defined" → ✅ Level 5 = **Optimizing**।
- ❌ "ISO 9126-এর ৬টি Characteristic-এ Security আছে" → ✅ ৯১২৬-এ Security **উপ-বৈশিষ্ট্য**; ২৫০১০-এ **আলাদা Characteristic**।
- ❌ "ISO 9001 শুধু Software-এর জন্য" → ✅ **যেকোনো প্রতিষ্ঠানের** QMS; Software-এর জন্য 90003 নির্দেশিকা।
- ❌ "ISO 27001 = QMS" → ✅ **ISMS**।
- ❌ "QA = Testing" → ✅ **QA Process-কেন্দ্রিক (প্রতিরোধমূলক)**; Testing **QC**-এর অংশ।
- ❌ "Walkthrough সবচেয়ে আনুষ্ঠানিক" → ✅ **Inspection সবচেয়ে আনুষ্ঠানিক**।
- ❌ "Mitigation = ঝুঁকি ঘটার পরের পরিকল্পনা" → ✅ সেটা **Contingency**।
- ❌ "Risk Exposure = P + L" → ✅ **RE = P × L**।
- ❌ "PERT-এর te = (O + M + P)/3" → ✅ **(O + 4M + P)/6**।
- ❌ "Critical Path = সবচেয়ে ছোট পথ" → ✅ **দীর্ঘতম পথ**।
- ❌ "Critical Activity-র Slack > 0" → ✅ **Slack = 0**।
- ❌ "CPM-এ তিনটি সময়ের অনুমান" → ✅ তিনটি **PERT**-এ; CPM-এ **একটি**।
- ❌ "Gantt Chart Dependency ও Critical Path পরিষ্কার দেখায়" → ✅ **দেখায় না** (PERT/CPM দেখায়)।
- ❌ "লোক বাড়ালে দেরি হওয়া Project দ্রুত শেষ হয়" → ✅ **Brooks' Law: আরও দেরি হয়**।

---

# ১১. Quick Revision ও Memory Tricks

## ১১.১ এক লাইনের পার্থক্য

| তুলনা                            | এক লাইনে                                                                                          |
| -------------------------------- | ------------------------------------------------------------------------------------------------- |
| LOC বনাম FP                      | LOC **Language-নির্ভর, কোড-ভিত্তিক**; FP **Language-নিরপেক্ষ, কার্যকারিতা-ভিত্তিক**               |
| Basic বনাম Intermediate COCOMO   | Basic = **শুধু KLOC**; Intermediate = KLOC × **১৫ Cost Driver (EAF)**                             |
| Organic বনাম Embedded            | Organic = **ছোট, নমনীয়, সবচেয়ে কম Effort**; Embedded = **কঠোর Constraint, সবচেয়ে বেশি Effort** |
| Cyclomatic Complexity            | **Decision + 1 = E − N + 2P = Region**                                                            |
| Centralized বনাম Distributed VCS | Centralized = **একটি Server** (SVN); Distributed = **সবার কাছে পূর্ণ কপি** (Git)                  |
| fetch বনাম pull                  | fetch = **শুধু নামায়**; pull = **নামায় + Merge**                                                |
| merge বনাম rebase                | merge = **ইতিহাস অক্ষত**; rebase = **ইতিহাস সরল কিন্তু বদলে যায়**                                |
| reset বনাম revert                | reset = **পিছিয়ে যায়**; revert = **নতুন Commit দিয়ে বাতিল**                                    |
| Git বনাম GitHub                  | Git = **টুল**; GitHub = **হোস্টিং প্ল্যাটফর্ম**                                                   |
| Corrective বনাম Adaptive         | Corrective = **Bug ঠিক**; Adaptive = **নতুন পরিবেশে মানানো**                                      |
| Perfective বনাম Preventive       | Perfective = **নতুন Feature/উন্নয়ন**; Preventive = **ভবিষ্যৎ Maintainability**                   |
| Reverse বনাম Re-engineering      | Reverse = **Design পুনরুদ্ধার**; Re-engineering = **পুনর্গঠন**                                    |
| QA বনাম QC                       | QA = **Process, প্রতিরোধ**; QC = **Product, শনাক্তকরণ (Testing)**                                 |
| Walkthrough বনাম Inspection      | Walkthrough = **অনানুষ্ঠানিক, Author-led**; Inspection = **আনুষ্ঠানিক, Moderator-led (Fagan)**    |
| CMM L2 বনাম CMMI L2              | CMM = **Repeatable**; CMMI = **Managed**                                                          |
| Mitigation বনাম Contingency      | Mitigation = **আগে**; Contingency = **পরে**                                                       |
| PERT বনাম CPM                    | PERT = **৩ অনুমান, Probabilistic**; CPM = **১ অনুমান, Deterministic**                             |
| Gantt বনাম PERT/CPM              | Gantt = **সময়সূচি দৃশ্যমান**; PERT/CPM = **নির্ভরতা ও Critical Path**                            |

## ১১.২ Mnemonic ও স্মরণ কৌশল

| বিষয়                  | Trick                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------ |
| FP-এর ৫ Component      | **E-I-O-Q-L-E** → **EI, EO, EQ, ILF, EIF**                                                                   |
| FP Average Weight      | **৪, ৫, ৪, ১০, ৭** (EI, EO, EQ, ILF, EIF)                                                                    |
| VAF                    | **0.65 + 0.01 × TDI**; পরিসর **0.65–1.35**; **১৪টি GSC**                                                     |
| Basic COCOMO a, b      | Organic **2.4, 1.05**; Semi **3.0, 1.12**; Embedded **3.6, 1.20** (a ও b উভয়ই ক্রমে বাড়ে)                  |
| COCOMO d               | **0.38, 0.35, 0.32** (কমে); c সবসময় **2.5**                                                                 |
| Intermediate a         | Organic **3.2**, Semi **3.0**, Embedded **2.8** (Basic-এর বিপরীতে কমে)                                       |
| COCOMO ৪ Driver শ্রেণি | **P-C-P-P** = **P**roduct, **C**omputer, **P**ersonnel, **P**roject                                          |
| McCabe                 | **E − N + 2P**                                                                                               |
| Halstead Volume        | **V = N log₂ n**                                                                                             |
| Availability           | **MTTF / (MTTF + MTTR)**                                                                                     |
| SCM ৫ কাজ              | **I-V-C-A-S** = **I**dentification, **V**ersion control, **C**hange control, **A**udit, **S**tatus reporting |
| Git প্রবাহ             | **add → commit → push** (Working → Staging → Local → Remote)                                                 |
| Maintenance ৪ ধরন      | **C-A-P-P** = **C**orrective, **A**daptive, **P**erfective, **P**reventive                                   |
| McCall ১১ Factor       | Operation **CREIU** + Revision **MFT** + Transition **PRI**                                                  |
| ISO 9126 ছয়           | **FRUEMP** = Functionality, Reliability, Usability, Efficiency, Maintainability, Portability                 |
| FURPS                  | **F**unctionality, **U**sability, **R**eliability, **P**erformance, **S**upportability                       |
| CMMI Level             | **I-M-D-Q-O** = **I**nitial, **M**anaged, **D**efined, **Q**uantitatively managed, **O**ptimizing            |
| ISO বিষয়              | **9001 = QMS**, **27001 = ISMS**, **12207 = Life Cycle**, **29110 = ছোট প্রতিষ্ঠান**, **20000 = IT Service** |
| Risk Exposure          | **RE = P × L**                                                                                               |
| PERT                   | **(O + 4M + P) / 6**                                                                                         |
| CPM Pass               | Forward: **EF = ES + D**; Backward: **LS = LF − D**; **Slack = LS − ES**                                     |
| EVM                    | **SPI = EV/PV**, **CPI = EV/AC** (১-এর নিচে = খারাপ)                                                         |

## ১১.৩ শেষ মুহূর্তের Checklist

- ✅ FP: **Language-নিরপেক্ষ**; **VAF = 0.65 + 0.01 × TDI**; FP = UFP × VAF
- ✅ Basic COCOMO Organic: **a = 2.4, b = 1.05**; Intermediate Organic: **a = 3.2**
- ✅ ৩২ KLOC Organic ⇒ **E ≈ 91.3 PM**, D ≈ 13.9 মাস
- ✅ **V(G) = E − N + 2P = Decision + 1**; **V(G) ≤ 10** ভালো
- ✅ **Git: Linus Torvalds, ২০০৫; Distributed**; pull = **fetch + merge**
- ✅ Baseline = **আনুষ্ঠানিকভাবে অনুমোদিত, শুধু Formal Change Control-এ বদলায়**
- ✅ Adaptive = **পরিবেশ**, Perfective = **Feature**, Corrective = **Bug**, Preventive = **ভবিষ্যৎ**
- ✅ Reverse Engineering = **Design পুনরুদ্ধার**
- ✅ QA = **Process**, QC = **Product**; Inspection = **সবচেয়ে আনুষ্ঠানিক**
- ✅ CMMI: Level 2 **Managed**, 3 **Defined**, 4 **Quantitatively Managed**, 5 **Optimizing**
- ✅ ISO 27001 = **ISMS**; ISO 9001 = **QMS**; ISO 12207 = **Life Cycle**
- ✅ RE = **P × L**; Mitigation = **আগে**, Contingency = **পরে**
- ✅ Critical Path = **দীর্ঘতম**; Slack = **০**; te = **(O+4M+P)/6**
- ✅ SPI/CPI **< 1** = **পিছনে/বাজেট ছাড়ানো**
- ✅ Brooks' Law: **দেরি হওয়া Project-এ লোক বাড়ালে আরও দেরি**

---

# ১২. Important MCQs (২০টি)

> **Difficulty:** Easy ৬ | Medium ৮ | Tricky ৬
> **উত্তর বণ্টন:** ক = ৫, খ = ৫, গ = ৫, ঘ = ৫

---

### Q1. নিচের কোনটি Function Point-এর পাঁচটি Information Domain Value-র অন্তর্ভুক্ত **নয়**? _(Easy)_

- ক) External Inputs
- খ) External Outputs
- গ) Internal Logical Files
- ঘ) Lines of Code

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** পাঁচটি Component হলো EI, EO, EQ, ILF ও EIF। Lines of Code একটি আলাদা (LOC-ভিত্তিক) Size Metric।
**ভুল Option:** ক, খ, গ — তিনটিই FP-র অংশ (যথাক্রমে EI, EO, ILF)।

---

### Q2. Basic COCOMO অনুযায়ী ৩২ KLOC-এর একটি **Organic** Project-এর Effort প্রায় কত Person-Month? _(Medium)_

- ক) প্রায় 76.8
- খ) প্রায় 91.3
- গ) প্রায় 145.5
- ঘ) প্রায় 38.1

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** E = 2.4 × 32^1.05 = 2.4 × 38.05 ≈ **91.3 PM**।
**ভুল Option:** ক — b = 1 ধরলে (2.4 × 32) এই মান আসে, ভুল; গ — Semi-detached Constant (3.0, 1.12) ব্যবহারের ফল; ঘ — `a` গুণ করতে ভুলে গেলে (শুধু 32^1.05) এই মান আসে।

---

### Q3. Intermediate COCOMO-তে **Organic** Mode-এর জন্য `a`-এর মান কত? _(Tricky)_

- ক) 2.4
- খ) 3.0
- গ) 3.2
- ঘ) 3.6

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Intermediate COCOMO-র `a`: Organic 3.2, Semi-detached 3.0, Embedded 2.8।
**ভুল Option:** ক — এটি Basic COCOMO-র Organic `a`; খ — এটি Semi-detached-এর `a`; ঘ — এটি Basic COCOMO-র Embedded `a`।

---

### Q4. একটি Control Flow Graph-এ Edge = ১১ এবং Node = ৯ (একটি Connected Component)। Cyclomatic Complexity কত? _(Medium)_

- ক) 2
- খ) 3
- গ) 4
- ঘ) 5

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** V(G) = E − N + 2P = 11 − 9 + 2 = **4**।
**ভুল Option:** ক — E − N ধরলে 2 আসে (+2P ভুলে বাদ); খ — E − N + 1 ধরলে 3; ঘ — E − N + 3 ধরলে 5।

---

### Q5. কোনো Project-এর UFP = 300 এবং TDI = 50। Function Point কত? _(Tricky)_

- ক) 345
- খ) 300
- গ) 450
- ঘ) 195

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** VAF = 0.65 + 0.01 × 50 = 1.15। FP = 300 × 1.15 = **345**।
**ভুল Option:** খ — VAF = 1 ধরা হয়েছে; গ — ভুল সূত্র (1 + 0.01 × 50 = 1.5) ব্যবহারের ফল; ঘ — শুধু 0.65 দিয়ে গুণ (300 × 0.65)।

---

### Q6. Function Point-এর একটি সুবিধা কোনটি? _(Easy)_

- ক) Code লেখা শেষ হওয়ার পরেই কেবল নির্ভুল মান পাওয়া যায়
- খ) Programming Language-এর উপর নির্ভর করে না এবং Requirement ধাপেই অনুমান করা যায়
- গ) এতে কোনো Subjective উপাদান নেই
- ঘ) Source Code-এর ভৌত আকার সরাসরি মাপে

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** FP Language-নিরপেক্ষ এবং Requirement/Design থেকেই হিসাব করা যায়।
**ভুল Option:** ক — এটি LOC-এর সীমাবদ্ধতা; গ — GSC রেটিং Subjective; ঘ — FP কার্যকারিতা মাপে, ভৌত আকার নয়।

---

### Q7. Git-এর সৃষ্টিকর্তা কে? _(Easy)_

- ক) Linus Torvalds
- খ) Dennis Ritchie
- গ) James Gosling
- ঘ) Guido van Rossum

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Linus Torvalds ২০০৫ সালে Linux Kernel Development-এর জন্য Git তৈরি করেন।
**ভুল Option:** খ — C ভাষা ও Unix-এর সহ-নির্মাতা; গ — Java-র নির্মাতা; ঘ — Python-এর নির্মাতা।

---

### Q8. `git fetch` ও `git pull`-এর পার্থক্য সম্পর্কে সঠিক বক্তব্য কোনটি? _(Tricky)_

- ক) `git pull` শুধু Remote থেকে ডাউনলোড করে, Local Branch বদলায় না
- খ) `git fetch` স্বয়ংক্রিয়ভাবে Merge করে
- গ) দুটি Command সম্পূর্ণ একই
- ঘ) `git pull` সাধারণত `git fetch` + `git merge`, আর `git fetch` শুধু Remote-এর পরিবর্তন নামায়, Working Branch বদলায় না

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** `fetch` কেবল তথ্য নামায়; `pull` নামানোর পর Merge (বা Rebase, কনফিগারেশন অনুযায়ী) করে Branch হালনাগাদ করে।
**ভুল Option:** ক — বর্ণনাটি `fetch`-এর, উল্টো বলা হয়েছে; খ — Merge করে `pull`, `fetch` নয়; গ — দুটি আলাদা।

---

### Q9. SCM-এ "Baseline" কাকে বলে? _(Medium)_

- ক) যেকোনো Source Code-এর কপি
- খ) আনুষ্ঠানিকভাবে Review ও অনুমোদিত Work Product, যা শুধু Formal Change Control-এর মাধ্যমে পরিবর্তনযোগ্য
- গ) Developer-এর Local Version
- ঘ) সর্বশেষ Commit

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Baseline হলো অনুমোদিত স্থির বিন্দু, যা পরবর্তী উন্নয়নের ভিত্তি এবং শুধু নিয়ন্ত্রিত প্রক্রিয়ায় বদলায়।
**ভুল Option:** ক, গ, ঘ — এগুলো অনুমোদিত ও নিয়ন্ত্রিত নয়, তাই Baseline নয়।

---

### Q10. নতুন Operating System Version-এ চালানোর জন্য Software-এ পরিবর্তন আনা কোন ধরনের Maintenance? _(Easy)_

- ক) Corrective
- খ) Perfective
- গ) Preventive
- ঘ) Adaptive

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** পরিবেশ (OS, Hardware, আইন) বদলালে Software-কে মানিয়ে নেওয়াই Adaptive Maintenance।
**ভুল Option:** ক — Bug সংশোধন; খ — নতুন Feature বা Performance উন্নয়ন; গ — ভবিষ্যৎ সমস্যা প্রতিরোধ।

---

### Q11. কার্যকারিতা না বদলে ভবিষ্যতের Maintenance সহজ করতে Code Refactor করা কোন ধরনের Maintenance? _(Medium)_

- ক) Preventive
- খ) Corrective
- গ) Adaptive
- ঘ) Perfective

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Maintainability বাড়িয়ে ভবিষ্যৎ সমস্যা প্রতিরোধ করা Preventive Maintenance (ISO 14764 ও Pressman-এর ধারণা)। ⚠️ কিছু বই Refactoring-কে Perfective-এর অংশ ধরে, তবে "ভবিষ্যৎ Maintenance সহজ" থাকলে Preventive।
**ভুল Option:** খ — ত্রুটি সংশোধন; গ — পরিবেশ পরিবর্তনে মানানো; ঘ — নতুন Feature/উন্নয়ন।

---

### Q12. বিদ্যমান Code বিশ্লেষণ করে তার Design বা Specification পুনরুদ্ধারের প্রক্রিয়াকে কী বলে? _(Medium)_

- ক) Forward Engineering
- খ) Re-engineering
- গ) Reverse Engineering
- ঘ) Refactoring

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Reverse Engineering Code থেকে উচ্চ স্তরের Design/Specification উদ্ধার করে।
**ভুল Option:** ক — Design থেকে নতুন Code তৈরি; খ — Reverse + Forward মিলিয়ে পুনর্গঠন; ঘ — কার্যকারিতা না বদলে ভেতরের গঠন উন্নত করা।

---

### Q13. CMMI (Staged Representation)-এ Level 3-এর নাম কী? _(Easy)_

- ক) Managed
- খ) Quantitatively Managed
- গ) Defined
- ঘ) Optimizing

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Level 3 = Defined (সংগঠন-ব্যাপী Standard Process)।
**ভুল Option:** ক — Level 2; খ — Level 4; ঘ — Level 5।

---

### Q14. নিচের কোনটি CMMI (Staged)-এর পাঁচ Maturity Level-এর নাম **নয়**? _(Tricky)_

- ক) Initial
- খ) Repeatable
- গ) Defined
- ঘ) Optimizing

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** "Repeatable" মূল CMM-এর Level 2-এর নাম ছিল। CMMI-এ সেটি Managed।
**ভুল Option:** ক, গ, ঘ — তিনটিই CMMI-র স্তর (Level 1, 3 ও 5)।

---

### Q15. ISO/IEC 9126-এর ছয়টি মূল Characteristic-এর অন্তর্ভুক্ত **নয়** কোনটি? _(Medium)_

- ক) Reliability
- খ) Usability
- গ) Portability
- ঘ) Security

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** ৯১২৬-এর ছয়টি: Functionality, Reliability, Usability, Efficiency, Maintainability, Portability। Security এখানে Functionality-র উপ-বৈশিষ্ট্য, আলাদা মূল Characteristic নয় (ISO/IEC 25010-এ আলাদা)।
**ভুল Option:** ক, খ, গ — তিনটিই ৯১২৬-এর মূল Characteristic।

---

### Q16. Information Security Management System (ISMS)-এর জন্য কোন ISO Standard? _(Easy)_

- ক) ISO/IEC 27001
- খ) ISO/IEC 12207
- গ) ISO 9001
- ঘ) ISO/IEC 29110

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** ISO/IEC 27001 তথ্য নিরাপত্তা ব্যবস্থাপনা পদ্ধতির (ISMS) Standard।
**ভুল Option:** খ — Software Life Cycle Processes; গ — Quality Management System; ঘ — খুব ছোট প্রতিষ্ঠানের Software Life Cycle Profile।

---

### Q17. কোনো ঝুঁকির সম্ভাবনা 0.3 এবং সম্ভাব্য ক্ষতি ২,০০,০০০ টাকা হলে Risk Exposure কত? _(Medium)_

- ক) ৬,০০০ টাকা
- খ) ৬০,০০০ টাকা
- গ) ২,০০,০০০ টাকা
- ঘ) ৬,০০,০০০ টাকা

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** RE = P × L = 0.3 × 2,00,000 = **৬০,০০০ টাকা**।
**ভুল Option:** ক — দশমিক স্থানে ভুল; গ — শুধু ক্ষতির পরিমাণ; ঘ — Probability-কে ৩ ধরলে এই মান আসে।

---

### Q18. PERT-এ O = 4, M = 7, P = 16 হলে Expected Time কত? _(Medium)_

- ক) ৮ দিন
- খ) ৯ দিন
- গ) ৭ দিন
- ঘ) ১০ দিন

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** te = (O + 4M + P)/6 = (4 + 28 + 16)/6 = 48/6 = **৮**।
**ভুল Option:** খ — সাধারণ গড় (4+7+16)/3 = 9 ধরলে; গ — শুধু Most likely (M); ঘ — ভিত্তিহীন মান।

---

### Q19. একটি Project Network-এ Activity: A(3), B(4, A-র পর), C(2, A-র পর), D(5, B-র পর), E(3, C-র পর), F(2, D ও E-র পর)। Critical Path ও মোট সময় কোনটি? _(Tricky)_

- ক) A–C–E–F, ১০ দিন
- খ) A–B–D–F, ১২ দিন
- গ) A–B–D–F, ১৪ দিন
- ঘ) A–C–E–F, ১৪ দিন

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** A–B–D–F = 3+4+5+2 = **১৪**; A–C–E–F = 3+2+3+2 = ১০। Critical Path দীর্ঘতম পথ, তাই A–B–D–F (১৪)।
**ভুল Option:** ক — এটি সংক্ষিপ্ত পথ (১০), Critical নয়; খ — পথ ঠিক কিন্তু যোগফল ভুল; ঘ — পথ ও সময়ের সংমিশ্রণ ভুল।

---

### Q20. একটি Project-এ PV = ৪০,০০০, EV = ৩০,০০০, AC = ৩৫,০০০ হলে Project-এর অবস্থা কী? _(Tricky)_

- ক) Schedule-এর আগে এবং Budget-এর মধ্যে
- খ) Schedule-এর আগে কিন্তু Budget ছাড়িয়ে
- গ) Schedule-এর পিছনে কিন্তু Budget-এর মধ্যে
- ঘ) Schedule-এর পিছনে এবং Budget ছাড়িয়ে

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** SPI = EV/PV = 0.75 (< 1, পিছনে) এবং CPI = EV/AC ≈ 0.857 (< 1, বাজেট ছাড়িয়েছে)।
**ভুল Option:** ক, খ, গ — SPI ও CPI দুটিই ১-এর কম, তাই দুই দিকেই খারাপ অবস্থা।

---

## 🧾 Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | ঘ     | 6   | খ     | 11  | ক     | 16  | ক     |
| 2   | খ     | 7   | ক     | 12  | গ     | 17  | খ     |
| 3   | গ     | 8   | ঘ     | 13  | গ     | 18  | ক     |
| 4   | গ     | 9   | খ     | 14  | খ     | 19  | গ     |
| 5   | ক     | 10  | ঘ     | 15  | ঘ     | 20  | ঘ     |

**Distribution:** ক = ৫ (Q5, 7, 11, 16, 18) | খ = ৫ (Q2, 6, 9, 14, 17) | গ = ৫ (Q3, 4, 12, 13, 19) | ঘ = ৫ (Q1, 8, 10, 15, 20)

---

_Software Engineering চ্যাপ্টার-এর Part 3 সমাপ্ত। তিনটি Part মিলিয়ে ১০টি Subtopic এবং মোট ৬০টি MCQ কভার করা হয়েছে।_
