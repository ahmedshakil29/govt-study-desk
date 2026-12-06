# # BB AD (ICT) EXAM 1 - ALL

> Subject: All
> মোট প্রশ্ন: ২৬ টি
> Exam Mode

## 📌 গুরুত্বপূর্ণ তথ্য: PDF-এর উত্তর সম্পর্কে

আপলোড করা PDF-টি একটি **অমীমাংসিত পরীক্ষার পেজ** (Answered 0/26)। এতে কোনো উত্তর চিহ্নিত নেই, তাই "PDF-এর উত্তর ভুল" ধরনের কোনো ভুল নেই। সব উত্তর নিচে আমি নিজে যাচাই করে দিয়েছি। তবে প্রশ্নের লেখায় কিছু ত্রুটি/মতভেদ আছে, সেগুলো টেবিলে দেওয়া হলো:

| প্রশ্ন নং | সমস্যা                                                                | এই ফাইলে যা করা হয়েছে              |
| --------- | --------------------------------------------------------------------- | ----------------------------------- |
| ৩         | PAS, SLIP, SMTP — তিনটিই "synchronous protocol" নয়; প্রশ্নটি অস্পষ্ট | SLIP সবচেয়ে সম্ভাব্য, ⚠️ নোটসহ     |
| ৫         | Classic Ethernet ও Switched Ethernet-এ উত্তর আলাদা                    | ১ (classic), ⚠️ নোটসহ               |
| ৬         | Channel ও Link — দুটোই কাছাকাছি অর্থ                                  | Channel, ⚠️ নোটসহ                   |
| ৭         | অপশনে **"AFTER VIEW"** — এটি আসলে **ALTER VIEW**-এর বানান ভুল         | AFTER VIEW (= ALTER VIEW), ⚠️ নোটসহ |
| ৮         | SDLC-তে সবচেয়ে বেশি সময়ের ফেজ মডেলভেদে আলাদা                        | Testing, ⚠️ নোটসহ                   |
| ১৩        | দুটি অপশন দেখতে প্রায় একই (`~` ও `-`)                                | প্রথম অপশন, ⚠️ নোটসহ                |
| ১৮        | C++ স্ট্যান্ডার্ড ও সম্ভাব্য উত্তরমালায় পার্থক্য থাকতে পারে          | Conversion Operator, ⚠️ নোটসহ       |
| ২০        | Java আউটপুট আসলে `-8.0`, অপশনে `-8.0` নেই                             | -8 (নিকটতম), ⚠️ নোটসহ               |
| ২২        | `print 9//2` Python 2 সিনট্যাক্স; Python 3-এ SyntaxError              | 4, ⚠️ নোটসহ                         |

---

### ১. Which tool could be used for detecting vulnerability through SQL Injection?

- ক. nmap
- খ. metasploit
- গ. bit defender
- **ঘ. sqlmap** ✅

**ব্যাখ্যা:** `sqlmap` একটি ওপেন-সোর্স penetration testing টুল, যা স্বয়ংক্রিয়ভাবে SQL Injection দুর্বলতা শনাক্ত ও exploit করতে পারে। এটি বিভিন্ন ডাটাবেস (MySQL, PostgreSQL, Oracle, MSSQL ইত্যাদি) সমর্থন করে।

**ভুল অপশন:**

- **nmap:** নেটওয়ার্ক স্ক্যানার; ওপেন পোর্ট ও সার্ভিস খোঁজে, SQL Injection নয়।
- **metasploit:** সাধারণ exploitation framework; SQL Injection শনাক্তের বিশেষায়িত টুল নয়।
- **bit defender:** একটি অ্যান্টিভাইরাস/সিকিউরিটি সফটওয়্যার।

---

### ২. Which of the following data structure is non-linear type?

- ক. Strings
- খ. Lists
- গ. Stacks
- **ঘ. Trees** ✅

**ব্যাখ্যা:** Non-linear ডাটা স্ট্রাকচারে উপাদানগুলো ধারাবাহিক সারিতে থাকে না, বরং hierarchical বা জালের মতো সম্পর্কে থাকে। Tree-তে একটি node-এর একাধিক child থাকতে পারে, তাই এটি non-linear। Graph-ও non-linear।

**ভুল অপশন:**

- **Strings, Lists, Stacks:** সবগুলোতে উপাদান একটির পর একটি ক্রমে সাজানো, তাই এগুলো linear।

---

### ৩. Which of the following is not a standard synchronous communication protocol?

- ক. PAS
- খ. SDLC
- **গ. SLIP** ✅
- ঘ. SMTP

**ব্যাখ্যা:** Synchronous data link protocol-এর পরিচিত উদাহরণ: **BSC (Bisync), SDLC, HDLC**। **SLIP (Serial Line Internet Protocol)** সিরিয়াল লাইনে IP প্যাকেট পাঠানোর একটি **asynchronous** (start/stop বিট ভিত্তিক) প্রোটোকল, তাই এটি synchronous নয়।

⚠️ **নোট:** প্রশ্নটি ত্রুটিপূর্ণ/অস্পষ্ট। অপশনে তিনটি জিনিসই "standard synchronous protocol" নয়:

- **PAS** কোনো পরিচিত স্ট্যান্ডার্ড প্রোটোকল নয়।
- **SMTP** অ্যাপ্লিকেশন লেয়ার প্রোটোকল (ইমেইল পাঠানো), এটি synchronous/asynchronous শ্রেণিতে পড়ে না।
- **SLIP** হলো পরিচিত data link প্রোটোকলগুলোর মধ্যে একমাত্র asynchronous প্রোটোকল।

প্রশ্নটি সম্ভবত data link প্রোটোকলের প্রেক্ষাপটে করা, তাই SLIP সবচেয়ে যুক্তিসঙ্গত উত্তর। কিন্তু উত্তরটি নিশ্চিত নয়; পরীক্ষার মূল উত্তরমালায় অন্য কিছু থাকলে সেটি আলাদা হতে পারে।

**ভুল অপশন:**

- **SDLC:** IBM-এর synchronous, bit-oriented প্রোটোকল (HDLC-এর পূর্বসূরি)।

---

### ৪. Which of the standard protocol for network management features?

- ক. FTP
- খ. SNA
- **গ. SNMP** ✅
- ঘ. SMTP

**ব্যাখ্যা:** **SNMP (Simple Network Management Protocol)** নেটওয়ার্ক ডিভাইস (router, switch, server) পর্যবেক্ষণ ও ব্যবস্থাপনার জন্য ব্যবহৃত স্ট্যান্ডার্ড প্রোটোকল। এটি UDP পোর্ট 161/162 ব্যবহার করে।

**ভুল অপশন:**

- **FTP:** ফাইল ট্রান্সফার প্রোটোকল।
- **SNA:** IBM-এর Systems Network Architecture, একটি নেটওয়ার্ক আর্কিটেকচার।
- **SMTP:** ইমেইল পাঠানোর প্রোটোকল।

---

### ৫. How many pairs of stations can simultaneously communicate on Ethernet LAN?

- **ক. 1** ✅
- খ. 2
- গ. 3
- ঘ. Multiple

**ব্যাখ্যা:** ক্লাসিক Ethernet (bus/hub-ভিত্তিক) একটি shared মাধ্যম, যেখানে **CSMA/CD** পদ্ধতিতে একই সময়ে কেবল একটি স্টেশন ট্রান্সমিট করতে পারে। অর্থাৎ একসময়ে শুধু এক জোড়া স্টেশন যোগাযোগ করতে পারে। একসঙ্গে দুজন পাঠালে collision হয়।

⚠️ **নোট:** আধুনিক **switched Ethernet**-এ switch প্রতিটি পোর্টে আলাদা collision domain তৈরি করে, তাই একাধিক জোড়া একই সময়ে যোগাযোগ করতে পারে (Multiple)। কিন্তু প্রশ্নটি পাঠ্যবইয়ের classic Ethernet প্রেক্ষাপটের, তাই প্রচলিত উত্তর **১**। প্রশ্নে "switched" উল্লেখ থাকলে উত্তর হতো Multiple।

---

### ৬. A path for carrying signals between a source and a destination is known as

- ক. Router
- **খ. Channel** ✅
- গ. Link
- ঘ. Block

**ব্যাখ্যা:** **Channel** হলো সোর্স ও ডেস্টিনেশনের মধ্যে সিগন্যাল বহনের পথ বা মাধ্যম (যেমন তার, ফাইবার, বা বেতার ফ্রিকোয়েন্সি)।

⚠️ **নোট:** কিছু পাঠ্যবইয়ে "Link" শব্দটিও ডিভাইসের মধ্যকার যোগাযোগ পথ বোঝাতে ব্যবহৃত হয়। তবে "carrying **signals**" বাক্যাংশটি সাধারণত communication channel-এর সংজ্ঞা, তাই Channel-ই বেশি গ্রহণযোগ্য।

**ভুল অপশন:**

- **Router:** নেটওয়ার্কের মধ্যে প্যাকেট রাউট করার ডিভাইস, পথ নয়।
- **Block:** ডাটার একক বা অংশ।

---

### ৭. In SQL, the ----------- command is used to recompile a view.

- ক. COMPILE VIEW
- খ. DEFINE VIEW
- **গ. AFTER VIEW** ✅
- ঘ. CREATE VIEW

**ব্যাখ্যা:** Oracle SQL-এ view পুনরায় compile করার সিনট্যাক্স:

```sql
ALTER VIEW view_name COMPILE;
```

অপশনের **"AFTER VIEW"** আসলে **"ALTER VIEW"**-এর বানান ভুল (typo)। সঠিক কমান্ড ALTER VIEW।

⚠️ **নোট:** প্রশ্নের অপশনে typo আছে। "AFTER VIEW" নামে কোনো SQL কমান্ড নেই; এখানে ALTER VIEW-ই উদ্দেশ্য ধরা হয়েছে। কারণ বাকি তিনটি অপশন স্পষ্টভাবে ভুল।

**ভুল অপশন:**

- **COMPILE VIEW / DEFINE VIEW:** এ নামে কোনো স্ট্যান্ডার্ড কমান্ড নেই।
- **CREATE VIEW:** নতুন view তৈরি করে, recompile করে না।

---

### ৮. Which of the following requires the most time in SDLC?

- ক. Requirement Analysis
- **খ. Testing** ✅
- গ. Deployment
- ঘ. Design

**ব্যাখ্যা:** উন্নয়ন পর্যায়ের ফেজগুলোর মধ্যে **Testing** সাধারণত সবচেয়ে বেশি সময় ও প্রচেষ্টা নেয়, কারণ এতে unit, integration, system ও acceptance test, বাগ খোঁজা ও ঠিক করা এবং পুনরায় পরীক্ষা (regression) অন্তর্ভুক্ত।

⚠️ **নোট:** এটি মডেল ও প্রকল্পভেদে ভিন্ন হতে পারে। পুরো জীবনচক্রে সাধারণত **Maintenance** সবচেয়ে বেশি সময় নেয়, কিন্তু সেটি অপশনে নেই। অপশনগুলোর মধ্যে Testing-ই প্রচলিত উত্তর। উত্তরটি পাঠ্যবই-নির্ভর, কঠোর সর্বজনীন সত্য নয়।

**ভুল অপশন:**

- **Requirement Analysis:** গুরুত্বপূর্ণ, তবে সময় তুলনামূলক কম।
- **Deployment:** সাধারণত সংক্ষিপ্ত ফেজ।
- **Design:** যথেষ্ট সময় নেয়, তবে Testing-এর চেয়ে কম।

---

### ৯. Which of the declaration is correct?

- **ক. int length;** ✅
- খ. char int;
- গ. int long;
- ঘ. float double;

**ব্যাখ্যা:** `length` একটি বৈধ identifier (keyword নয়), তাই `int length;` সঠিক।

**ভুল অপশন:**

- **char int;** — `int` একটি keyword, ভ্যারিয়েবলের নাম হতে পারে না।
- **int long;** — `long` একটি keyword।
- **float double;** — `double` একটি keyword।

---

### ১০. POP3 is a protocol for

- ক. Email Sending
- খ. Email Composing
- **গ. Email Receiving** ✅
- ঘ. Email Storing

**ব্যাখ্যা:** **POP3 (Post Office Protocol v3)** মেইল সার্ভার থেকে ইমেইল **ডাউনলোড/গ্রহণ** করতে ব্যবহৃত হয় (পোর্ট 110, SSL-এ 995)।

**ভুল অপশন:**

- **Email Sending:** এটি SMTP-এর কাজ।
- **Email Composing:** এটি email client/MUA-এর কাজ, প্রোটোকলের নয়।
- **Email Storing:** সার্ভারে সংরক্ষণ হয়, তবে POP3-এর মূল কাজ গ্রহণ/ডাউনলোড।

---

### ১১. Which server can you use to dynamically assign IP addresses to the PCs in a LAN?

- **ক. DHCP server** ✅
- খ. Web server
- গ. DNS server
- ঘ. FTP server

**ব্যাখ্যা:** **DHCP (Dynamic Host Configuration Protocol)** সার্ভার স্বয়ংক্রিয়ভাবে IP address, subnet mask, gateway ও DNS তথ্য বরাদ্দ করে।

**ভুল অপশন:**

- **Web server:** ওয়েবপেজ সরবরাহ করে।
- **DNS server:** ডোমেইন নামকে IP-তে রূপান্তর করে।
- **FTP server:** ফাইল ট্রান্সফার সেবা দেয়।

---

### ১২. The operator that cannot be overloaded is

- ক. ++
- খ. ()
- গ. ~
- **ঘ. ::** ✅

**ব্যাখ্যা:** C++-এ যেসব অপারেটর overload করা যায় না: `::` (scope resolution), `.` (member access), `.*` (pointer-to-member), `?:` (ternary), `sizeof`, `typeid`।

**ভুল অপশন:**

- **++:** overload করা যায় (prefix/postfix উভয়)।
- **():** function call operator overload করা যায়।
- **~:** bitwise NOT overload করা যায়।

---

### ১৩. Which of the following is the destructor for the class Vehicle?

- **ক. ~Vehicle()** ✅
- খ. -Vehicle()
- গ. ~Vehicle(int value)
- ঘ. \*Vehicle(int value)

**ব্যাখ্যা:** C++-এ destructor-এর নাম হলো ক্লাসের নামের আগে `~` (tilde) চিহ্ন। এটি **কোনো প্যারামিটার নেয় না** এবং কোনো রিটার্ন টাইপ থাকে না। তাই `~Vehicle()` সঠিক।

**ভুল অপশন:**

- **-Vehicle():** `-` (হাইফেন) বৈধ destructor চিহ্ন নয়।
- **~Vehicle(int value):** destructor-এ প্যারামিটার থাকতে পারে না।
- **\*Vehicle(int value):** `*` চিহ্ন destructor-এর জন্য বৈধ নয়।

⚠️ **নোট:** PDF-এ প্রথম ও দ্বিতীয় অপশন দেখতে প্রায় একই (`~` বনাম `-`)। আমি ধরেছি প্রথমটি `~Vehicle()` এবং দ্বিতীয়টি `-Vehicle()` (হাইফেন)। মূল পরীক্ষায় যদি দুটোই `~Vehicle()` হয়, তবে প্রশ্নটি ত্রুটিপূর্ণ; সেক্ষেত্রে স্ক্রিনে ভালো করে দেখে নিন।

---

### ১৪. An n x n array v is defined as follows: v[i, j] = i-j for all i, j, 1 <= i, j <= n. The sum of the elements of the array v is

- **ক. 0** ✅
- খ. n-1
- গ. n^2 - 3n + 2
- ঘ. n^2 (n+1)/2

**ব্যাখ্যা:** প্রতিটি উপাদান `v[i,j] = i - j` এবং `v[j,i] = j - i`; এ দুটি পরস্পর বিপরীত চিহ্নের (antisymmetric)। তাই জোড়ায় জোড়ায় বাতিল হয়ে মোট যোগফল শূন্য হয়। কর্ণের উপাদান `v[i,i] = 0`।

**সমাধান:**

সূত্র: Σ(k = 1 থেকে n) k = n(n+1)/2

ধাপ ১: S = Σᵢ Σⱼ (i − j), যেখানে i ও j উভয়ই ১ থেকে n

ধাপ ২: S = Σᵢ Σⱼ i − Σᵢ Σⱼ j

ধাপ ৩: প্রথম অংশে প্রতিটি i, n বার করে আসে: Σᵢ Σⱼ i = n × [n(n+1)/2]

ধাপ ৪: দ্বিতীয় অংশে প্রতিটি j, n বার করে আসে: Σᵢ Σⱼ j = n × [n(n+1)/2]

ধাপ ৫: S = n × n(n+1)/2 − n × n(n+1)/2

ধাপ ৬: S = 0

**যাচাই:**

n = 2 হলে ম্যাট্রিক্স:

```
 0  -1
 1   0
```

যোগফল = 0 + (−1) + 1 + 0 = 0 ✔

n = 3 হলে:

- সারি ১: 0, −1, −2 → যোগফল −3
- সারি ২: 1, 0, −1 → যোগফল 0
- সারি ৩: 2, 1, 0 → যোগফল 3
- মোট = −3 + 0 + 3 = 0 ✔

**ভুল অপশন:**

- n = 3 হলে `n−1 = 2`, `n²−3n+2 = 2`, `n²(n+1)/2 = 18`; কোনোটিই 0 নয়।

---

### ১৫. The maximum number of binary trees that can be formed with three unlabeled nodes is:

- ক. 1
- খ. 3
- **গ. 5** ✅
- ঘ. 4

**ব্যাখ্যা:** n টি unlabeled node দিয়ে গঠিত ভিন্ন binary tree-র সংখ্যা **Catalan number** Cₙ। এখানে n = 3, তাই C₃।

**সমাধান:**

সূত্র: Cₙ = (1/(n+1)) × C(2n, n)

ধাপ ১: n = 3 বসাই: C₃ = (1/4) × C(6, 3)

ধাপ ২: C(6, 3) = 6! / (3! × 3!) = 720 / 36 = 20

ধাপ ৩: C₃ = 20 / 4 = 5

**যাচাই (রিকার্সিভ পদ্ধতি):**

সূত্র: Cₙ = Σ(k=0 থেকে n−1) Cₖ × C(n−1−k), যেখানে C₀ = 1, C₁ = 1, C₂ = 2

- রুটের বাম পাশে 0 node, ডানে 2 node: C₀ × C₂ = 1 × 2 = 2
- বামে 1, ডানে 1: C₁ × C₁ = 1 × 1 = 1
- বামে 2, ডানে 0: C₂ × C₀ = 2 × 1 = 2
- মোট = 2 + 1 + 2 = 5 ✔

**ভুল অপশন:**

- 1, 3, 4 — কোনোটিই Catalan সংখ্যা C₃ নয়। (প্রথম কয়েকটি Catalan সংখ্যা: 1, 1, 2, 5, 14, …)

---

### ১৬. What is the time complexity of Huffman Coding?

- ক. O(N)
- **খ. O(NlogN)** ✅
- গ. O(N(logN)^2)
- ঘ. O(N^2)

**ব্যাখ্যা:** Huffman coding-এ min-heap (priority queue) ব্যবহার করা হয়। N টি অক্ষরের জন্য প্রায় N−1 বার দুটি ক্ষুদ্রতম node বের করে একটি নতুন node ঢোকানো হয়, প্রতিটি heap অপারেশনের খরচ O(log N)। তাই মোট জটিলতা **O(N log N)**।

**ভুল অপশন:**

- **O(N):** শুধু ফ্রিকোয়েন্সি আগে থেকে sorted থাকলে দুটি queue পদ্ধতিতে সম্ভব; সাধারণ ক্ষেত্রে নয়।
- **O(N(logN)^2), O(N^2):** স্ট্যান্ডার্ড heap-ভিত্তিক বাস্তবায়নে এত বেশি হয় না।

---

### ১৭. Which of the following TCP/IP addresses constitute the loopback address?

- ক. 1.1.1.1
- খ. 255.255.255.255
- গ. 127.0.0.0
- **ঘ. 127.0.0.1** ✅

**ব্যাখ্যা:** **127.0.0.1** হলো স্ট্যান্ডার্ড IPv4 loopback address (hostname: `localhost`)। নিজের মেশিনে ফিরে আসা ট্রাফিক পরীক্ষায় ব্যবহৃত হয়।

⚠️ **নোট:** প্রযুক্তিগতভাবে পুরো `127.0.0.0/8` ব্লকই loopback-এর জন্য সংরক্ষিত। কিন্তু `127.0.0.0` ওই ব্লকের network address, যা host address হিসেবে ব্যবহৃত হয় না; প্রচলিত loopback address হলো 127.0.0.1।

**ভুল অপশন:**

- **1.1.1.1:** Cloudflare-এর পাবলিক DNS।
- **255.255.255.255:** limited broadcast address।
- **127.0.0.0:** loopback ব্লকের network address।

---

### ১৮. Which of the following operator functions cannot be global, i.e., must be a member function.

- **ক. Conversion Operator** ✅
- খ. new
- গ. delete
- ঘ. All of these

**ব্যাখ্যা:** C++ স্ট্যান্ডার্ড অনুযায়ী conversion function (যেমন `operator int()`) **অবশ্যই non-static member function** হতে হবে। এছাড়াও `=`, `()`, `[]`, `->` অপারেটরও member হতে হয়।

**ভুল অপশন:**

- **new ও delete:** এগুলো class-এর member হিসেবে overload করা যায়, আবার **global** (`::operator new`, `::operator delete`) হিসেবেও define করা যায়। তাই এগুলো "অবশ্যই member" নয়।

⚠️ **নোট:** এই প্রশ্নের উত্তর নিয়ে মতভেদ থাকতে পারে। প্রযুক্তিগতভাবে (C++ স্ট্যান্ডার্ড) সঠিক উত্তর **Conversion Operator**। তবে কিছু বইয়ের উত্তরমালায় "All of these" দেওয়া থাকতে পারে। পরীক্ষার মূল উত্তরমালা না দেখে নিশ্চিত হওয়া যায় না; আমি স্ট্যান্ডার্ড-সম্মত উত্তরটি দিয়েছি।

---

### ১৯. Which of the following is not an operator in Java?

- ক. instanceof
- **খ. sizeof** ✅
- গ. new
- ঘ. >>>=

**ব্যাখ্যা:** Java-তে `sizeof` অপারেটর **নেই** (এটি C/C++-এর অপারেটর)। Java-তে primitive ডাটার সাইজ নির্ধারিত, তাই এর প্রয়োজন হয় না।

**ভুল অপশন:**

- **instanceof:** টাইপ পরীক্ষার অপারেটর।
- **new:** অবজেক্ট তৈরির অপারেটর।
- **>>>=:** unsigned right shift assignment অপারেটর।

---

### ২০. Find the output of the following Java code line: System.out.println(math.floor(-7.4))

- ক. -7
- খ. -7.4
- **গ. -8** ✅
- ঘ. -7.2

**ব্যাখ্যা:** `Math.floor(x)` ≤ x এমন বৃহত্তম পূর্ণসংখ্যা (double হিসেবে) ফেরত দেয়। −7.4-এর নিচের নিকটতম পূর্ণসংখ্যা −8। (সংখ্যারেখায় −8 < −7.4 < −7।)

⚠️ **নোট:**

- `Math.floor()` রিটার্ন করে **double**, তাই আসল আউটপুট **`-8.0`**। অপশনে `-8.0` নেই, নিকটতম গ্রহণযোগ্য উত্তর `-8`।
- প্রশ্নে `math.floor` লেখা আছে; Java-তে ক্লাসের নাম বড় হাতের `Math`, নইলে compile error হবে। এটি টাইপো ধরা হয়েছে।

**ভুল অপশন:**

- **-7:** এটি `Math.ceil(-7.4)`-এর ফল।
- **-7.4, -7.2:** floor সবসময় পূর্ণসংখ্যা মান দেয়।

---

### ২১. Which function overloads the >> operator?

- ক. gt()
- খ. more()
- গ. get()
- **ঘ. None of these** ✅

**ব্যাখ্যা:** C++-এ `>>` অপারেটর overload করতে `operator>>` নামের ফাংশন লিখতে হয়, যেমন:

```cpp
istream& operator>>(istream& in, MyClass& obj);
```

**ভুল অপশন:**

- **gt(), more():** এ নামের কোনো স্ট্যান্ডার্ড অপারেটর ফাংশন নেই।
- **get():** `istream::get()` ইনপুট পড়ার একটি সাধারণ মেম্বার ফাংশন, `>>` overload করে না।

---

### ২২. What is the output of the following code? print 9//2

- **ক. 4** ✅
- খ. 4.0
- গ. 4.5
- ঘ. Error

**ব্যাখ্যা:** Python-এ `//` হলো **floor division**; ভাগফলকে নিচের নিকটতম পূর্ণসংখ্যায় নামিয়ে আনে। 9 ÷ 2 = 4.5, floor করলে 4। দুটি int-এর ক্ষেত্রে ফল int হয় (`9.0//2` হলে 4.0 হতো)।

⚠️ **নোট:** `print 9//2` (বন্ধনী ছাড়া) **Python 2**-এর সিনট্যাক্স, যেখানে আউটপুট `4`। **Python 3**-এ এই লাইন `SyntaxError` দেয়, কারণ print একটি ফাংশন। প্রশ্নের উদ্দেশ্য floor division বোঝা, তাই উত্তর 4। যদি প্রশ্নটি কঠোরভাবে Python 3 ধরে, তবে "Error" যুক্তি দেওয়া যায়, কিন্তু প্রচলিত উত্তর 4।

**ভুল অপশন:**

- **4.0:** `//` দুটি int-এ int দেয়।
- **4.5:** এটি সাধারণ ভাগ `/`-এর ফল।

---

### ২৩. Which of these is not a core data type?

- ক. Lists
- খ. Dictionary
- **গ. Class** ✅
- ঘ. Tuples

**ব্যাখ্যা:** Python-এর core (built-in) ডাটা টাইপ: Numbers, Strings, Lists, Dictionaries, Tuples, Sets, Files। **Class** ব্যবহারকারী-সংজ্ঞায়িত টাইপ তৈরির কাঠামো, core data type নয়।

**ভুল অপশন:**

- **Lists, Dictionary, Tuples:** তিনটিই Python-এর core ডাটা টাইপ।

---

### ২৪. Which of the following function convert a string to a float in python?

- ক. int(x [,base])
- **খ. float(x)** ✅
- গ. long(x [,base])
- ঘ. str(x)

**ব্যাখ্যা:** `float(x)` স্ট্রিং বা সংখ্যাকে ফ্লোটিং-পয়েন্ট সংখ্যায় রূপান্তর করে, যেমন `float("3.14")` → `3.14`।

**ভুল অপশন:**

- **int(x [,base]):** পূর্ণসংখ্যায় রূপান্তর করে।
- **long(x [,base]):** Python 2-এর long integer রূপান্তর (Python 3-এ নেই)।
- **str(x):** স্ট্রিংয়ে রূপান্তর করে।

---

### ২৫. Which of the following process scheduling algorithm may lead to starvation?

- ক. FIFO
- খ. Round Robin
- **গ. Shortest Job Next** ✅
- ঘ. None of these

**ব্যাখ্যা:** **Shortest Job Next (SJF)**-এ ছোট জবগুলো সবসময় অগ্রাধিকার পায়। ছোট জব ক্রমাগত আসতে থাকলে বড় জব অনির্দিষ্টকাল অপেক্ষায় থেকে যেতে পারে, এটিই **starvation**। (Priority scheduling-এও একই সমস্যা হয়।)

**ভুল অপশন:**

- **FIFO:** আগমনের ক্রমে চলে, তাই প্রতিটি প্রসেস শেষ পর্যন্ত সুযোগ পায়।
- **Round Robin:** time quantum অনুযায়ী সবাই পালাক্রমে CPU পায়।

---

### ২৬. The maximum number of processes that can be in Ready state for a computer system with n CPUs is

- ক. n
- খ. n^2
- গ. 2n
- **ঘ. Independent of n** ✅

**ব্যাখ্যা:** n টি CPU-তে একই সময়ে সর্বোচ্চ n টি প্রসেস **Running** অবস্থায় থাকতে পারে। কিন্তু **Ready queue**-তে অপেক্ষমাণ প্রসেসের সংখ্যা CPU সংখ্যার উপর নির্ভর করে না; তা নির্ভর করে সিস্টেমে মোট কতগুলো প্রসেস তৈরি হয়েছে এবং মেমরির ধারণক্ষমতার উপর।

**ভুল অপশন:**

- **n, n², 2n:** Ready প্রসেসের সংখ্যার উপর n-ভিত্তিক কোনো সীমা নেই। সীমা Running প্রসেসের ক্ষেত্রে প্রযোজ্য।

---

## 📋 দ্রুত উত্তরপত্র

| প্রশ্ন | উত্তর              | প্রশ্ন | উত্তর                     |
| ------ | ------------------ | ------ | ------------------------- |
| ১      | ঘ. sqlmap          | ১৪     | ক. 0                      |
| ২      | ঘ. Trees           | ১৫     | গ. 5                      |
| ৩      | গ. SLIP ⚠️         | ১৬     | খ. O(NlogN)               |
| ৪      | গ. SNMP            | ১৭     | ঘ. 127.0.0.1              |
| ৫      | ক. 1 ⚠️            | ১৮     | ক. Conversion Operator ⚠️ |
| ৬      | খ. Channel ⚠️      | ১৯     | খ. sizeof                 |
| ৭      | গ. AFTER VIEW ⚠️   | ২০     | গ. -8 ⚠️                  |
| ৮      | খ. Testing ⚠️      | ২১     | ঘ. None of these          |
| ৯      | ক. int length;     | ২২     | ক. 4 ⚠️                   |
| ১০     | গ. Email Receiving | ২৩     | গ. Class                  |
| ১১     | ক. DHCP server     | ২৪     | খ. float(x)               |
| ১২     | ঘ. ::              | ২৫     | গ. Shortest Job Next      |
| ১৩     | ক. ~Vehicle() ⚠️   | ২৬     | ঘ. Independent of n       |
