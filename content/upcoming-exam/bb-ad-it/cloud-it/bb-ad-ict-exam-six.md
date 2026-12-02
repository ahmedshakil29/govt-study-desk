# BB AD (ICT) EXAM SIX - ALL

> Subject: ALL
> মোট প্রশ্ন: ৫০ টি
> Exam Mode

## ভুল উত্তরের তালিকা

আপলোড করা PDF-টি একটি অমীমাংসিত পরীক্ষার পেজ (Answered 0/50)। এতে কোনো উত্তর চিহ্নিত বা দেওয়া নেই, তাই "PDF-এর উত্তর ভুল" এমন কিছু নেই। সব উত্তর নিজে যাচাই করে দেওয়া হয়েছে। যেসব প্রশ্নে সংস্করণ/পাঠ্যবই ভেদে মতভেদ বা সূক্ষ্ম সতর্কতা আছে, সেগুলো নিচে দেখানো হলো (ফাইলের ভেতরে ⚠️ নোটসহ):

| প্রশ্ন | বিষয়                     | সতর্কতা                                                                                        |
| ------ | ------------------------- | ---------------------------------------------------------------------------------------------- |
| ২      | C-এর keyword সংখ্যা       | ANSI C (C89/C90) = ৩২; C99 = ৩৭; C11 = ৪৪ — অপশনে ৩২-ই আছে                                     |
| ২৪     | Deadlock-এর শর্ত          | প্রশ্নে "NOT necessary" চাওয়া হয়েছে; সঠিক শর্ত হলো **No Preemption**, তাই "Preemption" উত্তর |
| ৩২     | Syntax analysis-এর আউটপুট | Parse tree; Token stream হলো lexical analysis-এর আউটপুট                                        |
| ৩৩     | Semicolon না থাকা         | Syntax analysis (কেউ কেউ ভুলে Lexical ভাবে)                                                    |
| ৩৫     | Network layer-এর device   | Router; Switch অপশনে স্পষ্টভাবে "Layer 2" লেখা                                                 |
| ৩৭     | Class A-এর first octet    | ১–১২৬ (ব্যবহারযোগ্য); তাত্ত্বিকভাবে ০–১২৭                                                      |

---

### ১. Who developed the C programming language?

- **ক. Dennis Ritchie** ✅
- খ. Bjarne Stroustrup
- গ. Guido van Rossum
- ঘ. James Gosling

**ব্যাখ্যা:** C ভাষা তৈরি করেছেন Dennis Ritchie, AT&T Bell Laboratories-এ। ১৯৬৯–১৯৭৩ সালের মধ্যে, বিশেষ করে ১৯৭২ সালে এটি গড়ে ওঠে, মূলত UNIX অপারেটিং সিস্টেম লেখার জন্য। পরে Brian Kernighan ও Ritchie-র বই _The C Programming Language_ (K&R, ১৯৭৮) ভাষাটিকে জনপ্রিয় করে।

**ভুল অপশন:**

- Bjarne Stroustrup: C++ এর স্রষ্টা (১৯৭৯ সালে "C with Classes", ১৯৮৫ সালে C++ নাম)।
- Guido van Rossum: Python এর স্রষ্টা (প্রথম প্রকাশ ১৯৯১)।
- James Gosling: Java এর স্রষ্টা (Sun Microsystems, ১৯৯৫)।

---

### ২. How many keywords are there in C?

- **ক. 32** ✅
- খ. 64
- গ. 28
- ঘ. 40

**ব্যাখ্যা:** মূল ANSI C (C89/C90) স্ট্যান্ডার্ডে keyword আছে ৩২টি: auto, break, case, char, const, continue, default, do, double, else, enum, extern, float, for, goto, if, int, long, register, return, short, signed, sizeof, static, struct, switch, typedef, union, unsigned, void, volatile, while।

⚠️ **নোট:** পরবর্তী স্ট্যান্ডার্ডে সংখ্যা বেড়েছে — C99-এ ৩৭টি (inline, restrict, \_Bool, \_Complex, \_Imaginary যুক্ত), C11-এ ৪৪টি (\_Alignas, \_Alignof, \_Atomic, \_Generic, \_Noreturn, \_Static_assert, \_Thread_local যুক্ত), C23-এ আরও কিছু। তবে পাঠ্যবই ও পরীক্ষায় "C-তে ৩২টি keyword" ধরা হয় এবং অপশনে ৩২-ই আছে।

**ভুল অপশন:** ৬৪, ২৮, ৪০ — কোনো C স্ট্যান্ডার্ডেই এই সংখ্যা নেই।

---

### ৩. Which loop is guaranteed to execute at least once?

- **ক. do…while** ✅
- খ. for
- গ. while
- ঘ. None of the above

**ব্যাখ্যা:** `do…while` একটি exit-controlled loop। এখানে আগে loop body চলে, তারপর শর্ত পরীক্ষা হয়। তাই শর্ত শুরুতেই মিথ্যা হলেও body অন্তত একবার চলে।

```c
int i = 10;
do {
    printf("Hello");
} while (i < 5);   // শর্ত মিথ্যা, তবু "Hello" একবার ছাপা হবে
```

**ভুল অপশন:**

- `for` ও `while`: entry-controlled loop। শর্ত আগে পরীক্ষা হয়, মিথ্যা হলে body একবারও চলে না।
- None of the above: ভুল, কারণ `do…while` শর্ত পূরণ করে।

---

### ৪. What is the output? `int i; if (printf("0")) i = 5; else i = 3; printf("%d", i);`

- ক. 5
- **খ. 05** ✅
- গ. 3
- ঘ. 03

**ব্যাখ্যা:** `printf()` ফাংশন যতগুলো character ছাপে, সেই সংখ্যা return করে। এখানে `printf("0")` পর্দায় `0` ছাপে এবং `1` return করে। `if`-এর শর্ত হিসেবে ১ (অশূন্য) সত্য ধরা হয়।

**সমাধান:**

- ধাপ ১: `if (printf("0"))` মূল্যায়নের সময় প্রথমে `printf("0")` চলে → পর্দায় ছাপে `0`
- ধাপ ২: `printf("0")` এর return value = ১ (একটি character ছাপা হয়েছে)
- ধাপ ৩: `if (1)` সত্য → `i = 5;` চলে, `else` অংশ বাদ যায়
- ধাপ ৪: `printf("%d", i);` → ছাপে `5`
- ধাপ ৫: মোট আউটপুট = `0` এর পর `5` = **05**

**যাচাই:** `i` শুরুতে uninitialized, কিন্তু দুই শাখাতেই (`5` বা `3`) মান বসে, তাই সমস্যা নেই। সত্য শাখা বলে `i = 5`, আর আগে `0` ছাপা হয়েছে → `05`। ✔

**ভুল অপশন:**

- `5`: শুধু `printf("%d", i)` এর ফল; কিন্তু `if`-এর ভেতরের `printf("0")` ও `0` ছাপে, সেটা বাদ পড়ে।
- `3` ও `03`: `printf("0")` ০ return করলে `else` চলত। কিন্তু এটি ১ return করে।

---

### ৫. What is the default parameter passing method in C?

- ক. Call by result
- খ. Call by name
- গ. Call by reference
- **ঘ. Call by value** ✅

**ব্যাখ্যা:** C-তে arguments-এর **copy** ফাংশনে পাঠানো হয় (call by value)। ফাংশনের ভেতরে পরিবর্তন করলে মূল ভেরিয়েবল বদলায় না। Call by reference-এর প্রভাব পেতে pointer পাঠাতে হয় (এটিও আসলে pointer-এর মান কপি করা)।

```c
void change(int x)   { x = 99; }    // মূল ভেরিয়েবল বদলায় না
void change2(int *p) { *p = 99; }   // ঠিকানা কপি হয়, তাই মূল মান বদলায়
```

**ভুল অপশন:**

- Call by reference: C++-এ `&` দিয়ে সরাসরি আছে; C-তে নেই।
- Call by name: ALGOL 60-এর পদ্ধতি।
- Call by result: Ada/ALGOL W-তে আছে; C-তে নয়।

---

### ৬. Which OOP concept binds data and the methods that operate on it and hides internal details?

- ক. Compilation
- **খ. Encapsulation** ✅
- গ. Polymorphism
- ঘ. Inheritance

**ব্যাখ্যা:** Encapsulation হলো data ও সেই data-র উপর কাজ করা method-কে একটি class-এর ভেতরে একত্র করা এবং `private`/`protected` দিয়ে ভেতরের বিবরণ আড়াল করা (data hiding)।

**ভুল অপশন:**

- Compilation: OOP ধারণা নয়, এটি source code থেকে machine code বানানোর প্রক্রিয়া।
- Polymorphism: একই নামের কাজ ভিন্ন রূপে করা।
- Inheritance: এক class অন্য class-এর বৈশিষ্ট্য উত্তরাধিকার সূত্রে পাওয়া।

---

### ৭. Function overloading is an example of:

- ক. Run-time polymorphism
- **খ. Compile-time polymorphism** ✅
- গ. Encapsulation
- ঘ. Inheritance

**ব্যাখ্যা:** Function overloading-এ একই নামের একাধিক ফাংশন থাকে, কিন্তু parameter-এর সংখ্যা বা ধরন আলাদা। কোন ফাংশন চলবে তা compiler কম্পাইল করার সময়েই ঠিক করে ফেলে (static binding), তাই এটি compile-time polymorphism।

**ভুল অপশন:**

- Run-time polymorphism: virtual function ও function overriding দিয়ে হয়, call resolve হয় চালানোর সময় (dynamic binding)।
- Encapsulation ও Inheritance: ভিন্ন OOP ধারণা।

---

### ৮. A class that contains at least one pure virtual function is called:

- **ক. Abstract class** ✅
- খ. Static class
- গ. Friend class
- ঘ. Final class

**ব্যাখ্যা:** C++-এ যে class-এ অন্তত একটি pure virtual function (`virtual void f() = 0;`) থাকে, সেটি abstract class। এর object তৈরি করা যায় না; উত্তরাধিকারী class-কে ফাংশনটি implement করতে হয়।

**ভুল অপশন:**

- Static class: C++-এ এমন ধারণা নেই (C#-এ আছে, যেখানে instance তৈরি করা যায় না, তবে pure virtual-এর সাথে সম্পর্ক নেই)।
- Friend class: অন্য class-এর private member-এ প্রবেশের অনুমতি পাওয়া class।
- Final class: যে class থেকে আর inherit করা যায় না।

---

### ৯. Which of the following are universal gates?

- **ক. NAND and NOR** ✅
- খ. AND and OR
- গ. XOR and XNOR
- ঘ. NOT and OR

**ব্যাখ্যা:** NAND এবং NOR প্রত্যেকে একা যেকোনো Boolean ফাংশন (AND, OR, NOT সহ) তৈরি করতে পারে, তাই এগুলো universal gate।

উদাহরণ (NAND দিয়ে):

- NOT: `A NAND A = A'`
- AND: `(A NAND B)` কে আবার NOT করলে `A·B`
- OR: `A' NAND B' = A + B` (De Morgan)

**ভুল অপশন:**

- AND ও OR: NOT ছাড়া inversion সম্ভব নয়, তাই সম্পূর্ণ নয়।
- XOR ও XNOR: এগুলো দিয়ে সব ফাংশন তৈরি করা যায় না।
- NOT ও OR: এই দুইটি একসাথে সম্পূর্ণ সেট (functionally complete), কিন্তু "universal gate" বলতে একটিমাত্র গেটকে বোঝায়; তাই এটি উত্তর নয়।

---

### ১০. What is the binary equivalent of decimal 25?

- ক. 10101
- খ. 11010
- গ. 10011
- **ঘ. 11001** ✅

**ব্যাখ্যা:** দশমিক সংখ্যাকে বারবার ২ দিয়ে ভাগ করে ভাগশেষগুলো নিচ থেকে উপরে পড়লে বাইনারি পাওয়া যায়।

**সমাধান:**

- ২৫ ÷ ২ = ১২, ভাগশেষ **১**
- ১২ ÷ ২ = ৬, ভাগশেষ **০**
- ৬ ÷ ২ = ৩, ভাগশেষ **০**
- ৩ ÷ ২ = ১, ভাগশেষ **১**
- ১ ÷ ২ = ০, ভাগশেষ **১**
- নিচ থেকে উপরে পড়লে: **11001**

**যাচাই:** 1×16 + 1×8 + 0×4 + 0×2 + 1×1 = 16 + 8 + 0 + 0 + 1 = 25 ✔

**ভুল অপশন:**

- 10101 = 16 + 4 + 1 = 21
- 11010 = 16 + 8 + 2 = 26
- 10011 = 16 + 2 + 1 = 19

---

### ১১. According to the absorption law, A + A·B equals:

- ক. B
- খ. A + B
- **গ. A** ✅
- ঘ. A·B

**ব্যাখ্যা:** Absorption law: `A + A·B = A`। B-এর মান যা-ই হোক, ফলাফল A-এর উপরই নির্ভর করে।

**সমাধান:**

- A + A·B
- = A·1 + A·B (কারণ A = A·1)
- = A·(1 + B) (A common নিয়ে)
- = A·1 (কারণ 1 + B = 1)
- = **A**

**যাচাই (truth table):**

- A=0, B=0 → 0 + 0 = 0 = A ✔
- A=0, B=1 → 0 + 0 = 0 = A ✔
- A=1, B=0 → 1 + 0 = 1 = A ✔
- A=1, B=1 → 1 + 1 = 1 = A ✔

**ভুল অপশন:**

- B: A=1, B=0 হলে ফল ১, কিন্তু B = ০ → মেলে না।
- A + B: A=0, B=1 হলে ১, কিন্তু আসল ফল ০ → মেলে না।
- A·B: A=1, B=0 হলে আসল ফল ১, কিন্তু A·B = ০ → মেলে না।

---

### ১২. In a half adder, the SUM output is given by:

- ক. NAND of the two inputs
- খ. AND of the two inputs
- গ. OR of the two inputs
- **ঘ. XOR of the two inputs** ✅

**ব্যাখ্যা:** Half adder দুই বিট যোগ করে। SUM = A ⊕ B (XOR), আর CARRY = A·B (AND)।

| A   | B   | SUM (A⊕B) | CARRY (A·B) |
| --- | --- | --------- | ----------- |
| 0   | 0   | 0         | 0           |
| 0   | 1   | 1         | 0           |
| 1   | 0   | 1         | 0           |
| 1   | 1   | 0         | 1           |

**ভুল অপশন:**

- AND: এটি CARRY-এর সূত্র।
- OR: 1+1 এর ক্ষেত্রে SUM = ১ দেয়, কিন্তু সঠিক SUM = ০।
- NAND: SUM-এর সঙ্গে মেলে না (0,0 এ ১ দেয়)।

---

### ১৩. How many flip-flops are needed to build a mod-16 counter?

- ক. 5
- খ. 3
- গ. 16
- **ঘ. 4** ✅

**ব্যাখ্যা:** n টি flip-flop দিয়ে সর্বোচ্চ 2ⁿ টি অবস্থা (state) পাওয়া যায়। Mod-16 counter ০ থেকে ১৫, মোট ১৬টি অবস্থা গোনে।

**সমাধান:**

- প্রয়োজন: 2ⁿ ≥ ১৬
- n = 3 হলে 2³ = ৮ (< ১৬) ✗
- n = 4 হলে 2⁴ = ১৬ ✔
- সুতরাং n = **4**

**যাচাই:** ৪টি flip-flop দিয়ে ০০০০ থেকে ১১১১ (০–১৫) পর্যন্ত গোনা যায় এবং এরপর আবার ০০০০ হয় → mod-16 ✔

**ভুল অপশন:**

- 5: 2⁵ = ৩২ → mod-32 counter-এর জন্য।
- 3: 2³ = ৮ → mod-8 counter।
- 16: এটি mod (state সংখ্যা), flip-flop সংখ্যা নয়।

---

### ১৪. Which key uniquely identifies each record in a table and cannot be NULL?

- ক. Foreign key
- **খ. Primary key** ✅
- গ. Candidate-only key
- ঘ. Composite attribute

**ব্যাখ্যা:** Primary key টেবিলের প্রতিটি record-কে অনন্যভাবে শনাক্ত করে এবং এতে NULL বা duplicate মান থাকতে পারে না।

**ভুল অপশন:**

- Foreign key: অন্য টেবিলের primary key-কে নির্দেশ করে; duplicate ও NULL থাকতে পারে।
- Candidate-only key: প্রচলিত পরিভাষা নয়। Candidate key-গুলোর মধ্য থেকেই একটি primary key হয়।
- Composite attribute: একাধিক উপ-অংশ নিয়ে গঠিত attribute (যেমন Name = First + Last); key-এর ধারণা নয়।

---

### ১৫. Which SQL command removes a table's structure and data completely?

- ক. TRUNCATE
- খ. DELETE
- **গ. DROP** ✅
- ঘ. REMOVE

**ব্যাখ্যা:** `DROP TABLE table_name;` টেবিলের সব data এবং কাঠামো (structure) স্থায়ীভাবে মুছে দেয়।

**ভুল অপশন:**

- TRUNCATE: সব row মুছে দেয়, কিন্তু টেবিলের কাঠামো থাকে।
- DELETE: নির্দিষ্ট (WHERE সহ) বা সব row মুছে; কাঠামো থাকে।
- REMOVE: standard SQL-এর কমান্ড নয়।

---

### ১৬. Third Normal Form (3NF) removes:

- **ক. Transitive dependency** ✅
- খ. Partial dependency
- গ. Primary keys
- ঘ. Multivalued attributes

**ব্যাখ্যা:** 3NF হলো 2NF + কোনো non-key attribute অন্য non-key attribute-এর উপর নির্ভর করবে না, অর্থাৎ transitive dependency (A → B, B → C হলে A → C) নেই।

**ভুল অপশন:**

- Partial dependency: 2NF দূর করে।
- Multivalued attributes: 1NF দূর করে।
- Primary keys: normalization-এ primary key সরানো হয় না।

---

### ১৭. Which SQL clause is used to filter groups created by GROUP BY?

- ক. ORDER BY
- খ. WHERE
- গ. LIMIT
- **ঘ. HAVING** ✅

**ব্যাখ্যা:** `HAVING` GROUP BY দিয়ে তৈরি গ্রুপের উপর শর্ত দেয় (aggregate function সহ, যেমন `HAVING COUNT(*) > 5`)।

**ভুল অপশন:**

- WHERE: গ্রুপ করার আগে প্রতিটি row ফিল্টার করে।
- ORDER BY: ফলাফল সাজায়।
- LIMIT: ফেরত আসা row-এর সংখ্যা সীমিত করে।

---

### ১৮. Who coined the term 'Artificial Intelligence' in 1956?

- ক. Charles Babbage
- **খ. John McCarthy** ✅
- গ. Alan Turing
- ঘ. Dennis Ritchie

**ব্যাখ্যা:** John McCarthy "Artificial Intelligence" শব্দটি চালু করেন।

**ঘটনাক্রম:**

- ১৯৫৫ (আগস্ট): McCarthy, Marvin Minsky, Nathaniel Rochester ও Claude Shannon Rockefeller Foundation-এ প্রস্তাব পাঠান, যেখানে শব্দটি প্রথম ব্যবহৃত হয়।
- ১৯৫৬ (গ্রীষ্ম): Dartmouth College-এ ঐতিহাসিক Dartmouth Workshop অনুষ্ঠিত হয়, একে AI-এর জন্মক্ষণ ধরা হয়।
- ১৯৫৮: McCarthy LISP ভাষা উদ্ভাবন করেন।

**ভুল অপশন:**

- Charles Babbage: Analytical Engine-এর জনক ("Father of the Computer")।
- Alan Turing: ১৯৫০ সালে "Computing Machinery and Intelligence" ও Turing Test; "AI" নামটি তার দেওয়া নয়।
- Dennis Ritchie: C ভাষার স্রষ্টা।

---

### ১৯. The Turing Test is used to evaluate:

- ক. The memory size of a computer
- খ. The speed of a processor
- গ. The accuracy of a compiler
- **ঘ. A machine's ability to exhibit human-like intelligent behaviour** ✅

**ব্যাখ্যা:** Alan Turing ১৯৫০ সালে "Imitation Game" প্রস্তাব করেন। একজন মানুষ প্রশ্নকর্তা যদি কথোপকথনে মানুষ ও যন্ত্রকে আলাদা করতে না পারেন, তবে যন্ত্রটি বুদ্ধিমত্তা প্রদর্শন করেছে বলে ধরা হয়।

**ভুল অপশন:** মেমোরির আকার, প্রসেসরের গতি ও compiler-এর নির্ভুলতা — এগুলো মাপার জন্য আলাদা benchmark আছে; Turing Test-এর সাথে সম্পর্ক নেই।

---

### ২০. In the A\* search algorithm, the evaluation function is:

- **ক. f(n) = g(n) + h(n)** ✅
- খ. f(n) = g(n) × h(n)
- গ. f(n) = g(n) − h(n)
- ঘ. f(n) = h(n) only

**ব্যাখ্যা:** A*-এ `g(n)` = শুরু থেকে n পর্যন্ত প্রকৃত খরচ, `h(n)` = n থেকে লক্ষ্য পর্যন্ত আনুমানিক খরচ (heuristic)। সামগ্রিক আনুমানিক খরচ `f(n) = g(n) + h(n)`। h(n) admissible (কখনো প্রকৃত খরচের বেশি নয়) হলে A* optimal সমাধান দেয়।

**ভুল অপশন:**

- `g × h` ও `g − h`: এগুলো মোট খরচের অর্থ বহন করে না।
- `h(n)` only: এটি Greedy Best-First Search।

---

### ২১. The Program Counter (PC) holds:

- ক. The stack size
- খ. The current instruction's opcode
- **গ. The address of the next instruction to be executed** ✅
- ঘ. The result of the last operation

**ব্যাখ্যা:** Program Counter (PC) পরবর্তী যে instruction execute হবে তার memory address ধারণ করে। প্রতিটি instruction fetch-এর পর PC সাধারণত স্বয়ংক্রিয়ভাবে বাড়ে।

**ভুল অপশন:**

- Opcode: Instruction Register (IR)-এ থাকে।
- Stack size: Stack Pointer (SP) stack-এর শীর্ষ ঠিকানা রাখে; "size" নয়।
- Last operation-এর ফল: Accumulator/Flag register-এ থাকে।

---

### ২২. Cache memory is placed between:

- **ক. The CPU and main memory** ✅
- খ. Input and output devices
- গ. Main memory and hard disk
- ঘ. Hard disk and network

**ব্যাখ্যা:** Cache হলো ছোট ও খুব দ্রুত memory, যা CPU ও ধীরগতির main memory (RAM)-এর মাঝে অবস্থান করে এবং প্রায়ই ব্যবহৃত data সংরক্ষণ করে গতির ব্যবধান কমায়।

**ভুল অপশন:** Main memory ও hard disk-এর মাঝের কাজ virtual memory/disk cache-এর; I/O ও network-এর মাঝে সাধারণ cache memory বসে না।

---

### ২৩. The Intel 8085 microprocessor has a 16-bit address bus. How much memory can it address?

- ক. 256 KB
- **খ. 64 KB** ✅
- গ. 16 KB
- ঘ. 1 MB

**ব্যাখ্যা:** n-বিট address bus দিয়ে 2ⁿ টি ভিন্ন ঠিকানা পাওয়া যায়। 8085-এ প্রতি ঠিকানায় ১ বাইট থাকে।

**সমাধান:**

- Address bus = 16 বিট
- ঠিকানার সংখ্যা = 2¹⁶ = 65,536
- প্রতি ঠিকানায় ১ বাইট → 65,536 বাইট
- 65,536 ÷ 1024 = **64 KB**

**যাচাই:** 64 × 1024 = 65,536 ✔

**ভুল অপশন:**

- 256 KB = 2¹⁸ বাইট (১৮-বিট bus লাগত)।
- 16 KB = 2¹⁴ বাইট (১৪-বিট bus)।
- 1 MB = 2²⁰ বাইট (২০-বিট bus) — এটি Intel 8086-এর সক্ষমতা।

---

### ২৪. Which of the following is NOT a necessary condition for deadlock?

- ক. Hold and wait
- খ. Mutual exclusion
- গ. Circular wait
- **ঘ. Preemption** ✅

**ব্যাখ্যা:** Deadlock ঘটতে চারটি শর্ত (Coffman conditions) একসাথে পূরণ হতে হয়:

- Mutual exclusion (একই সময়ে একটি রিসোর্স একটি প্রসেস ব্যবহার করে)
- Hold and wait (রিসোর্স ধরে রেখে আরেকটির অপেক্ষা)
- **No preemption** (জোর করে রিসোর্স কেড়ে নেওয়া যায় না)
- Circular wait (প্রসেসগুলো চক্রাকারে একে অপরের অপেক্ষায়)

⚠️ **নোট:** প্রয়োজনীয় শর্ত হলো **No preemption**। অপশনে লেখা "Preemption" মানে রিসোর্স কেড়ে নেওয়া সম্ভব। সেটি থাকলে deadlock ভাঙা যায়। তাই এটি deadlock-এর শর্ত নয়, এটিই উত্তর। (প্রশ্নটিতে "No" শব্দটি বাদ আছে বলে বিভ্রান্তির ঝুঁকি আছে, কিন্তু অপশনগুলোর মধ্যে এটিই একমাত্র সঠিক উত্তর।)

**ভুল অপশন:** Hold and wait, Mutual exclusion ও Circular wait — তিনটিই deadlock-এর প্রয়োজনীয় শর্ত।

---

### ২৫. Which CPU scheduling algorithm uses a time quantum?

- ক. First Come First Served
- খ. Shortest Job First
- গ. Priority scheduling
- **ঘ. Round Robin** ✅

**ব্যাখ্যা:** Round Robin (RR) প্রতিটি প্রসেসকে একটি নির্দিষ্ট সময়খণ্ড (time quantum/time slice) দেয়। সময় শেষ হলে প্রসেস ready queue-র শেষে চলে যায়। এটি preemptive এবং time-sharing সিস্টেমের জন্য উপযোগী।

**ভুল অপশন:** FCFS, SJF ও Priority scheduling-এ time quantum ধারণা নেই (এগুলো arrival, burst time বা priority-র উপর নির্ভর করে)।

---

### ২৬. Thrashing in an operating system refers to:

- ক. CPU overheating
- **খ. Excessive paging that degrades performance** ✅
- গ. A deadlock between processes
- ঘ. A virus attack

**ব্যাখ্যা:** Thrashing হলো এমন অবস্থা যখন প্রসেসগুলোর যথেষ্ট ফ্রেম না থাকায় সিস্টেম বেশিরভাগ সময় page fault সামলাতে ও page swap করতে ব্যয় করে, ফলে CPU utilization নাটকীয়ভাবে কমে যায়।

**ভুল অপশন:** CPU overheating হার্ডওয়্যার সমস্যা; deadlock আলাদা ধারণা; virus নিরাপত্তা হুমকি।

---

### ২৭. Which memory management technique divides memory into fixed-size blocks?

- ক. Segmentation
- **খ. Paging** ✅
- গ. Overlaying
- ঘ. Swapping only

**ব্যাখ্যা:** Paging-এ physical memory সমান আকারের frame এবং logical memory সমান আকারের page-এ ভাগ হয়। এতে external fragmentation হয় না।

**ভুল অপশন:**

- Segmentation: logical অংশ (code, data, stack) অনুযায়ী পরিবর্তনশীল আকারে ভাগ।
- Overlaying: মেমোরির চেয়ে বড় প্রোগ্রাম চালাতে অংশ অংশ করে লোড করার কৌশল।
- Swapping: পুরো প্রসেস RAM ও disk-এর মধ্যে স্থানান্তর।

---

### ২৮. In the Waterfall model, which phase comes immediately after requirement analysis?

- ক. Maintenance
- **খ. Design** ✅
- গ. Testing
- ঘ. Coding

**ব্যাখ্যা:** Waterfall model-এর ধাপ: Requirement Analysis → **Design** → Implementation (Coding) → Testing → Deployment → Maintenance। Requirement-এর পরেই সিস্টেমের নকশা (architecture/design) তৈরি হয়।

**ভুল অপশন:** Coding ও Testing পরের ধাপ; Maintenance সবার শেষে।

---

### ২৯. Black-box testing checks:

- **ক. Functionality without knowledge of the internal code** ✅
- খ. Only the compiler output
- গ. Only memory usage
- ঘ. Internal code structure

**ব্যাখ্যা:** Black-box testing-এ টেস্টার ভেতরের code না জেনে শুধু ইনপুট দিয়ে প্রত্যাশিত আউটপুট মিলিয়ে দেখেন (functional testing)। যেমন: equivalence partitioning, boundary value analysis।

**ভুল অপশন:** Internal code structure যাচাই করা White-box testing-এর কাজ; compiler output বা memory usage শুধু black-box-এর বিষয় নয়।

---

### ৩০. A good software design should have:

- **ক. High cohesion and low coupling** ✅
- খ. Low cohesion and low coupling
- গ. High cohesion and high coupling
- ঘ. Low cohesion and high coupling

**ব্যাখ্যা:**

- **High cohesion:** একটি module-এর ভেতরের উপাদানগুলো একই কাজের জন্য ঘনিষ্ঠভাবে সম্পর্কিত।
- **Low coupling:** module-গুলো একে অপরের উপর কম নির্ভরশীল। ফলে রক্ষণাবেক্ষণ ও পুনর্ব্যবহার সহজ হয়।

**ভুল অপশন:** Low cohesion বা high coupling থাকলে module জটিল ও পরিবর্তনে ঝুঁকিপূর্ণ হয়; তাই বাকি তিনটি ভালো নকশার বৈশিষ্ট্য নয়।

---

### ৩১. Which compiler phase converts source code into tokens?

- ক. Semantic analysis
- খ. Code generation
- **গ. Lexical analysis** ✅
- ঘ. Syntax analysis

**ব্যাখ্যা:** Lexical analysis (scanner/lexer) source code-এর character stream পড়ে অর্থবহ token (keyword, identifier, operator, literal) বানায় এবং whitespace/comment বাদ দেয়।

**ভুল অপশন:**

- Syntax analysis: token-এর grammar মিলিয়ে parse tree বানায়।
- Semantic analysis: type checking ও অর্থগত বিশ্লেষণ।
- Code generation: target code তৈরি করে।

---

### ৩২. The output of the syntax analysis phase is:

- ক. Symbol table only
- **খ. Parse tree** ✅
- গ. Machine code
- ঘ. Token stream

**ব্যাখ্যা:** Syntax analysis (parser) token stream নিয়ে grammar অনুযায়ী যাচাই করে এবং **parse tree** (বা syntax tree) তৈরি করে।

⚠️ **নোট:** "Token stream" হলো Lexical analysis-এর আউটপুট এবং Syntax analysis-এর ইনপুট। তাই প্রশ্নের উত্তর Parse tree। কিছু বইয়ে "syntax tree/abstract syntax tree" লেখা থাকে, একই ধারণা।

**ভুল অপশন:**

- Symbol table only: একাধিক phase জুড়ে তৈরি ও ব্যবহৃত হয়; syntax analysis-এর একমাত্র আউটপুট নয়।
- Machine code: code generation-এর আউটপুট।
- Token stream: lexical analysis-এর আউটপুট।

---

### ৩৩. A missing semicolon in a C program is detected during:

- ক. Code optimization
- **খ. Syntax analysis** ✅
- গ. Linking
- ঘ. Lexical analysis

**ব্যাখ্যা:** Semicolon ছাড়া প্রতিটি token আলাদাভাবে বৈধ, তাই lexer কোনো ভুল ধরে না। কিন্তু statement-এর grammar (শেষে `;` থাকতে হবে) ভঙ্গ হয়, যা parser ধরে। এটি syntax error।

⚠️ **নোট:** Lexical analysis শুধু অবৈধ token (যেমন অচেনা চিহ্ন, ভুল গঠিত সংখ্যা) ধরে। গঠনগত grammar-এর ভুল ধরা Syntax analysis-এর কাজ।

**ভুল অপশন:**

- Code optimization: ভুলমুক্ত code-কে দ্রুততর করে; ভুল খোঁজে না।
- Linking: object file ও library জোড়া লাগায় (undefined reference ধরে)।
- Lexical analysis: উপরের নোট দেখুন।

---

### ৩৪. How many layers are there in the OSI model?

- ক. 4
- **খ. 7** ✅
- গ. 5
- ঘ. 6

**ব্যাখ্যা:** OSI model-এর ৭টি স্তর (উপর থেকে নিচে): Application, Presentation, Session, Transport, Network, Data Link, Physical।

**ভুল অপশন:** TCP/IP model-এ ৪টি স্তর (কোথাও ৫), তাই ৪ ও ৫ OSI-এর নয়। ৬ কোনো প্রচলিত model-এ নেই।

---

### ৩৫. Which device operates at the Network layer of the OSI model?

- ক. Repeater
- খ. Hub
- গ. Switch (Layer 2)
- **ঘ. Router** ✅

**ব্যাখ্যা:** Router IP address দেখে packet এক নেটওয়ার্ক থেকে আরেক নেটওয়ার্কে পাঠায়। এটি Network layer (Layer 3)-এ কাজ করে।

**ভুল অপশন:**

- Repeater ও Hub: Physical layer (Layer 1)।
- Switch (Layer 2): Data Link layer, MAC address দেখে ফ্রেম পাঠায়।

⚠️ **নোট:** Layer 3 switch নামে আলাদা ডিভাইস আছে যা Network layer-এ কাজ করে, কিন্তু এখানে অপশনে স্পষ্টভাবে "Layer 2" লেখা, তাই সঠিক উত্তর Router।

---

### ৩৬. What is the default port number of HTTP?

- ক. 443
- খ. 21
- গ. 25
- **ঘ. 80** ✅

**ব্যাখ্যা:** HTTP-এর ডিফল্ট পোর্ট ৮০।

**ভুল অপশন:**

- 443: HTTPS
- 21: FTP (control)
- 25: SMTP

---

### ৩৭. The first octet of a Class A IP address ranges from:

- ক. 192 to 223
- খ. 128 to 191
- **গ. 1 to 126** ✅
- ঘ. 224 to 239

**ব্যাখ্যা:** Class A address-এর প্রথম বিট `0`। তাই প্রথম octet 0–127 পরিসরে পড়ে। এর মধ্যে `0` (বর্তমান নেটওয়ার্ক/default) এবং `127` (loopback) সংরক্ষিত, তাই ব্যবহারযোগ্য পরিসর **১ থেকে ১২৬**।

⚠️ **নোট:** কিছু বইয়ে তাত্ত্বিকভাবে "0–127" লেখা থাকে। অপশনে ১–১২৬ আছে এবং এটিই প্রচলিত ও সবচেয়ে সঠিক উত্তর।

**ভুল অপশন:**

- 192–223: Class C
- 128–191: Class B
- 224–239: Class D (Multicast)

---

### ৩৮. The Newton-Raphson iteration formula is:

- ক. x₁ = x₀ + f(x₀)/f′(x₀)
- **খ. x₁ = x₀ − f(x₀)/f′(x₀)** ✅
- গ. x₁ = f(x₀)/f′(x₀)
- ঘ. x₁ = x₀ − f′(x₀)/f(x₀)

**ব্যাখ্যা:** (x₀, f(x₀)) বিন্দুতে বক্ররেখার স্পর্শক x-অক্ষকে যেখানে ছেদ করে সেটিই পরবর্তী আনুমানিক মূল। স্পর্শকের সমীকরণ y − f(x₀) = f′(x₀)(x − x₀); y = 0 বসিয়ে পাওয়া যায় x₁ = x₀ − f(x₀)/f′(x₀)।

**সমাধান (উদাহরণ: f(x) = x² − 2, x₀ = 1):**

- f(x) = x² − 2, f′(x) = 2x
- f(1) = 1 − 2 = −1, f′(1) = 2
- x₁ = 1 − (−1)/2 = 1 + 0.5 = **1.5**
- f(1.5) = 2.25 − 2 = 0.25, f′(1.5) = 3
- x₂ = 1.5 − 0.25/3 = 1.5 − 0.0833 = **1.4167**

**যাচাই:** √2 = 1.4142… ; দুই ধাপেই ফল ১.৪১৬৭ — মূলের খুব কাছে ✔

**ভুল অপশন:**

- (ক) যোগ চিহ্ন: ফল মূল থেকে দূরে সরে যায় (উদাহরণে x₁ = 0.5)।
- (গ) x₀ বাদ: ভুল সূত্র।
- (ঘ) f ও f′ উল্টো: মাত্রা (dimension) মেলে না।

---

### ৩৯. The bisection method requires that f(a) and f(b):

- ক. Are equal
- খ. Are both positive
- **গ. Have opposite signs** ✅
- ঘ. Are both zero

**ব্যাখ্যা:** Bisection method-এ [a, b] ব্যবধানে f ক্রমাগত হলে এবং f(a)·f(b) < 0 হলে Intermediate Value Theorem অনুযায়ী ওই ব্যবধানে কমপক্ষে একটি মূল থাকে। ব্যবধানকে বারবার অর্ধেক করে মূল খোঁজা হয়।

উদাহরণ: f(x) = x² − 2; f(1) = −1 (ঋণাত্মক), f(2) = +2 (ধনাত্মক) → মূল ১ ও ২-এর মাঝে।

**ভুল অপশন:**

- Equal / both positive: একই চিহ্ন হলে মূল থাকার নিশ্চয়তা নেই।
- Both zero: তাহলে a ও b নিজেই মূল, পদ্ধতির প্রয়োজন নেই।

---

### ৪০. Simpson's 1/3 rule requires the number of sub-intervals to be:

- ক. Odd
- খ. A multiple of 3
- **গ. Even** ✅
- ঘ. Prime

**ব্যাখ্যা:** Simpson's 1/3 rule প্রতি দুটি sub-interval-এর (তিন বিন্দু) মধ্য দিয়ে একটি প্যারাবোলা ফিট করে। তাই sub-interval-এর সংখ্যা n অবশ্যই **জোড়** হতে হবে।

**সমাধান:**

- h = (b − a)/n
- ∫f(x)dx ≈ (h/3)·[y₀ + 4(y₁ + y₃ + …) + 2(y₂ + y₄ + …) + yₙ]
- n = 4 (জোড়) → দুটি প্যারাবোলা জোড়া, কাজ করে ✔
- n = 3 (বিজোড়) → শেষে একটি sub-interval একা পড়ে, কাজ করে না ✘

**ভুল অপশন:**

- Odd: নিয়ম ভঙ্গ করে।
- Multiple of 3: এটি Simpson's **3/8** rule-এর শর্ত।
- Prime: কোনো সম্পর্ক নেই (২ ছাড়া সব বিজোড় হয়ে যায়)।

---

### ৪১. Which data structure follows the LIFO principle?

- ক. Queue
- খ. Linked list
- **গ. Stack** ✅
- ঘ. Binary tree

**ব্যাখ্যা:** Stack-এ শেষে ঢোকা উপাদান আগে বের হয় (Last In First Out)। প্রধান অপারেশন: push, pop, peek। ব্যবহার: function call, undo, expression evaluation।

**ভুল অপশন:** Queue FIFO; Linked list ও Binary tree নির্দিষ্ট কোনো LIFO নিয়মে বাঁধা নয়।

---

### ৪২. Which data structure follows the FIFO principle?

- **ক. Queue** ✅
- খ. Binary tree
- গ. Stack
- ঘ. Graph

**ব্যাখ্যা:** Queue-এ আগে ঢোকা উপাদান আগে বের হয় (First In First Out)। অপারেশন: enqueue (শেষে), dequeue (সামনে থেকে)। ব্যবহার: CPU scheduling, BFS, printer queue।

**ভুল অপশন:** Stack LIFO; Binary tree ও Graph-এ FIFO নিয়ম নেই।

---

### ৪৩. What is the time complexity of binary search on a sorted array?

- **ক. O(log n)** ✅
- খ. O(1)
- গ. O(n)
- ঘ. O(n log n)

**ব্যাখ্যা:** Binary search প্রতি ধাপে অনুসন্ধানের পরিসর অর্ধেক করে। শর্ত: array অবশ্যই sorted।

**সমাধান (n = 1024 ধরে):**

- ধাপ ১: ১০২৪ → ৫১২
- ধাপ ২: ৫১২ → ২৫৬
- … এভাবে অর্ধেক করতে থাকলে ১-এ পৌঁছাতে ১০ বার ভাগ লাগে
- 2¹⁰ = 1024 ⇒ ধাপের সংখ্যা = log₂(1024) = 10

**যাচাই:** O(n) হলে ১০২৪টি তুলনা লাগত; binary search-এ মাত্র ~১০–১১টি ✔

**ভুল অপশন:**

- O(1): constant time (যেমন index দিয়ে সরাসরি access)।
- O(n): Linear search।
- O(n log n): Merge sort-এর মতো sorting algorithm।

---

### ৪৪. The inorder traversal of a binary search tree gives the elements in:

- ক. Descending order only
- খ. Level order
- **গ. Sorted (ascending) order** ✅
- ঘ. Random order

**ব্যাখ্যা:** Inorder traversal-এর ক্রম: Left → Root → Right। BST-তে বাম subtree-র মান root-এর চেয়ে ছোট এবং ডান subtree-র মান বড়, তাই inorder-এ উপাদান ক্রমবর্ধমান (sorted ascending) আসে।

**ভুল অপশন:**

- Descending: Reverse inorder (Right → Root → Left) দিলে পাওয়া যায়।
- Level order: Breadth-first traversal।
- Random: BST-এ inorder সবসময় নির্দিষ্ট, sorted ক্রম দেয়।

---

### ৪৫. What is the worst-case time complexity of merge sort?

- **ক. O(n log n)** ✅
- খ. O(log n)
- গ. O(n²)
- ঘ. O(n)

**ব্যাখ্যা:** Merge sort array-কে অর্ধেক করে ভাগ করে (log n স্তর), প্রতি স্তরে merge করতে O(n) লাগে। তাই best, average ও worst — সব ক্ষেত্রেই O(n log n)। অতিরিক্ত মেমোরি O(n)।

**ভুল অপশন:**

- O(log n) ও O(n): সব উপাদান অন্তত একবার দেখতে হয় এবং ভাগ-জোড়ার কাজ আছে, তাই এত কম সম্ভব নয়।
- O(n²): Bubble/Insertion sort-এর worst case।

---

### ৪৬. What is the worst-case time complexity of quick sort?

- **ক. O(n²)** ✅
- খ. O(n log n)
- গ. O(n)
- ঘ. O(log n)

**ব্যাখ্যা:** Quick sort-এ pivot যদি সবসময় সবচেয়ে ছোট বা সবচেয়ে বড় উপাদান হয় (যেমন আগে থেকে sorted array-তে প্রথম/শেষ উপাদানকে pivot ধরলে), partition খুব অসম হয় এবং recursion গভীরতা n হয়ে যায়। তখন সময় O(n²)। গড় ও best case-এ O(n log n)।

**ভুল অপশন:**

- O(n log n): গড় ও best case।
- O(n), O(log n): sorting-এর জন্য এত কম সম্ভব নয়।

---

### ৪৭. Dijkstra's algorithm is used to find:

- ক. Maximum flow
- খ. Topological order
- গ. Minimum spanning tree
- **ঘ. Single-source shortest paths with non-negative weights** ✅

**ব্যাখ্যা:** Dijkstra একটি নির্দিষ্ট source node থেকে গ্রাফের বাকি সব node-এ সংক্ষিপ্ততম পথ বের করে, তবে edge-এর ওজন (weight) ঋণাত্মক হতে পারবে না।

**ভুল অপশন:**

- Maximum flow: Ford-Fulkerson/Edmonds-Karp।
- Topological order: DFS বা Kahn's algorithm (DAG-এর জন্য)।
- Minimum spanning tree: Prim's/Kruskal's।
- ঋণাত্মক ওজনের জন্য Bellman-Ford ব্যবহার করতে হয়।

---

### ৪৮. The CIA triad in information security stands for:

- ক. Confidentiality, Identity, Access
- খ. Control, Identity, Authentication
- গ. Cryptography, Integrity, Authorization
- **ঘ. Confidentiality, Integrity, Availability** ✅

**ব্যাখ্যা:**

- **Confidentiality:** শুধু অনুমোদিত ব্যক্তিই তথ্য দেখতে পারবে।
- **Integrity:** তথ্য অননুমোদিতভাবে পরিবর্তিত হবে না, সঠিক থাকবে।
- **Availability:** প্রয়োজনের সময় তথ্য ও সেবা পাওয়া যাবে।

**ভুল অপশন:** বাকি অপশনের শব্দগুলো (Identity, Access, Control, Authentication, Cryptography, Authorization) নিরাপত্তার সংশ্লিষ্ট ধারণা, কিন্তু CIA triad-এর অংশ নয়।

---

### ৪৯. Phishing is:

- ক. A type of compiler error
- খ. A hardware failure
- **গ. A fraudulent attempt to steal sensitive information by posing as a trustworthy entity** ✅
- ঘ. A method of data compression

**ব্যাখ্যা:** Phishing হলো প্রতারণামূলক ইমেইল, বার্তা বা ভুয়া ওয়েবসাইটের মাধ্যমে নির্ভরযোগ্য প্রতিষ্ঠান সেজে পাসওয়ার্ড, ব্যাংক বা কার্ডের তথ্য চুরির চেষ্টা। এটি এক ধরনের social engineering আক্রমণ।

**ভুল অপশন:** Compiler error, hardware failure ও data compression — তিনটিই সম্পূর্ণ অসংশ্লিষ্ট।

---

### ৫০. Ransomware is malware that:

- ক. Blocks only advertisements
- খ. Speeds up the computer
- **গ. Encrypts the victim's files and demands payment** ✅
- ঘ. Deletes only temporary files

**ব্যাখ্যা:** Ransomware ভুক্তভোগীর ফাইল encrypt করে (বা সিস্টেম লক করে) এবং ফাইল ফেরত দেওয়ার বিনিময়ে মুক্তিপণ (সাধারণত ক্রিপ্টোকারেন্সিতে) দাবি করে। উদাহরণ: WannaCry (২০১৭)।

**ভুল অপশন:**

- Blocks only advertisements: এটি ad-blocker এর কাজ।
- Speeds up the computer: ক্ষতিকর নয়, এমন সফটওয়্যারের কাজ।
- Deletes only temporary files: cleanup tool-এর কাজ; ransomware-এর মূল বৈশিষ্ট্য encryption ও payment দাবি।
