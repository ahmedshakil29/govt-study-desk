# BB AD(ICT) Final Exam Two — সম্পূর্ণ সমাধান (৭০টি প্রশ্ন)

## 📋 উত্তর যাচাইয়ের সারসংক্ষেপ

PDF-টি একটি লাইভ পরীক্ষার স্ক্রিনশট (Answered 0/70), তাই **PDF-এ কোনো উত্তর চিহ্নিত ছিল না**। ফলে "PDF-এর উত্তর ভুল" এমন কিছু তুলনা করার সুযোগ নেই। সব উত্তর নিজে হিসাব করে যাচাই করা হয়েছে। এই পরীক্ষায় GK/ইতিহাস/current affairs নেই, সব প্রশ্ন গণিত, C প্রোগ্রামিং, ডাটা স্ট্রাকচার, নেটওয়ার্ক, DBMS, OS ও লজিকভিত্তিক, তাই web search লাগেনি।

### PDF-এর ভুল উত্তরের তালিকা

| প্রশ্ন নং | PDF-এর উত্তর | সঠিক উত্তর | মন্তব্য |
|---|---|---|---|
| — | পাওয়া যায়নি | — | উত্তরচাবি PDF-এ নেই |

### ⚠️ যেসব প্রশ্নে ব্যাখ্যা/ধরে নেওয়া শর্তের কারণে সতর্কতা আছে

| প্রশ্ন নং | কারণ |
|---|---|
| ৫ | struct padding প্ল্যাটফর্মের alignment-এর ওপর নির্ভর করে (প্রশ্নে শর্ত দেওয়া আছে) |
| ১২ | AVL-এর height-এর সংজ্ঞা (একক নোডের height = 0) প্রশ্নেই দেওয়া আছে |
| ২০ | "approximately" — n log n মডেল ধরে হিসাব |
| ৩০ | highest normal form নির্ভর করে prime attribute-এর ওপর |
| ৩৩ | B+ tree-এর order-এর সংজ্ঞা ধরে নেওয়া হয়েছে |
| ৩৬ | লজিক্যাল (সিমান্টিক) evaluation order ধরা হয়েছে |
| ৪২ | "queueing delay" বলতে নিজের transmission সময় বাদ দেওয়া হয়েছে |
| ৫৪ | EAT সূত্রের ধরন (TLB access সব ক্ষেত্রে যোগ হয়) |
| ৬৮ | analogy-তে একাধিক সম্পর্ক ভাবা যায় |

---

### ১. What is the output of the following C code? int i; if (printf("ab") > 1) i = 7; else i = 2; printf("%d", i);

- ক. 2
- খ. ab2
- **গ. ab7** ✅
- ঘ. 7

**ব্যাখ্যা:** `printf()` ফাংশন যতগুলো অক্ষর print করে ততটি return করে। `printf("ab")` স্ক্রিনে `ab` ছাপে এবং `2` return করে। শর্ত `2 > 1` সত্য, তাই `i = 7`। এরপর `7` ছাপা হয়। মোট আউটপুট `ab7`।

**সমাধান:**
- printf("ab") → "ab" ছাপে, return মান = 2
- 2 > 1 → সত্য
- i = 7
- শেষে printf("%d", i) → 7
- আউটপুট: ab7

**যাচাই:** ছাপা অংশ "ab" + "7" = ab7 ✔

**ভুল অপশন:** `ab2` ও `2` ভুল কারণ else শাখা চলেনি। `7` ভুল কারণ আগে `ab` ছাপা হয়ে গেছে।

---

### ২. The statement printf("%d", 0 ? 5 : 3 ? 9 : 1); prints

- ক. 1
- খ. 3
- **গ. 9** ✅
- ঘ. 5

**ব্যাখ্যা:** ternary operator ডান থেকে বামে (right-associative) গ্রুপ হয়। তাই এটি `0 ? 5 : (3 ? 9 : 1)`।

**সমাধান:**
- 0 ? 5 : (...) → শর্ত 0 (মিথ্যা), তাই ভেতরের অংশ নেওয়া হবে
- (3 ? 9 : 1) → 3 অশূন্য (সত্য), তাই 9
- আউটপুট: 9

**যাচাই:** 0 মিথ্যা → 5 বাদ; 3 সত্য → 9 ✔

**ভুল অপশন:** 5 হতো যদি প্রথম শর্ত সত্য হতো। 1 হতো যদি 3 শূন্য হতো। 3 শুধু শর্তের মান, ফলাফল নয়।

---

### ৩. #define MUL(a,b) a*b int x = 4; printf("%d", MUL(x+2, x+3)); What is printed?

- ক. 42
- খ. 35
- গ. 30
- **ঘ. 15** ✅

**ব্যাখ্যা:** macro শুধু text replacement করে, কোনো বন্ধনী যোগ করে না। তাই `MUL(x+2, x+3)` হয়ে যায় `x+2*x+3`। `*` এর precedence `+` এর চেয়ে বেশি।

**সমাধান:**
- MUL(x+2, x+3) → x+2*x+3
- x = 4 বসালে → 4 + 2*4 + 3
- 2*4 = 8
- 4 + 8 + 3 = 15

**যাচাই:** (x+2)*(x+3) = 6*7 = 42 হতো যদি বন্ধনী থাকত, কিন্তু নেই। তাই 15 ✔

**ভুল অপশন:** 42 হলো বন্ধনীসহ ধরলে। 35 ও 30 কোনো বৈধ expansion থেকে আসে না।

---

### ৪. int a[] = {3, 6, 9, 12, 15}; int *p = a + 1; printf("%d", *(p+2) - p[-1]);

- ক. 3
- খ. 6
- **গ. 9** ✅
- ঘ. 12

**ব্যাখ্যা:** `p = a + 1` মানে p অ্যারের index 1-কে নির্দেশ করে। `*(p+2)` = `a[3]`, আর `p[-1]` = `*(p-1)` = `a[0]`।

**সমাধান:**
- p = &a[1]
- *(p+2) = a[1+2] = a[3] = 12
- p[-1] = a[1-1] = a[0] = 3
- 12 - 3 = 9

**যাচাই:** a[3] - a[0] = 12 - 3 = 9 ✔

**ভুল অপশন:** 3 শুধু p[-1], 12 শুধু *(p+2)। 6 হলো *p।

---

### ৫. On a typical 64-bit platform (char=1, int=4, double=8, natural alignment), the size of struct S { int a; char b; double c; char d; } is

- ক. 16 bytes
- খ. 14 bytes
- গ. 20 bytes
- **ঘ. 24 bytes** ✅

**ব্যাখ্যা:** প্রতিটি member তার নিজের size-এর গুণিতক offset-এ বসে (natural alignment)। পুরো struct-এর size হয় সবচেয়ে বড় member-এর alignment (এখানে 8)-এর গুণিতক।

**সমাধান:**
- a (int, 4 byte): offset 0–3
- b (char, 1 byte): offset 4
- padding: offset 5–7 (3 byte), কারণ double 8-এর গুণিতকে বসবে
- c (double, 8 byte): offset 8–15
- d (char, 1 byte): offset 16
- মোট এখন 17 byte, কিন্তু 8-এর গুণিতক হতে trailing padding 7 byte
- মোট = 24 byte

**যাচাই:** 4 + 1 + 3 + 8 + 1 + 7 = 24 ✔

⚠️ **নোট:** এটি প্রশ্নে দেওয়া শর্ত (natural alignment) অনুযায়ী। packed struct হলে উত্তর ভিন্ন (14) হতো, কিন্তু সাধারণ প্ল্যাটফর্মে 24।

**ভুল অপশন:** 14 হলো padding ছাড়া যোগফল (4+1+8+1)। 16 ও 20 কোনো বৈধ alignment-এ মেলে না।

---

### ৬. How many times does the following loop execute? for (i = 1; i <= 100; i *= 3) printf("%d", i);

- **ক. 5** ✅
- খ. 33
- গ. 100
- ঘ. 4

**ব্যাখ্যা:** i প্রতিবার 3 দিয়ে গুণ হয়, তাই মানগুলো 3-এর ঘাত।

**সমাধান:**
- i = 1 → চলে
- i = 3 → চলে
- i = 9 → চলে
- i = 27 → চলে
- i = 81 → চলে
- i = 243 → 100-এর বেশি, থামে
- মোট 5 বার

**যাচাই:** 3⁰, 3¹, 3², 3³, 3⁴ = 1, 3, 9, 27, 81 → 5টি মান ≤ 100 ✔

**ভুল অপশন:** 33 হতো যদি i += 3 হতো। 4 ভুল কারণ i = 1 (3⁰) গণনা হয়েছে।

---

### ৭. What does printf("%d", x > y > z); print for x = 5, y = 3, z = 1?

- **ক. 0** ✅
- খ. 5
- গ. 3
- ঘ. 1

**ব্যাখ্যা:** C-তে `x > y > z` মানে `(x > y) > z`, গাণিতিক chain নয়। প্রথম তুলনার ফল 0 বা 1, তারপর সেটি z-এর সাথে তুলনা হয়।

**সমাধান:**
- (x > y) = (5 > 3) = 1
- (1 > z) = (1 > 1) = 0
- আউটপুট: 0

**যাচাই:** 1 > 1 মিথ্যা, তাই 0 ✔

**ভুল অপশন:** 1 হতো যদি গাণিতিক অর্থে (5>3 এবং 3>1) ধরা হতো, কিন্তু C তা করে না।

---

### ৮. What is the output of printf("%d", 12 & 10 | 3);

- **ক. 11** ✅
- খ. 15
- গ. 8
- ঘ. 3

**ব্যাখ্যা:** bitwise `&` এর precedence `|` এর চেয়ে বেশি। তাই আগে `12 & 10`, তারপর `| 3`।

**সমাধান:**
- 12 = 1100
- 10 = 1010
- 12 & 10 = 1000 = 8
- 8 | 3 → 1000 | 0011 = 1011 = 11

**যাচাই:** 1011₂ = 8 + 2 + 1 = 11 ✔

**ভুল অপশন:** 15 হতো `12 | 10 | 3` হলে। 8 শুধু `&` এর ফল। 3 শুধু শেষ operand।

---

### ৯. The value of the postfix expression 9 3 / 4 2 * + 6 - is

- ক. 11
- খ. 14
- গ. 8
- **ঘ. 5** ✅

**ব্যাখ্যা:** postfix-এ বাম থেকে ডানে স্ক্যান করা হয়। operand stack-এ যায়, operator এলে শীর্ষের দুটি operand pop হয়ে ফল আবার push হয়।

**সমাধান:**
- push 9, push 3
- `/` → 9 / 3 = 3, stack: [3]
- push 4, push 2
- `*` → 4 * 2 = 8, stack: [3, 8]
- `+` → 3 + 8 = 11, stack: [11]
- push 6
- `-` → 11 - 6 = 5

**যাচাই:** infix রূপ (9/3 + 4*2) - 6 = 3 + 8 - 6 = 5 ✔

**ভুল অপশন:** 11 হলো `- 6` এর আগের মান। 14 ও 8 কোনো ধাপে ফল হয় না।

---

### ১০. The operations PUSH(4), PUSH(7), POP, PUSH(2), POP, PUSH(9), POP, POP are performed on an empty stack. The values popped, in order, are

- ক. 4, 7, 2, 9
- খ. 7, 9, 2, 4
- **গ. 7, 2, 9, 4** ✅
- ঘ. 7, 2, 4, 9

**ব্যাখ্যা:** stack LIFO (Last In First Out)। সবচেয়ে শেষে push করা মান সবার আগে pop হয়।

**ঘটনাক্রম:**
- PUSH(4) → [4]
- PUSH(7) → [4, 7]
- POP → 7, stack [4]
- PUSH(2) → [4, 2]
- POP → 2, stack [4]
- PUSH(9) → [4, 9]
- POP → 9, stack [4]
- POP → 4, stack []

**ভুল অপশন:** `4, 7, 2, 9` হলো queue (FIFO)-এর আচরণ। বাকি দুটি ক্রম stack-এর নিয়মে মেলে না।

---

### ১১. Keys 50, 30, 70, 20, 40, 60, 80, 35 are inserted into an empty BST. Its preorder traversal is

- ক. 50, 30, 20, 35, 40, 70, 60, 80
- খ. 20, 35, 40, 30, 60, 80, 70, 50
- **গ. 50, 30, 20, 40, 35, 70, 60, 80** ✅
- ঘ. 50, 30, 70, 20, 40, 60, 80, 35

**ব্যাখ্যা:** BST-তে ছোট মান বামে, বড় মান ডানে যায়। Preorder = Root, Left, Right।

**ঘটনাক্রম (গঠন):**
- 50 → root
- 30 < 50 → 50-এর বামে
- 70 > 50 → 50-এর ডানে
- 20 < 50, < 30 → 30-এর বামে
- 40 < 50, > 30 → 30-এর ডানে
- 60 > 50, < 70 → 70-এর বামে
- 80 > 70 → 70-এর ডানে
- 35 < 50, > 30, < 40 → 40-এর বামে

**সমাধান (Preorder):**
- 50 → বাম সাবট্রি: 30 → (20), (40 → 35)
- ডান সাবট্রি: 70 → (60), (80)
- ক্রম: 50, 30, 20, 40, 35, 70, 60, 80

**ভুল অপশন:** (ক)-তে 35 কে 40-এর আগে বসানো হয়েছে, ভুল। (খ) postorder-এর মতো। (ঘ) level-order / insertion order।

---

### ১২. The minimum number of nodes in an AVL tree of height 4 (a single node has height 0) is

- ক. 7
- খ. 20
- **গ. 12** ✅
- ঘ. 16

**ব্যাখ্যা:** height h-এর AVL tree-তে ন্যূনতম নোড সংখ্যা N(h) = N(h-1) + N(h-2) + 1 (এক সাবট্রি h-1, অন্যটি h-2 হাইটের)।

**সমাধান:**
- N(0) = 1
- N(1) = 2
- N(2) = N(1) + N(0) + 1 = 2 + 1 + 1 = 4
- N(3) = N(2) + N(1) + 1 = 4 + 2 + 1 = 7
- N(4) = N(3) + N(2) + 1 = 7 + 4 + 1 = 12

**যাচাই:** ক্রম 1, 2, 4, 7, 12 (Fibonacci-জাতীয়)। F(h+3) - 1 সূত্রে h=4 → F(7) - 1 = 13 - 1 = 12 ✔

⚠️ **নোট:** height-এর সংজ্ঞা বদলালে (single node = height 1) মান ভিন্ন হতো (তখন height 5 ধরলে 12)। প্রশ্নে সংজ্ঞা দেওয়া আছে, তাই 12।

**ভুল অপশন:** 7 হলো height 3-এর মান। 16 ও 20 ন্যূনতম নয়।

---

### ১৩. A strictly binary tree (every node has 0 or 2 children) has 13 leaves. The total number of nodes is

- ক. 13
- **খ. 25** ✅
- গ. 26
- ঘ. 24

**ব্যাখ্যা:** strictly binary tree-তে যদি leaf সংখ্যা L হয়, তবে internal node = L - 1, মোট নোড = 2L - 1।

**সমাধান:**
- L = 13
- internal = 13 - 1 = 12
- মোট = 13 + 12 = 25

**যাচাই:** 2 × 13 - 1 = 25 ✔

**ভুল অপশন:** 13 শুধু leaf। 26 = 2L (এক বেশি)। 24 = 2L - 2।

---

### ১৪. Insert 1 into the min-heap array [2, 5, 8, 9, 6, 10]. The resulting array is

- **ক. [1, 5, 2, 9, 6, 10, 8]** ✅
- খ. [1, 2, 8, 9, 6, 10, 5]
- গ. [1, 5, 8, 9, 6, 10, 2]
- ঘ. [2, 5, 8, 9, 6, 10, 1]

**ব্যাখ্যা:** নতুন মান শেষে বসে, তারপর parent-এর চেয়ে ছোট হলে ওপরে swap হয় (heapify-up)। 0-based index-এ parent = (i-1)/2।

**ঘটনাক্রম:**
- শেষে যোগ: [2, 5, 8, 9, 6, 10, 1], 1 আছে index 6-এ
- index 6-এর parent = index 2 (মান 8); 1 < 8 → swap → [2, 5, 1, 9, 6, 10, 8]
- index 2-এর parent = index 0 (মান 2); 1 < 2 → swap → [1, 5, 2, 9, 6, 10, 8]
- root-এ পৌঁছেছে, শেষ

**ভুল অপশন:** (ঘ)-তে কোনো swap হয়নি, ভুল। (খ) ও (গ)-তে ভুল জায়গায় swap হয়েছে।

---

### ১৫. A hash table of size 7 uses h(k) = k mod 7 with linear probing. After inserting 15, 22, 8, 29, 1 in this order, at which index is key 1 stored?

- ক. 1
- খ. 6
- **গ. 5** ✅
- ঘ. 4

**ব্যাখ্যা:** সবগুলো key-এর hash মান 1 (সবই 1 mod 7), তাই প্রতিবার collision হয়ে পরের ফাঁকা slot-এ যায়।

**সমাধান:**
- 15 mod 7 = 1 → index 1 ফাঁকা → বসে
- 22 mod 7 = 1 → index 1 ভর্তি → index 2-এ বসে
- 8 mod 7 = 1 → index 1, 2 ভর্তি → index 3-এ বসে
- 29 mod 7 = 1 → index 1, 2, 3 ভর্তি → index 4-এ বসে
- 1 mod 7 = 1 → index 1, 2, 3, 4 ভর্তি → index 5-এ বসে

**যাচাই:** পাঁচটি key যথাক্রমে index 1, 2, 3, 4, 5-এ। key 1 আছে index 5-এ ✔

**ভুল অপশন:** index 1 হতো collision না থাকলে। 4 হলো 29-এর অবস্থান। 6 পর্যন্ত যাওয়ার দরকার হয়নি।

---

### ১৬. A circular queue uses an array of size 6. The front is at index 4 and the rear (last element) is at index 1. How many elements does it hold?

- ক. 3
- খ. 2
- **গ. 4** ✅
- ঘ. 5

**ব্যাখ্যা:** circular queue-তে front থেকে rear পর্যন্ত wrap-around করে গুনতে হয়।

**সমাধান:**
- সূত্র: count = (rear - front + size) mod size + 1
- = (1 - 4 + 6) mod 6 + 1
- = 3 mod 6 + 1
- = 3 + 1 = 4

**যাচাই:** উপাদানগুলো আছে index 4, 5, 0, 1-এ, অর্থাৎ 4টি ✔

**ভুল অপশন:** 3 হয় শেষে +1 ভুলে গেলে (rear - front mod size)।

---

### ১৭. The preorder traversal of a BST is 7, 3, 1, 5, 9, 8. Its postorder traversal is

- ক. 1, 5, 3, 9, 8, 7
- **খ. 1, 5, 3, 8, 9, 7** ✅
- গ. 1, 3, 5, 7, 8, 9
- ঘ. 5, 1, 3, 8, 9, 7

**ব্যাখ্যা:** preorder-এর প্রথম মান root। BST-এর নিয়মে root-এর চেয়ে ছোটগুলো বামে, বড়গুলো ডানে।

**সমাধান:**
- root = 7
- বাম সাবট্রি (< 7): 3, 1, 5 → root 3, বামে 1, ডানে 5
- ডান সাবট্রি (> 7): 9, 8 → root 9, বামে 8
- Postorder = Left, Right, Root
- বাম: 1, 5, 3
- ডান: 8, 9
- root: 7
- ফল: 1, 5, 3, 8, 9, 7

**যাচাই:** inorder (1, 3, 5, 7, 8, 9) সজ্জিত, তাই গঠন সঠিক ✔

**ভুল অপশন:** (ক)-তে 9, 8 ক্রম ভুল (9-এর বামে 8 তাই 8 আগে আসবে)। (গ) inorder। (ঘ) 1 ও 5-এর ক্রম ভুল।

---

### ১৮. The number of spanning trees of the complete graph with 5 vertices is

- **ক. 125** ✅
- খ. 25
- গ. 60
- ঘ. 120

**ব্যাখ্যা:** Cayley's formula অনুযায়ী n শীর্ষের complete graph Kₙ-এর spanning tree সংখ্যা nⁿ⁻²।

**সমাধান:**
- n = 5
- 5^(5-2) = 5³ = 125

**যাচাই:** K₃-এর জন্য 3¹ = 3 (ত্রিভুজের 3টি spanning tree) — সূত্র ঠিক ✔

**ভুল অপশন:** 120 = 5! (permutation, ভিন্ন ধারণা)। 25 = 5²। 60 কোনো সূত্রে আসে না।

---

### ১৯. Solve T(n) = 4T(n/2) + n².

- ক. Θ(n²)
- খ. Θ(n³)
- গ. O(n log n)
- **ঘ. Θ(n² log n)** ✅

**ব্যাখ্যা:** Master theorem (T(n) = aT(n/b) + f(n)) ব্যবহার করতে হবে।

**সমাধান:**
- a = 4, b = 2, f(n) = n²
- n^(log_b a) = n^(log₂ 4) = n²
- f(n) = Θ(n²) = Θ(n^(log_b a)) → Case 2
- T(n) = Θ(n^(log_b a) · log n) = Θ(n² log n)

**যাচাই:** recursion tree-তে প্রতি স্তরে মোট কাজ n² (স্তর k-তে 4ᵏ × (n/2ᵏ)² = n²), স্তর সংখ্যা log n, তাই n² log n ✔

**ভুল অপশন:** Θ(n²) হতো যদি f(n) ছোট হতো (Case 1)। Θ(n³) হতো যদি f(n) = n³ হতো।

---

### ২০. A machine needs 150 sec to sort 3000 names by quick sort. The time needed to sort 300 names is approximately

- ক. 5 sec
- **খ. 10.7 sec** ✅
- গ. 30 sec
- ঘ. 15 sec

**ব্যাখ্যা:** Quick sort-এর গড় সময় T = c · n log n। প্রথম ডেটা থেকে c বের করে দ্বিতীয়টিতে বসাতে হবে (লগের ভিত্তি বাতিল হয়ে যায়, তাই log₂ নিলেই চলে)।

**সমাধান:**
- n₁ = 3000: log₂ 3000 ≈ 11.55, তাই n₁ log n₁ ≈ 34,650
- c = 150 / 34,650 ≈ 0.004329
- n₂ = 300: log₂ 300 ≈ 8.23, তাই n₂ log n₂ ≈ 2,469
- T = 0.004329 × 2,469 ≈ 10.7 sec

**যাচাই:** অনুপাত = (300 × 8.23) / (3000 × 11.55) ≈ 0.0712; 150 × 0.0712 ≈ 10.7 ✔

⚠️ **নোট:** রৈখিক ধরলে 15 sec আসত, কিন্তু quick sort n log n, তাই 10.7 sec।

**ভুল অপশন:** 15 sec হলো রৈখিক (10 গুণ কম) ধরলে। 5 ও 30 কোনো মডেলে মেলে না।

---

### ২১. A machine took 100 sec to sort 100 names using bubble sort. In 900 sec, it can sort approximately

- **ক. 300 names** ✅
- খ. 900 names
- গ. 200 names
- ঘ. 600 names

**ব্যাখ্যা:** Bubble sort O(n²), তাই T = c · n²।

**সমাধান:**
- 100 = c × 100² → c = 0.01
- 900 = 0.01 × n²
- n² = 90,000
- n = 300

**যাচাই:** 0.01 × 300² = 0.01 × 90,000 = 900 sec ✔

**ভুল অপশন:** 900 হতো রৈখিক হলে। 200 ও 600 মেলে না (200² × 0.01 = 400, 600² × 0.01 = 3600)।

---

### ২২. The number of swaps bubble sort needs to sort 7, 3, 9, 2, 8, 1 in ascending order is

- ক. 9
- খ. 11
- **গ. 10** ✅
- ঘ. 15

**ব্যাখ্যা:** Bubble sort-এ প্রতিটি swap ঠিক একটি inversion (বড় আগে, ছোট পরে) দূর করে। তাই মোট swap = inversion সংখ্যা।

**সমাধান (প্রতিটি উপাদানের ডানে কতটি ছোট):**
- 7: ডানে ছোট 3, 2, 1 → 3
- 3: ডানে ছোট 2, 1 → 2
- 9: ডানে ছোট 2, 8, 1 → 3
- 2: ডানে ছোট 1 → 1
- 8: ডানে ছোট 1 → 1
- 1: 0
- মোট = 3 + 2 + 3 + 1 + 1 + 0 = 10

**যাচাই:** সর্বোচ্চ inversion = 6×5/2 = 15 (উল্টো ক্রমে)। এখানে 10 < 15, সামঞ্জস্যপূর্ণ ✔

**ভুল অপশন:** 15 হলো worst case। 9 ও 11 গণনায় এক কম/বেশি।

---

### ২৩. The maximum number of comparisons needed to merge two sorted lists of sizes 14 and 11 is

- **ক. 24** ✅
- খ. 154
- গ. 11
- ঘ. 25

**ব্যাখ্যা:** দুটি sorted list (আকার m ও n) merge করতে worst case-এ m + n - 1 তুলনা লাগে (একটি list শেষ হলে বাকিগুলো সরাসরি কপি হয়)।

**সমাধান:**
- m = 14, n = 11
- তুলনা = 14 + 11 - 1 = 24

**যাচাই:** মোট উপাদান 25; শেষ উপাদান তুলনা ছাড়াই বসে, তাই 25 - 1 = 24 ✔

**ভুল অপশন:** 25 হলো -1 ভুলে গেলে। 154 = 14 × 11 (গুণফল, অপ্রাসঙ্গিক)।

---

### ২৪. Undirected weighted graph: AB=7, AC=9, AF=14, BC=10, BD=15, CD=11, CF=2, DE=6, EF=9. The shortest distance from A to E is

- ক. 21
- খ. 24
- **গ. 20** ✅
- ঘ. 22

**ব্যাখ্যা:** Dijkstra's algorithm বা সব পথ যাচাই করে সবচেয়ে ছোট পথ বের করতে হবে।

**সমাধান (Dijkstra, উৎস A):**
- A = 0
- B = 7, C = 9, F = 14 (সরাসরি)
- ক্ষুদ্রতম অচূড়ান্ত: B (7) → D = 7 + 15 = 22; C = min(9, 7+10) = 9
- C (9) → D = 9 + 11 = 20; F = min(14, 9+2) = 11
- F (11) → E = 11 + 9 = 20
- D (20) → E = min(20, 20+6) = 20
- E = 20

**যাচাই (প্রধান পথ):**
- A→C→F→E = 9 + 2 + 9 = 20
- A→F→E = 14 + 9 = 23
- A→C→D→E = 9 + 11 + 6 = 26
- A→B→D→E = 7 + 15 + 6 = 28
- সর্বনিম্ন = 20 ✔

**ভুল অপশন:** 23 পাওয়া যায় A→F→E পথে, কিন্তু C হয়ে F-এ গেলে ছোট হয়।

---

### ২৫. For the same graph (AB=7, AC=9, AF=14, BC=10, BD=15, CD=11, CF=2, DE=6, EF=9), the weight of the minimum spanning tree is

- ক. 38
- খ. 31
- গ. 35
- **ঘ. 33** ✅

**ব্যাখ্যা:** Kruskal's algorithm: edge ওজন অনুযায়ী সাজিয়ে চক্র তৈরি না হলে নেওয়া হয়। 6 শীর্ষে MST-তে 5টি edge থাকে।

**সমাধান:**
- সাজানো: CF=2, DE=6, AB=7, AC=9, EF=9, BC=10, CD=11, AF=14, BD=15
- CF (2) → নেওয়া
- DE (6) → নেওয়া
- AB (7) → নেওয়া
- AC (9) → নেওয়া ({A,B} ও {C,F} জুড়ল)
- EF (9) → নেওয়া ({D,E} ও {A,B,C,F} জুড়ল)
- এখন 5টি edge হয়ে গেছে, শেষ
- মোট = 2 + 6 + 7 + 9 + 9 = 33

**যাচাই:** সব 6 শীর্ষ (A, B, C, D, E, F) সংযুক্ত, চক্র নেই ✔

**ভুল অপশন:** BC (10), CD (11) নিলে চক্র হতো বা ওজন বাড়ত।

---

### ২৬. The length of the longest common subsequence of ABCDGH and AEDFHR is

- ক. 4
- খ. 5
- গ. 2
- **ঘ. 3** ✅

**ব্যাখ্যা:** LCS হলো দুটি string-এ একই ক্রমে (কিন্তু পাশাপাশি না-ও হতে পারে) থাকা দীর্ঘতম subsequence।

**সমাধান:**
- ABCDGH ও AEDFHR-এর সাধারণ অক্ষর: A, D, H
- ক্রম প্রথমটিতে A (1) → D (4) → H (6)
- ক্রম দ্বিতীয়টিতে A (1) → D (3) → H (5)
- ক্রম একই, তাই "ADH" বৈধ subsequence
- দৈর্ঘ্য = 3

**যাচাই:** DP table-এর শেষ ঘরে মান 3; ৪ দৈর্ঘ্যের কোনো সাধারণ subsequence নেই (সাধারণ অক্ষর মাত্র A, D, H) ✔

**ভুল অপশন:** 4 ও 5 অসম্ভব কারণ সাধারণ অক্ষর মাত্র তিনটি।

---

### ২৭. 0/1 knapsack: weights {2,3,4,5}, values {3,4,5,6} and capacity 5. The maximum value is

- ক. 8
- খ. 6
- গ. 9
- **ঘ. 7** ✅

**ব্যাখ্যা:** 0/1 knapsack-এ প্রতিটি জিনিস হয় পুরো নেওয়া হয়, নয়তো নেওয়া হয় না। ধারণক্ষমতা ≤ 5।

**সমাধান (সম্ভাব্য সংমিশ্রণ):**
- {2} → ওজন 2, মান 3
- {3} → ওজন 3, মান 4
- {4} → ওজন 4, মান 5
- {5} → ওজন 5, মান 6
- {2, 3} → ওজন 5, মান 3 + 4 = 7
- অন্য জোড়া ({2,4} = 6, {3,4} = 7, ...) ক্ষমতা ছাড়িয়ে যায়
- সর্বোচ্চ মান = 7

**যাচাই:** DP: dp[5] = max(dp[5], dp[3] + 4, dp[2] + ...) = 7 ✔

**ভুল অপশন:** 8, 9 পেতে হলে ওজন 5-এর বেশি লাগত। 6 হলো শুধু ৫ ওজনের একক জিনিস।

---

### ২৮. Huffman coding is applied to frequencies 3, 5, 7, 9, 12. The total weighted code length (sum of frequency × code length) is

- ক. 76
- **খ. 80** ✅
- গ. 72
- ঘ. 84

**ব্যাখ্যা:** Huffman-এ প্রতিবার সবচেয়ে ছোট দুটি মান মিলিয়ে নতুন নোড তৈরি হয়। মোট weighted length = সব internal node-এর মানের যোগফল।

**সমাধান:**
- 3 + 5 = 8 → তালিকা: 7, 8, 9, 12
- 7 + 8 = 15 → তালিকা: 9, 12, 15
- 9 + 12 = 21 → তালিকা: 15, 21
- 15 + 21 = 36
- internal node-এর যোগফল = 8 + 15 + 21 + 36 = 80

**যাচাই (কোড দৈর্ঘ্য দিয়ে):**
- 7 → গভীরতা 2 → 14
- 3 → গভীরতা 3 → 9
- 5 → গভীরতা 3 → 15
- 9 → গভীরতা 2 → 18
- 12 → গভীরতা 2 → 24
- মোট = 14 + 9 + 15 + 18 + 24 = 80 ✔

**ভুল অপশন:** অন্য মানগুলো ভুল ক্রমে merge করলে আসে (যেমন সবচেয়ে ছোট দুটি না নিলে)।

---

### ২৯. R(A,B,C,D) has the FDs AB→C, C→D and D→A. How many candidate keys does R have?

- **ক. 3** ✅
- খ. 4
- গ. 2
- ঘ. 1

**ব্যাখ্যা:** B কোনো FD-র ডান পাশে নেই, তাই B সব candidate key-তে থাকতে হবে। B-এর সাথে আর কী যোগ করলে সব attribute পাওয়া যায় তা দেখতে হবে।

**সমাধান:**
- B⁺ = {B} (সব নয়)
- (AB)⁺: AB→C পাই C; C→D পাই D; D→A (আগেই আছে) → {A,B,C,D} ✔ key
- (BC)⁺: C→D পাই D; D→A পাই A; BC + A → AB→C (আছে) → {A,B,C,D} ✔ key
- (BD)⁺: D→A পাই A; AB→C পাই C → {A,B,C,D} ✔ key
- তিনটিই minimal (B একা পারে না)
- candidate key: AB, BC, BD → মোট 3

**যাচাই:** কোনোটিতেই সত্যিকারের উপসেট key নয়, কারণ B একা পুরো সেট পায় না ✔

**ভুল অপশন:** 4 হতো যদি ABC বা ABD ও গোনা হতো, কিন্তু সেগুলো minimal নয়।

---

### ৩০. R(A,B,C) has the FDs AB→C and C→B. The highest normal form of R is

- **ক. 3NF** ✅
- খ. 1NF
- গ. BCNF
- ঘ. 2NF

**ব্যাখ্যা:** আগে candidate key বের করতে হয়, তারপর BCNF ও 3NF-এর শর্ত যাচাই করতে হয়।

**সমাধান:**
- (AB)⁺ = {A,B,C} → key
- (AC)⁺: C→B পাই B → {A,B,C} → key
- candidate key: AB, AC
- prime attribute: A, B, C (সবাই কোনো না কোনো key-এর অংশ)
- FD C→B: C একটি superkey নয় → BCNF ভাঙে
- কিন্তু B একটি prime attribute → 3NF-এর শর্ত পূরণ
- তাই highest normal form = 3NF

**যাচাই:** 3NF শর্ত: প্রতিটি FD X→Y-এ X superkey অথবা Y prime attribute। C→B-এ Y = B prime ✔; AB→C-এ AB superkey ✔

⚠️ **নোট:** BCNF হয়নি কারণ C→B-এ C superkey নয়। BCNF ও 3NF-এর পার্থক্য এখানেই।

**ভুল অপশন:** BCNF ভুল (C superkey নয়)। 1NF/2NF সর্বোচ্চ নয় কারণ 3NF পূরণ হয়।

---

### ৩১. Schedule: r1(x) r2(x) w1(x) w2(x). Is it conflict serializable?

- **ক. No, the precedence graph has a cycle** ✅
- খ. Yes, equivalent to T2 then T1
- গ. Only if x is not shared
- ঘ. Yes, equivalent to T1 then T2

**ব্যাখ্যা:** একই data item-এ ভিন্ন transaction-এর দুটি operation conflict করে যদি অন্তত একটি write হয়। precedence graph-এ চক্র থাকলে schedule conflict serializable নয়।

**সমাধান (conflict খোঁজা):**
- r1(x) আগে, w2(x) পরে → T1 → T2
- r2(x) আগে, w1(x) পরে → T2 → T1
- w1(x) আগে, w2(x) পরে → T1 → T2
- graph-এ T1 → T2 এবং T2 → T1 → চক্র আছে

**যাচাই:** চক্র থাকায় কোনো serial order (T1 T2 বা T2 T1) এর সমতুল্য নয় ✔

**ভুল অপশন:** (খ) ও (ঘ) ভুল কারণ চক্র আছে। (গ) অর্থহীন, x স্পষ্টতই shared।

---

### ৩২. R(A,B,C) has candidate keys A and BC. How many superkeys does R have?

- ক. 6
- খ. 7
- **গ. 5** ✅
- ঘ. 4

**ব্যাখ্যা:** যে কোনো attribute সেট যার ভেতরে কোনো candidate key আছে সেটিই superkey।

**সমাধান:**
- A ধারণকারী সেট: A, AB, AC, ABC → 4টি
- A ছাড়া কিন্তু BC ধারণকারী সেট: BC → 1টি
- মোট = 4 + 1 = 5

**যাচাই:** সব উপসেট 2³ = 8 (খালি সহ)। non-superkey: {}, B, C → 3টি। 8 - 3 = 5 ✔

**ভুল অপশন:** 7 বা 6 হতো যদি খালি সেট বা B/C-কে ভুলে superkey ধরা হতো।

---

### ৩৩. Block size 2048 B, key 12 B, block pointer 8 B. The maximum order p of a B+ tree internal node is

- ক. 204
- **খ. 103** ✅
- গ. 102
- ঘ. 170

**ব্যাখ্যা:** order p মানে internal node-এ সর্বোচ্চ p টি pointer ও p-1 টি key থাকতে পারে। মোট size block-এর মধ্যে ধরাতে হবে।

**সমাধান:**
- শর্ত: p × 8 + (p - 1) × 12 ≤ 2048
- 8p + 12p - 12 ≤ 2048
- 20p ≤ 2060
- p ≤ 103

**যাচাই:** p = 103 হলে 103 × 8 + 102 × 12 = 824 + 1224 = 2048 ≤ 2048 ✔ (ঠিক ভরে যায়)

⚠️ **নোট:** এটি standard textbook সংজ্ঞা (p pointer, p-1 key)। অন্য কোনো header/overhead থাকলে মান ভিন্ন হতো, কিন্তু প্রশ্নে তা নেই।

**ভুল অপশন:** 102 হলো এক কম (নিচে floor ভুল)। 170 হতো শুধু 12 B-কে ভাগ করলে। 204 হতো শুধু pointer ধরলে নয়।

---

### ৩৪. Table emp has rows (A,CSE), (B,CSE), (C,EEE), (D,ICT), (E,ICT), (F,ICT). How many rows does SELECT dept, COUNT(*) FROM emp GROUP BY dept HAVING COUNT(*) > 1; return?

- ক. 6
- খ. 1
- **গ. 2** ✅
- ঘ. 3

**ব্যাখ্যা:** `GROUP BY` dept অনুযায়ী দল করে, `HAVING` সেই দল ফিল্টার করে।

**সমাধান:**
- CSE → 2 জন
- EEE → 1 জন
- ICT → 3 জন
- COUNT(*) > 1 → CSE (2) ও ICT (3) থাকে; EEE (1) বাদ
- ফলাফল 2টি সারি

**যাচাই:** আউটপুট: (CSE, 2), (ICT, 3) → 2 সারি ✔

**ভুল অপশন:** 3 হতো HAVING ছাড়া। 6 হলো মোট সারি। 1 হতো যদি শর্ত COUNT > 2 হতো।

---

### ৩৫. R has 12 tuples and 3 attributes; S has 5 tuples and 4 attributes. R × S (Cartesian product) has

- **ক. 60 tuples and 7 attributes** ✅
- খ. 17 tuples and 7 attributes
- গ. 60 tuples and 12 attributes
- ঘ. 17 tuples and 12 attributes

**ব্যাখ্যা:** Cartesian product-এ tuple সংখ্যা গুণ হয় এবং attribute সংখ্যা যোগ হয়।

**সমাধান:**
- tuple = 12 × 5 = 60
- attribute = 3 + 4 = 7

**যাচাই:** R-এর প্রতিটি tuple S-এর প্রতিটি tuple-এর সাথে জোড়া বাঁধে, তাই 60 ✔

**ভুল অপশন:** 17 হলো tuple যোগ (ভুল)। 12 হলো attribute গুণ (ভুল)।

---

### ৩৬. Which SQL clause is evaluated first when a query is executed?

- ক. ORDER BY
- **খ. FROM** ✅
- গ. SELECT
- ঘ. WHERE

**ব্যাখ্যা:** SQL-এর লজিক্যাল processing order: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY। আগে ডেটার উৎস (টেবিল) নির্ধারণ হয়।

**ঘটনাক্রম:**
- FROM (টেবিল/join নির্ধারণ)
- WHERE (সারি ফিল্টার)
- GROUP BY (দল গঠন)
- HAVING (দল ফিল্টার)
- SELECT (কলাম বাছাই)
- ORDER BY (সাজানো)

⚠️ **নোট:** লেখার ক্রমে SELECT আগে থাকে, কিন্তু evaluation-এ FROM আগে। প্রশ্নটি evaluation নিয়ে, তাই FROM।

**ভুল অপশন:** SELECT লেখায় আগে আসে কিন্তু evaluation-এ নয়। WHERE FROM-এর পরে। ORDER BY সবার শেষে।

---

### ৩৭. What is the broadcast address of 172.20.130.45/21?

- ক. 172.20.131.255
- খ. 172.20.130.255
- গ. 172.20.143.255
- **ঘ. 172.20.135.255** ✅

**ব্যাখ্যা:** /21 মানে নেটওয়ার্ক অংশ 21 বিট। তৃতীয় octet-এ 5 বিট নেটওয়ার্কের, 3 বিট host-এর।

**সমাধান:**
- subnet mask = 255.255.248.0
- তৃতীয় octet-এর block size = 256 - 248 = 8
- 130 কোন block-এ: 128, 136, ... → 128 ≤ 130 < 136
- network address = 172.20.128.0
- পরের network = 172.20.136.0
- broadcast = পরের network - 1 = 172.20.135.255

**যাচাই:** 130 = 10000010; host বিট সব 1 করলে (শেষ 3 বিট) 10000111 = 135, চতুর্থ octet 255 ✔

**ভুল অপশন:** 131.255 হতো /23 হলে। 130.255 হতো /24 হলে। 143.255 হতো /20 হলে।

---

### ৩৮. The number of usable host addresses in a /22 network is

- ক. 1024
- **খ. 1022** ✅
- গ. 2046
- ঘ. 510

**ব্যাখ্যা:** usable host = 2^(host বিট) - 2 (network ও broadcast বাদ)।

**সমাধান:**
- host বিট = 32 - 22 = 10
- মোট address = 2¹⁰ = 1024
- usable = 1024 - 2 = 1022

**যাচাই:** /22 = 4টি /24-এর সমান = 4 × 256 = 1024 ✔

**ভুল অপশন:** 1024 হলো মোট (বাদ না দিলে)। 2046 হলো /21-এর usable। 510 হলো /23-এর usable।

---

### ৩৯. What is the network address of 10.5.77.200/18?

- ক. 10.5.0.0
- **খ. 10.5.64.0** ✅
- গ. 10.5.77.0
- ঘ. 10.5.128.0

**ব্যাখ্যা:** /18 মানে mask 255.255.192.0। তৃতীয় octet-এ block size 64।

**সমাধান:**
- তৃতীয় octet = 77
- block: 0, 64, 128, 192
- 64 ≤ 77 < 128 → 64
- network address = 10.5.64.0

**যাচাই:** 77 = 01001101; mask 11000000-এর সাথে AND = 01000000 = 64 ✔

**ভুল অপশন:** 10.5.0.0 হতো /16 হলে। 10.5.77.0 হতো /24 হলে। 10.5.128.0 পরের block।

---

### ৪০. Stop-and-wait: transmission time 2 ms, one-way propagation delay 10 ms. The link utilisation is approximately

- ক. 8.3%
- খ. 20%
- গ. 16.7%
- **ঘ. 9.09%** ✅

**ব্যাখ্যা:** Stop-and-wait-এ utilisation = Tₜ / (Tₜ + 2Tₚ)। ফ্রেম পাঠানোর পর ack ফেরা পর্যন্ত অপেক্ষা করতে হয় (round trip)।

**সমাধান:**
- Tₜ = 2 ms, Tₚ = 10 ms
- RTT = 2 × 10 = 20 ms
- Utilisation = 2 / (2 + 20)
- = 2 / 22
- ≈ 0.0909 = 9.09%

**যাচাই:** 22 ms-এর মধ্যে মাত্র 2 ms পাঠানো হয় → 2/22 ✔

**ভুল অপশন:** 16.7% = 2/12 (এক-দিকের Tₚ ধরলে)। 20% = 2/10। 8.3% = 1/12 ধরনের ভুল।

---

### ৪১. The maximum sender window size in Go-Back-N with 5-bit sequence numbers is

- ক. 32
- খ. 16
- গ. 15
- **ঘ. 31** ✅

**ব্যাখ্যা:** Go-Back-N-এ sender window সর্বোচ্চ 2ᵐ - 1 (m = sequence number-এর বিট), নইলে receiver নতুন ও পুরনো ফ্রেম গুলিয়ে ফেলে।

**সমাধান:**
- m = 5
- 2⁵ = 32 টি sequence number
- সর্বোচ্চ window = 32 - 1 = 31

**যাচাই:** Selective Repeat-এ হতো 2^(m-1) = 16, Go-Back-N-এ 31 ✔

**ভুল অপশন:** 16 হলো Selective Repeat-এর সীমা। 32 হলে ambiguity হয়। 15 কোনো প্রোটোকলের সীমা নয়।

---

### ৪২. A router transmits at 1 Gbps. Eight 1500-byte packets arrive at once. The queueing delay of the 8th packet is

- ক. 72 µs
- খ. 96 µs
- **গ. 84 µs** ✅
- ঘ. 12 µs

**ব্যাখ্যা:** Queueing delay = নিজের আগে থাকা সব packet-এর transmission শেষ হওয়ার অপেক্ষা। নিজের transmission সময় এতে ধরা হয় না।

**সমাধান:**
- packet size = 1500 × 8 = 12,000 bit
- transmission time = 12,000 / 10⁹ = 12 µs (প্রতি packet)
- 8ম packet-এর আগে 7টি packet আছে
- queueing delay = 7 × 12 = 84 µs

**যাচাই:** 8ম packet-এর transmission শুরু হয় 84 µs-এ, শেষ হয় 96 µs-এ ✔

⚠️ **নোট:** যদি "total delay" (queueing + নিজের transmission) জিজ্ঞাসা করা হতো, উত্তর হতো 96 µs। কিন্তু প্রশ্নে "queueing delay" আছে, তাই 84 µs।

**ভুল অপশন:** 96 µs নিজের transmission সহ মোট। 72 µs (6 × 12) এক packet কম ধরা। 12 µs শুধু এক packet-এর সময়।

---

### ৪৩. Minimum number of parity bits needed in a Hamming code for 7 data bits is

- ক. 5
- খ. 3
- **গ. 4** ✅
- ঘ. 7

**ব্যাখ্যা:** Hamming code-এ r parity bit-এর শর্ত: 2ʳ ≥ m + r + 1 (m = data বিট)।

**সমাধান:**
- m = 7
- r = 3 → 2³ = 8; m + r + 1 = 11 → 8 ≥ 11 মিথ্যা
- r = 4 → 2⁴ = 16; m + r + 1 = 12 → 16 ≥ 12 সত্য
- ন্যূনতম r = 4

**যাচাই:** এটি Hamming (11,7) কোড; মোট 11 বিট, parity অবস্থান 1, 2, 4, 8 ✔

**ভুল অপশন:** 3 যথেষ্ট নয় (Hamming (7,4) 4 data বিটের জন্য)। 5 ও 7 ন্যূনতম নয়।

---

### ৪৪. The maximum number of usable hosts in a Class B network (no subnetting) is

- **ক. 65534** ✅
- খ. 16382
- গ. 254
- ঘ. 65536

**ব্যাখ্যা:** Class B-তে নেটওয়ার্ক অংশ 16 বিট, host অংশ 16 বিট।

**সমাধান:**
- host বিট = 16
- মোট address = 2¹⁶ = 65,536
- usable = 65,536 - 2 = 65,534

**যাচাই:** দুটি address (network ও broadcast) বাদ যায় ✔

**ভুল অপশন:** 65536 হলো মোট। 254 হলো Class C। 16382 হলো Class B-এর নেটওয়ার্ক সংখ্যা (2¹⁴ - 2) ধরনের মান।

---

### ৪৫. Propagation delay of a 2000 km link with signal speed 2 × 10⁸ m/s is

- ক. 20 ms
- খ. 1 ms
- গ. 100 ms
- **ঘ. 10 ms** ✅

**ব্যাখ্যা:** Propagation delay = দূরত্ব / গতি।

**সমাধান:**
- দূরত্ব = 2000 km = 2 × 10⁶ m
- গতি = 2 × 10⁸ m/s
- delay = (2 × 10⁶) / (2 × 10⁸)
- = 10⁻² s = 10 ms

**যাচাই:** 10 ms × 2 × 10⁸ m/s = 2 × 10⁶ m = 2000 km ✔

**ভুল অপশন:** 1 ms হতো 200 km হলে। 20 ms হতো গতি 10⁸ হলে।

---

### ৪৬. A DHCP server listens for client messages on UDP port

- ক. 80
- খ. 53
- **গ. 67** ✅
- ঘ. 68

**ব্যাখ্যা:** DHCP UDP ব্যবহার করে। server শোনে port 67-এ, আর client শোনে port 68-এ।

**ভুল অপশন:** 80 হলো HTTP। 53 হলো DNS। 68 হলো DHCP client-এর port (server-এর নয়)।

---

### ৪৭. Which pair consists of two active attacks?

- ক. Eavesdropping and replay
- **খ. Man-in-the-middle and replay** ✅
- গ. Packet sniffing and MITM
- ঘ. Sniffing and eavesdropping

**ব্যাখ্যা:** Active attack-এ আক্রমণকারী ডেটা পরিবর্তন, সংযোজন বা পুনঃপ্রেরণ করে। Passive attack-এ শুধু আড়ি পেতে ডেটা দেখা হয়।

**বিভাজন:**
- Active: man-in-the-middle, replay, modification, masquerade, DoS
- Passive: eavesdropping, packet sniffing, traffic analysis

**ভুল অপশন:** (ক)-তে eavesdropping passive। (গ)-তে sniffing passive। (ঘ)-তে দুটোই passive।

---

### ৪৮. Which control stops a replay attack even when the message is encrypted?

- **ক. A nonce or timestamp** ✅
- খ. A longer key
- গ. A bigger firewall rule set
- ঘ. A proxy cache

**ব্যাখ্যা:** Replay attack-এ আক্রমণকারী বৈধ এনক্রিপ্টেড বার্তা হুবহু আবার পাঠায়। বার্তা বৈধ থাকায় এনক্রিপশন একা এটি আটকায় না। nonce (একবার ব্যবহারযোগ্য সংখ্যা) বা timestamp বার্তাকে "একবারের জন্য বৈধ" করে।

**ভুল অপশন:** লম্বা key গোপনীয়তা বাড়ায়, replay আটকায় না। firewall rule ও proxy cache বার্তার তাজাত্ব যাচাই করে না।

---

### ৪৯. A digital signature is created with the ____ and verified with the ____.

- ক. shared key, shared key
- **খ. sender's private key, sender's public key** ✅
- গ. receiver's public key, receiver's private key
- ঘ. sender's public key, sender's private key

**ব্যাখ্যা:** Digital signature-এ sender নিজের private key দিয়ে সই করে, যাতে কেবল সে-ই সই করতে পারে। যে কেউ sender-এর public key দিয়ে যাচাই করতে পারে। এতে authenticity ও non-repudiation পাওয়া যায়।

**ভুল অপশন:** (ক) symmetric (MAC-এ ব্যবহৃত)। (গ) এটি এনক্রিপশনের (গোপনীয়তার) পদ্ধতি। (ঘ) উল্টো, তাহলে যে কেউ সই জাল করতে পারত।

---

### ৫০. RSA with p = 5, q = 11, e = 3 (so d = 27). Encrypting m = 4 gives the ciphertext

- ক. 64
- **খ. 9** ✅
- গ. 12
- ঘ. 27

**ব্যাখ্যা:** RSA এনক্রিপশন: c = mᵉ mod n।

**সমাধান:**
- n = p × q = 5 × 11 = 55
- φ(n) = (5-1)(11-1) = 4 × 10 = 40
- d যাচাই: e × d = 3 × 27 = 81 = 2 × 40 + 1 → 81 mod 40 = 1 ✔
- c = 4³ mod 55
- 4³ = 64
- 64 mod 55 = 9

**যাচাই (ডিক্রিপ্ট, CRT দিয়ে):**
- c = 9, d = 27
- mod 5: 9 ≡ 4; 4²≡1, তাই 4²⁷ ≡ 4
- mod 11: 9²⁷ ≡ 9⁷ (কারণ 9¹⁰ ≡ 1); 9² = 81 ≡ 4, 9⁴ ≡ 16 ≡ 5, 9⁶ ≡ 20 ≡ 9, 9⁷ ≡ 81 ≡ 4
- দুই ক্ষেত্রেই ≡ 4, তাই 9²⁷ mod 55 = 4 = মূল m ✔

**ভুল অপশন:** 64 হলো mod নেওয়ার আগের মান। 12 ও 27 কোনো ধাপে মেলে না (27 শুধু d)।

---

### ৫১. Diffie-Hellman with p = 23, g = 5, Alice's secret a = 4 and Bob's secret b = 3. The shared secret key is

- ক. 10
- **খ. 18** ✅
- গ. 4
- ঘ. 5

**ব্যাখ্যা:** প্রত্যেকে g^secret mod p পাঠায়, তারপর অপরের পাঠানো মান নিজের secret-এর ঘাতে তোলে।

**সমাধান:**
- Alice-এর public A = 5⁴ mod 23 = 625 mod 23 = 4 (কারণ 23 × 27 = 621, 625 - 621 = 4)
- Bob-এর public B = 5³ mod 23 = 125 mod 23 = 10 (কারণ 23 × 5 = 115, 125 - 115 = 10)
- Alice-এর key = Bᵃ mod p = 10⁴ mod 23 = 10,000 mod 23 = 18 (কারণ 23 × 434 = 9982, 10,000 - 9982 = 18)
- Bob-এর key = Aᵇ mod p = 4³ mod 23 = 64 mod 23 = 18 (কারণ 64 - 46 = 18)

**যাচাই:** দুই পক্ষেরই key = 18 ✔

**ভুল অপশন:** 10 হলো Bob-এর public value। 4 হলো Alice-এর public value। 5 হলো g।

---

### ৫২. An attacker secretly changes the transaction amount while a message is in transit. This is an active attack that violates

- ক. Non-repudiation only
- খ. Confidentiality
- গ. Availability
- **ঘ. Integrity** ✅

**ব্যাখ্যা:** Integrity মানে ডেটা অননুমোদিতভাবে পরিবর্তিত হয়নি। মাঝপথে পরিমাণ বদলে দিলে ডেটার অখণ্ডতা নষ্ট হয়।

**ভুল অপশন:** Confidentiality নষ্ট হয় ডেটা ফাঁস হলে (এখানে শুধু পড়া নয়, বদলানো হয়েছে)। Availability নষ্ট হয় সেবা বন্ধ হলে। Non-repudiation অস্বীকার করার সুযোগ নিয়ে, এটি মূল লঙ্ঘন নয়।

---

### ৫৩. The reference string 7,0,1,2,0,3,0,4,2,3,0,3,2 is processed with 3 frames using LRU. The number of page faults is

- **ক. 9** ✅
- খ. 12
- গ. 8
- ঘ. 10

**ব্যাখ্যা:** LRU-তে frame ভরা অবস্থায় নতুন page আনতে হলে সবচেয়ে আগে ব্যবহৃত (Least Recently Used) page সরানো হয়।

**ঘটনাক্রম:**

| ধাপ | Page | ফ্রেমের অবস্থা | ফল |
|---|---|---|---|
| ১ | 7 | 7 | Fault (১) |
| ২ | 0 | 7, 0 | Fault (২) |
| ৩ | 1 | 7, 0, 1 | Fault (৩) |
| ৪ | 2 | 2, 0, 1 (7 সরল) | Fault (৪) |
| ৫ | 0 | 2, 0, 1 | Hit |
| ৬ | 3 | 2, 0, 3 (1 সরল) | Fault (৫) |
| ৭ | 0 | 2, 0, 3 | Hit |
| ৮ | 4 | 4, 0, 3 (2 সরল) | Fault (৬) |
| ৯ | 2 | 4, 0, 2 (3 সরল) | Fault (৭) |
| ১০ | 3 | 4, 3, 2 (0 সরল) | Fault (৮) |
| ১১ | 0 | 0, 3, 2 (4 সরল) | Fault (৯) |
| ১২ | 3 | 0, 3, 2 | Hit |
| ১৩ | 2 | 0, 3, 2 | Hit |

**যাচাই:** মোট access 13, hit 4, fault = 13 - 4 = 9 ✔

**ভুল অপশন:** 10, 12 বেশি গণনা (FIFO বা ভুল সরানোয় আসে)। 8 কম গণনা।

---

### ৫৪. TLB access 10 ns, memory access 80 ns, TLB hit ratio 90%. The effective memory access time is

- **ক. 98 ns** ✅
- খ. 81 ns
- গ. 170 ns
- ঘ. 90 ns

**ব্যাখ্যা:** TLB hit হলে TLB access + একবার memory access। TLB miss হলে TLB access + page table-এর জন্য একবার memory access + আসল data-র জন্য আরেকবার memory access।

**সমাধান:**
- hit সময় = 10 + 80 = 90 ns
- miss সময় = 10 + 80 + 80 = 170 ns
- EAT = 0.9 × 90 + 0.1 × 170
- = 81 + 17
- = 98 ns

**যাচাই:** EAT = 10 + 80 + (0.1 × 80) = 98 ✔ (সমতুল্য রূপ)

⚠️ **নোট:** এটি সবচেয়ে প্রচলিত সূত্র (single-level page table, TLB access প্রতিবার যোগ)। অন্য রূপ ব্যবহার করলে মান বদলাত, কিন্তু অপশনে কেবল 98 মেলে।

**ভুল অপশন:** 90 হলো শুধু hit-এর সময়। 170 হলো শুধু miss-এর সময়। 81 হলো শুধু hit-অংশের অবদান।

---

### ৫৫. Four processes arrive at time 0 with CPU bursts 6, 8, 7 and 3. The average waiting time under SJF is

- **ক. 7** ✅
- খ. 6
- গ. 9
- ঘ. 8

**ব্যাখ্যা:** SJF (Shortest Job First)-এ সবচেয়ে ছোট burst আগে চলে। সবাই একই সময়ে (0) আসে, তাই ক্রম burst অনুযায়ী।

**সমাধান:**
- ক্রম: 3, 6, 7, 8
- P(3) অপেক্ষা = 0
- P(6) অপেক্ষা = 3
- P(7) অপেক্ষা = 3 + 6 = 9
- P(8) অপেক্ষা = 3 + 6 + 7 = 16
- মোট = 0 + 3 + 9 + 16 = 28
- গড় = 28 / 4 = 7

**যাচাই:** FCFS (6, 8, 7, 3) হলে অপেক্ষা 0, 6, 14, 21 → গড় 10.25; SJF-এ 7 কম, যা প্রত্যাশিত ✔

**ভুল অপশন:** 10.25 FCFS-এর গড়। 6, 8, 9 কোনো ধাপের যোগফলে মেলে না।

---

### ৫৬. 32-bit virtual addresses, 8 KB pages, 4-byte page table entries, single-level page table. The page table size is

- ক. 4 MB
- **খ. 2 MB** ✅
- গ. 512 KB
- ঘ. 1 MB

**ব্যাখ্যা:** Page table-এর entry সংখ্যা = page সংখ্যা। Size = entry সংখ্যা × entry size।

**সমাধান:**
- virtual address space = 2³² byte
- page size = 8 KB = 2¹³ byte
- page সংখ্যা = 2³² / 2¹³ = 2¹⁹ = 524,288
- page table size = 2¹⁹ × 4 byte
- = 2¹⁹ × 2² = 2²¹ byte = 2 MB

**যাচাই:** 2²¹ = 2,097,152 byte = 2 MB ✔

**ভুল অপশন:** 4 MB হতো 4 KB page-এর জন্য (2²⁰ × 4)। 512 KB = 2¹⁹ × 1 byte।

---

### ৫৭. The disk head is at 50. Requests: 82, 170, 43, 140, 24, 16, 190. The total head movement using SSTF is

- ক. 310
- **খ. 208** ✅
- গ. 264
- ঘ. 190

**ব্যাখ্যা:** SSTF (Shortest Seek Time First)-এ বর্তমান অবস্থান থেকে সবচেয়ে কাছের request প্রথমে সেবা পায়।

**ঘটনাক্রম:**
- 50 → কাছেরটি 43 (দূরত্ব 7; 82 হলে 32) → 43
- 43 → 24 (দূরত্ব 19; 82 হলে 39) → 24
- 24 → 16 (দূরত্ব 8) → 16
- 16 → বাকি: 82, 140, 170, 190; কাছের 82 (দূরত্ব 66) → 82
- 82 → 140 (দূরত্ব 58; 170 হলে 88) → 140
- 140 → 170 (দূরত্ব 30) → 170
- 170 → 190 (দূরত্ব 20) → 190

**সমাধান:**
- 7 + 19 + 8 + 66 + 58 + 30 + 20
- = 26 + 8 = 34
- 34 + 66 = 100
- 100 + 58 = 158
- 158 + 30 = 188
- 188 + 20 = 208

**যাচাই:** সব 7টি request সেবা হয়েছে; সেবার ক্রম 43, 24, 16, 82, 140, 170, 190 ✔

**ভুল অপশন:** 310 ও 264 অন্য scheduling (যেমন FCFS বা SCAN) এর কাছাকাছি মান। 190 অসম্ভব, কারণ এটি শুধু এক প্রান্তের অবস্থান।

---

### ৫৮. The IEEE 754 single-precision hexadecimal representation of 10.25 is

- ক. 41A40000
- **খ. 41240000** ✅
- গ. 40A40000
- ঘ. 41200000

**ব্যাখ্যা:** Single precision: 1 বিট sign, 8 বিট exponent (bias 127), 23 বিট mantissa।

**সমাধান:**
- 10.25 = 1010.01 (বাইনারি; 10 = 1010, 0.25 = 0.01)
- normalize: 1.01001 × 2³
- sign = 0
- exponent = 3 + 127 = 130 = 10000010
- mantissa = 01001 (পরে 0 দিয়ে 23 বিট পূর্ণ) = 01001000000000000000000
- সম্পূর্ণ: 0 10000010 01001000000000000000000
- 4 বিট করে ভাগ: 0100 0001 0010 0100 0000 0000 0000 0000
- hex = 4 1 2 4 0 0 0 0 = 41240000

**যাচাই:** 0x41240000 → sign 0, exp 0x82 = 130 → 2³, mantissa 1.25 + ... = 1.28125; 1.28125 × 8 = 10.25 ✔

**ভুল অপশন:** 41200000 = 10.0 (0.25 অংশ নেই)। 41A40000 = 20.5। 40A40000 = 5.125।

---

### ৫৯. A 64 KB direct-mapped cache with 32-byte blocks and 32-bit addresses has how many tag bits?

- ক. 17
- **খ. 16** ✅
- গ. 11
- ঘ. 15

**ব্যাখ্যা:** Address = Tag + Index + Block offset।

**সমাধান:**
- block offset = log₂ 32 = 5 বিট
- block সংখ্যা = 64 KB / 32 B = 2¹⁶ / 2⁵ = 2¹¹ = 2048
- index = 11 বিট
- tag = 32 - 11 - 5 = 16 বিট

**যাচাই:** 16 + 11 + 5 = 32 ✔

**ভুল অপশন:** 11 হলো index বিট। 17 ও 15 index/offset-এর হিসাবে এক বিট ভুল।

---

### ৬০. The 8-bit two's complement representation of -58 is

- ক. 11000101
- **খ. 11000110** ✅
- গ. 00111010
- ঘ. 10111010

**ব্যাখ্যা:** ঋণাত্মক সংখ্যার two's complement = ধনাত্মক মানের বিট উল্টে (1's complement) +1।

**সমাধান:**
- 58 = 00111010 (32 + 16 + 8 + 2)
- 1's complement = 11000101
- +1 = 11000110

**যাচাই:** 11000110 = -128 + 64 + 4 + 2 = -58 ✔

**ভুল অপশন:** 11000101 হলো 1's complement (+1 ভুলে গেলে)। 00111010 হলো +58। 10111010 = -70।

---

### ৬১. The simplified expression of F(A,B,C) = Σm(1,3,5,7) is

- ক. A
- খ. B
- **গ. C** ✅
- ঘ. A + B

**ব্যাখ্যা:** Minterm 1, 3, 5, 7 হলো সেই সব মান যেখানে C = 1 (শেষ বিট 1)।

**সমাধান:**
- 1 = 001, 3 = 011, 5 = 101, 7 = 111
- সবগুলোতে C = 1, আর A, B-র সব সংমিশ্রণ আছে
- F = A'B'C + A'BC + AB'C + ABC
- = C(A'B' + A'B + AB' + AB)
- = C(1)
- = C

**যাচাই (K-map):** C = 1 এর সম্পূর্ণ কলাম/চারটি ঘর গ্রুপ করলে শুধু C থাকে ✔

**ভুল অপশন:** A ও B সব minterm-এ 1 নয় (যেমন m1 = 001-এ A = B = 0)।

---

### ৬২. A 4-stage pipeline executes 200 instructions with no stalls (non-pipelined: 4 cycles each). The speedup is approximately

- ক. 2.0
- খ. 4.00
- গ. 3.5
- **ঘ. 3.94** ✅

**ব্যাখ্যা:** Speedup = non-pipelined সময় / pipelined সময়।

**সমাধান:**
- non-pipelined = 200 × 4 = 800 cycle
- pipelined = k + (n - 1) = 4 + 199 = 203 cycle
- speedup = 800 / 203
- ≈ 3.94

**যাচাই:** n খুব বড় হলে speedup → 4 (stage সংখ্যা)। 200 বড় হলেও অসীম নয়, তাই 3.94 < 4 ✔

**ভুল অপশন:** 4.00 হলো আদর্শ সীমা (fill সময় উপেক্ষা)। 2.0 ও 3.5 কোনো সূত্রে মেলে না।

---

### ৬৩. A control-flow graph has 14 edges and 11 nodes (one connected component). The cyclomatic complexity is

- ক. 25
- **খ. 5** ✅
- গ. 4
- ঘ. 3

**ব্যাখ্যা:** Cyclomatic complexity V(G) = E - N + 2P (P = connected component সংখ্যা)।

**সমাধান:**
- E = 14, N = 11, P = 1
- V(G) = 14 - 11 + 2 × 1
- = 3 + 2
- = 5

**যাচাই:** সমতুল্য: predicate node সংখ্যা + 1 = 5 হলে predicate = 4 (সামঞ্জস্যপূর্ণ) ✔

**ভুল অপশন:** 25 হলো E + N। 3 হলো +2P ভুলে গেলে (E - N)।

---

### ৬৪. Which testing technique uses knowledge of the internal code structure?

- ক. Black-box testing
- খ. Acceptance testing
- গ. Beta testing
- **ঘ. White-box testing** ✅

**ব্যাখ্যা:** White-box (structural/glass-box) testing-এ কোডের অভ্যন্তরীণ গঠন (branch, path, statement) জেনে টেস্ট কেস বানানো হয়। উদাহরণ: statement coverage, branch coverage, path testing।

**ভুল অপশন:** Black-box শুধু input/output ও স্পেসিফিকেশন দেখে। Acceptance ও Beta testing ব্যবহারকারী/গ্রাহকের পর্যায়ের, কোড জানার ওপর নির্ভর করে না।

---

### ৬৫. A good software design should have

- ক. High cohesion and high coupling
- খ. Low cohesion and high coupling
- গ. Low cohesion and low coupling
- **ঘ. High cohesion and low coupling** ✅

**ব্যাখ্যা:** Cohesion হলো একটি module-এর ভেতরের উপাদান কতটা সম্পর্কিত। Coupling হলো module-গুলোর মধ্যে পারস্পরিক নির্ভরতা। ভালো ডিজাইনে module-এর ভেতরে শক্ত সম্পর্ক (high cohesion) আর module-এর মাঝে দুর্বল নির্ভরতা (low coupling) থাকে। এতে রক্ষণাবেক্ষণ, পুনর্ব্যবহার ও পরীক্ষা সহজ হয়।

**ভুল অপশন:** high coupling পরিবর্তনের প্রভাব ছড়িয়ে দেয়। low cohesion মানে module-এর দায়িত্ব অস্পষ্ট।

---

### ৬৬. Minimax: a MAX root has three MIN children with leaf values [5,3], [6,9] and [1,2]. The value of the root is

- ক. 3
- খ. 5
- গ. 9
- **ঘ. 6** ✅

**ব্যাখ্যা:** MIN node তার children-এর সর্বনিম্ন মান নেয়, MAX root তিন MIN-এর সর্বোচ্চ নেয়।

**সমাধান:**
- MIN₁ = min(5, 3) = 3
- MIN₂ = min(6, 9) = 6
- MIN₃ = min(1, 2) = 1
- root = max(3, 6, 1) = 6

**যাচাই:** 6 ≥ 3 ও 6 ≥ 1, এবং এটি তিনটির মধ্যে সর্বোচ্চ ✔

**ভুল অপশন:** 9 সর্বোচ্চ leaf কিন্তু MIN ধাপে বাদ যায়। 5 ও 3 ভুল শাখার মান।

---

### ৬৭. 2% of people have a disease. A test has 95% sensitivity and a 4% false-positive rate. P(disease | positive test) is approximately

- **ক. 32.6%** ✅
- খ. 50%
- গ. 95%
- ঘ. 2%

**ব্যাখ্যা:** Bayes' theorem: P(D|+) = P(+|D) · P(D) / P(+)। কম prevalence-এ false positive বেশি প্রভাব ফেলে।

**সমাধান:**
- P(D) = 0.02, P(¬D) = 0.98
- P(+|D) = 0.95 (sensitivity)
- P(+|¬D) = 0.04 (false positive)
- P(+) = 0.95 × 0.02 + 0.04 × 0.98
- = 0.019 + 0.0392
- = 0.0582
- P(D|+) = 0.019 / 0.0582
- ≈ 0.3265 = 32.6%

**যাচাই:** 10,000 জনে 200 জন রোগী → 190 জনের test positive; 9,800 সুস্থ → 392 জনের false positive; 190 / (190 + 392) = 190 / 582 ≈ 32.6% ✔

**ভুল অপশন:** 95% হলো sensitivity (P(+|D)), উল্টো শর্ত। 2% হলো prior। 50% কোনো গণনায় আসে না।

---

### ৬৮. Pen : Write :: Knife : ?

- ক. Sharp
- খ. Steel
- **গ. Cut** ✅
- ঘ. Kitchen

**ব্যাখ্যা:** সম্পর্কটি "যন্ত্র : কাজ (function)"। কলম দিয়ে লেখা হয়, তেমনি ছুরি দিয়ে কাটা হয়।

**ভুল অপশন:** Sharp ছুরির গুণ (বৈশিষ্ট্য), কাজ নয়। Steel ছুরির উপাদান। Kitchen ব্যবহারের স্থান।

⚠️ **নোট:** এই analogy-তে সবচেয়ে স্বাভাবিক সম্পর্ক "tool → action", তাই Cut। অন্য কোনো অপশন একই সম্পর্ক ধরে না।

---

### ৬৯. What comes next in the series 3, 8, 15, 24, 35, ?

- ক. 46
- খ. 50
- গ. 45
- **ঘ. 48** ✅

**ব্যাখ্যা:** প্রতিটি পদ একটি পূর্ণবর্গ সংখ্যার চেয়ে 1 কম: n² - 1।

**সমাধান:**
- 3 = 2² - 1
- 8 = 3² - 1
- 15 = 4² - 1
- 24 = 5² - 1
- 35 = 6² - 1
- পরের পদ = 7² - 1 = 49 - 1 = 48

**যাচাই (ব্যবধান):** 5, 7, 9, 11, তাই পরের ব্যবধান 13; 35 + 13 = 48 ✔

**ভুল অপশন:** 46 ও 45 ব্যবধান 11 / 10 ধরলে আসে (ব্যবধান যে বিজোড় ক্রমে বাড়ছে তা উপেক্ষা)। 50 কোনো প্যাটার্নে মেলে না।

---

### ৭০. What comes next in the series B, E, H, K, ?

- ক. O
- খ. L
- **গ. N** ✅
- ঘ. M

**ব্যাখ্যা:** অক্ষরগুলোর বর্ণমালার ক্রমিক অবস্থান ধরে ব্যবধান দেখতে হবে।

**সমাধান:**
- B = 2
- E = 5
- H = 8
- K = 11
- ব্যবধান প্রতিবার +3
- পরেরটি = 11 + 3 = 14
- 14তম অক্ষর = N

**যাচাই:** A=1, B=2, ..., K=11, L=12, M=13, N=14 ✔

**ভুল অপশন:** L, M হলো +1, +2 ব্যবধান। O হলো +4 ব্যবধান।
