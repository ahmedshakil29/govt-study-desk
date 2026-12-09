# ch09-SE - Part 2

# 🛠️ Software Engineering — Part 2

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Notes**
**এই Part-এ আছে:** Software Design → UML, DFD, ER → Software Testing

> ⚠️ **চিহ্নের অর্থ:** যেখানে বই বা Standard-ভেদে মতভেদ আছে, সেখানে ⚠️ দিয়ে দুই পক্ষই দেখানো হয়েছে।
> 🎯 **Negative marking (০.২৫)** আছে, তাই Trap ও Difference অংশ মনোযোগ দিয়ে পড়ো।

---

## 📑 সূচিপত্র

5. [Software Design](#৫-software-design)
6. [UML, DFD, ER](#৬-uml-dfd-er)
7. [Software Testing](#৭-software-testing)
8. [Quick Revision ও Memory Tricks](#৮-quick-revision-ও-memory-tricks)
9. [Important MCQs (20টি)](#৯-important-mcqs-২০টি)

---

# ৫. Software Design

## ৫.১ Software Design কী?

**Software Design:** SRS (Requirement) থেকে Software-এর **কাঠামো ও বিস্তারিত রূপ** তৈরির ধাপ। SRS বলে **"What"**, Design বলে **"How"**।

| স্তর                                               | কী ঠিক হয়                                             | Output                                 |
| -------------------------------------------------- | ------------------------------------------------------ | -------------------------------------- |
| **High-Level Design (HLD) / Architectural Design** | Module, Architecture, Module-এর সম্পর্ক                | Architecture Diagram, Module Structure |
| **Low-Level Design (LLD) / Detailed Design**       | প্রতিটি Module-এর Algorithm, Data Structure, Interface | Pseudocode, Class/Module Spec          |

**Design-এর ধরন (Pressman):** Data Design, Architectural Design, Interface Design, Component-level Design।

## ৫.২ Design Principles ও Concepts

| Concept                     | অর্থ                                                                                               |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| **Abstraction**             | অপ্রয়োজনীয় বিবরণ লুকিয়ে শুধু প্রয়োজনীয় অংশ দেখানো (Procedural, Data Abstraction)              |
| **Modularity**              | Software-কে স্বাধীন, নামযুক্ত **Module**-এ ভাগ করা                                                 |
| **Information Hiding**      | Module-এর ভেতরের তথ্য (Implementation) বাইরে লুকানো, শুধু Interface প্রকাশ (ধারণাটি **Parnas**-এর) |
| **Encapsulation**           | Data ও তার উপর কাজ করা Method একসাথে বেঁধে রাখা (OOP-এ)                                            |
| **Separation of Concerns**  | আলাদা দায়িত্ব আলাদা অংশে                                                                          |
| **Functional Independence** | **High Cohesion + Low Coupling**                                                                   |
| **Stepwise Refinement**     | উচ্চ স্তরের বিবরণ থেকে ধাপে ধাপে বিস্তারিত করা (Niklaus Wirth)                                     |
| **Refactoring**             | বাহ্যিক আচরণ না বদলে ভেতরের গঠন উন্নত করা                                                          |

### SOLID Principles (OOP Design — Robert C. Martin)

| অক্ষর | Principle             | এক লাইনে                                                                        |
| ----- | --------------------- | ------------------------------------------------------------------------------- |
| **S** | Single Responsibility | একটি Class-এর পরিবর্তনের কারণ **একটিই**                                         |
| **O** | Open/Closed           | Extension-এর জন্য **Open**, Modification-এর জন্য **Closed**                     |
| **L** | Liskov Substitution   | Subclass-কে Superclass-এর জায়গায় বসালে প্রোগ্রাম ঠিক থাকবে                    |
| **I** | Interface Segregation | বড় Interface-এর বদলে **ছোট, নির্দিষ্ট** Interface                              |
| **D** | Dependency Inversion  | High-level Module **Abstraction**-এর উপর নির্ভর করবে, Concrete Class-এর উপর নয় |

অন্যান্য: **DRY** (Don't Repeat Yourself), **KISS** (Keep It Simple, Stupid), **YAGNI** (You Aren't Gonna Need It)।

### Structured Design-এর পরিভাষা: Fan-in ও Fan-out

| শব্দ        | অর্থ                                      | ভালো/খারাপ                                                    |
| ----------- | ----------------------------------------- | ------------------------------------------------------------- |
| **Fan-in**  | কতগুলো Module একটি Module-কে **Call** করে | **বেশি Fan-in = ভালো** (Reuse বেশি)                           |
| **Fan-out** | একটি Module কতগুলো Module-কে **Call** করে | **বেশি Fan-out = খারাপ** (জটিলতা বেশি); আদর্শ সাধারণত ৭ বা কম |

## ৫.৩ Coupling (Module-গুলোর মধ্যে নির্ভরতা)

**Coupling:** দুটি Module-এর মধ্যে **আন্তঃনির্ভরতার মাত্রা**। লক্ষ্য: **Low Coupling**।

### Coupling-এর ধরন (ভালো থেকে খারাপ)

```
 ভালো (Low) ────────────────────────────────► খারাপ (High)
 Data → Stamp → Control → External → Common → Content
```

| Coupling                    | ব্যাখ্যা                                                                           | উদাহরণ                                               |
| --------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Data** (সবচেয়ে ভালো)     | শুধু প্রয়োজনীয় সাধারণ Data (Parameter) পাস করে                                   | `calcInterest(balance, rate)`                        |
| **Stamp (Data-structure)**  | পুরো Record/Structure পাস করা হয়, কিন্তু Callee এর শুধু অংশ ব্যবহার করে           | পুরো `Customer` Object পাস, কিন্তু শুধু `name` দরকার |
| **Control**                 | একটি Module **Control Flag** পাঠিয়ে অন্য Module-এর **Logic নিয়ন্ত্রণ** করে       | `process(data, flag)` — flag দেখে ভিন্ন কাজ হয়      |
| **External**                | Module-গুলো বাইরে থেকে আরোপিত **Format, Protocol বা Device Interface** ভাগ করে     | নির্দিষ্ট File Format, Communication Protocol        |
| **Common**                  | Module-গুলো **Global Data** ভাগ করে                                                | Global Variable                                      |
| **Content** (সবচেয়ে খারাপ) | একটি Module অন্যটির **ভেতরের Data/Code সরাসরি পড়ে বা বদলায়** (বা ভেতরে Jump করে) | Assembly-তে অন্য Module-এর ভেতরে Branch              |

⚠️ **মতভেদ:** Data → Stamp → Control → Common → Content ক্রমে সব বইয়ে মিল আছে। কিন্তু **External Coupling**-এর অবস্থান বইভেদে ভিন্ন (কোনো বইয়ে Control ও Common-এর মাঝে, কোনো বইয়ে ভিন্ন তালিকায়)। MCQ-তে সাধারণত Content (সবচেয়ে খারাপ) ও Data (সবচেয়ে ভালো) জিজ্ঞেস করা হয়।

## ৫.৪ Cohesion (Module-এর ভেতরের সম্পর্ক)

**Cohesion:** একটি Module-এর **ভেতরের উপাদানগুলো কতটা ঘনিষ্ঠভাবে সম্পর্কিত**। লক্ষ্য: **High Cohesion**।

### Cohesion-এর ধরন (খারাপ থেকে ভালো)

```
 খারাপ (Low) ───────────────────────────────────────► ভালো (High)
 Coincidental → Logical → Temporal → Procedural → Communicational → Sequential → Functional
```

| Cohesion                         | ব্যাখ্যা                                                 | উদাহরণ                                                                |
| -------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------- |
| **Coincidental** (সবচেয়ে খারাপ) | অসম্পর্কিত কাজ এলোমেলোভাবে একসাথে                        | একটি `Utility` Module-এ সম্পর্কহীন নানা Function                      |
| **Logical**                      | যুক্তিগতভাবে একই ধরনের কাজ; Flag দিয়ে বাছাই             | সব Input/Output Routine একসাথে                                        |
| **Temporal**                     | একই **সময়ে** চালাতে হয় এমন কাজ                         | Program শুরুর Initialization (Variable Init, File Open, Screen Clear) |
| **Procedural**                   | নির্দিষ্ট **ক্রমে** চলে, কিন্তু Data-র সম্পর্ক জরুরি নয় | Login Check → Permission Check → Menu Show                            |
| **Communicational**              | একই **Input/Output Data**-র উপর কাজ করে                  | একই Customer Record থেকে Name প্রিন্ট ও Address আপডেট                 |
| **Sequential**                   | একটির **Output পরেরটির Input**                           | Read → Validate → Format                                              |
| **Functional** (সবচেয়ে ভালো)    | সব উপাদান মিলে **একটি সুনির্দিষ্ট কাজ** করে              | `computeSquareRoot()`                                                 |

**Mnemonic:** _"**C**ats **L**ove **T**o **P**lay, **C**hase **S**illy **F**ish"_ = Coincidental, Logical, Temporal, Procedural, Communicational, Sequential, Functional।

### Coupling বনাম Cohesion

| বিষয়          | Coupling                           | Cohesion                           |
| -------------- | ---------------------------------- | ---------------------------------- |
| সম্পর্ক কোথায় | **Module-এর মধ্যে (Inter-module)** | **Module-এর ভেতরে (Intra-module)** |
| লক্ষ্য         | **Low**                            | **High**                           |
| সবচেয়ে ভালো   | Data Coupling                      | Functional Cohesion                |
| সবচেয়ে খারাপ  | Content Coupling                   | Coincidental Cohesion              |

## ৫.৫ Architectural Patterns / Styles

**Software Architecture:** System-এর প্রধান Component, তাদের সম্পর্ক ও নীতির সমষ্টি।

| Pattern                      | ধারণা                                                                                                          | উদাহরণ                                 | সুবিধা                           | অসুবিধা                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------- | -------------------------------- | -------------------------------------------------- |
| **Layered**                  | উপর-নিচ স্তরে ভাগ; প্রতিটি স্তর শুধু নিচের স্তর ব্যবহার করে (Presentation → Business → Data Access → Database) | OSI Model, 3-tier Banking App          | সহজ বোঝা, স্তর আলাদা বদলানো যায় | Performance কমতে পারে, কিছু স্তর অনর্থক            |
| **Client-Server**            | Server সেবা দেয়, Client অনুরোধ পাঠায়                                                                         | Web, ATM-Bank Server, Email            | কেন্দ্রীয় নিয়ন্ত্রণ            | Server ব্যর্থ হলে সমস্যা (Single point of failure) |
| **MVC**                      | **Model** (Data ও Business Logic), **View** (UI), **Controller** (Input নিয়ে Model ও View-কে সমন্বয়)         | Web Framework (Django, Spring MVC)     | UI ও Logic আলাদা                 | ছোট App-এ জটিল                                     |
| **Pipe-and-Filter**          | Data একটি Filter থেকে পরের Filter-এ Pipe দিয়ে যায়                                                            | Unix Pipe, Compiler (Lexer→Parser→...) | Reuse সহজ                        | Interactive System-এ অনুপযুক্ত                     |
| **Repository (Shared Data)** | সব Component একটি কেন্দ্রীয় Data Store ব্যবহার করে                                                            | Database-কেন্দ্রিক IDE, Blackboard     | Data ভাগাভাগি সহজ                | Repository-ই Bottleneck                            |
| **Event-driven**             | Event ঘটলে Handler চলে (Publish-Subscribe)                                                                     | GUI, Payment Notification, MFS Alert   | নমনীয়, Loose coupling           | Debug কঠিন                                         |
| **Microservices**            | ছোট ছোট স্বাধীন Service, প্রতিটির নিজস্ব Deployment                                                            | বড় E-commerce, আধুনিক Fintech         | স্বাধীন Deployment ও Scaling     | জটিল Management, Network Overhead                  |
| **SOA**                      | Service-ভিত্তিক, সাধারণত ESB (Enterprise Service Bus) দিয়ে সংযুক্ত                                            | Enterprise Integration                 | Reuse, Interoperability          | Microservices-এর চেয়ে ভারী                        |
| **Peer-to-Peer**             | সব Node সমান; একসাথে Client ও Server                                                                           | BitTorrent                             | কেন্দ্রীয় Server নেই            | নিরাপত্তা ও Consistency কঠিন                       |

### Monolithic বনাম Microservices

| বিষয়           | Monolithic           | Microservices                  |
| --------------- | -------------------- | ------------------------------ |
| Deployment      | সম্পূর্ণ একসাথে      | প্রতিটি Service আলাদা          |
| Scaling         | পুরো App Scale       | নির্দিষ্ট Service Scale        |
| প্রযুক্তি       | সাধারণত একই          | Service-ভিত্তিক ভিন্ন হতে পারে |
| জটিলতা          | শুরুতে কম, পরে বাড়ে | শুরুতেই বেশি                   |
| Fault Isolation | কম                   | বেশি                           |

> 🏦 **Banking প্রেক্ষাপট (সাধারণ পর্যবেক্ষণ):** ATM–Bank Server **Client-Server**। Core Banking-এ সাধারণত **Layered**, আর আধুনিক Fintech/MFS-এ **Microservices ও Event-driven** জনপ্রিয়।

## ৫.৬ Design Patterns (Basics)

**Design Pattern:** বারবার ঘটা Design সমস্যার **পরীক্ষিত, পুনর্ব্যবহারযোগ্য সমাধান**।

**GoF (Gang of Four):** **Gamma, Helm, Johnson, Vlissides** — ১৯৯৪ সালের বই _"Design Patterns: Elements of Reusable Object-Oriented Software"_। মোট **২৩টি Pattern**: **৫ Creational + ৭ Structural + ১১ Behavioral**।

| শ্রেণি              | উদ্দেশ্য                           | Patterns                                                                                                                                |
| ------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Creational** (৫)  | Object **তৈরির** পদ্ধতি            | **Singleton**, **Factory Method**, **Abstract Factory**, **Builder**, **Prototype**                                                     |
| **Structural** (৭)  | Class/Object-এর **গঠন ও সংযুক্তি** | **Adapter**, Bridge, Composite, **Decorator**, **Facade**, Flyweight, **Proxy**                                                         |
| **Behavioral** (১১) | Object-দের **আচরণ ও যোগাযোগ**      | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, **Observer**, State, **Strategy**, Template Method, Visitor |

### গুরুত্বপূর্ণ Pattern-এর পরিচয়

| Pattern              | এক লাইনে                                                                            | উদাহরণ                                           |
| -------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------ |
| **Singleton**        | Class-এর **একটিমাত্র Instance** এবং Global Access                                   | Database Connection, Logger, Configuration       |
| **Factory Method**   | Object তৈরির দায়িত্ব Subclass বা Factory-র হাতে, Client সঠিক Class জানে না         | `PaymentFactory.create("bKash")`                 |
| **Abstract Factory** | সম্পর্কিত Object-এর **পরিবার** তৈরির Interface                                      | UI Theme Family (Windows/Mac)                    |
| **Builder**          | জটিল Object ধাপে ধাপে তৈরি                                                          | `new Report().addHeader().addBody().build()`     |
| **Prototype**        | বিদ্যমান Object **Clone** করে নতুন Object                                           | Object Copy                                      |
| **Adapter**          | **অসামঞ্জস্যপূর্ণ Interface-কে** সামঞ্জস্যপূর্ণ করা (Wrapper)                       | পুরনো Payment API-কে নতুন Interface-এ মানানো     |
| **Decorator**        | Object-এ **গতিশীলভাবে নতুন আচরণ** যোগ করা                                           | Stream-এ Buffering/Compression                   |
| **Facade**           | জটিল Subsystem-এর জন্য **সরল Interface**                                            | একটি `placeOrder()` যা ভেতরে অনেক Service চালায় |
| **Proxy**            | অন্য Object-এর **প্রতিনিধি/Surrogate** (Access Control, Lazy Load)                  | Remote Proxy, Virtual Proxy                      |
| **Observer**         | **এক-থেকে-অনেক** নির্ভরতা: Subject বদলালে সব Observer-কে জানানো (Publish-Subscribe) | Event Listener, Notification, Stock Ticker       |
| **Strategy**         | একাধিক **বদলযোগ্য Algorithm**-এর পরিবার, Runtime-এ বাছাই                            | বিভিন্ন Sorting/Payment পদ্ধতি                   |
| **State**            | Object-এর অবস্থা বদলালে আচরণ বদলায়                                                 | ATM-এর অবস্থা (Idle, CardInserted, ...)          |
| **Iterator**         | Collection-এর ভেতরের গঠন না জানিয়ে উপাদানের উপর ক্রমান্বয়ে চলা                    | `for-each`                                       |
| **Template Method**  | Algorithm-এর কাঠামো Superclass-এ, ধাপ Subclass-এ                                    | Framework Hook                                   |

**Singleton-এর সরল কাঠামো (Java):**

```java
public class Singleton {
    private static Singleton instance;      // একমাত্র Instance
    private Singleton() {}                   // Private Constructor
    public static Singleton getInstance() {  // Global Access Point
        if (instance == null) instance = new Singleton();
        return instance;
    }
}
```

> **Architectural Pattern বনাম Design Pattern:** Architectural Pattern (MVC, Layered, Microservices) **পুরো System-এর** কাঠামো; Design Pattern (Singleton, Observer) **Class/Object স্তরের** সমাধান।

## ⚠️ ৫.৭ Common Confusions ও Exam Traps (Subtopic 5)

- ❌ "Content Coupling ভালো" → ✅ **সবচেয়ে খারাপ**; **Data Coupling সবচেয়ে ভালো**।
- ❌ "Coupling ও Cohesion দুটোই কম থাকা ভালো" → ✅ **Coupling কম**, **Cohesion বেশি** ভালো।
- ❌ "Coincidental Cohesion সবচেয়ে ভালো" → ✅ **সবচেয়ে খারাপ**; **Functional সবচেয়ে ভালো**।
- ❌ "Logical Cohesion = Temporal" → ✅ Logical = একই ধরনের কাজ (Flag দিয়ে বাছাই); Temporal = একই সময়ে চলা কাজ।
- ❌ "Stamp Coupling = Data Coupling" → ✅ Stamp-এ **পুরো Structure** পাস হয়, কিন্তু Callee অংশ ব্যবহার করে।
- ❌ "Control Coupling-এ Data পাস হয়" → ✅ **Control Flag** পাস হয় যা Callee-র Logic নিয়ন্ত্রণ করে।
- ❌ "বেশি Fan-out ভালো" → ✅ বেশি Fan-out = বেশি জটিলতা; **বেশি Fan-in** = ভালো Reuse।
- ❌ "Singleton একটি Behavioral Pattern" → ✅ **Creational**।
- ❌ "Adapter Creational" → ✅ **Structural**।
- ❌ "Observer Structural" → ✅ **Behavioral**।
- ❌ "MVC-তে Model Input নেয়" → ✅ Input নেয় **Controller**; Model Data ও Logic রাখে।
- ❌ "GoF Pattern ২৩টি, সবই Architectural" → ✅ GoF Pattern সব **Design (Object-oriented)** Pattern।

---

# ৬. UML, DFD, ER

## ৬.১ UML (Unified Modeling Language)

**UML:** Software System-এর **Visualize, Specify, Construct ও Document** করার মানসম্মত **Modeling ভাষা**। এটি Programming Language নয়।

- **নির্মাতা:** **Grady Booch, Ivar Jacobson, James Rumbaugh** ("Three Amigos")
- **Standard:** **OMG (Object Management Group)** দ্বারা গৃহীত (১৯৯৭)
- UML ২.x-এ **Structural** ও **Behavioral** দুই শ্রেণিতে Diagram

⚠️ **মতভেদ (Diagram-এর সংখ্যা):** UML **২.x-এ ১৪টি** Diagram (৭ Structural + ৭ Behavioral)। কিছু পুরনো বইয়ে UML ১.x-এ **৯টি** বা ২.০-তে **১৩টি** বলা হয়। প্রশ্নে সংখ্যা এলে বইয়ের সংস্করণ দেখো।

### Structural বনাম Behavioral

| শ্রেণি                              | কী দেখায়                 | Diagram                                                                                                                             |
| ----------------------------------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Structural** (**কাঠামো**, Static) | System-এর **স্থির গঠন**   | **Class**, Object, **Component**, Composite Structure, Package, **Deployment**, Profile                                             |
| **Behavioral** (**আচরণ**, Dynamic)  | System-এর **গতিশীল আচরণ** | **Use Case**, **Activity**, **State Machine**, ও **Interaction Diagram:** **Sequence**, Communication, Interaction Overview, Timing |

> **Interaction Diagram** আলাদা শ্রেণি নয়; এগুলো **Behavioral**-এর উপশ্রেণি।

## ৬.২ Use Case Diagram

**উদ্দেশ্য:** System-এর **কার্যকারিতা ব্যবহারকারীর দৃষ্টিকোণ** থেকে দেখানো (Requirement Analysis-এ ব্যবহৃত)।

| উপাদান              | প্রতীক         | অর্থ                                            |
| ------------------- | -------------- | ----------------------------------------------- |
| **Actor**           | Stick figure   | System-এর **বাইরের** ব্যবহারকারী বা অন্য System |
| **Use Case**        | Oval (উপবৃত্ত) | System-এর একটি সেবা/কাজ                         |
| **System Boundary** | Rectangle      | System-এর সীমানা (Use Case ভেতরে, Actor বাইরে)  |
| **Association**     | সরল রেখা       | Actor ও Use Case-এর সম্পর্ক                     |

### Use Case সম্পর্ক: Include বনাম Extend

| বিষয়     | `<<include>>`                                  | `<<extend>>`                                    |
| --------- | ---------------------------------------------- | ----------------------------------------------- |
| অর্থ      | Base Use Case-এর **আবশ্যিক** অংশ               | Base Use Case-এর **ঐচ্ছিক/শর্তাধীন** সম্প্রসারণ |
| কখন চলে   | **সবসময়**                                     | শুধু নির্দিষ্ট **শর্তে**                        |
| তীরের দিক | **Base → Included**                            | **Extension → Base**                            |
| উদাহরণ    | `Withdraw Cash` **include** `Authenticate PIN` | `Print Receipt` **extend** `Withdraw Cash`      |
| রেখার ধরন | Dashed Arrow                                   | Dashed Arrow                                    |

**Generalization:** Actor বা Use Case-এর মধ্যে "is-a" (যেমন `Savings Customer` ও `Customer`)।

## ৬.৩ Class Diagram

**উদ্দেশ্য:** System-এর **Class, তাদের Attribute, Operation ও সম্পর্ক** দেখানো। OOP Design-এর মূল Diagram।

**Class-এর তিনটি অংশ:** ১) **Name**, ২) **Attributes**, ৩) **Operations (Methods)**।

**Visibility চিহ্ন:** `+` Public, `-` Private, `#` Protected, `~` Package।

```mermaid
classDiagram
    class Account {
        -balance: double
        +deposit(amount)
        +withdraw(amount)
    }
    class SavingsAccount
    class Customer
    Account <|-- SavingsAccount
    Customer "1" --> "*" Account : owns
```

### Class Diagram-এর সম্পর্ক

| সম্পর্ক                          | প্রতীক                           | অর্থ                                                   | উদাহরণ                            |
| -------------------------------- | -------------------------------- | ------------------------------------------------------ | --------------------------------- |
| **Association**                  | সরল রেখা                         | সাধারণ সংযোগ ("uses/knows")                            | Customer — Account                |
| **Aggregation**                  | **ফাঁপা (Hollow) হীরা**          | "has-a" **দুর্বল**; Part আলাদাভাবে **টিকে থাকতে পারে** | Department ◇— Professor           |
| **Composition**                  | **ভরাট (Filled) হীরা**           | "part-of" **শক্তিশালী**; Whole মুছলে Part-ও মুছে যায়  | Order ◆— OrderLine; House ◆— Room |
| **Inheritance / Generalization** | **ফাঁপা ত্রিভুজ** সহ রেখা        | "is-a"                                                 | SavingsAccount → Account          |
| **Realization**                  | ফাঁপা ত্রিভুজ সহ **Dashed** রেখা | Class একটি Interface বাস্তবায়ন করে                    | Class → Interface                 |
| **Dependency**                   | **Dashed** তীর                   | একটি Class অস্থায়ীভাবে অন্যটি ব্যবহার করে             | Controller ┈> Service             |

**Multiplicity:** `1`, `0..1`, `*` (শূন্য বা বেশি), `1..*` (এক বা বেশি)।

### Aggregation বনাম Composition

| বিষয়            | Aggregation      | Composition                |
| ---------------- | ---------------- | -------------------------- |
| শক্তি            | দুর্বল           | **শক্তিশালী**              |
| Part-এর অস্তিত্ব | **স্বাধীন**      | Whole-এর উপর **নির্ভরশীল** |
| Lifecycle        | আলাদা            | **একসাথে**                 |
| প্রতীক           | **ফাঁপা** হীরা ◇ | **ভরাট** হীরা ◆            |
| উদাহরণ           | Library ও Book   | Order ও OrderLine          |

## ৬.৪ Sequence Diagram

**উদ্দেশ্য:** **Object-দের মধ্যে Message-এর আদান-প্রদান সময়ের ক্রম অনুযায়ী** দেখানো (Interaction Diagram)।

- **Lifeline:** উপর থেকে নিচে বিস্তৃত Dashed রেখা (Object-এর জীবনকাল)
- **Time:** উপর থেকে **নিচে** প্রবাহিত
- **Activation Bar:** Object যখন সক্রিয় থাকে
- **Message:** **Synchronous** (ভরাট তীর), **Asynchronous** (খোলা তীর), **Return** (Dashed তীর), **Self-message**
- **Combined Fragment:** `alt` (if-else), `opt` (ঐচ্ছিক), `loop`, `par` (সমান্তরাল)

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as ATM
    participant B as Bank Server
    C->>A: Insert Card, Enter PIN
    A->>B: Verify PIN
    B-->>A: PIN Valid
    C->>A: Withdraw 5000
    A->>B: Debit Account
    B-->>A: Success
    A-->>C: Cash + Receipt
```

## ৬.৫ Activity Diagram

**উদ্দেশ্য:** **Workflow বা Business Process**-এর ধাপ ও প্রবাহ দেখানো। Flowchart-এর মতো, তবে **সমান্তরাল (Concurrent)** কাজ দেখানো যায়।

| উপাদান                   | অর্থ                                          |
| ------------------------ | --------------------------------------------- |
| **Initial Node**         | ভরাট বৃত্ত (শুরু)                             |
| **Final Node**           | বৃত্তের ভেতরে ভরাট বৃত্ত (শেষ)                |
| **Action/Activity**      | গোলাকার কোণযুক্ত আয়তক্ষেত্র                  |
| **Decision / Merge**     | হীরা (শর্ত অনুযায়ী শাখা / শাখা একত্রীকরণ)    |
| **Fork / Join**          | মোটা বার (সমান্তরাল কাজ শুরু / শেষ)           |
| **Swimlane (Partition)** | কোন Actor/বিভাগ কাজটি করে তা আলাদা করে দেখায় |

## ৬.৬ State (State Machine) Diagram

**উদ্দেশ্য:** **একটি Object-এর জীবনকালে বিভিন্ন State ও State-এর মধ্যে Transition** দেখানো।

- **State:** গোলাকার কোণযুক্ত আয়তক্ষেত্র
- **Transition:** তীর, লেবেল: `Event [Guard] / Action`
- **Initial/Final State:** Activity Diagram-এর মতো প্রতীক

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Paid: payment received
    Paid --> Shipped: dispatch
    Shipped --> Delivered: delivered
    New --> Cancelled: cancel
    Delivered --> [*]
    Cancelled --> [*]
```

> **Activity বনাম State:** Activity Diagram **কাজের ধাপের প্রবাহ** দেখায়; State Diagram **একটি Object-এর অবস্থার পরিবর্তন** দেখায়।

## ৬.৭ Component ও Deployment Diagram

| বিষয়      | Component Diagram                                                                       | Deployment Diagram                                           |
| ---------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| শ্রেণি     | Structural                                                                              | Structural                                                   |
| কী দেখায়  | Software-এর **Component (মডিউল, Library, Executable)** ও তাদের **Interface ও নির্ভরতা** | Software **Artifact কোন Hardware Node-এ** চলে                |
| Interface  | **Provided** (Lollipop ○—), **Required** (Socket ⊂—)                                    | Communication Path (Node-এর সংযোগ)                           |
| মূল উপাদান | Component, Interface, Port, Dependency                                                  | **Node** (Server, Device), Artifact, Communication Path      |
| ব্যবহার    | Software-এর **Logical/Modular** কাঠামো                                                  | **Physical** স্থাপন (Web Server, App Server, DB Server, ATM) |

**Object Diagram:** Class Diagram-এর **একটি নির্দিষ্ট মুহূর্তের Snapshot** (Instance ও Link)।
**Package Diagram:** Class/Component-কে Package-এ গ্রুপ করে নির্ভরতা দেখায়।

## ৬.৮ DFD (Data Flow Diagram)

**DFD:** System-এর ভেতরে **Data কীভাবে প্রবাহিত ও রূপান্তরিত** হয় তা দেখায়। এটি **Process ও Data-র প্রবাহ**-কেন্দ্রিক (Structured Analysis; উদ্ভাবনে **Tom DeMarco, Gane & Sarson**)।

### DFD-এর চার প্রতীক

| উপাদান              | Yourdon–DeMarco     | Gane–Sarson                  | অর্থ                                          |
| ------------------- | ------------------- | ---------------------------- | --------------------------------------------- |
| **Process**         | বৃত্ত (Circle)      | গোলাকার কোণযুক্ত আয়তক্ষেত্র | Data রূপান্তর                                 |
| **Data Flow**       | তীর                 | তীর                          | Data-র প্রবাহ (লেবেলসহ)                       |
| **Data Store**      | দুটি সমান্তরাল রেখা | খোলা-প্রান্ত আয়তক্ষেত্র     | Data সংরক্ষণ (Database, File)                 |
| **External Entity** | আয়তক্ষেত্র         | আয়তক্ষেত্র                  | System-এর বাইরের Source/Sink (Customer, Bank) |

### DFD-এর Level

| Level           | নাম                 | বৈশিষ্ট্য                                                                           |
| --------------- | ------------------- | ----------------------------------------------------------------------------------- |
| **Level 0**     | **Context Diagram** | **পুরো System একটি Process**; External Entity ও Data Flow; **Data Store দেখায় না** |
| **Level 1**     | —                   | প্রধান Process-গুলো ও **Data Store** দেখায়                                         |
| **Level 2, 3…** | —                   | Level 1-এর Process আরও ভেঙে বিস্তারিত                                               |

```mermaid
flowchart LR
    C[Customer] -->|Card, PIN, Request| P((ATM System))
    P -->|Cash, Receipt| C
    P <-->|Account Query and Update| B[Bank Server]
```

### DFD-এর নিয়ম ও Balancing

- **Balancing:** Parent Process-এর **Input/Output** এবং তার ভাঙা Child DFD-এর **Input/Output** **মিলতে হবে**।
- Process-এর কমপক্ষে **একটি Input ও একটি Output** থাকতে হবে।
- **দুটি External Entity-র মধ্যে সরাসরি Data Flow নেই**।
- **দুটি Data Store-এর মধ্যে সরাসরি Flow নেই**; External Entity ও Data Store-এর মধ্যে সরাসরি Flow নেই (Process দিয়ে যেতে হবে)।
- DFD-তে **Control Flow, Decision ও Loop দেখানো হয় না**।

**সাধারণ ত্রুটি:**

| ত্রুটি                               | অর্থ                                 |
| ------------------------------------ | ------------------------------------ |
| **Black Hole**                       | Process-এ শুধু Input আছে, Output নেই |
| **Miracle (Spontaneous Generation)** | Process-এ শুধু Output আছে, Input নেই |
| **Gray Hole**                        | Output তৈরির জন্য Input যথেষ্ট নয়   |

### DFD বনাম Flowchart

| বিষয়         | DFD                          | Flowchart                                     |
| ------------- | ---------------------------- | --------------------------------------------- |
| কী দেখায়     | **Data-র প্রবাহ**            | **Control/Logic-এর প্রবাহ** (ধাপ ও সিদ্ধান্ত) |
| Decision/Loop | **নেই**                      | **আছে**                                       |
| Level         | Hierarchical (Level 0, 1, 2) | সাধারণত এক স্তর                               |
| ব্যবহার       | Analysis (System কী করে)     | Algorithm/Program Logic                       |
| সময়ক্রম      | স্পষ্ট নয়                   | ধাপের ক্রম স্পষ্ট                             |

## ৬.৯ ER Diagram (Entity-Relationship)

**ER Diagram:** **Peter Chen, ১৯৭৬** — Database-এর **Entity, তাদের Attribute ও সম্পর্ক** দেখায়। এটি **Data-কেন্দ্রিক** (Database Design-এর ধারণাগত স্তর)।

### ER Diagram-এর উপাদান

| উপাদান                       | প্রতীক (Chen Notation)           | অর্থ                                                 |
| ---------------------------- | -------------------------------- | ---------------------------------------------------- |
| **Entity**                   | আয়তক্ষেত্র                      | বাস্তব বস্তু/ধারণা (Student, Account)                |
| **Weak Entity**              | **দ্বিগুণ (Double) আয়তক্ষেত্র** | নিজস্ব Primary Key নেই; Owner Entity-র উপর নির্ভরশীল |
| **Attribute**                | উপবৃত্ত (Ellipse)                | Entity-র বৈশিষ্ট্য                                   |
| **Key Attribute**            | উপবৃত্ত, নামে **Underline**      | Primary Key                                          |
| **Multivalued Attribute**    | **দ্বিগুণ উপবৃত্ত**              | একাধিক মান (Phone Number)                            |
| **Derived Attribute**        | **Dashed উপবৃত্ত**               | অন্য Attribute থেকে গণনা (Age ← DOB)                 |
| **Composite Attribute**      | উপবৃত্ত থেকে আরও উপবৃত্ত         | ভাগ করা যায় (Name → First, Last)                    |
| **Relationship**             | **হীরা (Diamond)**               | Entity-দের সম্পর্ক                                   |
| **Identifying Relationship** | **দ্বিগুণ হীরা**                 | Weak Entity ও তার Owner-এর সম্পর্ক                   |

### Cardinality ও Participation

| Cardinality | অর্থ              | উদাহরণ             |
| ----------- | ----------------- | ------------------ |
| **1:1**     | এক-এর সাথে এক     | Person — Passport  |
| **1:N**     | এক-এর সাথে অনেক   | Customer — Account |
| **M:N**     | অনেক-এর সাথে অনেক | Student — Course   |

| Participation | অর্থ                                                | চিহ্ন            |
| ------------- | --------------------------------------------------- | ---------------- |
| **Total**     | প্রতিটি Entity Instance সম্পর্কে অংশ নিতে **বাধ্য** | **দ্বিগুণ রেখা** |
| **Partial**   | অংশ নেওয়া **ঐচ্ছিক**                               | **একক রেখা**     |

### Weak Entity

- নিজস্ব **Primary Key নেই**
- **Owner (Strong) Entity-র Key + Partial Key (Discriminator)** মিলিয়ে চেনা যায়
- Owner ছাড়া অস্তিত্ব নেই; Identifying Relationship থাকে
- উদাহরণ: **Dependent** (Employee-র নির্ভরশীল সদস্য), **Loan Payment** (Loan-এর কিস্তি)

### ER → Relational Mapping (সংক্ষেপে)

| ER উপাদান             | Relation-এ রূপান্তর                                                   |
| --------------------- | --------------------------------------------------------------------- |
| Strong Entity         | একটি Table; Key = Primary Key                                         |
| **1:N** Relationship  | **N-পাশের Table-এ Foreign Key**                                       |
| **M:N** Relationship  | **আলাদা Junction Table**, দুই Entity-র Primary Key মিলে Composite Key |
| **Weak Entity**       | Table-এর PK = **Owner-এর PK + Partial Key**                           |
| Multivalued Attribute | আলাদা Table                                                           |

```mermaid
erDiagram
    CUSTOMER ||--o{ ACCOUNT : owns
    BRANCH ||--o{ ACCOUNT : holds
    ACCOUNT ||--o{ TRANSACTION : has
```

**EER (Enhanced ER):** Specialization, Generalization, Aggregation যোগ করে।

### তুলনা: ER বনাম DFD বনাম Class Diagram

| বিষয়           | ER Diagram              | DFD                         | Class Diagram (UML)    |
| --------------- | ----------------------- | --------------------------- | ---------------------- |
| ফোকাস           | **Data গঠন** (Database) | **Data-র প্রবাহ** (Process) | **Class ও আচরণ** (OOP) |
| Behavior/Method | নেই                     | Process আছে                 | **Operation আছে**      |
| ব্যবহার         | Database Design         | Structured Analysis         | OO Analysis/Design     |

## ⚠️ ৬.১০ Common Confusions ও Exam Traps (Subtopic 6)

- ❌ "Aggregation ও Composition একই" → ✅ Composition-এ **Whole মুছলে Part-ও মুছে যায়** (ভরাট হীরা); Aggregation-এ Part টিকে থাকে (ফাঁপা হীরা)।
- ❌ "`<<include>>` ঐচ্ছিক" → ✅ **include = আবশ্যিক**, **extend = ঐচ্ছিক/শর্তাধীন**।
- ❌ "Extend-এর তীর Base থেকে Extension-এ" → ✅ **Extension থেকে Base-এ**।
- ❌ "Sequence Diagram Class-এর গঠন দেখায়" → ✅ গঠন দেখায় **Class Diagram**; Sequence দেখায় **Message-এর সময়ক্রম**।
- ❌ "Component ও Deployment একই" → ✅ Component = **Software মডিউল**; Deployment = **Hardware Node-এ স্থাপন**।
- ❌ "Activity Diagram একটি Object-এর অবস্থা দেখায়" → ✅ সেটা **State Diagram**।
- ❌ "Use Case Diagram Structural" → ✅ **Behavioral**।
- ❌ "Context Diagram-এ Data Store থাকে" → ✅ **থাকে না**; পুরো System **একটি Process**।
- ❌ "DFD-তে Decision/Loop দেখানো যায়" → ✅ **যায় না** (Flowchart-এ যায়)।
- ❌ "Weak Entity-র নিজস্ব Primary Key আছে" → ✅ **নেই**; Owner-এর Key + Partial Key।
- ❌ "Multivalued = Derived Attribute" → ✅ Multivalued = **দ্বিগুণ উপবৃত্ত**; Derived = **Dashed উপবৃত্ত**।
- ❌ "ER Diagram Process দেখায়" → ✅ ER দেখায় **Data গঠন**, Process দেখায় **DFD**।

---

# ৭. Software Testing

## ৭.১ মৌলিক ধারণা

**Software Testing:** Program-কে **ত্রুটি খুঁজে বের করার উদ্দেশ্যে** চালানো ও মূল্যায়ন করার প্রক্রিয়া (Myers-এর ধারণা)।

### Error, Fault, Failure

```
  Error (Mistake)  ──►  Fault (Defect/Bug)  ──►  Failure
  মানুষের ভুল           Code/Design-এর ত্রুটি     Runtime-এ প্রত্যাশিত আচরণ থেকে বিচ্যুতি
```

| শব্দ                     | অর্থ                                                            |
| ------------------------ | --------------------------------------------------------------- |
| **Error (Mistake)**      | Developer-এর **মানবিক ভুল**                                     |
| **Fault / Defect / Bug** | Error-এর ফলে **Code বা Design-এ থাকা ত্রুটি**                   |
| **Failure**              | Fault-এর কারণে **চলার সময় ঘটা বিচ্যুতি** (ব্যবহারকারী যা দেখে) |

> **মনে রাখো:** Error → Fault → Failure। সব Fault Failure ঘটায় না (যদি সেই Code না চলে)।

### Testing বনাম Debugging

| Testing                  | Debugging                      |
| ------------------------ | ------------------------------ |
| ত্রুটি **খুঁজে বের করা** | ত্রুটির কারণ **খুঁজে ঠিক করা** |
| Tester করে               | Developer করে                  |
| পরিকল্পিত ও ক্রমিক       | Testing-এর পরের কাজ            |

### Verification বনাম Validation

| বিষয়      | **Verification**                                | **Validation**                                      |
| ---------- | ----------------------------------------------- | --------------------------------------------------- |
| মূল প্রশ্ন | **"Are we building the product right?"**        | **"Are we building the right product?"**            |
| উদ্দেশ্য   | Product **Specification মেনে** তৈরি হচ্ছে কি না | Product **ব্যবহারকারীর আসল চাহিদা** পূরণ করছে কি না |
| ধরন        | **Static** (Code না চালিয়ে)                    | **Dynamic** (Code চালিয়ে)                          |
| কার্যক্রম  | Review, Inspection, Walkthrough                 | Testing (Unit, System, Acceptance)                  |
| সময়       | Development চলাকালীন                            | সাধারণত Development-এর শেষ ধাপে                     |

### Testing-এর ৭ নীতি (ISTQB)

1. Testing **ত্রুটির উপস্থিতি** দেখায়, **অনুপস্থিতি** নয়
2. **Exhaustive Testing অসম্ভব**
3. **Early Testing** (শুরুতেই Testing)
4. **Defect Clustering** (বেশিরভাগ ত্রুটি অল্প কিছু Module-এ; Pareto ৮০/২০)
5. **Pesticide Paradox** (একই Test বারবার চালালে নতুন ত্রুটি ধরা পড়ে না; Test আপডেট করতে হয়)
6. Testing **Context-নির্ভর**
7. **Absence-of-errors Fallacy** (ত্রুটিহীন System-ও ব্যবহারকারীর চাহিদা না মেটালে অকেজো)

## ৭.২ Testing-এর Level

```
Unit ─► Integration ─► System ─► Acceptance
(Module)  (Interface)   (পুরো System)  (Customer/User)
```

| Level                        | কী Test হয়                                                     | কে করে                 | সাধারণ ধরন                          |
| ---------------------------- | --------------------------------------------------------------- | ---------------------- | ----------------------------------- |
| **Unit Testing**             | একক Module/Function/Class                                       | **Developer**          | সাধারণত **White Box** (Tool: JUnit) |
| **Integration Testing**      | Module-গুলোর **মধ্যকার Interface** ও ভাব বিনিময়                | Developer/Tester       | Black ও White মিশ্র                 |
| **System Testing**           | **সম্পূর্ণ Integrated System** SRS-এর বিপরীতে                   | **Independent Tester** | **Black Box**                       |
| **Acceptance Testing (UAT)** | System Customer/User-এর **Business Requirement** পূরণ করে কি না | **Customer/End User**  | **Black Box**                       |

### Integration Testing-এর পদ্ধতি

| পদ্ধতি                      | কীভাবে                                   | লাগে          | সুবিধা/অসুবিধা                                                 |
| --------------------------- | ---------------------------------------- | ------------- | -------------------------------------------------------------- |
| **Big Bang**                | সব Module একসাথে জুড়ে Test              | —             | সহজ, কিন্তু **ত্রুটির উৎস খোঁজা কঠিন**                         |
| **Top-down**                | উপরের (Main) Module থেকে শুরু, নিচে নামা | **Stub**      | গুরুত্বপূর্ণ Control Early পরীক্ষা; Stub বানানো কষ্টকর         |
| **Bottom-up**               | নিচের Module থেকে শুরু, উপরে ওঠা         | **Driver**    | নিচের Module ভালোভাবে পরীক্ষা; Main Program দেরিতে পাওয়া যায় |
| **Sandwich (Hybrid/Mixed)** | Top-down ও Bottom-up একসাথে              | Stub ও Driver | জটিল, কিন্তু কার্যকর                                           |

### Stub বনাম Driver (গুরুত্বপূর্ণ Trap)

| বিষয়  | **Stub**                                       | **Driver**                                               |
| ------ | ---------------------------------------------- | -------------------------------------------------------- |
| ভূমিকা | **Called** (ডাকা হয়) নিচের Module-এর **বদলি** | **Calling** (ডাকে) উপরের Module-এর **বদলি**, Test চালায় |
| কখন    | **Top-down** Integration                       | **Bottom-up** Integration (এবং Unit Testing)             |
| কী করে | নিচের Module-এর হয়ে নকল/ডামি উত্তর দেয়       | নিচের Module-কে Input দিয়ে ডেকে ফল দেখে                 |

> **Mnemonic:** **Stub = Sub**stitute for **lower** module (Top-down)। **Driver = Drives** the module under test (Bottom-up)।

## ৭.৩ Black Box বনাম White Box (ও Grey Box)

| বিষয়              | **Black Box**                                 | **White Box**                                   | **Grey Box**       |
| ------------------ | --------------------------------------------- | ----------------------------------------------- | ------------------ |
| অন্য নাম           | Functional / Behavioral / Specification-based | Structural / Glass-box / Clear-box / Code-based | —                  |
| Internal Code জানা | **না**                                        | **হ্যাঁ**                                       | **আংশিক**          |
| ভিত্তি             | **Requirement/Specification**; Input-Output   | **Code-এর গঠন**, Logic                          | আংশিক Design জ্ঞান |
| কে করে             | Tester                                        | **Developer**                                   | Tester/Developer   |
| Level              | System, Acceptance                            | **Unit**, Integration                           | Integration        |
| Technique          | EP, BVA, Decision Table, State Transition     | Statement, Branch, Path Coverage                | —                  |

## ৭.৪ Alpha, Beta ও অন্যান্য Testing

### Alpha বনাম Beta

| বিষয়              | **Alpha Testing**                         | **Beta Testing**              |
| ------------------ | ----------------------------------------- | ----------------------------- |
| কোথায়             | **Developer-এর Site**-এ                   | **Customer-এর Site**-এ        |
| পরিবেশ             | **নিয়ন্ত্রিত**                           | **বাস্তব, অনিয়ন্ত্রিত**      |
| কে                 | অভ্যন্তরীণ কর্মী বা নির্বাচিত ব্যবহারকারী | **প্রকৃত ব্যবহারকারী**        |
| Developer উপস্থিতি | সাধারণত **থাকে**                          | সাধারণত **থাকে না**           |
| ক্রম               | **আগে**                                   | Alpha-র **পরে**               |
| ব্যবহার            | মূলত Bug খোঁজা                            | Feedback ও বাস্তব সমস্যা জানা |

### Regression, Retesting, Smoke ও Sanity

| Testing                              | অর্থ                                                                                                             |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **Regression Testing**               | Code পরিবর্তনের পর **পুরনো কার্যকারিতা এখনও ঠিক আছে কি না** যাচাই (পুরনো Test আবার চালানো)                       |
| **Retesting (Confirmation Testing)** | যে Test Case **Fail** করেছিল, Bug ঠিক হওয়ার পর **সেটিই আবার চালানো**                                            |
| **Smoke Testing**                    | নতুন Build-এর **মূল কার্যক্রম** চলছে কি না দ্রুত যাচাই (**প্রশস্ত ও অগভীর**); Build **গ্রহণযোগ্য** কি না ঠিক করে |
| **Sanity Testing**                   | **ছোট পরিবর্তন/Bug Fix**-এর পর নির্দিষ্ট অংশ ঠিকভাবে কাজ করছে কি না যাচাই (**সংকীর্ণ ও গভীর**)                   |

> **Trap:** **Retesting = ব্যর্থ Test আবার**, **Regression = অন্যান্য কার্যকারিতা ভাঙল কি না**।

### অন্যান্য Testing

| Testing                   | সংক্ষেপে                                                                                           |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| **Performance Testing**   | গতি, Response Time, Stability                                                                      |
| ↳ **Load**                | প্রত্যাশিত Load-এ আচরণ                                                                             |
| ↳ **Stress**              | **সীমার বাইরে** চাপ দিয়ে ভাঙার বিন্দু খোঁজা                                                       |
| ↳ **Volume**              | বিপুল Data-র আচরণ                                                                                  |
| ↳ **Endurance (Soak)**    | দীর্ঘ সময় ধরে চালিয়ে Memory Leak ইত্যাদি দেখা                                                    |
| **Security Testing**      | দুর্বলতা, Penetration                                                                              |
| **Usability Testing**     | ব্যবহারযোগ্যতা                                                                                     |
| **Compatibility Testing** | বিভিন্ন Browser/OS/Device-এ আচরণ                                                                   |
| **Recovery Testing**      | Failure-এর পর System কত ভালো ঘুরে দাঁড়ায়                                                         |
| **Mutation Testing**      | Code-এ ইচ্ছাকৃত ছোট ত্রুটি (Mutant) ঢুকিয়ে দেখা Test Suite সেটি ধরে কি না (**Test-এর মান যাচাই**) |
| **Exploratory / Ad hoc**  | পরিকল্পনা ছাড়া অভিজ্ঞতা ও কৌতূহলের ভিত্তিতে Testing                                               |
| **Static Testing**        | Code না চালিয়ে (Review, Static Analysis)                                                          |
| **Dynamic Testing**       | Code চালিয়ে                                                                                       |

> 🏦 **Banking প্রেক্ষাপট (Illustrative):** ব্যাংকিং ও Payment System চালুর আগে সাধারণত **UAT**, **Performance/Load Testing** (সর্বোচ্চ লেনদেন-চাপের জন্য) এবং **Security/Penetration Testing** করা হয়।

## ৭.৫ Test Case Design Techniques

### (ক) Black Box Technique

#### ১. Equivalence Partitioning (EP)

**ধারণা:** Input Domain-কে **Valid ও Invalid Partition**-এ ভাগ করা। প্রতিটি Partition-এর যেকোনো একটি মান বাকিদের মতোই আচরণ করবে ধরে **প্রতি Partition থেকে একটি Test Case** নেওয়া।

**উদাহরণ:** Age Field বৈধ পরিসর **18–60**।

| Partition      | পরিসর | Test মান |
| -------------- | ----- | -------- |
| Invalid (নিচে) | < 18  | 10       |
| **Valid**      | 18–60 | 30       |
| Invalid (উপরে) | > 60  | 70       |

**ন্যূনতম Test Case = 3** (পূর্ণসংখ্যা ধরলে)। খালি, অক্ষর ইত্যাদি অতিরিক্ত Invalid Partition ধরলে সংখ্যা বাড়ে।

#### ২. Boundary Value Analysis (BVA)

**ধারণা:** ত্রুটি **সীমানার কাছে** বেশি ঘটে (যেমন `<` ও `<=` ভুল), তাই **Boundary ও তার পাশের মান** Test করা হয়।

**ধাপে ধাপে উদাহরণ:** Field **1–100** পূর্ণসংখ্যা গ্রহণ করে।

| Variant                    | Test মান                    | সংখ্যা         |
| -------------------------- | --------------------------- | -------------- |
| **2-value BVA** (ISTQB)    | 0, 1, 100, 101              | 4              |
| **3-value BVA**            | 0, 1, 2, 99, 100, 101       | 6              |
| **Normal BVA** (Jorgensen) | 1, 2, 50 (nominal), 99, 100 | 5 = 4n+1 (n=1) |
| **Robust BVA** (Jorgensen) | 0, 1, 2, 50, 99, 100, 101   | 7 = 6n+1 (n=1) |

⚠️ **মতভেদ:** BVA-এর Variant বইভেদে ভিন্ন। ISTQB **2-value** (Boundary ও তার ঠিক বাইরের মান) ব্যবহার করে; অনেক বই **3-value**; Jorgensen-এর বইতে **n চলকের জন্য Normal = 4n+1, Robust = 6n+1**। প্রশ্নে বই বা সূত্র না থাকলে Option থেকে Boundary মান চিনে নাও।

**EP + BVA একসাথে:** EP Partition ঠিক করে, BVA প্রতিটি Partition-এর সীমানা পরীক্ষা করে।

#### ৩. Decision Table Testing

**ধারণা:** **একাধিক শর্তের সংমিশ্রণ** ও তার ফল Table আকারে। n টি Binary শর্ত থাকলে সর্বোচ্চ **2ⁿ** Rule।

**উদাহরণ (ATM Withdrawal):**

|                                    | R1  | R2  | R3  | R4  |
| ---------------------------------- | --- | --- | --- | --- |
| **Valid PIN?**                     | Y   | Y   | N   | N   |
| **Sufficient Balance?**            | Y   | N   | Y   | N   |
| **Action: Dispense Cash**          | ✔   |     |     |     |
| **Action: "Insufficient Balance"** |     | ✔   |     |     |
| **Action: Reject PIN**             |     |     | ✔   | ✔   |

> R3 ও R4-এ ফল একই (PIN ভুল হলে Balance যাই হোক), তাই **Don't-care (–)** দিয়ে মিলিয়ে **৩টি Rule**-এ নামানো যায়।

#### ৪. State Transition Testing

**ধারণা:** System-এর **State ও Event-এর ভিত্তিতে Transition** পরীক্ষা (State Diagram থেকে)। প্রতিটি State, Transition ও Valid/Invalid Event Sequence Cover করা হয়।

অন্যান্য Black Box Technique: **Cause-Effect Graphing, Use Case Testing, Error Guessing, Pairwise Testing**।

### (খ) White Box Technique (Coverage)

| Coverage                        | অর্থ                                                                                     |
| ------------------------------- | ---------------------------------------------------------------------------------------- |
| **Statement Coverage**          | প্রতিটি Statement **কমপক্ষে একবার** চলেছে                                                |
| **Branch (Decision) Coverage**  | প্রতিটি Decision-এর **True ও False** উভয় ফল অন্তত একবার                                 |
| **Condition Coverage**          | Decision-এর প্রতিটি **পারমাণবিক (Atomic) শর্ত True ও False** দুটোই পেয়েছে               |
| **Condition/Decision Coverage** | Condition ও Decision উভয় Coverage                                                       |
| **Multiple Condition Coverage** | সব শর্তের **সব সংমিশ্রণ** (n শর্তে 2ⁿ)                                                   |
| **Path Coverage**               | Program-এর **সব সম্ভাব্য Path**                                                          |
| **Basis Path Testing**          | **Independent Path**-এর সংখ্যা = **Cyclomatic Complexity** (McCabe) (বিস্তারিত Part 3-এ) |

**শক্তির ক্রম (Subsumption):** **Path ⊃ Branch ⊃ Statement**।
অর্থাৎ **100% Branch Coverage হলে Statement Coverage 100% হবে**, কিন্তু উল্টোটা **সত্য নয়**।

#### উদাহরণ ১: Statement বনাম Branch

```c
1. if (x > 0)
2.     y = 1;
3. print(y);
```

**Test: x = 5** (একটিই)

| Coverage  | ফল       | কারণ                                                                     |
| --------- | -------- | ------------------------------------------------------------------------ |
| Statement | **100%** | 1, 2, 3 সব Statement চলেছে                                               |
| Branch    | **50%**  | Decision-এর **True** নেওয়া হয়েছে, **False (y=1 এড়িয়ে যাওয়া)** হয়নি |
| Path      | 50%      | ২টি Path-এর একটি চলেছে                                                   |

100% Branch-এর জন্য **দ্বিতীয় Test x = −1** লাগবে।

#### উদাহরণ ২: Condition Coverage ≠ Branch Coverage

```c
if (a > 0 && b > 0)
    print("Both positive");
else
    print("Not both positive");
```

| Test        | a>0 | b>0 | Decision  |
| ----------- | --- | --- | --------- |
| (a=1, b=−1) | T   | F   | **False** |
| (a=−1, b=1) | F   | T   | **False** |

- দুটি Test-এ **a>0** ও **b>0** প্রতিটি True ও False পেয়েছে → **Condition Coverage 100%**।
- কিন্তু **Decision সবসময় False** → **Branch Coverage 100% নয়** (True Branch কখনো চলেনি)।
- তাই **Condition Coverage, Branch Coverage-কে নিশ্চিত করে না**। উভয়ের জন্য **Condition/Decision Coverage** দরকার।
- **Multiple Condition Coverage:** ২টি শর্তে **2² = 4** Test (TT, TF, FT, FF)।

### Test Case-এর উপাদান

| উপাদান                   | অর্থ                                  |
| ------------------------ | ------------------------------------- |
| **Test Case ID**         | অনন্য শনাক্তকারী                      |
| **Input / Precondition** | প্রয়োজনীয় ইনপুট ও প্রারম্ভিক অবস্থা |
| **Expected Output**      | প্রত্যাশিত ফল                         |
| **Actual Output**        | আসল ফল                                |
| **Status**               | Pass / Fail                           |
| **Test Oracle**          | প্রত্যাশিত ফল নির্ধারণের উৎস/পদ্ধতি   |

## ৭.৬ Defect Life Cycle, Severity ও Priority

```
New → Assigned → Open → Fixed → Retest → Verified → Closed
                   ↘ Rejected / Deferred          ↖ Reopened (Fix কাজ না করলে)
```

| বিষয়           | **Severity**                                      | **Priority**                                                          |
| --------------- | ------------------------------------------------- | --------------------------------------------------------------------- |
| অর্থ            | Bug-এর **প্রভাবের তীব্রতা** (System-এ কতটা ক্ষতি) | Bug **কত তাড়াতাড়ি ঠিক** করতে হবে                                    |
| কে নির্ধারণ করে | সাধারণত **Tester**                                | সাধারণত **Product Owner/Manager** (ব্যবসায়িক দৃষ্টিকোণ)              |
| উদাহরণ          | System Crash = High Severity                      | Logo-তে Typo Home Page-এ = Low Severity কিন্তু High Priority হতে পারে |

> **Trap:** Severity ও Priority সবসময় একই নয়। **Low Severity + High Priority** এবং **High Severity + Low Priority** দুটোই সম্ভব।

## ⚠️ ৭.৭ Common Confusions ও Exam Traps (Subtopic 7)

- ❌ "Verification = Validation" → ✅ Verification **"Product right"** (Static); Validation **"Right product"** (Dynamic)।
- ❌ "Stub উপরের Module-এর বদলি" → ✅ **Stub = নিচের Module-এর বদলি (Top-down)**; **Driver = উপরের Module-এর বদলি (Bottom-up)**।
- ❌ "Alpha Testing Customer-এর Site-এ" → ✅ **Developer-এর Site-এ**; Beta Customer-এর Site-এ।
- ❌ "Beta Testing আগে, Alpha পরে" → ✅ **Alpha আগে, Beta পরে**।
- ❌ "Regression = Retesting" → ✅ Retesting = **ব্যর্থ Test আবার**; Regression = **অন্য কার্যকারিতা অক্ষত কি না**।
- ❌ "Smoke ও Sanity একই" → ✅ Smoke = **প্রশস্ত-অগভীর** (Build গ্রহণযোগ্য?); Sanity = **সংকীর্ণ-গভীর** (ছোট Fix-এর পর)।
- ❌ "100% Statement Coverage মানে 100% Branch Coverage" → ✅ **না**। উল্টোটা সত্য (100% Branch ⇒ 100% Statement)।
- ❌ "Condition Coverage = Branch Coverage" → ✅ **একই নয়**।
- ❌ "Testing প্রমাণ করে Software ত্রুটিমুক্ত" → ✅ Testing **ত্রুটির উপস্থিতি** দেখায়, **অনুপস্থিতি নয়**।
- ❌ "Unit Testing Black Box ও Tester-এর কাজ" → ✅ সাধারণত **Developer** ও **White Box**।
- ❌ "System Testing Developer-এর কাজ" → ✅ সাধারণত **Independent Tester**।
- ❌ "Debugging = Testing" → ✅ Testing ত্রুটি **খুঁজে পায়**, Debugging কারণ খুঁজে **ঠিক করে**।
- ❌ "Pesticide Paradox = ত্রুটি বেশি Module-এ জমা" → ✅ সেটা **Defect Clustering**; Pesticide Paradox = একই Test বারবার চালালে নতুন Bug ধরা পড়ে না।

---

# ৮. Quick Revision ও Memory Tricks

## ৮.১ এক লাইনের পার্থক্য

| তুলনা                             | এক লাইনে                                                                                  |
| --------------------------------- | ----------------------------------------------------------------------------------------- |
| Coupling বনাম Cohesion            | Coupling = **Module-এর মধ্যে** (কম ভালো); Cohesion = **Module-এর ভেতরে** (বেশি ভালো)      |
| Content বনাম Data Coupling        | Content = **সবচেয়ে খারাপ**; Data = **সবচেয়ে ভালো**                                      |
| Coincidental বনাম Functional      | Coincidental = **সবচেয়ে খারাপ**; Functional = **সবচেয়ে ভালো**                           |
| Stamp বনাম Control Coupling       | Stamp = **পুরো Structure পাস**; Control = **Flag পাস করে Logic নিয়ন্ত্রণ**               |
| Fan-in বনাম Fan-out               | Fan-in = **কতজন আমাকে ডাকে** (বেশি ভালো); Fan-out = **আমি কতজনকে ডাকি** (কম ভালো)         |
| Architectural বনাম Design Pattern | Architectural = **পুরো System**; Design = **Class/Object স্তর**                           |
| Aggregation বনাম Composition      | Aggregation = **ফাঁপা ◇, Part স্বাধীন**; Composition = **ভরাট ◆, Part নির্ভরশীল**         |
| Include বনাম Extend               | Include = **আবশ্যিক**; Extend = **ঐচ্ছিক/শর্তাধীন**                                       |
| Activity বনাম State Diagram       | Activity = **কাজের প্রবাহ**; State = **একটি Object-এর অবস্থা পরিবর্তন**                   |
| Component বনাম Deployment         | Component = **Software মডিউল**; Deployment = **Hardware Node-এ স্থাপন**                   |
| DFD বনাম Flowchart                | DFD = **Data প্রবাহ**; Flowchart = **Logic প্রবাহ**                                       |
| ER বনাম DFD                       | ER = **Data গঠন**; DFD = **Data প্রবাহ ও Process**                                        |
| Verification বনাম Validation      | "Product **right**" (Static) বনাম "**Right** product" (Dynamic)                           |
| Stub বনাম Driver                  | Stub = **নিচের Module-এর বদলি (Top-down)**; Driver = **উপরের Module-এর বদলি (Bottom-up)** |
| Alpha বনাম Beta                   | Alpha = **Developer Site, আগে**; Beta = **Customer Site, পরে**                            |
| Regression বনাম Retesting         | Regression = **অন্য কার্যকারিতা**; Retesting = **ব্যর্থ Test আবার**                       |
| Smoke বনাম Sanity                 | Smoke = **প্রশস্ত-অগভীর**; Sanity = **সংকীর্ণ-গভীর**                                      |
| Severity বনাম Priority            | Severity = **প্রভাব**; Priority = **জরুরিতা**                                             |
| Black বনাম White Box              | Black = **Code না জেনে, Spec ভিত্তিক**; White = **Code জেনে, Coverage ভিত্তিক**           |

## ৮.২ Mnemonic ও স্মরণ কৌশল

| বিষয়                 | Trick                                                                                                                                                                       |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Coupling (ভালো→খারাপ) | **D-S-C-C-C** = **D**ata, **S**tamp, **C**ontrol, **C**ommon, **C**ontent (মাঝে External ⚠️)                                                                                |
| Cohesion (খারাপ→ভালো) | _"**C**ats **L**ove **T**o **P**lay, **C**hase **S**illy **F**ish"_ = Coincidental, Logical, Temporal, Procedural, Communicational, Sequential, Functional                  |
| SOLID                 | **S**ingle responsibility, **O**pen/closed, **L**iskov, **I**nterface segregation, **D**ependency inversion                                                                 |
| GoF সংখ্যা            | **৫ + ৭ + ১১ = ২৩** (Creational + Structural + Behavioral)                                                                                                                  |
| Creational ৫          | **S-F-A-B-P** = **S**ingleton, **F**actory Method, **A**bstract Factory, **B**uilder, **P**rototype                                                                         |
| Structural ৭          | **A-B-C-D-F-F-P** = **A**dapter, **B**ridge, **C**omposite, **D**ecorator, **F**acade, **F**lyweight, **P**roxy                                                             |
| MVC                   | **M**odel = Data/Logic, **V**iew = UI, **C**ontroller = Input সমন্বয়                                                                                                       |
| UML Structural        | **Class, Object, Component, Composite Structure, Package, Deployment, Profile**                                                                                             |
| UML Behavioral        | **Use case, Activity, State** + Interaction (**Sequence**, Communication, Overview, Timing)                                                                                 |
| DFD চার প্রতীক        | **Process, Data Flow, Data Store, External Entity**                                                                                                                         |
| ER প্রতীক             | Entity = **আয়তক্ষেত্র**, Attribute = **উপবৃত্ত**, Relationship = **হীরা**, Weak = **দ্বিগুণ আয়তক্ষেত্র**, Multivalued = **দ্বিগুণ উপবৃত্ত**, Derived = **Dashed উপবৃত্ত** |
| Testing Level         | **U-I-S-A** = **U**nit → **I**ntegration → **S**ystem → **A**cceptance                                                                                                      |
| Error→Fault→Failure   | **ভুল → ত্রুটি → বিচ্যুতি**                                                                                                                                                 |
| Coverage শক্তি        | **Path > Branch > Statement**                                                                                                                                               |
| ISTQB ৭ নীতি          | **Presence, Exhaustive impossible, Early, Clustering, Pesticide, Context, Absence-of-errors fallacy**                                                                       |

## ৮.৩ শেষ মুহূর্তের Checklist

- ✅ **Low Coupling + High Cohesion**
- ✅ সবচেয়ে খারাপ Coupling = **Content**; সবচেয়ে ভালো = **Data**
- ✅ সবচেয়ে ভালো Cohesion = **Functional**; সবচেয়ে খারাপ = **Coincidental**
- ✅ **Fan-in বেশি ভালো, Fan-out কম ভালো**
- ✅ GoF: **২৩ = ৫ + ৭ + ১১**; Singleton = **Creational**; Adapter = **Structural**; Observer = **Behavioral**
- ✅ MVC-তে Input নেয় **Controller**
- ✅ Use Case: **include = আবশ্যিক, extend = ঐচ্ছিক**
- ✅ Composition = **ভরাট হীরা, Part নির্ভরশীল**
- ✅ Sequence Diagram = **Message-এর সময়ক্রম**
- ✅ Context Diagram = **একটি Process, Data Store নেই**
- ✅ Weak Entity = **দ্বিগুণ আয়তক্ষেত্র, নিজস্ব PK নেই**
- ✅ Verification = **"Product right"**; Validation = **"Right product"**
- ✅ Stub = **নিচের বদলি (Top-down)**; Driver = **উপরের বদলি (Bottom-up)**
- ✅ Alpha = **Developer Site**; Beta = **Customer Site**
- ✅ 100% Branch ⇒ 100% Statement, উল্টোটা **নয়**
- ✅ Retesting = **ব্যর্থ Test আবার**; Regression = **অন্য কার্যকারিতা অক্ষত?**

---

# ৯. Important MCQs (২০টি)

> **Difficulty:** Easy ৬ | Medium ৮ | Tricky ৬
> **উত্তর বণ্টন:** ক = ৫, খ = ৫, গ = ৫, ঘ = ৫

---

### Q1. কোন Coupling সবচেয়ে খারাপ (সর্বোচ্চ নির্ভরশীল)? _(Easy)_

- ক) Data Coupling
- খ) Stamp Coupling
- গ) Content Coupling
- ঘ) Control Coupling

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Content Coupling-এ একটি Module অন্যটির ভেতরের Data বা Code সরাসরি ব্যবহার বা পরিবর্তন করে। এটি সবচেয়ে ক্ষতিকর।
**ভুল Option:** ক — Data Coupling সবচেয়ে ভালো; খ — Stamp তুলনামূলক ভালো; ঘ — Control মাঝারি মানের।

---

### Q2. Cohesion-এর সঠিক ক্রম (ভালো থেকে খারাপ) কোনটি? _(Medium)_

- ক) Functional → Sequential → Communicational → Procedural → Temporal → Logical → Coincidental
- খ) Coincidental → Logical → Temporal → Procedural → Communicational → Sequential → Functional
- গ) Functional → Communicational → Sequential → Procedural → Temporal → Logical → Coincidental
- ঘ) Sequential → Functional → Communicational → Temporal → Procedural → Logical → Coincidental

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** ভালো থেকে খারাপ: Functional, Sequential, Communicational, Procedural, Temporal, Logical, Coincidental।
**ভুল Option:** খ — এটি খারাপ থেকে ভালো ক্রম (উল্টো); গ — Sequential ও Communicational-এর স্থান বদল; ঘ — Functional সবার আগে নেই।

---

### Q3. Program শুরুর সময় Variable Initialize, File Open ও Screen Clear করে এমন Module-এ কোন Cohesion আছে? _(Medium)_

- ক) Logical Cohesion
- খ) Procedural Cohesion
- গ) Communicational Cohesion
- ঘ) Temporal Cohesion

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** কাজগুলো একই সময়ে (Startup-এ) চলে বলে এটি Temporal Cohesion।
**ভুল Option:** ক — Logical-এ কাজগুলো একই ধরনের এবং Flag দিয়ে বাছাই হয়; খ — Procedural-এ নির্দিষ্ট ক্রম মূল; গ — Communicational-এ একই Data-র উপর কাজ করা মূল।

---

### Q4. দুটি Module-এর মধ্যে পুরো Record পাস করা হয়, কিন্তু Callee শুধু একটি Field ব্যবহার করে—এটি কোন Coupling? _(Tricky)_

- ক) Data Coupling
- খ) Stamp Coupling
- গ) Common Coupling
- ঘ) Control Coupling

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** পুরো Data Structure পাস হলেও কিছু অংশ ব্যবহৃত হলে তা Stamp Coupling।
**ভুল Option:** ক — Data Coupling-এ শুধু প্রয়োজনীয় সাধারণ Data পাস হয়; গ — Common-এ Global Data ভাগ হয়; ঘ — Control-এ Flag পাস হয় যা Logic নিয়ন্ত্রণ করে।

---

### Q5. MVC Architecture-এ ব্যবহারকারীর Input গ্রহণ করে Model ও View-কে সমন্বয় করে কোন অংশ? _(Medium)_

- ক) Controller
- খ) Model
- গ) View
- ঘ) Repository

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Controller Input নেয় এবং Model ও View-এর মধ্যে সমন্বয় করে।
**ভুল Option:** খ — Model Data ও Business Logic রাখে; গ — View UI দেখায়; ঘ — Repository আলাদা Architectural Pattern।

---

### Q6. Observer Pattern কোন GoF শ্রেণির অন্তর্ভুক্ত? _(Easy)_

- ক) Creational
- খ) Structural
- গ) Behavioral
- ঘ) Architectural

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Observer Object-দের মধ্যে আচরণ ও যোগাযোগ (এক-থেকে-অনেক নির্ভরতা) নিয়ে, তাই Behavioral।
**ভুল Option:** ক — Creational Object তৈরি নিয়ে (যেমন Singleton); খ — Structural গঠন নিয়ে (যেমন Adapter); ঘ — GoF-এ "Architectural" শ্রেণি নেই।

---

### Q7. নিচের কোনটি UML-এর **Structural** Diagram? _(Easy)_

- ক) Use Case Diagram
- খ) Sequence Diagram
- গ) Activity Diagram
- ঘ) Component Diagram

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** Class, Object, Component, Deployment, Package ইত্যাদি Structural Diagram।
**ভুল Option:** ক, খ, গ — তিনটিই Behavioral Diagram।

---

### Q8. Order মুছে ফেললে তার OrderLine-গুলোও থাকে না। এদের মধ্যে সম্পর্ক কোনটি? _(Tricky)_

- ক) Aggregation (ফাঁপা হীরা)
- খ) Composition (ভরাট হীরা)
- গ) Generalization
- ঘ) Dependency

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Whole মুছলে Part-ও মুছে যায়—এটি Composition।
**ভুল Option:** ক — Aggregation-এ Part আলাদাভাবে টিকে থাকে; গ — Generalization "is-a" সম্পর্ক; ঘ — Dependency অস্থায়ী ব্যবহার।

---

### Q9. ATM-এ "Withdraw Cash" Use Case সবসময় "Authenticate PIN" Use Case চালায়। এদের সম্পর্ক কোনটি? _(Tricky)_

- ক) `<<include>>`
- খ) `<<extend>>`
- গ) Generalization
- ঘ) Aggregation

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** আবশ্যিক (সবসময় চলে) অংশ `<<include>>` দিয়ে দেখানো হয়।
**ভুল Option:** খ — `<<extend>>` ঐচ্ছিক বা শর্তাধীন; গ — Generalization "is-a"; ঘ — Aggregation Class Diagram-এর সম্পর্ক।

---

### Q10. DFD-এর Context Diagram (Level 0) সম্পর্কে সঠিক বক্তব্য কোনটি? _(Medium)_

- ক) একাধিক Data Store দেখায়
- খ) System-কে অনেকগুলো Process-এ ভাঙে
- গ) পুরো System-কে একটি Process এবং External Entity-সহ দেখায়
- ঘ) Control Flow ও Decision দেখায়

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Context Diagram-এ পুরো System একটি Process, সাথে External Entity ও Data Flow।
**ভুল Option:** ক — Data Store Level 1 বা নিচে আসে; খ — এটি Level 1-এর কাজ; ঘ — DFD-তে Control Flow দেখানো হয় না।

---

### Q11. ER Diagram-এ Weak Entity কী দিয়ে চিহ্নিত করা হয়? _(Medium)_

- ক) একক আয়তক্ষেত্র
- খ) দ্বিগুণ উপবৃত্ত
- গ) Dashed উপবৃত্ত
- ঘ) দ্বিগুণ আয়তক্ষেত্র

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** Weak Entity দ্বিগুণ আয়তক্ষেত্র দিয়ে দেখানো হয়, আর তার সাথে Identifying Relationship (দ্বিগুণ হীরা) থাকে।
**ভুল Option:** ক — Strong Entity; খ — Multivalued Attribute; গ — Derived Attribute।

---

### Q12. Sequence Diagram মূলত কী দেখায়? _(Medium)_

- ক) Hardware Node-এর বিন্যাস
- খ) Object-দের মধ্যে Message-এর আদান-প্রদান সময়ের ক্রম অনুযায়ী
- গ) Class-এর Attribute ও Method
- ঘ) একটি Object-এর State পরিবর্তন

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Sequence Diagram-এ Lifeline ও Message উপর থেকে নিচে সময়ক্রমে সাজানো থাকে।
**ভুল Option:** ক — Deployment Diagram; গ — Class Diagram; ঘ — State Diagram।

---

### Q13. Verification-এর মূল প্রশ্ন কোনটি? _(Easy)_

- ক) "Are we building the product right?"
- খ) "Are we building the right product?"
- গ) "Is the customer happy with the price?"
- ঘ) "Is the system fast enough?"

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Verification যাচাই করে Product Specification অনুযায়ী ঠিকভাবে তৈরি হচ্ছে কি না।
**ভুল Option:** খ — এটি Validation-এর প্রশ্ন; গ, ঘ — Verification-এর সংজ্ঞা নয়।

---

### Q14. Bottom-up Integration Testing-এ নিচের স্তরের Module Test করতে উপরের Module-এর বদলি হিসেবে কী ব্যবহৃত হয়? _(Tricky)_

- ক) Stub
- খ) Test Oracle
- গ) Regression Suite
- ঘ) Driver

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** Driver উপরের (Calling) Module-এর বদলি হয়ে নিচের Module-কে Input দিয়ে চালায়।
**ভুল Option:** ক — Stub নিচের (Called) Module-এর বদলি, Top-down-এ লাগে; খ — Oracle প্রত্যাশিত ফলের উৎস; গ — Regression Suite পুরনো Test-এর সংগ্রহ।

---

### Q15. Beta Testing সম্পর্কে সঠিক বক্তব্য কোনটি? _(Medium)_

- ক) Developer-এর Site-এ নিয়ন্ত্রিত পরিবেশে হয়
- খ) Alpha Testing-এর আগে হয়
- গ) Customer-এর Site-এ বাস্তব পরিবেশে প্রকৃত ব্যবহারকারী করে, Developer সাধারণত থাকে না
- ঘ) শুধু Developer Code-level-এ করে

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Beta Testing Alpha-র পরে, Customer-এর Site-এ, প্রকৃত ব্যবহারকারীর দ্বারা অনিয়ন্ত্রিত বাস্তব পরিবেশে হয়।
**ভুল Option:** ক — এটি Alpha-র বৈশিষ্ট্য; খ — Beta পরে হয়; ঘ — এটি Unit/White Box-এর বৈশিষ্ট্য।

---

### Q16. Black Box Testing সম্পর্কে সঠিক কোনটি? _(Easy)_

- ক) Internal Code-এর গঠন জানা আবশ্যক
- খ) Internal Code না জেনে Specification ও Input-Output-এর ভিত্তিতে করা হয়
- গ) Statement Coverage মাপা এর প্রধান কাজ
- ঘ) Path Testing এর মূল Technique

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** Black Box Testing Requirement/Specification ভিত্তিক এবং Code-এর ভেতরের গঠন না জেনে করা হয়।
**ভুল Option:** ক, গ, ঘ — এগুলো White Box Testing-এর বৈশিষ্ট্য।

---

### Q17. 1–100 পরিসরের Field-এর জন্য Boundary Value Analysis-এ উপযুক্ত Input সেট কোনটি? _(Easy)_

- ক) 10, 25, 50
- খ) 5, 50, 95
- গ) 0, 1, 100, 101
- ঘ) 20, 40, 60, 80

**✅ সঠিক উত্তর: গ**

**ব্যাখ্যা:** Boundary (1 ও 100) এবং তার ঠিক বাইরের মান (0 ও 101) BVA-এর মূল পরীক্ষণ।
**ভুল Option:** ক, খ, ঘ — এগুলো পরিসরের মাঝের মান, Boundary নয়।

---

### Q18. Age-এর বৈধ পরিসর 18–60 (পূর্ণসংখ্যা)। Equivalence Partitioning-এ ন্যূনতম কতটি Test Case লাগবে? _(Medium)_

- ক) 3
- খ) 2
- গ) 4
- ঘ) 5

**✅ সঠিক উত্তর: ক**

**ব্যাখ্যা:** Partition তিনটি: <18 (Invalid), 18–60 (Valid), >60 (Invalid)। প্রতি Partition থেকে একটি করে মোট ৩টি।
**ভুল Option:** খ — একটি Partition বাদ পড়ে; গ, ঘ — প্রতি Partition-এ একাধিক Test (BVA-র মতো) ধরলে বাড়ে, EP-তে ন্যূনতম নয়।

---

### Q19. নিচের Code-এ `x = 5` একটি মাত্র Test দিলে কোন Coverage পাওয়া যায়?

```c
if (x > 0)
    y = 1;
print(y);
```

_(Tricky)_

- ক) Statement ও Branch উভয় 100%
- খ) Statement 100%, Branch 50%
- গ) Statement 50%, Branch 100%
- ঘ) Path Coverage 100%

**✅ সঠিক উত্তর: খ**

**ব্যাখ্যা:** `x=5`-এ সব Statement চলে (Statement 100%), কিন্তু Decision-এর False Branch চলে না (Branch 50%)। Path-ও 50%।
**ভুল Option:** ক — False Branch অচলিত; গ — Branch Coverage Statement-এর চেয়ে বেশি হতে পারে না (Branch ⇒ Statement); ঘ — ২টি Path-এর একটিই চলেছে।

---

### Q20. Bug Fix করার পর আগে Fail হওয়া Test Case-টিই আবার চালিয়ে দেখা হচ্ছে ঠিক হয়েছে কি না। এটি কী? _(Tricky)_

- ক) Regression Testing
- খ) Smoke Testing
- গ) Sanity Testing
- ঘ) Retesting (Confirmation Testing)

**✅ সঠিক উত্তর: ঘ**

**ব্যাখ্যা:** ব্যর্থ Test Case আবার চালিয়ে Fix নিশ্চিত করাই Retesting।
**ভুল Option:** ক — Regression অন্য কার্যকারিতা ভেঙেছে কি না দেখে; খ — Smoke Build-এর মূল কার্যক্রম দ্রুত যাচাই করে; গ — Sanity ছোট পরিবর্তনের পর নির্দিষ্ট অংশ যাচাই করে, নির্দিষ্ট Failed Test Case পুনরায় চালানো নয়।

---

## 🧾 Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | গ     | 6   | গ     | 11  | ঘ     | 16  | খ     |
| 2   | ক     | 7   | ঘ     | 12  | খ     | 17  | গ     |
| 3   | ঘ     | 8   | খ     | 13  | ক     | 18  | ক     |
| 4   | খ     | 9   | ক     | 14  | ঘ     | 19  | খ     |
| 5   | ক     | 10  | গ     | 15  | গ     | 20  | ঘ     |

**Distribution:** ক = ৫ (Q2, 5, 9, 13, 18) | খ = ৫ (Q4, 8, 12, 16, 19) | গ = ৫ (Q1, 6, 10, 15, 17) | ঘ = ৫ (Q3, 7, 11, 14, 20)

---

_Part 2 সমাপ্ত। পরবর্তী: **Part 3** (Metrics ও Estimation, Configuration Management/Git/Maintenance, Quality/SQA/CMMI/ISO/Risk/Project Management)।_
