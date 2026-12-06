# BB AD (ICT) EXAM NINE - DSA

> Subject: Data Structures & Algorithms (DSA)
> মোট প্রশ্ন: ৬০ টি
> Practice Mode

- মোট প্রশ্ন: ৬০টি (প্রতিটি ১ পয়েন্ট), মূল ক্রম অপরিবর্তিত

## ফাইলের শুরুতে: উত্তর-যাচাইয়ের সারসংক্ষেপ

| প্রশ্ন | কেন সতর্ক থাকতে হবে                                                                  | এই ফাইলে দেওয়া উত্তর |
| ------ | ------------------------------------------------------------------------------------ | --------------------- |
| ৫      | Rear যদি "পরের খালি ঘর" ধরা হতো তাহলে উত্তর ৩ হতো; প্রশ্নে rear = শেষ element, তাই ৪ | ৪                     |
| ২২     | B-tree order-এর সংজ্ঞা বইভেদে আলাদা (Knuth বনাম CLRS minimum degree)                 | ২                     |
| ২৬     | সঠিক উত্তর "not bipartite", তবে বাকি অপশনের ভুলগুলো খেয়াল রাখতে হবে                 | not bipartite         |
| ৩৬     | Binary search-এর worst case ১২ না ১৩, তা গণনার ধরনের ওপর নির্ভর করে                  | ১৩                    |
| ৪৯     | দুটি আলাদা shortest path আছে (দুটোরই দূরত্ব ১১)                                      | ১১                    |
| ৫৪     | "Polynomial time"-এ থাকা প্রমাণিত শুধু 2-colourable; বাকিগুলো NP-complete            | 2-colourable          |
| ৫৮     | Kahn's algorithm-এ stack দিলেও চলে, তবে অপশনে শুধু Queue-ই প্রচলিত উত্তর             | Queue                 |

---

### ১. একটি integer array a[10] (0-indexed) address 2000 থেকে শুরু, প্রতিটি int ৪ byte। a[7]-এর address কত?

- **ক. 2028** ✅
- খ. 2024
- গ. 2036
- ঘ. 2032

**ব্যাখ্যা:** 1D array-তে i-তম element-এর address = Base address + i × (element size)।

**সমাধান:**

- Base = 2000, i = 7, size = 4
- Address = 2000 + 7 × 4
- = 2000 + 28
- = 2028

**যাচাই:** a[0]=2000, a[1]=2004, a[2]=2008, a[3]=2012, a[4]=2016, a[5]=2020, a[6]=2024, a[7]=2028 ✔

**ভুল অপশন:** 2024 হলো a[6]-এর address, 2032 হলো a[8]-এর, 2036 হলো a[9]-এর।

---

### ২. int m[5][6] row-major order-এ address 1000 থেকে শুরু, প্রতিটি element ২ byte (0-indexed)। m[3][4]-এর address কত?

- ক. 1036
- খ. 1052
- **গ. 1044** ✅
- ঘ. 1028

**ব্যাখ্যা:** Row-major-এ address = Base + (i × কলামসংখ্যা + j) × size।

**সমাধান:**

- Base = 1000, i = 3, j = 4, কলামসংখ্যা = 6, size = 2
- আগের সারির element = 3 × 6 = 18
- এই সারিতে আগের element = 4
- মোট offset = 18 + 4 = 22 টি element
- Address = 1000 + 22 × 2 = 1000 + 44 = 1044

**যাচাই:** মোট element = 5 × 6 = 30, শেষ element (m[4][5]) offset 29 → 1058; m[3][4] offset 22 তার ভেতরে পড়ে ✔

**ভুল অপশন:** 1036 = offset 18 (m[3][0]), 1052 = offset 26 (m[4][2]), 1028 = offset 14 (m[2][2])। সবই ভুল ঘর।

---

### ৩. একটি singly linked list (n node) iteratively reverse করতে সময় ও অতিরিক্ত space কত লাগে?

- ক. O(log n) time, O(1) space
- **খ. O(n) time, O(1) space** ✅
- গ. O(n) time, O(n) space
- ঘ. O(n²) time, O(1) space

**ব্যাখ্যা:** তিনটি pointer (prev, curr, next) নিয়ে list একবার traverse করা হয়। প্রতিটি node-এর `next` pointer উল্টে দেওয়া হয়। তাই প্রতিটি node একবারই ছোঁয়া হয় → O(n) time। অতিরিক্ত শুধু তিনটি variable → O(1) space।

**ভুল অপশন:**

- O(log n) time সম্ভব নয়, কারণ প্রতিটি node অন্তত একবার দেখতে হবে।
- O(n) space লাগে recursive বা stack-ভিত্তিক পদ্ধতিতে, iterative-এ নয়।
- O(n²) কোনো প্রয়োজন নেই।

---

### ৪. কোন technique দিয়ে O(1) extra space-এ linked list-এর cycle detect করা যায়?

- ক. Huffman coding
- খ. Dijkstra's algorithm
- **গ. Floyd's tortoise and hare** ✅
- ঘ. Kadane's algorithm

**ব্যাখ্যা:** Floyd's cycle detection-এ দুটি pointer থাকে: slow (১ ধাপ) ও fast (২ ধাপ)। Cycle থাকলে fast একসময় slow-কে ধরে ফেলে। শুধু দুটি pointer লাগে, তাই O(1) space; সময় O(n)।

**ভুল অপশন:** Huffman coding হলো compression, Dijkstra হলো shortest path, Kadane হলো maximum subarray sum। কোনোটাই cycle detection-এর জন্য নয়।

---

### ৫. Circular queue-র array size ৮। Front index ৬ এবং rear (শেষ element) index ১। Queue-তে কয়টি element আছে?

- ক. 5
- খ. 3
- গ. 6
- **ঘ. 4** ✅

**ব্যাখ্যা:** Circular queue-তে index ঘুরে 0-তে ফিরে আসে (modulo)। Front থেকে rear পর্যন্ত element গুনতে হয়।

**সমাধান:**

- Front = 6, Rear = 1, Size = 8
- Element-এর index: 6 → 7 → 0 → 1
- গণনা = (rear − front + size) mod size + 1
- = (1 − 6 + 8) mod 8 + 1
- = 3 + 1 = 4

**যাচাই:** ঘরগুলো সরাসরি গুনলে: 6, 7, 0, 1 → ৪টি ✔

⚠️ **নোট:** প্রশ্নে স্পষ্ট বলা আছে rear হলো "last element"-এর index। কিছু বইয়ে rear মানে "পরের খালি ঘর" ধরা হয়; তখন হিসাব হতো (1 − 6 + 8) mod 8 = 3। কিন্তু এখানে সংজ্ঞা স্পষ্ট, তাই ৪।

**ভুল অপশন:** 3 হয় rear-কে পরের খালি ঘর ধরলে (ভুল সংজ্ঞা)। 5 ও 6 কোনো সংজ্ঞাতেই মেলে না।

---

### ৬. A + B \* C - D / E-এর postfix form কোনটি?

- ক. ABCDE/\*+-
- খ. AB+C\*DE/-
- গ. ABC\*+D/E-
- **ঘ. ABC\*+DE/-** ✅

**ব্যাখ্যা:** Precedence: `*` ও `/` উচ্চ, `+` ও `-` নিম্ন। একই precedence হলে বাঁ থেকে ডানে।

**সমাধান:**

- প্রথমে গুণ: B _ C → BC_
- প্রথমে ভাগ: D / E → DE/
- এখন: A + (BC*) → ABC*+
- সবশেষে: (ABC*+) − (DE/) → ABC*+DE/-

**যাচাই:** ABC\*+DE/- evaluate করলে A + (B×C) − (D÷E) মেলে ✔

**ভুল অপশন:**

- ক: এটি A + (B × (C − (D / E)))-এর মতো ভুল grouping দেখায়।
- খ: এতে (A + B) আগে হয়, যা precedence ভাঙে।
- গ: এটি (A + B×C) / D − E-এর postfix, মূল expression নয়।

---

### ৭. Postfix expression `5 6 2 + * 12 4 / -`-এর মান কত?

- ক. 42
- খ. 40
- গ. 27
- **ঘ. 37** ✅

**ব্যাখ্যা:** Postfix-এ stack ব্যবহার হয়: operand push, operator এলে দুটি pop করে হিসাব করে ফলাফল push।

**সমাধান:**

- Push 5, 6, 2 → stack: 5, 6, 2
- `+` → 6 + 2 = 8 → stack: 5, 8
- `*` → 5 × 8 = 40 → stack: 40
- Push 12, 4 → stack: 40, 12, 4
- `/` → 12 ÷ 4 = 3 → stack: 40, 3
- `-` → 40 − 3 = 37

**যাচাই:** Infix রূপ: 5 × (6 + 2) − 12 ÷ 4 = 40 − 3 = 37 ✔

**ভুল অপশন:** 40 হলো শেষ `-` বাদ দিলে পাওয়া মান। 42 ও 27 কোনো ধাপেই আসে না।

---

### ৮. 1, 2, 3, 4 এই ক্রমে push করা হলো এবং যেকোনো সময় pop হতে পারে। কয়টি আলাদা pop order সম্ভব?

- ক. 16
- খ. 24
- **গ. 14** ✅
- ঘ. 10

**ব্যাখ্যা:** n টি element ক্রমানুযায়ী push হলে সম্ভাব্য valid pop order-এর সংখ্যা n-তম Catalan number।

**সূত্র:** C(n) = (2n)! / ((n + 1)! × n!)

**সমাধান:**

- n = 4
- C(4) = 8! / (5! × 4!)
- = 40320 / (120 × 24)
- = 40320 / 2880 = 14

**যাচাই:** Catalan ক্রম: 1, 1, 2, 5, 14 → n = 4-এ 14 ✔

**ভুল অপশন:** 24 = 4! হতো যদি যেকোনো permutation সম্ভব হতো, কিন্তু stack-এ কিছু order অসম্ভব (যেমন 3, 1, 2, 4 বা 4, 1, 2, 3 ইত্যাদি)।

---

### ৯. দুটি stack দিয়ে queue বানালে dequeue-এর amortised cost কত?

- ক. O(log n)
- খ. O(n²)
- গ. O(n)
- **ঘ. O(1)** ✅

**ব্যাখ্যা:** Enqueue হয় inbox stack-এ। Dequeue-এর সময় outbox খালি থাকলে inbox-এর সব element outbox-এ ঢেলে দেওয়া হয়। কোনো element সর্বোচ্চ একবার inbox-এ push, একবার outbox-এ push ও একবার pop হয়। অর্থাৎ n টি operation-এ মোট কাজ O(n), তাই গড়ে প্রতি operation O(1)।

**ভুল অপশন:** একটি নির্দিষ্ট dequeue-এ O(n) লাগতে পারে (worst case), কিন্তু amortised নয়। O(log n) বা O(n²)-এর কোনো ভিত্তি নেই।

---

### ১০. Undirected graph-এর edge: A-B, A-C, B-D, C-D, D-E। Neighbour alphabetical order-এ visit হয়। A থেকে BFS order কোনটি?

- ক. A D B C E
- **খ. A B C D E** ✅
- গ. A B D C E
- ঘ. A C B D E

**ব্যাখ্যা:** BFS queue ব্যবহার করে; এক level শেষ করে পরের level-এ যায়।

**সমাধান:**

- Adjacency: A → B, C; B → A, D; C → A, D; D → B, C, E; E → D
- Queue: [A] → A visit
- A-এর neighbour B, C enqueue → [B, C]
- B visit; B-এর নতুন neighbour D → [C, D]
- C visit; C-এর neighbour D আগেই queued → [D]
- D visit; নতুন neighbour E → [E]
- E visit
- Order: A, B, C, D, E

**ভুল অপশন:** "A D B C E" ও "A C B D E" alphabetical neighbour-নিয়ম ভাঙে। "A B D C E" হলো DFS order (পরের প্রশ্ন দেখুন), BFS নয়।

---

### ১১. একই graph (A-B, A-C, B-D, C-D, D-E), alphabetical neighbour। A থেকে DFS order কোনটি?

- **ক. A B D C E** ✅
- খ. A C D B E
- গ. A B C D E
- ঘ. A B D E C

**ব্যাখ্যা:** DFS যতদূর সম্ভব গভীরে যায়, তারপর backtrack করে।

**সমাধান:**

- A visit → A-এর neighbour: B, C → আগে B
- B visit → B-এর neighbour: A (visited), D → D
- D visit → D-এর neighbour: B (visited), C, E → আগে C (alphabetical)
- C visit → C-এর neighbour: A, D সবই visited → backtrack D-তে
- D-এর পরের neighbour E → E visit
- Order: A, B, D, C, E

**ভুল অপশন:** "A B D E C" ঘটতো যদি D থেকে আগে E যাওয়া হতো, কিন্তু alphabetical-এ C আগে। "A B C D E" হলো BFS। "A C D B E" শুরুতেই C-তে গেছে, যা নিয়ম ভাঙে।

---

### ১২. ৩১টি node-এর binary tree-এর সম্ভাব্য সর্বনিম্ন height কত? (একক node-এর height = 0)

- ক. 16
- খ. 3
- গ. 5
- **ঘ. 4** ✅

**ব্যাখ্যা:** Height h-এর binary tree-তে সর্বোচ্চ node = 2^(h+1) − 1। Perfect binary tree-তে height সবচেয়ে কম হয়।

**সমাধান:**

- 2^(h+1) − 1 ≥ 31
- 2^(h+1) ≥ 32
- h + 1 ≥ 5
- h ≥ 4

**যাচাই:** h = 4 হলে সর্বোচ্চ 2^5 − 1 = 31 ✔; h = 3 হলে সর্বোচ্চ 15 < 31 ✘

**ভুল অপশন:** 3-এ সর্বোচ্চ ১৫টি node ধরে, তাই ৩১টি আঁটে না। 5 ও 16 minimum নয়।

---

### ১৩. একটি binary tree-এর preorder 1 2 4 5 3 6 এবং inorder 4 2 5 1 6 3। তার postorder কোনটি?

- **ক. 4 5 2 6 3 1** ✅
- খ. 4 5 2 3 6 1
- গ. 5 4 2 6 3 1
- ঘ. 4 2 5 6 3 1

**ব্যাখ্যা:** Preorder-এর প্রথম element root। Inorder-এ root-এর বাঁ দিক বাম subtree, ডান দিক ডান subtree।

**সমাধান:**

- Root = 1 (preorder-এর প্রথম)
- Inorder: বাম = {4, 2, 5}, ডান = {6, 3}
- বাম subtree preorder: 2 4 5 → root 2; inorder 4 2 5 → বাম 4, ডান 5
- ডান subtree preorder: 3 6 → root 3; inorder 6 3 → বাম 6
- Postorder = বাম, ডান, root
- বাম: 4, 5, 2
- ডান: 6, 3
- Root: 1
- ফল: 4 5 2 6 3 1

**যাচাই:** Postorder-এর শেষ element root (1) ✔; preorder 1 2 4 5 3 6 পুনরায় গঠন করলে মেলে ✔

**ভুল অপশন:** "4 5 2 3 6 1"-এ 3-এর আগে 6 আসা উচিত (6 হলো 3-এর বাম সন্তান)। বাকি দুটিতে 4, 5, 2-এর ক্রম ভুল।

---

### ১৪. 8, 3, 10, 1, 6, 14, 4, 7, 13 key খালি BST-তে insert করা হলো। 6-এর inorder successor কত?

- ক. 4
- খ. 10
- গ. 8
- **ঘ. 7** ✅

**ব্যাখ্যা:** কোনো node-এর ডান subtree থাকলে inorder successor হলো সেই ডান subtree-র সবচেয়ে ছোট (leftmost) node।

**সমাধান:**

- BST গঠন: 8 root; 3 বামে, 10 ডানে; 1 ও 6 হলো 3-এর বাম ও ডান; 14 হলো 10-এর ডান; 4 ও 7 হলো 6-এর বাম ও ডান; 13 হলো 14-এর বাম
- 6-এর ডান subtree = {7}
- Leftmost = 7

**যাচাই:** Inorder: 1, 3, 4, 6, 7, 8, 10, 13, 14 → 6-এর পরের মান 7 ✔

**ভুল অপশন:** 4 হলো 6-এর predecessor। 8 হতো যদি 6-এর ডান subtree না থাকতো (তখন ancestor-এ যেতে হতো)। 10 কোনোভাবেই 6-এর ঠিক পরে আসে না।

---

### ১৫. 8, 3, 10, 1, 6, 14, 4, 7, 13 দিয়ে গঠিত BST-এর height (root থেকে leaf পর্যন্ত সর্বোচ্চ edge সংখ্যা) কত?

- **ক. 3** ✅
- খ. 2
- গ. 5
- ঘ. 4

**ব্যাখ্যা:** Height = সবচেয়ে দীর্ঘ root-to-leaf পথের edge সংখ্যা।

**সমাধান:**

- পথ ১: 8 → 3 → 6 → 4 = ৩ edge
- পথ ২: 8 → 3 → 6 → 7 = ৩ edge
- পথ ৩: 8 → 10 → 14 → 13 = ৩ edge
- সর্বোচ্চ = 3

**যাচাই:** চতুর্থ স্তরে (depth 3) 4, 7, 13 আছে, depth 4-এ কিছু নেই ✔

**ভুল অপশন:** 4 হতো যদি node সংখ্যা (level সংখ্যা) গোনা হতো, edge নয়। 2 ও 5 কোনো পথের সাথেই মেলে না।

---

### ১৬. একই BST-তে (8, 3, 10, 1, 6, 14, 4, 7, 13) node 3 delete করে তার inorder successor দিয়ে প্রতিস্থাপন করা হলো। Root-এর নতুন বাম সন্তান কত?

- ক. 1
- খ. 6
- **গ. 4** ✅
- ঘ. 7

**ব্যাখ্যা:** দুই সন্তানওয়ালা node delete করলে inorder successor (ডান subtree-র সবচেয়ে ছোট মান) দিয়ে প্রতিস্থাপন করা হয়।

**সমাধান:**

- Node 3-এর সন্তান: 1 (বাম), 6 (ডান)
- ডান subtree = 6-এর subtree; তার leftmost = 4
- Successor = 4
- 3-এর জায়গায় 4 বসে; পুরনো 4 (leaf) মুছে যায়
- নতুন বাম সন্তান (root 8-এর) = 4

**যাচাই:** নতুন subtree: 4 root, বামে 1, ডানে 6 (6-এর ডানে 7)। BST property বজায় আছে ✔

⚠️ **নোট:** Inorder predecessor ব্যবহার করলে উত্তর হতো 1। কিন্তু প্রশ্নে স্পষ্ট "inorder successor" বলা আছে।

**ভুল অপশন:** 1 হলো predecessor-পদ্ধতির উত্তর। 6 ও 7 কোনো পদ্ধতিতেই প্রতিস্থাপনকারী হয় না।

---

### ১৭. খালি AVL tree-তে 10, 20, 30 insert করা হলো। ভারসাম্য ফেরাতে কোন rotation লাগে?

- ক. Left-right double rotation
- খ. Right-left double rotation
- **গ. Single left rotation (RR case)** ✅
- ঘ. Single right rotation

**ব্যাখ্যা:** 10 → 20 → 30 সবই ডান দিকে ঝুঁকে যায় (Right-Right case)। 10-এর balance factor হয় −2। RR case-এর সমাধান একটি single left rotation; 20 root হয়, 10 বামে ও 30 ডানে।

**ভুল অপশন:** Double rotation লাগে যখন সন্তানটি উল্টো দিকে ঝুঁকে থাকে (LR বা RL)। Single right rotation লাগে LL case-এ।

---

### ১৮. খালি AVL tree-তে 30, 10, 20 insert করা হলো। কোন rotation ভারসাম্য ফেরায়?

- ক. No rotation needed
- খ. Single right rotation
- **গ. Left-right double rotation** ✅
- ঘ. Single left rotation

**ব্যাখ্যা:** 30 root, 10 তার বামে, 20 হলো 10-এর ডান সন্তান। এটি Left-Right (LR) case। 30-এর balance factor +2, আর বাম সন্তান 10 ডান দিকে ঝুঁকে আছে। সমাধান: আগে 10-এ left rotation, তারপর 30-এ right rotation। ফলে 20 root হয়।

**ভুল অপশন:** শুধু single right rotation করলে 10 root হবে আর 20 তার ডানে থেকে যাবে, ভারসাম্য আসবে না। Single left rotation RR case-এর জন্য।

---

### ১৯. Height ৬-এর AVL tree-তে সর্বনিম্ন node সংখ্যা কত? (একক node-এর height = 0)

- ক. 32
- খ. 20
- **গ. 33** ✅
- ঘ. 64

**ব্যাখ্যা:** Minimum node-এর AVL tree-তে বাম ও ডান subtree-র height-এর পার্থক্য ঠিক ১ থাকে।

**সূত্র:** N(h) = N(h − 1) + N(h − 2) + 1, যেখানে N(0) = 1, N(1) = 2

**সমাধান:**

- N(0) = 1
- N(1) = 2
- N(2) = 2 + 1 + 1 = 4
- N(3) = 4 + 2 + 1 = 7
- N(4) = 7 + 4 + 1 = 12
- N(5) = 12 + 7 + 1 = 20
- N(6) = 20 + 12 + 1 = 33

**যাচাই:** N(h) = F(h + 3) − 1 (Fibonacci), F(9) = 34 → 34 − 1 = 33 ✔

**ভুল অপশন:** 20 হলো height ৫-এর minimum। 32 ও 64 কোনো সূত্রেই আসে না।

---

### ২০. Max-heap array [50, 30, 40, 10, 20]-এ 60 insert করলে ফলাফল array কী হবে?

- ক. [60, 30, 40, 10, 20, 50]
- খ. [50, 30, 40, 10, 20, 60]
- গ. [60, 50, 40, 10, 20, 30]
- **ঘ. [60, 30, 50, 10, 20, 40]** ✅

**ব্যাখ্যা:** Insert-এ নতুন মান শেষে বসে, তারপর parent-এর চেয়ে বড় হলে উপরে swap (sift-up) করা হয়। 0-indexed array-তে index i-এর parent = (i − 1) / 2 (floor)।

**সমাধান:**

- 60 বসে index 5 → [50, 30, 40, 10, 20, 60]
- Index 5-এর parent = (5 − 1)/2 = 2 → মান 40; 60 > 40 → swap → [50, 30, 60, 10, 20, 40]
- Index 2-এর parent = (2 − 1)/2 = 0 → মান 50; 60 > 50 → swap → [60, 30, 50, 10, 20, 40]
- Root-এ পৌঁছে গেছে, থামো

**যাচাই:** প্রতিটি parent ≥ সন্তান: 60 ≥ 30, 50; 30 ≥ 10, 20; 50 ≥ 40 ✔

**ভুল অপশন:** খ-তে কোনো swap হয়নি (max-heap ভাঙা)। ক ও গ-তে ভুল জায়গায় swap হয়েছে বা 40-কে অযথা সরানো হয়েছে।

---

### ২১. n টি অসাজানো element থেকে bottom-up heapify দিয়ে binary heap বানাতে সময় কত?

- ক. Θ(n log n)
- খ. Θ(n²)
- **গ. Θ(n)** ✅
- ঘ. Θ(log n)

**ব্যাখ্যা:** Bottom-up (Floyd's) build-heap-এ শুধু non-leaf node-এ heapify করা হয়। Height h-এ node প্রায় n / 2^(h+1) টি, প্রতিটির খরচ O(h)।

**সমাধান:**

- মোট খরচ = Σ (h = 0 থেকে log n) [ n / 2^(h+1) × h ]
- = n × Σ (h / 2^(h+1))
- Σ h / 2^h = 2 (convergent series)
- সুতরাং মোট = O(n)

**ভুল অপশন:** Θ(n log n) হলো প্রতিটি element আলাদা insert করে heap বানানোর খরচ। Θ(n²) ও Θ(log n) এখানে খাটে না।

---

### ২২. Order ৫-এর B-tree-তে non-root node-এ সর্বনিম্ন key সংখ্যা কত?

- ক. 1
- খ. 4
- **গ. 2** ✅
- ঘ. 3

**ব্যাখ্যা:** Knuth-এর সংজ্ঞায় order m মানে একটি node-এ সর্বোচ্চ m টি child। Non-root node-এ সর্বনিম্ন child = ⌈m / 2⌉, তাই সর্বনিম্ন key = ⌈m / 2⌉ − 1।

**সমাধান:**

- m = 5
- সর্বনিম্ন child = ⌈5 / 2⌉ = 3
- সর্বনিম্ন key = 3 − 1 = 2

**যাচাই:** সর্বোচ্চ key = m − 1 = 4; সর্বনিম্ন 2 (অর্ধেক বা তার বেশি ভর্তি) ✔

⚠️ **নোট:** কিছু বই (যেমন CLRS) "minimum degree t" ব্যবহার করে, সেখানে t = 5 হলে সর্বনিম্ন key = t − 1 = 4 হয়। এই প্রশ্নে "order" শব্দটি এসেছে, তাই সাধারণ (Knuth) সংজ্ঞায় উত্তর ২ ধরা হলো। পরীক্ষায় বইয়ের সংজ্ঞা দেখে নেওয়া ভালো।

**ভুল অপশন:** 4 হলো CLRS-এর (t = 5) উত্তর। 3 ও 1 কোনো প্রচলিত সংজ্ঞায় মেলে না।

---

### ২৩. একটি graph-এ ১০০০টি vertex ও ২০০০টি edge। কোন representation বেশি space-efficient?

- ক. Both use equal space
- **খ. Adjacency list** ✅
- গ. Incidence matrix only
- ঘ. Adjacency matrix

**ব্যাখ্যা:** Adjacency list-এ space O(V + E), আর adjacency matrix-এ O(V²)।

**সমাধান:**

- Adjacency list ≈ 1000 + 2 × 2000 = 5000 entry (undirected-এ প্রতিটি edge দুইবার)
- Adjacency matrix = 1000 × 1000 = 1,000,000 entry
- 5000 ≪ 1,000,000

**যাচাই:** Sparse graph (E ≪ V²) → list ভালো; এখানে E = 2000 ≪ V² = 10⁶ ✔

**ভুল অপশন:** Matrix space-এর দিক থেকে অনেক বেশি। Incidence matrix হবে V × E = 1000 × 2000 = 2,000,000, সেটিও বড়।

---

### ২৪. একটি undirected graph-এর degree sequence 3, 3, 2, 2, 2। কয়টি edge আছে?

- **ক. 6** ✅
- খ. 12
- গ. 7
- ঘ. 5

**ব্যাখ্যা:** Handshaking lemma: সব vertex-এর degree-র যোগফল = 2 × (edge সংখ্যা)।

**সমাধান:**

- Degree sum = 3 + 3 + 2 + 2 + 2 = 12
- 2E = 12
- E = 6

**যাচাই:** Degree sum জোড় সংখ্যা (12) ✔, সুতরাং graph সম্ভব।

**ভুল অপশন:** 12 হলো degree sum, edge সংখ্যা নয়। ৭ ও ৫ কোনো সূত্রে আসে না।

---

### ২৫. DAG-এর edge: A→B, A→C, B→D, C→D। কয়টি valid topological order আছে?

- **ক. 2** ✅
- খ. 3
- গ. 4
- ঘ. 1

**ব্যাখ্যা:** Topological order-এ প্রতিটি edge u→v-তে u আগে আসবে।

**সমাধান:**

- A-এর কোনো incoming edge নেই → সবার আগে
- D-এর দুটি incoming edge (B, C থেকে) → সবার শেষে
- মাঝে B ও C স্বাধীন, দুই ক্রমেই চলে
- Order ১: A, B, C, D
- Order ২: A, C, B, D
- মোট = 2

**যাচাই:** B ও C-এর মধ্যে কোনো edge নেই, তাই তাদের সম্ভাব্য ক্রম 2! = 2 ✔

**ভুল অপশন:** 1 বললে B/C-এর স্বাধীনতা ধরা হয়নি। 3 বা 4 সম্ভব নয়, কারণ A প্রথমে ও D শেষে স্থির।

---

### ২৬. একটি graph-এ দৈর্ঘ্য ৫-এর একটি cycle আছে। কোন বক্তব্য সত্য?

- **ক. It is not bipartite** ✅
- খ. It has no spanning tree
- গ. It is bipartite
- ঘ. It is a tree

**ব্যাখ্যা:** একটি graph bipartite হওয়ার শর্ত: তাতে কোনো odd-length cycle থাকবে না। দৈর্ঘ্য ৫ (বিজোড়) এমন cycle আছে, তাই graph bipartite নয়।

**ভুল অপশন:**

- খ: Connected graph-এ cycle থাকলেও spanning tree থাকে (cycle-এর একটি edge বাদ দিলেই হয়)।
- গ: Odd cycle থাকলে bipartite হওয়া অসম্ভব।
- ঘ: Tree-তে কোনো cycle থাকে না।

---

### ২৭. Size ৭-এর hash table-এ h(k) = k mod 7 ও chaining ব্যবহার করে 10, 17, 24, 5, 12 insert করা হলো। সবচেয়ে লম্বা chain-এর দৈর্ঘ্য কত?

- ক. 5
- **খ. 3** ✅
- গ. 4
- ঘ. 2

**সমাধান:**

- 10 mod 7 = 3
- 17 mod 7 = 3
- 24 mod 7 = 3
- 5 mod 7 = 5
- 12 mod 7 = 5
- Slot 3-এ chain: 10 → 17 → 24 (দৈর্ঘ্য ৩)
- Slot 5-এ chain: 5 → 12 (দৈর্ঘ্য ২)
- সর্বোচ্চ = 3

**যাচাই:** মোট key = 3 + 2 = 5 ✔

**ব্যাখ্যা:** Chaining-এ একই hash মানের key একই slot-এর linked list-এ জমা হয়।

---

### ২৮. Size ১০-এর table-এ h(k) = k mod 10 ও linear probing। ক্রমানুসারে 27, 18, 29, 28, 39 insert করার পর key 39 কোন index-এ থাকবে?

- ক. 9
- খ. 0
- **গ. 1** ✅
- ঘ. 2

**ব্যাখ্যা:** Linear probing-এ ঘর ভরা থাকলে পরের ঘর (index + 1) mod size দেখা হয়।

**সমাধান:**

- 27 → 27 mod 10 = 7 → খালি → index 7
- 18 → 8 → খালি → index 8
- 29 → 9 → খালি → index 9
- 28 → 8 ভরা, 9 ভরা, 0 খালি → index 0
- 39 → 9 ভরা, 0 ভরা, 1 খালি → index 1

**যাচাই:** Table: [0]=28, [1]=39, [7]=27, [8]=18, [9]=29 ✔

---

### ২৯. ১০০ × ১০০ sparse matrix-এ ৫০টি non-zero entry triplet form-এ (row, column, value) রাখা হলো। Header বাদে কয়টি মান সংরক্ষিত হয়?

- **ক. 150** ✅
- খ. 100
- গ. 10000
- ঘ. 50

**ব্যাখ্যা:** Triplet form-এ প্রতিটি non-zero entry-র জন্য ৩টি মান: row, column, value।

**সমাধান:**

- Entry সংখ্যা = 50
- প্রতিটিতে মান = 3
- মোট = 50 × 3 = 150

**ভুল অপশন:** 10000 হলো পুরো matrix (100 × 100) সংরক্ষণের মান। 50 শুধু entry-র সংখ্যা। 100 কোনো হিসাবে আসে না।

---

### ৩০. সম্পূর্ণ skewed BST (n node)-এ recursive inorder traversal কত call-stack space ব্যবহার করে?

- ক. O(log n)
- খ. O(1)
- গ. O(n²)
- **ঘ. O(n)** ✅

**ব্যাখ্যা:** Recursion-এর stack depth = tree-র height। সম্পূর্ণ skewed tree-এ (লিংকড লিস্টের মতো) height = n − 1, তাই একসাথে n টি call stack-এ জমতে পারে → O(n)।

**ভুল অপশন:** O(log n) হয় balanced tree-তে। O(1) হতো Morris traversal-এ (recursion নেই)। O(n²) কোনো কারণে আসে না।

---

### ৩১. f(n) = 3n² + 10n + 5-এর time complexity কত?

- **ক. Θ(n²)** ✅
- খ. Θ(n³)
- গ. Θ(10n)
- ঘ. Θ(n)

**ব্যাখ্যা:** Big-Theta-তে সর্বোচ্চ ঘাতের পদ রাখা হয় এবং ধ্রুবক সহগ বাদ যায়। এখানে সর্বোচ্চ পদ 3n² → Θ(n²)।

**যাচাই:** 3n² ≤ f(n) ≤ 18n² (n ≥ 1-এর জন্য), তাই f(n) = Θ(n²) ✔

**ভুল অপশন:** Θ(n³) বড় হয়ে যায় (upper bound আছে, tight নয়)। Θ(10n) লেখা যায় না, কারণ Θ-এ ধ্রুবক রাখা হয় না এবং এটি ছোট। Θ(n) খুব ছোট।

---

### ৩২. `for (i = 1; i < n; i *= 2) { ... }`-এর time complexity কত?

- ক. O(n)
- খ. O(√n)
- **গ. O(log n)** ✅
- ঘ. O(n log n)

**ব্যাখ্যা:** প্রতি iteration-এ i দ্বিগুণ হয়: 1, 2, 4, 8, …। i-তে n ছোঁয়ার জন্য k ধাপে 2^k ≥ n লাগে।

**সমাধান:**

- 2^k ≥ n
- k ≥ log₂ n
- ধাপ সংখ্যা = O(log n)

**ভুল অপশন:** O(n) হতো i++ হলে। O(√n) হতো i × i < n ধরনের লুপে। O(n log n) হতো নেস্টেড লুপে।

---

### ৩৩. `for (i = 1; i <= n; i++) for (j = 1; j <= n; j += i) { ... }`-এর time complexity কত?

- **ক. O(n log n)** ✅
- খ. O(log n)
- গ. O(n²)
- ঘ. O(n)

**ব্যাখ্যা:** ভেতরের লুপে j প্রতিবার i করে বাড়ে, তাই i-র মানের জন্য ভেতরের লুপ n / i বার চলে।

**সমাধান:**

- i = 1 → n বার
- i = 2 → n/2 বার
- i = 3 → n/3 বার
- …
- মোট = n × (1 + 1/2 + 1/3 + … + 1/n)
- = n × Hₙ (harmonic number)
- Hₙ ≈ ln n
- মোট ≈ n ln n = O(n log n)

**যাচাই:** n = 4 হলে ভেতরের মোট iteration = 4 + 2 + 2 + 1 = 9; 4 × H₄ ≈ 8.3 (ceiling-এর কারণে সামান্য ব্যবধান), বড় n-এ n log n-এ মেলে ✔

**ভুল অপশন:** O(n²) হতো যদি j++ হতো। O(n) হলে harmonic sum ধ্রুবক ধরা হতো, যা ভুল।

---

### ৩৪. T(n) = 2T(n/2) + n² সমাধান করো।

- **ক. Θ(n²)** ✅
- খ. Θ(n³)
- গ. Θ(n² log n)
- ঘ. Θ(n log n)

**ব্যাখ্যা:** Master theorem: T(n) = aT(n/b) + f(n)।

**সমাধান:**

- a = 2, b = 2, f(n) = n²
- n^(log_b a) = n^(log₂ 2) = n¹ = n
- f(n) = n² = Ω(n^(1 + ε)) (ε = 1)
- Regularity condition: a·f(n/b) = 2(n/2)² = n²/2 ≤ (1/2)·n² ✔
- Case 3 প্রযোজ্য → T(n) = Θ(f(n)) = Θ(n²)

**যাচাই:** Recursion tree-তে root-এ n², পরের level-এ 2 × (n/2)² = n²/2, তারপর n²/4, … জ্যামিতিক ক্রমহ্রাসমান; যোগফল ≈ 2n² = Θ(n²) ✔

**ভুল অপশন:** Θ(n log n) হতো যদি f(n) = n হতো। Θ(n² log n) Case 2-এর উত্তর (f(n) = n^(log_b a) হলে)। Θ(n³) অতিরিক্ত বড়।

---

### ৩৫. T(n) = 4T(n/2) + n log n সমাধান করো।

- **ক. Θ(n²)** ✅
- খ. Θ(n² log n)
- গ. Θ(n³)
- ঘ. Θ(n log n)

**ব্যাখ্যা:** Master theorem প্রয়োগ।

**সমাধান:**

- a = 4, b = 2, f(n) = n log n
- n^(log₂ 4) = n²
- f(n) = n log n = O(n^(2 − ε)) যেকোনো ε < 1-এর জন্য (যেমন ε = 0.5: n log n = O(n^1.5))
- Case 1 প্রযোজ্য → T(n) = Θ(n^(log_b a)) = Θ(n²)

**যাচাই:** Recursion tree: leaf level-এ n² কাজ, উপরের level-এ ক্রমে n log n, 4·(n/2)log(n/2), … যা ছোট; মোট leaf-এর কাজে প্রভাবিত → Θ(n²) ✔

**ভুল অপশন:** Θ(n² log n) হতো যদি f(n) = n² হতো (Case 2)। Θ(n³) ও Θ(n log n) tight bound নয়।

---

### ৩৬. ৪০৯৬টি element-এর sorted array-তে binary search-এ সর্বোচ্চ কয়টি comparison লাগে?

- ক. 11
- খ. 4096
- গ. 12
- **ঘ. 13** ✅

**ব্যাখ্যা:** Binary search প্রতিবার search space অর্ধেক করে। Worst case-এ comparison সংখ্যা = ⌊log₂ n⌋ + 1।

**সূত্র:** Worst-case comparison = ⌊log₂ n⌋ + 1 (অথবা ⌈log₂(n + 1)⌉)

**সমাধান:**

- n = 4096 = 2¹²
- ⌊log₂ 4096⌋ = 12
- Comparison = 12 + 1 = 13

**যাচাই:** Search space: 4096 → 2048 → 1024 → … → 1 (12 বার অর্ধেক করা), শেষ 1 element-এর জন্য আরও একটি comparison → মোট 13 ✔

⚠️ **নোট:** অনেক বইয়ে শুধু "log₂ n = 12" বলা হয় (asymptotic বোঝাতে)। কিন্তু প্রশ্ন সঠিক সংখ্যা চেয়েছে, আর সঠিক worst-case সংখ্যা 13। অপশনে 12 ও 13 দুটোই আছে বলে সতর্ক থাকতে হবে। গণনা-ভিত্তিক MCQ-তে 13 ধরাই নিরাপদ।

**ভুল অপশন:** 11 খুব কম। 4096 হলো linear search-এর worst case। 12 হলো শুধু ⌊log₂ n⌋, শেষ আর এক ধাপ বাদ পড়ে।

---

### ৩৭. 5, 1, 4, 2, 8-এ bubble sort কয়টি swap করে?

- ক. 3
- **খ. 4** ✅
- গ. 5
- ঘ. 6

**ব্যাখ্যা:** Bubble sort প্রতিটি adjacent inversion একটি করে swap-এ ঠিক করে। তাই মোট swap = inversion সংখ্যা।

**সমাধান:**

- Inversion জোড়া (বড়, ছোট ডানে): (5,1), (5,4), (5,2), (4,2)
- (8 কোনো inversion তৈরি করে না)
- মোট = 4

**যাচাই (সরাসরি simulate):**

- Pass 1: (5,1) swap → 1,5,4,2,8; (5,4) swap → 1,4,5,2,8; (5,2) swap → 1,4,2,5,8; (5,8) কিছু নয় → ৩ swap
- Pass 2: (1,4) নয়; (4,2) swap → 1,2,4,5,8 → ১ swap
- Pass 3: কোনো swap নয়
- মোট = 3 + 1 = 4 ✔

---

### ৩৮. 4, 3, 2, 1-এ insertion sort-এ কয়টি element shift লাগে?

- **ক. 6** ✅
- খ. 10
- গ. 4
- ঘ. 3

**ব্যাখ্যা:** Insertion sort-এ মোট shift = inversion সংখ্যা। এটি reverse-sorted array, তাই সব জোড়া inversion।

**সমাধান:**

- n = 4 হলে inversion = n(n − 1)/2 = 4 × 3 / 2 = 6

**যাচাই (সরাসরি):**

- 3 insert করতে: 4-কে ডানে shift → ১ shift → 3, 4, 2, 1
- 2 insert করতে: 4 ও 3 shift → ২ shift → 2, 3, 4, 1
- 1 insert করতে: 4, 3, 2 shift → ৩ shift → 1, 2, 3, 4
- মোট = 1 + 2 + 3 = 6 ✔

**ভুল অপশন:** 10 হলো n = 5-এর inversion (5 × 4 / 2)। 4 ও 3 অসম্পূর্ণ গণনা।

---

### ৩৯. 64, 25, 12, 22, 11-এ selection sort চালালে দুই pass-এর পর array কী হবে?

- ক. 12, 11, 25, 22, 64
- খ. 11, 12, 22, 25, 64
- গ. 11, 25, 12, 22, 64
- **ঘ. 11, 12, 25, 22, 64** ✅

**ব্যাখ্যা:** Selection sort প্রতি pass-এ অবশিষ্ট অংশের সবচেয়ে ছোট element খুঁজে সামনের ঘরের সাথে swap করে।

**সমাধান:**

- শুরু: [64, 25, 12, 22, 11]
- Pass 1: ছোট = 11 (index 4); index 0-এর সাথে swap → [11, 25, 12, 22, 64]
- Pass 2: index 1 থেকে ছোট = 12 (index 2); index 1-এর সাথে swap → [11, 12, 25, 22, 64]

**যাচাই:** প্রথম দুটি ঘর (11, 12) সবচেয়ে ছোট দুটি মান ✔

**ভুল অপশন:** খ হলো তিন pass-এর পরের অবস্থা। গ-তে pass 2 হয়নি। ক-তে 12 ও 11-এর ক্রম ভুল (11 আগে আসা উচিত)।

---

### ৪০. Last element-কে pivot ধরে Lomuto partition 10, 80, 30, 90, 40, 50, 70-এ প্রয়োগ করা হলো। Pivot 70-এর চূড়ান্ত index কত?

- ক. 3
- **খ. 4** ✅
- গ. 5
- ঘ. 6

**ব্যাখ্যা:** Lomuto partition-এ pivot-এর চেয়ে ছোট বা সমান element গুলো বাঁ দিকে জমা হয়। শেষে pivot ঐ অংশের ঠিক পরে বসে। তাই pivot-এর চূড়ান্ত index = pivot-এর চেয়ে ছোট (বা সমান) element সংখ্যা।

**সমাধান:**

- Pivot = 70, i = −1
- j = 0: 10 ≤ 70 → i = 0, swap(0,0) → 10, 80, 30, 90, 40, 50, 70
- j = 1: 80 > 70 → কিছু নয়
- j = 2: 30 ≤ 70 → i = 1, swap(1,2) → 10, 30, 80, 90, 40, 50, 70
- j = 3: 90 > 70 → কিছু নয়
- j = 4: 40 ≤ 70 → i = 2, swap(2,4) → 10, 30, 40, 90, 80, 50, 70
- j = 5: 50 ≤ 70 → i = 3, swap(3,5) → 10, 30, 40, 50, 80, 90, 70
- শেষে swap(i + 1 = 4, pivot) → 10, 30, 40, 50, 70, 90, 80
- Pivot-এর index = 4

**যাচাই:** 70-এর চেয়ে ছোট element চারটি (10, 30, 40, 50) → index 4 ✔

---

### ৪১. ৫টি distinct element sort করতে যেকোনো comparison-based algorithm-এর worst case-এ ন্যূনতম কয়টি comparison লাগে?

- ক. 10
- **খ. 7** ✅
- গ. 5
- ঘ. 8

**ব্যাখ্যা:** Comparison-based sorting-এর decision tree-তে প্রতিটি permutation একটি leaf। n টি element-এর n! টি permutation আছে। একটি binary tree-তে L টি leaf-এর height অন্তত ⌈log₂ L⌉।

**সমাধান:**

- Leaf সংখ্যা = 5! = 120
- ন্যূনতম worst-case comparison ≥ ⌈log₂ 120⌉
- 2⁶ = 64 < 120 ≤ 128 = 2⁷
- ⌈log₂ 120⌉ = 7

**যাচাই:** Merge-insertion sort (Ford–Johnson) ঠিক ৭টি comparison-এ ৫টি element sort করে, তাই ৭ অর্জনযোগ্য ✔

**ভুল অপশন:** 5 খুব কম (information-theoretic সীমার নিচে)। 8 ও 10 সীমা না-ছোঁয়া, ন্যূনতম নয়।

---

### ৪২. Min-heap ব্যবহার করে মোট n element-ওয়ালা k টি sorted list merge করতে সময় কত?

- ক. O(k log n)
- **খ. O(n log k)** ✅
- গ. O(nk)
- ঘ. O(n log n)

**ব্যাখ্যা:** Heap-এ সবসময় প্রতিটি list-এর একটি করে element থাকে (মোট k টি)। প্রতিটি extract-min ও insert-এর খরচ O(log k)। মোট n টি element সরাতে হয়।

**সমাধান:**

- Heap-এর আকার = k
- প্রতি element-এর জন্য খরচ = O(log k)
- n টি element → n × O(log k) = O(n log k)

**ভুল অপশন:** O(n log n) হতো সবগুলো একসাথে মিশিয়ে sort করলে (heap আকার n)। O(nk) হতো প্রতিবার k টি head linear scan করলে। O(k log n) এখানে অর্থহীন।

---

### ৪৩. Activity (start, finish): (1,4), (3,5), (0,6), (5,7), (3,9), (5,9), (8,11), (6,10), (8,12), (2,14), (12,16)। পরস্পর-সঙ্গতিপূর্ণ (non-overlapping) সর্বোচ্চ activity সংখ্যা কত?

- ক. 3
- খ. 5
- **গ. 4** ✅
- ঘ. 6

**ব্যাখ্যা:** Activity selection-এ greedy কৌশল: finish time অনুযায়ী sort করে প্রতিবার সবচেয়ে আগে শেষ হওয়া এবং আগের নির্বাচিতটির পরে শুরু হওয়া activity নেওয়া।

**সমাধান:**

- Finish অনুযায়ী sort: (1,4), (3,5), (0,6), (5,7), (3,9), (5,9), (6,10), (8,11), (8,12), (2,14), (12,16)
- প্রথম নিই (1,4) → শেষ সময় 4
- পরবর্তী start ≥ 4 এবং সবচেয়ে আগে শেষ: (5,7) → শেষ সময় 7
- পরবর্তী start ≥ 7: (8,11) → শেষ সময় 11
- পরবর্তী start ≥ 11: (12,16) → শেষ সময় 16
- নির্বাচিত: (1,4), (5,7), (8,11), (12,16) = 4টি

**যাচাই:** ৫টি নিতে চাইলে লাগবে 5টি পরস্পর-অমিল interval; ৪টির পর কোনো activity আর ঢোকানো যায় না, এবং greedy-এর optimality প্রমাণিত ✔

**ভুল অপশন:** 5 বা 6 গ্রহণযোগ্য নয়, কারণ overlap এড়িয়ে ৪-এর বেশি নেওয়া যায় না।

---

### ৪৪. Frequency a:5, b:9, c:12, d:13, e:16, f:45-এ Huffman coding প্রয়োগ করা হলো। মোট weighted code length (frequency × code length-এর যোগফল) কত?

- ক. 232
- খ. 210
- গ. 245
- **ঘ. 224** ✅

**ব্যাখ্যা:** Huffman-এ প্রতিবার সবচেয়ে কম frequency-র দুটি node merge হয়। মোট weighted length = সব internal node-এর weight-এর যোগফল।

**সমাধান:**

- a(5) + b(9) → 14
- c(12) + d(13) → 25
- 14 + e(16) → 30
- 25 + 30 → 55
- f(45) + 55 → 100
- Internal node-এর যোগফল = 14 + 25 + 30 + 55 + 100 = 224

**যাচাই (code length দিয়ে):**

- f: 1 bit → 45 × 1 = 45
- c, d, e: ৩ bit → 12×3 + 13×3 + 16×3 = 36 + 39 + 48 = 123
- a, b: ৪ bit → 5×4 + 9×4 = 20 + 36 = 56
- মোট = 45 + 123 + 56 = 224 ✔

---

### ৪৫. Fractional knapsack: item (value, weight) = (60,10), (100,20), (120,30), capacity 50। সর্বোচ্চ value কত?

- ক. 200
- **খ. 240** ✅
- গ. 220
- ঘ. 280

**ব্যাখ্যা:** Fractional knapsack-এ item ভাঙা যায়; greedy কৌশলে value/weight অনুপাত বড় থেকে ছোট ক্রমে নেওয়া হয়।

**সমাধান:**

- অনুপাত: 60/10 = 6, 100/20 = 5, 120/30 = 4
- Item 1 পুরোটা: weight 10, value 60 → বাকি capacity 40
- Item 2 পুরোটা: weight 20, value 100 → বাকি capacity 20
- Item 3 আংশিক: 20/30 অংশ → value = 120 × (20/30) = 80
- মোট = 60 + 100 + 80 = 240

**যাচাই:** মোট weight = 10 + 20 + 20 = 50 = capacity ✔

**ভুল অপশন:** 220 হলো 0/1 knapsack-এর উত্তর (পরের প্রশ্ন)। 280 capacity ছাড়িয়ে যায়। 200 greedy-সর্বোচ্চ নয়।

---

### ৪৬. 0/1 knapsack, একই item (60,10), (100,20), (120,30) এবং capacity 50। সর্বোচ্চ value কত?

- **ক. 220** ✅
- খ. 160
- গ. 180
- ঘ. 240

**ব্যাখ্যা:** 0/1 knapsack-এ item ভাঙা যায় না; পুরোটা নিতে হবে বা একদমই না।

**সমাধান:** সব বৈধ সমন্বয়:

- {1}: weight 10, value 60
- {2}: weight 20, value 100
- {3}: weight 30, value 120
- {1, 2}: weight 30, value 160
- {1, 3}: weight 40, value 180
- {2, 3}: weight 50, value 220
- {1, 2, 3}: weight 60 > 50 → অবৈধ
- সর্বোচ্চ = 220

**যাচাই:** DP-এ dp[50] = 220 ✔

**ভুল অপশন:** 240 হলো fractional-এর উত্তর (item ভেঙে)। 160 ও 180 সর্বোচ্চ নয়।

---

### ৪৭. {1, 3, 4} মানের coin আছে। ৬ বানাতে ন্যূনতম কয়টি coin লাগে?

- ক. 1
- **খ. 2** ✅
- গ. 4
- ঘ. 3

**ব্যাখ্যা:** Coin change-এ greedy সবসময় কাজ করে না; DP বা সব সমন্বয় দেখতে হয়।

**সমাধান:**

- Greedy: 4 + 1 + 1 → ৩টি coin
- অন্য সমন্বয়: 3 + 3 → ২টি coin
- ১টি coin-এ ৬ হয় না (৬ কোনো coin নয়)
- ন্যূনতম = 2

**যাচাই (DP):** dp[0]=0, dp[1]=1, dp[2]=2, dp[3]=1, dp[4]=1, dp[5]=2 (4+1), dp[6]=min(dp[5]+1, dp[3]+1, dp[2]+1) = min(3, 2, 3) = 2 ✔

**ভুল অপশন:** 3 হলো greedy-র ভুল ফল। 1 অসম্ভব। 4 অপ্রয়োজনীয়।

---

### ৪৮. Undirected weighted graph: AB=4, AC=1, BC=2, BD=5, CD=8, CE=10, DE=3। তার minimum spanning tree-র ওজন কত?

- ক. 10
- খ. 13
- গ. 12
- **ঘ. 11** ✅

**ব্যাখ্যা:** Kruskal's algorithm: edge ওজন অনুযায়ী sort করে cycle তৈরি না হলে edge নিতে হয়।

**সমাধান:**

- Sorted edge: AC(1), BC(2), DE(3), AB(4), BD(5), CD(8), CE(10)
- AC(1) → নিই (A–C জুড়লো)
- BC(2) → নিই (B যুক্ত: {A, B, C})
- DE(3) → নিই ({D, E} আলাদা component)
- AB(4) → বাদ (A ও B আগেই যুক্ত → cycle)
- BD(5) → নিই (দুটি component জুড়লো)
- বাকি edge বাদ (সব vertex এখন যুক্ত)
- MST ওজন = 1 + 2 + 3 + 5 = 11

**যাচাই:** V = 5 হলে MST-তে edge = 4 টি ✔ (AC, BC, DE, BD)

---

### ৪৯. একই graph-এ (AB=4, AC=1, BC=2, BD=5, CD=8, CE=10, DE=3) A থেকে E-এর shortest distance কত?

- **ক. 11** ✅
- খ. 10
- গ. 12
- ঘ. 13

**ব্যাখ্যা:** Dijkstra's algorithm প্রয়োগ করে shortest distance বের করা হয়।

**সমাধান:**

- শুরু: A = 0
- A থেকে: B = 4, C = 1
- C নিই (১): B = min(4, 1 + 2) = 3, D = 1 + 8 = 9, E = 1 + 10 = 11
- B নিই (৩): D = min(9, 3 + 5) = 8
- D নিই (৮): E = min(11, 8 + 3) = 11
- E = 11

**যাচাই:** দুটি পথেই ১১: A→C→E = 1 + 10 = 11 এবং A→C→B→D→E = 1 + 2 + 5 + 3 = 11 ✔

⚠️ **নোট:** দূরত্ব ১১ হলেও shortest path দুটি। পথ জিজ্ঞেস করলে দুটোই গ্রহণযোগ্য, কিন্তু এখানে দূরত্ব চাওয়া হয়েছে, তাই একক উত্তর 11।

**ভুল অপশন:** 12 হলো A→B→D→E (4 + 5 + 3) বা A→C→D→E (1 + 8 + 3), যা সর্বনিম্ন নয়। 10 ও 13 কোনো পথেই মেলে না।

---

### ৫০. ABCBDAB ও BDCABA-এর longest common subsequence-এর দৈর্ঘ্য কত?

- ক. 6
- খ. 3
- গ. 5
- **ঘ. 4** ✅

**ব্যাখ্যা:** LCS dynamic programming-এ করা হয়: মিললে ওপর-বামের মান + 1, না মিললে ওপর ও বামের বড়টি।

**সমাধান:** (X = ABCBDAB, Y = BDCABA)

- Y-এর বিপরীতে প্রতিটি X-অক্ষরের জন্য সারি-ভিত্তিক DP:
- A: [0,0,0,1,1,1]
- B: [1,1,1,1,2,2]
- C: [1,1,2,2,2,2]
- B: [1,1,2,2,3,3]
- D: [1,2,2,2,3,3]
- A: [1,2,2,3,3,4]
- B: [1,2,2,3,4,4]
- শেষ ঘরের মান = 4

**যাচাই:** একটি LCS = BCBA। X = ABCBDAB-এ B(২), C(৩), B(৪), A(৬) এই ক্রমে আছে; Y = BDCABA-তে B(১), C(৩), B(৫), A(৬) এই ক্রমে আছে ✔। আরও LCS: BDAB, BCAB — সবার দৈর্ঘ্য ৪। এটি পরিচিত CLRS উদাহরণ (উত্তর 4) ✔

---

### ৫১. "sunday" ও "saturday"-এর মধ্যে minimum edit distance কত?

- ক. 4
- **খ. 3** ✅
- গ. 2
- ঘ. 5

**ব্যাখ্যা:** Edit distance-এ insert, delete ও replace — তিনটি operation-এর প্রতিটির খরচ ১। সর্বনিম্ন মোট operation সংখ্যা খুঁজতে হয়।

**সমাধান:**

- sunday → saturday
- s-u-n-d-a-y ও s-a-t-u-r-d-a-y মিলিয়ে দেখি
- প্রথম 's' একই
- "u" আগে "a, t" insert: s + a + t + u → ২টি insert
- "n"-কে "r" দিয়ে replace → ১টি replace
- "day" একই থাকে
- মোট = 2 + 1 = 3

**যাচাই:** দৈর্ঘ্য ৬ ও ৮ → অন্তত 8 − 6 = 2টি insert লাগবেই। সঙ্গে n ≠ r তাই ১টি replace → ন্যূনতম 3 ✔ (পরিচিত classic উদাহরণ, উত্তর 3)

---

### ৫২. 10, 9, 2, 5, 3, 7, 101, 18-এর longest increasing subsequence-এর দৈর্ঘ্য কত?

- ক. 3
- খ. 5
- গ. 6
- **ঘ. 4** ✅

**ব্যাখ্যা:** LIS-এ প্রতিটি element-এ শেষ হওয়া সবচেয়ে লম্বা increasing subsequence-এর দৈর্ঘ্য বের করা হয়।

**সমাধান:**

- 10 → 1
- 9 → 1
- 2 → 1
- 5 → 2 (2, 5)
- 3 → 2 (2, 3)
- 7 → 3 (2, 5, 7) বা (2, 3, 7)
- 101 → 4 (2, 5, 7, 101)
- 18 → 4 (2, 5, 7, 18)
- সর্বোচ্চ = 4

**যাচাই:** একটি LIS = 2, 3, 7, 18; আরেকটি = 2, 5, 7, 101। দৈর্ঘ্য ৫ হওয়ার মতো কোনো ক্রম নেই ✔

**ভুল অপশন:** 3 অসম্পূর্ণ, 5 ও 6 সম্ভব নয় (সবচেয়ে লম্বা increasing ক্রম ৪-এর বেশি পাওয়া যায় না)।

---

### ৫৩. Matrix A (10×20), B (20×30), C (30×40) গুণ করা হবে। ন্যূনতম scalar multiplication কত?

- ক. 24000
- **খ. 18000** ✅
- গ. 20000
- ঘ. 32000

**ব্যাখ্যা:** (p×q) ও (q×r) matrix গুণে p × q × r টি scalar multiplication লাগে। Parenthesization বদলালে খরচ বদলায়।

**সমাধান:**

- বিকল্প ১: (A·B)·C
  - A·B: 10 × 20 × 30 = 6000, ফলাফল 10×30
  - (AB)·C: 10 × 30 × 40 = 12000
  - মোট = 6000 + 12000 = 18000
- বিকল্প ২: A·(B·C)
  - B·C: 20 × 30 × 40 = 24000, ফলাফল 20×40
  - A·(BC): 10 × 20 × 40 = 8000
  - মোট = 24000 + 8000 = 32000
- ন্যূনতম = 18000

**যাচাই:** ক (24000) ও ঘ (32000) বিকল্প ২-এর অংশ/মোট; গ (20000) কোনো ক্রমে মেলে না ✔

---

### ৫৪. নিচের কোন সমস্যাটি polynomial time-এ সমাধান করা যায়?

- **ক. Deciding whether a graph is 2-colourable** ✅
- খ. Deciding whether a graph is 3-colourable
- গ. Hamiltonian cycle
- ঘ. 3-SAT

**ব্যাখ্যা:** 2-colourable মানে bipartite। BFS বা DFS দিয়ে বিকল্প রঙ দিয়ে O(V + E) সময়ে জানা যায় graph bipartite কি না। এটি P class-এর সমস্যা।

**ভুল অপশন:** 3-colourability, Hamiltonian cycle ও 3-SAT তিনটিই NP-complete। এগুলোর জন্য polynomial-time algorithm জানা নেই (P = NP প্রমাণিত না হওয়া পর্যন্ত)।

⚠️ **নোট:** "polynomial time-এ সমাধানযোগ্য" বলতে এখানে বোঝানো হয়েছে এখন পর্যন্ত প্রমাণিত P-এর সমস্যা। বাকি তিনটি P-তে থাকবে কি না তা P vs NP প্রশ্নের ওপর নির্ভর করে, তবে প্রমাণিত উত্তর কেবল ক।

---

### ৫৫. যদি সমস্যা A, সমস্যা B-তে polynomial-time reducible হয় এবং B ∈ P হয়, তাহলে —

- ক. A is NP-complete
- **খ. A is in P** ✅
- গ. A is undecidable
- ঘ. B is NP-hard

**ব্যাখ্যা:** A ≤ₚ B মানে polynomial সময়ে A-এর যেকোনো instance-কে B-এর instance-এ রূপান্তর করা যায়। B-কে polynomial সময়ে সমাধান করা যায়। তাহলে রূপান্তর (poly) + B-র সমাধান (poly) = A-র poly সমাধান। সুতরাং A ∈ P।

**ভুল অপশন:**

- ক: A ∈ P হলে সাধারণভাবে A NP-complete ধরা যায় না (P = NP না হলে)।
- গ: A decidable (poly সময়ে সমাধানযোগ্য)।
- ঘ: B ∈ P; B NP-hard হতে পারে না যদি না P = NP হয়।

---

### ৫৬. 6-Queens সমস্যার distinct সমাধান সংখ্যা কত?

- ক. 10
- খ. 2
- **গ. 4** ✅
- ঘ. 92

**ব্যাখ্যা:** N-Queens-এর পরিচিত সমাধান সংখ্যা: n = 4 → 2, n = 5 → 10, n = 6 → 4, n = 7 → 40, n = 8 → 92।

**ভুল অপশন:** 10 হলো 5-Queens-এর, 2 হলো 4-Queens-এর, 92 হলো 8-Queens-এর সমাধান সংখ্যা।

⚠️ **নোট:** "Distinct" বলতে এখানে সব সমাধান (rotation ও reflection আলাদা ধরে) গোনা হয়েছে; 6-Queens-এ মোট ৪টি। মূল সমাধান (symmetry-সমতুল্য ধরলে) মাত্র ১টি।

---

### ৫৭. Binary heap ও adjacency list ব্যবহার করে Prim's algorithm-এর time complexity কত?

- ক. O(V²)
- **খ. O(E log V)** ✅
- গ. O(V + E)
- ঘ. O(E²)

**ব্যাখ্যা:** Binary heap দিয়ে প্রতিটি decrease-key/insert O(log V) সময়ে হয়। সব edge সর্বোচ্চ একবার প্রসেস হয়, তাই মোট O(E log V) (বা O((V + E) log V), connected graph-এ যা O(E log V))।

**ভুল অপশন:** O(V²) হলো adjacency matrix ও array-ভিত্তিক Prim's-এর। O(V + E) এত দ্রুত Prim's সম্ভব নয় (MST-এর জন্য sorting-সদৃশ কাজ লাগে)। O(E²) অনেক ধীর, প্রয়োজন নেই।

---

### ৫৮. Topological sorting-এর Kahn's algorithm বারবার in-degree ০ হওয়া vertex সরায়, কোন কাঠামো দিয়ে?

- ক. Priority queue by weight
- খ. Hash table of paths
- **গ. Queue** ✅
- ঘ. Stack of edges

**ব্যাখ্যা:** Kahn's algorithm-এ সব in-degree-0 vertex একটি queue-তে রাখা হয়। Queue থেকে একটি তুলে output-এ দেওয়া হয়, তার সব outgoing edge সরানো হয় এবং নতুন in-degree-0 vertex queue-তে ঢোকে। সময় O(V + E)।

⚠️ **নোট:** অ্যালগরিদমের মূল ধারণায় যেকোনো "in-degree-0 vertex-এর set" (queue বা stack) চলে, তবে প্রচলিত ও standard বর্ণনায় Queue ব্যবহৃত হয়; অপশনের মধ্যে শুধু এটিই সঠিক।

**ভুল অপশন:** "Priority queue by weight" ও "Hash table of paths" Kahn's-এর অংশ নয়। "Stack of edges" in-degree-ভিত্তিক vertex-সরানোর সাথে মেলে না।

---

### ৫৯. কোন input-এ last element pivot ধরে quick sort O(n²) সময়ে চলে?

- **ক. An already sorted array** ✅
- খ. A random array
- গ. An array of distinct random values
- ঘ. An array with a perfect median pivot

**ব্যাখ্যা:** Already sorted array-তে last element সর্বদা সবচেয়ে বড় হয়। Partition-এ একদিকে n − 1 element, অন্যদিকে ০ element থাকে — চরম অসম বিভাজন।

**সমাধান:**

- T(n) = T(n − 1) + O(n)
- = n + (n − 1) + … + 1
- = n(n + 1)/2 = O(n²)

**ভুল অপশন:** Random array বা distinct random মানে সাধারণত গড়ে O(n log n)। Perfect median pivot হলে ভারসাম্যপূর্ণ বিভাজন → O(n log n)।

---

### ৬০. একটি সমস্যায় optimal substructure ও overlapping sub-problems দুটোই আছে। কোন technique সবচেয়ে উপযুক্ত?

- ক. Divide and conquer
- খ. Brute force
- গ. Randomised algorithm
- **ঘ. Dynamic programming** ✅

**ব্যাখ্যা:** Dynamic programming-এর দুটি মূল শর্তই এই দুটি বৈশিষ্ট্য: optimal substructure (ছোট সমস্যার সমাধান থেকে বড় সমস্যার সমাধান) এবং overlapping sub-problems (একই উপসমস্যা বারবার আসে)। DP উপসমস্যার ফল memoize বা table-এ জমিয়ে পুনর্গণনা এড়ায়।

**ভুল অপশন:** Divide and conquer-এ উপসমস্যাগুলো সাধারণত স্বাধীন (overlap নেই)। Brute force ও randomised algorithm এই দুই বৈশিষ্ট্যের সুবিধা নেয় না।
