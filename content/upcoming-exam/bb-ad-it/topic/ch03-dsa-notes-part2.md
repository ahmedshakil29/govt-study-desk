# ch03-DSA — Part 2

## 📘 Data Structure and Algorithms — Part 2

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Study Note**
**এই Part-এ আছে:** Tree • Graph • Hashing

> **চিহ্নের অর্থ:** 🔴 = Exam Trap | ⚠️ = বইভেদে মতভেদ | 💡 = Memory Trick | 🏦 = Banking প্রেক্ষাপট

## 📑 সূচিপত্র

6. [Tree](#6-tree) — Terminology, Binary Tree, Traversal, BST, AVL, Heap, B-tree/B+ tree
7. [Graph](#7-graph) — Representation, BFS, DFS, Spanning Tree, Prim, Kruskal, Dijkstra, Topological Sort
8. [Hashing](#8-hashing)
9. [Important MCQs (20টি)](#9-important-mcqs)
10. [Quick Revision & Memory Tricks](#10-quick-revision--memory-tricks)

> **Section নম্বর:** Part 1-এ Section 1–5 ছিল (DS Basics, Array, Linked List, Stack, Queue)। তাই এই Part Section 6 থেকে শুরু।

---

# 6. Tree

## 6.1 Introduction

> **Tree:** _A non-linear hierarchical data structure consisting of nodes connected by edges, with one special node called the root and no cycles._

**বাংলায়:** Tree হলো শাখা-প্রশাখার মতো সাজানো **Non-linear** structure। উদাহরণ: পরিবারের বংশতালিকা, Computer-এর Folder structure, ব্যাংকের Organization chart।

## 6.2 Terminology

| Term                     | অর্থ                                                |
| ------------------------ | --------------------------------------------------- |
| **Root**                 | সবার ওপরের node (parent নেই)                        |
| **Edge**                 | দুই node-এর সংযোগ                                   |
| **Parent / Child**       | সরাসরি ওপরের / নিচের node                           |
| **Siblings**             | একই parent-এর সন্তান                                |
| **Leaf (External node)** | যার কোনো child নেই                                  |
| **Internal node**        | যার অন্তত একটি child আছে (non-leaf)                 |
| **Degree of a node**     | তার child সংখ্যা                                    |
| **Degree of a tree**     | সব node-এর মধ্যে সর্বোচ্চ degree                    |
| **Level / Depth**        | Root থেকে ওই node পর্যন্ত দূরত্ব                    |
| **Height of a node**     | ওই node থেকে সবচেয়ে গভীর leaf পর্যন্ত দীর্ঘতম path |
| **Height of a tree**     | Root-এর height                                      |
| **Forest**               | একাধিক disjoint tree-এর সমষ্টি                      |

> **মূল সূত্র:** n টি node-এর tree-এ **edge = n − 1**।

⚠️ **Level ও Height-এর convention নিয়ে মতভেদ:**

- **Convention A (বেশি প্রচলিত, CLRS ইত্যাদি):** Root-এর level = **0**; Height = **edge সংখ্যা** (একটি node-ওয়ালা tree-র height = 0)।
- **Convention B (কিছু পাঠ্যবই):** Root-এর level = **1**; Height = **node সংখ্যা** (একটি node-ওয়ালা tree-র height = 1)।
- **এই note-এ Convention A ধরা হয়েছে।** পরীক্ষায় প্রশ্নে বা options-এ কোনটি ধরা হয়েছে দেখে নিও; সূত্র বদলে যায় (নিচে দুই রূপই দেওয়া আছে)।

## 6.3 Binary Tree ও তার প্রকারভেদ

> **Binary Tree:** প্রতিটি node-এর সর্বোচ্চ **২টি** child (left ও right) থাকে।

| প্রকার                     | সংজ্ঞা                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------- |
| **Full / Strict / Proper** | প্রতিটি node-এর child **0 বা 2টি** (১টি নয়)                                        |
| **Complete**               | শেষ level ছাড়া সব level পূর্ণ; শেষ level-এ node **বাম দিক থেকে** ভরা               |
| **Perfect**                | সব internal node-এর ২টি child **এবং** সব leaf একই level-এ                           |
| **Skewed (Degenerate)**    | প্রতিটি node-এর একটিমাত্র child (Left-skewed/Right-skewed); আসলে Linked List-এর মতো |
| **Balanced**               | Left ও right subtree-র height-এর পার্থক্য সীমিত (সাধারণত ≤ 1)                       |

```
Perfect:        Complete (Perfect নয়):     Full (Complete নয়):
    A                  A                         A
   / \                / \                       / \
  B   C              B   C                     B   C
 / \ / \            / \                           / \
D  E F  G          D   E                         D   E
```

🔴 **Perfect ⊂ Complete এবং Perfect ⊂ Full।** কিন্তু Full ও Complete পরস্পরের উপসেট নয়।

## 6.4 Properties ও Formulas (Convention A: Root level = 0, Height = edge)

| বিষয়                                              | সূত্র                                                |
| -------------------------------------------------- | ---------------------------------------------------- |
| Level `i`-এ সর্বোচ্চ node                          | **2ⁱ**                                               |
| Height `h`-এ সর্বোচ্চ node                         | **2^(h+1) − 1**                                      |
| Height `h`-এ সর্বনিম্ন node                        | **h + 1** (Skewed tree)                              |
| n node-এ সর্বনিম্ন height                          | **⌈log₂(n+1)⌉ − 1**                                  |
| n node-এ সর্বোচ্চ height                           | **n − 1** (Skewed)                                   |
| Leaf ও Degree-2 node-এর সম্পর্ক                    | **n₀ = n₂ + 1**                                      |
| মোট node                                           | n = n₀ + n₁ + n₂                                     |
| Full binary tree-তে i টি internal node             | Leaf = **i + 1**, মোট node = **2i + 1**              |
| Complete binary tree-র height                      | **⌊log₂ n⌋**                                         |
| n node-ওয়ালা binary tree-তে NULL pointer (linked) | **n + 1**                                            |
| n node-এ ভিন্ন আকৃতির binary tree                  | **Catalan = C(2n, n)/(n+1)** (n = 3 → 5, n = 4 → 14) |

**Convention B (Root level = 1, Height = node-গণনা):** Level `i`-এ সর্বোচ্চ **2^(i−1)**; Height `h`-এ সর্বোচ্চ node **2^h − 1**; সর্বনিম্ন height **⌈log₂(n+1)⌉**।

**Example:** একটি binary tree-তে ৫টি node-এর ২টি child আছে (n₂ = 5)। Leaf = n₀ = 5 + 1 = **6**।

### Array Representation (Heap/Complete tree-র জন্য)

| Indexing    | Parent                | Left child | Right child |
| ----------- | --------------------- | ---------- | ----------- |
| **0-based** | `(i − 1) / 2` (floor) | `2i + 1`   | `2i + 2`    |
| **1-based** | `i / 2` (floor)       | `2i`       | `2i + 1`    |

## 6.5 Tree Traversal

```
        A
      /   \
     B     C
    / \     \
   D   E     F
```

| Traversal       | ক্রম                | ফল (উপরের tree) | Technique       |
| --------------- | ------------------- | --------------- | --------------- |
| **Preorder**    | Node → Left → Right | **A B D E C F** | Stack/Recursion |
| **Inorder**     | Left → Node → Right | **D B E A C F** | Stack/Recursion |
| **Postorder**   | Left → Right → Node | **D E B F C A** | Stack/Recursion |
| **Level-order** | Level ধরে বাম→ডান   | **A B C D E F** | **Queue (BFS)** |

- সব traversal-এর time = **O(n)**; recursion stack space = **O(h)**।
- **Morris Traversal:** extra stack ছাড়াই inorder, **O(1) space**।
- **Threaded Binary Tree:** NULL pointer-এ inorder predecessor/successor-এর "thread" রাখা হয়, ফলে stack ছাড়াই traversal।

### Tree পুনর্গঠন (Reconstruction)

| দেওয়া আছে                                | Tree কি unique?                                                 |
| ----------------------------------------- | --------------------------------------------------------------- |
| **Inorder + Preorder**                    | ✅ Unique                                                       |
| **Inorder + Postorder**                   | ✅ Unique                                                       |
| **Inorder + Level-order**                 | ✅ Unique                                                       |
| **Preorder + Postorder**                  | ❌ সাধারণভাবে Unique নয় (শুধু **Full** binary tree হলে unique) |
| শুধু Preorder (বা শুধু Postorder/Inorder) | ❌                                                              |

**পদ্ধতি (Preorder + Inorder):** Preorder-এর **প্রথমটি root**; Inorder-এ root খুঁজে তার বামে left subtree, ডানে right subtree।

### Expression Tree

| Traversal | ফল      |
| --------- | ------- |
| Inorder   | Infix   |
| Preorder  | Prefix  |
| Postorder | Postfix |

## 6.6 Binary Search Tree (BST)

> **BST:** প্রতিটি node-এর **left subtree-র সব মান < node < right subtree-র সব মান** (সাধারণত duplicate নেই)।

- **BST-এর Inorder traversal = Ascending sorted order** 🔴
- **Minimum** = সবচেয়ে বাম node; **Maximum** = সবচেয়ে ডান node।

| Operation | Average  | Worst (Skewed) |
| --------- | -------- | -------------- |
| Search    | O(log n) | O(n)           |
| Insert    | O(log n) | O(n)           |
| Delete    | O(log n) | O(n)           |

**Example:** 50, 30, 70, 20, 40, 60, 80 insert করলে:

```
        50
      /    \
    30      70
   /  \    /  \
  20  40  60  80
```

Inorder: **20 30 40 50 60 70 80** (sorted)।

### Deletion-এর ৩টি Case

| Case              | করণীয়                                                                                                                                                    |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **১. Leaf node**  | সরাসরি মুছে ফেলো                                                                                                                                          |
| **২. একটি child** | Node মুছে child-কে তার জায়গায় বসাও                                                                                                                      |
| **৩. দুটি child** | Node-এর জায়গায় **Inorder Successor** (right subtree-র সর্বনিম্ন) অথবা **Inorder Predecessor** (left subtree-র সর্বোচ্চ) বসাও, তারপর সেই node delete করো |

🔴 **Sorted ক্রমে (যেমন 10, 20, 30, 40) insert করলে BST Skewed হয়ে যায় → সব operation O(n)।**

## 6.7 AVL Tree

> **AVL Tree:** একটি **Self-balancing BST**, যেখানে প্রতিটি node-এর **Balance Factor ∈ {−1, 0, +1}**।
> (নামকরণ: Adelson-Velsky ও Landis, ১৯৬২)

```
Balance Factor (BF) = Height(Left subtree) − Height(Right subtree)
```

- সব operation (search/insert/delete) **worst case O(log n)**।
- Balance নষ্ট হলে **Rotation** করা হয়।

### ৪ ধরনের Rotation

| অবস্থা | কখন হয়                       | সমাধান                                           |
| ------ | ----------------------------- | ------------------------------------------------ |
| **LL** | Left child-এর left-এ insert   | **Single Right Rotation**                        |
| **RR** | Right child-এর right-এ insert | **Single Left Rotation**                         |
| **LR** | Left child-এর right-এ insert  | **Left Rotation, তারপর Right Rotation** (Double) |
| **RL** | Right child-এর left-এ insert  | **Right Rotation, তারপর Left Rotation** (Double) |

```
RR Case (10, 20, 30 insert):         LR Case (30, 10, 20 insert):
10                    20             30            30            20
  \                  /  \           /             /             /  \
   20      ──►     10    30        10     ──►    20     ──►    10    30
     \                                \          /
      30                               20      10
(Left Rotation at 10)               (Left Rot at 10, then Right Rot at 30)
```

### গুরুত্বপূর্ণ তথ্য

- **Insertion-এ সর্বোচ্চ ১টি rotation** (single বা double) লাগে। **Deletion-এ O(log n) পর্যন্ত rotation** লাগতে পারে। 🔴
- **Height h-এর AVL tree-এ সর্বনিম্ন node:** `N(h) = N(h−1) + N(h−2) + 1`, যেখানে `N(0) = 1`, `N(1) = 2`

| h (edge)       | 0   | 1   | 2   | 3   | 4   |
| -------------- | --- | --- | --- | --- | --- |
| সর্বনিম্ন node | 1   | 2   | 4   | 7   | 12  |

- n node-এর AVL tree-র সর্বোচ্চ height ≈ **1.44 log₂ n**।
- **Red-Black Tree:** AVL-এর চেয়ে কম কঠোরভাবে balanced (height ≤ 2 log₂(n+1)); Insert/Delete-এ **কম rotation**, তাই বারবার update-এর ক্ষেত্রে ব্যবহার হয় (যেমন Java `TreeMap`, C++ `std::map`)। AVL-এ **lookup তুলনামূলক দ্রুত**।

## 6.8 Heap

> **Heap:** একটি **Complete Binary Tree** যা Heap property মানে।

|          | **Max-Heap**                              | **Min-Heap**                       |
| -------- | ----------------------------------------- | ---------------------------------- |
| Property | Parent ≥ Children                         | Parent ≤ Children                  |
| Root     | **সর্বোচ্চ** মান                          | **সর্বনিম্ন** মান                  |
| ব্যবহার  | Heap Sort (ascending), Max Priority Queue | Min Priority Queue, Dijkstra, Prim |

- সাধারণত **Array** দিয়ে store করা হয়।

| Operation                  | Complexity  | কাজের ধরন                                              |
| -------------------------- | ----------- | ------------------------------------------------------ |
| Peek (max/min)             | O(1)        | Root                                                   |
| **Insert**                 | O(log n)    | শেষে যোগ করে **sift-up (heapify up)**                  |
| **Delete root (Extract)**  | O(log n)    | Root-এ শেষ element বসিয়ে **sift-down (heapify down)** |
| **Build Heap** (bottom-up) | **O(n)** 🔴 | Index `⌊n/2⌋−1` থেকে 0 পর্যন্ত heapify                 |
| Search                     | O(n)        |                                                        |

**Example (Max-Heap Insert):** 10, 20, 15, 30, 40 ক্রমান্বয়ে insert:

```
[10] → [20,10] → [20,10,15] → [30,20,15,10] → [40,30,15,10,20]
Final Max-Heap array: [40, 30, 15, 10, 20]
```

- n node-ওয়ালা heap-এ **Leaf = ⌈n/2⌉**, **Internal = ⌊n/2⌋**।
- Heap-এর **height = ⌊log₂ n⌋**।
- 🔴 **Heap sorted নয়**; শুধু parent-child সম্পর্ক রক্ষা হয়। Min-heap-এর **সর্বোচ্চ মান leaf-গুলোর মধ্যে** থাকে।

## 6.9 B-Tree ও B+ Tree

> **B-Tree:** একটি **Self-balancing, multi-way (m-way) search tree**; সব leaf **একই level-এ**; Disk-ভিত্তিক data access (Database, File system)-এর জন্য ডিজাইন করা, যাতে **Disk I/O কম** হয়।

### B-Tree (Order m) — Knuth-এর সংজ্ঞা

| Property                                  | মান                 |
| ----------------------------------------- | ------------------- |
| Node-এর সর্বোচ্চ child                    | **m**               |
| Node-এর সর্বোচ্চ key                      | **m − 1**           |
| Non-root internal node-এর সর্বনিম্ন child | **⌈m/2⌉**           |
| Non-root node-এর সর্বনিম্ন key            | **⌈m/2⌉ − 1**       |
| Root-এর সর্বনিম্ন child                   | **2** (leaf না হলে) |
| k টি child-এর node-এ key                  | **k − 1**           |
| সব Leaf                                   | **একই level-এ**     |

⚠️ **মতভেদ:** কিছু বইয়ে (যেমন CLRS) B-tree **minimum degree t** দিয়ে সংজ্ঞায়িত: প্রতি node-এ **সর্বনিম্ন t−1** ও **সর্বোচ্চ 2t−1** key। **Order m-এর সংজ্ঞা বইভেদে ভিন্ন।** পরীক্ষায় যে সংজ্ঞা প্রশ্নে দেওয়া আছে সেটি অনুসরণ করো।

- **Insertion:** Node ভর্তি হলে **split** হয়; **median key ওপরে যায়**। Tree **root-এ গিয়ে ওপর দিকে বাড়ে** (নিচে নয়)। 🔴
- Height = **O(log n)**।

### B-Tree বনাম B+ Tree

| বিষয়                           | **B-Tree**                      | **B+ Tree**                              |
| ------------------------------- | ------------------------------- | ---------------------------------------- |
| Data/Record                     | **সব node-এ** (internal ও leaf) | **শুধু leaf node-এ**                     |
| Internal node                   | Key + Data                      | **শুধু Key (index)**                     |
| Leaf node-এর সংযোগ              | আলাদা                           | **Linked list আকারে যুক্ত**              |
| Range query / Sequential access | ধীর                             | **অনেক দ্রুত**                           |
| Search                          | কখনো internal node-এই শেষ হয়   | **সবসময় leaf পর্যন্ত** যায়             |
| Key-র পুনরাবৃত্তি               | নেই                             | Internal-এর key leaf-এও থাকে             |
| ব্যবহার                         | কিছু file system/DB             | **DBMS index (যেমন MySQL InnoDB), NTFS** |

## 6.10 🔴 Common Confusions & Exam Traps

- 🔴 **BST-এর Inorder = Sorted।** Preorder/Postorder নয়।
- 🔴 **Heap ≠ BST।** Heap-এ left < right সম্পর্ক নেই।
- 🔴 **Build-heap = O(n)**, কিন্তু n বার insert করলে **O(n log n)**।
- 🔴 **Pre + Post দিয়ে Tree unique নয়** (Full হলে unique)।
- 🔴 **Level-order traversal-এ Queue** লাগে (Stack নয়)।
- 🔴 **AVL insertion-এ সর্বোচ্চ ১টি (single/double) rotation**; deletion-এ বেশি লাগতে পারে।
- 🔴 **B+ tree-এ সব data leaf-এ, leaf গুলো linked**; B-tree-তে নয়।
- 🔴 **Skewed BST = O(n)**; AVL/Red-Black এই সমস্যা সমাধান করে।
- 🔴 **Full binary tree** মানে 0 বা 2 child; **Complete** মানে বাম থেকে ভরা। দুটি আলাদা।
- 🏦 **ব্যাংকিং প্রেক্ষাপট:** Database index (Core Banking System-এর লেনদেন/account table) সাধারণত **B+ tree** দিয়ে চলে।

---

# 7. Graph

## 7.1 Definition

> **Graph:** _G = (V, E), where V is a set of vertices (nodes) and E is a set of edges connecting pairs of vertices._

**বাংলায়:** Vertex (বিন্দু) ও Edge (সংযোগ) নিয়ে গঠিত **Non-linear** structure। উদাহরণ: শহরের রাস্তার মানচিত্র, Social network, Computer network, ব্যাংক-শাখার নেটওয়ার্ক।

## 7.2 Terminology ও প্রকারভেদ

| Term                         | অর্থ                                                                        |
| ---------------------------- | --------------------------------------------------------------------------- |
| **Undirected Graph**         | Edge-এর কোনো দিক নেই `(u,v) = (v,u)`                                        |
| **Directed Graph (Digraph)** | Edge-এর দিক আছে `u → v`                                                     |
| **Weighted Graph**           | প্রতিটি edge-এর একটি মান (cost/distance)                                    |
| **Degree**                   | Vertex-এর সাথে যুক্ত edge সংখ্যা। Directed-এ **In-degree** ও **Out-degree** |
| **Path / Cycle**             | Vertex-এর ক্রম / শুরু ও শেষ একই vertex-এ ফেরা path                          |
| **Connected Graph**          | যেকোনো দুই vertex-এর মধ্যে path আছে                                         |
| **Strongly Connected**       | Directed graph-এ যেকোনো দুই vertex-এর মধ্যে **উভয় দিকে** path আছে          |
| **DAG**                      | **Directed Acyclic Graph** (cycle নেই)                                      |
| **Complete Graph**           | প্রতিটি vertex অন্য সব vertex-এর সাথে যুক্ত                                 |
| **Bipartite Graph**          | Vertex-কে দুই সেটে ভাগ করা যায় যাতে edge শুধু দুই সেটের মধ্যে              |
| **Sparse / Dense**           | Edge সংখ্যা কম / বেশি (≈ V²)                                                |
| **Tree**                     | **Connected + Acyclic** graph; edge = V − 1                                 |

### গুরুত্বপূর্ণ সূত্র

```
Handshaking Lemma     : সব vertex-এর degree-এর যোগফল = 2E  (undirected)
Directed graph        : ∑ In-degree = ∑ Out-degree = E
Complete undirected   : E = V(V−1)/2         (n = 5 → 10)
Complete directed     : E = V(V−1)
Spanning tree-র edge  : V − 1
K_n-এর spanning tree  : n^(n−2)  (Cayley's formula)   K₃ = 3, K₄ = 16
Euler Circuit         : Connected এবং সব vertex-এর degree জোড়
Euler Path            : Connected এবং ঠিক 0 বা 2 টি vertex-এর degree বিজোড়
```

## 7.3 Graph Representation

```
Graph (undirected):   A — B,  A — C,  B — D

Adjacency Matrix:           Adjacency List:
     A  B  C  D             A → B → C
  A  0  1  1  0             B → A → D
  B  1  0  0  1             C → A
  C  1  0  0  0             D → B
  D  0  1  0  0
```

| বিষয়               | **Adjacency Matrix** | **Adjacency List**       |
| ------------------- | -------------------- | ------------------------ |
| Space               | **O(V²)**            | **O(V + E)**             |
| Edge আছে কিনা (u,v) | **O(1)**             | O(deg(u))                |
| সব প্রতিবেশী খোঁজা  | O(V)                 | **O(deg(u))**            |
| উপযোগী              | **Dense** graph      | **Sparse** graph         |
| Undirected graph    | Symmetric matrix     | প্রতিটি edge দুইবার থাকে |

- **Incidence Matrix:** V × E আকারের matrix। **Edge List:** (u, v, w) এর তালিকা (Kruskal-এ সুবিধাজনক)।

## 7.4 Graph Traversal

**উদাহরণ গ্রাফ (Undirected):** `A–B, A–C, B–D, B–E, C–F` (প্রতিবেশী বর্ণানুক্রমে)

```
      A
     / \
    B   C
   / \   \
  D   E   F
```

|                    | **BFS (Breadth First Search)**       | **DFS (Depth First Search)**                 |
| ------------------ | ------------------------------------ | -------------------------------------------- |
| Data Structure     | **Queue**                            | **Stack** / Recursion                        |
| ফল (A থেকে)        | **A B C D E F**                      | **A B D E C F**                              |
| Time (Adj. List)   | **O(V + E)**                         | **O(V + E)**                                 |
| Time (Adj. Matrix) | O(V²)                                | O(V²)                                        |
| পদ্ধতি             | Level-by-level                       | যতদূর সম্ভব গভীরে, তারপর backtrack           |
| বিশেষত্ব           | **Unweighted graph-এ Shortest Path** | Cycle detection, Topological sort, SCC, Maze |
| Space              | O(V)                                 | O(V) (recursion depth)                       |

- 🔴 **BFS শুধু Unweighted graph-এ shortest path দেয়**; Weighted graph-এ **Dijkstra**।
- Tree-তে BFS = **Level-order**, DFS = **Preorder**।

## 7.5 Spanning Tree ও MST

> **Spanning Tree:** একটি subgraph যা **সব vertex** ধারণ করে, **Tree** (connected, no cycle) এবং **V − 1** টি edge থাকে।
> **Minimum Spanning Tree (MST):** সর্বনিম্ন মোট weight-এর spanning tree।

- সব edge-এর weight **ভিন্ন** হলে MST **unique**।
- একই graph-এর একাধিক spanning tree থাকতে পারে।

**আমাদের উদাহরণ:** Vertex A,B,C,D,E; Edge: `A-B(4), A-C(2), B-C(1), B-D(5), C-D(8), C-E(10), D-E(2)`

### Kruskal's Algorithm (Edge-ভিত্তিক, Greedy)

**ধাপ:** (১) সব edge weight অনুযায়ী ছোট → বড় সাজাও (২) ছোটটি নাও, **cycle না হলে** যোগ করো (cycle detect করতে **Union-Find/Disjoint Set**) (৩) V−1 টি edge হলে থামো।

| Edge (sorted) | সিদ্ধান্ত            |
| ------------- | -------------------- |
| B-C (1)       | ✅                   |
| A-C (2)       | ✅                   |
| D-E (2)       | ✅                   |
| A-B (4)       | ❌ (A-B-C cycle হয়) |
| B-D (5)       | ✅                   |

**MST total = 1 + 2 + 2 + 5 = 10** (৪টি edge = V−1 ✔)

### Prim's Algorithm (Vertex-ভিত্তিক, Greedy)

**ধাপ:** যেকোনো vertex থেকে শুরু; প্রতিবার **tree ও tree-বহির্ভূত vertex-কে যুক্ত করা সর্বনিম্ন weight-এর edge** নাও।

A থেকে শুরু: `A-C(2)` → `C-B(1)` → `B-D(5)` → `D-E(2)` → **মোট = 10** ✔ (Kruskal-এর সাথে মিলেছে)

|                    | **Prim**                                     | **Kruskal**                   |
| ------------------ | -------------------------------------------- | ----------------------------- |
| ভিত্তি             | Vertex (tree বাড়ায়)                        | Edge (forest জোড়ে)           |
| মাঝের অবস্থা       | সবসময় **একটি connected tree**               | **Forest** (একাধিক component) |
| Data structure     | **Priority Queue (Min-Heap)**                | **Sort + Union-Find**         |
| Time               | O(V²) (matrix); **O(E log V)** (binary heap) | **O(E log E) = O(E log V)**   |
| উপযোগী             | **Dense** graph                              | **Sparse** graph              |
| Disconnected graph | Spanning forest দেয় না (একটি component)     | **Spanning forest** দিতে পারে |

## 7.6 Dijkstra's Algorithm

> **Single-Source Shortest Path** (এক উৎস থেকে বাকি সব vertex-এ ন্যূনতম দূরত্ব); **Greedy**; শর্ত: **সব edge weight ≥ 0**।

**Example:** Edge: `S-A(4), S-B(1), B-A(2), A-C(1), B-C(5)` (Undirected), Source = S

| ধাপ  | নির্বাচিত | S   | A              | B   | C              |
| ---- | --------- | --- | -------------- | --- | -------------- |
| Init | —         | 0   | ∞              | ∞   | ∞              |
| 1    | S         | 0   | 4              | 1   | ∞              |
| 2    | B (1)     | 0   | **3** (B হয়ে) | 1   | 6              |
| 3    | A (3)     | 0   | 3              | 1   | **4** (A হয়ে) |
| 4    | C (4)     | 0   | 3              | 1   | 4              |

**ফল:** S→B = 1, S→A = 3, S→C = 4

| Implementation          | Time                 |
| ----------------------- | -------------------- |
| Array (simple)          | **O(V²)**            |
| Binary Heap + Adj. List | **O((V + E) log V)** |
| Fibonacci Heap          | O(E + V log V)       |

### Shortest Path Algorithm-এর তুলনা

| Algorithm          | কাজ           | Negative edge                  | Time           | Paradigm |
| ------------------ | ------------- | ------------------------------ | -------------- | -------- |
| **Dijkstra**       | Single source | ❌ **ভুল ফল**                  | O((V+E) log V) | Greedy   |
| **Bellman-Ford**   | Single source | ✅ (negative cycle detect করে) | **O(V·E)**     | DP       |
| **Floyd-Warshall** | **All pairs** | ✅ (negative cycle ছাড়া)      | **O(V³)**      | DP       |

## 7.7 Topological Sort

> **Topological Sort:** **DAG**-এর vertex-গুলোর এমন রৈখিক ক্রম যেখানে প্রতিটি edge `u → v`-এর জন্য **u আগে, v পরে** আসে।

- শুধু **DAG**-এ সম্ভব; **Cycle থাকলে সম্ভব নয়**।
- ফল **সাধারণত unique নয়**।
- Time = **O(V + E)**।

**দুটি পদ্ধতি:** (১) **Kahn's Algorithm** (In-degree 0 vertex Queue-তে রেখে) (২) **DFS-ভিত্তিক** (Finish time-এর উল্টো ক্রম)।

**Example (Kahn):** Edge: `5→2, 5→0, 4→0, 4→1, 2→3, 3→1`

```
In-degree: 0→2, 1→2, 2→1, 3→1, 4→0, 5→0
Queue শুরুতে: [4, 5]
4 সরাও → in(0)=1, in(1)=1
5 সরাও → in(2)=0, in(0)=0   → Queue: [2, 0]
2 সরাও → in(3)=0            → Queue: [0, 3]
0 সরাও, 3 সরাও → in(1)=0   → 1
Topological Order: 4 5 2 0 3 1
```

**Application:** Task scheduling, Course prerequisite, Build/compile order, Dependency resolution।

## 7.8 🔴 Common Confusions & Exam Traps

- 🔴 **BFS = Queue, DFS = Stack**।
- 🔴 **Dijkstra negative weight-এ ব্যর্থ** → **Bellman-Ford** ব্যবহার করো।
- 🔴 **Kruskal = Edge/Sort/Union-Find; Prim = Vertex/Priority Queue**।
- 🔴 **Spanning tree-র edge = V − 1** (E − 1 বা V নয়)।
- 🔴 **Topological sort শুধু DAG-এর জন্য**।
- 🔴 **Complete undirected graph-এ E = n(n−1)/2** (directed হলে n(n−1))।
- 🔴 **Adjacency Matrix = O(V²) space**, Sparse graph-এ অপচয়।
- 🔴 BFS শুধু **Unweighted** graph-এ shortest path দেয়।
- 🔴 **Prim ও Kruskal-এর MST weight সমান**, যদিও edge-এর ক্রম ভিন্ন হতে পারে।

---

# 8. Hashing

## 8.1 Definition

> **Hashing:** _A technique to map a key to an index (address) in a table using a hash function, enabling fast insertion, deletion, and search._

- **Hash Table:** Key-Value জোড়া রাখার table।
- **Average case:** Search/Insert/Delete = **O(1)**; **Worst case: O(n)** (সব key একই slot-এ পড়লে)।

**বাস্তব উদাহরণ:** ফোন বই-এর মতো, নাম (key) থেকে সরাসরি পৃষ্ঠা (index) পাওয়া।

## 8.2 Hash Function

**ভালো Hash Function-এর বৈশিষ্ট্য:** দ্রুত গণনা, **Deterministic** (একই key → একই ফল), **Uniform distribution**, কম collision।

| পদ্ধতি                    | সূত্র/বর্ণনা                                                               |
| ------------------------- | -------------------------------------------------------------------------- |
| **Division Method**       | `h(k) = k mod m` (**m মৌলিক সংখ্যা হওয়া ভালো**; 2-এর power এড়াতে হয়)    |
| **Multiplication Method** | `h(k) = ⌊m × (k·A mod 1)⌋`, যেখানে 0 < A < 1 (Knuth-এর প্রস্তাব A ≈ 0.618) |
| **Mid-Square Method**     | key-কে square করে মাঝের কয়েকটি digit নেওয়া                               |
| **Folding Method**        | key-কে অংশে ভাগ করে যোগ (Shift বা Boundary folding)                        |
| **Digit Extraction**      | key-র নির্দিষ্ট digit বেছে নেওয়া                                          |

**Load Factor:** `α = n / m` (n = key সংখ্যা, m = table size)।

## 8.3 Collision ও তার সমাধান

> **Collision:** দুটি ভিন্ন key-এর hash মান একই হওয়া।

```mermaid
graph TD
  C["Collision Handling"] --> SC["Separate Chaining (Closed Addressing)"]
  C --> OA["Open Addressing (Closed Hashing)"]
  OA --> LP["Linear Probing"]
  OA --> QP["Quadratic Probing"]
  OA --> DH["Double Hashing"]
```

### (ক) Separate Chaining

প্রতিটি slot-এ একটি **Linked List**; collision হলে একই slot-এর list-এ যোগ হয়।

- Load factor **α > 1** হতে পারে। Search avg = **O(1 + α)**।
- Clustering নেই; তবে **অতিরিক্ত memory** (pointer) লাগে।

### (খ) Open Addressing

সব key **table-এর ভেতরেই** থাকে (**α ≤ 1**)। Collision হলে অন্য খালি slot খোঁজা হয় (**Probing**)।

| Probing            | সূত্র                       | সমস্যা                                    |
| ------------------ | --------------------------- | ----------------------------------------- |
| **Linear**         | `(h(k) + i) mod m`          | **Primary Clustering**                    |
| **Quadratic**      | `(h(k) + c₁i + c₂i²) mod m` | **Secondary Clustering**                  |
| **Double Hashing** | `(h₁(k) + i·h₂(k)) mod m`   | Clustering সবচেয়ে কম (সেরা distribution) |

**Example (Linear Probing):** m = 10, `h(k) = k mod 10`, key: **22, 32, 42**

```
22 → index 2
32 → index 2 (দখলকৃত) → 3
42 → index 2 → 3 (দখলকৃত) → 4
```

**42 বসে index 4-এ।**

**Example 2:** key: 12, 25, 35, 26 (m = 10, Linear)
`12→2`, `25→5`, `35→5 (দখলকৃত)→6`, `26→6 (দখলকৃত)→7`

**Chaining-এ একই key (22, 32, 42):** index 2-এ list: `22 → 32 → 42`

### Chaining বনাম Open Addressing

| বিষয়           | **Separate Chaining**   | **Open Addressing**                        |
| --------------- | ----------------------- | ------------------------------------------ |
| Key কোথায় থাকে | Table-এর বাইরে (list-এ) | Table-এর ভেতরে                             |
| Load factor     | > 1 হতে পারে            | ≤ 1                                        |
| Deletion        | সহজ                     | **কঠিন** (Tombstone/"deleted" marker লাগে) |
| Clustering      | নেই                     | আছে                                        |
| Extra memory    | লাগে (pointer)          | লাগে না                                    |
| Cache           | তুলনামূলক খারাপ         | ভালো                                       |

## 8.4 অন্যান্য ধারণা

- **Rehashing:** Load factor সীমা (যেমন Java `HashMap`-এ ডিফল্ট **0.75**) ছাড়ালে table বড় করে সব key পুনরায় hash করা।
- **Perfect Hashing:** Collision একেবারেই হয় না (static key set-এর জন্য)।
- 🏦 **Cryptographic Hash (যেমন SHA-256):** সাধারণ hash table-এর function থেকে **আলাদা**। এর বৈশিষ্ট্য: **One-way**, Collision resistant, সামান্য পরিবর্তনে সম্পূর্ণ ভিন্ন ফল। **Digital Signature, Password storage, Blockchain/CBDC ও ব্যাংকিং data integrity**-তে ব্যবহার হয়।
- **Application:** Database indexing, Cache, Compiler-এর Symbol Table, Duplicate detection।

## 8.5 🔴 Common Confusions & Exam Traps

- 🔴 Hashing-এর **Average O(1), Worst O(n)**। শুধু "O(1)" ধরে নিও না।
- 🔴 **Linear probing → Primary clustering; Quadratic → Secondary clustering; Double hashing → সবচেয়ে ভালো**।
- 🔴 **Chaining-এ α > 1 সম্ভব**, Open addressing-এ নয়।
- 🔴 **Open addressing-এ deletion-এ Tombstone** লাগে, নইলে পরবর্তী search ভেঙে যায়।
- 🔴 **Division method-এ m মৌলিক** হওয়া ভালো।
- 🔴 **Collision এড়ানো যায় না**, শুধু **সামলানো (handle)** যায়।
- 🔴 **Hash ≠ Encryption**: Hash **one-way**, Encryption **reversible** (key দিয়ে)।

---

# 9. Important MCQs

> **Difficulty:** 🟢 Easy (6টি) | 🟡 Medium (8টি) | 🔴 Tricky (6টি)
> **উত্তর বণ্টন:** ক = 5, খ = 5, গ = 5, ঘ = 5
> **Tree-র height/level:** Root level = 0, Height = edge সংখ্যা ধরা হয়েছে।

### Q1. 🟢 Inorder traversal-এর ক্রম কোনটি?

ক) Root → Left → Right খ) Left → Root → Right গ) Left → Right → Root ঘ) Right → Root → Left

**✅ উত্তর: খ) Left → Root → Right**
**ব্যাখ্যা:** ক হলো Preorder, গ হলো Postorder, ঘ কোনো standard traversal নয়।

---

### Q2. 🟢 BST-এর Inorder traversal কী ফল দেয়?

ক) Ascending sorted order খ) Descending sorted order গ) Level order ঘ) Random order

**✅ উত্তর: ক) Ascending sorted order**
**ব্যাখ্যা:** Left < Root < Right হওয়ায় Left-Root-Right ক্রমে মান ছোট থেকে বড় আসে। খ হতো Reverse inorder-এ।

---

### Q3. 🟢 n টি node-ওয়ালা Tree-তে মোট edge সংখ্যা কত?

ক) n খ) n + 1 গ) n/2 ঘ) n − 1

**✅ উত্তর: ঘ) n − 1**
**ব্যাখ্যা:** Root ছাড়া প্রতিটি node-এর ঠিক একটি parent edge আছে।

---

### Q4. 🟢 দুটি ভিন্ন key একই hash index পেলে তাকে কী বলে?

ক) Overflow খ) Underflow গ) Collision ঘ) Hazard

**✅ উত্তর: গ) Collision**
**ব্যাখ্যা:** Overflow/Underflow Stack-Queue-র পরিভাষা; Hazard Pipeline-এর ধারণা।

---

### Q5. 🟢 Dijkstra's algorithm কী নির্ণয় করে?

ক) Minimum Spanning Tree খ) Single-source shortest path গ) Topological order ঘ) Connected components

**✅ উত্তর: খ) Single-source shortest path**
**ব্যাখ্যা:** MST-এর জন্য Prim/Kruskal; Topological order-এর জন্য Kahn/DFS।

---

### Q6. 🟢 Binary Heap কোন ধরনের tree?

ক) Skewed tree খ) Full ternary tree গ) Binary Search Tree ঘ) Complete Binary Tree

**✅ উত্তর: ঘ) Complete Binary Tree**
**ব্যাখ্যা:** Heap-এর shape হলো Complete। BST-এর মতো left < right সম্পর্ক Heap-এ নেই।

---

### Q7. 🟡 একটি Binary tree-তে ঠিক ৫টি node-এর দুটি করে child আছে। Leaf node কয়টি?

ক) 6 খ) 5 গ) 4 ঘ) 7

**✅ উত্তর: ক) 6**
**ব্যাখ্যা:** n₀ = n₂ + 1 = 5 + 1 = 6।

---

### Q8. 🟡 Height h-এর Binary tree-তে (Root height = 0) সর্বোচ্চ node সংখ্যা কত?

ক) 2ʰ খ) 2ʰ − 1 গ) 2^(h+1) − 1 ঘ) 2h + 1

**✅ উত্তর: গ) 2^(h+1) − 1**
**ব্যাখ্যা:** 1 + 2 + 4 + … + 2ʰ = 2^(h+1) − 1। খ হলো Root-level = 1 ধরলে (⚠️ convention)।

---

### Q9. 🟡 AVL tree-তে একটি node-এর Balance Factor-এর অনুমোদিত মান কোনগুলো?

ক) 0, 1 খ) −1, 0, +1 গ) −2 থেকে +2 ঘ) শুধু 0

**✅ উত্তর: খ) −1, 0, +1**
**ব্যাখ্যা:** BF ±1-এর বাইরে গেলে rotation হয়। শুধু 0 হলে তা Perfect tree-এ সীমাবদ্ধ হতো।

---

### Q10. 🟡 খালি AVL tree-তে 10, 20, 30 ক্রমে insert করলে কোন rotation লাগবে?

ক) LL খ) LR গ) RL ঘ) RR

**✅ উত্তর: ঘ) RR**
**ব্যাখ্যা:** 30 হয় 20-এর right-এর right-এ; সমাধান Single Left Rotation, root হয় 20।

---

### Q11. 🟡 Adjacency List দিয়ে BFS-এর time complexity?

ক) O(V + E) খ) O(V²) গ) O(E²) ঘ) O(V log V)

**✅ উত্তর: ক) O(V + E)**
**ব্যাখ্যা:** প্রতি vertex ও edge একবার করে দেখা হয়। O(V²) হলো Adjacency Matrix-এ।

---

### Q12. 🟡 Kruskal's algorithm-এ cycle শনাক্ত করতে সাধারণত কী ব্যবহৃত হয়?

ক) Stack খ) Queue গ) Disjoint Set (Union-Find) ঘ) Hash Table

**✅ উত্তর: গ) Disjoint Set (Union-Find)**
**ব্যাখ্যা:** দুই vertex একই component-এ কিনা Union-Find দিয়ে দ্রুত যাচাই হয়। Stack/Queue এখানে কার্যকর নয়।

---

### Q13. 🟡 Open addressing-এ Linear probing-এ কোন সমস্যা দেখা দেয়?

ক) Primary clustering খ) Secondary clustering গ) Chaining overflow ঘ) Load factor > 1

**✅ উত্তর: ক) Primary clustering**
**ব্যাখ্যা:** পরপর slot ভরে বড় গুচ্ছ তৈরি হয়। Secondary clustering Quadratic-এ; Load factor > 1 Open addressing-এ অসম্ভব।

---

### Q14. 🟡 ৫টি vertex-এর Complete undirected graph-এ edge সংখ্যা কত?

ক) 20 খ) 10 গ) 5 ঘ) 25

**✅ উত্তর: খ) 10**
**ব্যাখ্যা:** n(n−1)/2 = 5×4/2 = 10। 20 হলো Directed complete graph-এর (n(n−1))।

---

### Q15. 🔴 Preorder: `A B D E C F`, Inorder: `D B E A C F` হলে Postorder কী?

ক) D B E F C A খ) D E B C F A গ) E D B F C A ঘ) D E B F C A

**✅ উত্তর: ঘ) D E B F C A**
**ব্যাখ্যা:** Root = A; Left = {D,B,E}, Right = {C,F}। Left-এর postorder `D E B`, Right-এর `F C`, শেষে `A`। বাকি অপশনে ক্রম ভেঙেছে।

---

### Q16. 🔴 n টি element থেকে Bottom-up পদ্ধতিতে Heap তৈরি (Build-Heap)-এর time complexity?

ক) O(n log n) খ) O(log n) গ) O(n) ঘ) O(n²)

**✅ উত্তর: গ) O(n)**
**ব্যাখ্যা:** নিচের level-এ বেশি node-এর heapify-তে কম কাজ লাগে, যোগফল O(n)। O(n log n) হয় n বার আলাদা insert করলে (ফাঁদ)।

---

### Q17. 🔴 কোন ক্ষেত্রে Dijkstra's algorithm ভুল ফল দিতে পারে?

ক) Negative edge weight থাকলে খ) Graph sparse হলে গ) Graph connected হলে ঘ) সব weight positive হলে

**✅ উত্তর: ক) Negative edge weight থাকলে**
**ব্যাখ্যা:** Greedy ধারণা ধরে নেয় একবার final হওয়া দূরত্ব আর কমবে না, negative edge তা ভাঙে। তখন Bellman-Ford ব্যবহার করতে হয়।

---

### Q18. 🔴 Table size 10, `h(k) = k mod 10`, Linear probing। 22, 32, 42 ক্রমে insert করলে 42 কোন index-এ বসবে?

ক) 2 খ) 4 গ) 3 ঘ) 5

**✅ উত্তর: খ) 4**
**ব্যাখ্যা:** 22→2; 32→2 দখলকৃত, তাই 3; 42→2, 3 দখলকৃত, তাই 4। অপশন 2 ও 3 দখলকৃত।

---

### Q19. 🔴 B+ Tree সম্পর্কে কোন উক্তি সঠিক?

ক) সব node-এ data record থাকে
খ) Leaf node গুলো একে অপরের সাথে যুক্ত নয়
গ) Internal node-এ data record থাকে
ঘ) সব data record leaf-এ থাকে এবং leaf গুলো linked list-এর মতো যুক্ত

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Internal node শুধু index key রাখে। ক ও গ হলো B-tree-র বৈশিষ্ট্য; খ ভুল, কারণ linked leaf-ই range query দ্রুত করে।

---

### Q20. 🔴 ৪টি vertex-এর Complete graph (K₄)-এর মোট Spanning Tree কয়টি?

ক) 4 খ) 8 গ) 16 ঘ) 12

**✅ উত্তর: গ) 16**
**ব্যাখ্যা:** Cayley's formula: nⁿ⁻² = 4² = 16। ফাঁদ: V−1 = 3 edge-এর যেকোনো নির্বাচন নয়, শুধু cycle-মুক্তগুলো।

---

# 10. Quick Revision & Memory Tricks

## ⚡ এক লাইনের পার্থক্য

| তুলনা                         | এক লাইনে                                                                      |
| ----------------------------- | ----------------------------------------------------------------------------- |
| BST বনাম Heap                 | BST-এ **Left < Node < Right**; Heap-এ **Parent ≥/≤ Children** (Complete tree) |
| B-tree বনাম B+ tree           | B+ tree-তে **data শুধু leaf-এ ও leaf linked**                                 |
| BFS বনাম DFS                  | **Queue/Level-by-level** বনাম **Stack/গভীরে**                                 |
| Prim বনাম Kruskal             | **Vertex + Priority Queue** বনাম **Edge + Union-Find**                        |
| Dijkstra বনাম Bellman-Ford    | Dijkstra **negative edge পারে না**; Bellman-Ford **পারে**                     |
| Chaining বনাম Open Addressing | Chaining-এ **α > 1 সম্ভব**; Open addressing-এ **α ≤ 1**                       |
| AVL বনাম Red-Black            | AVL **বেশি balanced (দ্রুত lookup)**; RB **কম rotation**                      |

## 📌 মনে রাখার তালিকা

- **Tree:** n node → **n−1 edge**; **n₀ = n₂ + 1**; Max node (height h) = **2^(h+1) − 1**
- **Traversal:** Pre = **NLR**, In = **LNR**, Post = **LRN**, Level = **Queue**
- **Unique tree:** In + (Pre/Post/Level) ✅; **Pre + Post ❌**
- **BST inorder = Sorted**; Worst case **O(n)** (skewed)
- **AVL:** BF ∈ {−1,0,1}; **LL→Right rot; RR→Left rot; LR/RL→Double**
- **Heap:** Insert/Delete **O(log n)**; **Build-heap O(n)**; Array: `2i+1, 2i+2`
- **Graph:** ∑deg = **2E**; Spanning tree = **V−1 edge**; K_n-এর spanning tree = **n^(n−2)**
- **Matrix = O(V²)**, **List = O(V+E)**
- **Dijkstra:** Greedy, non-negative; **Bellman-Ford O(VE)**; **Floyd-Warshall O(V³)**
- **Topological sort:** শুধু **DAG**, O(V+E)
- **Hashing:** Avg **O(1)**, Worst **O(n)**; α = n/m; **Double hashing সেরা**

## 💡 Mnemonics

- **"Pre = আগে Root, Post = পরে Root, In = মাঝে Root"**
- **"Kruskal = K for Kate (Edge sort করে)"** → Kruskal-এ **Sort edges**; **Prim = Priority queue**
- **"Dijkstra-তে ডিজিটাল ঋণাত্মক সংখ্যা চলে না"** → Dijkstra + Negative = ❌
- **"B+ = Bunch of leaves linked"**: leaf গুলো ফিতেয় বাঁধা
- **"Linear = Line-এ জট (Primary), Quadratic = বর্গে জট (Secondary)"**

---

**➡️ পরবর্তী:** Part 3 (Sorting, Searching, Algorithm Analysis)। _"Part 3"_ লিখলে শুরু করব।
