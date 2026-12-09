# ch09-SE - Part 1

# 🛠️ Software Engineering — Part 1

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Notes**
**এই Part-এ আছে:** Software ও Process → SDLC Models → Agile/DevOps → Requirement Engineering

> ⚠️ **চিহ্নের অর্থ:** যেখানে বই বা Standard-এর সংস্করণভেদে মতভেদ আছে, সেখানে ⚠️ দিয়ে দুই পক্ষই দেখানো হয়েছে।
> 🎯 **Negative marking (০.২৫)** আছে, তাই Trap ও Difference অংশ মনোযোগ দিয়ে পড়ো।

---

## 📑 সূচিপত্র

1. [Software, Software Crisis, Characteristics, Software Process](#১-software-software-crisis-characteristics-software-process)
2. [SDLC Phases ও Models](#২-sdlc-phases-ও-models)
3. [Agile, Scrum, XP, Kanban, Lean, DevOps, CI/CD](#৩-agile-scrum-xp-kanban-lean-devops-cicd)
4. [Requirement Engineering](#৪-requirement-engineering)
5. [Quick Revision ও Memory Tricks](#৫-quick-revision-ও-memory-tricks)
6. [Important MCQs (20টি)](#৬-important-mcqs-২০টি)

---

# ১. Software, Software Crisis, Characteristics, Software Process

## ১.১ Software কী?

**Definition (IEEE-র ধারণা):** _Software is computer programs, procedures, and possibly associated documentation and data pertaining to the operation of a computer system._

বাংলায়: Software মানে শুধু **Program (code)** নয়। এটি হলো **Program + Data + Documentation**-এর সমষ্টি।

```
Software = Instructions (Program) + Data Structures + Documentation
```

### Software বনাম Program

| বিষয়         | Program                 | Software                                       |
| ------------- | ----------------------- | ---------------------------------------------- |
| পরিধি         | ছোট, Instruction-এর সেট | Program + Data + Documentation + Configuration |
| Developer     | সাধারণত একজন            | সাধারণত Team                                   |
| Documentation | প্রায় থাকে না          | অপরিহার্য (SRS, Design Doc, User Manual)       |
| ব্যবহারকারী   | নিজে বা অল্প কয়েকজন    | অনেক ব্যবহারকারী                               |
| Lifecycle     | সীমিত                   | পূর্ণ SDLC ও Maintenance                       |

## ১.২ Software-এর ধরন

### (ক) ব্যবহার অনুযায়ী (Pressman-এর শ্রেণিবিন্যাস)

| ধরন                                  | উদাহরণ                                                            |
| ------------------------------------ | ----------------------------------------------------------------- |
| **System software**                  | Operating System, Compiler, Device Driver                         |
| **Application software**             | Word Processor, ATM Transaction Software                          |
| **Engineering/Scientific software**  | CAD, Simulation Software                                          |
| **Embedded software**                | ওয়াশিং মেশিন, Microwave-এর Firmware                              |
| **Product-line software**            | নির্দিষ্ট ক্ষেত্রে বারবার ব্যবহারযোগ্য Component-ভিত্তিক Software |
| **Web/Mobile applications**          | E-commerce Site, Mobile Banking App                               |
| **Artificial Intelligence software** | Expert System, Neural Network ভিত্তিক Software                    |

### (খ) Generic বনাম Custom

| বিষয়                     | Generic (Shrink-wrapped) Product                  | Custom (Bespoke) Product                 |
| ------------------------- | ------------------------------------------------- | ---------------------------------------- |
| তৈরি হয়                  | বাজারের জন্য, অনেক ক্রেতার কাছে বিক্রির উদ্দেশ্যে | নির্দিষ্ট একটি Customer-এর চাহিদায়      |
| Requirement-এর নিয়ন্ত্রণ | **Developer**                                     | **Customer**                             |
| উদাহরণ                    | MS Office, Photoshop                              | একটি ব্যাংকের Core Banking Customization |

## ১.৩ Software Engineering

**Definition (IEEE):** _The application of a systematic, disciplined, quantifiable approach to the development, operation, and maintenance of software._

**Fritz Bauer-এর সংজ্ঞা:** _Establishment and use of sound engineering principles to obtain economically software that is reliable and works efficiently on real machines._

### Software Engineering — Layered Technology (Pressman)

```
        ┌──────────────┐
        │    Tools     │  ← CASE tool, IDE (স্বয়ংক্রিয় সহায়তা)
        ├──────────────┤
        │   Methods    │  ← "How to" — Analysis, Design, Coding, Testing
        ├──────────────┤
        │   Process    │  ← Framework; সব স্তরকে জোড়া দেয়
        ├──────────────┤
        │ Quality Focus│  ← Bedrock (সবচেয়ে নিচের স্তর)
        └──────────────┘
```

⚠️ **মতভেদ/ভাষাগত সূক্ষ্মতা:** Pressman বলেন, Quality Focus হলো **bedrock** (ভিত্তির ভিত্তি), আর Process Layer হলো Software Engineering-এর **foundation** ও সব স্তরের **glue**। প্রশ্নে "bedrock/সবচেয়ে নিচের স্তর" থাকলে **Quality Focus**; "foundation/glue" থাকলে **Process**।

## ১.৪ Software Crisis

**Definition:** ১৯৬০-এর দশকের শেষ ও ১৯৭০-এর শুরুতে Hardware দ্রুত শক্তিশালী হলেও Software তৈরির পদ্ধতি সেই গতিতে এগোতে পারেনি। ফলে বড় Software Project ব্যর্থ বা সমস্যাজর্জরিত হতে থাকে। এই অবস্থাকেই **Software Crisis** বলে।

**মূল ঘটনা:** **১৯৬৮ সালে NATO-র Software Engineering Conference** (Garmisch, জার্মানি)-এ "Software Engineering" শব্দটি আনুষ্ঠানিকভাবে পরিচিতি পায় এবং Software Crisis-এর সমাধান খুঁজতে এই শাখা গড়ে ওঠে।

### Crisis-এর লক্ষণ (Symptoms)

- Project **Budget ছাড়িয়ে** যেত
- Project **Schedule-এর চেয়ে দেরিতে** শেষ হতো
- Software-এর **Quality খারাপ** ছিল
- **Customer-এর চাহিদা পূরণ** হতো না
- **Maintain করা কঠিন** ছিল
- অনেক Project **কখনো Deliver-ই হতো না**

### কারণ ও সমাধান

| কারণ                             | সমাধান                                          |
| -------------------------------- | ----------------------------------------------- |
| Software-এর আকার ও জটিলতা বৃদ্ধি | **Software Engineering** নীতি অনুসরণ            |
| Requirement বারবার বদলানো        | SDLC ও Process Model ব্যবহার                    |
| অদক্ষ Project Management         | Project Management, Estimation, Risk Management |
| Systematic পদ্ধতির অভাব          | Structured/Object-Oriented Method               |
| Tool ও Reuse-এর অভাব             | CASE Tool, Component Reuse                      |

## ১.৫ Software Characteristics

| #   | বৈশিষ্ট্য                                                                       | ব্যাখ্যা                                                                                                          |
| --- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| 1   | **Software is developed/engineered, not manufactured (in the classical sense)** | Hardware-এর মতো কারখানায় Mass-production হয় না। খরচ মূলত **Design ও Development**-এ। Copy করা প্রায় বিনামূল্যে |
| 2   | **Software doesn't "wear out" but it deteriorates**                             | ক্ষয়, ঘর্ষণ, তাপ বা বার্ধক্য নেই। কিন্তু **পরিবর্তন (change)** বারবার করতে গিয়ে নতুন Defect ঢুকে Quality কমে    |
| 3   | **Most software is custom-built**                                               | Hardware-এর মতো Standard Component থেকে Assemble করা এখনো সীমিত (Component-based Development এই ঘাটতি কমাচ্ছে)    |
| 4   | **Intangible (অদৃশ্য/Logical)**                                                 | Software স্পর্শযোগ্য নয়, এটি Logical System                                                                      |
| 5   | **Complex ও Flexible**                                                          | সহজে পরিবর্তন করা যায়, তবে জটিলতাও বেশি                                                                          |

## ১.৬ Hardware ও Software-এর Failure Curve

**Hardware = Bathtub Curve** (তিনটি পর্যায়):

```
Failure
rate
 |\                              /
 | \                            /
 |  \__________________________/
 | Infant mortality | Useful life | Wear-out
 +--------------------------------------- Time
   (Design/Mfg defect)  (ধ্রুব হার)   (ক্ষয়, ঘর্ষণ, তাপ)
```

**Software = Idealized Curve বনাম Actual Curve:**

```
Idealized curve:          Actual curve:
rate                      rate
 |\                        |\      /\          /\
 | \                       | \    /  \        /  \___ ← Minimum rate
 |  \______ (flat)         |  \__/    \______/        ধীরে ধীরে উঁচু হচ্ছে
 +--------------- time     +-------------------- time
 (change নেই)               change↑          change↑
```

**ব্যাখ্যা:** প্রতিটি **Change (Maintenance)**-এর পর নতুন Defect ঢুকে Failure Rate-এ Spike আসে। Spike কমলেও পরের Minimum আগের চেয়ে একটু উঁচুতে থাকে। এটাই **Deterioration**।

| তুলনা         | Hardware                    | Software                                               |
| ------------- | --------------------------- | ------------------------------------------------------ |
| Failure Curve | **Bathtub**                 | Idealized: প্রথমে বেশি, পরে কম। Actual: Change-এ Spike |
| Wear-out      | **আছে** (ক্ষয়, তাপ, ঘর্ষণ) | **নেই** (কিন্তু Deteriorate করে)                       |
| Spare parts   | আছে                         | **নেই** (Defect মানে Design/Code Error)                |
| উৎপাদন        | Manufacture                 | Develop/Engineer                                       |

## ১.৭ Software Process

**Definition:** Software তৈরির জন্য সম্পাদিত **Activity, Action ও Task-এর কাঠামোবদ্ধ সেট** হলো Software Process।

### Process Framework

Process Framework-এ থাকে **Framework Activities** (সব Project-এ প্রযোজ্য) এবং **Umbrella Activities** (পুরো Process জুড়ে চলে)।

**Pressman-এর ৫টি Generic Framework Activity:**

| #   | Activity          | কাজ                                          |
| --- | ----------------- | -------------------------------------------- |
| 1   | **Communication** | Customer-এর সাথে যোগাযোগ, Requirement সংগ্রহ |
| 2   | **Planning**      | Schedule, Resource, Risk-এর পরিকল্পনা        |
| 3   | **Modeling**      | Analysis ও Design Model তৈরি                 |
| 4   | **Construction**  | Coding ও Testing                             |
| 5   | **Deployment**    | Customer-কে Deliver ও Feedback নেওয়া        |

> **Trap:** **Testing** আলাদা Framework Activity নয়, এটি **Construction**-এর অংশ। **Maintenance**-ও Pressman-এর ৫টির মধ্যে নেই।

**Umbrella Activities:** Project Tracking & Control, Risk Management, Software Quality Assurance (SQA), Technical Reviews, Measurement, Software Configuration Management (SCM), Reusability Management, Work Product Preparation & Production।

### Process, Project ও Product

| শব্দ        | অর্থ                                               |
| ----------- | -------------------------------------------------- |
| **Process** | কীভাবে কাজ করা হবে তার কাঠামো (Framework)          |
| **Project** | নির্দিষ্ট সময় ও Resource নিয়ে একটি নির্দিষ্ট কাজ |
| **Product** | চূড়ান্ত Deliverable (Software ও Document)         |

## ⚠️ ১.৮ Common Confusions ও Exam Traps (Subtopic 1)

- ❌ "Software wears out" → ✅ Software **wear out করে না, deteriorate করে**।
- ❌ "Software Crisis-এর কারণে Hardware ব্যর্থ হয়" → ✅ Hardware দ্রুত উন্নত হয়েছিল, পিছিয়ে ছিল Software Development পদ্ধতি।
- ❌ "Software মানে শুধু Code" → ✅ Software = **Code + Data + Documentation**।
- ❌ Testing একটি Framework Activity → ✅ এটি **Construction**-এর অংশ।
- ❌ Software Engineering শব্দটি ১৯৯০-এর দশকের → ✅ **১৯৬৮ NATO Conference**।
- ❌ Hardware-এ Spare Part আছে বলে Software-এও আছে → ✅ Software-এ **Spare part নেই**; Defect মানে Design/Code ত্রুটি।

---

# ২. SDLC Phases ও Models

## ২.১ SDLC কী?

**SDLC (Software Development Life Cycle):** Software তৈরির সম্পূর্ণ জীবনচক্র। এটি Software-এর Planning থেকে Retirement পর্যন্ত ধাপগুলোর সুশৃঙ্খল কাঠামো।

### SDLC-এর Phases ও প্রতিটির Output

| Phase                                    | মূল কাজ                            | Output / Deliverable                          |
| ---------------------------------------- | ---------------------------------- | --------------------------------------------- |
| **Planning / Feasibility Study**         | সম্ভাব্যতা, খরচ, Resource যাচাই    | Feasibility Report, Project Plan              |
| **Requirement Analysis & Specification** | চাহিদা সংগ্রহ ও লিপিবদ্ধ করা       | **SRS**                                       |
| **Design**                               | Architecture ও Detailed Design     | **SDD** (High-Level Design, Low-Level Design) |
| **Implementation (Coding)**              | Design থেকে Code লেখা              | Source Code                                   |
| **Testing**                              | Defect খোঁজা ও Quality যাচাই       | Test Report, Defect Log                       |
| **Deployment**                           | Customer-এর পরিবেশে Install ও চালু | Deployed System                               |
| **Maintenance**                          | Bug Fix, Update, Enhancement       | Patch, নতুন Version                           |

⚠️ **মতভেদ:** বইভেদে Phase-এর সংখ্যা ৫, ৬ বা ৭ হয় (যেমন Planning ও Feasibility আলাদা বা একসাথে, Deployment ও Maintenance আলাদা বা একসাথে)। MCQ-তে সংখ্যা নয়, **ক্রম** মনে রাখাই নিরাপদ: **Requirement → Design → Coding → Testing → Deployment → Maintenance**।

## ২.২ Waterfall Model

**পরিচিতি:** Classic/Linear Sequential Model। Winston W. Royce-এর ১৯৭০ সালের Paper-কে সাধারণত এর উৎস ধরা হয়। এটি সবচেয়ে পুরনো ও সরল Process Model।

```mermaid
flowchart TD
    A[Requirement Analysis] --> B[Design]
    B --> C[Implementation]
    C --> D[Testing]
    D --> E[Deployment]
    E --> F[Maintenance]
```

**বৈশিষ্ট্য:**

- প্রতিটি Phase শেষ হয়ে তারপর পরেরটি শুরু হয় (**কোনো Overlap নেই**)
- Classic Waterfall-এ **Feedback নেই** (Iterative Waterfall-এ পূর্ববর্তী Phase-এ ফেরার সুযোগ আছে)
- প্রতিটি Phase-এর শেষে **Document ও Milestone**
- **Document-driven**

| সুবিধা                                   | অসুবিধা                                          |
| ---------------------------------------- | ------------------------------------------------ |
| সহজ, বোঝা ও Manage করা সহজ               | **Working Software পাওয়া যায় অনেক দেরিতে**     |
| Milestone ও Documentation স্পষ্ট         | পরিবর্তন করা কঠিন ও ব্যয়বহুল                    |
| ছোট ও স্থিতিশীল Requirement-এর জন্য ভালো | Testing একেবারে শেষে, তাই ত্রুটি দেরিতে ধরা পড়ে |
|                                          | Risk Analysis নেই; Customer-এর অংশগ্রহণ কম       |

**কখন ব্যবহার:** Requirement **স্পষ্ট, স্থির ও পরিবর্তনের সম্ভাবনা কম**; প্রযুক্তি পরিচিত; Project ছোট বা মাঝারি।

## ২.৩ V-Model (Verification & Validation Model)

**ধারণা:** Waterfall-এর সম্প্রসারিত রূপ। প্রতিটি **Development Phase-এর বিপরীতে একটি Testing Phase** থাকে এবং Test Planning Development-এর সাথে **সমান্তরালে** চলে।

```
Requirements Analysis ◄────────────────► Acceptance Testing
    \                                          /
     System Design ◄─────────────────► System Testing
      \                                      /
       Architectural (High-Level) ◄──► Integration Testing
        \          Design                  /
         Module (Low-Level) Design ◄► Unit Testing
                \                      /
                 \                    /
                  └──── Coding ──────┘

   ◄─ Verification (বাম দিক) ─►   ◄─ Validation (ডান দিক) ─►
```

### Mapping Table (মুখস্থ করার মতো)

| Development Phase               | সংশ্লিষ্ট Testing Phase |
| ------------------------------- | ----------------------- |
| Requirement Analysis            | **Acceptance Testing**  |
| System Design                   | **System Testing**      |
| Architectural/High-Level Design | **Integration Testing** |
| Module/Low-Level Design         | **Unit Testing**        |

⚠️ **মতভেদ:** কিছু বইয়ে Requirement ↔ Acceptance, System Design ↔ System Testing, আর Architecture ও Module Design মিলিয়ে Integration ও Unit Testing দেখানো হয়। তবে উপরের Mapping-ই সবচেয়ে প্রচলিত।

**সুবিধা:** Early Test Planning, সহজ, প্রতিটি Phase-এর সাথে Verification/Validation স্পষ্ট।
**অসুবিধা:** Waterfall-এর মতোই **Inflexible**; Requirement বদলালে ব্যয়বহুল; Early Prototype নেই।

## ২.৪ Prototype Model

**ধারণা:** Customer-এর চাহিদা অস্পষ্ট হলে আগে একটি **কার্যকর নমুনা (Prototype)** বানিয়ে Customer-কে দেখানো হয়, Feedback নিয়ে Requirement পরিষ্কার করা হয়।

**ধাপ:** Quick Plan → Quick Design → Prototype তৈরি → Customer Evaluation → Refine (প্রয়োজনে পুনরাবৃত্তি) → চূড়ান্ত Product।

| ধরন                             | অর্থ                                                 |
| ------------------------------- | ---------------------------------------------------- |
| **Throwaway (Rapid) Prototype** | শুধু Requirement বোঝার জন্য; পরে **ফেলে দেওয়া** হয় |
| **Evolutionary Prototype**      | ক্রমে উন্নত হয়ে **চূড়ান্ত Product** হয়ে ওঠে       |

| সুবিধা                                           | অসুবিধা                                            |
| ------------------------------------------------ | -------------------------------------------------- |
| Requirement স্পষ্ট হয়, User Interface যাচাই হয় | Customer Prototype-কেই চূড়ান্ত Product ভাবতে পারে |
| Customer-এর অংশগ্রহণ বেশি                        | দ্রুত বানাতে গিয়ে Design-এর মান কমে যেতে পারে     |
| ভুল বোঝাবুঝি কমে                                 | বারবার পরিবর্তনে সময় ও খরচ বাড়ে                  |

**কখন ব্যবহার:** Requirement **অস্পষ্ট**, User Interface গুরুত্বপূর্ণ।

## ২.৫ Incremental Model

**ধারণা:** Software কে কয়েকটি **Increment**-এ ভাগ করে ধাপে ধাপে Deliver করা হয়। **প্রথম Increment-এ Core Product** থাকে, পরের Increment-এ নতুন Feature যোগ হয়।

- প্রতিটি Increment-এর নিজস্ব Analysis → Design → Code → Test থাকে
- **প্রতিটি Increment একটি চালু (Operational) Product**
- Staff কম থাকলে বা Early Delivery দরকার হলে উপযোগী

| সুবিধা                       | অসুবিধা                                           |
| ---------------------------- | ------------------------------------------------- |
| Early Working Software       | পুরো System-এর Design আগে থেকে ভালোভাবে ভাবতে হয় |
| পরিবর্তন সহজ, Risk কম        | Increment-এর Integration জটিল হতে পারে            |
| কম Staff দিয়ে শুরু করা যায় | Interface ঠিকমতো Define না করলে সমস্যা            |

### ⚠️ Incremental বনাম Iterative (গুরুত্বপূর্ণ Trap)

| বিষয়               | Incremental                               | Iterative                                                     |
| ------------------- | ----------------------------------------- | ------------------------------------------------------------- |
| ধারণা               | Product **অংশে অংশে বাড়ে**               | **পুরো System-এর** প্রাথমিক সংস্করণ বারবার **পরিমার্জিত** হয় |
| প্রতিটি Cycle-এর ফল | একটি **চালু অংশ (Operational Increment)** | System-এর উন্নত Version                                       |
| মূল প্রশ্ন          | "আরও কোন Feature যোগ হবে?"                | "এটি কীভাবে আরও ভালো করা যায়?"                               |

## ২.৬ Spiral Model

**পরিচিতি:** **Barry Boehm, ১৯৮৬**। এটি **Risk-driven** Model; Waterfall ও Prototype-এর সমন্বয়। এর বিশেষত্ব, **Risk Analysis স্পষ্টভাবে** একটি মূল Activity।

### চার Quadrant

```
          (২) Risk Identify ও Resolve         (৩) Development ও Testing
                 │ Risk Analysis,                   │ Design, Code, Test
                 │ Prototype                        │
      ───────────┼──────────────────────────────────┼───────────
                 │                                  │
          (১) Objectives, Alternatives,       (৪) পরবর্তী Cycle-এর Planning
              Constraints নির্ধারণ                 ও Customer Evaluation
```

| Quadrant | কাজ                                                               |
| -------- | ----------------------------------------------------------------- |
| 1        | Objectives, Alternatives, Constraints নির্ধারণ                    |
| 2        | **Risk Identification ও Resolution** (Risk Analysis, Prototyping) |
| 3        | Development ও Testing (Engineering)                               |
| 4        | Customer Evaluation ও পরবর্তী Iteration-এর Planning               |

- **Radial Distance** = সঞ্চিত খরচ (Cumulative Cost)
- **Angular Dimension** = Progress
- এটিকে **Meta-Model**-ও বলা হয়, কারণ এতে অন্য Model (Waterfall/Prototype) ধারণ করা যায়

| সুবিধা                                 | অসুবিধা                               |
| -------------------------------------- | ------------------------------------- |
| বড় ও **High-risk** Project-এ উপযোগী   | **ব্যয়বহুল**, ছোট Project-এ অকার্যকর |
| Risk আগেই ধরা পড়ে                     | **Risk Analysis-এ বিশেষজ্ঞ** দরকার    |
| Requirement পরিবর্তন সহজে সামলানো যায় | জটিল, Management কঠিন                 |

**কখন ব্যবহার:** বড়, ব্যয়বহুল, Risk বেশি, Requirement অস্পষ্ট বা পরিবর্তনশীল।

## ২.৭ RAD (Rapid Application Development)

**পরিচিতি:** Linear Sequential Model-এর **অতি দ্রুত** রূপ; **Component-based Construction** ব্যবহার করে। ধারণাটি জনপ্রিয় করেন **James Martin** (IBM, ১৯৯১ সালের বই)। লক্ষ্য: সাধারণত **৬০–৯০ দিনে** Delivery।

**৫টি Phase:**

| #   | Phase                      | কাজ                                             |
| --- | -------------------------- | ----------------------------------------------- |
| 1   | **Business Modeling**      | Business-এর Information Flow বিশ্লেষণ           |
| 2   | **Data Modeling**          | Data Object ও তাদের সম্পর্ক                     |
| 3   | **Process Modeling**       | Data Object-এর উপর Process সংজ্ঞায়িত করা       |
| 4   | **Application Generation** | CASE ও 4GL Tool, Reusable Component ব্যবহার     |
| 5   | **Testing & Turnover**     | নতুন Component-এর Test; পুরনোগুলো আগেই Test করা |

| সুবিধা                     | অসুবিধা                                            |
| -------------------------- | -------------------------------------------------- |
| অত্যন্ত দ্রুত Development  | **মডুলার করা যায় না** এমন System-এ অকার্যকর       |
| Reusable Component, কম খরচ | বড় Project-এ অনেক RAD Team দরকার                  |
| Customer-এর অংশগ্রহণ বেশি  | **দক্ষ Developer ও Customer-এর প্রতিশ্রুতি** দরকার |
|                            | **প্রযুক্তিগত Risk বেশি** হলে উপযুক্ত নয়          |

## ২.৮ Unified Process (RUP) — সংক্ষেপে

**Phases:** **Inception → Elaboration → Construction → Transition**। এটি Use-case driven, Architecture-centric, Iterative ও Incremental।

## ২.৯ Model তুলনা

| Model           | মূল বৈশিষ্ট্য                   | Risk Handling | Customer Involvement | Flexibility | সবচেয়ে উপযুক্ত                      |
| --------------- | ------------------------------- | ------------- | -------------------- | ----------- | ------------------------------------ |
| **Waterfall**   | Linear, Document-driven         | **দুর্বল**    | কম                   | **কম**      | Requirement স্থির                    |
| **V-Model**     | Verification/Validation Mapping | দুর্বল        | কম                   | কম          | Testing-কেন্দ্রিক, Quality-sensitive |
| **Prototype**   | নমুনা তৈরি ও Feedback           | মাঝারি        | **বেশি**             | বেশি        | Requirement অস্পষ্ট                  |
| **Incremental** | অংশে অংশে Delivery              | মাঝারি        | মাঝারি               | বেশি        | Early Delivery, কম Staff             |
| **Spiral**      | **Risk-driven**                 | **সর্বোত্তম** | বেশি                 | বেশি        | বড়, High-risk Project               |
| **RAD**         | দ্রুত, Component-based          | মাঝারি        | **বেশি**             | মাঝারি      | দ্রুত Delivery, Modular System       |

> 🏦 **Banking প্রেক্ষাপট (Illustrative):** একটি ব্যাংকের Core Banking Software Migration-এর মতো বড়, ঝুঁকিপূর্ণ ও ব্যয়বহুল Project-এ Risk-driven বা Incremental পদ্ধতি বেশি যুক্তিসংগত। কারণ সব কিছু একসাথে চালু করার (Big Bang) ঝুঁকি বেশি।

## ⚠️ ২.১০ Common Confusions ও Exam Traps (Subtopic 2)

- ❌ "Waterfall-এ Risk Analysis আছে" → ✅ **Spiral Model**-এ Risk Analysis মূল Activity।
- ❌ "Prototype ও Incremental একই" → ✅ Prototype মূলত **Requirement স্পষ্ট করে**, আর Incremental **প্রতিটি অংশ চালু Product** হিসেবে Deliver করে।
- ❌ "Iterative = Incremental" → ✅ Iterative মানে **পুরো System পরিমার্জন**, Incremental মানে **অংশে অংশে বৃদ্ধি**।
- ❌ "V-Model-এ Unit Testing ↔ Architectural Design" → ✅ Unit Testing ↔ **Module/Low-Level Design**।
- ❌ "RAD যেকোনো Project-এ চলে" → ✅ **Modularize করা না গেলে** এবং **প্রযুক্তিগত Risk বেশি** হলে RAD অনুপযুক্ত।
- ❌ "Waterfall-এ Rework সহজ" → ✅ Waterfall-এ **Rework সবচেয়ে ব্যয়বহুল**, কারণ ত্রুটি দেরিতে ধরা পড়ে।
- ❌ "Spiral Model-এর Radius = সময়" → ✅ Radius = **সঞ্চিত খরচ**।

---

# ৩. Agile, Scrum, XP, Kanban, Lean, DevOps, CI/CD

## ৩.১ Agile কী?

**Agile** হলো Iterative ও Incremental Development-এর দর্শন, যা **পরিবর্তনকে স্বাগত জানায় এবং ঘন ঘন Working Software Deliver করে**।

**Agile Manifesto:** ২০০১ সালে, **Snowbird (Utah, USA)**-তে **১৭ জন** Developer তৈরি করেন।

### ৪টি Value

| বাম দিক (বেশি মূল্যবান)          | ডান দিক (কম মূল্যবান)       |
| -------------------------------- | --------------------------- |
| **Individuals and interactions** | Processes and tools         |
| **Working software**             | Comprehensive documentation |
| **Customer collaboration**       | Contract negotiation        |
| **Responding to change**         | Following a plan            |

> ডান দিকেরও মূল্য আছে, তবে বাম দিককে **বেশি** গুরুত্ব দেওয়া হয়। Documentation, Process বা Plan **বাতিল** করা হয় না।

### ১২টি Principle (সংক্ষেপে)

1. Early ও Continuous Delivery-র মাধ্যমে Customer-কে সন্তুষ্ট করা
2. দেরিতেও Requirement পরিবর্তনকে স্বাগত জানানো
3. Working Software ঘন ঘন Deliver করা (কয়েক সপ্তাহ থেকে কয়েক মাস; ছোট সময় বেশি পছন্দনীয়)
4. Business People ও Developer **প্রতিদিন** একসাথে কাজ করবে
5. উদ্বুদ্ধ মানুষকে নিয়ে Project গড়া, তাদের বিশ্বাস করা
6. **Face-to-face** কথোপকথন সবচেয়ে কার্যকর
7. **Working Software**-ই অগ্রগতির প্রধান মাপকাঠি
8. **Sustainable Development**, স্থির গতিতে কাজ
9. Technical Excellence ও ভালো Design-এ নিরন্তর মনোযোগ
10. **Simplicity** (যে কাজ না করা হচ্ছে তার পরিমাণ বাড়ানোর কলা) অপরিহার্য
11. **Self-organizing Team**
12. নিয়মিত **Reflect** করে আচরণ উন্নত করা (Retrospective-এর ভিত্তি)

## ৩.২ Scrum

**পরিচিতি:** Ken Schwaber ও Jeff Sutherland; ১৯৯৫ সালে প্রথম উপস্থাপিত। Agile-এর সবচেয়ে জনপ্রিয় Framework।

**তিন স্তম্ভ (Pillars):** **Transparency, Inspection, Adaptation** (Empirical Process Control)।

**৫টি Scrum Value:** **Commitment, Courage, Focus, Openness, Respect**।

### Scrum Team ও Roles

| Role                   | দায়িত্ব                                                                                                                     |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Product Owner (PO)** | Product Backlog-এর **ক্রম (ordering) ও Value** নিশ্চিত করা; Stakeholder-এর প্রতিনিধি। Sprint বাতিল করার ক্ষমতা **শুধু PO-র** |
| **Scrum Master (SM)**  | Scrum প্রয়োগে সহায়তা; **Servant Leader**; বাধা (impediment) দূর করা। Project Manager **নয়**                               |
| **Developers**         | Increment তৈরি করা; Self-managing                                                                                            |

⚠️ **মতভেদ (Scrum Guide-এর সংস্করণ):**

- **২০২০ Guide:** Scrum Team = ১ PO + ১ SM + Developers; সাধারণত **১০ বা কম** সদস্য। "Development Team" শব্দ বাদ পড়েছে, "Developers" ব্যবহৃত হয়।
- **২০১৭ ও আগের Guide:** "**Development Team**" শব্দ ছিল, আকার সাধারণত **৩–৯ জন**।
- পরীক্ষায় বইয়ের ধরন দেখে উত্তর দাও। **৭±২** সংখ্যাটি অনেক বইয়ে মোটামুটি ধারণা হিসেবে আসে।

### Scrum Events

| Event                    | সময়সীমা (Timebox)                      | উদ্দেশ্য                                     |
| ------------------------ | --------------------------------------- | -------------------------------------------- |
| **Sprint**               | **সর্বোচ্চ ১ মাস** (সাধারণত ১–৪ সপ্তাহ) | কাজের মূল Container; Event-গুলো এর ভেতরে ঘটে |
| **Sprint Planning**      | ১ মাসের Sprint-এ **সর্বোচ্চ ৮ ঘণ্টা**   | Sprint Goal ও Sprint Backlog ঠিক করা         |
| **Daily Scrum**          | **১৫ মিনিট** (Team-এর আকার যাই হোক)     | Developers-দের অগ্রগতি সমন্বয়               |
| **Sprint Review**        | ১ মাসের Sprint-এ **সর্বোচ্চ ৪ ঘণ্টা**   | Increment Stakeholder-কে দেখানো, Feedback    |
| **Sprint Retrospective** | ১ মাসের Sprint-এ **সর্বোচ্চ ৩ ঘণ্টা**   | Team কীভাবে উন্নত হবে                        |

### Scrum Artifacts

| Artifact            | ব্যাখ্যা                                                | সংশ্লিষ্ট Commitment (২০২০ Guide) |
| ------------------- | ------------------------------------------------------- | --------------------------------- |
| **Product Backlog** | Product-এর জন্য প্রয়োজনীয় সব কিছুর ক্রমানুসারে তালিকা | **Product Goal**                  |
| **Sprint Backlog**  | Sprint-এর জন্য বাছাইকৃত Item + পরিকল্পনা                | **Sprint Goal**                   |
| **Increment**       | Sprint-এর শেষের ব্যবহারযোগ্য ফল                         | **Definition of Done (DoD)**      |

> **User Story ফরম্যাট:** _As a `<role>`, I want `<goal>`, so that `<benefit>`._
> **Epic** = বড় Story; **Story Point** = আপেক্ষিক Effort; **Velocity** = প্রতি Sprint-এ সম্পন্ন Story Point।
> **Burndown Chart** একটি জনপ্রিয় Tool, কিন্তু **আনুষ্ঠানিক Scrum Artifact নয়**।

```mermaid
flowchart LR
    PB[Product Backlog] --> SP[Sprint Planning]
    SP --> SB[Sprint Backlog]
    SB --> SPR["Sprint (<=1 month) + Daily Scrum 15 min"]
    SPR --> INC[Increment]
    INC --> SR[Sprint Review]
    SR --> RT[Sprint Retrospective]
    RT --> PB
```

## ৩.৩ XP (Extreme Programming)

**পরিচিতি:** **Kent Beck**, ১৯৯৬, Chrysler-এর **C3 Project**। Engineering Practice-এর ওপর সবচেয়ে বেশি জোর।

**Values:** **Communication, Simplicity, Feedback, Courage** (মূল ৪টি) + **Respect** (পরবর্তী সংস্করণে যুক্ত)।

**মূল Practice:**

| Practice                               | অর্থ                                                  |
| -------------------------------------- | ----------------------------------------------------- |
| **Pair Programming**                   | দুজন Developer একই Workstation-এ (Driver + Navigator) |
| **TDD (Test-Driven Development)**      | আগে Test লেখা, তারপর Code                             |
| **Continuous Integration**             | ঘন ঘন Code Merge ও Build                              |
| **Refactoring**                        | কার্যকারিতা না বদলে Code-এর গঠন উন্নত করা             |
| **Small Releases**                     | ছোট ছোট ঘন ঘন Release                                 |
| **Planning Game**                      | Customer ও Developer মিলে Planning                    |
| **Simple Design**                      | যতটুকু দরকার ততটুকুই Design                           |
| **Collective Code Ownership**          | Code-এর মালিকানা পুরো Team-এর                         |
| **Coding Standards**                   | সবাই একই Convention মানবে                             |
| **Sustainable Pace (৪০-ঘণ্টা সপ্তাহ)** | অতিরিক্ত Overtime নয়                                 |
| **On-site Customer**                   | Customer Team-এর সাথে থাকবে                           |

## ৩.৪ Kanban

**উৎস:** Toyota Production System (Taiichi Ohno); Software-এ প্রয়োগ করেন **David J. Anderson**।

- **Visual Board:** To Do → In Progress → Done (প্রয়োজনে আরও Column)
- **WIP (Work In Progress) Limit:** একসাথে কতগুলো কাজ চলবে তার সীমা (**Kanban-এর মূল বৈশিষ্ট্য**)
- **Pull System:** Capacity থাকলে তবেই নতুন কাজ টানা হয়
- **Continuous Flow:** নির্দিষ্ট দৈর্ঘ্যের Sprint নেই
- **কোনো নির্ধারিত Role নেই**
- **Metrics:** Lead Time (অনুরোধ থেকে Delivery), Cycle Time (কাজ শুরু থেকে শেষ), Throughput

**Kanban-এর নীতি:** Workflow Visualize, WIP সীমিত, Flow Manage, নীতি স্পষ্ট করা, Feedback Loop, সবাই মিলে উন্নতি।

## ৩.৫ Lean Software Development

**প্রণেতা:** Mary ও Tom Poppendieck (২০০৩)। উৎস: Toyota-র Lean Manufacturing।

### ৭টি Principle

| #   | Principle                              |
| --- | -------------------------------------- |
| 1   | **Eliminate Waste** (অপচয় দূর করা)    |
| 2   | **Amplify Learning**                   |
| 3   | **Decide as Late as Possible**         |
| 4   | **Deliver as Fast as Possible**        |
| 5   | **Empower the Team**                   |
| 6   | **Build Integrity In**                 |
| 7   | **See the Whole (Optimize the Whole)** |

⚠️ **মতভেদ (Software-এর ৭ Waste):** Poppendieck-এর মূল তালিকা: _Partially done work, Extra processes, Extra features, Task switching, Waiting, Motion, Defects_। পরবর্তী সংস্করণে: _Partially done work, Extra features, Relearning, Handoffs, Delays, Task switching, Defects_। MCQ-তে বইয়ের তালিকা অনুসরণ করো।

## ৩.৬ অন্যান্য Agile Method (সংক্ষেপে)

| Method                               | মূল কথা                                                                                     |
| ------------------------------------ | ------------------------------------------------------------------------------------------- |
| **Crystal**                          | Alistair Cockburn; Project-এর আকার ও Criticality অনুযায়ী Method; মানুষ ও যোগাযোগের ওপর জোর |
| **FDD (Feature Driven Development)** | Jeff De Luca; Feature-কেন্দ্রিক, ছোট Iteration                                              |
| **DSDM**                             | Time-boxed, RAD-ভিত্তিক; **MoSCoW Prioritization:** Must, Should, Could, Won't              |

## ৩.৭ তুলনা

### Scrum vs Kanban vs XP

| বিষয়          | Scrum                                        | Kanban                | XP                                    |
| -------------- | -------------------------------------------- | --------------------- | ------------------------------------- |
| Iteration      | **Fixed Sprint**                             | নেই (Continuous Flow) | Fixed (সাধারণত ১–২ সপ্তাহ)            |
| Roles          | PO, SM, Developers                           | **নির্ধারিত নেই**     | Coach, Customer, Programmer ইত্যাদি   |
| মূল নিয়ন্ত্রণ | Sprint Backlog / Timebox                     | **WIP Limit**         | Engineering Practice                  |
| পরিবর্তন       | Sprint-এর মাঝে সাধারণত নয় (Goal অপরিবর্তিত) | যেকোনো সময়           | Iteration-এর মাঝে সীমিত               |
| জোর            | Project Management                           | Flow ও Efficiency     | **Technical Practice** (TDD, Pairing) |

### Agile বনাম Waterfall

| বিষয়         | Agile                | Waterfall              |
| ------------- | -------------------- | ---------------------- |
| Requirement   | পরিবর্তনকে স্বাগত    | স্থির, শুরুতে চূড়ান্ত |
| Delivery      | ঘন ঘন, ছোট           | একবারে শেষে            |
| Customer      | নিয়মিত যুক্ত        | শুরু ও শেষে            |
| Documentation | কম, প্রয়োজন-ভিত্তিক | বেশি, Document-driven  |
| Testing       | সারাক্ষণ             | শেষের দিকে             |
| Risk          | কম (দ্রুত Feedback)  | বেশি                   |

## ৩.৮ DevOps

**Definition:** _Development (Dev)_ ও _Operations (Ops)_-এর মধ্যে **সংস্কৃতি, প্রক্রিয়া ও Tool**-এর সমন্বয়, যাতে Software দ্রুত, নির্ভরযোগ্য ও ঘন ঘন Release করা যায়। শব্দটি জনপ্রিয় হয় **২০০৯ সালে** (Patrick Debois)।

**DevOps Lifecycle (অসীম Loop):** **Plan → Code → Build → Test → Release → Deploy → Operate → Monitor** → আবার Plan।

| ক্ষেত্র                      | সাধারণ Tool                        |
| ---------------------------- | ---------------------------------- |
| Version Control              | Git, GitHub, GitLab                |
| CI/CD                        | Jenkins, GitLab CI, GitHub Actions |
| Containerization             | **Docker**                         |
| Orchestration                | **Kubernetes**                     |
| Configuration Management     | Ansible, Puppet, Chef              |
| Infrastructure as Code (IaC) | Terraform                          |
| Monitoring                   | Prometheus, Nagios                 |

> **Infrastructure as Code (IaC):** Infrastructure Code-এর মাধ্যমে Define ও Manage করা, হাতে নয়।

## ৩.৯ CI, Continuous Delivery ও Continuous Deployment

| শব্দ                            | অর্থ                                                                                                             |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Continuous Integration (CI)** | Developer ঘন ঘন (দিনে একাধিকবার) Shared Repository-তে Code Merge করে; প্রতিবার **স্বয়ংক্রিয় Build ও Test** চলে |
| **Continuous Delivery (CD)**    | Code **সব সময় Release-যোগ্য** থাকে। Production-এ পাঠাতে **Manual Approval** লাগে                                |
| **Continuous Deployment (CD)**  | Pipeline-এর সব Test পাস করলে **স্বয়ংক্রিয়ভাবে Production**-এ Deploy, **কোনো Manual Approval নেই**              |

```mermaid
flowchart LR
    A[Commit] --> B[Build] --> C[Automated Tests] --> D[Staging / Artifact]
    D -->|Manual approval| E[Production: Continuous Delivery]
    D -->|Automatic| F[Production: Continuous Deployment]
```

> **Trap:** "CD" সংক্ষেপটি Delivery ও Deployment—দুটোর জন্যই ব্যবহৃত হয়। পূর্ণ নাম ও **Manual Approval আছে কি না** দেখে উত্তর দাও।

> 🏦 **Banking প্রেক্ষাপট (সাধারণ পর্যবেক্ষণ):** Payment System ও Core Banking-এর মতো Regulated পরিবেশে সাধারণত **Continuous Delivery (Manual Approval ও Change Control সহ)** বেশি যুক্তিসংগত। পুরো Auto-deployment-এ Compliance ও Rollback ঝুঁকি থাকে।

## ⚠️ ৩.১০ Common Confusions ও Exam Traps (Subtopic 3)

- ❌ "Agile মানে Documentation নেই" → ✅ Documentation কম গুরুত্ব পায়, **বাদ যায় না**।
- ❌ "Scrum Master = Project Manager" → ✅ Scrum Master **Servant Leader**, Team-কে আদেশ দেয় না।
- ❌ "Daily Scrum সর্বোচ্চ ৩০ মিনিট" → ✅ **১৫ মিনিট**।
- ❌ "Sprint Backlog Product Owner তৈরি করে" → ✅ Sprint Backlog **Developers**-এর; Product Backlog PO-র।
- ❌ "Kanban-এ Sprint আছে" → ✅ Kanban-এ **Fixed Sprint নেই**, মূল বৈশিষ্ট্য **WIP Limit**।
- ❌ "Pair Programming Scrum-এর Practice" → ✅ এটি **XP-এর** Practice।
- ❌ "Continuous Delivery = Continuous Deployment" → ✅ Delivery-তে **Manual Approval**, Deployment-এ **স্বয়ংক্রিয়**।
- ❌ "Sprint চলাকালীন Sprint Goal বদলানো যায়" → ✅ Sprint Goal **অপরিবর্তিত** থাকে (Scope স্পষ্ট ও পুনর্আলোচনা করা যেতে পারে)।
- ❌ "Burndown Chart Scrum-এর Artifact" → ✅ আনুষ্ঠানিক Artifact **নয়**।
- ❌ "Lean-এর ৭ Principle-এ Documentation বাড়ানো আছে" → ✅ Lean-এ **Eliminate Waste** প্রথম Principle।

---

# ৪. Requirement Engineering

## ৪.১ Requirement ও Requirement Engineering

**Requirement:** System-এর কাছে ব্যবহারকারী ও Stakeholder-এর **চাহিদা, সেবা ও সীমাবদ্ধতার বিবরণ**। এটি বলে **"কী (What)" করতে হবে**, **"কীভাবে (How)" নয়**।

**Requirement Engineering (RE):** Requirement খুঁজে বের করা, বিশ্লেষণ, লিপিবদ্ধ, যাচাই ও পরিচালনার প্রক্রিয়া।

### RE-এর ধাপ

```mermaid
flowchart LR
    A[Feasibility Study] --> B[Elicitation and Analysis]
    B --> C[Specification SRS]
    C --> D[Validation]
    D --> B
    E[Requirements Management] -.-> B
    E -.-> C
    E -.-> D
```

⚠️ **মতভেদ:**

- **Sommerville:** Feasibility Study → Elicitation & Analysis → Specification → Validation (+ Management)।
- **Pressman:** **৭টি Task:** Inception → Elicitation → Elaboration → Negotiation → Specification → Validation → Requirements Management।
- প্রশ্নে লেখকের নাম বা ধাপ-সংখ্যা থাকলে সেই বই অনুসরণ করো।

### Requirement-এর স্তর

| স্তর                    | কাদের জন্য          | ভাষা                    |
| ----------------------- | ------------------- | ----------------------- |
| **User Requirements**   | Customer, Manager   | প্রাকৃতিক ভাষা, Diagram |
| **System Requirements** | Developer, Engineer | বিস্তারিত, কারিগরি      |

## ৪.২ Functional বনাম Non-functional Requirements

| বিষয়      | **Functional (FR)**                 | **Non-functional (NFR)**                         |
| ---------- | ----------------------------------- | ------------------------------------------------ |
| মূল প্রশ্ন | System **কী করবে**                  | System **কতটা ভালোভাবে** করবে                    |
| ধরন        | Feature, Service, Behaviour         | Quality Attribute, Constraint                    |
| Testing    | Functional Testing                  | Performance, Security, Usability Testing         |
| উদাহরণ     | লগইন, Fund Transfer, Statement তৈরি | Response Time, Availability, Security, Usability |
| Customer   | সাধারণত স্পষ্ট                      | সাধারণত অস্পষ্ট ও উপেক্ষিত                       |
| না মানলে   | নির্দিষ্ট Feature কাজ করে না        | পুরো System-এর কার্যকারিতা প্রভাবিত হতে পারে     |

### NFR-এর শ্রেণিবিন্যাস (Sommerville)

| শ্রেণি                          | অন্তর্ভুক্ত                                                         |
| ------------------------------- | ------------------------------------------------------------------- |
| **Product Requirements**        | Usability, Efficiency (Performance, Space), Dependability, Security |
| **Organizational Requirements** | Environmental, Operational, Development                             |
| **External Requirements**       | Regulatory, Legislative, Ethical                                    |

**সাধারণ NFR:** Performance, Reliability, Availability, Security, Usability, Maintainability, Portability, Scalability, Interoperability।

### Measurable NFR-এর মাপকাঠি

| বৈশিষ্ট্য   | মাপের উপায়                                                            |
| ----------- | ---------------------------------------------------------------------- |
| Speed       | Transaction/second, Response Time                                      |
| Size        | Megabyte, Memory                                                       |
| Ease of use | Training Time, Help Frame-এর সংখ্যা                                    |
| Reliability | **MTBF**, **POFOD** (Probability of Failure on Demand), Availability % |
| Robustness  | Failure-এর পর Restart সময়                                             |
| Portability | Target-dependent বিবৃতির শতাংশ                                         |

### 🏦 Banking উদাহরণ

| Requirement                                                    | ধরন                                           |
| -------------------------------------------------------------- | --------------------------------------------- |
| "গ্রাহক BEFTN/NPSB-এর মাধ্যমে Fund Transfer করতে পারবে"        | **Functional**                                |
| "MFS লেনদেন কনফার্মেশন SMS পাঠানো হবে"                         | **Functional**                                |
| "৯৫% লেনদেনের Response ২ সেকেন্ডের মধ্যে হবে"                  | **Non-functional (Performance)**              |
| "System ৯৯.৯% Availability বজায় রাখবে"                        | **Non-functional (Reliability/Availability)** |
| "Bangladesh Bank-এর নির্দেশনা অনুযায়ী Audit Log সংরক্ষিত হবে" | **Non-functional (External/Regulatory)**      |

> **Trap:** "System user-friendly হবে" একটি **Non-functional (Usability)** Requirement, কিন্তু **অস্পষ্ট ও যাচাইযোগ্য নয়**। পরিমাপযোগ্য করতে হবে (যেমন: নতুন ব্যবহারকারী ১০ মিনিটে ৫টি Task সম্পন্ন করতে পারবে)।

## ৪.৩ Feasibility Study

**উদ্দেশ্য:** Project শুরুর আগে বিচার করা, **প্রকল্পটি কি করা সম্ভব ও লাভজনক?** ফল: **Feasibility Report**।

| ধরন             | যা যাচাই করা হয়                                                      |
| --------------- | --------------------------------------------------------------------- |
| **Technical**   | প্রয়োজনীয় প্রযুক্তি, Hardware, দক্ষতা আছে কি না                     |
| **Economic**    | **Cost-Benefit Analysis**, ROI, Payback Period, NPV                   |
| **Operational** | প্রতিষ্ঠানের কাজের ধারার সাথে খাপ খাবে ও ব্যবহারকারী গ্রহণ করবে কি না |
| **Legal**       | আইন, নীতিমালা, Compliance মানা হয় কি না                              |
| **Schedule**    | নির্ধারিত সময়ে শেষ করা সম্ভব কি না                                   |

**Mnemonic: TELOS** = **T**echnical, **E**conomic, **L**egal, **O**perational, **S**chedule।

⚠️ **মতভেদ:** কিছু বইয়ে মাত্র **৩টি** (Technical, Economic, Operational) বা **৪টি** (Technical, Economic, Operational, Schedule) ধরা হয়। MCQ-তে তিনটি ছাড়া অন্য কিছু আসলে প্রশ্নের Option দেখে সিদ্ধান্ত নাও।

## ৪.৪ Requirement Elicitation Techniques

**Elicitation:** Stakeholder-দের কাছ থেকে চাহিদা **সংগ্রহ ও আবিষ্কার** করা।

| Technique                               | বর্ণনা                                                                   | সবচেয়ে ভালো কোথায়                 | সীমাবদ্ধতা                         |
| --------------------------------------- | ------------------------------------------------------------------------ | ----------------------------------- | ---------------------------------- |
| **Interview**                           | সরাসরি প্রশ্নোত্তর (Structured/Unstructured)                             | গভীর তথ্য সংগ্রহ                    | সময়সাপেক্ষ, পক্ষপাত               |
| **Questionnaire/Survey**                | লিখিত প্রশ্নমালা                                                         | **অনেক মানুষ**, ভৌগোলিকভাবে ছড়ানো  | গভীরতা কম, Follow-up কঠিন          |
| **Observation / Ethnography**           | কাজের পরিবেশে সরাসরি পর্যবেক্ষণ                                          | **অব্যক্ত (Tacit/Implicit)** চাহিদা | সময়সাপেক্ষ                        |
| **Document Analysis**                   | বিদ্যমান Document, Form, Report বিশ্লেষণ                                 | Legacy System                       | Document পুরনো হতে পারে            |
| **Brainstorming**                       | দলগতভাবে ধারণা তৈরি                                                      | নতুন ধারণা                          | অগোছালো হতে পারে                   |
| **JAD (Joint Application Development)** | Customer ও Developer-এর **Structured Workshop**                          | দ্রুত সিদ্ধান্ত, Conflict সমাধান    | সবার সময় মেলানো কঠিন              |
| **Prototyping**                         | নমুনা দেখিয়ে Feedback                                                   | UI ও অস্পষ্ট চাহিদা                 | Prototype-কেই চূড়ান্ত ভাবার ঝুঁকি |
| **Use Case / Scenario**                 | User-System মিথস্ক্রিয়ার কাহিনি                                         | Interaction বোঝা                    | কারিগরি জটিলতা কম ধরা পড়ে         |
| **Focus Group**                         | নির্বাচিত গোষ্ঠীর আলোচনা                                                 | Market/ব্যবহারকারীর মতামত           | Dominant ব্যক্তির প্রভাব           |
| **FAST**                                | Facilitated Application Specification Technique (Pressman); ছোট দলের সভা | Customer-Developer সহযোগিতা         | সংগঠন দরকার                        |

**QFD (Quality Function Deployment):** Customer-এর চাহিদাকে Engineering Specification-এ রূপান্তর। Pressman তিন ধরনের Requirement বলেন:

- **Normal:** Customer যা স্পষ্টভাবে চান
- **Expected:** স্পষ্ট বলেন না, কিন্তু না থাকলে অসন্তুষ্ট
- **Exciting:** Customer আশা করেননি, থাকলে আনন্দিত

### Requirement Analysis ও Negotiation

- **Conflict** শনাক্ত করা (দুই Stakeholder-এর চাহিদায় বিরোধ)
- **Prioritization:** **MoSCoW** (Must, Should, Could, Won't)
- **Negotiation:** সবার সম্মতিতে সমঝোতা

## ৪.৫ SRS (Software Requirements Specification)

**Definition:** Software-এর সব Functional ও Non-functional Requirement-এর **সম্পূর্ণ লিখিত বিবরণ**। এটি Customer ও Developer-এর মধ্যে **Contract-সদৃশ Document**।

**SRS-এর ব্যবহারকারী:** Customer, Manager, Designer, Tester, Maintainer।

### Good SRS-এর বৈশিষ্ট্য (IEEE 830)

| বৈশিষ্ট্য                           | অর্থ                                       |
| ----------------------------------- | ------------------------------------------ |
| **Correct**                         | প্রতিটি Requirement সত্যিই System-এর দরকার |
| **Unambiguous**                     | একটিমাত্র ব্যাখ্যা সম্ভব                   |
| **Complete**                        | সব Requirement ও Response আছে              |
| **Consistent**                      | Requirement-গুলোর মধ্যে বিরোধ নেই          |
| **Ranked for importance/stability** | প্রতিটির অগ্রাধিকার চিহ্নিত                |
| **Verifiable**                      | Test বা পরিমাপের মাধ্যমে যাচাইযোগ্য        |
| **Modifiable**                      | সহজে পরিবর্তনযোগ্য কাঠামো                  |
| **Traceable**                       | উৎস ও পরবর্তী Design-এর সাথে সংযোগ চিহ্নিত |

> **মূল নীতি:** SRS **"What"** বর্ণনা করে, **"How" (Design/Implementation)** নয়।

⚠️ **মতভেদ (Standard):** **IEEE 830-1998** দীর্ঘদিন SRS-এর Standard ছিল। এটি পরে **ISO/IEC/IEEE 29148** দ্বারা প্রতিস্থাপিত হয়েছে। তবে পরীক্ষার বইগুলোতে এখনও **IEEE 830** আসে।

### IEEE 830 SRS-এর কাঠামো

```
1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, Abbreviations
   1.4 References
   1.5 Overview
2. Overall Description
   2.1 Product Perspective
   2.2 Product Functions
   2.3 User Characteristics
   2.4 Constraints
   2.5 Assumptions and Dependencies
3. Specific Requirements
   3.1 External Interface Requirements
   3.2 Functional Requirements
   3.3 Performance Requirements
   3.4 Logical Database Requirements
   3.5 Design Constraints
   3.6 Software System Attributes (Reliability, Availability, Security, Maintainability, Portability)
   3.7 Other Requirements
Appendices
Index
```

| Section                      | মূল বিষয়                                                                                           |
| ---------------------------- | --------------------------------------------------------------------------------------------------- |
| **1. Introduction**          | Purpose, Scope, Definitions, References, Overview                                                   |
| **2. Overall Description**   | Product Perspective, Functions, User Characteristics, Constraints, **Assumptions and Dependencies** |
| **3. Specific Requirements** | Interface, Functional, Performance, Database, Constraints, Attributes                               |

## ৪.৬ Requirement Validation ও Management

### Requirement Validation

**উদ্দেশ্য:** Requirement কি Customer-এর আসল চাহিদা বোঝায় কি না যাচাই করা। ত্রুটি যত **আগে** ধরা পড়ে, খরচ তত **কম**।

**Technique:**

- **Requirements Review/Inspection/Walkthrough**
- **Prototyping**
- **Test-Case Generation** (Requirement থেকে Test লেখা যায় না মানে Requirement অস্পষ্ট)
- **Automated Consistency Analysis** (CASE Tool)

### Requirement Management

- **Change Control:** নতুন বা বদলানো Requirement-এর আনুষ্ঠানিক পদ্ধতি
- **Traceability:** Requirement ↔ Design ↔ Code ↔ Test-এর সংযোগ (**Traceability Matrix**)
- **Version Control:** Requirement-এর বিভিন্ন Version
- **Requirement Volatility:** চাহিদা বদলে যাওয়ার প্রবণতা

> **Cost-of-change নীতি:** Requirement-এর ত্রুটি যত দেরিতে ধরা পড়ে, ঠিক করার খরচ তত **বেশি** (প্রায় ঘাতকীয় হারে বাড়ে)।

## ⚠️ ৪.৭ Common Confusions ও Exam Traps (Subtopic 4)

- ❌ "Requirement বলে System কীভাবে বানাতে হবে" → ✅ Requirement বলে **কী**, Design বলে **কীভাবে**।
- ❌ "System fast হবে" একটি Functional Requirement → ✅ এটি **Non-functional (Performance)**, তাছাড়া অস্পষ্ট।
- ❌ "Login করা Non-functional" → ✅ **Functional**।
- ❌ "Economic Feasibility = Technology যাচাই" → ✅ Economic = **Cost-Benefit Analysis**; Technology যাচাই = Technical।
- ❌ "Questionnaire গভীর Tacit চাহিদা বের করে" → ✅ এ কাজে **Observation/Ethnography** ভালো।
- ❌ "SRS-এ Design ও Implementation Detail থাকবে" → ✅ SRS-এ **থাকবে না**।
- ❌ "Assumptions and Dependencies = Section 3" → ✅ **Section 2: Overall Description** (IEEE 830)।
- ❌ "Ethnography = Interview" → ✅ Ethnography মানে কাজের পরিবেশে **সরাসরি পর্যবেক্ষণ**।
- ❌ "Feasibility Study Design-এর পরে হয়" → ✅ **একদম শুরুতে**।

---

# ৫. Quick Revision ও Memory Tricks

## ৫.১ এক লাইনের পার্থক্য

| তুলনা                               | এক লাইনে                                                                                               |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Hardware বনাম Software Failure      | Hardware: **Bathtub**, Wear-out আছে; Software: **Change-এ Spike**, Wear-out নেই (Deteriorate করে)      |
| Prototype বনাম Incremental          | Prototype **Requirement স্পষ্ট করে**; Incremental **চালু অংশ Deliver করে**                             |
| Iterative বনাম Incremental          | Iterative = **পুরোটা পরিমার্জন**; Incremental = **অংশে অংশে বৃদ্ধি**                                   |
| Waterfall বনাম Spiral               | Waterfall = Risk নেই; Spiral = **Risk-driven**                                                         |
| Continuous Delivery বনাম Deployment | Delivery = **Manual Approval**; Deployment = **স্বয়ংক্রিয়**                                          |
| Scrum বনাম Kanban                   | Scrum = **Fixed Sprint**; Kanban = **WIP Limit, Continuous Flow**                                      |
| FR বনাম NFR                         | FR = **কী করবে**; NFR = **কতটা ভালোভাবে**                                                              |
| Verification বনাম Validation        | Verification = "Product **ঠিকভাবে** বানানো হচ্ছে তো?"; Validation = "**ঠিক Product** বানানো হচ্ছে তো?" |

## ৫.২ Mnemonic ও স্মরণ কৌশল

| বিষয়                            | Trick                                                                                                           |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Pressman-এর ৫ Framework Activity | **C-P-M-C-D** = **C**ommunication, **P**lanning, **M**odeling, **C**onstruction, **D**eployment                 |
| Waterfall ক্রম                   | **R-D-C-T-D-M** = **R**equirement, **D**esign, **C**oding, **T**esting, **D**eployment, **M**aintenance         |
| Spiral চার Quadrant              | **O-R-D-P** = **O**bjectives, **R**isk, **D**evelopment, **P**lan-next                                          |
| RAD ৫ Phase                      | **B-D-P-A-T** = **B**usiness, **D**ata, **P**rocess, **A**pplication Generation, **T**esting                    |
| V-Model Mapping                  | নিচ থেকে উপরে: **Unit → Integration → System → Acceptance** (বামে Module → Architecture → System → Requirement) |
| Scrum Event                      | Sprint-এর ভেতরে **P-D-R-R** = **P**lanning, **D**aily, **R**eview, **R**etrospective                            |
| Scrum Value                      | **C-C-F-O-R** = **C**ommitment, **C**ourage, **F**ocus, **O**penness, **R**espect                               |
| Scrum তিন Role                   | **PO + SM + Developers**; Timebox: **৮-৪-৩-১৫** (Planning-Review-Retro-Daily)                                   |
| Agile ৪ Value                    | **I-W-C-R** = **I**ndividuals, **W**orking software, **C**ustomer collaboration, **R**esponding to change       |
| XP Practice                      | **P-T-C-R** = **P**air programming, **T**DD, **C**ontinuous integration, **R**efactoring                        |
| Feasibility                      | **TELOS**                                                                                                       |
| MoSCoW                           | **M**ust, **S**hould, **C**ould, **W**on't                                                                      |
| IEEE 830 SRS তিন Section         | **Intro → Overall Description → Specific Requirements**                                                         |

## ৫.৩ শেষ মুহূর্তের Checklist

- ✅ Software = Code + Data + Documentation; Wear-out নেই, **Deteriorate** করে
- ✅ Software Engineering: **১৯৬৮, NATO**
- ✅ Quality Focus = **Bedrock**; Process = Foundation/Glue
- ✅ Risk Analysis = **Spiral (Barry Boehm, 1986)**
- ✅ V-Model: **Unit ↔ Module Design**, **Acceptance ↔ Requirement**
- ✅ RAD: **৬০–৯০ দিন**, Modularize ও Component দরকার
- ✅ Agile Manifesto: **২০০১, ১৭ জন, Snowbird (Utah)**
- ✅ Scrum Daily = **১৫ মিনিট**; Burndown = **Artifact নয়**
- ✅ Kanban = **WIP Limit**, Sprint নেই
- ✅ Continuous Deployment = **Manual Approval নেই**
- ✅ Economic Feasibility = **Cost-Benefit Analysis**
- ✅ Tacit Requirement → **Observation/Ethnography**
- ✅ SRS = **What, not How**; Assumptions → **Section 2**

---

# ৬. Important MCQs (২০টি)

> **Difficulty:** Easy ৬ | Medium ৮ | Tricky ৬
> **উত্তর বণ্টন:** ক = ৫, খ = ৫, গ = ৫, ঘ = ৫

---

### Q1. "Software Engineering" শব্দটি আনুষ্ঠানিকভাবে পরিচিতি পায় কোন সম্মেলনে? _(Easy)_

- ক) ১৯৭৫ সালের IEEE সম্মেলন
- খ) ১৯৬৮ সালের NATO Software Engineering Conference
- গ) ১৯৮৫ সালের ISO সম্মেলন
- ঘ) ১৯৯১ সালের SEI সম্মেলন

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** ১৯৬৮ সালে Software Crisis মোকাবিলায় NATO-র সম্মেলনে (Garmisch, জার্মানি) এই শব্দটি আনুষ্ঠানিকভাবে জনপ্রিয় হয়।
**ভুল Option:** ক, গ, ঘ — এসব সময় ও সম্মেলন Software Engineering শব্দের উৎস নয়।

---

### Q2. Software "Wear out" না করলেও "Deteriorate" করে, এর প্রধান কারণ কোনটি? _(Medium)_

- ক) Storage Media-র বার্ধক্য
- খ) CPU-র তাপ
- গ) Hardware-এর ঘর্ষণ
- ঘ) Maintenance-এর সময় Change করতে গিয়ে নতুন Defect ঢোকা

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** প্রতিটি Change-এর পর নতুন Defect ঢুকে Failure Rate-এ Spike আসে, এবং Minimum Rate ক্রমশ উঁচু হয়। এটিই Deterioration।
**ভুল Option:** ক, খ, গ — এগুলো Hardware-সংক্রান্ত ক্ষয়ের কারণ, Software-এর নয়।

---

### Q3. Software Engineering-এর Layered Technology-তে সবচেয়ে নিচের (Bedrock) স্তর কোনটি? _(Tricky)_

- ক) Quality Focus
- খ) Process
- গ) Methods
- ঘ) Tools

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Pressman-এর মতে Quality Focus হলো Bedrock। সর্বনিম্ন স্তর।
**ভুল Option:** খ — Process হলো Foundation/Glue (প্রশ্নে "foundation/glue" থাকলে এটি হতো); গ — Methods "How to" বলে; ঘ — Tools সবার উপরের স্তর।

---

### Q4. Pressman-এর ৫টি Generic Framework Activity-র অন্তর্ভুক্ত **নয়** কোনটি? _(Medium)_

- ক) Communication
- খ) Modeling
- গ) Maintenance
- ঘ) Deployment

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** ৫টি Activity হলো Communication, Planning, Modeling, Construction, Deployment। Maintenance এই তালিকায় নেই।
**ভুল Option:** ক, খ, ঘ — তিনটিই এই ৫টির অংশ।

---

### Q5. কোন Process Model-এ **Risk Analysis** একটি স্পষ্ট ও মূল Activity? _(Easy)_

- ক) Spiral Model
- খ) Waterfall Model
- গ) RAD Model
- ঘ) V-Model

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Barry Boehm-এর Spiral Model Risk-driven; প্রতিটি Cycle-এর দ্বিতীয় Quadrant-এ Risk Identification ও Resolution হয়।
**ভুল Option:** খ, গ, ঘ — এগুলোতে Risk Analysis কেন্দ্রীয় Activity নয়।

---

### Q6. V-Model-এ **Unit Testing** কোন Development Phase-এর সাথে সংশ্লিষ্ট? _(Medium)_

- ক) Requirement Analysis
- খ) Module (Low-Level) Design
- গ) Architectural (High-Level) Design
- ঘ) System Design

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Mapping: Requirement ↔ Acceptance, System Design ↔ System Testing, Architectural Design ↔ Integration Testing, Module Design ↔ Unit Testing।
**ভুল Option:** ক — এটি Acceptance Testing-এর সাথে; গ — Integration Testing-এর সাথে; ঘ — System Testing-এর সাথে।

---

### Q7. Incremental ও Iterative Model-এর সঠিক পার্থক্য কোনটি? _(Tricky)_

- ক) Incremental-এ প্রতিবার পুরো System নতুন করে লেখা হয়, Iterative-এ শুধু Feature যোগ হয়
- খ) দুটি Model সম্পূর্ণ একই
- গ) Iterative Model-এ কখনো Customer Feedback নেওয়া হয় না
- ঘ) Incremental-এ Product চালু অংশ অংশে বাড়ে; Iterative-এ পুরো System-এর প্রাথমিক সংস্করণ বারবার পরিমার্জিত হয়

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** Incremental = অংশে অংশে বৃদ্ধি (প্রতিটি Increment Operational); Iterative = পুরো System-এর বারবার Refinement।
**ভুল Option:** ক — সংজ্ঞা উল্টো করা; খ — দুটি আলাদা ধারণা; গ — Iterative-এ Feedback মূল অংশ।

---

### Q8. কোন পরিস্থিতিতে RAD Model **অনুপযুক্ত**? _(Medium)_

- ক) System-কে Modular Component-এ ভাগ করা যায়
- খ) দক্ষ Team ও Reusable Component আছে
- গ) প্রযুক্তিগত Risk বেশি এবং System Modularize করা কঠিন
- ঘ) ৬০–৯০ দিনে Delivery দরকার

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** RAD Modularization ও Component Reuse-এর ওপর নির্ভরশীল; প্রযুক্তিগত Risk বেশি হলে এটি উপযুক্ত নয়।
**ভুল Option:** ক, খ, ঘ — এগুলো RAD-এর অনুকূল শর্ত।

---

### Q9. Classic Waterfall Model-এর প্রধান অসুবিধা কোনটি? _(Medium)_

- ক) প্রতিটি ধাপে Risk Analysis-এর কারণে খরচ বেশি
- খ) Working Software অনেক দেরিতে পাওয়া যায়, তাই পরিবর্তন ব্যয়বহুল
- গ) Customer সবসময় Project-এ জড়িত থাকে
- ঘ) সব Phase একসাথে চলে

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Testing একেবারে শেষে হয়, তাই ত্রুটি দেরিতে ধরা পড়ে ও Rework ব্যয়বহুল।
**ভুল Option:** ক — Waterfall-এ Risk Analysis নেই; গ — Customer-এর অংশগ্রহণ কম; ঘ — Phase-গুলো ক্রমানুসারে চলে, Overlap নেই।

---

### Q10. নিচের কোনটি Scrum-এর **Artifact** (Event নয়)? _(Easy)_

- ক) Product Backlog
- খ) Sprint Review
- গ) Daily Scrum
- ঘ) Sprint Retrospective

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Scrum-এর Artifact: Product Backlog, Sprint Backlog, Increment।
**ভুল Option:** খ, গ, ঘ — তিনটিই Scrum Event।

---

### Q11. Daily Scrum-এর Timebox কত? _(Medium)_

- ক) ৫ মিনিট
- খ) ১০ মিনিট
- গ) ১৫ মিনিট
- ঘ) ৩০ মিনিট

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Team-এর আকার যাই হোক, Daily Scrum সর্বোচ্চ ১৫ মিনিটের।
**ভুল Option:** ক, খ — খুব কম; ঘ — অনেক বেশি, Scrum Guide-এ ১৫ মিনিট।

---

### Q12. Kanban-এর সবচেয়ে বৈশিষ্ট্যসূচক উপাদান কোনটি? _(Easy)_

- ক) নির্দিষ্ট দৈর্ঘ্যের Sprint
- খ) বাধ্যতামূলক Scrum Master
- গ) Pair Programming
- ঘ) WIP (Work In Progress) Limit

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** Kanban Visual Board-এর প্রতিটি পর্যায়ে একসাথে কতটি কাজ চলবে তার সীমা (WIP Limit) নির্ধারণ করে।
**ভুল Option:** ক — Scrum-এর বৈশিষ্ট্য; খ — Kanban-এ নির্ধারিত Role নেই; গ — XP-এর Practice।

---

### Q13. কোন অনুশীলনে সব Automated Test পাস করার পর **কোনো Manual Approval ছাড়াই** পরিবর্তন স্বয়ংক্রিয়ভাবে Production-এ চলে যায়? _(Tricky)_

- ক) Continuous Deployment
- খ) Continuous Delivery
- গ) Continuous Integration
- ঘ) Continuous Testing

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Continuous Deployment-এ Pipeline পাস করলেই Production-এ স্বয়ংক্রিয় Release হয়।
**ভুল Option:** খ — Continuous Delivery-তে Production-এ পাঠাতে Manual Approval লাগে; গ — CI শুধু Merge, Build ও Test নিয়ে; ঘ — এটি কেবল Testing-এর ধারাবাহিকতা।

---

### Q14. নিচের কোনটি Lean Software Development-এর Principle **নয়**? _(Medium)_

- ক) Eliminate Waste
- খ) Maximize Documentation Before Coding
- গ) Amplify Learning
- ঘ) Decide as Late as Possible

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Lean-এর ৭টি Principle: Eliminate Waste, Amplify Learning, Decide as Late as Possible, Deliver as Fast as Possible, Empower the Team, Build Integrity In, See the Whole।
**ভুল Option:** ক, গ, ঘ — তিনটিই Lean Principle।

---

### Q15. নিচের কোনটি একটি **Non-functional Requirement**? _(Easy)_

- ক) ব্যবহারকারী Password Reset করতে পারবে
- খ) System মাসিক Statement তৈরি করবে
- গ) ৯৫% লেনদেনের Response Time ২ সেকেন্ডের মধ্যে হবে
- ঘ) Admin নতুন ব্যবহারকারী যোগ করতে পারবে

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Response Time হলো Performance, একটি Quality Attribute।
**ভুল Option:** ক, খ, ঘ — তিনটিই System-এর নির্দিষ্ট কাজ (Functional)।

---

### Q16. Cost-Benefit Analysis কোন ধরনের Feasibility Study-র অংশ? _(Easy)_

- ক) Technical
- খ) Operational
- গ) Legal
- ঘ) Economic

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** Economic Feasibility-তে খরচ বনাম প্রত্যাশিত লাভ (ROI, Payback Period) যাচাই করা হয়।
**ভুল Option:** ক — প্রযুক্তি ও দক্ষতা যাচাই; খ — কাজের ধারার সাথে খাপ খাওয়া; গ — আইন ও Compliance।

---

### Q17. ব্যবহারকারী নিজে স্পষ্টভাবে বলতে পারেন না এমন **অব্যক্ত (Tacit)** চাহিদা খুঁজে পেতে কোন Technique সবচেয়ে কার্যকর? _(Medium)_

- ক) Observation (Ethnography)
- খ) Questionnaire
- গ) Document Analysis
- ঘ) Brainstorming

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** কাজের পরিবেশে সরাসরি পর্যবেক্ষণ করলে ব্যবহারকারীর অভ্যাস ও অব্যক্ত চাহিদা ধরা পড়ে।
**ভুল Option:** খ — Questionnaire শুধু জানা বিষয়ে উত্তর পায়; গ — বিদ্যমান Document-এর ওপর নির্ভর করে; ঘ — নতুন ধারণা তৈরি করে, লুকানো চাহিদা নয়।

---

### Q18. "System ব্যবহারকারী-বান্ধব (user-friendly) হবে"—এই Requirement সম্পর্কে সঠিক কোনটি? _(Tricky)_

- ক) এটি Functional Requirement এবং সম্পূর্ণ যাচাইযোগ্য
- খ) এটি Non-functional (Usability) Requirement, কিন্তু অস্পষ্ট; পরিমাপযোগ্য করা দরকার
- গ) এটি Domain Requirement
- ঘ) এটি Design Constraint, Requirement নয়

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Usability একটি NFR। "User-friendly" অস্পষ্ট, তাই যাচাইযোগ্য করতে পরিমাপ যোগ করতে হয় (যেমন: নতুন ব্যবহারকারী ১০ মিনিটে ৫টি Task সম্পন্ন করবে)।
**ভুল Option:** ক — Feature নয় বলে Functional নয়; গ — কোনো নির্দিষ্ট Domain-এর বিধি নয়; ঘ — এটি Requirement-ই।

---

### Q19. IEEE 830 অনুযায়ী SRS-এ "Product Perspective" ও "Assumptions and Dependencies" কোন Section-এ থাকে? _(Tricky)_

- ক) Section 1: Introduction
- খ) Section 3: Specific Requirements
- গ) Section 2: Overall Description
- ঘ) Appendices

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Section 2 (Overall Description)-এ Product Perspective, Functions, User Characteristics, Constraints ও Assumptions and Dependencies থাকে।
**ভুল Option:** ক — Purpose, Scope, Definitions, References, Overview থাকে; খ — Interface, Functional, Performance ও Attribute থাকে; ঘ — সহায়ক তথ্য।

---

### Q20. একটি ভালো SRS-এর বৈশিষ্ট্য হিসেবে **গ্রহণযোগ্য নয়** কোনটি? _(Tricky)_

- ক) Unambiguous
- খ) Verifiable
- গ) Traceable
- ঘ) Design ও Implementation-এর বিস্তারিত সিদ্ধান্ত অন্তর্ভুক্ত থাকা

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** SRS বলে "কী" (What)। Design ও Implementation ("কীভাবে") আলাদা Design Document-এর বিষয়।
**ভুল Option:** ক, খ, গ — তিনটিই IEEE 830-এর স্বীকৃত বৈশিষ্ট্য।

---

## 🧾 Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | খ     | 6   | খ     | 11  | গ     | 16  | ঘ     |
| 2   | ঘ     | 7   | ঘ     | 12  | ঘ     | 17  | ক     |
| 3   | ক     | 8   | গ     | 13  | ক     | 18  | খ     |
| 4   | গ     | 9   | খ     | 14  | খ     | 19  | গ     |
| 5   | ক     | 10  | ক     | 15  | গ     | 20  | ঘ     |

**Distribution:** ক = ৫ (Q3, 5, 10, 13, 17) | খ = ৫ (Q1, 6, 9, 14, 18) | গ = ৫ (Q4, 8, 11, 15, 19) | ঘ = ৫ (Q2, 7, 12, 16, 20)

---

_Part 1 সমাপ্ত। পরবর্তী: **Part 2** (Software Design, UML/DFD/ER, Software Testing)।_
