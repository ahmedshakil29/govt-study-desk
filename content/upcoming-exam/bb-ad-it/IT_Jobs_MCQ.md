# IT Jobs Preparation Hub — Most Important MCQs, সেট ২ (প্রশ্ন ১–৩৮)

**মোট প্রশ্ন:** ৩৮টি
**যাচাইয়ের তারিখ:** ১ ডিসেম্বর ২০২৬
**অপশন চিহ্ন:** PDF-এর A, B, C, D = এই ফাইলের ক, খ, গ, ঘ

## যাচাইয়ের ফলাফল

### ক) PDF-এর উত্তরে ভুল বা অসম্পূর্ণতা

| প্রশ্ন | PDF-এর উত্তর | সঠিক মূল্যায়ন                                                                                                                                                                               |
| ------ | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ১০     | ঘ (Boolean)  | প্রচলিত সংজ্ঞা (semaphore একটি non-negative integer) অনুযায়ী উত্তর **গ (Negative)**। binary semaphore 0/1 মান নেয়, তাই "Boolean" উত্তরটি দুর্বল। তবে কিছু implementation-এ মান ঋণাত্মক হয় |
| ৩২     | খ (LIFO)     | **খ ও ঘ (FILO)** দুটোই সঠিক; একই নীতি                                                                                                                                                        |
| ৩৩     | খ (FIFO)     | **খ ও ঘ (LILO)** দুটোই সঠিক; একই নীতি                                                                                                                                                        |

### খ) শর্তসাপেক্ষ বা সতর্কতার প্রশ্ন (⚠️)

| প্রশ্ন | মন্তব্য                                                                                                          |
| ------ | ---------------------------------------------------------------------------------------------------------------- |
| ৪      | chain linked list হলে O(n); balanced tree ব্যবহার করলে আলাদা                                                     |
| ৭      | non-preemptive ক্ষেত্রে SJF সর্বনিম্ন দেয় যখন সব process একসাথে আসে; ভিন্ন arrival time ও preemption থাকলে SRTF |
| ৯      | মূল পরিস্থিতি অপর্যাপ্ত memory, প্রত্যক্ষ লক্ষণ excessive paging                                                 |
| ১৩     | "সব record" বলতে দুই table-এর সব row ধরা হয়েছে                                                                  |
| ১৯     | DNS TCP-ও ব্যবহার করে; "primarily" UDP                                                                           |
| ২১     | কিছু মডেলে প্রথম ধাপ Planning (অপশনে নেই)                                                                        |
| ২৯     | Quick Sort-ও average O(n log n), তবে অপশনে নেই                                                                   |
| ৩০     | সব element সমান হলে কিছু partition পদ্ধতিতেও O(n²) হয়                                                           |

---

### ১. Time complexity of Merge Sort?

- ক. O(n)
- **খ. O(n log n)** ✅
- গ. O(n²)
- ঘ. O(log n)

**ব্যাখ্যা:** Merge Sort divide and conquer পদ্ধতি: array দুই ভাগ করে, প্রতিটি ভাগ sort করে, তারপর merge করে। Best, average ও worst তিন ক্ষেত্রেই O(n log n)।

**সমাধান:**

সূত্র: T(n) = 2T(n/2) + O(n)

প্রতি স্তরে merge-এর কাজ = O(n)

স্তর সংখ্যা ≈ log₂ n

মোট = n × log₂ n

∴ সময় = **O(n log n)**

**যাচাই:**

n = 8 হলে ভাগ: 8 → 4 → 2 → 1

merge স্তর = 3 = log₂ 8

মোট কাজ ≈ 8 × 3 = 24 ✓

**ভুল অপশন:**

- ক. O(n): সাধারণ comparison sort এত দ্রুত সব ক্ষেত্রে হতে পারে না।
- গ. O(n²): Bubble বা Selection Sort-এর মতো।
- ঘ. O(log n): সব element দেখতেই O(n) লাগে।

---

### ২. Which data structure is used in recursion?

- ক. Queue
- খ. Heap
- **গ. Stack** ✅
- ঘ. Graph

**ব্যাখ্যা:** প্রতিটি recursive call-এর parameter, local variable ও return address **call stack**-এ রাখা হয়। শেষে ডাকা call আগে শেষ হয় (LIFO)। base case না থাকলে stack overflow হতে পারে।

উদাহরণ: `fact(3)` → `fact(2)` → `fact(1)`; ফেরার সময় উল্টো ক্রমে।

**ভুল অপশন:**

- ক. Queue: FIFO, recursion-এর ক্রমের সাথে মেলে না।
- খ. Heap: dynamic memory বা priority queue-এর জন্য।
- ঘ. Graph: সম্পর্ক প্রকাশের স্ট্রাকচার।

---

### ৩. BFS traversal uses:

- ক. Stack
- **খ. Queue** ✅
- গ. Priority Queue
- ঘ. Tree

**ব্যাখ্যা:** **Breadth First Search** স্তর অনুযায়ী node দেখে। যে node আগে আবিষ্কৃত হয়, সেটি আগে প্রক্রিয়া করতে Queue (FIFO) লাগে। সময় O(V + E)।

**ভুল অপশন:**

- ক. Stack: DFS-এ।
- গ. Priority Queue: Dijkstra বা Prim-এ।
- ঘ. Tree: traversal-এর সহায়ক ডেটা স্ট্রাকচার নয়।

---

### ৪. Worst case search in Hash Table (with chaining)?

- ক. O(1)
- খ. O(log n)
- **গ. O(n)** ✅
- ঘ. O(n log n)

**ব্যাখ্যা:** সব key একই bucket-এ পড়লে chain-এ n টি element থাকে। তখন খুঁজতে একটি একটি করে দেখতে হয়।

**সমাধান:**

সূত্র: search সময় = O(1 + chain-এর দৈর্ঘ্য)

worst case-এ chain-এর দৈর্ঘ্য = n

সময় = O(1 + n)

= **O(n)**

**যাচাই:**

5টি key একই slot-এ থাকলে

শেষেরটি খুঁজতে তুলনা = 5 = n ✓

⚠️ **নোট:** এটি linked list chaining ধরে। chain-কে balanced tree করলে (যেমন Java 8-এর HashMap-এ শর্তসাপেক্ষে) worst case O(log n) হতে পারে।

**ভুল অপশন:**

- ক. O(1): average case।
- খ. O(log n): tree-ভিত্তিক bucket-এ।
- ঘ. O(n log n): একটি search-এ এত লাগে না।

---

### ৫. Dijkstra algorithm cannot handle:

- ক. Directed graph
- খ. Undirected graph
- **গ. Negative weight** ✅
- ঘ. Weighted graph

**ব্যাখ্যা:** Dijkstra ধরে নেয়, কোনো vertex-এর সর্বনিম্ন দূরত্ব একবার চূড়ান্ত হলে পরে আর কমবে না। **negative edge** থাকলে এই অনুমান ভেঙে যেতে পারে। তখন **Bellman-Ford** ব্যবহার করা হয়।

উদাহরণ: A→B = 2, A→C = 3, C→B = −2। প্রকৃত A→B দূরত্ব 1, কিন্তু Dijkstra আগেই B-কে 2 ধরে চূড়ান্ত করতে পারে।

**ঘটনাক্রম:** Edsger W. Dijkstra ১৯৫৬ সালে অ্যালগরিদমটি উদ্ভাবন ও ১৯৫৯ সালে প্রকাশ করেন।

**ভুল অপশন:** directed, undirected ও non-negative weighted graph-এ Dijkstra কাজ করে।

---

### ৬. Deadlock necessary conditions are:

- ক. 2
- খ. 3
- **গ. 4** ✅
- ঘ. 5

**ব্যাখ্যা:** Coffman-এর চারটি শর্ত:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

চারটি একসাথে থাকা deadlock-এর জন্য প্রয়োজনীয়; যেকোনো একটি ভাঙলে deadlock প্রতিরোধ হয়।

**ঘটনাক্রম:** ১৯৭১ সালে E. G. Coffman ও সহগবেষকরা শর্তগুলো সুসংবদ্ধ করেন।

**ভুল অপশন:** 2, 3 বা 5 প্রচলিত তত্ত্বের সাথে মেলে না।

---

### ৭. Which scheduling gives the minimum average waiting time?

- ক. FCFS
- **খ. SJF** ✅
- গ. RR
- ঘ. Priority

**ব্যাখ্যা:** **Shortest Job First** ছোট burst time-এর process আগে চালায়, ফলে পেছনের process-গুলোর মোট অপেক্ষা কমে।

**সমাধান:**

সূত্র: গড় waiting time = মোট waiting time ÷ process সংখ্যা

ধরি, burst time: P1 = 6, P2 = 2, P3 = 4 (সবাই সময় 0-তে আসে)

FCFS ক্রম P1, P2, P3

waiting = 0, 6, 8

গড় = 14 ÷ 3

≈ 4.67

SJF ক্রম P2, P3, P1

waiting = 0, 2, 6

গড় = 8 ÷ 3

≈ **2.67**

⚠️ **নোট:** সব process একসাথে এলে non-preemptive SJF সর্বনিম্ন গড় দেয়। ভিন্ন arrival time ও preemption অনুমোদিত হলে সর্বোত্তম হলো **SRTF** (preemptive SJF)। বাস্তবে burst time আগে জানা কঠিন।

**যাচাই:**

6 ও 2 অদলবদল করলে ছোট কাজ আগে যায়

গড় 4.67 থেকে SJF ক্রমে 2.67-এ নামে ✓

**ভুল অপশন:**

- ক. FCFS: convoy effect-এ গড় অপেক্ষা বাড়তে পারে।
- গ. RR: response time ভালো, গড় waiting সর্বনিম্ন হওয়ার নিশ্চয়তা নেই।
- ঘ. Priority: priority burst time-এর সাথে নাও মিলতে পারে।

---

### ৮. Page fault occurs when:

- ক. Page in RAM
- **খ. Page not in RAM** ✅
- গ. CPU busy
- ঘ. Cache miss

**ব্যাখ্যা:** Process এমন page চাইলে যা বর্তমানে physical memory-তে নেই, **page fault** হয়। OS বৈধতা যাচাই করে disk থেকে page আনে, page table হালনাগাদ করে এবং instruction আবার চালায়।

**ভুল অপশন:**

- ক: page RAM-এ বৈধভাবে থাকলে সাধারণত fault হয় না।
- গ. CPU busy: এর সাথে সম্পর্ক নেই।
- ঘ. Cache miss: data cache-এ নেই, কিন্তু RAM-এ থাকতে পারে।

---

### ৯. Thrashing is caused by:

- ক. High CPU usage
- খ. Low memory
- **গ. Excessive paging** ✅
- ঘ. Deadlock

**ব্যাখ্যা:** Process-গুলো যথেষ্ট frame না পেলে বারবার page fault হয় এবং system কাজের চেয়ে paging-এ বেশি সময় দেয়। এটাই **thrashing**; এতে CPU utilization কমে যায়।

⚠️ **নোট:** অপশন খ-ও সম্পর্কিত, কারণ অপর্যাপ্ত memory থেকেই অতিরিক্ত paging শুরু হয়। তবে thrashing সাধারণত excessive paging দিয়ে সংজ্ঞায়িত হয়, তাই **গ** সবচেয়ে উপযুক্ত।

**ভুল অপশন:**

- ক. High CPU usage: thrashing-এ CPU utilization বরং কমে।
- খ. Low memory: উপরের নোট দেখো।
- ঘ. Deadlock: আলাদা সমস্যা।

---

### ১০. Semaphore value cannot be:

- ক. 0
- খ. Positive
- **গ. Negative** ✅ _(প্রচলিত/classical সংজ্ঞা অনুযায়ী)_
- ঘ. Boolean _(PDF-এর উত্তর; যুক্তিটি দুর্বল)_

**ব্যাখ্যা:** Classical সংজ্ঞায় semaphore একটি **non-negative integer**। `wait()` মান কমায়, তবে মান 0 হলে অপেক্ষা করে; `signal()` মান বাড়ায়। তাই এই সংজ্ঞায় মান ঋণাত্মক হয় না।

```c
wait(S) {
    while (S <= 0)
        ;          // অপেক্ষা
    S--;
}
signal(S) {
    S++;
}
```

(এখানে `wait` ও `signal` atomic ধরা হয়।)

⚠️ **নোট:**

- Blocking (no busy waiting) implementation-এ `wait()` আগে মান কমায়, তাই মান **ঋণাত্মক হতে পারে**। তখন তার পরম মান অপেক্ষমাণ process-এর সংখ্যা বোঝায়।
- **Binary semaphore** কেবল 0 ও 1 নেয়, যা boolean-এর মতো আচরণ করে। তাই "cannot be Boolean" বলা দুর্বল।
- PDF-এর পক্ষে একমাত্র যুক্তি: general semaphore-এর data type integer, boolean নয়।
- পরীক্ষায় প্রশ্নকর্তা কোন সংজ্ঞা ধরেছেন তা গুরুত্বপূর্ণ। অন্য নির্দেশনা না থাকলে **গ** বেশি যুক্তিযুক্ত।

**ঘটনাক্রম:** Edsger W. Dijkstra আনুমানিক ১৯৬২–৬৩ সালে semaphore উদ্ভাবন করেন।

**ভুল অপশন:**

- ক. 0: বৈধ মান; resource খালি নেই বোঝায়।
- খ. Positive: বৈধ মান; কতটি resource পাওয়া যাবে বোঝায়।

---

### ১১. 3NF removes:

- ক. Partial dependency
- **খ. Transitive dependency** ✅
- গ. Multivalued dependency
- ঘ. Redundancy

**ব্যাখ্যা:** **3NF** = 2NF + non-prime attribute-এর transitive dependency নেই।

উদাহরণ: `Student(ID, DeptID, DeptName)`-এ ID → DeptID → DeptName। সমাধান: `Student(ID, DeptID)` ও `Department(DeptID, DeptName)`।

**ভুল অপশন:**

- ক. Partial dependency: 2NF দূর করে।
- গ. Multivalued dependency: 4NF দূর করে।
- ঘ. Redundancy: 3NF তা কমায়, কিন্তু সব redundancy দূর করার নিশ্চয়তা দেয় না।

---

### ১২. ACID property ensuring durability means:

- ক. Data can change
- **খ. Data permanent after commit** ✅
- গ. No duplication
- ঘ. Atomic transaction

**ব্যাখ্যা:** **Durability** অনুযায়ী commit হওয়া পরিবর্তন system crash-এর পরও থাকবে। সাধারণত Write-Ahead Log ও recovery পদ্ধতি দিয়ে এটি নিশ্চিত করা হয়।

**ভুল অপশন:**

- ক: ডেটা পরিবর্তনযোগ্য হওয়া durability নয়।
- গ: duplication রোধ constraint বা normalization-এর বিষয়।
- ঘ: এটি Atomicity।

---

### ১৩. Which join returns all records?

- ক. INNER
- খ. LEFT
- **গ. FULL OUTER** ✅
- ঘ. CROSS

**ব্যাখ্যা:** **FULL OUTER JOIN** দুই table-এর সব row দেয়; যেখানে মিল নেই সেখানে অন্য পাশের column-এ NULL থাকে।

```sql
SELECT s.name, d.dept_name
FROM students s
FULL OUTER JOIN departments d ON s.dept_id = d.id;
```

⚠️ **নোট:** CROSS JOIN সব সম্ভাব্য জোড়া (Cartesian product) দেয়, যা এখানে চাওয়া অর্থ নয়। MySQL সরাসরি FULL OUTER JOIN সমর্থন করে না; সাধারণত LEFT ও RIGHT JOIN-এর UNION দিয়ে করা হয়।

**ভুল অপশন:**

- ক. INNER: কেবল মিল থাকা row।
- খ. LEFT: বামের সব row, ডানের কেবল মিল থাকা row।
- ঘ. CROSS: Cartesian product।

---

### ১৪. SQL clause used to filter grouped data:

- ক. WHERE
- খ. GROUP BY
- **গ. HAVING** ✅
- ঘ. ORDER BY

**ব্যাখ্যা:** **HAVING** group তৈরির পর শর্ত প্রয়োগ করে এবং aggregate function ব্যবহার করতে পারে।

```sql
SELECT dept, AVG(salary)
FROM employees
GROUP BY dept
HAVING AVG(salary) > 50000;
```

**ভুল অপশন:**

- ক. WHERE: group করার আগে row filter করে।
- খ. GROUP BY: group তৈরি করে।
- ঘ. ORDER BY: ফলাফল সাজায়।

---

### ১৫. Index is used to:

- ক. Increase redundancy
- **খ. Improve query speed** ✅
- গ. Normalize table
- ঘ. Reduce memory

**ব্যাখ্যা:** **Index** (যেমন B-Tree) পুরো table না ঘেঁটে row খুঁজতে সাহায্য করে। বিনিময়ে বাড়তি storage লাগে এবং write অপারেশন কিছুটা ধীর হতে পারে।

```sql
CREATE INDEX idx_name ON students(name);
```

**ভুল অপশন:**

- ক: redundancy বাড়ানো উদ্দেশ্য নয়।
- গ: normalization টেবিল ডিজাইনের কাজ।
- ঘ: index বরং বাড়তি জায়গা নেয়।

---

### ১৬. TCP provides:

- ক. Unreliable delivery
- খ. Connectionless
- **গ. Reliable delivery** ✅
- ঘ. Broadcast

**ব্যাখ্যা:** **TCP** connection-oriented প্রোটোকল। sequence number, acknowledgment, retransmission ও checksum দিয়ে ডেটা ক্রমানুসারে ও নির্ভরযোগ্যভাবে পৌঁছানোর ব্যবস্থা করে।

**ভুল অপশন:**

- ক ও খ: UDP-র বৈশিষ্ট্য।
- ঘ. Broadcast: TCP কেবল point-to-point।

---

### ১৭. IP works at:

- ক. Data link
- **খ. Network** ✅
- গ. Transport
- ঘ. Session

**ব্যাখ্যা:** **IP (Internet Protocol)** OSI-র Network layer (Layer 3)-এ logical addressing ও packet forwarding করে।

**ভুল অপশন:**

- ক. Data link: MAC address, Ethernet।
- গ. Transport: TCP, UDP।
- ঘ. Session: session নিয়ন্ত্রণ।

---

### ১৮. Port number size:

- ক. 8 bit
- **খ. 16 bit** ✅
- গ. 32 bit
- ঘ. 64 bit

**ব্যাখ্যা:** TCP ও UDP header-এ port field 16 bit।

**সমাধান:**

সূত্র: মোট মান = 2ᵇ

মোট port = 2¹⁶

= 65,536

পরিসর = **0 থেকে 65535**

**যাচাই:**

65535 + 1 = 65536 ✓

**ভুল অপশন:** 8 bit-এ কেবল 256টি মান; 32 ও 64 bit port-এর আকার নয়।

---

### ১৯. DNS primarily uses:

- ক. TCP
- **খ. UDP** ✅
- গ. HTTP
- ঘ. FTP

**ব্যাখ্যা:** DNS-এর সাধারণ query সচরাচর **UDP port 53**-এ যায়, কারণ এতে connection স্থাপনের বাড়তি খরচ নেই।

⚠️ **নোট:** বড় বা truncated response ও zone transfer-এ DNS **TCP** ব্যবহার করে। RFC 7766 অনুযায়ী general-purpose implementation-কে দুটোই সমর্থন করতে হবে। DNS over HTTPS-এর মতো আধুনিক পদ্ধতিও আছে।

**ভুল অপশন:**

- ক. TCP: ব্যবহৃত হয়, তবে "primarily" নয়।
- গ. HTTP: ওয়েবের প্রোটোকল।
- ঘ. FTP: ফাইল স্থানান্তরের প্রোটোকল।

---

### ২০. Subnet mask 255.255.255.0 equals:

- ক. /16
- **খ. /24** ✅
- গ. /8
- ঘ. /32

**ব্যাখ্যা:** CIDR সংখ্যা হলো subnet mask-এ থাকা 1 bit-এর সংখ্যা।

**সমাধান:**

সূত্র: prefix = mask-এর মোট 1 bit

255 = 11111111 (8 bit)

0 = 00000000 (0 bit)

prefix = 8 + 8 + 8 + 0

= 24

∴ **/24**

**যাচাই:**

host bit = 32 − 24 = 8

usable host = 2⁸ − 2 = 254 ✓

**ভুল অপশন:**

- ক. /16: 255.255.0.0
- গ. /8: 255.0.0.0
- ঘ. /32: 255.255.255.255

---

### ২১. First step of SDLC:

- ক. Coding
- খ. Testing
- **গ. Requirement analysis** ✅
- ঘ. Deployment

**ব্যাখ্যা:** দেওয়া অপশনগুলোর মধ্যে requirement analysis সবার আগে। এখানে চাহিদা সংগ্রহ ও SRS তৈরি করা হয়।

**ঘটনাক্রম:** Requirement Analysis → Design → Coding → Testing → Deployment → Maintenance

⚠️ **নোট:** অনেক বর্ণনায় প্রথম ধাপ **Planning** বা feasibility study, যা অপশনে নেই।

**ভুল অপশন:** Coding, Testing ও Deployment পরের ধাপ।

---

### ২২. Black box testing checks:

- ক. Code
- খ. Logic
- **গ. Functionality** ✅
- ঘ. Structure

**ব্যাখ্যা:** **Black-box testing**-এ ভেতরের code না জেনে input ও output দিয়ে কার্যকারিতা যাচাই করা হয়। কৌশল: Equivalence Partitioning ও Boundary Value Analysis।

**ভুল অপশন:** Code, ভেতরের Logic ও Structure পরীক্ষা **White-box testing**-এর কাজ।

---

### ২৩. Agile emphasizes:

- ক. Documentation
- **খ. Customer collaboration** ✅
- গ. Fixed plan
- ঘ. No testing

**ব্যাখ্যা:** Agile Manifesto-র অন্যতম মূল্যবোধ "Customer collaboration over contract negotiation"। বাকি তিনটি মানুষ ও যোগাযোগ, working software এবং পরিবর্তনে সাড়া দেওয়াকে গুরুত্ব দেয়।

**ঘটনাক্রম:** ২০০১ সালে ১৭ জন সফটওয়্যার বিশেষজ্ঞ Utah-এর Snowbird-এ manifesto তৈরি করেন।

**ভুল অপশন:**

- ক: documentation-এর চেয়ে working software বেশি গুরুত্ব পায়।
- গ: Agile পরিবর্তন গ্রহণ করে।
- ঘ: Agile-এ নিয়মিত testing হয়।

---

### ২৪. 8:1 MUX requires select lines:

- ক. 2
- **খ. 3** ✅
- গ. 4
- ঘ. 8

**ব্যাখ্যা:** Multiplexer select line-এর মান অনুযায়ী একটি input বেছে output দেয়।

**সমাধান:**

সূত্র: 2ˢ = N

2ˢ = 8

2ˢ = 2³

∴ s = **3**

**যাচাই:**

3 bit-এ সংমিশ্রণ 000 থেকে 111 = 8টি ✓

**ভুল অপশন:** 2টি line দিয়ে 4:1, 4টি দিয়ে 16:1 MUX। 8 হলো input সংখ্যা।

---

### ২৫. XOR gate output is 1 when:

- ক. Inputs same
- **খ. Inputs different** ✅
- গ. Both 0
- ঘ. Both 1

**ব্যাখ্যা:** দুই-input XOR-এ input ভিন্ন হলে output 1। Y = A'B + AB'

| A   | B   | A ⊕ B |
| --- | --- | ----- |
| 0   | 0   | 0     |
| 0   | 1   | 1     |
| 1   | 0   | 1     |
| 1   | 1   | 0     |

**ভুল অপশন:** input একই হলে, অর্থাৎ দুটোই 0 বা দুটোই 1 হলে output 0।

---

### ২৬. TCP uses which mechanism for reliability?

- ক. Checksum only
- **খ. Acknowledgement & Retransmission** ✅
- গ. Routing
- ঘ. Fragmentation

**ব্যাখ্যা:** প্রাপক **ACK** পাঠায়। নির্দিষ্ট সময়ে ACK না এলে বা duplicate ACK থেকে loss বোঝা গেলে প্রেরক **retransmit** করে। সাথে sequence number ও checksum-ও কাজ করে।

**ভুল অপশন:**

- ক: checksum ত্রুটি শনাক্ত করে, কিন্তু একা delivery নিশ্চিত করে না।
- গ. Routing: Network layer-এর কাজ।
- ঘ. Fragmentation: বড় packet ভাগ করা।

---

### ২৭. Which layer does IP operate on?

- ক. Application
- খ. Transport
- **গ. Network** ✅
- ঘ. Data Link

**ব্যাখ্যা:** IP Network layer-এর প্রোটোকল (TCP/IP মডেলে Internet layer)। কাজ: addressing ও routing-এর জন্য packet বহন।

**ভুল অপশন:**

- ক. Application: HTTP, SMTP।
- খ. Transport: TCP, UDP।
- ঘ. Data Link: Ethernet, MAC।

---

### ২৮. IPv4 address size is

- ক. 16 bits
- **খ. 32 bits** ✅
- গ. 64 bits
- ঘ. 128 bits

**ব্যাখ্যা:** IPv4 address চারটি octet নিয়ে গঠিত, যেমন 10.0.0.1।

**সমাধান:**

সূত্র: মোট bit = octet সংখ্যা × 8

= 4 × 8

= **32 bit**

**যাচাই:**

8 + 8 + 8 + 8 = 32 ✓

**ভুল অপশন:** 128 bit হলো IPv6; 16 ও 64 bit IP address-এর আকার নয়।

---

### ২৯. Which sorting has the best average complexity?

- ক. Bubble
- খ. Selection
- **গ. Merge Sort** ✅
- ঘ. Insertion

**ব্যাখ্যা:** দেওয়া অপশনগুলোর মধ্যে কেবল Merge Sort-এর average complexity O(n log n)।

| Algorithm | Average    |
| --------- | ---------- |
| Bubble    | O(n²)      |
| Selection | O(n²)      |
| Merge     | O(n log n) |
| Insertion | O(n²)      |

⚠️ **নোট:** Quick Sort ও Heap Sort-ও average O(n log n), তবে অপশনে নেই।

**ভুল অপশন:** Bubble, Selection ও Insertion Sort average-এ O(n²)।

---

### ৩০. Worst case of Quick Sort occurs when

- **ক. Pivot is smallest/largest** ✅
- খ. Random pivot
- গ. Balanced partition
- ঘ. Equal elements

**ব্যাখ্যা:** প্রতিবার pivot সবচেয়ে ছোট বা বড় হলে এক পাশে 0 এবং অন্য পাশে n − 1 element থাকে।

**সমাধান:**

সূত্র: T(n) = T(n − 1) + O(n)

মোট তুলনা = (n − 1) + (n − 2) + ... + 1

= n(n − 1) / 2

∴ সময় = **O(n²)**

**যাচাই:**

n = 4 হলে 3 + 2 + 1 = 6

4 × 3 / 2 = 6 ✓

⚠️ **নোট:** **সব element সমান** হলে Lomuto partition-এও O(n²) হয়। তবে 3-way partition-এ তা এড়ানো যায়। সব বাস্তবায়নের জন্য প্রযোজ্য সাধারণ শর্ত হিসেবে **ক** সঠিক উত্তর।

**ভুল অপশন:**

- খ. Random pivot: worst case-এর সম্ভাবনা কমায়।
- গ. Balanced partition: O(n log n)।
- ঘ. Equal elements: উপরের নোট দেখো।

---

### ৩১. Time complexity of Binary Search

- ক. O(n)
- **খ. O(log n)** ✅
- গ. O(n log n)
- ঘ. O(1)

**ব্যাখ্যা:** Sorted ডেটায় প্রতি ধাপে অনুসন্ধানের পরিসর অর্ধেক হয়। Worst ও average O(log n), best O(1)।

**সমাধান:**

সূত্র: T(n) = T(n/2) + O(1)

k ধাপ পরে n / 2ᵏ = 1

2ᵏ = n

k = log₂ n

∴ সময় = **O(log n)**

**যাচাই:**

n = 32 হলে 32 → 16 → 8 → 4 → 2 → 1

ধাপ = 5 = log₂ 32 ✓

**ভুল অপশন:**

- ক. O(n): Linear Search।
- গ. O(n log n): দক্ষ sorting।
- ঘ. O(1): কেবল best case।

---

### ৩২. Stack follows

- ক. FIFO
- **খ. LIFO** ✅
- গ. LILO
- **ঘ. FILO** ✅

**ব্যাখ্যা:** Stack-এ সবশেষে ঢোকা element আগে বের হয়: **LIFO (Last In First Out)**। একই কথা উল্টোভাবে বললে প্রথমে ঢোকা element সবশেষে বের হয়: **FILO (First In Last Out)**।

⚠️ **নোট:** দুটোই প্রযুক্তিগতভাবে সঠিক। পরীক্ষায় একটি বেছে নিতে হলে প্রচলিত উত্তর **LIFO** (PDF-এর উত্তর)।

**ভুল অপশন:** FIFO ও LILO হলো Queue-এর নীতি।

---

### ৩৩. Queue follows

- ক. LIFO
- **খ. FIFO** ✅
- গ. FILO
- **ঘ. LILO** ✅

**ব্যাখ্যা:** Queue-তে আগে ঢোকা element আগে বের হয়: **FIFO (First In First Out)**। সমার্থকভাবে শেষে ঢোকা element শেষে বের হয়: **LILO (Last In Last Out)**।

⚠️ **নোট:** দুটোই সঠিক; প্রচলিত উত্তর **FIFO** (PDF-এর উত্তর)। Priority queue এই সরল নিয়ম মানে না।

**ভুল অপশন:** LIFO ও FILO হলো Stack-এর নীতি।

---

### ৩৪. Which data structure is used for BFS?

- ক. Stack
- **খ. Queue** ✅
- গ. Heap
- ঘ. Tree

**ব্যাখ্যা:** BFS আবিষ্কারের ক্রমে node প্রক্রিয়া করে, তাই Queue লাগে।

উদাহরণ: A-র child B, C হলে A দেখার পর B, তারপর C, তারপর তাদের child।

**ভুল অপশন:**

- ক. Stack: DFS-এ।
- গ. Heap: priority queue-তে।
- ঘ. Tree: সহায়ক ডেটা স্ট্রাকচার নয়।

---

### ৩৫. Which data structure is used for DFS?

- **ক. Stack** ✅
- খ. Queue
- গ. Heap
- ঘ. Graph

**ব্যাখ্যা:** **Depth First Search** একটি পথ ধরে যত গভীরে সম্ভব যায়, তারপর ফিরে আসে (backtracking)। এজন্য explicit stack বা recursion-এর call stack ব্যবহৃত হয়।

**ভুল অপশন:**

- খ. Queue: BFS-এ।
- গ. Heap: priority queue-তে।
- ঘ. Graph: DFS যার ওপর চলে, সহায়ক স্ট্রাকচার নয়।

---

### ৩৬. Primary key cannot contain

- ক. Integer
- **খ. Duplicate values** ✅
- গ. Unique values
- ঘ. Not Null

**ব্যাখ্যা:** Primary key প্রতিটি row-কে আলাদাভাবে শনাক্ত করে, তাই duplicate ও NULL কোনোটিই থাকতে পারে না।

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY
);
```

**ভুল অপশন:**

- ক. Integer: primary key integer হতে পারে।
- গ. Unique values: এটি আবশ্যিক।
- ঘ. Not Null: এটি আবশ্যিক বৈশিষ্ট্য ("NULL" থাকতে পারে না, কিন্তু অপশনে "Not Null" লেখা)।

---

### ৩৭. Which normal form removes partial dependency?

- ক. 1NF
- **খ. 2NF** ✅
- গ. 3NF
- ঘ. BCNF

**ব্যাখ্যা:** Composite candidate key-র অংশবিশেষের ওপর কোনো non-prime attribute নির্ভর করলে তা partial dependency। **2NF** = 1NF + partial dependency নেই।

উদাহরণ: `Enrollment(StudentID, CourseID, StudentName)`-এ StudentID → StudentName। তাই `Student(StudentID, StudentName)` আলাদা করতে হয়।

**ভুল অপশন:**

- ক. 1NF: atomic value নিশ্চিত করে।
- গ ও ঘ: এগুলোতেও partial dependency থাকে না, তবে প্রথম দূর করে 2NF।

---

### ৩৮. Which normal form removes transitive dependency?

- ক. 2NF
- **খ. 3NF** ✅
- গ. 1NF
- ঘ. BCNF

**ব্যাখ্যা:** Key → non-key → non-key ধরনের নির্ভরতা **3NF**-এ দূর করা হয়।

উদাহরণ: `Employee(EmpID, DeptID, DeptLocation)`-এ EmpID → DeptID → DeptLocation। তাই `Department(DeptID, DeptLocation)` আলাদা করা হয়।

**ভুল অপশন:**

- ক. 2NF: partial dependency দূর করে।
- গ. 1NF: atomic value।
- ঘ. BCNF: আরও কঠোর ধাপ; প্রথম দূর করে 3NF।

---

# IT Jobs Preparation Hub — MCQ সমাধান (প্রশ্ন ৩৯–৭৯)

> আপলোড করা অংশে মোট **৪১টি** প্রশ্ন আছে। ৪০টি পূর্ণাঙ্গ। ৭৯ নম্বর প্রশ্নের অপশন ও উত্তর আপলোড করা পৃষ্ঠায় নেই।
> উৎসের A, B, C, D অপশন এখানে যথাক্রমে ক, খ, গ, ঘ।

## যাচাইয়ের ফলাফল: ভুল উত্তরের টেবিল

| প্রশ্ন | PDF-এর উত্তর | সঠিক উত্তর         | মন্তব্য                      |
| ------ | ------------ | ------------------ | ---------------------------- |
| ৩৯–৭৮  | —            | —                  | কোনো ভুল উত্তর পাওয়া যায়নি |
| ৭৯     | দেওয়া নেই   | নির্ধারণ করা হয়নি | অপশন অনুপস্থিত               |

## ⚠️ যেগুলোতে সতর্ক থাকবে

| প্রশ্ন | কেন                                                                |
| ------ | ------------------------------------------------------------------ |
| ৪১     | LFU-র কিছু বাস্তবায়নেও anomaly হতে পারে                           |
| ৪৪     | Flow control-এর window আর congestion window আলাদা                  |
| ৫০     | তালিকার বাইরের contiguous allocation-এও external fragmentation হয় |
| ৫৬     | SJF-এর optimality শর্তসাপেক্ষ                                      |
| ৫৭     | Height-এর সংজ্ঞাভেদে উত্তর n অথবা n−1                              |
| ৬০     | calloc() ও realloc()-ও ব্যবহৃত হয়                                 |
| ৬৪     | তালিকার বাইরেও unstable sort আছে                                   |
| ৬৫     | Classful addressing এখন ঐতিহাসিক                                   |
| ৬৬     | DBMS ভেদে বাস্তব আচরণ কিছুটা ভিন্ন                                 |
| ৭৩     | BCNF-ও এই ধরনের নির্ভরতা দূর করে                                   |
| ৭৯     | প্রশ্নটি অসম্পূর্ণ                                                 |

---

### ৩৯. Which command removes table structure?

- ক. DELETE
- **খ. DROP** ✅
- গ. TRUNCATE
- ঘ. REMOVE

**ব্যাখ্যা:** `DROP TABLE` টেবিলের ডেটা, গঠন (schema), index ও constraint সবসহ টেবিলটি মুছে ফেলে। এটি DDL command।

উদাহরণ: `DROP TABLE student;`

**ভুল অপশন:**

- DELETE: DML command। সারি মোছে, গঠন থাকে। `WHERE` ব্যবহার করা যায়।
- TRUNCATE: সব সারি দ্রুত মোছে, কিন্তু গঠন থাকে।
- REMOVE: টেবিল মোছার কোনো standard SQL command নয়।

---

### ৪০. Which symbol is used for pointer in C?

- ক. &
- **খ. \*** ✅
- গ. #
- ঘ. %

**ব্যাখ্যা:** `*` দিয়ে pointer ঘোষণা (`int *p;`) এবং dereference (`*p`) করা হয়।

```c
int x = 10;
int *p = &x;
printf("%d", *p);   /* output: 10 */
```

**ভুল অপশন:**

- &: address-of operator। ভেরিয়েবলের ঠিকানা দেয় (bitwise AND হিসেবেও ব্যবহৃত)।
- #: preprocessor directive, যেমন `#include`।
- %: modulus operator ও format specifier।

---

### ৪১. Which page replacement algorithm may suffer from Belady's anomaly?

- ক. LRU
- **খ. FIFO** ✅
- গ. Optimal
- ঘ. LFU

**ব্যাখ্যা:** Frame সংখ্যা বাড়ালে সাধারণত page fault কমার কথা। কিছু algorithm-এ উল্টো বেড়ে যায়। একে Belady's anomaly বলে। FIFO এর ক্লাসিক উদাহরণ।

**ঘটনাক্রম:** Reference string `1,2,3,4,1,2,5,1,2,3,4,5`

- ১৯৬৯ সালের দিকে László Bélády ও সহকর্মীরা এই ঘটনা প্রকাশ করেন।
- FIFO, ৩ frame → ৯টি page fault।
- FIFO, ৪ frame → ১০টি page fault।

⚠️ **নোট:** LRU ও Optimal হলো stack algorithm, তাই এদের এই সমস্যা হয় না। LFU-র ক্ষেত্রে বাস্তবায়নভেদে (যেমন page বের হলে frequency count শূন্য করা) anomaly হতে পারে। পরীক্ষার প্রচলিত ও সেরা উত্তর FIFO।

**ভুল অপশন:**

- LRU: সবচেয়ে দীর্ঘ সময় অব্যবহৃত page সরায়। Stack algorithm।
- Optimal: ভবিষ্যতে সবচেয়ে দেরিতে লাগবে এমন page সরায়। Stack algorithm।
- LFU: সবচেয়ে কম ব্যবহৃত page সরায়। প্রশ্নের উদ্দিষ্ট উত্তর নয়।

---

### ৪২. Thrashing occurs when

- ক. CPU utilization is high
- **খ. Page faults are very frequent** ✅
- গ. Disk is idle
- ঘ. Cache hit ratio is high

**ব্যাখ্যা:** Process-গুলো তাদের working set রাখার মতো frame না পেলে বারবার page fault হয়। System কাজ করার চেয়ে page swap করতেই বেশি সময় ব্যয় করে। এটিই thrashing। সমাধান: working set model, page-fault frequency নিয়ন্ত্রণ, multiprogramming degree কমানো।

**ঘটনাক্রম:**

1. Multiprogramming degree বাড়ে।
2. প্রতিটি process কম frame পায়।
3. Page fault দ্রুত বাড়ে।
4. Process-গুলো disk I/O-র জন্য অপেক্ষা করে।
5. CPU utilization হঠাৎ কমে যায়।

**ভুল অপশন:**

- CPU utilization high: thrashing-এ এটি কমে।
- Disk idle: বরং paging disk অত্যন্ত ব্যস্ত থাকে।
- Cache hit ratio high: এটি ভালো performance-এর লক্ষণ।

---

### ৪৩. Banker's Algorithm is used for

- ক. Deadlock prevention
- **খ. Deadlock avoidance** ✅
- গ. Deadlock detection
- ঘ. Deadlock recovery

**ব্যাখ্যা:** Edsger Dijkstra-র এই algorithm (১৯৬৫ সালের দিকে) কোনো resource request মঞ্জুর করার আগে দেখে system safe state-এ থাকবে কি না। Safe হলে resource দেয়, না হলে process অপেক্ষা করে। প্রতিটি process-কে আগেই সর্বোচ্চ চাহিদা জানাতে হয়।

সূত্র: `Need = Max − Allocation`

**ভুল অপশন:**

- Prevention: deadlock-এর চারটি শর্তের অন্তত একটি স্থায়ীভাবে ভেঙে দেওয়া।
- Detection: deadlock ঘটার পর তা খুঁজে বের করা।
- Recovery: process বন্ধ বা resource কেড়ে নিয়ে deadlock থেকে বের হওয়া।

---

### ৪৪. In TCP, flow control is handled by

- ক. Congestion window
- **খ. Sliding Window** ✅
- গ. Routing table
- ঘ. TTL

**ব্যাখ্যা:** Receiver প্রতিটি ACK-এর সাথে তার ফাঁকা buffer-এর পরিমাণ (receive window, `rwnd`) জানায়। Sender sliding window পদ্ধতিতে এর বেশি unacknowledged data পাঠায় না। ফলে ধীর receiver অতিরিক্ত data-তে ভেসে যায় না।

⚠️ **নোট:** বাস্তবে পাঠানোর সীমা হলো `min(cwnd, rwnd)`। `rwnd` flow control করে, `cwnd` congestion control করে।

**ভুল অপশন:**

- Congestion window: network-এর ভিড় নিয়ন্ত্রণের জন্য।
- Routing table: packet কোন পথে যাবে তা নির্ধারণ করে।
- TTL: packet-কে অনন্তকাল ঘুরতে দেয় না।

---

### ৪৫. In TCP, congestion control mainly uses

- ক. ARP
- **খ. Slow Start** ✅
- গ. DNS
- ঘ. ICMP

**ব্যাখ্যা:** TCP congestion control-এর প্রধান অংশ: Slow Start, Congestion Avoidance, Fast Retransmit ও Fast Recovery (RFC 5681)। Van Jacobson-এর ১৯৮৮ সালের কাজ এর ভিত্তি।

**ঘটনাক্রম:**

1. ছোট `cwnd` দিয়ে শুরু।
2. প্রতি RTT-তে `cwnd` প্রায় দ্বিগুণ হয়।
3. `ssthresh`-এ পৌঁছালে Congestion Avoidance শুরু হয় (রৈখিক বৃদ্ধি)।
4. Packet loss ধরা পড়লে window কমানো হয়।

**ভুল অপশন:**

- ARP: IP থেকে MAC address বের করে।
- DNS: domain name থেকে IP address বের করে।
- ICMP: error ও diagnostic message পাঠায় (যেমন ping)।

---

### ৪৬. Subnet mask of /26 provides how many usable hosts?

- **ক. 62** ✅
- খ. 64
- গ. 30
- ঘ. 126

**ব্যাখ্যা:** /26 মানে ৩২ bit-এর মধ্যে ২৬টি network bit, বাকিগুলো host bit। Network address ও broadcast address কোনো host-কে দেওয়া যায় না।

**সমাধান:**

```text
সূত্র: Usable host = 2^h − 2, যেখানে h = 32 − prefix

h = 32 − 26
h = 6

মোট address = 2^6
মোট address = 64

Usable host = 64 − 2
Usable host = 62
```

**যাচাই:**

```text
/26 mask          = 255.255.255.192
Block size        = 256 − 192 = 64
প্রথম subnet       = .0 থেকে .63
Network address   = .0
Broadcast address = .63
Host range        = .1 থেকে .62
Host সংখ্যা         = 62 ✔
```

**ভুল অপশন:**

- 64: মোট address, usable নয়।
- 30: /27-এর usable host।
- 126: /25-এর usable host।

---

### ৪৭. Which protocol resolves IP to MAC address?

- ক. RARP
- খ. DNS
- **গ. ARP** ✅
- ঘ. DHCP

**ব্যাখ্যা:** ARP (Address Resolution Protocol, RFC 826, ১৯৮২) একই local network-এ IPv4 address-এর বিপরীতে MAC address খুঁজে দেয়। Request যায় broadcast আকারে, reply আসে সাধারণত unicast আকারে। IPv6-এ এই কাজ করে NDP।

**ভুল অপশন:**

- RARP: উল্টো কাজ, MAC থেকে IP।
- DNS: domain name থেকে IP।
- DHCP: host-কে স্বয়ংক্রিয়ভাবে IP configuration দেয়।

---

### ৪৮. Time complexity of Heap Sort

- ক. O(n²)
- খ. O(log n)
- **গ. O(n log n)** ✅
- ঘ. O(n)

**ব্যাখ্যা:** Heap Sort (J. W. J. Williams, ১৯৬৪) প্রথমে max-heap বানায়, তারপর বারবার root সরিয়ে heap ঠিক করে। Average ও worst case O(n log n)। এটি in-place, কিন্তু stable নয়।

**সমাধান:**

```text
ধাপ ১: Heap তৈরি            = O(n)
ধাপ ২: একবার heapify        = O(log n)
ধাপ ৩: heapify চলে          = n − 1 বার
ধাপ ৪: মোট extraction        = (n − 1) × O(log n)
                          = O(n log n)
মোট সময়                     = O(n) + O(n log n)
                          = O(n log n)
```

**যাচাই:**

```text
ধরি n = 1024
log₂ n  = 10
n log n = 1024 × 10 = 10,240
n²      = 1,048,576
Heap Sort-এর কাজ n log n হারে বাড়ে, n² হারে নয় ✔
```

⚠️ **নোট:** সব key সমান হলে best case O(n) হতে পারে। প্রশ্নে সাধারণ (average/worst) complexity বোঝানো হয়েছে।

**ভুল অপশন:**

- O(n²): Bubble Sort বা Quick Sort-এর worst case।
- O(log n): Binary Search বা একটি heap operation।
- O(n): সাধারণ ক্ষেত্রে comparison sort এত দ্রুত হতে পারে না।

---

### ৪৯. Dijkstra's algorithm is used for

- ক. Minimum Spanning Tree
- **খ. Shortest Path** ✅
- গ. Topological Sort
- ঘ. Network Flow

**ব্যাখ্যা:** Edsger W. Dijkstra ১৯৫৬ সালে algorithm-টি উদ্ভাবন করেন এবং ১৯৫৯ সালে প্রকাশ করেন। এটি একটি source থেকে অন্য সব vertex-এর shortest path বের করে। Edge weight ঋণাত্মক হলে এটি সঠিক ফল নিশ্চিত করে না। Binary heap দিয়ে সময় O((V + E) log V)।

**ভুল অপশন:**

- MST: Prim ও Kruskal algorithm।
- Topological Sort: Kahn's algorithm বা DFS।
- Network Flow: Ford–Fulkerson, Edmonds–Karp।

---

### ৫০. Which memory allocation suffers from external fragmentation?

- ক. Paging
- **খ. Segmentation** ✅
- গ. Virtual memory
- ঘ. Cache

**ব্যাখ্যা:** Segmentation-এ segment-গুলোর আকার অসমান। বরাদ্দ ও মুক্ত করার ফলে memory-তে ছোট ছোট ফাঁকা অংশ তৈরি হয়। মোট ফাঁকা জায়গা যথেষ্ট হলেও একটানা না হওয়ায় নতুন segment বসানো যায় না।

উদাহরণ: 10 KB ও 15 KB আলাদা দুটি ফাঁকা অংশ থাকলে মোট 25 KB, তবু একটানা 20 KB segment বসবে না।

⚠️ **নোট:** Contiguous allocation (variable partition)-এও external fragmentation হয়। অপশনে সেটি নেই।

**ভুল অপশন:**

- Paging: সমান আকারের frame, তাই external fragmentation নেই। Internal fragmentation হতে পারে।
- Virtual memory: একটি সামগ্রিক কৌশল। Paging বা segmentation দিয়ে বাস্তবায়িত হয়।
- Cache: দ্রুতগতির memory, allocation পদ্ধতি নয়।

---

### ৫১. Functional dependency A → B means

- ক. B determines A
- **খ. A uniquely determines B** ✅
- গ. A and B independent
- ঘ. None

**ব্যাখ্যা:** A → B অর্থ দুটি সারিতে A-র মান একই হলে B-র মানও একই হবে। A হলো determinant, B হলো dependent।

উদাহরণ: `student_id → student_name`

**ভুল অপশন:**

- B determines A: এটি B → A, উল্টো দিক।
- Independent: dependency থাকলে স্বাধীন বলা যায় না।
- None: সঠিক অপশন বিদ্যমান।

---

### ৫২. BCNF is stricter than

- ক. 1NF
- খ. 2NF
- গ. 3NF
- **ঘ. All of these** ✅

**ব্যাখ্যা:** Normal form-এর ক্রম: 1NF → 2NF → 3NF → BCNF। BCNF (Boyce ও Codd, ১৯৭৪) 3NF-এর চেয়ে কঠোর, তাই 2NF ও 1NF-এর চেয়েও কঠোর। শর্ত: প্রতিটি non-trivial dependency X → Y-তে X অবশ্যই superkey হবে।

**ভুল অপশন:** ক, খ, গ প্রত্যেকটি আলাদাভাবে সত্য, কিন্তু অসম্পূর্ণ। তাই "All of these" সঠিক।

---

### ৫৩. Which join returns common records only?

- ক. Left Join
- খ. Right Join
- **গ. Inner Join** ✅
- ঘ. Full Join

**ব্যাখ্যা:** Inner Join শুধু সেই সারিগুলো দেয়, যেগুলো দুই টেবিলেই join condition পূরণ করে।

```sql
SELECT * FROM student s
INNER JOIN result r ON s.id = r.student_id;
```

**ভুল অপশন:**

- Left Join: বাম টেবিলের সব সারি এবং ডানের মিল থাকা সারি।
- Right Join: ডান টেবিলের সব সারি এবং বামের মিল থাকা সারি।
- Full Join: দুই টেবিলের সব সারি; মিল না থাকলে NULL।

---

### ৫৪. Indexing improves

- ক. Storage space
- **খ. Query speed** ✅
- গ. Redundancy
- ঘ. Normalization

**ব্যাখ্যা:** Index (সাধারণত B-tree/B+ tree) পুরো টেবিল scan না করে দরকারি সারি খুঁজতে সাহায্য করে। বিনিময়ে অতিরিক্ত জায়গা লাগে এবং INSERT, UPDATE, DELETE কিছুটা ধীর হতে পারে।

**ভুল অপশন:**

- Storage space: index জায়গা বেশি নেয়।
- Redundancy: কমানো index-এর উদ্দেশ্য নয়।
- Normalization: এটি schema design প্রক্রিয়া।

---

### ৫৫. ACID property "I" stands for

- ক. Integrity
- **খ. Isolation** ✅
- গ. Index
- ঘ. Independence

**ব্যাখ্যা:** ACID = Atomicity, Consistency, Isolation, Durability। Isolation অর্থ একসাথে চলা transaction-গুলো যেন একে অপরের অসমাপ্ত কাজে প্রভাবিত না হয়। ACID শব্দটি ১৯৮৩ সালে Theo Härder ও Andreas Reuter জনপ্রিয় করেন।

**ভুল অপশন:**

- Integrity: database-এর গুরুত্বপূর্ণ ধারণা, তবে ACID-এর "I" নয়।
- Index: খোঁজার গতি বাড়ানোর কাঠামো।
- Independence: data independence আলাদা বিষয়।

---

### ৫৬. Which scheduling gives the minimum average waiting time?

- ক. FCFS
- **খ. SJF** ✅
- গ. Round Robin
- ঘ. Priority

**ব্যাখ্যা:** ছোট job আগে চালালে পেছনের process-গুলোর অপেক্ষা সবচেয়ে কম জমে। উদাহরণ হিসেবে burst time 6, 8, 7, 3 (সবাই সময় 0-তে আসে) ধরলে SJF-এর গড় অপেক্ষা 7, আর FCFS-এর 10.25।

⚠️ **নোট:** সব process একসাথে এলে non-preemptive SJF optimal। ভিন্ন সময়ে এলে preemptive রূপ SRTF সর্বনিম্ন গড় অপেক্ষা দেয়। বাস্তবে burst time আগে থেকে জানা কঠিন।

**ভুল অপশন:**

- FCFS: convoy effect-এ অপেক্ষা বাড়তে পারে।
- Round Robin: response ভালো, কিন্তু গড় অপেক্ষা সাধারণত বেশি।
- Priority: priority burst time অনুযায়ী না হলে optimal নয়।

---

### ৫৭. A binary tree with n nodes has maximum height

- ক. log n
- **খ. n** ✅
- গ. n/2
- ঘ. √n

**ব্যাখ্যা:** প্রতিটি node-এর একটি মাত্র child থাকলে tree একটি শিকলের মতো (skewed) হয়। তখন height সর্বোচ্চ।

**সমাধান:**

```text
প্রতি level-এ node          = 1
মোট node                  = n
মোট level                 = n

Node গণনায় height          = n
Edge গণনায় height          = n − 1
```

**যাচাই:**

```text
ধরি n = 4
গঠন: A → B → C → D
Level সংখ্যা = 4
Edge সংখ্যা  = 3
```

⚠️ **নোট:** Root-এর height 0 ধরলে সঠিক মান n−1। অপশনে n−1 নেই, তাই node/level গণনার সংজ্ঞায় উত্তর n।

**ভুল অপশন:**

- log n: balanced tree-র height-এর ক্রম।
- n/2 ও √n: skewed tree-র height এর চেয়ে বড় হয়।

---

### ৫৮. Which is not a NoSQL database?

- ক. MongoDB
- খ. Cassandra
- **গ. MySQL** ✅
- ঘ. Redis

**ব্যাখ্যা:** MySQL (প্রথম প্রকাশ ১৯৯৫) relational database (RDBMS), যা টেবিল ও SQL ব্যবহার করে।

**ভুল অপশন:**

- MongoDB: document database।
- Cassandra: wide-column database।
- Redis: in-memory key-value database।

---

### ৫৯. DNS works on which port?

- ক. 21
- **খ. 53** ✅
- গ. 80
- ঘ. 25

**ব্যাখ্যা:** DNS port 53 ব্যবহার করে। সাধারণ query-তে UDP, আর zone transfer ও বড় response-এ TCP লাগে। TCP কেবল এই দুই ক্ষেত্রেই সীমাবদ্ধ নয়। DNS-এর নকশা করেন Paul Mockapetris (১৯৮৩)।

**ভুল অপশন:**

- 21: FTP control।
- 80: HTTP।
- 25: SMTP।

---

### ৬০. In C, dynamic memory allocation is done using

- ক. alloc()
- খ. new
- **গ. malloc()** ✅
- ঘ. create()

**ব্যাখ্যা:** `malloc()` heap থেকে নির্দিষ্ট byte বরাদ্দ করে pointer ফেরত দেয়। ব্যর্থ হলে NULL দেয়। Header: `<stdlib.h>`।

```c
int *p = malloc(5 * sizeof *p);
if (p != NULL) {
    free(p);
}
```

⚠️ **নোট:** `calloc()` ও `realloc()`-ও dynamic memory function। মুক্ত করতে `free()` লাগে।

**ভুল অপশন:**

- alloc(): standard C function নয়।
- new: C++-এর operator।
- create(): memory allocation-এর standard function নয়।

---

### ৬১. Which situation violates 2NF?

- **ক. Partial dependency** ✅
- খ. Transitive dependency
- গ. Multivalued dependency
- ঘ. No dependency

**ব্যাখ্যা:** 2NF-এর শর্ত: table 1NF-এ থাকবে এবং কোনো non-prime attribute candidate key-র অংশবিশেষের ওপর নির্ভর করবে না।

উদাহরণ: key `(student_id, course_id)` হলে `student_id → student_name` একটি partial dependency।

**ভুল অপশন:**

- Transitive: 3NF-এর বিষয়।
- Multivalued: 4NF-এর বিষয়।
- No dependency: কোনো লঙ্ঘন নির্দেশ করে না।

---

### ৬২. A system is in unsafe state means

- ক. Deadlock has occurred
- খ. Deadlock will definitely occur
- **গ. Deadlock may occur** ✅
- ঘ. System crashed

**ব্যাখ্যা:** Unsafe state-এ এমন কোনো safe sequence-এর নিশ্চয়তা নেই, যাতে সব process সর্বোচ্চ চাহিদা পূরণ করে শেষ হতে পারে। তাই deadlock হওয়ার সম্ভাবনা থাকে। সব deadlock state unsafe, কিন্তু সব unsafe state deadlock নয়।

**ভুল অপশন:**

- Has occurred: unsafe মানেই deadlock ঘটে গেছে তা নয়।
- Definitely occur: process সর্বোচ্চ চাহিদা না-ও চাইতে পারে বা আগে resource ছাড়তে পারে।
- Crashed: crash-এর সাথে এই সংজ্ঞার সম্পর্ক নেই।

---

### ৬৩. If TCP window size is 0, sender will

- ক. Terminate connection
- **খ. Wait and probe** ✅
- গ. Reset connection
- ঘ. Ignore receiver

**ব্যাখ্যা:** Zero window মানে receiver-এর buffer পূর্ণ। Sender সাধারণ data পাঠানো থামায় এবং persist timer অনুযায়ী Zero Window Probe পাঠায় (RFC 9293)। এতে window খোলার update হারিয়ে গেলেও connection আটকে থাকে না।

**ঘটনাক্রম:**

1. Receiver `window = 0` জানায়।
2. Sender অপেক্ষা করে।
3. Timer শেষে ছোট probe পাঠায়।
4. Receiver বর্তমান window জানায়।
5. Window শূন্যের বেশি হলে data পাঠানো আবার শুরু হয়।

**ভুল অপশন:**

- Terminate / Reset: শুধু zero window-র কারণে সাথে সাথে connection বন্ধ করা হয় না।
- Ignore receiver: এটি flow control ভঙ্গ করে।

---

### ৬৪. Which sorting is NOT stable by default?

- ক. Merge Sort
- খ. Insertion Sort
- **গ. Quick Sort** ✅
- ঘ. Bubble Sort

**ব্যাখ্যা:** Stable sort-এ সমান key-র উপাদানগুলোর আগের আপেক্ষিক ক্রম বজায় থাকে। Quick Sort partition-এর সময় দূরের উপাদান swap করে, তাই ক্রম বদলে যেতে পারে। Quick Sort উদ্ভাবন করেন Tony Hoare (প্রায় ১৯৫৯–৬১)।

⚠️ **নোট:** Heap Sort ও Selection Sort-এর সাধারণ রূপও unstable।

**ভুল অপশন:**

- Merge Sort: সমান হলে বাম অংশের উপাদান আগে নিলে stable (প্রচলিত রূপ)।
- Insertion Sort: সমান উপাদানকে অতিক্রম করে না, তাই stable।
- Bubble Sort: সমান উপাদান swap করে না, তাই stable।

---

### ৬৫. In IPv4, how many classes exist?

- ক. 3
- খ. 4
- **গ. 5** ✅
- ঘ. 6

**ব্যাখ্যা:** Classful addressing-এ পাঁচটি class:

| Class | প্রথম octet | ব্যবহার                        |
| ----- | ----------- | ------------------------------ |
| A     | 0–127       | বড় network (0 ও 127 সংরক্ষিত) |
| B     | 128–191     | মাঝারি network                 |
| C     | 192–223     | ছোট network                    |
| D     | 224–239     | Multicast                      |
| E     | 240–255     | Experimental / reserved        |

⚠️ **নোট:** ১৯৯৩ সাল থেকে CIDR classful পদ্ধতির জায়গা নিয়েছে। RFC 791 (১৯৮১)-এর মূল কাঠামোয় A, B, C প্রধান ছিল; D ও E পরে সংজ্ঞায়িত হয়।

**ভুল অপশন:**

- 3: শুধু সাধারণ unicast class A, B, C।
- 4 ও 6: প্রচলিত শ্রেণিবিভাগের সাথে মেলে না।

---

### ৬৬. Which isolation level prevents dirty reads but allows non-repeatable reads?

- ক. Read Uncommitted
- **খ. Read Committed** ✅
- গ. Repeatable Read
- ঘ. Serializable

**ব্যাখ্যা:** SQL standard অনুযায়ী:

| Isolation level  | Dirty read | Non-repeatable read | Phantom |
| ---------------- | ---------- | ------------------- | ------- |
| Read Uncommitted | সম্ভব      | সম্ভব               | সম্ভব   |
| Read Committed   | অসম্ভব     | সম্ভব               | সম্ভব   |
| Repeatable Read  | অসম্ভব     | অসম্ভব              | সম্ভব   |
| Serializable     | অসম্ভব     | অসম্ভব              | অসম্ভব  |

⚠️ **নোট:** বাস্তব DBMS standard-এর চেয়ে বেশি সুরক্ষা দিতে পারে। যেমন PostgreSQL-এ Read Uncommitted আচরণ করে Read Committed-এর মতো।

**ভুল অপশন:**

- Read Uncommitted: standard অনুযায়ী dirty read অনুমোদন করে।
- Repeatable Read: non-repeatable read-ও আটকায়।
- Serializable: তিনটি ঘটনাই আটকায়।

---

### ৬৭. What is the worst-case time of Quick Sort?

- ক. O(n log n)
- খ. O(n)
- **গ. O(n²)** ✅
- ঘ. O(log n)

**ব্যাখ্যা:** প্রতিবার pivot সবচেয়ে ছোট বা বড় উপাদান হলে partition হয় 0 ও n−1 আকারে। যেমন প্রথম বা শেষ উপাদান pivot ধরে sorted array সাজানো।

**সমাধান:**

```text
T(n) = T(n − 1) + cn

T(n) = cn + c(n − 1) + c(n − 2) + ... + c

T(n) = c × [n + (n − 1) + ... + 1]

T(n) = c × n(n + 1) / 2

T(n) = O(n²)
```

**যাচাই:**

```text
ধরি n = 5
Partition-এর কাজ = 5 + 4 + 3 + 2 + 1
                = 15
সূত্রে: 5 × 6 / 2  = 15 ✔
```

**ভুল অপশন:**

- O(n log n): best ও average case।
- O(n): সাধারণ Quick Sort পুরো array এত কমে সাজাতে পারে না।
- O(log n): সুষম partition-এ recursion depth-এর ক্রম।

---

### ৬৮. Which device works at Data Link Layer?

- ক. Router
- খ. Hub
- **গ. Switch** ✅
- ঘ. Gateway

**ব্যাখ্যা:** সাধারণ (Layer 2) switch MAC address দেখে frame forward করে। Data Link Layer হলো OSI-র ২য় layer। Bridge-ও এই layer-এ কাজ করে। Layer 3 switch routing-ও করতে পারে।

**ভুল অপশন:**

- Router: Network Layer (Layer 3)।
- Hub: Physical Layer (Layer 1)।
- Gateway: ভিন্ন protocol-এর network যুক্ত করে; সাধারণত উচ্চতর layer-এ।

---

### ৬৯. In deadlock detection using wait-for graph, cycle indicates

- **ক. Deadlock** ✅
- খ. Starvation
- গ. Safe state
- ঘ. Livelock

**ব্যাখ্যা:** Wait-for graph-এ `P1 → P2` মানে P1 অপেক্ষা করছে P2-র ধরে রাখা resource-এর জন্য। প্রতিটি resource-এর একটি instance থাকলে cycle থাকা মানেই deadlock। একাধিক instance-এর resource-allocation graph-এ cycle থাকলেই deadlock নিশ্চিত নয়।

**ঘটনাক্রম:** `P1 → P2 → P3 → P1` হলে তিনটি process একে অপরের জন্য চিরকাল অপেক্ষা করে।

**ভুল অপশন:**

- Starvation: কোনো process দীর্ঘদিন সুযোগ না পাওয়া।
- Safe state: cycle নিরাপত্তার প্রমাণ নয়।
- Livelock: process অবস্থা বদলায়, কিন্তু কাজ এগোয় না।

---

### ৭০. If a hash function causes many collisions, it affects

- ক. Space complexity
- **খ. Time complexity** ✅
- গ. Memory alignment
- ঘ. Compilation time

**ব্যাখ্যা:** Collision বেশি হলে একই bucket-এ অনেক উপাদান জমে বা probe sequence লম্বা হয়। ফলে search, insert, delete-এর গড় O(1) সময় খারাপ হয়ে সবচেয়ে খারাপ ক্ষেত্রে O(n) পর্যন্ত যেতে পারে।

**ভুল অপশন:**

- Space complexity: প্রধান প্রভাব এখানে নয়; উপাদান সংখ্যা একই থাকে।
- Memory alignment: hardware ও compiler-এর বিষয়।
- Compilation time: collision ঘটে runtime-এ।

---

### ৭১. Which data structure is used in BFS?

- ক. Stack
- **খ. Queue** ✅
- গ. Heap
- ঘ. Tree

**ব্যাখ্যা:** BFS level অনুযায়ী vertex পরিদর্শন করে। আগে আবিষ্কৃত vertex আগে process করতে FIFO queue লাগে।

**ঘটনাক্রম:**

1. Source-কে queue-তে ঢোকাও ও visited চিহ্ন দাও।
2. সামনের vertex বের করো।
3. তার unvisited প্রতিবেশীদের queue-তে ঢোকাও।
4. Queue ফাঁকা না হওয়া পর্যন্ত চালাও।

**ভুল অপশন:**

- Stack: DFS-এ ব্যবহৃত।
- Heap: Dijkstra বা Prim-এর priority queue-তে।
- Tree: BFS থেকে BFS tree পাওয়া যায়, তবে চালানোর মূল কাঠামো queue।

---

### ৭২. TCP is reliable because it uses

- **ক. ACK + Sequence number** ✅
- খ. TTL
- গ. MAC address
- ঘ. Fragmentation

**ব্যাখ্যা:** Sequence number দিয়ে data-র ক্রম ঠিক রাখা ও duplicate শনাক্ত করা হয়। ACK দিয়ে প্রাপ্তি নিশ্চিত হয়। ACK না এলে retransmission হয়। Checksum-ও ত্রুটি শনাক্তে সাহায্য করে।

**ভুল অপশন:**

- TTL: packet-এর জীবনকাল সীমিত করে।
- MAC address: local link-এ device শনাক্ত করে।
- Fragmentation: বড় packet ভাগ করে; reliability দেয় না।

---

### ৭৩. Which normal form removes transitive dependency?

- ক. 1NF
- খ. 2NF
- **গ. 3NF** ✅
- ঘ. BCNF

**ব্যাখ্যা:** 3NF non-prime attribute-এর transitive dependency দূর করে।

উদাহরণ: `student_id → dept_id` এবং `dept_id → dept_name`। তাই `dept_name` আলাদা department টেবিলে রাখতে হয়।

⚠️ **নোট:** BCNF 3NF-এর চেয়ে কঠোর, তাই সেটিও এসব নির্ভরতা মুক্ত। তবে যে normal form প্রথম এটি দূর করে, তা হলো 3NF।

**ভুল অপশন:**

- 1NF: atomic মান নিশ্চিত করে।
- 2NF: partial dependency দূর করে।
- BCNF: প্রতিটি determinant-কে superkey হতে বাধ্য করে; প্রশ্নের উদ্দিষ্ট স্তর নয়।

---

### ৭৪. RAID 1 provides

- ক. Striping
- খ. Parity
- **গ. Mirroring** ✅
- ঘ. Compression

**ব্যাখ্যা:** RAID 1-এ একই data দুই বা ততোধিক disk-এ লেখা হয়। একটি disk নষ্ট হলেও data থাকে। দুই disk-এর mirror-এ ব্যবহারযোগ্য জায়গা মোটের অর্ধেক। RAID ধারণাটি ১৯৮৮ সালে Patterson, Gibson ও Katz-এর গবেষণাপত্রে পরিচিতি পায়। RAID backup-এর বিকল্প নয়।

**ভুল অপশন:**

- Striping: RAID 0-র বৈশিষ্ট্য।
- Parity: RAID 5 ও RAID 6-এ।
- Compression: কোনো standard RAID level-এর কাজ নয়।

---

### ৭৫. In paging, logical address is divided into

- **ক. Page number + Offset** ✅
- খ. Frame + Block
- গ. Segment + Page
- ঘ. Index + Key

**ব্যাখ্যা:** Page number দিয়ে page table থেকে frame number পাওয়া যায়। Offset page-এর ভেতরের অবস্থান জানায়।

সূত্র:

- `Page number = Logical address ÷ Page size` (ভাগফল)
- `Offset = Logical address mod Page size`

উদাহরণ: address 13, page size 4 হলে page number 3, offset 1।

**ভুল অপশন:**

- Frame + Block: logical address-এর বিভাজন নয়। Physical address হলো frame number + offset।
- Segment + Page: segmented paging-এর ক্ষেত্রে, যেখানে offset-ও থাকে।
- Index + Key: paging address-এর অংশ নয়।

---

### ৭৬. Which protocol is connectionless?

- ক. TCP
- **খ. UDP** ✅
- গ. FTP
- ঘ. SMTP

**ব্যাখ্যা:** UDP (RFC 768, ১৯৮০) data পাঠানোর আগে connection স্থাপন করে না। এটি delivery বা ক্রমের নিশ্চয়তা দেয় না। DNS ও live streaming-এ বহুল ব্যবহৃত।

**ভুল অপশন:**

- TCP: three-way handshake সহ connection-oriented।
- FTP: TCP-র ওপর চলে।
- SMTP: সাধারণত TCP-র ওপর চলে।

---

### ৭৭. Height of balanced BST is

- ক. O(n)
- **খ. O(log n)** ✅
- গ. O(n²)
- ঘ. O(1)

**ব্যাখ্যা:** Balanced BST (যেমন AVL, Red-Black tree) দুই পাশের উচ্চতা নিয়ন্ত্রণে রাখে। তাই search, insert, delete O(log n) সময়ে হয়।

**সমাধান:**

```text
আদর্শ সুষম tree-তে height h (edge গণনায়)

সর্বোচ্চ node:  n ≤ 2^(h+1) − 1

তাহলে:         n + 1 ≤ 2^(h+1)

log নিলে:       h ≥ log₂(n + 1) − 1

Balance শর্ত h-কে log n-এর ধ্রুবক গুণের মধ্যে রাখে

অতএব:          h = O(log n)
```

**যাচাই:**

```text
n = 7 হলে পূর্ণ tree-তে
h = log₂(7 + 1) − 1
h = 3 − 1
h = 2 ✔
```

**ভুল অপশন:**

- O(n): skewed BST-র height।
- O(n²): n node-এর tree-র height n-এর বেশি হতে পারে না।
- O(1): node বাড়লে height ধ্রুব থাকে না।

---

### ৭৮. Which SQL clause is executed first logically?

- ক. SELECT
- খ. WHERE
- **গ. FROM** ✅
- ঘ. ORDER BY

**ব্যাখ্যা:** Query লেখা শুরু হয় SELECT দিয়ে, কিন্তু যৌক্তিকভাবে আগে ডেটার উৎস নির্ধারণ করতে হয়।

**ঘটনাক্রম:**

1. FROM / JOIN
2. WHERE
3. GROUP BY
4. HAVING
5. SELECT
6. DISTINCT
7. ORDER BY
8. LIMIT / OFFSET

প্রদত্ত অপশনের মধ্যে FROM সবার আগে। CTE (`WITH`) থাকলে তা যৌক্তিকভাবে আগে সংজ্ঞায়িত হয়। Optimizer-এর বাস্তব execution ক্রম ভিন্ন হতে পারে।

**ভুল অপশন:**

- SELECT: filtering ও grouping-এর পরে।
- WHERE: FROM-এর পরে।
- ORDER BY: SELECT-এর পরে।

---

# IT Jobs Preparation Hub — MCQ সমাধান (প্রশ্ন ৭৯–১০০)

> মোট **২২টি** প্রশ্ন। উৎসের A, B, C, D অপশন এখানে যথাক্রমে ক, খ, গ, ঘ।
> ৭৯ নম্বর প্রশ্নের লেখা আগের পৃষ্ঠায় এবং অপশন ও উত্তর এই অংশের প্রথম পৃষ্ঠায় ছিল। এখানে সম্পূর্ণ করে দেওয়া হলো।

## যাচাইয়ের ফলাফল: ভুল উত্তরের টেবিল

| প্রশ্ন | PDF-এর উত্তর | সঠিক উত্তর | মন্তব্য                      |
| ------ | ------------ | ---------- | ---------------------------- |
| ৭৯–১০০ | —            | —          | কোনো ভুল উত্তর পাওয়া যায়নি |

## ⚠️ যেগুলোতে সতর্ক থাকবে

| প্রশ্ন | কেন                                                      |
| ------ | -------------------------------------------------------- |
| ৭৯     | SJF-এও starvation হয়, কিন্তু "SJF only" কথাটি ভুল       |
| ৮৪     | অপশনের log n বলতে O(log n) বোঝানো হয়েছে                 |
| ৮৫     | কিছু অন্য RAID বিন্যাসও দুটি disk failure সহ্য করতে পারে |
| ৮৮     | আনুষ্ঠানিক সংজ্ঞায় "superkey" বলা হয়                   |
| ৯১     | প্রতিটি resource-এর একটি instance ধরা হয়েছে             |
| ৯২     | Internal node-এ key-র সাথে child pointer-ও থাকে          |
| ৯৩     | HTTP/3 UDP port 443 ব্যবহার করে                          |
| ৯৪     | অপশন গ নিয়ে বিভ্রান্তি হতে পারে                         |
| ৯৬     | Semaphore বাস্তবায়নভেদে আচরণের বিবরণ ভিন্ন              |
| ৯৮     | বিশেষ বাস্তবায়নে worst case O(n)-এর চেয়ে ভালো          |

---

### ৭৯. Starvation can occur in

- ক. FCFS
- খ. Round Robin
- **গ. Priority Scheduling** ✅
- ঘ. SJF only

**ব্যাখ্যা:** Starvation মানে কোনো process অনির্দিষ্টকাল CPU না পাওয়া। Priority scheduling-এ বারবার বেশি priority-র process এলে কম priority-র process অপেক্ষাতেই থাকে। প্রতিকার **aging**: অপেক্ষার সময় বাড়ার সাথে priority বাড়ানো।

⚠️ **নোট:** SJF/SRTF-এ ছোট job আসতে থাকলে লম্বা job-ও starve করে। অপশন ঘ বলছে "শুধু SJF", তাই সেটি ভুল।

**ভুল অপশন:**

- FCFS: আগমনের ক্রমে চলে। আগের process-গুলো শেষ হলে সবার পালা আসে।
- Round Robin: প্রত্যেকে পালাক্রমে time quantum পায়।
- SJF only: starvation শুধু SJF-এ সীমাবদ্ধ নয়।

---

### ৮০. Which algorithm is greedy?

- ক. Merge Sort
- **খ. Dijkstra** ✅
- গ. Binary Search
- ঘ. DFS

**ব্যাখ্যা:** Greedy algorithm প্রতিটি ধাপে সেই মুহূর্তের সেরা পছন্দটি নেয়। Dijkstra প্রতিবার সবচেয়ে কম tentative distance-এর অপরিদর্শিত vertex বেছে নেয়। Edge weight অঋণাত্মক হলে এটি সঠিক ফল দেয়।

**ভুল অপশন:**

- Merge Sort: divide and conquer।
- Binary Search: decrease and conquer (প্রায়ই divide and conquer-এ ধরা হয়)।
- DFS: graph traversal; backtracking-এর ভিত্তি।

---

### ৮১. In a system using demand paging, increasing degree of multiprogramming may cause

- ক. Higher throughput
- খ. Lower page fault
- **গ. Thrashing** ✅
- ঘ. Deadlock

**ব্যাখ্যা:** Process বাড়লে প্রত্যেকের ভাগে frame কমে। সবার working set-এর মোট চাহিদা memory ছাড়িয়ে গেলে ক্রমাগত page fault হয়।

শর্ত: `মোট working set চাহিদা > মোট frame`

**ঘটনাক্রম:**

1. Multiprogramming degree বাড়ে।
2. প্রতি process-এর frame কমে।
3. Page fault বাড়ে।
4. CPU utilization কমে যায়।

**ভুল অপশন:**

- Higher throughput: শুরুতে বাড়তে পারে, কিন্তু অতিরিক্ত বাড়ালে কমে। প্রশ্নটি সেই ঝুঁকি নিয়ে।
- Lower page fault: সাধারণত উল্টো ঘটে।
- Deadlock: resource-এর চক্রাকার অপেক্ষা থেকে হয়, শুধু paging চাপ থেকে নয়।

---

### ৮২. Which statement is TRUE about TCP and UDP?

- ক. UDP guarantees delivery
- খ. TCP is faster always
- **গ. TCP uses 3-way handshake** ✅
- ঘ. UDP uses congestion control

**ব্যাখ্যা:** TCP connection স্থাপনে তিনটি ধাপ লাগে।

**ঘটনাক্রম:**

1. Client → Server: `SYN`
2. Server → Client: `SYN + ACK`
3. Client → Server: `ACK`

**ভুল অপশন:**

- UDP guarantees delivery: UDP কোনো নিশ্চয়তা দেয় না।
- TCP is faster always: handshake, ACK ও retransmission-এর কারণে TCP-র overhead বেশি।
- UDP uses congestion control: UDP-তে নিজস্ব congestion control নেই। প্রয়োজনে application বা ওপরের protocol (যেমন QUIC) তা করে।

---

### ৮৩. If relation R(A,B,C) has FD: A → B, B → C, then A → C is

- ক. Trivial
- **খ. Derived by transitivity** ✅
- গ. Partial dependency
- ঘ. Invalid

**ব্যাখ্যা:** Armstrong's axioms (William W. Armstrong, ১৯৭৪)-এর তিনটি মূল নিয়ম: Reflexivity, Augmentation ও Transitivity। Transitivity অনুযায়ী X → Y এবং Y → Z হলে X → Z।

**সমাধান:**

```text
সূত্র: X → Y এবং Y → Z হলে X → Z

দেওয়া আছে:    A → B
দেওয়া আছে:    B → C

অতএব:        A → C
```

**যাচাই:**

```text
Attribute closure পদ্ধতি

শুরু:                A+ = {A}
A → B প্রয়োগ করলে:    A+ = {A, B}
B → C প্রয়োগ করলে:    A+ = {A, B, C}

C আছে A+ এর মধ্যে, তাই A → C ✔
```

**ভুল অপশন:**

- Trivial: ডান পাশ বাম পাশের subset হলে trivial। এখানে C, {A}-র subset নয়।
- Partial dependency: composite key-র অংশের ওপর নির্ভরতা। এখানে key শুধু A।
- Invalid: dependency-টি যৌক্তিকভাবে প্রমাণিত।

---

### ৮৪. Worst-case height of AVL tree with n nodes is

- ক. n
- **খ. log n** ✅
- গ. n/2
- ঘ. √n

**ব্যাখ্যা:** AVL tree (Adelson-Velsky ও Landis, ১৯৬২)-এ প্রতিটি node-এর বাম ও ডান subtree-র height-এর পার্থক্য সর্বোচ্চ 1। তাই worst case-এও height O(log n)।

**সমাধান:**

```text
N(h) = height h-এর AVL tree-র সর্বনিম্ন node সংখ্যা (edge গণনায়)

N(h) = N(h − 1) + N(h − 2) + 1

N(0) = 1
N(1) = 2
N(2) = 4
N(3) = 7
N(4) = 12

N(h) Fibonacci হারে, অর্থাৎ সূচকীয়ভাবে বাড়ে

তাই h ≈ 1.44 × log₂ n  (বড় n-এর জন্য উপরের সীমা)

অতএব h = O(log n)
```

**যাচাই:**

```text
ধরি n = 7

N(3) = 7, তাই সর্বোচ্চ height = 3
পূর্ণ সুষম tree-তে height = 2

Skewed tree হলে height = 6
AVL তা হতে দেয় না ✔
```

⚠️ **নোট:** সঠিক worst-case মান প্রায় 1.44 log₂ n। অপশনের "log n" হলো তার বৃদ্ধির ক্রম।

**ভুল অপশন:**

- n ও n/2: রৈখিক height; AVL balance শর্ত ভঙ্গ করে।
- √n: AVL-এর height-এর সীমা এর চেয়ে ধীরে (লগারিদমিক) বাড়ে।

---

### ৮৫. Which RAID level can survive failure of two disks?

- ক. RAID 0
- খ. RAID 1
- গ. RAID 5
- **ঘ. RAID 6** ✅

**ব্যাখ্যা:** RAID 6 দুটি স্বাধীন parity (সাধারণত P ও Q) বিভিন্ন disk-এ ছড়িয়ে রাখে। তাই যেকোনো দুটি disk নষ্ট হলেও data পুনরুদ্ধার করা যায়। কমপক্ষে ৪টি disk লাগে। ব্যবহারযোগ্য ধারণক্ষমতা সমান আকারের disk-এ `(n − 2) × disk size`।

⚠️ **নোট:** তিন বা ততোধিক disk-এর RAID 1 mirror দুটি failure সহ্য করে। RAID 10 কিছু নির্দিষ্ট জোড়ার failure সহ্য করে। প্রচলিত দুই-disk RAID 1 পারে না, আর "যেকোনো দুটি" হিসেবে standard উত্তর RAID 6।

**ভুল অপশন:**

- RAID 0: শুধু striping; একটি disk গেলেই data হারায়।
- RAID 1: প্রচলিত দুই-disk mirror একটি failure সহ্য করে।
- RAID 5: একটি parity; একটি failure সহ্য করে।

---

### ৮৬. In TCP congestion control, after timeout event, cwnd becomes

- ক. Same
- খ. Doubled
- **গ. 1 MSS** ✅
- ঘ. Half

**ব্যাখ্যা:** RFC 5681 অনুযায়ী retransmission timeout হলে `cwnd` এক full-sized segment-এর বেশি রাখা যায় না। এরপর Slow Start আবার শুরু হয়।

**ঘটনাক্রম:**

1. Timeout শনাক্ত হয়।
2. প্রথম timeout-এ `ssthresh = max(FlightSize / 2, 2 × MSS)`।
3. `cwnd = 1 MSS`।
4. হারানো segment পুনরায় পাঠানো হয়।
5. Slow Start শুরু হয়।

**ভুল অপশন:**

- Same: loss-এর পর window কমাতে হয়।
- Doubled: Slow Start-এ প্রতি RTT-র বৃদ্ধি, timeout-এর প্রতিক্রিয়া নয়।
- Half: অর্ধেক হয় `ssthresh`-এর হিসাব। TCP Reno-তে triple duplicate ACK-এর পর window প্রায় অর্ধেক হয়।

---

### ৮৭. Which scheduling algorithm may cause a convoy effect?

- ক. SJF
- **খ. FCFS** ✅
- গ. Round Robin
- ঘ. Priority

**ব্যাখ্যা:** Convoy effect-এ একটি লম্বা CPU-bound process-এর পেছনে অনেক ছোট process আটকে থাকে। FCFS non-preemptive হওয়ায় এটি ঘটে।

উদাহরণ: burst 24, 3, 3 এই ক্রমে এলে গড় waiting time (0 + 24 + 27) / 3 = 17। ছোট দুটি আগে চললে তা হয় (0 + 3 + 6) / 3 = 3।

**ভুল অপশন:**

- SJF: ছোট job আগে চালায়।
- Round Robin: time quantum শেষে preempt করে।
- Priority: প্রধান পরিচিত সমস্যা starvation।

---

### ৮৮. Which normal form requires every determinant to be a candidate key?

- ক. 3NF
- **খ. BCNF** ✅
- গ. 2NF
- ঘ. 4NF

**ব্যাখ্যা:** BCNF-এ প্রতিটি non-trivial functional dependency X → Y-র X-কে key হতে হয়।

⚠️ **নোট:** আনুষ্ঠানিক সংজ্ঞা: X অবশ্যই **superkey**। X ন্যূনতম (minimal) determinant হলে "candidate key" কথাটি খাটে। পরীক্ষায় প্রশ্নের ভাষাটি BCNF-ই নির্দেশ করে।

**ভুল অপশন:**

- 3NF: Y prime attribute হলে X superkey না হলেও চলে।
- 2NF: শুধু partial dependency দূর করে।
- 4NF: multivalued dependency নিয়ে কাজ করে। এটি BCNF-এর চেয়েও কঠোর, কিন্তু প্রশ্নের সংজ্ঞাটি BCNF-এর।

---

### ৮৯. Time complexity of building a heap from n elements is

- ক. O(n log n)
- খ. O(n²)
- **গ. O(n)** ✅
- ঘ. O(log n)

**ব্যাখ্যা:** Bottom-up পদ্ধতিতে (Floyd, ১৯৬৪) শেষ non-leaf node থেকে root পর্যন্ত heapify করা হয়। বেশিরভাগ node নিচের দিকে থাকে, তাই তাদের কাজ খুব কম।

**সমাধান:**

```text
height h-এর node সংখ্যা ≤ ⌈n / 2^(h+1)⌉

প্রতিটির heapify খরচ = O(h)

মোট খরচ = Σ (n / 2^(h+1)) × h

        = (n / 2) × Σ (h / 2^h)

আমরা জানি, Σ (h / 2^h) = 2   (h = 0 থেকে অসীম)

মোট খরচ ≤ (n / 2) × 2

        = n

অতএব সময় = O(n)
```

**যাচাই:**

```text
ধরি n = 7

Leaf node 4টি, height 0:   4 × 0 = 0
Node 2টি, height 1:        2 × 1 = 2
Root 1টি, height 2:        1 × 2 = 2

মোট কাজ = 4
4 ≤ 7 ✔
```

**ভুল অপশন:**

- O(n log n): একটি একটি করে insert করলে worst case; heap sort-এর মোট সময়ও এটি।
- O(n²): heap তৈরিতে এত সময় লাগে না।
- O(log n): n উপাদান দেখতে অন্তত রৈখিক সময় লাগে।

---

### ৯০. In IPv4 header, TTL is used to prevent

- ক. Congestion
- খ. Packet loss
- **গ. Infinite looping** ✅
- ঘ. Fragmentation

**ব্যাখ্যা:** TTL (Time To Live) ৮-bit field। প্রতিটি router মান অন্তত 1 কমায়। মান 0 হলে packet বাতিল হয় এবং সাধারণত ICMP Time Exceeded message পাঠানো হয়। `traceroute` এই বৈশিষ্ট্য কাজে লাগায়।

**ভুল অপশন:**

- Congestion: TTL-এর মূল উদ্দেশ্য নয়।
- Packet loss: TTL শেষ হলে বরং packet বাতিল হয়।
- Fragmentation: Identification, Flags ও Fragment Offset field দিয়ে পরিচালিত।

---

### ৯১. If a process holds resource R1 and waits for R2 while another holds R2 and waits for R1, this is

- ক. Starvation
- **খ. Deadlock** ✅
- গ. Livelock
- ঘ. Thrashing

**ব্যাখ্যা:** এটি circular wait। Deadlock-এর চারটি প্রয়োজনীয় শর্ত (Coffman et al., ১৯৭১): Mutual exclusion, Hold and wait, No preemption, Circular wait।

**ঘটনাক্রম:**

1. P1 পায় R1।
2. P2 পায় R2।
3. P1 চায় R2 এবং অপেক্ষা করে।
4. P2 চায় R1 এবং অপেক্ষা করে।
5. কেউ এগোতে পারে না।

⚠️ **নোট:** ধরা হয়েছে প্রতিটি resource-এর একটি instance আছে এবং জোর করে কেড়ে নেওয়া যায় না।

**ভুল অপশন:**

- Starvation: অন্যরা এগোয়, কিন্তু কোনো process সুযোগ পায় না।
- Livelock: process-গুলো অবস্থা বদলাতে থাকে, কাজ এগোয় না।
- Thrashing: অতিরিক্ত paging।

---

### ৯২. Which is NOT true for B+ Tree?

- ক. All leaves at same level
- খ. Internal nodes store keys only
- গ. Leaves linked sequentially
- **ঘ. Search always O(1)** ✅

**ব্যাখ্যা:** B+ tree-তে search root থেকে leaf পর্যন্ত যায়, তাই সময় O(log n)। O(1) কথাটি সত্য নয়।

⚠️ **নোট:** "Keys only" মানে internal node-এ data record থাকে না। সেখানে key-র সাথে child pointer থাকে।

**ভুল অপশন (এগুলো B+ tree-র সত্য বৈশিষ্ট্য):**

- সব leaf একই level-এ থাকে, তাই tree সুষম।
- Internal node পথনির্দেশক key রাখে; data থাকে leaf-এ।
- Leaf-গুলো linked থাকায় range query দ্রুত হয়।

---

### ৯৩. Which protocol uses port 443?

- ক. HTTP
- **খ. HTTPS** ✅
- গ. FTP
- ঘ. SMTP

**ব্যাখ্যা:** HTTPS হলো TLS দিয়ে সুরক্ষিত HTTP। এর default port 443।

⚠️ **নোট:** HTTP/1.1 ও HTTP/2-এ HTTPS চলে TCP 443-এ। HTTP/3 চলে QUIC-এর মাধ্যমে UDP 443-এ।

**ভুল অপশন:**

- HTTP: port 80।
- FTP: port 21 (control), 20 (active mode-এর data)।
- SMTP: port 25 (mail submission-এ 587)।

---

### ৯৪. A relation is in 3NF but not BCNF when

- ক. Partial dependency exists
- খ. Transitive dependency exists
- গ. Non-key attribute determines key
- **ঘ. Determinant is not candidate key** ✅

**ব্যাখ্যা:** এমন relation-এ অন্তত একটি non-trivial dependency X → A থাকে, যেখানে X superkey নয়, কিন্তু A একটি prime attribute (কোনো candidate key-র অংশ)।

উদাহরণ: `R(student, course, teacher)`

- `(student, course) → teacher`
- `teacher → course`

Candidate key: `(student, course)` ও `(student, teacher)`। `teacher` superkey নয়, কিন্তু `course` prime। তাই 3NF, তবে BCNF নয়।

⚠️ **নোট:** অপশন ঘ প্রয়োজনীয় লক্ষণটি বলে, তবে 3NF থাকার জন্য ডান পাশকে prime-ও হতে হবে। উদাহরণের `teacher → course`-কে কেউ অপশন গ-এর মতো ভাবতে পারে, কিন্তু এখানে `teacher` পুরো key নির্ধারণ করে না, key-র একটি অংশ নির্ধারণ করে। তাছাড়া `teacher` নিজেও prime attribute।

**ভুল অপশন:**

- Partial dependency: non-prime attribute-এর ক্ষেত্রে থাকলে 2NF-ই হয় না।
- Transitive dependency: non-prime attribute-এর এমন নির্ভরতা থাকলে 3NF হয় না।
- Non-key determines key: কোনো attribute পুরো candidate key নির্ধারণ করলে সে নিজেই superkey হয়।

---

### ৯৫. Binary Search works only when

- ক. Data random
- **খ. Data sorted** ✅
- গ. Data duplicated
- ঘ. Data hashed

**ব্যাখ্যা:** Binary search মাঝের উপাদানের সাথে তুলনা করে অর্ধেক অংশ বাদ দেয়। Data sorted না হলে কোন অর্ধেক বাদ যাবে তা বলা যায় না। O(log n) সময়ের জন্য array-র মতো random access-ও দরকার।

**ভুল অপশন:**

- Random: বাদ দেওয়ার নিয়ম কাজ করে না।
- Duplicated: duplicate থাকা শর্ত নয়; sorted হলে থাকলেও চলে।
- Hashed: hashing আলাদা search পদ্ধতি।

---

### ৯৬. If semaphore value is 0 and process executes wait(), it will

- ক. Continue
- খ. Increment
- **গ. Block** ✅
- ঘ. Crash

**ব্যাখ্যা:** `wait()` (P operation) semaphore কমাতে চায়। মান 0 হলে অন্য কেউ `signal()` (V operation) না করা পর্যন্ত process অপেক্ষা করে। Semaphore ধারণাটি Dijkstra ১৯৬০-এর দশকে প্রবর্তন করেন।

```text
wait(S):
    while S <= 0
        অপেক্ষা করো
    S = S - 1

signal(S):
    S = S + 1
```

⚠️ **নোট:** Spinlock বাস্তবায়নে process busy wait করে। কিছু বাস্তবায়নে মান ঋণাত্মক করে process-কে waiting queue-তে রাখা হয়। `sem_trywait()`-এর মতো non-blocking রূপ সাথে সাথে error দেয়।

**ভুল অপশন:**

- Continue: মান 0 থাকলে এগোতে পারে না।
- Increment: এটি `signal()`-এর কাজ।
- Crash: অপেক্ষা করা স্বাভাবিক আচরণ।

---

### ৯৭. Which OS component handles memory allocation?

- ক. Shell
- **খ. Kernel** ✅
- গ. Compiler
- ঘ. Loader

**ব্যাখ্যা:** Kernel-এর memory manager physical ও virtual memory বরাদ্দ, মুক্ত ও সুরক্ষা করে।

**ভুল অপশন:**

- Shell: ব্যবহারকারীর command গ্রহণ করে।
- Compiler: source code-কে target code-এ অনুবাদ করে; OS-এর অংশ হওয়া জরুরি নয়।
- Loader: program memory-তে তোলে, কিন্তু সামগ্রিক memory management করে kernel।

---

### ৯৮. Hash table worst-case search time

- ক. O(1)
- খ. O(log n)
- **গ. O(n)** ✅
- ঘ. O(n log n)

**ব্যাখ্যা:** সব key একই bucket-এ পড়লে chaining পদ্ধতিতে n উপাদানের একটি তালিকা খুঁজতে হয়। ভালো hash function ও নিয়ন্ত্রিত load factor-এ গড় সময় O(1)।

**সমাধান:**

```text
Chaining-এ সব n key একই bucket-এ

সর্বোচ্চ তুলনা = n

সময় = O(n)
```

**যাচাই:**

```text
ধরি h(k) = k mod 10
Key: 5, 15, 25, 35

প্রতিটির hash = 5
Chain-এ উপাদান = 4
শেষ উপাদান খুঁজতে তুলনা = 4 = n ✔
```

⚠️ **নোট:** Bucket-এ balanced tree রাখলে worst case O(log n) হতে পারে (যেমন নির্দিষ্ট শর্তে Java 8+ `HashMap`)। Cuckoo hashing-এ lookup worst case O(1)। পাঠ্যবইয়ের সাধারণ hash table-এর উত্তর O(n)।

**ভুল অপশন:**

- O(1): average case।
- O(log n): বিশেষ বাস্তবায়নে।
- O(n log n): sorting-এর ক্রম; একটি search-এ লাগে না।

---

### ৯৯. DNS primarily works at which OSI layer?

- ক. Network
- খ. Transport
- **গ. Application** ✅
- ঘ. Data Link

**ব্যাখ্যা:** DNS একটি Application Layer protocol। এটি domain name-কে IP address-এ রূপান্তরসহ বিভিন্ন record সরবরাহ করে। পরিবহনের জন্য UDP বা TCP ব্যবহার করে।

**ভুল অপশন:**

- Network: IP addressing ও routing-এর layer।
- Transport: TCP ও UDP-এর layer। DNS এদের ব্যবহার করে।
- Data Link: frame ও MAC address-এর layer।

---

### ১০০. Which algorithm guarantees shortest path in weighted graph with negative edges (no negative cycle)?

- ক. Dijkstra
- খ. Prim
- **গ. Bellman-Ford** ✅
- ঘ. Kruskal

**ব্যাখ্যা:** Bellman-Ford সব edge সর্বোচ্চ `V − 1` বার relax করে। ঋণাত্মক edge থাকলেও সঠিক shortest path দেয়। অতিরিক্ত আরেকবার relax করে দূরত্ব কমলে source থেকে পৌঁছানো যায় এমন negative cycle ধরা পড়ে। সময় O(VE)। Richard Bellman ও Lester Ford Jr.-এর কাজ ১৯৫০-এর দশকের।

**ভুল অপশন:**

- Dijkstra: ঋণাত্মক edge-এ সঠিক ফলের নিশ্চয়তা নেই।
- Prim: Minimum Spanning Tree বের করে।
- Kruskal: এটিও Minimum Spanning Tree-র algorithm।

# IT Jobs Preparation Hub — Most Important MCQs (প্রশ্ন ১–৪০)

**মোট প্রশ্ন:** ৪০টি
**যাচাইয়ের তারিখ:** ১ ডিসেম্বর ২০২৬
**অপশন চিহ্ন:** PDF-এর A, B, C, D = এই ফাইলের ক, খ, গ, ঘ

## যাচাইয়ের ফলাফল

৪০টি প্রশ্নে কোনো উত্তর নিশ্চিতভাবে ভুল পাওয়া যায়নি। তবে নিচের প্রশ্নগুলোতে মতভেদ, শর্ত বা শব্দচয়নের সমস্যা আছে।

### সতর্কতার প্রশ্ন (⚠️)

| প্রশ্ন | PDF-এর উত্তর    | মন্তব্য                                                                 |
| ------ | --------------- | ----------------------------------------------------------------------- |
| ৬      | ঘ (Round Robin) | FCFS-ও সাধারণ শর্তে starvation-free; পরীক্ষার প্রচলিত উত্তর Round Robin |
| ৯      | খ (LRU)         | সবচেয়ে কম fault দেয় Optimal (অপশনে নেই); LRU সব ক্ষেত্রে সেরা নয়     |
| ১১     | গ (3NF)         | BCNF-ও transitive dependency রাখে না; তবে প্রথম দূর করে 3NF             |
| ১৬     | খ (Reliable)    | TCP connection-oriented এবং stateful-ও                                  |
| ২১     | গ               | কিছু মডেলে প্রথম ধাপ Planning (অপশনে নেই)                               |
| ২৪     | খ               | সঠিকভাবে বললে "linearly independent path"-এর সংখ্যা, সব path নয়        |
| ৩৮     | ক (2^l)         | root level 0 হলে ক; root level 1 হলে খ                                  |

---

### ১. Time complexity of Binary Search?

- ক. O(n)
- **খ. O(log n)** ✅
- গ. O(n log n)
- ঘ. O(1)

**ব্যাখ্যা:** Binary Search sorted ডেটায় মাঝের element-এর সাথে তুলনা করে প্রতিবার অনুসন্ধানের পরিসর অর্ধেক করে। Worst ও average case O(log n), best case O(1)।

**সমাধান:**

সূত্র: T(n) = T(n/2) + O(1)

k ধাপ পরে বাকি element = n / 2ᵏ

শেষ অবস্থায় n / 2ᵏ = 1

2ᵏ = n

k = log₂ n

∴ সময় = **O(log n)**

**যাচাই:**

n = 16 হলে পরিসর: 16 → 8 → 4 → 2 → 1

অর্ধেক করা হয়েছে 4 বার

log₂ 16 = 4 ✓

**ভুল অপশন:**

- ক. O(n): Linear Search-এর সময়।
- গ. O(n log n): দক্ষ comparison sort-এর সময়।
- ঘ. O(1): কেবল best case (প্রথম তুলনাতেই পাওয়া গেলে)।

---

### ২. Worst-case complexity of Quick Sort?

- ক. O(n log n)
- খ. O(log n)
- **গ. O(n²)** ✅
- ঘ. O(n)

**ব্যাখ্যা:** প্রতিবার pivot সবচেয়ে ছোট বা বড় element হলে partition অত্যন্ত অসম হয়। যেমন প্রথম বা শেষ element-কে pivot ধরলে আগে থেকে sorted array-তে এমন হয়।

**সমাধান:**

সূত্র: T(n) = T(n − 1) + O(n)

মোট তুলনা = (n − 1) + (n − 2) + ... + 1

= n(n − 1) / 2

∴ সময় = **O(n²)**

**যাচাই:**

n = 5 হলে তুলনা = 4 + 3 + 2 + 1 = 10

5 × 4 / 2 = 10 ✓

**ভুল অপশন:**

- ক. O(n log n): best ও average case।
- খ. O(log n): balanced partition-এ recursion stack-এর গভীরতা এই মানের হয়, মোট সময় নয়।
- ঘ. O(n): সব element অন্তত একবার দেখতে হয়, তবে worst case এর চেয়ে অনেক বেশি।

---

### ৩. Which data structure uses LIFO?

- ক. Queue
- **খ. Stack** ✅
- গ. Tree
- ঘ. Graph

**ব্যাখ্যা:** **LIFO (Last In First Out)**: সবশেষে যা ঢোকে তা আগে বের হয়। Stack-এর প্রধান অপারেশন push, pop ও peek। ব্যবহার: function call, undo, expression evaluation।

উদাহরণ: push 1, push 2, push 3 করার পর pop করলে প্রথমে 3 বের হবে।

**ভুল অপশন:**

- ক. Queue: FIFO।
- গ. Tree: hierarchical স্ট্রাকচার।
- ঘ. Graph: vertex ও edge-এর সমষ্টি।

---

### ৪. Minimum number of edges in a tree with n nodes?

- ক. n
- খ. n+1
- **গ. n-1** ✅
- ঘ. n²

**ব্যাখ্যা:** Tree হলো connected ও cycle-বিহীন graph। n (≥ 1) node-এর tree-তে সবসময় ঠিক **n − 1** টি edge থাকে। তাই সর্বনিম্ন ও সর্বোচ্চ সংখ্যা একই।

**সমাধান:**

সূত্র: E = n − 1

root ছাড়া প্রতিটি node-এর একটি করে parent edge আছে

root ছাড়া node সংখ্যা = n − 1

∴ edge সংখ্যা = **n − 1**

**যাচাই:**

n = 4 হলে: A — B — C — D

edge আছে 3টি

4 − 1 = 3 ✓

**ভুল অপশন:**

- ক. n: n টি edge হলে connected graph-এ cycle তৈরি হয়।
- খ. n+1: একাধিক cycle তৈরি হয়।
- ঘ. n²: simple graph-এ এত edge সম্ভব নয়।

---

### ৫. BFS uses:

- ক. Stack
- **খ. Queue** ✅
- গ. Priority Queue
- ঘ. Heap

**ব্যাখ্যা:** **Breadth First Search** আগে সব প্রতিবেশী node দেখে, তারপর পরের স্তরে যায়। FIFO Queue এই ক্রম বজায় রাখে। Time complexity (adjacency list) O(V + E)। Unweighted graph-এ BFS shortest path দেয়।

**ভুল অপশন:**

- ক. Stack: DFS-এ ব্যবহৃত হয়।
- গ. Priority Queue: Dijkstra ও Prim-এ ব্যবহৃত হয়।
- ঘ. Heap: priority queue বাস্তবায়ন ও Heap Sort-এ ব্যবহৃত হয়।

---

### ৬. Which scheduling avoids starvation?

- ক. FCFS
- খ. SJF
- গ. Priority
- **ঘ. Round Robin** ✅

**ব্যাখ্যা:** **Round Robin** প্রতিটি process-কে পালা করে নির্দিষ্ট time quantum দেয়। n টি process ও quantum q হলে পরের পালার জন্য সর্বোচ্চ অপেক্ষা প্রায় (n − 1) × q (context switch বাদে)। তাই কেউ অনির্দিষ্টকাল বঞ্চিত হয় না।

⚠️ **নোট:** প্রতিটি process শেষ হলে **FCFS-এও starvation হয় না**, যদিও convoy effect-এ অপেক্ষা দীর্ঘ হতে পারে। তবে প্রথম process অসীম loop-এ আটকে থাকলে non-preemptive FCFS-এ বাকিরা সুযোগ পায় না। তাই পরীক্ষায় সবচেয়ে উপযুক্ত উত্তর **Round Robin**।

**ভুল অপশন:**

- ক. FCFS: উপরের নোট দেখো।
- খ. SJF: ছোট job বারবার এলে বড় job বঞ্চিত হতে পারে।
- গ. Priority: কম priority-র process বঞ্চিত হতে পারে; সমাধান **aging**।

---

### ৭. Deadlock requires:

- ক. 2 conditions
- খ. 3 conditions
- **গ. 4 conditions** ✅
- ঘ. 5 conditions

**ব্যাখ্যা:** Coffman-এর চারটি শর্ত **একসাথে** থাকলে deadlock হতে পারে:

1. **Mutual Exclusion:** resource একবারে একটি process ব্যবহার করে
2. **Hold and Wait:** একটি resource ধরে রেখে অন্যটির অপেক্ষা
3. **No Preemption:** জোর করে resource কেড়ে নেওয়া যায় না
4. **Circular Wait:** process-গুলো চক্রাকারে একে অপরের অপেক্ষায় থাকে

যেকোনো একটি শর্ত ভাঙলে deadlock প্রতিরোধ করা যায়।

**ঘটনাক্রম:** ১৯৭১ সালে E. G. Coffman ও সহগবেষকরা এই শর্তগুলো সুসংবদ্ধভাবে উপস্থাপন করেন।

**ভুল অপশন:** ২, ৩ বা ৫ সংখ্যাগুলো প্রচলিত তত্ত্বের সাথে মেলে না।

---

### ৮. Thrashing occurs due to:

- ক. CPU overload
- **খ. Excessive paging** ✅
- গ. Deadlock
- ঘ. Fragmentation

**ব্যাখ্যা:** Process-গুলোর প্রয়োজনের তুলনায় memory frame কম হলে বারবার page fault হয়। তখন system কাজের চেয়ে page আনা-নেওয়াতেই বেশি সময় ব্যয় করে এবং CPU utilization কমে যায়। প্রতিকার: working set model, page fault frequency নিয়ন্ত্রণ, multiprogramming-এর মাত্রা কমানো।

**ভুল অপশন:**

- ক. CPU overload: thrashing-এ CPU বরং অনেক সময় অলস থাকে।
- গ. Deadlock: process-গুলো অপেক্ষায় আটকে যাওয়া, আলাদা সমস্যা।
- ঘ. Fragmentation: memory-র অপচয়, thrashing-এর সরাসরি সংজ্ঞাগত কারণ নয়।

---

### ৯. Page replacement algorithm with least faults generally:

- ক. FIFO
- **খ. LRU** ✅
- গ. Random
- ঘ. FCFS

**ব্যাখ্যা:** **LRU (Least Recently Used)** সবচেয়ে দীর্ঘ সময় অব্যবহৃত page সরায়। locality of reference-এর কারণে বাস্তবে এটি সাধারণত FIFO ও Random-এর চেয়ে কম fault দেয়। LRU-তে Belady's anomaly হয় না।

⚠️ **নোট:** তাত্ত্বিকভাবে সর্বনিম্ন fault দেয় **Optimal (OPT)**, যা অপশনে নেই। এটি ভবিষ্যতের reference জানা ধরে নেয়। কিছু বিশেষ reference string-এ LRU অন্য পদ্ধতির চেয়ে খারাপও করতে পারে; তাই প্রশ্নে "generally" বলা হয়েছে।

**ভুল অপশন:**

- ক. FIFO: সবচেয়ে পুরোনো page সরায়; Belady's anomaly হতে পারে।
- গ. Random: ব্যবহারের ইতিহাস বিবেচনা করে না।
- ঘ. FCFS: মূলত CPU/disk scheduling-এর নাম।

---

### ১০. Semaphore is used for:

- ক. Scheduling
- খ. Memory allocation
- **গ. Synchronization** ✅
- ঘ. Paging

**ব্যাখ্যা:** **Semaphore** একটি integer variable, যা `wait()` (P) ও `signal()` (V) নামের atomic অপারেশন দিয়ে নিয়ন্ত্রিত হয়। এটি process synchronization ও critical section-এ প্রবেশ নিয়ন্ত্রণ করে। ধরন: binary ও counting semaphore।

```c
wait(S);      // S কম থাকলে অপেক্ষা
/* critical section */
signal(S);    // resource ছেড়ে দেওয়া
```

**ঘটনাক্রম:** Edsger W. Dijkstra ১৯৬০-এর দশকে semaphore ধারণা দেন।

**ভুল অপশন:**

- ক. Scheduling: scheduler-এর কাজ।
- খ. Memory allocation: memory manager-এর কাজ।
- ঘ. Paging: memory management কৌশল।

---

### ১১. Which normal form removes transitive dependency?

- ক. 1NF
- খ. 2NF
- **গ. 3NF** ✅
- ঘ. BCNF

**ব্যাখ্যা:** কোনো non-key attribute অন্য non-key attribute-এর মাধ্যমে key-র ওপর নির্ভর করলে তা transitive dependency। **3NF** = 2NF + non-prime attribute-এর transitive dependency নেই।

উদাহরণ: `Student(ID, DeptID, DeptName)`-এ ID → DeptID → DeptName। ভাগ করলে হয় `Student(ID, DeptID)` ও `Department(DeptID, DeptName)`।

⚠️ **নোট:** BCNF 3NF-এর চেয়ে কঠোর, তাই সেখানেও এমন dependency থাকে না। প্রশ্নে সাধারণত যে ধাপে প্রথম দূর হয় সেটি চাওয়া হয়।

**ভুল অপশন:**

- ক. 1NF: atomic value নিশ্চিত করে।
- খ. 2NF: partial dependency দূর করে।
- ঘ. BCNF: প্রতিটি non-trivial dependency-র বাম পাশ superkey হতে হয়।

---

### ১২. ACID property 'A' stands for:

- ক. Accuracy
- **খ. Atomicity** ✅
- গ. Access
- ঘ. Allocation

**ব্যাখ্যা:** ACID = **Atomicity, Consistency, Isolation, Durability**। Atomicity মানে transaction-এর সব কাজ সম্পন্ন হবে, নয়তো কোনোটিই কার্যকর হবে না। যেমন টাকা পাঠাতে debit হয়ে credit ব্যর্থ হলে পুরোটা rollback হয়।

**ঘটনাক্রম:** ১৯৮৩ সালে Theo Härder ও Andreas Reuter "ACID" শব্দটি প্রচলন করেন।

**ভুল অপশন:** Accuracy, Access ও Allocation ACID-এর কোনো property নয়।

---

### ১৩. Primary key can be:

- ক. NULL
- খ. Duplicate
- **গ. Unique & Not NULL** ✅
- ঘ. Foreign

**ব্যাখ্যা:** Primary key table-এর প্রতিটি row আলাদাভাবে শনাক্ত করে, তাই এটি unique ও NOT NULL। একটি table-এ একটিই primary key থাকে, তবে তা একাধিক column নিয়ে (composite) হতে পারে। কোনো column একই সাথে primary key ও foreign key-ও হতে পারে, কিন্তু সেটি primary key-র আবশ্যিক বৈশিষ্ট্য নয়।

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

**ভুল অপশন:**

- ক. NULL: অনুমোদিত নয়।
- খ. Duplicate: অনুমোদিত নয়।
- ঘ. Foreign: অন্য table-এর key-কে reference করার ভূমিকা।

---

### ১৪. SQL clause used with aggregate & non-aggregate column:

- ক. HAVING
- খ. WHERE
- **গ. GROUP BY** ✅
- ঘ. ORDER BY

**ব্যাখ্যা:** SELECT-এ aggregate function-এর সাথে সাধারণ column থাকলে সাধারণত সেই column **GROUP BY**-তে দিতে হয় (functional dependency-র কিছু ব্যতিক্রম আছে)।

```sql
SELECT dept, COUNT(*) AS total
FROM students
GROUP BY dept
HAVING COUNT(*) > 10;
```

**ভুল অপশন:**

- ক. HAVING: group তৈরির পর group filter করে।
- খ. WHERE: group করার আগে row filter করে।
- ঘ. ORDER BY: ফলাফল সাজায়।

---

### ১৫. Join that returns common records:

- ক. LEFT
- খ. RIGHT
- **গ. INNER** ✅
- ঘ. FULL

**ব্যাখ্যা:** **INNER JOIN** কেবল সেই row-গুলো দেয়, যেখানে দুই table-এ join condition মেলে।

```sql
SELECT s.name, d.dept_name
FROM students s
INNER JOIN departments d ON s.dept_id = d.id;
```

**ভুল অপশন:**

- ক. LEFT: বাম table-এর সব row ও ডানের মিল থাকা row।
- খ. RIGHT: ডান table-এর সব row ও বামের মিল থাকা row।
- ঘ. FULL: দুই table-এর সব row; অমিল অংশে NULL।

---

### ১৬. TCP is:

- ক. Connectionless
- **খ. Reliable** ✅
- গ. Unreliable
- ঘ. Stateless

**ব্যাখ্যা:** **TCP (Transmission Control Protocol)** নির্ভরযোগ্য, connection-oriented, Transport layer প্রোটোকল। এটি three-way handshake (SYN → SYN-ACK → ACK), sequence number, acknowledgment, retransmission, flow control ও congestion control ব্যবহার করে।

⚠️ **নোট:** TCP সংযোগের অবস্থা সংরক্ষণ করে, তাই এটি stateful। অপশনে "Connection-oriented" থাকলে সেটিও সঠিক হতো।

**ভুল অপশন:**

- ক. Connectionless: UDP-র বৈশিষ্ট্য।
- গ. Unreliable: UDP-র বৈশিষ্ট্য।
- ঘ. Stateless: TCP stateful।

---

### ১৭. Which layer handles routing?

- ক. Transport
- **খ. Network** ✅
- গ. Data Link
- ঘ. Session

**ব্যাখ্যা:** OSI মডেলের **Network layer (Layer 3)** logical addressing (IP) ও routing করে। Router এই স্তরের প্রধান ডিভাইস।

**ভুল অপশন:**

- ক. Transport (Layer 4): end-to-end যোগাযোগ, port।
- গ. Data Link (Layer 2): framing, MAC address, switching।
- ঘ. Session (Layer 5): session স্থাপন ও নিয়ন্ত্রণ।

---

### ১৮. Port number size:

- ক. 8 bit
- **খ. 16 bit** ✅
- গ. 32 bit
- ঘ. 64 bit

**ব্যাখ্যা:** TCP ও UDP header-এ source ও destination port প্রতিটি 16 bit।

**সমাধান:**

সূত্র: মোট মান = 2ᵇ (b = bit সংখ্যা)

মোট port = 2¹⁶

= 65,536

পরিসর = **0 থেকে 65535**

**যাচাই:**

65535 + 1 = 65536 = 2¹⁶ ✓

**ভুল অপশন:** 8 bit-এ মাত্র 256টি মান হয়। 32 ও 64 bit TCP/UDP port-এর আকার নয়। পরিসর: well-known 0–1023, registered 1024–49151, dynamic 49152–65535।

---

### ১৯. IPv4 size:

- ক. 16 bit
- **খ. 32 bit** ✅
- গ. 64 bit
- ঘ. 128 bit

**ব্যাখ্যা:** IPv4 address 32 bit, যা চারটি 8-bit octet হিসেবে dotted decimal-এ লেখা হয়, যেমন 192.168.1.1।

**সমাধান:**

সূত্র: মোট bit = octet সংখ্যা × 8

= 4 × 8

= **32 bit**

মোট address = 2³²

= 4,294,967,296

**যাচাই:**

8 + 8 + 8 + 8 = 32 ✓

**ভুল অপশন:**

- ক ও গ: IP address-এর আকার নয়।
- ঘ. 128 bit: IPv6-এর আকার।

---

### ২০. Sliding window is used for:

- ক. Routing
- **খ. Flow control** ✅
- গ. Switching
- ঘ. Framing

**ব্যাখ্যা:** **Sliding Window** পদ্ধতিতে প্রেরক acknowledgment পাওয়ার আগে window-র আকার পর্যন্ত একাধিক frame বা byte পাঠাতে পারে। এতে প্রাপকের সামর্থ্য অনুযায়ী প্রবাহ নিয়ন্ত্রিত হয় এবং link-এর ব্যবহার বাড়ে। Go-Back-N ও Selective Repeat এর ওপর ভিত্তি করে error control-ও করে।

**ভুল অপশন:**

- ক. Routing: পথ নির্বাচন।
- গ. Switching: frame বা packet এক port থেকে অন্য port-এ পাঠানো।
- ঘ. Framing: bit stream-কে frame-এ ভাগ করা।

---

### ২১. First phase of SDLC:

- ক. Coding
- খ. Testing
- **গ. Requirement Analysis** ✅
- ঘ. Maintenance

**ব্যাখ্যা:** দেওয়া অপশনগুলোর মধ্যে **Requirement Analysis** সবার আগে আসে। এখানে ব্যবহারকারীর চাহিদা সংগ্রহ করে SRS (Software Requirements Specification) তৈরি করা হয়।

**ঘটনাক্রম:** Requirement Analysis → Design → Coding → Testing → Deployment → Maintenance

⚠️ **নোট:** অনেক SDLC বর্ণনায় প্রথম ধাপ **Planning** বা feasibility study। সেটি অপশনে থাকলে উৎস বা পাঠ্যবই অনুযায়ী উত্তর বদলাতে পারে।

**ভুল অপশন:** Coding, Testing ও Maintenance requirement নির্ধারণের পরের ধাপ।

---

### ২২. Waterfall model is:

- ক. Iterative
- **খ. Linear** ✅
- গ. Spiral
- ঘ. Agile

**ব্যাখ্যা:** **Waterfall** একটি linear sequential মডেল: এক ধাপ শেষ করে পরের ধাপে যাওয়া হয়। Requirement স্পষ্ট ও স্থির থাকলে এটি উপযোগী; পরে পরিবর্তন করা ব্যয়বহুল।

**ঘটনাক্রম:** ১৯৭০ সালে Winston W. Royce-এর প্রবন্ধে ধাপভিত্তিক এই চিত্র পরিচিতি পায় (তিনি এর সীমাবদ্ধতাও দেখান)।

**ভুল অপশন:**

- ক. Iterative: বারবার চক্রে উন্নয়ন।
- গ. Spiral: risk analysis-কেন্দ্রিক আলাদা মডেল (Barry Boehm)।
- ঘ. Agile: iterative ও incremental পদ্ধতি।

---

### ২৩. Black-box testing checks:

- ক. Internal logic
- খ. Code
- **গ. Functionality** ✅
- ঘ. Structure

**ব্যাখ্যা:** **Black-box testing**-এ ভেতরের code না দেখে input দিয়ে output যাচাই করা হয়। কৌশল: Equivalence Partitioning, Boundary Value Analysis, Decision Table।

উদাহরণ: বয়সের বৈধ সীমা 18–60 হলে 17, 18, 60, 61 দিয়ে পরীক্ষা করা।

**ভুল অপশন:** Internal logic, Code ও Structure পরীক্ষা করা হয় **White-box testing**-এ।

---

### ২৪. Cyclomatic complexity measures:

- ক. Code length
- **খ. Number of paths** ✅
- গ. Memory
- ঘ. Bugs

**ব্যাখ্যা:** Cyclomatic complexity program-এর control flow graph-এ **linearly independent path**-এর সংখ্যা মাপে। মান বেশি হলে পরীক্ষা ও রক্ষণাবেক্ষণ সাধারণত কঠিন হয়। সূত্র: V(G) = E − N + 2P (E = edge, N = node, P = connected component)।

**সমাধান:**

উদাহরণ: একটি `if-else` যুক্ত program

edge, E = 4

node, N = 4

component, P = 1

V(G) = E − N + 2P

= 4 − 4 + 2 × 1

= **2**

**ঘটনাক্রম:** ১৯৭৬ সালে Thomas J. McCabe এই metric প্রস্তাব করেন।

⚠️ **নোট:** এটি সম্ভাব্য সব execution path-এর সংখ্যা নয়; loop থাকলে সেই সংখ্যা অনেক বড় হতে পারে।

**যাচাই:**

decision সংখ্যা = 1

V(G) = decision + 1 = 2 ✓

**ভুল অপশন:**

- ক. Code length: LOC দিয়ে মাপা হয়।
- গ. Memory: space complexity বা profiling-এর বিষয়।
- ঘ. Bugs: সরাসরি bug গণনা করে না।

---

### ২৫. Agile focuses on:

- ক. Documentation
- **খ. Customer interaction** ✅
- গ. Rigid plan
- ঘ. No testing

**ব্যাখ্যা:** Agile Manifesto-র চারটি মূল্যবোধ:

1. Individuals and interactions over processes and tools
2. Working software over comprehensive documentation
3. **Customer collaboration** over contract negotiation
4. Responding to change over following a plan

Agile-এ ছোট iteration-এ কাজ করে নিয়মিত customer feedback নেওয়া হয়।

**ঘটনাক্রম:** ২০০১ সালে যুক্তরাষ্ট্রের Utah-এর Snowbird-এ ১৭ জন সফটওয়্যার বিশেষজ্ঞ Agile Manifesto তৈরি করেন।

**ভুল অপশন:**

- ক. Documentation: প্রয়োজনীয়, তবে working software বেশি গুরুত্ব পায়।
- গ. Rigid plan: Agile পরিবর্তনকে গ্রহণ করে।
- ঘ. No testing: Agile-এ ধারাবাহিক testing হয়।

---

### ২৬. Lexical analyzer generates:

- ক. Parse tree
- **খ. Tokens** ✅
- গ. Assembly code
- ঘ. Object code

**ব্যাখ্যা:** Compiler-এর প্রথম ধাপ lexical analysis source code-এর character stream পড়ে **token** তৈরি করে এবং সাধারণত whitespace ও comment বাদ দেয়।

উদাহরণ: `int x = 10;` থেকে token: `int`, `x`, `=`, `10`, `;` (মোট ৫টি)।

**ভুল অপশন:**

- ক. Parse tree: syntax analyzer তৈরি করে।
- গ. Assembly code: code generation-এর ফল হতে পারে।
- ঘ. Object code: compile/assemble প্রক্রিয়ার পরবর্তী ধাপের ফল।

---

### ২৭. Parsing is done in:

- ক. Lexical phase
- **খ. Syntax phase** ✅
- গ. Code gen
- ঘ. Optimization

**ব্যাখ্যা:** **Syntax analysis**-কেই parsing বলে। Parser token-গুলো grammar অনুযায়ী আছে কি না যাচাই করে parse tree তৈরি করে। ধরন: top-down (যেমন LL) ও bottom-up (যেমন LR)।

**ঘটনাক্রম:** Lexical → Syntax → Semantic → Intermediate Code → Optimization → Code Generation

**ভুল অপশন:**

- ক. Lexical: token তৈরি।
- গ. Code gen: target code তৈরি।
- ঘ. Optimization: code-এর দক্ষতা বাড়ানো।

---

### ২৮. Symbol table stores:

- ক. Keywords
- **খ. Identifiers info** ✅
- গ. Machine code
- ঘ. Operators

**ব্যাখ্যা:** **Symbol table** variable, function, class ইত্যাদি identifier-এর নাম, type, scope, memory location প্রভৃতি তথ্য রাখে। Compiler-এর বিভিন্ন ধাপ এটি ব্যবহার করে। সাধারণত hash table দিয়ে বাস্তবায়ন করা হয়।

**ভুল অপশন:**

- ক. Keywords: আগে থেকে নির্ধারিত; কিছু compiler আলাদা বা একই table-এ রাখতে পারে, কিন্তু মূল উদ্দেশ্য identifier।
- গ. Machine code: output code-এ থাকে।
- ঘ. Operators: language-এর পূর্বনির্ধারিত অংশ।

---

### ২৯. XOR truth output when inputs differ?

- ক. 0
- **খ. 1** ✅
- গ. Both
- ঘ. None

**ব্যাখ্যা:** XOR (Exclusive OR)-এ দুই input ভিন্ন হলে output 1, একই হলে 0। Boolean রূপ: Y = A'B + AB'

| A   | B   | A ⊕ B |
| --- | --- | ----- |
| 0   | 0   | 0     |
| 0   | 1   | 1     |
| 1   | 0   | 1     |
| 1   | 1   | 0     |

**ভুল অপশন:** 0 আসে কেবল input একই হলে। নির্দিষ্ট input-এ output একটিই, তাই "Both" বা "None" হয় না।

---

### ৩০. Flip-flop is:

- ক. Combinational
- **খ. Sequential** ✅
- গ. Linear
- ঘ. Analog

**ব্যাখ্যা:** **Flip-flop** ১ bit তথ্য ধরে রাখার memory element। এর output বর্তমান input এবং আগের state-এর ওপর নির্ভর করতে পারে, তাই এটি sequential circuit। ধরন: SR, JK, D, T।

**ভুল অপশন:**

- ক. Combinational: output কেবল বর্তমান input-এর ওপর নির্ভরশীল (adder, MUX)।
- গ. Linear: এই শ্রেণিবিভাগে প্রযোজ্য নয়।
- ঘ. Analog: flip-flop digital circuit।

---

### ৩১. Number of select lines in 8:1 MUX:

- ক. 2
- **খ. 3** ✅
- গ. 4
- ঘ. 8

**ব্যাখ্যা:** Multiplexer অনেক input থেকে select line-এর মান অনুযায়ী একটিকে output-এ পাঠায়।

**সমাধান:**

সূত্র: 2ˢ = N (s = select line, N = input)

2ˢ = 8

2ˢ = 2³

∴ s = **3**

**যাচাই:**

3টি select line-এ সংমিশ্রণ: 000 থেকে 111

মোট = 2³ = 8 ✓

**ভুল অপশন:** 2টি line দিয়ে 4:1, 4টি দিয়ে 16:1 MUX হয়। 8 হলো input সংখ্যা।

---

### ৩২. Heap data structure used in:

- ক. BFS
- খ. DFS
- **গ. Dijkstra** ✅
- ঘ. Topological sort

**ব্যাখ্যা:** **Dijkstra** অ্যালগরিদমে সবচেয়ে কম দূরত্বের vertex দ্রুত বের করতে **min-heap** (priority queue) ব্যবহার করা হয়। Binary heap ও adjacency list-এ সময় O((V + E) log V)। Heap ছাড়া array দিয়েও করা যায় (O(V²))। এটি ঋণাত্মক edge weight-এ সঠিক ফলের নিশ্চয়তা দেয় না।

**ঘটনাক্রম:** Edsger W. Dijkstra ১৯৫৬ সালে অ্যালগরিদমটি উদ্ভাবন করেন এবং ১৯৫৯ সালে প্রকাশ করেন।

**ভুল অপশন:**

- ক. BFS: Queue।
- খ. DFS: Stack বা recursion।
- ঘ. Topological sort: সাধারণত Queue (Kahn) বা DFS।

---

### ৩৩. Worst-case BST search:

- ক. O(log n)
- **খ. O(n)** ✅
- গ. O(1)
- ঘ. O(n log n)

**ব্যাখ্যা:** Binary Search Tree একদিকে হেলে (skewed) গেলে তা linked list-এর মতো হয়, তখন সব node দেখতে হতে পারে। AVL বা Red-Black Tree-তে worst case O(log n)।

**সমাধান:**

সূত্র: search সময় = O(h), h = tree-র উচ্চতা

skewed tree-তে h = n − 1 (edge হিসেবে)

সময় = O(n − 1)

= **O(n)**

**যাচাই:**

ক্রমে 1, 2, 3, 4 insert করলে সব node ডানে যায়

4 খুঁজতে তুলনা লাগে 4টি = n ✓

**ভুল অপশন:**

- ক. O(log n): balanced tree-তে।
- গ. O(1): কেবল root-এই পাওয়া গেলে (best case)।
- ঘ. O(n log n): একটি search-এ এত সময় লাগে না।

---

### ৩৪. Context switch occurs in:

- ক. Process
- খ. Thread
- **গ. Both** ✅
- ঘ. None

**ব্যাখ্যা:** CPU এক process বা thread থেকে অন্যটিতে যাওয়ার সময় বর্তমান অবস্থা (register, program counter ইত্যাদি) সংরক্ষণ করে নতুনটির অবস্থা load করে। একই process-এর thread-এর মধ্যে switch সাধারণত দ্রুত, কারণ address space বদলাতে হয় না।

**ভুল অপশন:** শুধু Process বা শুধু Thread অসম্পূর্ণ; "None" ভুল।

---

### ৩৫. Which avoids deadlock?

- **ক. Banker's Algorithm** ✅
- খ. FIFO
- গ. LRU
- ঘ. FCFS

**ব্যাখ্যা:** **Banker's Algorithm** resource দেওয়ার আগে দেখে system **safe state**-এ থাকবে কি না। অনিরাপদ হলে অনুরোধটি অপেক্ষায় রাখে। শর্ত: প্রতিটি process-এর সর্বোচ্চ চাহিদা আগে জানতে হয়। সূত্র: Need = Max − Allocation।

**ঘটনাক্রম:** Edsger W. Dijkstra অ্যালগরিদমটি তৈরি করেন।

**ভুল অপশন:**

- খ. FIFO: page replacement বা queue নীতি।
- গ. LRU: page replacement।
- ঘ. FCFS: scheduling নীতি।

---

### ৩৬. Foreign key ensures:

- ক. Redundancy
- **খ. Integrity** ✅
- গ. Duplication
- ঘ. Speed

**ব্যাখ্যা:** **Foreign key** referential integrity নিশ্চিত করে: child table-এর মান parent table-এর referenced key-তে থাকতে হবে (column nullable হলে NULL অনুমোদিত)।

```sql
CREATE TABLE enrollments (
    id INT PRIMARY KEY,
    student_id INT,
    FOREIGN KEY (student_id) REFERENCES students(id)
);
```

**ভুল অপশন:**

- ক ও গ: Redundancy বা duplication তৈরি করা এর উদ্দেশ্য নয়।
- ঘ. Speed: দ্রুততার জন্য index ব্যবহৃত হয়; foreign key নিজে সেই নিশ্চয়তা দেয় না।

---

### ৩৭. DNS works on:

- ক. TCP
- খ. UDP
- **গ. Both** ✅
- ঘ. ICMP

**ব্যাখ্যা:** DNS **port 53**-এ UDP ও TCP দুটোই ব্যবহার করে। সাধারণ query সচরাচর UDP-তে যায়। বড় বা truncated response এবং zone transfer-এ TCP ব্যবহৃত হয়। RFC 7766 অনুযায়ী সব general-purpose DNS implementation-কে দুটোই সমর্থন করতে হবে।

**ভুল অপশন:**

- ক ও খ: একটি মাত্র বললে অসম্পূর্ণ।
- ঘ. ICMP: error ও diagnostic বার্তার প্রোটোকল (যেমন ping)।

---

### ৩৮. Binary tree max nodes at level l:

- **ক. 2^l** ✅ _(root level 0 হলে; PDF-এর উত্তর)_
- **খ. 2^(l-1)** ✅ _(root level 1 হলে)_
- গ. l²
- ঘ. 2l

**ব্যাখ্যা:** প্রতিটি node-এর সর্বোচ্চ ২টি child থাকে, তাই প্রতি স্তরে সর্বোচ্চ node সংখ্যা দ্বিগুণ হয়।

**সমাধান:**

সূত্র (root level 0):

level 0-তে node = 1 = 2⁰

level 1-তে node = 2 = 2¹

level 2-তে node = 4 = 2²

∴ level l-তে সর্বোচ্চ node = **2ˡ**

সূত্র (root level 1):

level 1-তে node = 1 = 2⁰

level 2-তে node = 2 = 2¹

∴ level l-তে সর্বোচ্চ node = **2ˡ⁻¹**

⚠️ **নোট:** প্রশ্নে root-এর level বলা নেই, তাই উত্তর convention-এর ওপর নির্ভরশীল। পরীক্ষায় আগে দেখো root-কে level 0 না 1 ধরা হয়েছে। কিছু না বলা থাকলে এবং দুটি অপশনই থাকলে প্রশ্নটি দ্ব্যর্থক।

**যাচাই:**

তৃতীয় স্তরে (root, child, grandchild) node = 4

root level 0 হলে l = 2, 2² = 4 ✓

root level 1 হলে l = 3, 2³⁻¹ = 4 ✓

**ভুল অপশন:** l² ও 2l উপরের দ্বিগুণ হওয়ার নিয়মের সাথে সব স্তরে মেলে না।

---

### ৩৯. Hashing average search:

- **ক. O(1)** ✅
- খ. O(n)
- গ. O(log n)
- ঘ. O(n log n)

**ব্যাখ্যা:** Hash function key থেকে সরাসরি index বের করে। ভালো hash function ও নিয়ন্ত্রিত load factor থাকলে average search O(1)। অনেক collision হলে worst case O(n) হতে পারে।

**সমাধান:**

সূত্র (chaining): গড় সময় = O(1 + α)

load factor, α = n / m (n = key, m = slot)

table resize করে α ধ্রুবক রাখলে

O(1 + α) = **O(1)**

**যাচাই:**

n = 50, m = 100 হলে α = 0.5

গড় chain-এর দৈর্ঘ্য ছোট ও ধ্রুবক সীমার মধ্যে ✓

**ভুল অপশন:**

- খ. O(n): worst case।
- গ. O(log n): balanced search tree বা binary search।
- ঘ. O(n log n): sorting-এর সময়।

---

### ৪০. Virtual memory provides:

- ক. Extra CPU
- **খ. Extra RAM illusion** ✅
- গ. Security
- ঘ. Bandwidth

**ব্যাখ্যা:** **Virtual memory** secondary storage ব্যবহার করে physical RAM-এর চেয়ে বড় memory থাকার ধারণা দেয়। প্রয়োজনীয় page-ই RAM-এ আনা হয় (demand paging)। এটি process-গুলোর address space আলাদা রেখে সুরক্ষাতেও সাহায্য করে, তবে এই প্রশ্নে মূল সুবিধা চাওয়া হয়েছে। বাস্তবে RAM বাড়ে না এবং disk RAM-এর চেয়ে ধীর।

**ভুল অপশন:**

- ক. Extra CPU: processor বাড়ায় না।
- গ. Security: সহায়ক সুবিধা, প্রধান উত্তর নয়।
- ঘ. Bandwidth: network বা data transfer ক্ষমতার বিষয়।

---
