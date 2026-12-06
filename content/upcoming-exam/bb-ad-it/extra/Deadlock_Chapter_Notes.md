# Deadlock --- Operating System (OS)

**বিষয়:** Operating System\
**টপিক:** Deadlock, Necessary Conditions, Prevention, Avoidance,
Detection & Recovery\
**উদ্দেশ্য:** BCS, ব্যাংক, IT ও CSE নিয়োগ পরীক্ষার প্রস্তুতি

------------------------------------------------------------------------

## ১. Deadlock কী?

**Deadlock** হলো Operating System-এর এমন একটি অবস্থা, যেখানে দুই বা ততোধিক
Process একে অপরের দখলে থাকা Resource-এর জন্য অনির্দিষ্টকাল অপেক্ষা করে। ফলে
কোনো Process-ই এগোতে পারে না।

### সহজ উদাহরণ

ধরা যাক, দুটি Process (P1, P2) এবং দুটি Resource (R1, R2) আছে।

-   P1-এর কাছে R1 আছে; P1 এখন R2 চায়।
-   P2-এর কাছে R2 আছে; P2 এখন R1 চায়।
-   P1, P2-এর Resource-এর জন্য অপেক্ষা করছে এবং P2, P1-এর Resource-এর জন্য
    অপেক্ষা করছে।

দুজনই অপেক্ষায় আটকে থাকায় Deadlock তৈরি হয়েছে।

### Deadlock-এর মূল বৈশিষ্ট্য

-   একাধিক Process জড়িত থাকে।
-   Process-গুলো Resource-এর জন্য অপেক্ষা করে।
-   অপেক্ষার কারণে Process-গুলো কাজ শেষ করতে পারে না।
-   সাধারণত কোনো বাহ্যিক ব্যবস্থা না নিলে অপেক্ষা চলতেই থাকে।

------------------------------------------------------------------------

## ২. Deadlock-এর চারটি Necessary Conditions

Deadlock হওয়ার জন্য নিচের চারটি শর্ত **একই সময়ে** পূরণ হতে হবে। এগুলোকে
**Coffman Conditions** বলা হয়।

### ২.১ Mutual Exclusion

কমপক্ষে একটি Resource এমন হতে হবে, যা একই সময়ে কেবল একটি Process ব্যবহার
করতে পারে।

**উদাহরণ:** একটি Non-shareable Printer একই সময়ে একটি Process ব্যবহার
করছে। অন্য Process-কে অপেক্ষা করতে হবে।

### ২.২ Hold and Wait

একটি Process তার দখলে থাকা Resource ধরে রেখে (Hold) অন্য Resource-এর জন্য
অপেক্ষা করে (Wait)।

**উদাহরণ:** P1-এর কাছে R1 আছে, কিন্তু সে R2 পাওয়ার জন্য অপেক্ষা করছে।

### ২.৩ No Preemption

কোনো Process-এর কাছ থেকে Resource জোর করে কেড়ে নেওয়া যাবে না। সাধারণভাবে
Process কাজ শেষ করে নিজেই Resource ছেড়ে দেয়।

**উদাহরণ:** একটি Process-এর কাজ শেষ হওয়ার আগে তার ব্যবহৃত Resource জোর করে
অন্য Process-কে দেওয়া যায় না।

### ২.৪ Circular Wait

দুই বা ততোধিক Process এমন একটি বৃত্তাকার অপেক্ষার চক্র তৈরি করে, যেখানে
প্রত্যেক Process পরবর্তী Process-এর দখলে থাকা Resource-এর জন্য অপেক্ষা করে।

**উদাহরণ:**

-   P1, P2-এর দখলে থাকা Resource-এর জন্য অপেক্ষা করছে।
-   P2, P3-এর দখলে থাকা Resource-এর জন্য অপেক্ষা করছে।
-   P3, P1-এর দখলে থাকা Resource-এর জন্য অপেক্ষা করছে।

এখানে P1 → P2 → P3 → P1 একটি Circular Wait তৈরি করেছে।

### দ্রুত মনে রাখার টেবিল

  Condition          সহজ অর্থ
  ------------------ ------------------------------------------
  Mutual Exclusion   একটি Resource এক সময়ে একজন ব্যবহার করবে
  Hold and Wait      একটি Resource ধরে রেখে অন্যটির জন্য অপেক্ষা
  No Preemption      জোর করে Resource কেড়ে নেওয়া যাবে না
  Circular Wait      বৃত্তাকার অপেক্ষার চক্র

**মনে রাখবে:** চারটি শর্তের যেকোনো একটি ভেঙে দিতে পারলে Deadlock প্রতিরোধ
করা যায়।

------------------------------------------------------------------------

## ৩. Resource Allocation Graph (RAG)

Resource Allocation Graph-এর মাধ্যমে Process ও Resource-এর মধ্যে সম্পর্ক
দেখানো হয়।

### Graph-এর চিহ্ন

-   **Process:** বৃত্ত (Circle) দিয়ে প্রকাশ করা হয়।
-   **Resource:** আয়তক্ষেত্র (Rectangle) দিয়ে প্রকাশ করা হয়।
-   **Request Edge:** Process → Resource; Process Resource চাইছে।
-   **Assignment Edge:** Resource → Process; Resource Process-কে বরাদ্দ
    দেওয়া হয়েছে।

### Cycle এবং Deadlock

-   প্রতিটি Resource-এর যদি মাত্র একটি Instance থাকে, তাহলে Graph-এ Cycle
    থাকলে Deadlock আছে।
-   Resource-এর একাধিক Instance থাকলে Cycle থাকা Deadlock-এর সম্ভাবনা
    নির্দেশ করে; Cycle থাকলেই Deadlock নিশ্চিত নয়।

------------------------------------------------------------------------

## ৪. Deadlock Handling Methods

Operating System সাধারণত Deadlock সামলাতে চার ধরনের কৌশল ব্যবহার করে:

1.  **Deadlock Prevention**
2.  **Deadlock Avoidance**
3.  **Deadlock Detection and Recovery**
4.  **Ignore the Problem (Ostrich Approach)**

### ৪.১ Deadlock Prevention

Deadlock Prevention হলো এমন একটি কৌশল, যেখানে Deadlock-এর চারটি
Necessary Condition-এর অন্তত একটি শর্ত ভেঙে দেওয়া হয়, যাতে Deadlock তৈরি
হতে না পারে।

  -----------------------------------------------------------------------
  Condition ভাঙার উপায়                ব্যাখ্যা
  ----------------------------------- -----------------------------------
  Mutual Exclusion                    সম্ভব হলে Resource-কে Shareable করা

  Hold and Wait                       Process-কে প্রয়োজনীয় Resource একসঙ্গে
                                      চাইতে বলা, অথবা Resource না থাকলে
                                      আগে থেকে রাখা Resource ছেড়ে দিতে
                                      বলা

  No Preemption                       প্রয়োজন হলে Process-এর কাছ থেকে
                                      Resource ফিরিয়ে নেওয়ার ব্যবস্থা রাখা

  Circular Wait                       Resource-এর একটি নির্দিষ্ট ক্রম
                                      (Ordering) নির্ধারণ করা এবং সেই
                                      ক্রমেই Resource চাওয়া বাধ্যতামূলক করা
  -----------------------------------------------------------------------

**গুরুত্বপূর্ণ:** সব Resource Shareable করা সম্ভব নয়। যেমন, কিছু Resource
স্বভাবগতভাবেই Non-shareable।

### ৪.২ Deadlock Avoidance

Deadlock Avoidance হলো Resource বরাদ্দ দেওয়ার আগে পরীক্ষা করা---নতুন
বরাদ্দের পর System **Safe State**-এ থাকবে কি না।

-   Safe State হলে Resource বরাদ্দ দেওয়া যেতে পারে।
-   বরাদ্দ দিলে Unsafe State হলে Process-কে অপেক্ষা করানো হয়।

Avoidance-এর জন্য সাধারণত প্রতিটি Process-এর সর্বোচ্চ Resource চাহিদা
(Maximum Demand) আগে থেকে জানা প্রয়োজন।

**প্রধান Algorithm:** Banker's Algorithm।

------------------------------------------------------------------------

## ৫. Prevention vs Avoidance

  -----------------------------------------------------------------------
  বিষয়                    Prevention              Avoidance
  ----------------------- ----------------------- -----------------------
  মূল ধারণা                Deadlock-এর প্রয়োজনীয়    Unsafe State এড়িয়ে চলা
                          শর্ত ভেঙে দেওয়া          

  পদ্ধতি                   চারটি Condition-এর অন্তত Resource দেওয়ার আগে
                          একটি বন্ধ করা            Safe State পরীক্ষা

  সিদ্ধান্ত                 আগে থেকেই নিয়ম নির্ধারণ  প্রতিটি Resource
                                                  Request-এর সময় পরীক্ষা

  তথ্যের প্রয়োজন            Maximum Demand জানা     সাধারণত Maximum Demand
                          আবশ্যক নয়                জানা প্রয়োজন

  উদাহরণ                  Resource Ordering       Banker's Algorithm

  লক্ষ্য                    Deadlock হওয়া অসম্ভব করা Deadlock-এর দিকে নিয়ে
                                                  যেতে পারে এমন
                                                  Allocation এড়ানো
  -----------------------------------------------------------------------

**মনে রাখবে:** - Prevention = Break a condition. - Avoidance = Check
Safe State. - Banker's Algorithm = Deadlock Avoidance.

------------------------------------------------------------------------

## ৬. Safe State, Unsafe State ও Deadlock State

### Safe State

System Safe State-এ থাকে, যদি এমন অন্তত একটি Process Execution Order বা
**Safe Sequence** থাকে, যেখানে প্রতিটি Process প্রয়োজনীয় Resource পেয়ে কাজ
শেষ করতে পারে এবং শেষে Resource ছেড়ে দেয়।

### Unsafe State

যে State-এ Safe Sequence পাওয়া যায় না, তাকে Unsafe State বলে।

**গুরুত্বপূর্ণ:** Unsafe State মানেই Deadlock নয়। Unsafe State থেকে Deadlock
হতে পারে, কিন্তু Unsafe State-এ গেলেই Deadlock ঘটেছে---এমন নয়।

### Deadlock State

যখন Process-গুলো Resource-এর জন্য এমনভাবে আটকে যায় যে তারা আর এগোতে পারে
না, তখন System Deadlock State-এ আছে।

  State      অর্থ
  ---------- ------------------------------------------
  Safe       অন্তত একটি Safe Sequence আছে
  Unsafe     কোনো Safe Sequence নেই
  Deadlock   Process-গুলো Resource-এর অপেক্ষায় আটকে আছে

------------------------------------------------------------------------

## ৭. Banker's Algorithm

**Banker's Algorithm** হলো Deadlock Avoidance-এর একটি Algorithm। কোনো
Resource Request গ্রহণ করলে System Safe State-এ থাকবে কি না, এটি পরীক্ষা
করে।

এটিকে Banker's Algorithm বলা হয়, কারণ ব্যাংক যেমন ঋণ দেওয়ার আগে নিশ্চিত
হতে চায় যে তার প্রতিশ্রুতি পূরণ করার মতো সম্পদ থাকবে, Algorithm-টিও Resource
বরাদ্দের আগে System-এর নিরাপত্তা যাচাই করে।

### প্রয়োজনীয় Data Structure

  Data Structure   অর্থ
  ---------------- ------------------------------------------------
  Available        বর্তমানে কতগুলো Resource খালি আছে
  Max              একটি Process সর্বোচ্চ কত Resource চাইতে পারে
  Allocation       বর্তমানে Process-কে কত Resource দেওয়া হয়েছে
  Need             Process-এর কাজ শেষ করতে আরও কত Resource প্রয়োজন

**Formula:**

`Need = Max - Allocation`

### Algorithm-এর মূল ধারণা

1.  Available Resource-এর পরিমাণ দেখা হয়।
2.  কোনো Process-এর Need, Available-এর সমান বা কম কি না দেখা হয়।
3.  সম্ভব হলে Process-টিকে সম্পন্ন হয়েছে ধরে তার Allocation Resource-গুলো
    Available-এ ফেরত যোগ করা হয়।
4.  অন্য Process-এর জন্য একই পরীক্ষা করা হয়।
5.  সব Process সম্পন্ন করা গেলে Safe Sequence পাওয়া যায়; System Safe।

### ছোট উদাহরণ

ধরা যাক, একটি System-এ এক ধরনের Resource আছে।

  Process     Allocation   Max   Need
  --------- ------------ ----- ------
  P1                   1     3      2
  P2                   1     2      1
  P3                   1     4      3

Available = 2

-   P2-এর Need = 1, যা Available 2-এর কম। তাই P2 শেষ করতে পারে।
-   P2 শেষ হলে তার Allocation 1 ফেরত আসবে। Available = 3।
-   P1-এর Need = 2, তাই P1 শেষ করতে পারে। Available = 4।
-   এরপর P3-এর Need = 3, তাই P3-ও শেষ করতে পারে।

একটি Safe Sequence হলো: **P2 → P1 → P3**।

------------------------------------------------------------------------

## ৮. Deadlock Detection

Deadlock Detection পদ্ধতিতে System-কে আগে Resource বরাদ্দ করতে দেওয়া হয়।
পরে নির্দিষ্ট Algorithm ব্যবহার করে Deadlock হয়েছে কি না পরীক্ষা করা হয়।

### Prevention/Avoidance-এর সঙ্গে পার্থক্য

-   Prevention: Deadlock হওয়ার শর্ত ভেঙে দেওয়া।
-   Avoidance: Resource বরাদ্দের সময় Unsafe State এড়ানো।
-   Detection: Deadlock ঘটেছে কি না পরে শনাক্ত করা।

Resource-এর একাধিক Instance থাকলে Detection-এর জন্য Available, Allocation
ও Request-এর মতো তথ্য ব্যবহার করা যায়।

------------------------------------------------------------------------

## ৯. Deadlock Recovery

Deadlock শনাক্ত হওয়ার পর System-কে স্বাভাবিক অবস্থায় ফিরিয়ে আনার পদ্ধতিকে
Recovery বলে।

প্রধান পদ্ধতি:

### ৯.১ Process Termination

-   Deadlock-এ জড়িত সব Process বন্ধ করা।
-   অথবা একবারে একটি Process বন্ধ করে Deadlock দূর হয়েছে কি না পরীক্ষা করা।

### ৯.২ Resource Preemption

কোনো Process-এর কাছ থেকে Resource ফিরিয়ে নিয়ে অন্য Process-কে দেওয়া। এতে
Victim Selection, Rollback এবং Starvation-এর মতো বিষয় বিবেচনা করতে হয়।

### ৯.৩ Rollback

Process-কে আগের কোনো নিরাপদ অবস্থায় ফিরিয়ে নিয়ে পুনরায় চালানো।

------------------------------------------------------------------------

## ১০. Deadlock vs Starvation vs Livelock

  -----------------------------------------------------------------------
  বিষয়              Deadlock          Starvation        Livelock
  ----------------- ----------------- ----------------- -----------------
  অর্থ               Process-গুলো একে   কোনো Process দীর্ঘ Process সক্রিয়
                    অপরের জন্য আটকে    সময় Resource পায়  থাকে, কিন্তু কাজ
                    থাকে              না                এগোয় না

  অবস্থা             অগ্রগতি বন্ধ        কোনো Process      বারবার State
                                      বঞ্চিত             পরিবর্তন, কিন্তু
                                                        কার্যকর অগ্রগতি নেই

  কারণ              Circular Resource Scheduling বা     Process-গুলোর
                    Waiting           Resource          প্রতিক্রিয়ায় বারবার
                                      Allocation-এ      পরিবর্তন
                                      অগ্রাধিকার বৈষম্য   

  সমাধানের ধারণা    Prevention,       Fair Scheduling,  Coordination ও
                    Avoidance,        Aging             Retry Strategy
                    Detection &                         উন্নত করা
                    Recovery                            
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## ১১. গুরুত্বপূর্ণ MCQ

### প্রশ্ন ১

How many necessary conditions are required for deadlock?

-   ক. ২
-   খ. ৩
-   গ. ৪
-   ঘ. ৫

**উত্তর: গ. ৪**

### প্রশ্ন ২

Which algorithm is used for Deadlock Avoidance?

-   ক. FIFO
-   খ. Banker's Algorithm
-   গ. Round Robin
-   ঘ. FCFS

**উত্তর: খ. Banker's Algorithm**

### প্রশ্ন ৩

Which condition states that a resource cannot be forcibly taken away?

-   ক. Mutual Exclusion
-   খ. Circular Wait
-   গ. Hold and Wait
-   ঘ. No Preemption

**উত্তর: ঘ. No Preemption**

### প্রশ্ন ৪

Which condition can be broken by imposing a total ordering of resources?

-   ক. Circular Wait
-   খ. Mutual Exclusion
-   গ. Hold and Wait
-   ঘ. No Preemption

**উত্তর: ক. Circular Wait**

### প্রশ্ন ৫

An Unsafe State always means:

-   ক. Deadlock has occurred
-   খ. Deadlock is impossible
-   গ. Deadlock may occur
-   ঘ. All processes are completed

**উত্তর: গ. Deadlock may occur**

### প্রশ্ন ৬

Deadlock Prevention works by:

-   ক. Using Banker's Algorithm
-   খ. Breaking at least one necessary condition
-   গ. Increasing CPU speed
-   ঘ. Increasing RAM

**উত্তর: খ. Breaking at least one necessary condition**

### প্রশ্ন ৭

The four necessary conditions for deadlock are collectively known as:

-   ক. Coffman Conditions
-   খ. Peterson Conditions
-   গ. Dekker Conditions
-   ঘ. Scheduling Conditions

**উত্তর: ক. Coffman Conditions**

### প্রশ্ন ৮

Which of the following is NOT a necessary condition for deadlock?

-   ক. Mutual Exclusion
-   খ. Hold and Wait
-   গ. Circular Wait
-   ঘ. Context Switching

**উত্তর: ঘ. Context Switching**

### প্রশ্ন ৯

An Unsafe State is:

-   ক. Always a Deadlock
-   খ. Not necessarily a Deadlock
-   গ. Always a Safe State
-   ঘ. A completed state

**উত্তর: খ. Not necessarily a Deadlock**

### প্রশ্ন ১০

Which technique is used after detecting a deadlock to restore the
system?

-   ক. Recovery
-   খ. Compilation
-   গ. Paging
-   ঘ. Spooling

**উত্তর: ক. Recovery**

------------------------------------------------------------------------

## ১২. এক নজরে Quick Revision

  প্রশ্ন/Keyword                      উত্তর
  --------------------------------- ----------------------------------
  Deadlock-এর Necessary Condition   ৪টি
  চারটি Condition-এর নাম            Coffman Conditions
  Deadlock Avoidance Algorithm      Banker's Algorithm
  Prevention-এর মূলনীতি              একটি Necessary Condition ভাঙা
  Avoidance-এর মূলনীতি               Safe State বজায় রাখা
  Safe Sequence                     Process শেষ করার নিরাপদ ক্রম
  Unsafe State                      Deadlock হতে পারে, তবে নিশ্চিত নয়
  Circular Wait ভাঙার উপায়          Resource Ordering
  Deadlock শনাক্ত করার পদ্ধতি         Detection
  Deadlock-এর পর সমাধান             Recovery
  Deadlock-এর Resource Graph        Resource Allocation Graph (RAG)

### শেষ মুহূর্তের মনে রাখার কৌশল

-   **Prevention → Condition ভাঙো**
-   **Avoidance → Safe State যাচাই করো**
-   **Banker's Algorithm → Avoidance**
-   **Detection → Deadlock হয়েছে কি না খুঁজে বের করো**
-   **Recovery → Deadlock থেকে বের হও**
-   **Unsafe ≠ Deadlock**

------------------------------------------------------------------------

**Study Tip:** প্রথমে চারটি Necessary Condition মুখস্থ না করে উদাহরণসহ বুঝে
নাও। এরপর Prevention বনাম Avoidance এবং Safe State বনাম Unsafe State-এর
পার্থক্য অনুশীলন করো। এই অংশগুলো থেকে MCQ তৈরি করা সহজ।
