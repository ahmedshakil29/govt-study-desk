# BB AD (ICT) Exam 11 — ALL

> Subject: All
> মোট প্রশ্ন: ৫০ টি

## যাচাইয়ের সারাংশ

PDF-টি শুধু প্রশ্নপত্র; এতে কোনো উত্তরসূচি নেই। তাই "PDF-এর ভুল উত্তর" দেখানোর সুযোগ নেই। এর বদলে নিচের টেবিলে সেই প্রশ্নগুলো দেওয়া হলো যেখানে প্রশ্ন বা অপশনে মতভেদ/ত্রুটি আছে। সব উত্তর নিজে হিসাব ও যুক্তি দিয়ে যাচাই করা হয়েছে (প্রশ্নগুলো প্রযুক্তিগত, current affairs নয়, তাই web search লাগেনি)।

| প্রশ্ন | সমস্যা                                                                                 | কী করা হয়েছে                                |
| ------ | -------------------------------------------------------------------------------------- | -------------------------------------------- |
| ৩      | C-কে mid-level নাকি high-level বলা হবে তা নিয়ে মতভেদ আছে                              | Mid-level দেওয়া হয়েছে (প্রচলিত পাঠ্যবই মত) |
| ৭      | অপশনে "infinite" আছে, তবে বাস্তবে overflow হলে undefined behavior                      | Infinite দেওয়া হয়েছে                       |
| ৯      | সব অপশনেই semicolon নেই; `int long` টেকনিক্যালি বৈধ type, কিন্তু ভ্যারিয়েবল ঘোষণা নয় | `int length` দেওয়া হয়েছে                   |
| ১৫     | BFS, Stack, Queue সবই traversal-এর সাথে সম্পর্কিত                                      | BFS দেওয়া হয়েছে (traversal পদ্ধতি)         |
| ৩৯     | Normalization/Denormalization নিয়ে মতভেদ থাকতে পারে                                   | Indexing দেওয়া হয়েছে                       |
| ৪৫     | RAID 1, 5, 6 তিনটিই এক ডিস্ক ফেল হলে recovery দেয়                                     | তিনটিই সঠিক চিহ্নিত; একটি বেছে বসানো হয়নি   |
| ৪৬     | Textbook-style প্রশ্ন, ভিত্তি দুর্বল                                                   | Time sharing system দেওয়া হয়েছে            |

---

### ১. Which keyword is used to define a function in Python?

- ক. function
- খ. define
- **গ. def** ✅
- ঘ. func

**ব্যাখ্যা:** Python-এ ফাংশন তৈরি করতে `def` কিওয়ার্ড ব্যবহার হয়। উদাহরণ: `def add(a, b): return a + b`।

**ভুল অপশন:** `function` JavaScript-এর কিওয়ার্ড। `define` বা `func` Python-এ কিওয়ার্ডই নয় (`func` Go-তে `func` ব্যবহার হয়)।

---

### ২. What is the output for the following C code segment? `int i; if ( printf("0") ) i = 5; else i = 3; printf("%d", i);`

- ক. 3
- খ. 5
- গ. 03
- **ঘ. 05** ✅

**ব্যাখ্যা:** `printf()` ফাংশন যতগুলো character প্রিন্ট করে, সেই সংখ্যা return করে। `printf("0")` একটি character প্রিন্ট করে এবং `1` return করে। C-তে শূন্য ছাড়া যেকোনো মান true, তাই `if` শর্ত সত্য হয়।

**সমাধান:**

- ধাপ ১: `printf("0")` screen-এ `0` প্রিন্ট করে
- ধাপ ২: এটি return করে `1` (প্রিন্ট হওয়া character সংখ্যা)
- ধাপ ৩: `if (1)` সত্য, তাই `i = 5`
- ধাপ ৪: `printf("%d", i)` প্রিন্ট করে `5`
- ধাপ ৫: মোট output = `0` এরপর `5` = `05`

**যাচাই:** `else` অংশ চললে output হতো `03`; কিন্তু শর্ত true, তাই `05`। ✔️

**ভুল অপশন:** `3` ও `5` ভুল কারণ `printf("0")`-এর আউটপুট `0` আগেই স্ক্রিনে এসে গেছে। `03` ভুল কারণ `else` ব্লক চলে না।

---

### ৩. C is which kind of programming language?

- ক. Low level language
- **খ. Mid-level language** ✅
- গ. High level
- ঘ. None

**ব্যাখ্যা:** C-তে high-level ভাষার মতো function, structure, control flow আছে, আবার low-level ভাষার মতো pointer, memory address ও bitwise operation দিয়ে hardware-এর কাছাকাছি কাজ করা যায়। তাই প্রচলিত পাঠ্যবইয়ে C-কে middle-level language বলা হয়।

⚠️ **নোট:** কিছু সূত্র C-কে "high-level language" বলে (কারণ এটি assembly নয়, compiler লাগে)। কিন্তু প্রশ্নে "kind" চাওয়া হয়েছে এবং Mid-level অপশন আছে, তাই এটিই সর্বাধিক প্রচলিত উত্তর।

**ভুল অপশন:** Low level বলতে machine/assembly language বোঝায়, C তা নয়।

---

### ৪. What does the continue statement do inside a loop?

- ক. Exits the loop entirely
- খ. Terminates the program
- গ. Re-execute the loop twice
- **ঘ. Skip the rest of the current iteration and move to the next** ✅

**ব্যাখ্যা:** `continue` ওই মুহূর্তের iteration-এর বাকি কোড বাদ দিয়ে সরাসরি পরের iteration-এ (for লুপে update অংশে) চলে যায়।

**ভুল অপশন:** লুপ থেকে সম্পূর্ণ বের হয় `break`; প্রোগ্রাম শেষ করে `exit()`। "দুইবার চালানো" বলে কিছু নেই।

---

### ৫. A computer system needs to store 100 different symbols. In this case, how many bits of data is required for each symbol?

- ক. 4
- খ. 5
- গ. 6
- **ঘ. 7** ✅

**ব্যাখ্যা:** n বিটে 2ⁿ টি ভিন্ন symbol প্রকাশ করা যায়। ১০০টি symbol-এর জন্য ন্যূনতম n এমন হতে হবে যাতে 2ⁿ ≥ 100।

**সমাধান:**

- সূত্র: 2ⁿ ≥ সংখ্যা
- n = 6 হলে 2⁶ = 64 < 100 (যথেষ্ট নয়)
- n = 7 হলে 2⁷ = 128 ≥ 100 (যথেষ্ট)
- সুতরাং ন্যূনতম n = ⌈log₂ 100⌉ = 7

**যাচাই:** log₂ 100 ≈ 6.64, ceiling = 7। ✔️

**ভুল অপশন:** 4 বিটে 16টি, 5 বিটে 32টি, 6 বিটে 64টি symbol হয়, সবই ১০০-এর কম।

---

### ৬. The number of values a function can return at a time?

- **ক. 1** ✅
- খ. 2
- গ. 0
- ঘ. more than 2

**ব্যাখ্যা:** C-তে একটি ফাংশন একবারে সর্বোচ্চ একটি মান `return` করতে পারে। একাধিক মান ফেরত দিতে pointer, array বা structure ব্যবহার করতে হয়।

**ভুল অপশন:** `void` ফাংশন কিছু return করে না, তবে প্রশ্নে "can return" অর্থে সর্বোচ্চ ১টিই সঠিক।

---

### ৭. How many times will the loop iterate? `for (i = 0; i != 11; i += 2) printf("i = %d\n", i);`

- ক. 9
- খ. 10
- গ. 8
- **ঘ. infinite** ✅

**ব্যাখ্যা:** i-এর মান 0 থেকে শুরু করে প্রতিবার 2 বাড়ে, তাই i সবসময় জোড় সংখ্যা। শর্ত `i != 11` ভাঙতে হলে i = 11 (বিজোড়) হতে হবে, যা কখনো হয় না।

**সমাধান:**

- i এর মান: 0, 2, 4, 6, 8, 10, 12, 14, ...
- 10-এর পর সরাসরি 12 হয়ে যায়, 11 লাফিয়ে পার হয়
- জোড় সংখ্যার সাথে 2 যোগ করলে জোড়ই থাকে, তাই i কখনো 11 হবে না
- শর্ত `i != 11` সবসময় সত্য, লুপ কখনো থামে না

**যাচাই:** শর্ত `i < 11` বা `i <= 11` হলে লুপ ৬ বার চলত; কিন্তু `!=` ব্যবহারে লুপ থামার সুযোগ নেই। ✔️

⚠️ **নোট:** বাস্তবে `int` overflow হলে C-তে undefined behavior; তবুও পরীক্ষার উত্তর "infinite"।

---

### ৮. Suppose a C program has floating constant 1.414, what's the best way to convert it as a float data type?

- ক. (float)1.414
- খ. float(1.414)
- **গ. 1.414f or 1.414F** ✅
- ঘ. None of these

**ব্যাখ্যা:** C-তে `1.414` ডিফল্টভাবে `double`। এটিকে সরাসরি `float` literal বানাতে শেষে `f` বা `F` suffix দিতে হয়, যেমন `1.414f`।

⚠️ **নোট:** `(float)1.414` কাস্ট করেও float পাওয়া যায়, কিন্তু "best way" হিসেবে suffix ব্যবহারই সরাসরি ও সঠিক পদ্ধতি।

**ভুল অপশন:** `float(1.414)` হলো C++ স্টাইলের functional cast; C-তে বৈধ নয়।

---

### ৯. Which of the declaration is correct?

- **ক. int length** ✅
- খ. char int
- গ. int long
- ঘ. float double

**ব্যাখ্যা:** `int length;` একটি সাধারণ ভ্যারিয়েবল ঘোষণা: type (`int`) এরপর identifier (`length`)। বাকি অপশনে দুটিই type-এর নাম, কোনো ভ্যারিয়েবলের নাম নেই।

⚠️ **নোট:** `int long` আসলে বৈধ type specifier (`long int`-এর সমতুল্য), তবে এখানে কোনো identifier নেই, তাই এটি কোনো ভ্যারিয়েবল ঘোষণা করে না। প্রশ্নে সবগুলো অপশনেই শেষের `;` নেই, এটি প্রশ্নের সীমাবদ্ধতা।

**ভুল অপশন:** `char int` ও `float double` এ দুটি আলাদা মৌলিক type একসাথে বসানো যায় না।

---

### ১০. What is the length of character pointer in below code? `char *str = "Hello"; printf("%d",strlen(str));`

- ক. 3
- **খ. 5** ✅
- গ. 2
- ঘ. undefined

**ব্যাখ্যা:** `strlen()` string-এর শেষের null character `'\0'` বাদ দিয়ে character গণনা করে।

**সমাধান:**

- string = H, e, l, l, o
- character সংখ্যা = 5
- `'\0'` গণনায় আসে না
- সুতরাং `strlen(str) = 5`

**যাচাই:** `sizeof("Hello")` হতো 6 (null সহ), কিন্তু `strlen` 5। ✔️

**ভুল অপশন:** প্রশ্নে "length of pointer" লেখা থাকলেও এখানে মূলত string-এর দৈর্ঘ্য বোঝানো হয়েছে; pointer-এর নিজের আকার (`sizeof(str)`) আলাদা বিষয়।

---

### ১১. What is the time complexity used for inserting a new node at the beginning of a singly linked list?

- **ক. O(1)** ✅
- খ. O(log n)
- গ. O(n)
- ঘ. O(n^2)

**ব্যাখ্যা:** শুরুতে node যোগ করতে শুধু নতুন node-এর `next`-কে বর্তমান head-এ সেট করে head-কে নতুন node করা হয়। list ঘুরে দেখতে হয় না, তাই constant time।

**ভুল অপশন:** O(n) লাগে শেষে (tail pointer ছাড়া) বা নির্দিষ্ট অবস্থানে যোগ করতে।

---

### ১২. Which traversal of a Binary Search Tree (BST) visits the nodes in ascending order?

- ক. Preorder Traversal
- খ. Postorder Traversal
- গ. Level-order Traversal
- **ঘ. Inorder Traversal** ✅

**ব্যাখ্যা:** Inorder-এ ক্রম হলো Left → Root → Right। BST-তে বাম সন্তান < root < ডান সন্তান, তাই এই ক্রমে ঘুরলে মান ছোট থেকে বড় ক্রমে আসে।

**ভুল অপশন:** Preorder (Root-Left-Right), Postorder (Left-Right-Root) ও Level-order (স্তর অনুযায়ী) কোনোটিই sorted ক্রম দেয় না।

---

### ১৩. The data structure required to check whether an expression contains a balanced parenthesis is?

- **ক. Stack** ✅
- খ. Queue
- গ. Tree
- ঘ. Array

**ব্যাখ্যা:** খোলা বন্ধনী `(`, `{`, `[` পেলে stack-এ push করা হয়; বন্ধ বন্ধনী পেলে top-এর সাথে মিলিয়ে pop করা হয়। শেষে stack খালি থাকলে এক্সপ্রেশন balanced। এটি LIFO বৈশিষ্ট্যের উপর নির্ভর করে।

**ভুল অপশন:** Queue FIFO, তাই সবচেয়ে সাম্প্রতিক খোলা বন্ধনী আগে মেলানো যায় না।

---

### ১৪. What data structure is often results in a time-space tradeoff by using extra memory to speed up operations?

- ক. Arrays
- **খ. Hash tables** ✅
- গ. Stacks
- ঘ. Queues

**ব্যাখ্যা:** Hash table বাড়তি memory (খালি slot/bucket) ব্যবহার করে search, insert ও delete গড়ে O(1) সময়ে করে। এটিই ক্লাসিক time-space tradeoff।

**ভুল অপশন:** Array, Stack ও Queue-তে মূলত এমন বাড়তি memory দিয়ে গতি বাড়ানোর নকশা নেই।

---

### ১৫. Which traversal method is used to visit nodes in a tree?

- ক. Deque
- **খ. BFS** ✅
- গ. Queue
- ঘ. Stack

**ব্যাখ্যা:** BFS (Breadth-First Search) একটি traversal পদ্ধতি, যা স্তর ধরে ধরে tree-র node দেখে। প্রশ্নে "traversal method" চাওয়া হয়েছে।

⚠️ **নোট:** Queue ও Stack হলো data structure (BFS-এ queue, DFS-এ stack লাগে), traversal পদ্ধতি নয়। তবুও কেউ এই প্রশ্নে Queue বা Stack উত্তর ধরে থাকতে পারে, তাই প্রশ্নটি দুর্বল ভাবে লেখা।

**ভুল অপশন:** Deque একটি data structure।

---

### ১৬. Given a binary tree with root 10, left subtree rooted at 5, and right subtree rooted at 15, which of the following is the post-order traversal?

- ক. 10, 5, 15
- **খ. 5, 15, 10** ✅
- গ. 15, 5, 10
- ঘ. 5, 10, 15

**ব্যাখ্যা:** Post-order-এ ক্রম হলো Left → Right → Root।

**সমাধান:**

- Left subtree = 5
- Right subtree = 15
- Root = 10
- ক্রম = 5, 15, 10

**যাচাই:** `10, 5, 15` হলো preorder, `5, 10, 15` হলো inorder। ✔️

---

### ১৭. Suppose the numbers 7, 5, 1, 8, 3, 6, 0, 9, 4, 2 are inserted in that order into an initially empty BST. What is the in-order traversal sequence of the resultant tree?

- ক. 9 8 6 4 2 3 0 1 5 7
- খ. 0 2 4 3 1 6 5 9 8 7
- গ. 7 5 1 0 3 2 4 6 8 9
- **ঘ. 0 1 2 3 4 5 6 7 8 9** ✅

**ব্যাখ্যা:** BST-এর inorder traversal সবসময় sorted (ছোট থেকে বড়) ক্রম দেয়, insertion ক্রম যা-ই হোক।

**সমাধান:**

- root = 7
- 5 → বামে; 1 → 5-এর বামে; 8 → ডানে
- 3 → 1-এর ডানে; 6 → 5-এর ডানে; 0 → 1-এর বামে
- 9 → 8-এর ডানে; 4 → 3-এর ডানে; 2 → 3-এর বামে
- Inorder = Left → Root → Right = 0 1 2 3 4 5 6 7 8 9

**যাচাই:** অপশন গ হলো preorder এবং অপশন খ হলো postorder। ✔️

---

### ১৮. Which of the following sorting algorithms can be used to sort a random linked list with minimum time complexity?

- ক. Insertion sort
- খ. Quick sort
- গ. Heap sort
- **ঘ. Merge sort** ✅

**ব্যাখ্যা:** Merge sort linked list-এ O(n log n) worst case-এ কাজ করে এবং random access লাগে না, শুধু list ভাগ ও merge করলেই হয়।

**ভুল অপশন:**

- Insertion sort: O(n²)
- Quick sort: গড় O(n log n), কিন্তু worst case O(n²) এবং pivot/partition linked list-এ অদক্ষ
- Heap sort: array-এর index-এ random access লাগে, linked list-এ উপযোগী নয়

---

### ১৯. Which of the following symbol table implementation is best suited if access time is to be minimum?

- ক. Linear list
- খ. Linked list
- **গ. Hash table** ✅
- ঘ. Self-organizing list

**ব্যাখ্যা:** Hash table-এ গড়ে O(1) সময়ে search/access হয়। Linear বা linked list-এ O(n), তাই compiler-এর symbol table-এ hash table সবচেয়ে বেশি ব্যবহৃত।

---

### ২০. A binary search tree is constructed by inserting the numbers 60 25 72 15 30 68 13 18 in order. The number of nodes in the left sub tree is

- ক. 4
- **খ. 5** ✅
- গ. 6
- ঘ. 8

**ব্যাখ্যা:** root = 60। যেসব মান 60-এর চেয়ে ছোট, সেগুলো বাম subtree-তে যায়।

**সমাধান:**

- root = 60
- 25 < 60 → বামে
- 72 > 60 → ডানে
- 15 < 60, 15 < 25 → 25-এর বামে
- 30 < 60, 30 > 25 → 25-এর ডানে
- 68 > 60, 68 < 72 → 72-এর বামে
- 13 → 15-এর বামে; 18 → 15-এর ডানে
- বাম subtree-র node: 25, 15, 30, 13, 18 = ৫টি

**যাচাই:** ডান subtree-তে 72, 68 = ২টি; মোট 5 + 2 + 1 (root) = 8 ✔️

---

### ২১. Suppose you are given a binary tree with 11 nodes, such that each node has exactly either zero or two children. The maximum height of the tree will be

- ক. 2
- খ. 3
- গ. 4
- **ঘ. 5** ✅

**ব্যাখ্যা:** প্রতিটি node-এ ০ বা ২ সন্তান থাকলে এটি full binary tree। সর্বোচ্চ উচ্চতা পেতে tree-টিকে "skewed" আকারে সাজাতে হয়, যেখানে প্রতিটি internal node-এর একটি সন্তান leaf।

**সমাধান:**

- n = 2i + 1 (i = internal node সংখ্যা)
- 11 = 2i + 1 → i = 5
- leaf = n − i = 6
- সর্বোচ্চ উচ্চতায় প্রতিটি স্তরে একটি internal node থাকে → উচ্চতা = i = 5

**যাচাই:** সর্বনিম্ন উচ্চতা হতো প্রায় ⌈log₂(12)⌉ − 1 = 3। সর্বোচ্চ উচ্চতা ৫ (edge গণনায়)। ✔️

⚠️ **নোট:** উচ্চতা edge গণনা করে ধরা হয়েছে। node গণনায় ধরলে মান ৬ হতো, কিন্তু ৬ অপশনে নেই; তাই ৫ই গ্রহণযোগ্য।

---

### ২২. Suppose you have a complete undirected graph with 4 nodes. What is the maximum number of Minimum Spanning Trees (MST) you can form?

- ক. 4
- খ. 8
- **গ. 16** ✅
- ঘ. 1

**ব্যাখ্যা:** n শীর্ষবিশিষ্ট complete graph-এ spanning tree-র সংখ্যা Cayley's formula দিয়ে পাওয়া যায়: nⁿ⁻²। সব edge-এর ওজন সমান হলে প্রতিটি spanning tree-ই একটি MST।

**সমাধান:**

- সূত্র: nⁿ⁻²
- n = 4 → 4⁴⁻² = 4² = 16
- সব edge weight সমান হলে সব 16টি spanning tree-ই MST

**যাচাই:** K₄-তে edge = 4×3/2 = 6; 3টি edge বেছে cycle বাদ দিলে: C(6,3) = 20 − 4 (triangle) = 16 ✔️

---

### ২৩. When sorting an array using randomized quicksort (pivot chosen randomly), what are its average-case and worst-case time complexities?

- ক. O(n log n), O(n)
- **খ. O(n log n), O(n^2)** ✅
- গ. O(n log n), O(n^3)
- ঘ. O(n log n), O(2^n)

**ব্যাখ্যা:** Randomized quicksort-এ গড় সময় O(n log n)। সবচেয়ে খারাপ ক্ষেত্রে (প্রতিবার অত্যন্ত অসম ভাগ) O(n²), তবে random pivot-এর কারণে এটি ঘটার সম্ভাবনা খুবই কম।

---

### ২৪. Which of the following correctly describes the Bubble Sort algorithm?

- ক. It repeatedly selects the smallest element and swaps it with the first unsorted element.
- খ. It divides the list into halves recursively and merges sorted halves
- **গ. It repeatedly compares adjacent elements and swaps them if out of order.** ✅
- ঘ. It inserts each element into its correct position in the sorted part of the array.

**ব্যাখ্যা:** Bubble sort পাশাপাশি দুটি element তুলনা করে ভুল ক্রমে থাকলে swap করে। প্রতি pass-এ সবচেয়ে বড় element শেষে "ভেসে" যায়।

**ভুল অপশন:** ক = Selection sort, খ = Merge sort, ঘ = Insertion sort।

---

### ২৫. Which SQL command is used to retrieve data from a database?

- ক. INSERT
- খ. UPDATE
- **গ. SELECT** ✅
- ঘ. DELETE

**ব্যাখ্যা:** `SELECT` ডেটা পড়া/retrieve করার জন্য। INSERT নতুন ডেটা যোগ করে, UPDATE বিদ্যমান ডেটা পরিবর্তন করে, DELETE ডেটা মুছে ফেলে।

---

### ২৬. Which SQL clause is used to filter rows (records) in a query?

- ক. SELECT
- **খ. WHERE** ✅
- গ. ORDER BY
- ঘ. GROUP BY

**ব্যাখ্যা:** `WHERE` শর্ত দিয়ে row ফিল্টার করে। `ORDER BY` সাজায়, `GROUP BY` দল বানায়, `SELECT` কলাম বাছাই করে।

---

### ২৭. Which normal form is used to remove partial dependency?

- ক. First Normal Form (1NF)
- **খ. Second Normal Form (2NF)** ✅
- গ. Third Normal Form (3NF)
- ঘ. Boyce-Codd Normal Form (BCNF)

**ব্যাখ্যা:** Partial dependency মানে non-key attribute কোনো composite primary key-এর শুধু একটি অংশের উপর নির্ভরশীল। 2NF এটি দূর করে।

**ভুল অপশন:** 1NF atomic value নিশ্চিত করে; 3NF transitive dependency দূর করে; BCNF-এ প্রতিটি determinant candidate key হতে হয়।

---

### ২৮. Which symbol is used as a wildcard in SQL LIKE operator?

- ক. #
- **খ. %** ✅
- গ. &
- ঘ. @

**ব্যাখ্যা:** `%` শূন্য বা একাধিক character-এর বদলে বসে (যেমন `LIKE 'A%'`)। এছাড়া `_` একটি নির্দিষ্ট character-এর বদলে বসে।

---

### ২৯. Which SQL command is used to give user permission to access a table?

- **ক. GRANT** ✅
- খ. REVOKE
- গ. COMMIT
- ঘ. CREATE

**ব্যাখ্যা:** `GRANT` ব্যবহারকারীকে অনুমতি দেয়। `REVOKE` অনুমতি তুলে নেয়, `COMMIT` transaction স্থায়ী করে, `CREATE` নতুন object বানায়।

---

### ৩০. Which one is used to uniquely identify a record in a database table?

- ক. Foreign Key
- **খ. Primary Key** ✅
- গ. Candidate Key
- ঘ. Composite Key

**ব্যাখ্যা:** Primary key প্রতিটি record-কে অনন্যভাবে শনাক্ত করে এবং NULL হতে পারে না।

⚠️ **নোট:** Candidate key-ও অনন্য শনাক্তকরণ-সক্ষম, তবে টেবিলের জন্য নির্বাচিত শনাক্তকারী হিসেবে Primary key-ই প্রচলিত উত্তর।

**ভুল অপশন:** Foreign key অন্য টেবিলের সাথে সংযোগ করে। Composite key একাধিক কলাম মিলিয়ে গঠিত।

---

### ৩১. Which UML diagram is primarily used to represent the interactions between users and a software system?

- ক. Class Diagram
- খ. Sequence Diagram
- **গ. Use Case Diagram** ✅
- ঘ. Activity Diagram

**ব্যাখ্যা:** Use Case Diagram-এ actor (ব্যবহারকারী) এবং সিস্টেমের কার্যক্ষমতার মধ্যকার সম্পর্ক দেখানো হয়।

**ভুল অপশন:** Class diagram গঠন, Sequence diagram বার্তার সময়ক্রম, Activity diagram কাজের প্রবাহ দেখায়।

---

### ৩২. If you want to sort the results of a student list query based on their GPA from highest to lowest, which clause would you append?

- ক. GROUP BY GPA ASC
- **খ. ORDER BY GPA DESC** ✅
- গ. SORT BY GPA
- ঘ. HAVING GPA HIGHEST

**ব্যাখ্যা:** `ORDER BY ... DESC` বড় থেকে ছোট ক্রমে সাজায়। `ASC` মানে ছোট থেকে বড়।

**ভুল অপশন:** `SORT BY` SQL-এ নেই; `GROUP BY` সাজায় না, দল করে; `HAVING GPA HIGHEST` অবৈধ বাক্যগঠন।

---

### ৩৩. In an ER diagram, a rectangle represents:

- ক. Relationship
- খ. Attribute
- **গ. Entity** ✅
- ঘ. Primary Key

**ব্যাখ্যা:** ER diagram-এ আয়তক্ষেত্র = Entity, ডিম্বাকৃতি = Attribute, হীরক = Relationship। Primary key-এর নিচে দাগ দেওয়া থাকে।

---

### ৩৪. After groups have been established, SQL applies predicates in the **\_\_\_\_** clause, allowing aggregate functions to be used.

- **ক. Having** ✅
- খ. Where
- গ. With
- ঘ. Select

**ব্যাখ্যা:** `GROUP BY` দিয়ে দল তৈরির পর group-level শর্ত দিতে `HAVING` ব্যবহৃত হয় এবং এতে `SUM`, `COUNT`, `AVG`-এর মতো aggregate function চলে।

**ভুল অপশন:** `WHERE` group তৈরির আগে row ফিল্টার করে এবং aggregate function ব্যবহার করতে পারে না।

---

### ৩৫. Which language is used to manage databases?

- ক. HTML
- **খ. SQL** ✅
- গ. XML
- ঘ. JAVA

**ব্যাখ্যা:** SQL (Structured Query Language) relational database তৈরি, পরিবর্তন ও query করার ভাষা। HTML ওয়েবপেজ, XML ডেটা বিনিময়, Java সাধারণ প্রোগ্রামিং-এর ভাষা।

---

### ৩৬. Which command is used to remove a table?

- ক. DELETE
- **খ. DROP** ✅
- গ. REMOVE
- ঘ. Truncate

**ব্যাখ্যা:** `DROP TABLE` টেবিলের কাঠামোসহ পুরোটা মুছে দেয়।

⚠️ **নোট:** `TRUNCATE` টেবিলের সব row মোছে কিন্তু টেবিল-কাঠামো রেখে দেয়; `DELETE` শর্তসাপেক্ষে row মোছে। `REMOVE` SQL কমান্ড নয়।

---

### ৩৭. Which clause is executed first in an SQL query?

- ক. WHERE
- খ. SELECT
- **গ. FROM** ✅
- ঘ. ORDER BY

**ব্যাখ্যা:** SQL query-র যৌক্তিক execution ক্রম: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY। আগে কোন টেবিল থেকে ডেটা আসবে তা ঠিক হয়।

---

### ৩৮. Which of the following is a DML (Data Manipulation Language) command?

- ক. CREATE
- **খ. DELETE** ✅
- গ. DROP
- ঘ. ALTER

**ব্যাখ্যা:** DML ডেটা নিয়ে কাজ করে: INSERT, UPDATE, DELETE (এবং SELECT)। CREATE, DROP, ALTER হলো DDL (কাঠামো পরিবর্তন)।

---

### ৩৯. Which one make data access from a database faster?

- **ক. Indexing** ✅
- খ. Normalization
- গ. Denormalization
- ঘ. All of the above

**ব্যাখ্যা:** Index ডেটাবেসের search দ্রুত করে (বইয়ের সূচিপত্রের মতো), তাই ডেটা access-এর গতি বাড়ানোর প্রধান কৌশল Indexing।

⚠️ **নোট:** Denormalization-ও join কমিয়ে read দ্রুত করতে পারে। অন্যদিকে Normalization সাধারণত redundancy কমায়, access দ্রুত করে না (বরং join বাড়ায়)। তাই "All of the above" নিয়ে মতভেদের সুযোগ আছে। সবচেয়ে নিরাপদ ও প্রচলিত উত্তর Indexing।

---

### ৪০. Which of the following is a command of Data Definition Language (DDL)?

- ক. SELECT
- খ. INSERT
- গ. UPDATE
- **ঘ. CREATE** ✅

**ব্যাখ্যা:** DDL ডেটাবেসের কাঠামো সংজ্ঞায়িত করে: CREATE, ALTER, DROP, TRUNCATE। বাকি তিনটি DML।

---

### ৪১. Which of the following is the RAID configuration for achieving the highest-speed disk access at the cost of reliability?

- **ক. RAID 0** ✅
- খ. RAID 1
- গ. RAID 5
- ঘ. RAID 6

**ব্যাখ্যা:** RAID 0 striping ব্যবহার করে ডেটা একাধিক ডিস্কে ভাগ করে লেখে/পড়ে, তাই গতি সর্বোচ্চ। কিন্তু কোনো redundancy নেই, একটি ডিস্ক নষ্ট হলে সব ডেটা হারায়।

**ভুল অপশন:** RAID 1 (mirroring), RAID 5 (single parity), RAID 6 (double parity) সবাই reliability দেয় বলে গতি কিছুটা কমে।

---

### ৪২. In a relational database, which of the following represents a foreign key?

- ক. A field that uniquely identifies a record within its own table.
- **খ. A field that links one table to another by referencing the primary key of the other table.** ✅
- গ. A field that stores calculated results of expressions.
- ঘ. A field that stores non-key attributes.

**ব্যাখ্যা:** Foreign key একটি টেবিলের কলাম, যা অন্য টেবিলের primary key-কে রেফার করে দুই টেবিলের সম্পর্ক গড়ে।

**ভুল অপশন:** ক হলো Primary key-র সংজ্ঞা।

---

### ৪৩. Which of the following statements correctly explains the function of SQL's JOIN clause?

- **ক. It combines rows from two or more tables based on related columns** ✅
- খ. It groups records with identical values in specified columns
- গ. It retrieves only records that satisfy a given condition
- ঘ. It deletes redundant rows from a result set

**ব্যাখ্যা:** `JOIN` দুই বা ততোধিক টেবিলের সম্পর্কিত কলামের উপর ভিত্তি করে row একত্রিত করে।

**ভুল অপশন:** খ = GROUP BY, গ = WHERE, ঘ = DISTINCT-এর কাজ।

---

### ৪৪. Which of the following is a database key used to link one table to another?

- ক. Primary key
- খ. Candidate key
- **গ. Foreign key** ✅
- ঘ. Composite key

**ব্যাখ্যা:** দুই টেবিলকে যুক্ত করার key হলো Foreign key।

---

### ৪৫. Which of the following RAID levels allows data recovery if one disk fails?

- ক. RAID 0
- **খ. RAID 1** ✅
- **গ. RAID 5** ✅
- **ঘ. RAID 6** ✅

**ব্যাখ্যা:**

- RAID 1: mirroring, একটি ডিস্ক নষ্ট হলে অন্যটিতে কপি থাকে
- RAID 5: distributed parity, একটি ডিস্ক নষ্ট হলে parity থেকে ডেটা পুনরুদ্ধার হয়
- RAID 6: double parity, দুটি ডিস্ক নষ্ট হলেও পুনরুদ্ধার সম্ভব

⚠️ **নোট:** তিনটি অপশনই সঠিক। প্রশ্নটি ত্রুটিপূর্ণ; পরীক্ষার key-তে কোনটি ধরা হয়েছে তা নিশ্চিত নয়, তাই একটিকে আন্দাজে বসানো হয়নি। একমাত্র **RAID 0** ভুল।

**ভুল অপশন:** RAID 0-তে redundancy নেই, তাই একটি ডিস্ক নষ্ট হলে সব ডেটা চলে যায়।

---

### ৪৬. What is the prototype of a priority queue?

- **ক. Time sharing system** ✅
- খ. Batch processing system
- গ. Multitasking
- ঘ. None of these

**ব্যাখ্যা:** পাঠ্যবইয়ে priority queue-র উদাহরণ হিসেবে time-sharing system দেওয়া হয়, যেখানে প্রক্রিয়াগুলোকে অগ্রাধিকার অনুযায়ী CPU সময় বরাদ্দ করা হয়।

⚠️ **নোট:** এই প্রশ্নের তাত্ত্বিক ভিত্তি দুর্বল; Multitasking বা Batch processing-কেও কেউ যুক্তি দিতে পারে। এটি বহু MCQ বইয়ে ঐতিহ্যগতভাবে আসা উত্তর।

---

### ৪৭. How many children does a binary tree have?

- ক. 2
- খ. any number of children
- **গ. 0 or 1 or 2** ✅
- ঘ. 0 or 1

**ব্যাখ্যা:** Binary tree-এর প্রতিটি node-এর সর্বোচ্চ ২টি সন্তান থাকতে পারে: ০ (leaf), ১ বা ২।

**ভুল অপশন:** "2" শুধু full binary tree-র internal node-এর জন্য সত্য। "any number" সাধারণ tree-র জন্য। "0 or 1" দুই সন্তানের সম্ভাবনা বাদ দেয়।

---

### ৪৮. Binary heap data structure look like

- ক. Tree
- **খ. Complete binary tree** ✅
- গ. Graph
- ঘ. None of these

**ব্যাখ্যা:** Binary heap একটি complete binary tree (শেষ স্তর ছাড়া সব স্তর পূর্ণ এবং শেষ স্তরের node বামদিক থেকে বসে) যা heap property মেনে চলে। সাধারণত array দিয়ে বাস্তবায়ন করা হয়।

⚠️ **নোট:** Tree বললেও ভুল নয়, কিন্তু Complete binary tree সবচেয়ে নির্দিষ্ট উত্তর।

---

### ৪৯. The following numbers are inserted into an empty binary search tree in the given order: 10, 1, 3, 5, 15, 12, 16. What is the height of the binary search tree (the height is the maximum distance of a leaf node from the root)?

- ক. 2
- **খ. 3** ✅
- গ. 4
- ঘ. 6

**ব্যাখ্যা:** উচ্চতা = root থেকে সবচেয়ে দূরের leaf পর্যন্ত edge সংখ্যা।

**সমাধান:**

- root = 10
- 1 < 10 → বামে
- 3 > 1 → 1-এর ডানে
- 5 > 3 → 3-এর ডানে
- 15 > 10 → ডানে
- 12 < 15 → 15-এর বামে
- 16 > 15 → 15-এর ডানে
- বাম পথ: 10 → 1 → 3 → 5 = ৩টি edge
- ডান পথ: 10 → 15 → 12/16 = ২টি edge
- সর্বোচ্চ = ৩

**যাচাই:** সবচেয়ে গভীর leaf = 5, তার দূরত্ব root থেকে 3। ✔️

---

### ৫০. What is the maximum number of edges in a simple graph with 5 vertices?

- ক. 5
- **খ. 10** ✅
- গ. 15
- ঘ. 20

**ব্যাখ্যা:** Simple graph-এ loop ও parallel edge থাকে না। সর্বোচ্চ edge পাওয়া যায় complete graph-এ, যেখানে প্রতিটি শীর্ষ বাকি সব শীর্ষের সাথে যুক্ত।

**সমাধান:**

- সূত্র: n(n − 1) / 2
- n = 5
- = 5 × 4 / 2
- = 20 / 2
- = 10

**যাচাই:** C(5,2) = 10 (৫টি শীর্ষ থেকে ২টি করে বাছাই) ✔️
