# BB AD (ICT) EXAM ONE - ALL

> Subject: All
> মোট প্রশ্ন: ৪৬ টি
> Practice Mode

## PDF-এর উত্তর যাচাই

| প্রশ্ন | সমস্যা                                  | এই ফাইলের উত্তর            |
| ------ | --------------------------------------- | -------------------------- |
| ২      | একাধিক অপশন valid token                 | গ. int (প্রশ্নটি দুর্বল)   |
| ৫      | তিনটি অপশনই synchronous protocol নয়    | গ. SLIP (সবচেয়ে সম্ভাব্য) |
| ৮      | Shared vs switched Ethernet             | ক. 1 (প্রচলিত উত্তর)       |
| ১০     | "AFTER VIEW" সম্ভবত ALTER VIEW-এর টাইপো | গ. AFTER VIEW              |
| ১১     | বইভেদে উত্তর ভিন্ন                      | খ. Testing                 |
| ১৬     | অপশনে "::" অসম্পূর্ণ ছাপা               | ঘ. ::                      |
| ১৭     | দুটি অপশন প্রায় একই দেখায়             | ক. ~Vehicle()              |
| ২০     | ভাষা উল্লেখ নেই                         | খ. "Hello"                 |
| ২৩     | 127.0.0.0/8 পুরো ব্লকই loopback         | ঘ. 127.0.0.1               |
| ২৮     | আসল আউটপুট -8.0                         | গ. -8                      |
| ৩৩     | ভাষাভেদে টাইপ আলাদা                     | খ. float (Python)          |
| ৪৪     | সবগুলো অপশনই আংশিক সত্য                 | ঘ. All of the above        |

---

### ১. Which tool could be used for detecting vulnerability through SQL Injection?

- ক. nmap
- খ. metasploit
- গ. bit defender
- **ঘ. sqlmap** ✅

**ব্যাখ্যা:** sqlmap একটি open-source penetration testing টুল। এটি স্বয়ংক্রিয়ভাবে SQL Injection ত্রুটি খুঁজে বের করে এবং কাজে লাগাতে পারে। এটি MySQL, PostgreSQL, Oracle, MSSQL সহ অনেক ডাটাবেস সাপোর্ট করে।

**ভুল অপশন:**

- nmap: নেটওয়ার্ক স্ক্যানার, পোর্ট ও সার্ভিস খোঁজে।
- metasploit: সাধারণ exploitation framework, বিশেষভাবে SQL Injection ডিটেকশনের টুল নয়।
- bit defender: একটি অ্যান্টিভাইরাস সফটওয়্যার।

---

### ২. Which of the following is a valid token in C?

- ক. printf
- খ. main()
- **গ. int** ✅
- ঘ. +=

**ব্যাখ্যা:** C-তে token হলো প্রোগ্রামের সবচেয়ে ছোট অর্থবহ একক। ছয় ধরনের token আছে: keyword, identifier, constant, string literal, operator ও punctuator। `int` একটি keyword, তাই এটি একটি valid token।

⚠️ **নোট:** প্রশ্নটি ত্রুটিপূর্ণ। `printf` (identifier) এবং `+=` (operator) ও আলাদা আলাদা valid token। শুধু `main()` একটি token নয়, কারণ এতে `main`, `(`, `)` তিনটি token আছে। মূল প্রশ্নটি সম্ভবত "which is **not** a valid token" ছিল। এখানে সবচেয়ে প্রচলিত উদাহরণ হিসেবে `int` ধরা হয়েছে।

**ভুল অপশন:** `main()` একটি token নয়, একাধিক token-এর সমষ্টি। বাকি দুটিও token, তাই এই প্রশ্নে একক সঠিক উত্তর নিশ্চিত করা যায় না।

---

### ৩. Which of the following data structure is non-linear type?

- ক. Strings
- খ. Lists
- গ. Stacks
- **ঘ. Trees** ✅

**ব্যাখ্যা:** Non-linear data structure-এ উপাদানগুলো ক্রমানুসারে সাজানো থাকে না, বরং hierarchical (parent-child) সম্পর্কে থাকে। Tree ও Graph এর উদাহরণ।

**ভুল অপশন:** String, List, Stack তিনটিই linear। এদের উপাদান একটির পর একটি ক্রমে সাজানো।

---

### ৪. What is the size of 'int' on a typical 32-bit compiler?

- ক. 2 bytes
- **খ. 4 bytes** ✅
- গ. 8 bytes
- ঘ. Compiler dependent

**ব্যাখ্যা:** ৩২-বিট সিস্টেমে সাধারণত `int` = ৪ বাইট (৩২ বিট)। প্রশ্নে "typical 32-bit compiler" বলা আছে, তাই নির্দিষ্ট মান ৪ বাইট।

⚠️ **নোট:** C স্ট্যান্ডার্ড অনুযায়ী `int`-এর আকার implementation-defined (ন্যূনতম ১৬ বিট)। তবে প্রশ্নে ৩২-বিট কম্পাইলার উল্লেখ থাকায় ৪ বাইটই প্রত্যাশিত উত্তর।

**ভুল অপশন:** 2 bytes পুরোনো ১৬-বিট কম্পাইলারে (যেমন Turbo C) ছিল। 8 bytes সাধারণত `long long` বা `double`-এর আকার।

---

### ৫. Which of the following is not a standard synchronous communication protocol?

- ক. PAS
- খ. SDLC
- **গ. SLIP** ✅
- ঘ. SMTP

**ব্যাখ্যা:** SDLC (Synchronous Data Link Control) IBM-এর synchronous bit-oriented protocol। SLIP (Serial Line Internet Protocol) সিরিয়াল লাইনে চলা একটি সরল asynchronous-ধাঁচের প্রোটোকল, তাই এটি synchronous protocol নয়।

⚠️ **নোট:** অপশনগুলো দুর্বল। SMTP একটি application-layer ইমেইল প্রোটোকল, তাও synchronous data-link protocol নয়। "PAS" নামে কোনো প্রতিষ্ঠিত প্রোটোকল চেনা যায় না। এই ধরনের প্রশ্নে SLIP-ই সাধারণত প্রত্যাশিত উত্তর, তবে প্রশ্নটি নিখুঁত নয়।

**ভুল অপশন:** SDLC সত্যিই synchronous protocol, তাই এটি উত্তর নয়।

---

### ৬. Which of the standard protocol for network management features?

- ক. FTP
- খ. SNA
- **গ. SNMP** ✅
- ঘ. SMTP

**ব্যাখ্যা:** SNMP (Simple Network Management Protocol) নেটওয়ার্ক ডিভাইস (রাউটার, সুইচ, সার্ভার) মনিটর ও ম্যানেজ করতে ব্যবহৃত হয়। এটি UDP পোর্ট ১৬১/১৬২ ব্যবহার করে।

**ভুল অপশন:**

- FTP: ফাইল ট্রান্সফার প্রোটোকল।
- SNA: IBM-এর Systems Network Architecture, একটি নেটওয়ার্ক আর্কিটেকচার।
- SMTP: ইমেইল পাঠানোর প্রোটোকল।

---

### ৭. What does the 'sizeof' operator return?

- ক. Size of variable in bits
- **খ. Size of variable in bytes** ✅
- গ. Size of variable in words
- ঘ. Address of variable

**ব্যাখ্যা:** `sizeof` একটি compile-time unary operator। এটি কোনো টাইপ বা ভেরিয়েবলের আকার **বাইটে** (`size_t` টাইপে) ফেরত দেয়। উদাহরণ: `sizeof(int)` সাধারণত ৪।

**ভুল অপশন:** bits বা words নয়, বাইট। Address পেতে `&` operator ব্যবহার হয়।

---

### ৮. How many pairs of stations can simultaneously communicate on Ethernet LAN?

- **ক. 1** ✅
- খ. 2
- গ. 3
- ঘ. Multiple

**ব্যাখ্যা:** ক্লাসিক Ethernet LAN-এ একটি shared মিডিয়াম (bus/hub) থাকে এবং CSMA/CD পদ্ধতি চলে। একই সময়ে একটি মাত্র জোড়া স্টেশন কমিউনিকেট করতে পারে। একসাথে দুজন পাঠালে collision হয়।

⚠️ **নোট:** আধুনিক switched Ethernet-এ একাধিক জোড়া একসাথে কমিউনিকেট করতে পারে (full-duplex, প্রতি পোর্টে আলাদা collision domain)। কিন্তু এই প্রশ্নের প্রচলিত পাঠ্যবইয়ের উত্তর shared Ethernet ধরে **1**।

---

### ৯. A path for carrying signals between a source and a destination is known as

- ক. Router
- **খ. Channel** ✅
- গ. Link
- ঘ. Block

**ব্যাখ্যা:** ডেটা কমিউনিকেশনে সোর্স থেকে ডেস্টিনেশনে সিগন্যাল বহনকারী পথকে **channel** (বা transmission medium) বলে।

**ভুল অপশন:** Router একটি ডিভাইস। Link দুই নোডের মধ্যকার সংযোগ বোঝায়, তবে "signal carrying path" বলতে পাঠ্যবইয়ে channel-ই বলা হয়। Block ডেটার একক।

---

### ১০. In SQL, the ----------- command is used to recompile a view.

- ক. COMPILE VIEW
- খ. DEFINE VIEW
- **গ. AFTER VIEW** ✅
- ঘ. CREATE VIEW

**ব্যাখ্যা:** View recompile করার সঠিক কমান্ড হলো `ALTER VIEW view_name COMPILE;` (Oracle)। অপশনে লেখা "AFTER VIEW" মূলত **ALTER VIEW**-এর বানান ভুল।

⚠️ **নোট:** অপশনটির বানান ভুল, তাই এটি প্রশ্নের ত্রুটি। `COMPILE VIEW` ও `DEFINE VIEW` নামে কোনো SQL কমান্ড নেই। `CREATE VIEW` নতুন view তৈরি করে (`CREATE OR REPLACE VIEW` দিয়ে পুনর্সংজ্ঞা দেওয়া যায়), তবে recompile-এর জন্য ALTER VIEW-ই প্রত্যাশিত।

---

### ১১. Which of the following requires the most time in SDLC?

- ক. Requirement Analysis
- **খ. Testing** ✅
- গ. Deployment
- ঘ. Design

**ব্যাখ্যা:** SDLC (Software Development Life Cycle)-এ সাধারণত Testing ও debugging-এ সবচেয়ে বেশি সময় যায়, কারণ বারবার test-fix-retest চক্র চলে। Deployment তুলনামূলক কম সময় নেয়।

⚠️ **নোট:** বইভেদে মতভেদ আছে। কিছু উৎসে Maintenance সবচেয়ে বেশি সময়সাপেক্ষ ধরা হয় (অপশনে নেই), আবার কিছু প্রশ্নে Requirement Analysis বলা হয়। প্রদত্ত অপশনগুলোর মধ্যে **Testing** সবচেয়ে প্রচলিত উত্তর।

---

### ১২. What is the output of: int a=5; printf("%d", a++);

- **ক. 5** ✅
- খ. 6
- গ. 0
- ঘ. Garbage value

**ব্যাখ্যা:** `a++` হলো post-increment। প্রথমে `a`-এর বর্তমান মান (৫) ব্যবহৃত হয়, তারপর `a` বেড়ে ৬ হয়। তাই `printf` ৫ ছাপে।

**ভুল অপশন:** ৬ আসত `++a` (pre-increment) হলে। `a` initialized, তাই garbage value নয়।

---

### ১৩. Which of the declaration is correct?

- **ক. int length;** ✅
- খ. char int;
- গ. int long;
- ঘ. float double;

**ব্যাখ্যা:** `int length;`-এ `int` টাইপ এবং `length` একটি valid identifier।

**ভুল অপশন:**

- `char int;`: `int` keyword, তাই ভেরিয়েবলের নাম হতে পারে না।
- `int long;`: `long` keyword; এখানে কোনো ভেরিয়েবল নাম নেই (এটি `long int` টাইপ বোঝায়)।
- `float double;`: `double` keyword, নাম হিসেবে অবৈধ।

---

### ১৪. POP3 is a protocol for

- ক. Email Sending
- খ. Email Composing
- **গ. Email Receiving** ✅
- ঘ. Email Storing

**ব্যাখ্যা:** POP3 (Post Office Protocol version 3) মেইল সার্ভার থেকে ক্লায়েন্টে ইমেইল **ডাউনলোড/গ্রহণ** করতে ব্যবহৃত হয় (পোর্ট ১১০)।

**ভুল অপশন:** ইমেইল পাঠানোর প্রোটোকল SMTP। Composing একটি ক্লায়েন্ট অ্যাপের কাজ, প্রোটোকলের নয়।

---

### ১৫. Which server can you use to dynamically assign IP addresses to the PCs in a LAN?

- **ক. DHCP server** ✅
- খ. Web server
- গ. DNS server
- ঘ. FTP server

**ব্যাখ্যা:** DHCP (Dynamic Host Configuration Protocol) সার্ভার স্বয়ংক্রিয়ভাবে IP address, subnet mask, gateway ও DNS তথ্য বিতরণ করে।

**ভুল অপশন:** Web server ওয়েবপেজ দেয়। DNS server ডোমেইন নামকে IP-তে রূপান্তর করে। FTP server ফাইল ট্রান্সফার করে।

---

### ১৬. The operator that cannot be overloaded is

- ক. ++
- খ. ()
- গ. ~
- **ঘ. ::** ✅

**ব্যাখ্যা:** C++-এ চারটি operator overload করা যায় না: `::` (scope resolution), `.` (member access), `.*` (pointer-to-member) ও `?:` (ternary)। `sizeof` ও `typeid`-ও overload করা যায় না।

⚠️ **নোট:** PDF-এ শেষ অপশনটি ":" হিসেবে ছাপা দেখা যায়, সম্ভবত এটি `::` ছিল। একক `:` কোনো operator নয়।

**ভুল অপশন:** `++`, `()`, `~` তিনটিই overload করা যায়।

---

### ১৭. Which of the following is the destructor for the class Vehicle?

- **ক. ~Vehicle()** ✅
- খ. -Vehicle()
- গ. ~Vehicle(int value)
- ঘ. \*Vehicle(int value)

**ব্যাখ্যা:** C++-এ destructor-এর নাম ক্লাসের নামের আগে tilde (`~`) দিয়ে লেখা হয়। এর কোনো প্যারামিটার বা return type থাকে না।

⚠️ **নোট:** PDF-এ প্রথম দুটি অপশন প্রায় একই দেখায়। একটিতে `~` (tilde) এবং অন্যটিতে `-` (hyphen) আছে বলে ধরা হয়েছে। tilde-যুক্ত অপশনটিই সঠিক।

**ভুল অপশন:** `-Vehicle()` অবৈধ নাম। `~Vehicle(int value)`-এ প্যারামিটার আছে, destructor-এ থাকতে পারে না। `*Vehicle(int value)` অবৈধ।

---

### ১৮. What is the result of 5 & 3 in C?

- ক. 8
- **খ. 1** ✅
- গ. 7
- ঘ. 6

**ব্যাখ্যা:** `&` হলো bitwise AND। দুই বিটই ১ হলে ফলাফল ১, নইলে ০।

**সমাধান:**
5 = 101 (বাইনারি)
3 = 011 (বাইনারি)
বিটওয়াইজ AND:

- বামের বিট: 1 & 0 = 0
- মাঝের বিট: 0 & 1 = 0
- ডানের বিট: 1 & 1 = 1

ফলাফল = 001 = 1

**যাচাই:** 5 = 4+1 এবং 3 = 2+1। দুটিতে শুধু ১ (2⁰) বিট সাধারণ, তাই ফল ১। ✔

**ভুল অপশন:** 8 হতো না। 7 হলো 5 | 3 (OR)-এর ফল। 6 হলো 5 ^ 3 (XOR)-এর ফল।

---

### ১৯. An n x n array v is defined as follows: v[i, j] = i−j for all i, j, 1 <= i, j <= n. The sum of the elements of the array v is

- **ক. 0** ✅
- খ. n−1
- গ. n² − 3n + 2
- ঘ. n²(n+1)/2

**ব্যাখ্যা:** v[i][j] = i − j হলে i ও j সমান্তরালভাবে বিপরীত চিহ্নে একে অপরকে কাটে।

**সমাধান:**
মোট যোগফল S = Σᵢ Σⱼ (i − j)
S = Σᵢ Σⱼ i − Σᵢ Σⱼ j
প্রথম অংশ: প্রতিটি i, n বার যোগ হয়, তাই = n · (1+2+…+n) = n · n(n+1)/2
দ্বিতীয় অংশ: প্রতিটি j, n বার যোগ হয়, তাই = n · n(n+1)/2
S = n · n(n+1)/2 − n · n(n+1)/2 = 0

**যাচাই:** n = 2 হলে ম্যাট্রিক্স:
[0, −1]
[1, 0]
যোগফল = 0 + (−1) + 1 + 0 = 0 ✔
n = 3 হলে: প্রতিটি (i, j) ও (j, i) জোড়ার যোগফল শূন্য, তাই ০। ✔

**ভুল অপশন:** বাকি তিনটি অপশন n-এর উপর নির্ভর করে, কিন্তু আসল যোগফল সব n-এর জন্য ০।

---

### ২০. Which is a valid string literal?

- ক. 'Hello'
- **খ. "Hello"** ✅
- গ. Hello
- ঘ. 'H'

**ব্যাখ্যা:** C-তে string literal দুটি double quote (`" "`) দিয়ে লিখতে হয়। এটি `\0` দিয়ে শেষ হওয়া char array।

⚠️ **নোট:** প্রশ্নে ভাষা উল্লেখ নেই। Python-এ `'Hello'`-ও valid string literal। তবে এই সেটের বেশিরভাগ প্রশ্ন C ভিত্তিক হওয়ায় C ধরে উত্তর দেওয়া হয়েছে।

**ভুল অপশন:** `'Hello'` C-তে multi-character constant (অবৈধ/অনির্দিষ্ট আচরণ)। `Hello` quote ছাড়া একটি identifier। `'H'` একটি character constant, string নয়।

---

### ২১. The maximum number of binary trees that can be formed with three unlabeled nodes is:

- ক. 1
- খ. 3
- **গ. 5** ✅
- ঘ. 4

**ব্যাখ্যা:** n সংখ্যক unlabeled node দিয়ে গঠিত binary tree-এর সংখ্যা n-তম Catalan number।

**সমাধান:**
সূত্র: Cₙ = (1/(n+1)) · C(2n, n)
n = 3 হলে:
C₃ = (1/4) · C(6, 3)
C(6, 3) = 6!/(3!·3!) = 720/36 = 20
C₃ = 20/4 = 5

**যাচাই:** সরাসরি গণনা। root বাদে বাকি ২টি node বাম ও ডান subtree-তে ভাগ হয়:

- বামে ০, ডানে ২: Cat(0)·Cat(2) = 1·2 = 2
- বামে ১, ডানে ১: Cat(1)·Cat(1) = 1·1 = 1
- বামে ২, ডানে ০: Cat(2)·Cat(0) = 2·1 = 2

মোট = 2 + 1 + 2 = 5 ✔

---

### ২২. What is the time complexity of Huffman Coding?

- ক. O(N)
- **খ. O(N log N)** ✅
- গ. O(N(log N)²)
- ঘ. O(N²)

**ব্যাখ্যা:** Huffman Coding-এ min-heap (priority queue) ব্যবহার করা হয়। N টি অক্ষর নিয়ে (N−1) বার দুটি ন্যূনতম node বের করে মিলিয়ে নতুন node ঢোকানো হয়। প্রতিটি heap অপারেশনের খরচ O(log N), তাই মোট O(N log N)।

**ভুল অপশন:** O(N) পাওয়া যায় শুধু frequency আগে থেকে sorted থাকলে (two-queue পদ্ধতিতে)। O(N²) অদক্ষ array পদ্ধতিতে হতো।

---

### ২৩. Which of the following TCP/IP addresses constitute the loopback address?

- ক. 1.1.1.1
- খ. 255.255.255.255
- গ. 127.0.0.0
- **ঘ. 127.0.0.1** ✅

**ব্যাখ্যা:** Loopback address ডিভাইসকে নিজের কাছেই প্যাকেট পাঠাতে দেয়। IPv4-এ এর প্রচলিত মান `127.0.0.1` (hostname: localhost)।

⚠️ **নোট:** প্রযুক্তিগতভাবে পুরো `127.0.0.0/8` ব্লকই loopback-এর জন্য সংরক্ষিত। কিন্তু `127.0.0.0` ব্লকের network address, আর স্ট্যান্ডার্ড loopback হোস্ট address হলো `127.0.0.1`।

**ভুল অপশন:** `1.1.1.1` Cloudflare-এর public DNS। `255.255.255.255` limited broadcast address।

---

### ২৪. Which of the following operator functions cannot be global, i.e., must be a member function.

- **ক. Conversion Operator** ✅
- খ. new
- গ. delete
- ঘ. All of these

**ব্যাখ্যা:** C++-এ conversion operator (যেমন `operator int()`) অবশ্যই ক্লাসের member function হতে হবে। একই নিয়ম `=`, `()`, `[]`, `->` operator-এর জন্যও প্রযোজ্য।

**ভুল অপশন:** `operator new` ও `operator delete` global হিসেবেও ওভারলোড করা যায় (global `new`/`delete` replace করা সম্ভব)। তাই "All of these" ভুল।

---

### ২৫. Which of the following is a valid identifier?

- ক. auto
- খ. register
- **গ. \_Auto** ✅
- ঘ. 2auto

**ব্যাখ্যা:** Identifier শুরু হবে অক্ষর বা `_` দিয়ে, এরপর অক্ষর, অঙ্ক বা `_` থাকতে পারবে। কীওয়ার্ড identifier হতে পারে না। C case-sensitive, তাই `_Auto` ও `auto` আলাদা।

**ভুল অপশন:** `auto` ও `register` C-এর keyword। `2auto` অঙ্ক দিয়ে শুরু, তাই অবৈধ।

---

### ২৬. Which of the following is not an operator in Java?

- ক. instanceof
- **খ. sizeof** ✅
- গ. new
- ঘ. >>>=

**ব্যাখ্যা:** Java-তে `sizeof` operator নেই (এটি C/C++ এর)। Java-তে ডেটা টাইপের আকার নির্দিষ্ট, তাই এর দরকার হয় না।

**ভুল অপশন:** `instanceof` (টাইপ চেক), `new` (অবজেক্ট তৈরি) ও `>>>=` (unsigned right shift assignment) সবই Java operator।

---

### ২৭. What does scanf("%d%d", &a, &b) return?

- ক. Sum of a and b
- **খ. Number of inputs successfully read** ✅
- গ. 0 on success
- ঘ. Address of a

**ব্যাখ্যা:** `scanf` সফলভাবে পড়া ও অ্যাসাইন করা ইনপুটের সংখ্যা ফেরত দেয়। এখানে দুটি সফলভাবে পড়লে ফল ২। ইনপুট শুরুতেই ব্যর্থ হলে `EOF` ফেরত আসে।

**ভুল অপশন:** `scanf` যোগফল বা address ফেরত দেয় না। সফলতায় ০ ফেরত দেয় না।

---

### ২৮. Find the output of the following Java code line: System.out.println(Math.floor(-7.4))

- ক. -7
- খ. -7.4
- **গ. -8** ✅
- ঘ. -7.2

**ব্যাখ্যা:** `Math.floor()` প্রদত্ত সংখ্যার চেয়ে ছোট বা সমান বৃহত্তম পূর্ণসংখ্যা (double হিসেবে) ফেরত দেয়। −7.4-এর নিচের নিকটতম পূর্ণসংখ্যা −8।

⚠️ **নোট:** `Math.floor` `double` ফেরত দেয়, তাই আসল আউটপুট **-8.0**। অপশনে `-8.0` নেই, তাই নিকটতম `-8` সঠিক ধরা হয়েছে। PDF-এ `math.floor` (ছোট হাতের m) লেখা আছে, যা Java-তে compile error হতো। এটি টাইপো ধরা হয়েছে।

**ভুল অপশন:** −7 হতো `Math.ceil(-7.4)` বা `Math.round(-7.4)` হলে। −7.4 কোনো পরিবর্তন না হওয়া, আর −7.2 কোনো নিয়মেই আসে না।

---

### ২৯. Which operator has the highest precedence?

- ক. ||
- খ. &&
- গ. ==
- **ঘ. ()** ✅

**ব্যাখ্যা:** C/C++/Java-তে `()` (function call/grouping), `[]`, `.`, `->` এর precedence সর্বোচ্চ। precedence ক্রম (উচ্চ থেকে নিম্ন): `()` → `==` → `&&` → `||`।

**ভুল অপশন:** `==` তুলনামূলক operator, `&&` ও `||` লজিক্যাল operator। তিনটিরই precedence `()`-এর নিচে।

---

### ৩০. Which function overloads the >> operator?

- ক. gt()
- খ. more()
- গ. get()
- **ঘ. None of these** ✅

**ব্যাখ্যা:** C++-এ `>>` operator ওভারলোড করার ফাংশনের নাম `operator>>()`। অপশনের কোনোটিই এই নাম নয়।

**ভুল অপশন:** `gt()`, `more()`, `get()` সাধারণ ফাংশন নাম, operator overloading-এর সাথে সম্পর্কহীন।

---

### ৩১. What is the output of the following code? print 9//2

- **ক. 4** ✅
- খ. 4.0
- গ. 4.5
- ঘ. Error

**ব্যাখ্যা:** Python-এ `//` হলো floor division operator। ভাগফলকে নিচের দিকের নিকটতম পূর্ণসংখ্যায় নামায়। দুটি int হলে ফলও int।

**সমাধান:**
9 ÷ 2 = 4.5
floor(4.5) = 4

**যাচাই:** 2 × 4 = 8, ভাগশেষ = 9 − 8 = 1। তাই 9 = 2×4 + 1 ✔

**ভুল অপশন:** `4.5` আসত `9/2` (true division) হলে। `4.0` আসত `9.0//2` হলে।

---

### ৩২. Which of these is not a core data type?

- ক. Lists
- খ. Dictionary
- **গ. Class** ✅
- ঘ. Tuples

**ব্যাখ্যা:** Python-এর core (built-in) ডেটা টাইপ: int, float, str, list, tuple, dict, set ইত্যাদি। `Class` ব্যবহারকারী-সংজ্ঞায়িত টাইপ তৈরির কাঠামো, core data type নয়।

**ভুল অপশন:** List, Dictionary, Tuple তিনটিই Python-এর core data type।

---

### ৩৩. What is the type of 5.0?

- ক. int
- **খ. float** ✅
- গ. double
- ঘ. long double

**ব্যাখ্যা:** Python-এ দশমিকযুক্ত সংখ্যার টাইপ `float`। `type(5.0)` দেয় `<class 'float'>`।

⚠️ **নোট:** C/Java-তে `5.0` হলো `double`। এই অংশের (প্রশ্ন ৩১–৩৪) প্রশ্নগুলো Python সম্পর্কিত, তাই `float` ধরা হয়েছে। Python-এ `double` নামে আলাদা টাইপ নেই।

---

### ৩৪. Which of the following function convert a string to a float in python?

- ক. int(x [,base])
- **খ. float(x)** ✅
- গ. long(x [,base])
- ঘ. str(x)

**ব্যাখ্যা:** `float(x)` স্ট্রিং বা সংখ্যাকে float-এ রূপান্তর করে। উদাহরণ: `float("3.14")` → `3.14`।

**ভুল অপশন:** `int()` পূর্ণসংখ্যায় রূপান্তর করে। `long()` Python 2-এর ফাংশন (Python 3-এ নেই), এটিও পূর্ণসংখ্যার জন্য। `str()` স্ট্রিংয়ে রূপান্তর করে।

---

### ৩৫. What is the result of printf("%d", 5 > 3 ? 1 : 0);

- ক. 0
- **খ. 1** ✅
- গ. 5
- ঘ. 3

**ব্যাখ্যা:** `condition ? a : b` ternary operator। শর্ত সত্য হলে `a`, মিথ্যা হলে `b` মান পায়। এখানে `5 > 3` সত্য (১), তাই ফল `1`।

**ভুল অপশন:** `0` আসত শর্ত মিথ্যা হলে। ৫ ও ৩ শর্তের অপারেন্ড, ফলাফল নয়।

---

### ৩৬. Which of the following process scheduling algorithm may lead to starvation?

- ক. FIFO
- খ. Round Robin
- **গ. Shortest Job Next** ✅
- ঘ. None of these

**ব্যাখ্যা:** Shortest Job Next (SJF)-এ ছোট জব বারবার এলে দীর্ঘ জব অনির্দিষ্টকাল অপেক্ষায় থাকতে পারে। একে starvation বলে। এর সমাধান aging।

**ভুল অপশন:** FIFO ক্রমানুসারে চলে, তাই সবাই একসময় সুযোগ পায়। Round Robin-এ প্রতিটি প্রসেস time quantum পায়, তাই starvation হয় না।

---

### ৩৭. Which of the following is not a valid escape sequence?

- ক. \n
- খ. \t
- গ. \b
- **ঘ. \s** ✅

**ব্যাখ্যা:** C-তে `\n` (নতুন লাইন), `\t` (ট্যাব), `\b` (backspace) valid escape sequence। `\s` C-তে স্ট্যান্ডার্ড escape sequence নয়।

---

### ৩৮. The maximum number of processes that can be in Ready state for a computer system with n CPUs is

- ক. n
- খ. n²
- গ. 2n
- **ঘ. Independent of n** ✅

**ব্যাখ্যা:** Ready queue-তে অপেক্ষমাণ প্রসেসের সংখ্যা CPU সংখ্যার উপর নির্ভর করে না, বরং মেমরির সক্ষমতা ও সিস্টেমের মোট প্রসেস সংখ্যার উপর নির্ভর করে। CPU সংখ্যা শুধু একসাথে **Running** প্রসেসের সংখ্যা সীমিত করে (সর্বোচ্চ n)।

**ভুল অপশন:** n, n², 2n সবই ভুল ধারণা। Ready queue-এর আকারে CPU সংখ্যার কোনো সূত্র নেই।

---

### ৩৯. What is the output: int x=5; int y= x---2; printf("%d", y);

- **ক. 3** ✅
- খ. 4
- গ. 5
- ঘ. Compiler error

**ব্যাখ্যা:** C compiler "maximal munch" নিয়মে বামদিক থেকে সবচেয়ে লম্বা token নেয়, তাই `x---2` পড়া হয় `x-- - 2` হিসেবে।

- `x--`-এর মান (post-decrement) = 5 (তারপর x হয় 4)
- `5 - 2 = 3`
- তাই `y = 3`

**ভুল অপশন:** 4 হতো যদি `x - --2` ধরা হতো, কিন্তু `--2` অবৈধ (২ lvalue নয়), আর compiler সেভাবে পড়েই না। 5 হলো `x`-এর পুরোনো মান। Compiler error আসে না।

---

### ৪০. What does putchar('A') return?

- ক. ASCII of 'A'
- খ. 65 on success
- গ. EOF on failure
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** `putchar(c)` সফল হলে লেখা অক্ষরটি `unsigned char` থেকে `int`-এ রূপান্তর করে ফেরত দেয়। `'A'`-এর ASCII মান ৬৫, তাই ৬৫ ফেরত আসে। ব্যর্থ হলে `EOF` (সাধারণত −১) ফেরত দেয়।

**ভুল অপশন:** তিনটি অপশনই সত্য। প্রথম দুটি একই তথ্য (ASCII of 'A' = 65), তৃতীয়টি ব্যর্থতার ক্ষেত্র।

---

### ৪১. Which of these is a logical operator?

- ক. &
- **খ. &&** ✅
- গ. |
- ঘ. ^

**ব্যাখ্যা:** C-তে logical operator: `&&` (AND), `||` (OR), `!` (NOT)। এগুলো শর্তের সত্য/মিথ্যা মূল্যায়ন করে।

**ভুল অপশন:** `&`, `|`, `^` bitwise operator (বিট স্তরে কাজ করে)।

---

### ৪২. What does 'gets()' do?

- **ক. Reads string with spaces until newline** ✅
- খ. Reads string without spaces
- গ. Reads character
- ঘ. Reads from file

**ব্যাখ্যা:** `gets()` stdin থেকে newline পর্যন্ত পুরো লাইন (স্পেসসহ) পড়ে। newline বাদ দিয়ে `\0` বসায়।

⚠️ **নোট:** `gets()` buffer overflow ঝুঁকির কারণে C11 স্ট্যান্ডার্ড থেকে **সম্পূর্ণ সরিয়ে ফেলা** হয়েছে। এর বদলে `fgets()` ব্যবহার করা উচিত। তবে পরীক্ষার উত্তর এটিই।

**ভুল অপশন:** স্পেস ছাড়া স্ট্রিং পড়ে `scanf("%s")`। একটি অক্ষর পড়ে `getchar()`। ফাইল থেকে পড়ে `fgets()`/`fscanf()`।

---

### ৪৩. Which of the following is a valid integer constant?

- ক. 078
- খ. 0xFG
- **গ. 123** ✅
- ঘ. 12.3

**ব্যাখ্যা:** `123` একটি valid decimal integer constant।

**ভুল অপশন:**

- `078`: ০ দিয়ে শুরু হলে octal ধরা হয়, কিন্তু octal-এ ৮ অবৈধ।
- `0xFG`: hexadecimal-এ শুধু 0–9, A–F বৈধ, `G` অবৈধ।
- `12.3`: দশমিক সংখ্যা, এটি floating constant।

---

### ৪৪. What does the 'extern' keyword mean?

- ক. Variable is external storage class
- খ. Variable defined elsewhere
- গ. Variable is global
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** `extern` একটি storage class specifier। এটি জানায় যে ভেরিয়েবলটি অন্য কোথাও (অন্য ফাইলে বা পরে) সংজ্ঞায়িত, এবং এর external linkage আছে, অর্থাৎ প্রোগ্রামের একাধিক ফাইলে ব্যবহারযোগ্য (global)।

⚠️ **নোট:** তিনটি অপশনই আংশিক বা পুরোপুরি সত্য। সবচেয়ে নির্ভুল বিবরণ হলো "Variable defined elsewhere" (খ), তাই কিছু উৎসে এটিই উত্তর ধরা হতে পারে। অপশনে "All of the above" থাকায় ঘ নেওয়া হয়েছে।

---

### ৪৫. Which of the following is not an I/O function?

- ক. scanf
- খ. printf
- **গ. strcpy** ✅
- ঘ. getchar

**ব্যাখ্যা:** `strcpy` `<string.h>`-এর স্ট্রিং কপি ফাংশন, I/O নয়।

**ভুল অপশন:** `scanf` ও `getchar` ইনপুট, `printf` আউটপুট ফাংশন (`<stdio.h>`)।

---

### ৪৬. Which operator is used for member selection via pointer?

- ক. .
- খ. &
- গ. \*
- **ঘ. ->** ✅

**ব্যাখ্যা:** পয়েন্টারের মাধ্যমে struct/class-এর member অ্যাক্সেস করতে arrow operator (`->`) ব্যবহার হয়। `ptr->x` সমান `(*ptr).x`।

**ভুল অপশন:** `.` সরাসরি অবজেক্ট/ভেরিয়েবলের member অ্যাক্সেস করে। `&` address-of operator। `*` dereference operator।
