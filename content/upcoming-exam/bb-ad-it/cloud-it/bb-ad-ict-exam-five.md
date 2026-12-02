# # BB AD (ICT) EXAM FIVE — ALL

> Subject: All
> মোট প্রশ্ন: ৬০ টি
> Practice Mode

## ⚠️ সমস্যাযুক্ত / মতভেদপূর্ণ প্রশ্নের তালিকা

PDF-এ উত্তর দেওয়া নেই, তাই "PDF-এর ভুল উত্তর" দেখানোর সুযোগ নেই। তবে নিচের প্রশ্নগুলোতে প্রশ্ন বা অপশনে ত্রুটি/মতভেদ আছে:

| প্রশ্ন | সমস্যা                                                            | সঠিক/সংশোধিত অবস্থান                   |
| ------ | ----------------------------------------------------------------- | -------------------------------------- |
| ৩      | `'/n'` ও `'\'` — কোনটি invalid, তা স্ক্যানের লেখার ওপর নির্ভর করে | `'/n'` (multi-character) ধরা হয়েছে    |
| ৪      | স্ক্যানে বন্ধনীর স্ট্রিং অস্পষ্ট                                  | `(()(())(()))` ধরে উত্তর ৩             |
| ৯      | C-তে সঠিক আউটপুট `8 4 4`, যা কোনো অপশনে নেই                       | অপশন ক (`8 4 1`) ধরা হয়েছে, নোট দেখুন |
| ১৫     | Undefined/Unspecified behaviour                                   | অপশন গ                                 |
| ৩৬     | "odd one out"-এর যুক্তি একাধিক হতে পারে                           | Floyd–Warshall (DP, বাকিগুলো Greedy)   |
| ৪৩     | স্ক্যানে প্রথম অপশনের দ্বিতীয় সংখ্যা অস্পষ্ট                     | গণনা অনুযায়ী `-2 3 0 1`               |

---

### ১. What does the following declaration define? `typedef float ht[100]; ht men, women;`

- ক. men and women as floating-point variables
- খ. ht, men and women as floating-point variables
- **গ. men and women as 100-element floating-point arrays** ✅
- ঘ. None of the above

**ব্যাখ্যা:** `typedef float ht[100];` দিয়ে `ht` নামে একটি নতুন টাইপ-নাম তৈরি হয়, যার অর্থ "১০০টি float-এর অ্যারে"। `ht men, women;` লিখলে `men` ও `women` প্রত্যেকে `float[100]` টাইপের ভ্যারিয়েবল হয়, অর্থাৎ `float men[100], women[100];`-এর সমতুল্য।

**ভুল অপশন:**

- ক: এরা সাধারণ float নয়, অ্যারে।
- খ: `ht` ভ্যারিয়েবল নয়, এটি টাইপের নাম (typedef alias)।

---

### ২. Which of the following applications may use a stack?

- ক. A parenthesis balancing program
- খ. Keeping track of local variables at run time
- গ. Syntax analyzer for a compiler
- **ঘ. All of the above** ✅

**ব্যাখ্যা:** তিনটি কাজেই LIFO (Last-In-First-Out) প্রয়োজন।

- বন্ধনী মেলানো: খোলা বন্ধনী push, বন্ধ বন্ধনীতে pop।
- রান-টাইমে লোকাল ভ্যারিয়েবল: function call stack (activation record)।
- Compiler-এর syntax analyzer (parser): shift-reduce parsing-এ stack ব্যবহৃত হয়।

---

### ৩. Which of the following is an invalid character constant?

- ক. `'a'`
- খ. `'\\'`
- গ. `'\n'`
- **ঘ. `'/n'`** ✅

**ব্যাখ্যা:** C-তে character constant একটি মাত্র অক্ষর, অথবা backslash দিয়ে শুরু escape sequence (যেমন `'\n'`, `'\\'`)। `'/n'`-এ দুটি আলাদা অক্ষর (`/` ও `n`) আছে, এটি escape sequence নয়, তাই এটি invalid (multi-character constant)।

⚠️ **নোট:** স্ক্যানে খ অপশনটি `'\'` দেখাচ্ছে। যদি সেটি আক্ষরিকভাবেই একটি backslash হয় (`'\'`), তবে সেটিও invalid হতো। প্রচলিত প্রশ্নে এটি `'\\'` (valid) এবং ঘ `'/n'` (invalid)। তাই ঘ-ই উত্তর। এছাড়া GCC `'/n'`-কে warning সহ int হিসেবে মেনে নেয় (implementation-defined), কিন্তু পরীক্ষার দৃষ্টিতে এটি invalid।

**ভুল অপশন:** ক, গ ও (প্রচলিত পাঠে) খ — সবগুলো বৈধ।

---

### ৪. What is the maximum number of parentheses on the stack at any one time when a balancing algorithm analyzes `(()(())(()))`?

- ক. 1
- খ. 2
- **গ. 3** ✅
- ঘ. 4

**সমাধান:**

- `(` → stack = 1
- `(` → stack = 2
- `)` → stack = 1
- `(` → stack = 2
- `(` → stack = 3
- `)` → stack = 2
- `)` → stack = 1
- `(` → stack = 2
- `(` → stack = 3
- `)` → stack = 2
- `)` → stack = 1
- `)` → stack = 0
- সর্বোচ্চ গভীরতা = **3**

**যাচাই:** সর্বোচ্চ nesting depth = 3 ✔

⚠️ **নোট:** স্ক্যানে বন্ধনীর স্ট্রিং স্পষ্ট নয়। উত্তর = সর্বোচ্চ nesting depth। আপনার মূল পরীক্ষার স্ট্রিংয়ে depth আলাদা হলে সেই অনুযায়ী মিলিয়ে নিন।

---

### ৫. What is the output? `const int x = 5; const int *p = &x; printf("%d", ++(*p));`

- ক. 5
- খ. 6
- **গ. Compiler error** ✅
- ঘ. Unexpected result

**ব্যাখ্যা:** `const int *p` মানে "const int-এর দিকে নির্দেশক পয়েন্টার", অর্থাৎ `*p`-এর মান পয়েন্টার দিয়ে পরিবর্তন করা যায় না। `++(*p)` মান বদলানোর চেষ্টা, তাই "increment of read-only location" compile error।

**ভুল অপশন:** ক, খ — প্রোগ্রাম compile-ই হয় না, তাই কোনো আউটপুট নেই।

---

### ৬. Evaluate the postfix expression: `6 9 2 + * 12 3 / -`

- ক. 66
- খ. 83
- **গ. 62** ✅
- ঘ. None of these

**সমাধান:**

- `6` push → [6]
- `9` push → [6, 9]
- `2` push → [6, 9, 2]
- `+` → 9 + 2 = 11 → [6, 11]
- `*` → 6 × 11 = 66 → [66]
- `12` push → [66, 12]
- `3` push → [66, 12, 3]
- `/` → 12 ÷ 3 = 4 → [66, 4]
- `-` → 66 − 4 = 62

**যাচাই:** ইনফিক্স রূপ `6 * (9 + 2) - 12 / 3 = 66 - 4 = 62` ✔

**ভুল অপশন:** 66 হলো `-` প্রয়োগের আগের মান।

---

### ৭. What does this fragment print? `int k = -7; printf("%d", 0 < !k);`

- ক. An unpredictable value
- খ. It is illegal
- গ. A non-zero value
- **ঘ. 0** ✅

**সমাধান:**

- `k = -7` (নন-জিরো, সত্য)
- `!k = 0`
- `0 < 0` → মিথ্যা → `0`

**যাচাই:** `!` (logical NOT) নন-জিরো মানকে `0` করে। `0 < 0` মিথ্যা, তাই আউটপুট `0` ✔

---

### ৮. What is the prefix form of `[a + (b − c)] * [(d − e) / (f + g − h)]`?

- **ক. `* + a - b c / - d e - + f g h`** ✅
- খ. `* + a - b c / - d e + - f g h`
- গ. `* + a - b c / - e d + - f g h`
- ঘ. `* + a b - c / - e d + - f g h`

**সমাধান:**

- `b − c` → `- b c`
- `a + (b − c)` → `+ a - b c`
- `d − e` → `- d e`
- `f + g − h` (বাম-সংযোগী) = `(f + g) − h` → `+ f g` → `- + f g h`
- `(d − e) / (...)` → `/ - d e - + f g h`
- সম্পূর্ণ গুণ → `* + a - b c / - d e - + f g h`

**যাচাই:** postfix দিয়ে মিলিয়ে: operator সবসময় তার operand-দ্বয়ের আগে এসেছে ✔

**ভুল অপশন:**

- খ: `f + g − h`-কে `f + (g − h)` ধরেছে (অ্যাসোসিয়েটিভিটি ভুল)।
- গ ও ঘ: `d − e`-কে `e − d` করেছে (অপারেন্ডের ক্রম উল্টো)।

---

### ৯. What is the output? (Assume 4-byte int and 8-byte double) `printf("%d ", sizeof(2.5)); printf("%d ", sizeof(2)); printf("%d", sizeof('A'));`

- **ক. 8 4 1** ✅ ⚠️
- খ. 4 4 1
- গ. 8 4 2
- ঘ. 4 4 2

**ব্যাখ্যা:**

- `2.5` একটি double ধ্রুবক → `sizeof = 8`
- `2` একটি int ধ্রুবক → `sizeof = 4`
- `'A'` — **C ভাষায়** character constant-এর টাইপ `int`, তাই `sizeof('A') = 4`। **C++-এ** এর টাইপ `char`, তাই `1`।

⚠️ **নোট:** C ভাষার কঠোর নিয়মে সঠিক আউটপুট `8 4 4`, যা কোনো অপশনেই নেই। অপশনগুলোর মধ্যে একমাত্র যুক্তিসংগত (C++ আচরণ অনুযায়ী) হলো ক `8 4 1`, তাই এটিকে চিহ্নিত করা হয়েছে। প্রশ্নটি আসলে ত্রুটিপূর্ণ; কঠোরভাবে C ধরলে কোনো অপশনই সঠিক নয়।

**ভুল অপশন:** খ ও ঘ-তে `sizeof(2.5)` = 4 ধরা হয়েছে (ভুল, double = 8)। গ ও ঘ-তে `sizeof('A')` = 2 (কোনো কম্পাইলারেই নয়)।

---

### ১০. The following operations are performed on an empty stack: PUSH(10), PUSH(20), POP, PUSH(10), PUSH(20), POP, POP, POP, PUSH(20), POP. What is the sequence of popped values?

- ক. 20, 10, 20, 10, 20
- খ. 10, 20, 10, 10, 20
- গ. 10, 20, 20, 10, 20
- **ঘ. None of these** ✅

**সমাধান:**

- PUSH(10) → [10]
- PUSH(20) → [10, 20]
- POP → **20** → [10]
- PUSH(10) → [10, 10]
- PUSH(20) → [10, 10, 20]
- POP → **20** → [10, 10]
- POP → **10** → [10]
- POP → **10** → []
- PUSH(20) → [20]
- POP → **20**
- ক্রম = **20, 20, 10, 10, 20**

**যাচাই:** মোট ৫টি POP, ৫টি মান ✔। এই ক্রম কোনো অপশনের সাথে মেলে না।

**ভুল অপশন:** ক, খ, গ — তিনটির কোনোটিই `20, 20, 10, 10, 20` নয়।

---

### ১১. What is the output? `int main() { static int var = 4; printf("%d", var--); if (var) main(); }`

- ক. 4444... forever
- **খ. 4321** ✅
- গ. Compiler error
- ঘ. Linker error

**ব্যাখ্যা:** `static` ভ্যারিয়েবল একবারই ইনিশিয়ালাইজ হয় এবং ফাংশন কলের মধ্যে তার মান অক্ষুণ্ণ থাকে। প্রতিবার `main()` রিকার্সিভ কলে `var` আগের মান ধরে রাখে।

**সমাধান:**

- কল ১: `var = 4` → print 4 → `var = 3` → `if (3)` সত্য → কল
- কল ২: print 3 → `var = 2` → কল
- কল ৩: print 2 → `var = 1` → কল
- কল ৪: print 1 → `var = 0` → `if (0)` মিথ্যা → থামে
- আউটপুট: `4321`

**ভুল অপশন:** ক হতো যদি `var` সাধারণ লোকাল (auto) হতো। C-তে `main()` রিকার্সিভভাবে কল করা বৈধ।

---

### ১২. Assume `+`, `-` and `*` are left-associative and `^` is right-associative, with precedence `^ > * > + = -`. What is the postfix form of `a + b * c - d ^ e ^ f`?

- ক. `ab+c*def^^-`
- খ. `abc*+de^f^-`
- **গ. `abc*+def^^-`** ✅
- ঘ. `abc*def^^-+`

**সমাধান:**

- `b * c` → `bc*`
- `a + (b*c)` → `abc*+`
- `e ^ f` (ডান-সংযোগী, আগে) → `ef^`
- `d ^ (e ^ f)` → `def^^`
- `(a + b*c) - (d^e^f)` → `abc*+` `def^^` `-`
- ফলাফল: `abc*+def^^-`

**যাচাই:** `^` ডান-সংযোগী বলে `d^e^f = d^(e^f)`, postfix-এ `def^^` ✔

**ভুল অপশন:**

- ক: `a + b`-কে আগে ধরেছে (precedence ভুল)।
- খ: `^`-কে বাম-সংযোগী ধরেছে (`(d^e)^f`)।
- ঘ: `-` ও `+`-এর ক্রম ভুল, অপারেটরের অবস্থান ভুল।

---

### ১৩. What is the result? (`i` is not defined anywhere in the program) `int main() { extern int i; i = 10; printf("%d", i); }`

- ক. 10
- খ. 0
- গ. Compiler error
- **ঘ. Linker error** ✅

**ব্যাখ্যা:** `extern int i;` শুধু ঘোষণা (declaration), কম্পাইলারকে জানায় `i` অন্য কোথাও সংজ্ঞায়িত। কম্পাইলার এতে খুশি, কিন্তু linking-এর সময় `i`-এর কোনো definition না পেলে "undefined reference to `i`" — **Linker error**।

**ভুল অপশন:** গ — Syntax/semantic সঠিক, কম্পাইলার ত্রুটি দেয় না।

---

### ১৪. What is the postfix form of `A + B * (C + D) / F + D * E`?

- ক. `AB+CD+*F/D+E*`
- **খ. `ABCD+*F/+DE*+`** ✅
- গ. `A*B+CD/F*DE++`
- ঘ. `A+*BCD/F*DE++`

**সমাধান:**

- `C + D` → `CD+`
- `B * (C+D)` → `BCD+*`
- `/ F` → `BCD+*F/`
- `A + (...)` → `ABCD+*F/+`
- `D * E` → `DE*`
- যোগ করে → `ABCD+*F/+DE*+`

**যাচাই:** মান বসিয়ে (A=1, B=2, C=3, D=4, F=2, E=5): ইনফিক্স = 1 + 2×7/2 + 20 = 1 + 7 + 20 = 28। postfix: `1 2 3 4 + * 2 / + 4 5 * +` → 3+4=7, 2×7=14, 14/2=7, 1+7=8, 4×5=20, 8+20=28 ✔

**ভুল অপশন:** ক, গ, ঘ — অপারেটর-অপারেন্ডের ক্রম পূর্বাধিকারের সাথে মেলে না।

---

### ১৫. What is the output? `int i = 2; printf("%d %d", ++i, ++i);`

- ক. 3 4
- খ. 4 3
- **গ. Output may vary from compiler to compiler** ✅
- ঘ. 4 4

**ব্যাখ্যা:** C-তে ফাংশনের আর্গুমেন্ট মূল্যায়নের ক্রম **unspecified**। তদুপরি একই ভ্যারিয়েবলকে sequence point ছাড়া দুবার পরিবর্তন করা undefined behaviour। তাই কম্পাইলারভেদে `3 4`, `4 3` বা `4 4` আসতে পারে।

⚠️ **নোট:** সঠিক উত্তর গ, কারণ এটি নির্দিষ্ট কোনো মান নয়, আচরণ সম্পর্কে সত্য কথা। (GCC সাধারণত ডান থেকে বামে মূল্যায়ন করে `4 4` দেয়, তবু নিশ্চয়তা নেই।)

---

### ১৬. Which of the following is essential for converting an infix expression to postfix form efficiently?

- **ক. An operator stack** ✅
- খ. An operand stack
- গ. Both an operator stack and an operand stack
- ঘ. A parse tree

**ব্যাখ্যা:** Infix → postfix রূপান্তরে অপারেন্ড সরাসরি আউটপুটে যায়; শুধু অপারেটরগুলো precedence/associativity অনুযায়ী অপেক্ষায় রাখতে **operator stack** লাগে (shunting-yard অ্যালগরিদম)। Operand stack লাগে postfix **মূল্যায়নে**, রূপান্তরে নয়।

**ভুল অপশন:** খ ও গ — operand stack রূপান্তরের জন্য অপ্রয়োজনীয়। ঘ — parse tree দিয়েও করা যায়, তবে "efficiently" ও "essential" হিসেবে stack-ই মানদণ্ড।

---

### ১৭. By default, a real (floating-point) constant such as 3.14 in C is treated as

- ক. float
- **খ. double** ✅
- গ. long double
- ঘ. Depends on the memory model

**ব্যাখ্যা:** C-তে suffix ছাড়া floating ধ্রুবক ডিফল্টভাবে `double`। float চাইলে `3.14f`, long double চাইলে `3.14L` লিখতে হয়।

---

### ১৮. An unordered list is used as a priority queue with n nodes. How many nodes must be examined for an insertion and for a deletion?

- ক. One node, n/2 nodes
- খ. n nodes, n nodes
- **গ. One node, n nodes** ✅
- ঘ. n/2 nodes, n/2 nodes

**ব্যাখ্যা:**

- **Insertion:** unordered বলে যেকোনো প্রান্তে (যেমন head-এ) বসালেই চলে, মাত্র **১টি** node-এ কাজ হয়, O(1)।
- **Deletion:** সর্বোচ্চ/সর্বনিম্ন অগ্রাধিকারের উপাদান খুঁজে বের করতে **সব n টি** node দেখতে হয়, O(n)।

---

### ১৯. What is the output? `int i = -1, j = -1, k = 0, l = 2, m; m = (i++ && j++ && k++) || l++; printf("%d %d %d %d %d", i, j, k, l, m);`

- **ক. 0 0 1 3 1** ✅
- খ. 0 0 1 2 1
- গ. Compiler error
- ঘ. Unexpected result

**সমাধান:**

- `i++` → মান `-1` (সত্য), পরে `i = 0`
- `j++` → মান `-1` (সত্য), পরে `j = 0`
- `k++` → মান `0` (মিথ্যা), পরে `k = 1`
- `(সত্য && সত্য && মিথ্যা)` = `0`
- `0 || l++` → `l++` মান `2` (সত্য), পরে `l = 3`
- `m = 1`
- আউটপুট: `0 0 1 3 1`

**যাচাই:** `&&`-এর বাম থেকে ডানে মূল্যায়নে সবগুলো পরিবর্তন ঘটেছে (কোনো short-circuit হয়নি, কারণ আগের দুটি সত্য ছিল) ✔

**ভুল অপশন:** খ-তে `l = 2` — কিন্তু `||`-এর ডান পাশ মূল্যায়ন হয়েছে বলে `l = 3`।

---

### ২০. Which data structure is used to traverse a graph by breadth-first search (BFS)?

- ক. Stack
- খ. Set
- গ. List
- **ঘ. Queue** ✅

**ব্যাখ্যা:** BFS স্তর-ভিত্তিক (level order) ভ্রমণ করে; FIFO ক্রম বজায় রাখতে **Queue** ব্যবহৃত হয়। DFS-এ Stack (বা recursion) ব্যবহৃত হয়।

---

### ২১. What is the output? `for (i = 1; i <= 10; ++i) { if (i == 3) continue; if (i == 7) break; printf("%d ", i); }`

- **ক. 1 2 4 5 6** ✅
- খ. Nothing is printed
- গ. 1 2 3 4 5 6
- ঘ. Unexpected result

**সমাধান:**

- i=1 → print 1
- i=2 → print 2
- i=3 → `continue`, print হয় না
- i=4 → print 4
- i=5 → print 5
- i=6 → print 6
- i=7 → `break`, লুপ শেষ
- আউটপুট: `1 2 4 5 6`

**যাচাই:** ৩ বাদ (continue), ৭-এ break ✔

---

### ২২. What is true after `free(P)` is called?

- ক. The pointer variable P is deleted and can no longer be used
- **খ. The address P holds is unchanged, but the data at that address is now undefined** ✅
- গ. P is automatically set to NULL
- ঘ. None of the above

**ব্যাখ্যা:** `free(P)` heap-মেমরি ফেরত দেয়, কিন্তু পয়েন্টার ভ্যারিয়েবল `P` ও তার মান (ঠিকানা) বদলায় না। সেই ঠিকানায় আর বৈধ ডেটা নেই (dangling pointer)। তাই `P = NULL;` নিজে লেখা ভালো অভ্যাস।

**ভুল অপশন:**

- ক: `P` ভ্যারিয়েবল থেকে যায়, তাতে নতুন ঠিকানা বসানো যায়।
- গ: `free` পয়েন্টারকে স্বয়ংক্রিয়ভাবে NULL করে না।

---

### ২৩. What does `printf("%d", 10 ? (0 ? 5 : 11) : 12);` print?

- ক. 10
- খ. 0
- গ. 12
- **ঘ. 11** ✅

**সমাধান:**

- শর্ত `10` নন-জিরো → সত্য → প্রথম শাখা `(0 ? 5 : 11)` নেওয়া হয়
- ভেতরে শর্ত `0` মিথ্যা → `11`
- ফলাফল `11`

---

### ২৪. Where does this function insert the new node in a linked list? `void insert(struct node **q, int num) { struct node *temp; temp = malloc(sizeof(struct node)); temp->data = num; temp->link = *q; *q = temp; }`

- **ক. At the beginning** ✅
- খ. At the end
- গ. In the middle
- ঘ. None of these

**ব্যাখ্যা:** নতুন node-এর `link` পুরোনো head (`*q`) কে নির্দেশ করে, তারপর `*q = temp` দিয়ে head নতুন node হয়ে যায়। অর্থাৎ তালিকার **শুরুতে** সংযোজন।

---

### ২৫. In what order are the functions called? `a = (f1(23, 14) * f2(12/4)) + f3();`

- ক. f1, f2, f3
- খ. f3, f2, f1
- **গ. The order may vary from compiler to compiler** ✅
- ঘ. None of the above

**ব্যাখ্যা:** C স্ট্যান্ডার্ড অনুযায়ী `*`, `+`-এর operand-গুলোর মূল্যায়নের ক্রম **unspecified**। precedence শুধু বলে কোন operand কোন অপারেটরের, কখন কোন ফাংশন চলবে তা নয়। তাই f1, f2, f3-এর কল-ক্রম কম্পাইলার-নির্ভর।

---

### ২৬. What is the minimum height of a binary search tree with 16 nodes? (Height counted in edges, root at height 0.)

- ক. 16
- **খ. 4** ✅
- গ. 3
- ঘ. None of these

**সমাধান:**

- Height h-তে সর্বোচ্চ node = 2^(h+1) − 1
- h = 3 → 2⁴ − 1 = 15 node (১৬টির জন্য অপর্যাপ্ত)
- h = 4 → 2⁵ − 1 = 31 ≥ 16 ✔
- ন্যূনতম height = **4** (edge হিসেবে)

**যাচাই:** ১৫টি node ৩ height-এ পূর্ণ হয়ে যায়; ১৬তম node-কে লেভেল ৪-এ যেতে হয় ✔

**ভুল অপশন:** গ (3) — 15 node ধারণ করে, 16 নয়। ক (16) — সবচেয়ে খারাপ (skewed) অবস্থায় height 15।

---

### ২৭. The program is run as: `myprog friday tuesday sunday`. What is printed? `int main(int argc, char *argv[]) { printf("%c", **++argv); }`

- ক. m
- **খ. f** ✅
- গ. myprog
- ঘ. friday

**সমাধান:**

- `argv[0] = "myprog"`, `argv[1] = "friday"`, `argv[2] = "tuesday"`, `argv[3] = "sunday"`
- `++argv` → `argv` এখন `argv[1]`-কে নির্দেশ করে
- `*++argv` → `"friday"` (char\*)
- `**++argv` → `'f'` (প্রথম অক্ষর)
- `%c` দিয়ে print → `f`

**ভুল অপশন:** গ ও ঘ-এ `%c` দিয়ে পুরো স্ট্রিং আসে না। ক হতো যদি `**argv` হতো।

---

### ২৮. Which of the following is the max-heap property, where A is the heap array and i is an index?

- ক. A[parent(i)] ≤ A[i]
- খ. A[parent(i)] < A[i]
- **গ. A[parent(i)] ≥ A[i]** ✅
- ঘ. A[parent(i)] > A[i]

**ব্যাখ্যা:** Max-heap-এ প্রতিটি node-এর মান তার সন্তানের মানের **সমান বা বড়**, অর্থাৎ `A[parent(i)] ≥ A[i]`। সমান মান থাকতে পারে বলে `≥` সঠিক (CLRS-এর সংজ্ঞাও তাই)।

**ভুল অপশন:**

- ক, খ: এগুলো min-heap-এর (উল্টো) শর্ত।
- ঘ: কঠোর `>` ডুপ্লিকেট মান নিষিদ্ধ করে, যা heap সংজ্ঞায় নেই।

---

### ২৯. What is the value of j when the loop terminates? `i = 6720; j = 4; while ((i % j) == 0) { i = i / j; j = j + 1; }`

- ক. 4
- খ. 8
- **গ. 9** ✅
- ঘ. 6720

**সমাধান:**

- i=6720, j=4: 6720 % 4 = 0 → i = 1680, j = 5
- 1680 % 5 = 0 → i = 336, j = 6
- 336 % 6 = 0 → i = 56, j = 7
- 56 % 7 = 0 → i = 8, j = 8
- 8 % 8 = 0 → i = 1, j = 9
- 1 % 9 = 1 ≠ 0 → লুপ বন্ধ
- j = **9**

**যাচাই:** 6720 = 4 × 5 × 6 × 7 × 8 = 6720 ✔ (গুণফল মিলেছে, শেষ i = 1)

---

### ৩০. A heap is a

- **ক. Complete binary tree** ✅
- খ. Full binary tree
- গ. Strictly binary tree
- ঘ. B-tree

**ব্যাখ্যা:** Heap একটি **complete binary tree** (সর্বশেষ লেভেল বাদে সব লেভেল পূর্ণ, শেষ লেভেল বাম থেকে ভরা) যা heap property মেনে চলে।

**ভুল অপশন:** খ/গ — full বা strictly binary tree-তে প্রতিটি node-এর ০ বা ২ সন্তান থাকতে হয়, heap-এ তা বাধ্যতামূলক নয় (যেমন ২ node-এর heap)। ঘ — B-tree সম্পূর্ণ ভিন্ন কাঠামো।

---

### ৩১. If a = 9, b = 5 and c = 3, the expression `(a - a / b * b % c) > a % b % c` evaluates to

- **ক. true** ✅
- খ. false
- গ. invalid
- ঘ. 0

**সমাধান:**

- `/`, `*`, `%` সমান precedence, বাম থেকে ডানে।
- বাম পাশ: `a / b` = 9 / 5 = 1
- `1 * b` = 1 × 5 = 5
- `5 % c` = 5 % 3 = 2
- `a − 2` = 9 − 2 = 7
- ডান পাশ: `a % b` = 9 % 5 = 4
- `4 % c` = 4 % 3 = 1
- `7 > 1` → সত্য

**যাচাই:** দুই পাশ আলাদা করে মিলিয়ে নেওয়া হয়েছে: 7 > 1 ✔ (C-তে ফল `1`, অর্থাৎ true)

**ভুল অপশন:** ঘ — C-তে মান `1` আসে, `0` নয়।

---

### ৩২. What is the worst-case time complexity of inserting a new element into a heap of n elements?

- ক. Θ(n)
- **খ. Θ(log n)** ✅
- গ. Θ(n log n)
- ঘ. Θ(n²)

**ব্যাখ্যা:** নতুন উপাদান শেষে বসিয়ে ওপরের দিকে sift-up (heapify-up) করা হয়। Heap-এর উচ্চতা ⌊log₂ n⌋, তাই সর্বোচ্চ log n ধাপ → **Θ(log n)**।

**ভুল অপশন:** গ — এটি n টি উপাদান একটি একটি করে বসানোর মোট খরচ (build-heap নয়, সেটি O(n))।

---

### ৩৩. Given `int *A[10], B[10][10];` which of these can be used on the left-hand side of an assignment without a compile-time error? 1. `A[2]` 2. `A[2][3]` 3. `B[1]` 4. `B[2][3]`

- **ক. 1, 2 and 4** ✅
- খ. 2, 3 and 4
- গ. 2 and 4
- ঘ. Only 4

**ব্যাখ্যা:**

- `A` হলো ১০টি `int*`-এর অ্যারে। `A[2]` একটি পয়েন্টার-lvalue → বৈধ (১)।
- `A[2][3]` = `*(A[2] + 3)` একটি int-lvalue → কম্পাইল-টাইমে বৈধ (রান-টাইমে `A[2]` অনির্ধারিত হলে সমস্যা, কিন্তু প্রশ্ন compile error নিয়ে) (২)।
- `B[1]` একটি পুরো `int[10]` অ্যারে। অ্যারে modifiable lvalue নয়, তাই এতে assign করা যায় না (৩ বাদ)।
- `B[2][3]` একটি int-lvalue → বৈধ (৪)।

**ভুল অপশন:** খ ও গ-তে `B[1]`-কে বৈধ বা `A[2]`-কে অবৈধ ধরা হয়েছে। ঘ-তে শুধু ৪ নেওয়ায় ১ ও ২ বাদ পড়েছে।

---

### ৩৪. A binary tree is stored in an array with 1-based indexing. Where is the right child of the node at position 10?

- ক. 9
- **খ. 21** ✅
- গ. 11
- ঘ. 20

**সমাধান:**

- 1-based সূত্র: বাম সন্তান = 2i, ডান সন্তান = 2i + 1
- i = 10 → ডান সন্তান = 2 × 10 + 1 = **21**

**যাচাই:** বাম সন্তান = 20, তার পরেরটি ডান = 21 ✔; পিতা = ⌊21/2⌋ = 10 ✔

**ভুল অপশন:** ঘ (20) হলো **বাম** সন্তান। ক (9) ও গ (11) সন্তান নয় (11 নোড ১০-এর পরের ভাইবোন-স্তরের)।

---

### ৩৫. You want to exchange the values of x and y using this function: `void swap(int a, int b) { int temp; temp = a; a = b; b = temp; }`

- ক. Call `swap(x, y)`
- খ. Call `swap(&x, &y)`
- গ. `swap(x, y)` cannot be used as it does not return any value
- **ঘ. `swap(x, y)` cannot be used as the parameters are passed by value** ✅

**ব্যাখ্যা:** C-তে আর্গুমেন্ট **call by value**। `a` ও `b` আসল `x`, `y`-এর কপি; ফাংশনের ভেতরে অদলবদল হলেও `x`, `y` বদলায় না। অদলবদল করতে পয়েন্টার (`int *a, int *b`) লাগে।

**ভুল অপশন:**

- ক: কল করলে কোনো পরিবর্তন হয় না।
- খ: ফাংশনটি `int` নেয়, `int*` নয় — টাইপ অমিল (warning/error)।
- গ: return-এর অভাব সমস্যা নয়; `void` ফাংশন দিয়েও swap সম্ভব (পয়েন্টারসহ)।

---

### ৩৬. Which is the odd one out?

- ক. Prim's minimum spanning tree algorithm
- খ. Kruskal's minimum spanning tree algorithm
- **গ. Floyd–Warshall all-pairs shortest path algorithm** ✅
- ঘ. Dijkstra's single-source shortest path algorithm

**ব্যাখ্যা:** Prim, Kruskal ও Dijkstra — তিনটিই **Greedy** পদ্ধতি। Floyd–Warshall **Dynamic Programming** ভিত্তিক। তাই এটিই আলাদা।

⚠️ **নোট:** "odd one out"-এর আরেকটি দৃষ্টিকোণ হতে পারে (MST বনাম shortest path, বা single-source বনাম all-pairs)। সেই হিসেবে প্রশ্নটি দ্ব্যর্থক। তবে সব ক্ষেত্রেই Floyd–Warshall (all-pairs + DP) সবচেয়ে বেশি আলাদা, তাই গ-ই সবচেয়ে যুক্তিসংগত উত্তর।

---

### ৩৭. What does this loop output? `for (putchar('c'); putchar('a'); putchar('r')) putchar('t');`

- ক. A syntax error
- খ. cartrt
- গ. catrat
- **ঘ. catratratrat... (forever)** ✅

**সমাধান:**

- init: `putchar('c')` → `c`
- condition: `putchar('a')` → `a` ছাপে, ফেরত দেয় `'a'` (97, নন-জিরো = সত্য)
- body: `putchar('t')` → `t`
- update: `putchar('r')` → `r`
- আবার condition: `a` → body `t` → update `r` ...
- আউটপুট: `c` + (`a t r`)ᴺ = `catratratrat...`

**যাচাই:** `putchar` সফল হলে লিখিত অক্ষর ফেরত দেয়, তা কখনো `0` নয়, তাই লুপ অসীম ✔

---

### ৩৮. Searching a binary search tree takes O(log n) time in the best case. What is the worst case?

- ক. O(1)
- খ. O(n log n)
- **গ. O(n)** ✅
- ঘ. O(n²)

**ব্যাখ্যা:** BST ভারসাম্যহীন (যেমন ক্রমানুসারে ঢোকানো, skewed/linked-list আকৃতি) হলে উচ্চতা n−1 হয়, তখন খোঁজার জন্য সর্বোচ্চ **O(n)** ধাপ লাগে।

---

### ৩৯. What does this print? `int i = 1234; printf("%d %2d %4d", i, i, i);`

- **ক. 1234 1234 1234** ✅
- খ. 1 2 1234
- গ. 12 12 12
- ঘ. 1234

**ব্যাখ্যা:** `%2d`, `%4d`-এর সংখ্যা **ন্যূনতম field width**। মান যদি প্রস্থের চেয়ে বড় হয়, সংখ্যা কাটা পড়ে না, পুরোটাই ছাপা হয়। `1234` চার অঙ্কের, তাই তিনবারই `1234`, মাঝে একটি করে স্পেস।

**ভুল অপশন:** খ ও গ — width কখনো সংখ্যা ছেঁটে দেয় না।

---

### ৪০. What is the time complexity of depth-first search (DFS) on a graph stored as an adjacency list? (V = number of vertices, E = number of edges)

- ক. O(V)
- **খ. O(V + E)** ✅
- গ. O(E)
- ঘ. O(V × E)

**ব্যাখ্যা:** প্রতিটি vertex একবার দেখা হয় (O(V)), আর প্রতিটি edge বড়জোর একবার (undirected-এ দুবার) পরীক্ষা করা হয় (O(E))। মোট **O(V + E)**। (Adjacency matrix হলে O(V²))

**ভুল অপশন:** ক ও গ — দুটির কোনো একটি বাদ পড়ে। ঘ — অতিরিক্ত বড় (loose) সীমা।

---

### ৪১. What is printed? `int a = 4, b = 2; printf("%d", a+++b);`

- ক. Syntax error
- **খ. 6** ✅
- গ. 7
- ঘ. 8

**সমাধান:**

- Lexer "maximal munch" নিয়মে `a+++b` কে ভাঙে: `a` `++` `+` `b`
- অর্থাৎ `(a++) + b`
- `a++` এর মান = 4 (পরে a = 5)
- 4 + 2 = **6**

**যাচাই:** a++ post-increment, তাই বর্তমান মান 4 ব্যবহৃত ✔

**ভুল অপশন:** গ (7) হতো `++a + b` বা `a + ++b` হলে।

---

### ৪২. You have coins of denominations 1, 3 and 4. A greedy algorithm always picks the largest coin that is not greater than the remaining sum. For which sum does the greedy algorithm give an optimal answer?

- ক. 10
- খ. 6
- গ. 14
- **ঘ. 100** ✅

**সমাধান:**

- **৬:** greedy = 4+1+1 (৩টি); optimal = 3+3 (২টি) → ❌
- **১০:** greedy = 4+4+1+1 (৪টি); optimal = 4+3+3 (৩টি) → ❌
- **১৪:** greedy = 4+4+4+1+1 (৫টি); optimal = 4+4+3+3 (৪টি) → ❌
- **১০০:** greedy = 4 × 25 (২৫টি); কম হতে পারে না, কারণ সর্বোচ্চ মুদ্রা 4, তাই ন্যূনতম ⌈100/4⌉ = 25 → ✅

**যাচাই:** ১০০ = ৪ × ২৫ সম্পূর্ণ বিভাজ্য, সবচেয়ে বড় মুদ্রায় নিঃশেষ হয় বলে এটি অপ্টিমাল ✔

⚠️ **নোট:** স্ক্যানে তৃতীয় অপশনের মান আংশিক কাটা; "14" ধরা হয়েছে। অন্য কোনো মান হলেও ১০০-ই নিশ্চিতভাবে অপ্টিমাল, কারণ উপরের যুক্তি অনুযায়ী ৪-এর গুণিতক হওয়ায় এটি ন্যূনতম।

---

### ৪৩. What is the output? `int i = -3, j = 2, k = 0, m; m = ++i && j++ || ++k; printf("%d %d %d %d", i, j, k, m);`

- **ক. -2 3 0 1** ✅
- খ. -3 3 0 1
- গ. -2 3 1 1
- ঘ. -3 3 1 1

**সমাধান:**

- `++i` → i = −2, মান −2 (নন-জিরো = সত্য)
- `&& j++` → j-এর মান 2 (সত্য), পরে j = 3
- `(সত্য && সত্য)` = 1
- `1 || ++k` → বাম পাশ সত্য, তাই **short-circuit**: `++k` চলে না, k = 0 থাকে
- m = 1
- আউটপুট: `-2 3 0 1`

**যাচাই:** i বদলেছে (−3 → −2), j বদলেছে (2 → 3), k অপরিবর্তিত (0), m = 1 ✔

⚠️ **নোট:** স্ক্যানে ক অপশনের দ্বিতীয় সংখ্যাটি `2` দেখাচ্ছে বলে পড়া যায়। সঠিক গণনা `-2 3 0 1`; অপশনগুলো i ও k-এর মানে আলাদা, তাই যে অপশনে `i=-2, k=0` আছে (ক) সেটিই উত্তর।

**ভুল অপশন:** খ ও ঘ-তে i = −3 (অর্থাৎ pre-increment হয়নি ধরা)। গ ও ঘ-তে k = 1 (short-circuit উপেক্ষা)।

---

### ৪৪. Dijkstra's algorithm is a prime example of

- ক. Dynamic programming
- খ. Backtracking
- গ. Branch and bound
- **ঘ. Greedy algorithm** ✅

**ব্যাখ্যা:** Dijkstra প্রতিধাপে এখনো-অনিশ্চিত শীর্ষগুলোর মধ্যে সবচেয়ে কম দূরত্বের শীর্ষটি বেছে নেয় এবং আর ফিরে দেখে না — এটি **Greedy** কৌশল (ঋণাত্মক edge না থাকলে সঠিক)।

---

### ৪৫. What is the output? `int a[5] = {2, 3}; printf("%d %d %d", a[2], a[3], a[4]);`

- ক. Garbage values
- খ. 2 3 3
- গ. 3 2 2
- **ঘ. 0 0 0** ✅

**ব্যাখ্যা:** অ্যারের আংশিক initializer দিলে বাকি উপাদানগুলো স্বয়ংক্রিয়ভাবে `0` হয়। `a = {2, 3, 0, 0, 0}`, তাই `a[2], a[3], a[4]` সবই `0`।

**ভুল অপশন:** ক — শুধু initializer ছাড়া লোকাল অ্যারেতে garbage থাকে।

---

### ৪৬. A binary tree is stored in an array X with 1-based indexing: the root is at X[1], and for a node at X[i] the left child is at X[2i] and the right child at X[2i + 1]. To be able to store any binary tree with n vertices, the minimum size of X must be

- ক. log₂ n
- খ. n
- গ. 2n + 1
- **ঘ. 2ⁿ − 1** ✅

**সমাধান:**

- সবচেয়ে খারাপ অবস্থা: প্রতিটি node কেবল ডান সন্তান (right-skewed chain)
- root → index 1
- তার ডান সন্তান → 2×1+1 = 3
- তার ডান → 2×3+1 = 7
- তার ডান → 15 ...
- k-তম node-এর index = 2ᵏ − 1
- n-তম node-এর index = **2ⁿ − 1**

**যাচাই:** n = 3 হলে index 1, 3, 7 → ন্যূনতম size = 7 = 2³ − 1 ✔

**ভুল অপশন:** ক, খ, গ — skewed গাছে অ্যারে সূচক সূচকীয় হারে বাড়ে, রৈখিক নয়।

---

### ৪৭. What is printed? `#define int char ... int i = 97; printf("%d", sizeof(i));`

- **ক. 1** ✅
- খ. 2
- গ. Compiler error
- ঘ. Runtime error

**ব্যাখ্যা:** প্রিপ্রসেসর `int`-কে `char` দিয়ে প্রতিস্থাপন করে, তাই `int i = 97;` হয়ে যায় `char i = 97;`। `sizeof(char)` সর্বদা **1**।

**ভুল অপশন:** খ — `sizeof(int)` 2 (পুরোনো সিস্টেমে) হতো যদি macro না থাকত। গ/ঘ — কোনো ত্রুটি হয় না।

---

### ৪৮. An element of an array X is called a leader if it is greater than all elements to its right. The best algorithm to find all leaders

- ক. Solves it in linear time using a left-to-right pass
- **খ. Solves it in linear time using a right-to-left pass** ✅
- গ. Solves it using divide and conquer in Θ(n log n) time
- ঘ. Solves it in Θ(n²) time

**ব্যাখ্যা:** ডান থেকে বামে চলে এখন পর্যন্ত দেখা সর্বোচ্চ মান `max` রাখা হয়। সর্বডানের উপাদান সবসময় leader। যেকোনো উপাদান `X[i] > max` হলে সে leader এবং `max = X[i]`। একবার পাস, **O(n)** সময়।

**ভুল অপশন:**

- ক: বাম থেকে ডানে গেলে "ডানের সবার চেয়ে বড়" যাচাই রৈখিক সময়ে সহজে হয় না।
- গ ও ঘ: ধীরগতির (অপ্টিমাল নয়)।

---

### ৪৯. What is the result? `int a[] = {1, 2, 3, 4, 5}, j, *p; for (j = 0; j < 5; j++) { printf("%d", *a); a++; } p = a; for (j = 0; j < 5; j++) { printf("%d", *p); p++; }`

- ক. 1234512345
- খ. 12345
- **গ. Compiler error** ✅
- ঘ. Memory allocation error

**ব্যাখ্যা:** অ্যারের নাম `a` একটি **non-modifiable lvalue** (ধ্রুবক ঠিকানা)। তাই `a++` অবৈধ — "lvalue required as increment operand" compile error। পয়েন্টার `p` দিয়ে `p++` করা বৈধ।

**ভুল অপশন:** ক, খ — প্রোগ্রাম compile-ই হয় না। ঘ — কোনো ডায়নামিক অ্যালোকেশন নেই।

---

### ৫০. Which of the following in-place sorting algorithms needs the minimum number of swaps?

- ক. Quick sort
- খ. Insertion sort
- গ. Heap sort
- **ঘ. Selection sort** ✅

**ব্যাখ্যা:** Selection sort প্রতিবার সর্বনিম্ন উপাদান খুঁজে একটি swap করে, তাই মোট swap সর্বোচ্চ **n − 1 (O(n))**। অন্যগুলোতে swap/shift সাধারণত O(n log n) বা O(n²)।

**ভুল অপশন:** খ — Insertion sort-এ ঘন ঘন shift/swap (সর্বোচ্চ O(n²))। ক ও গ — গড়ে O(n log n) swap।

---

### ৫১. What is the result? `struct a { int x = 5; char name[] = "GATE"; }; struct a S; printf("%d %s", S.x, S.name);`

- ক. 5 GATE
- খ. 5 garbage value
- **গ. Compiler error** ✅
- ঘ. Runtime error

**ব্যাখ্যা:** C-তে `struct` সংজ্ঞায়নের ভেতরে সদস্যকে initialize করা যায় না (`int x = 5;` অবৈধ)। এছাড়া `char name[]` আকার ছাড়া (flexible array) ও স্ট্রিং দিয়ে initialize করা যায় না। তাই **Compile error**।

**ভুল অপশন:** ক, খ — প্রোগ্রাম কম্পাইলই হয় না। (শুধু C++11-এ `int x = 5;` বৈধ, কিন্তু `name[] = "GATE"` তবুও অবৈধ)

---

### ৫২. In a binary max-heap containing n numbers, the smallest element can be found in time

- ক. Θ(1)
- খ. Θ(log n)
- **গ. Θ(n)** ✅
- ঘ. Θ(log log n)

**ব্যাখ্যা:** Max-heap-এ সবচেয়ে ছোট মান কোনো নির্দিষ্ট জায়গায় থাকে না; তা যেকোনো **leaf**-এ থাকতে পারে। প্রায় n/2 টি leaf আছে, সবগুলো পরীক্ষা করতে হয় → **Θ(n)**।

**ভুল অপশন:** ক — Θ(1) হয় সর্বোচ্চ মান (root) বের করতে।

---

### ৫৩. What is the output? `int i = 0; for (; i++; printf("%d", i)); printf("%d", i);`

- ক. 0
- খ. 01
- **গ. 1** ✅
- ঘ. 11

**সমাধান:**

- শর্ত `i++`: মান `0` (মিথ্যা), তারপর `i = 1`
- শর্ত মিথ্যা, তাই লুপের বডি/আপডেট (`printf("%d", i)`) একবারও চলে না
- লুপের পর `printf("%d", i)` → `1`
- আউটপুট: `1`

**যাচাই:** শর্ত-পরীক্ষার side-effect হিসেবে `i` 1 হয়েছে, লুপের ভেতরে কিছু ছাপা হয়নি ✔

---

### ৫৪. To run Dijkstra's shortest path algorithm on an unweighted graph in linear time, which data structure should be used?

- **ক. Queue** ✅
- খ. Stack
- গ. Heap
- ঘ. B-tree

**ব্যাখ্যা:** Unweighted গ্রাফে সব edge-এর ওজন সমান (১), তাই Dijkstra-র priority queue-এর কাজ সাধারণ **Queue (FIFO)** দিয়ে হয়ে যায়, যা আসলে **BFS**। সময় **O(V + E)** (linear)। Heap ব্যবহার করলে O((V+E) log V) হতো।

**ভুল অপশন:** খ — Stack DFS-এর জন্য, shortest path দেয় না। গ — linear নয়, log গুণক আসে। ঘ — অপ্রাসঙ্গিক।

---

### ৫৫. What is the result? `#define F(g, h) g##h  int main() { int var = 100; printf("%d", F(var, 10)); }`

- ক. 100
- খ. 10010
- গ. 100##10
- **ঘ. Compiler error** ✅

**ব্যাখ্যা:** `##` token-pasting অপারেটর। `F(var, 10)` হয়ে যায় `var10` (দুটি token জোড়া লাগে)। কিন্তু `var10` নামে কোনো ভ্যারিয়েবল ঘোষিত নেই (ঘোষিত আছে শুধু `var`), তাই "`var10` undeclared" — **Compile error**।

**ভুল অপশন:** ক — `var10`-এর বদলে `var` ছাপত না। খ ও গ — `##` গুণ/যোগ/স্ট্রিং জোড়া করে না, শুধু token জোড়ে।

---

### ৫৬. Consider this C fragment, where i, j and n are integers: `for (i = n, j = 0; i > 0; i /= 2, j += i);` Let val(j) be the value of j after the loop ends. Which is true?

- ক. val(j) = Θ(log n)
- খ. val(j) = Θ(√n)
- **গ. val(j) = Θ(n)** ✅
- ঘ. val(j) = Θ(n log n)

**সমাধান:**

- প্রতি ধাপে `i /= 2` আগে, তারপর `j += i`
- j = n/2 + n/4 + n/8 + ... (যতক্ষণ i ≥ 1)
- এটি জ্যামিতিক ধারা: j ≈ n(1/2 + 1/4 + 1/8 + ...) < n
- অর্থাৎ j ≈ n − 1 → **Θ(n)**

**যাচাই:** n = 16 → i: 8, 4, 2, 1, 0 → j = 8+4+2+1 = 15 = n − 1 ✔

**ভুল অপশন:** ক — লুপ ঘোরে log n বার, কিন্তু প্রতিবার যোগ হচ্ছে বড় মান, শুধু ধাপ সংখ্যা নয়। খ, ঘ — ধারার যোগফল n-এর বেশি হয় না।

---

### ৫৭. What is the result? `int i = 1, j = 2; switch (i) { case i: printf("GOOD"); break; case j: printf("BAD"); break; }`

- ক. GOOD
- খ. GOODBAD
- **গ. Compiler error** ✅
- ঘ. Runtime error

**ব্যাখ্যা:** C-তে `case` লেবেল অবশ্যই **compile-time constant expression** হতে হয়। `i` ও `j` ভ্যারিয়েবল, তাই `case i:` ও `case j:` অবৈধ — "case label does not reduce to an integer constant"।

**ভুল অপশন:** ক — ভ্যারিয়েবল দিয়ে case হয় না, তাই চলার সুযোগই নেই। খ — `break` আছে, তবু কম্পাইল হয় না।

---

### ৫৮. How many different binary trees can be formed with 3 unlabelled nodes?

- ক. 1
- **খ. 5** ✅
- গ. 4
- ঘ. 3

**সমাধান:**

- n টি unlabelled node দিয়ে গঠিত binary tree-র সংখ্যা = Catalan সংখ্যা Cₙ = (2n)! / ((n+1)! · n!)
- C₃ = 6! / (4! · 3!)
- = 720 / (24 × 6)
- = 720 / 144 = **5**

**যাচাই:** পুনরাবৃত্তি সূত্র: C₃ = C₀C₂ + C₁C₁ + C₂C₀ = 2 + 1 + 2 = 5 ✔

**ঘটনাক্রম (গঠন):** ৫টি আকৃতি: সরলরেখা ৪টি (বাম-বাম, বাম-ডান, ডান-বাম, ডান-ডান) + একটি সম্পূর্ণ গাছ (root-এর দুই সন্তান) = ৫।

---

### ৫৯. What is the result? `int i = 5; printf("%d", i+++++i);`

- ক. 10
- খ. 11
- গ. Unexpected result
- **ঘ. Compiler error** ✅

**ব্যাখ্যা:** "Maximal munch" নিয়মে `i+++++i` ভাঙে: `i` `++` `++` `+` `i`, অর্থাৎ `((i++)++) + i`। `i++` একটি **rvalue** (অস্থায়ী মান), তার ওপর আবার `++` প্রয়োগ করা যায় না → "lvalue required as increment operand" — **Compile error**।

**ভুল অপশন:** ক, খ, গ — প্রোগ্রাম compile হয় না, তাই কোনো আউটপুট নেই। (স্পেস দিয়ে `i++ + ++i` লিখলে compile হতো, কিন্তু তখন তা undefined behaviour)

---

### ৬০. Which of the following sorting algorithms has the lowest worst-case time complexity?

- **ক. Merge sort** ✅
- খ. Bubble sort
- গ. Quick sort
- ঘ. Selection sort

**ব্যাখ্যা:**

- Merge sort: worst-case **O(n log n)**
- Bubble sort: O(n²)
- Quick sort: worst-case O(n²) (গড়ে O(n log n))
- Selection sort: O(n²)

তাই worst-case-এ সবচেয়ে কম জটিলতা Merge sort-এর।

**ভুল অপশন:** গ — গড় অবস্থায় দ্রুত হলেও worst-case-এ O(n²)।
