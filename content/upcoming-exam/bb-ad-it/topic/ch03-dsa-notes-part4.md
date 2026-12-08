# ch03-DSA — Part 4

## 📘 Data Structure and Algorithms — Part 4

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Study Note**
**এই Part-এ আছে:** Recursion • Algorithm Design Techniques • P, NP, NP-Complete • **Final MCQ Bank (২৫টি)**

> **চিহ্নের অর্থ:** 🔴 = Exam Trap | ⚠️ = বইভেদে মতভেদ | 💡 = Memory Trick | 🏦 = Banking প্রেক্ষাপট

## 📑 সূচিপত্র

16. [Recursion, Tower of Hanoi, Fibonacci](#16-recursion-tower-of-hanoi-fibonacci)
17. [Algorithm Design Techniques](#17-algorithm-design-techniques)
18. [P, NP, NP-Complete, NP-Hard](#18-p-np-np-complete-np-hard)
19. [Part 4-এর MCQ (১৬টি)](#19-part-4-এর-mcqs)
20. [🎯 Final MCQ Bank (২৫টি, সম্পূর্ণ Chapter থেকে)](#20-final-mcq-bank)
21. [Chapter Master Cheat Sheet](#21-chapter-master-cheat-sheet)

> **Section নম্বর:** Part 1–3-এ Section 1–15। তাই এই Part Section 16 থেকে শুরু।

---

# 16. Recursion, Tower of Hanoi, Fibonacci

## 16.1 Recursion

> **Recursion:** _A technique where a function calls itself to solve a smaller instance of the same problem._

**দুটি আবশ্যিক অংশ:**

1. **Base Case:** যেখানে recursion থামে (সরাসরি উত্তর)
2. **Recursive Case:** সমস্যাকে ছোট করে নিজেকে call

```c
int fact(int n) {
    if (n == 0 || n == 1) return 1;     // Base case
    return n * fact(n - 1);             // Recursive case
}
// fact(4) = 4 × fact(3) = 4 × 3 × fact(2) = ... = 24
```

- প্রতিটি call-এর জন্য **Call Stack**-এ একটি **Stack Frame** তৈরি হয় (parameter, local variable, return address)।
- **Base case না থাকলে** infinite recursion → **Stack Overflow**।
- `fact(n)`: Time **O(n)**, Stack space **O(n)**; `T(n) = T(n−1) + 1`।

### Recursion-এর প্রকারভেদ

| প্রকার             | বর্ণনা                                           | উদাহরণ                   |
| ------------------ | ------------------------------------------------ | ------------------------ |
| **Direct**         | ফাংশন সরাসরি নিজেকে call করে                     | `fact(n)`                |
| **Indirect**       | A → B → A (পরস্পর call)                          | `isEven() ↔ isOdd()`     |
| **Tail Recursion** | Recursive call-ই **শেষ কাজ** (পরে কিছু করার নেই) | Accumulator সহ factorial |
| **Tree Recursion** | একাধিক recursive call                            | Fibonacci (naive)        |
| **Nested**         | Argument-এই recursive call                       | Ackermann function       |

- **Tail recursion** কে সহজে loop-এ রূপান্তর করা যায় (Tail Call Optimization); তবে এটি **ভাষা/কম্পাইলারের ওপর নির্ভর** (যেমন C/C++ কম্পাইলার করতে পারে, Python ও Java সাধারণত করে না)।

### Recursion বনাম Iteration

| বিষয়  | **Recursion**                              | **Iteration**     |
| ------ | ------------------------------------------ | ----------------- |
| Code   | সংক্ষিপ্ত, পরিষ্কার                        | তুলনামূলক দীর্ঘ   |
| Memory | **Stack ব্যবহার করে (বেশি)**               | কম (সাধারণত O(1)) |
| গতি    | ধীর (call overhead)                        | দ্রুত             |
| বিপদ   | **Stack Overflow**                         | Infinite loop     |
| উপযোগী | Tree/Graph, Divide & Conquer, Backtracking | সরল পুনরাবৃত্তি   |

**আরও Recursion উদাহরণ:**

- **GCD (Euclid):** `gcd(a, b) = (b == 0) ? a : gcd(b, a % b)`; `gcd(48, 18) = gcd(18, 12) = gcd(12, 6) = gcd(6, 0) = 6`
- **Power:** `power(x, n) = x × power(x, n−1)`
- Tree traversal, Binary search (recursive), Permutation generation

---

## 16.2 Tower of Hanoi

> **সমস্যা:** ৩টি peg (A=Source, B=Auxiliary, C=Destination) এবং n টি disk (নিচে বড়, উপরে ছোট)। সব disk A থেকে C-তে সরাতে হবে।
> **নিয়ম:** (১) একবারে **একটি** disk (২) **বড় disk ছোটর ওপর রাখা যাবে না**।

**Recursive Algorithm:**

```
Hanoi(n, A, C, B):          // n টি disk A থেকে C-তে, B সহায়ক
    if n == 0: return
    Hanoi(n-1, A, B, C)     // (১) n-1 টি disk A → B
    Move disk n : A → C     // (২) সবচেয়ে বড় disk A → C
    Hanoi(n-1, B, C, A)     // (৩) n-1 টি disk B → C
```

**Recurrence:** `T(n) = 2T(n−1) + 1`, `T(0) = 0` ⟹ **T(n) = 2ⁿ − 1**

| n (disk)       | 1   | 2   | 3     | 4      | 5   | 10   | 64      |
| -------------- | --- | --- | ----- | ------ | --- | ---- | ------- |
| সর্বনিম্ন move | 1   | 3   | **7** | **15** | 31  | 1023 | 2⁶⁴ − 1 |

**n = 3-এর ৭টি move (A → C, সহায়ক B):**

| #   | Move              |     | #   | Move          |
| --- | ----------------- | --- | --- | ------------- |
| 1   | Disk 1: A → C     |     | 5   | Disk 1: B → A |
| 2   | Disk 2: A → B     |     | 6   | Disk 2: B → C |
| 3   | Disk 1: C → B     |     | 7   | Disk 1: A → C |
| 4   | **Disk 3: A → C** |     |     |               |

**গুরুত্বপূর্ণ তথ্য:**

- **Time = O(2ⁿ)**; **Space = O(n)** (recursion depth)।
- **ছোটতম disk (Disk 1)** মোট **2^(n−1)** বার move হয় (n = 4 → **8** বার)।
- **Disk k** (ছোট থেকে গণনায়) মোট **2^(n−k)** বার সরে।
- মোট function call সংখ্যা = **2^(n+1) − 1**।
- কিংবদন্তি: ৬৪ disk-এর Tower; সরাতে 2⁶⁴ − 1 move লাগে (বাস্তবে অসম্ভব রকম দীর্ঘ সময়)।
- 🔴 **Move = 2ⁿ − 1** (2ⁿ বা 2n নয়)।

---

## 16.3 Fibonacci

**সংজ্ঞা:** `F(0) = 0`, `F(1) = 1`, `F(n) = F(n−1) + F(n−2)`

```
n    : 0  1  2  3  4  5  6   7   8   9   10
F(n) : 0  1  1  2  3  5  8  13  21  34  55
```

### পদ্ধতি ও Complexity তুলনা

| পদ্ধতি                                    | Time                                                         | Space         | মন্তব্য                    |
| ----------------------------------------- | ------------------------------------------------------------ | ------------- | -------------------------- |
| **Naive Recursion**                       | **O(φⁿ) ≈ O(1.618ⁿ)** (সাধারণত "Exponential, O(2ⁿ)" বলা হয়) | O(n) (stack)  | একই উপ-সমস্যা বারবার হিসাব |
| **Memoization** (Top-down DP)             | **O(n)**                                                     | O(n)          | হিসাব করা মান সংরক্ষণ      |
| **Tabulation** (Bottom-up DP)             | O(n)                                                         | O(n)          | Table ভরাট                 |
| **Iterative (দুটি variable)**             | O(n)                                                         | **O(1)**      | সবচেয়ে সহজ ও দক্ষ         |
| **Matrix Exponentiation / Fast Doubling** | **O(log n)**                                                 | O(1)/O(log n) | Advanced                   |
| **Binet's Formula**                       | O(1) (তাত্ত্বিক)                                             | O(1)          | Floating-point ভুলের ঝুঁকি |

**Naive Recursion-এ call সংখ্যা** (`C(n) = C(n−1) + C(n−2) + 1`, `C(0) = C(1) = 1`):

| n        | 0   | 1   | 2   | 3   | 4   | 5      |
| -------- | --- | --- | --- | --- | --- | ------ |
| মোট call | 1   | 1   | 3   | 5   | 9   | **15** |

```
                   F(4)
                 /      \
             F(3)        F(2)
            /    \       /   \
         F(2)   F(1)   F(1)  F(0)
         /  \
      F(1)  F(0)        ← F(2), F(1), F(0) বারবার হিসাব হচ্ছে (Overlapping Subproblems)
```

- **Golden Ratio** φ = (1 + √5)/2 ≈ **1.618**; `F(n+1)/F(n) → φ`।
- 🔴 **Naive Fibonacci সরল দেখালেও Exponential time**; Memoization-এ **O(n)**।
- Naive Fibonacci-র **Time Recurrence** `T(n) = T(n−1) + T(n−2) + 1` (Tree recursion)।

## 16.4 🔴 Common Confusions & Exam Traps

- 🔴 **Hanoi:** Move = **2ⁿ − 1**; Time **O(2ⁿ)**; Stack **O(n)**।
- 🔴 **Naive Fibonacci = Exponential**, **Memoized = O(n)**।
- 🔴 **Recursion-এ Base case না থাকলে Stack Overflow**।
- 🔴 **Recursive factorial-এর space O(n)** (stack frame), iterative-এ O(1)।
- 🔴 **Tail recursion** optimize করা যায়; তবে সব ভাষায় automatic নয়।

---

# 17. Algorithm Design Techniques

```mermaid
graph TD
  A["Algorithm Design Techniques"] --> DC["Divide and Conquer"]
  A --> GR["Greedy"]
  A --> DP["Dynamic Programming"]
  A --> BT["Backtracking"]
  A --> BB["Branch and Bound"]
```

## 17.1 Divide and Conquer (D&C)

> **ধারণা:** সমস্যাকে **ছোট স্বাধীন (independent) উপ-সমস্যায়** ভাঙো → প্রতিটি সমাধান করো → ফলাফল **Combine** করো।

**ধাপ:** **Divide → Conquer → Combine**

| উদাহরণ                   | Recurrence               | Complexity         |
| ------------------------ | ------------------------ | ------------------ |
| Merge Sort               | `2T(n/2) + n`            | O(n log n)         |
| Quick Sort               | `2T(n/2) + n` (best/avg) | O(n log n) avg     |
| Binary Search            | `T(n/2) + 1`             | O(log n)           |
| Strassen's Matrix Mult.  | `7T(n/2) + n²`           | O(n^2.81)          |
| Karatsuba Multiplication | `3T(n/2) + n`            | O(n^1.58)          |
| Max-Min খোঁজা            | `2T(n/2) + 2`            | **3n/2 − 2** তুলনা |

- উপ-সমস্যাগুলো **স্বাধীন** (Overlap নেই)। Overlap থাকলে **DP** ব্যবহার হয়।
- সাধারণত **Recursion** দিয়ে বাস্তবায়ন; **Master Theorem** দিয়ে বিশ্লেষণ।

## 17.2 Greedy Method

> **ধারণা:** প্রতিটি ধাপে **তাৎক্ষণিক সেরা (locally optimal)** পছন্দ নাও, আশা করে যে এতে **global optimum** মিলবে। **পিছনে ফেরা (backtrack) নেই।**

**দুটি শর্ত:** **Greedy Choice Property** ও **Optimal Substructure**।

| Greedy Algorithm                  | কৌশল                                                                            |
| --------------------------------- | ------------------------------------------------------------------------------- |
| **Activity Selection**            | **শেষ হওয়ার সময় (finish time)** অনুযায়ী sort করে সামঞ্জস্যপূর্ণ activity নাও |
| **Fractional Knapsack**           | **Value/Weight অনুপাত** বেশি যেটির, আগে নাও (অংশ ভাঙা যায়)                     |
| **Huffman Coding**                | সর্বনিম্ন frequency-র দুটি node বারবার merge (Min-Heap); O(n log n)             |
| **Prim / Kruskal**                | MST                                                                             |
| **Dijkstra**                      | Non-negative weight-এ Shortest Path                                             |
| **Job Sequencing with Deadlines** | সর্বোচ্চ profit-এর job আগে                                                      |
| **Optimal Merge Pattern**         | ছোট file আগে merge                                                              |

### ⚠️ Greedy সবসময় Optimal নয়

**Coin Change উদাহরণ:** মুদ্রার মান `{1, 3, 4}`, লক্ষ্য **6**

- Greedy: `4 + 1 + 1` = **৩টি** মুদ্রা ✗
- সর্বোত্তম: `3 + 3` = **২টি** মুদ্রা ✔ (DP দিয়ে মেলে)

**0/1 Knapsack-এ Greedy ব্যর্থ:** Weight `[1, 3, 4, 5]`, Value `[1, 4, 5, 7]`, ক্ষমতা W = 7

- অনুপাত: 1, 1.33, 1.25, **1.4** → Greedy আগে Item 4 (w=5, v=7), তারপর Item 1 (w=1, v=1) = **8**
- আসল সর্বোত্তম = Item 2 + Item 3 (w = 3+4 = 7) = **9** ✔
- **Fractional**-এ (অংশ ভাঙা গেলে): Item 4 পুরো (7) + Item 2-এর 2/3 অংশ (≈ 2.67) = **≈ 9.67**

🏦 **ব্যাংকিং প্রেক্ষাপট:** ATM-এ নোট বিতরণ বা টাকা ভাঙানো (Coin change) সাধারণত Greedy পদ্ধতিতে করা হয়, কারণ নোটের মান এমনভাবে সাজানো যে Greedy সর্বোত্তম ফল দেয়। এটি মুদ্রামানের ওপর নির্ভর, সব মানের জন্য সত্য নয়।

## 17.3 Dynamic Programming (DP)

> **ধারণা:** জটিল সমস্যাকে **Overlapping উপ-সমস্যায়** ভেঙে প্রতিটির ফল **একবার হিসাব করে সংরক্ষণ** করা, যাতে পুনরায় হিসাব না লাগে।

**দুটি শর্ত:** **Overlapping Subproblems** ও **Optimal Substructure**।

|        | **Memoization (Top-down)** | **Tabulation (Bottom-up)**  |
| ------ | -------------------------- | --------------------------- |
| পদ্ধতি | Recursion + Cache          | Iteration + Table           |
| ক্রম   | প্রয়োজন হলে হিসাব         | ছোট থেকে বড় ক্রমে সব হিসাব |
| Stack  | Recursion stack লাগে       | লাগে না                     |

| DP Problem                           | Time                  | মন্তব্য                 |
| ------------------------------------ | --------------------- | ----------------------- |
| **0/1 Knapsack**                     | **O(nW)**             | Pseudo-polynomial       |
| **Longest Common Subsequence (LCS)** | **O(m·n)**            |                         |
| **Matrix Chain Multiplication**      | **O(n³)**             |                         |
| **Floyd-Warshall**                   | **O(V³)**             | All-pairs shortest path |
| **Bellman-Ford**                     | O(V·E)                | Negative edge সামলায়   |
| **Edit Distance**                    | O(m·n)                |                         |
| **Longest Increasing Subsequence**   | O(n²) (বা O(n log n)) |                         |
| **Coin Change (min coins)**          | O(n × amount)         |                         |
| **Fibonacci**                        | O(n)                  | Memoized                |
| **TSP (Held-Karp)**                  | O(n² · 2ⁿ)            |                         |

**0/1 Knapsack recurrence:** `dp[i][w] = max( dp[i−1][w], vᵢ + dp[i−1][w − wᵢ] )`

**LCS recurrence:** `X[i] == Y[j] হলে dp[i][j] = dp[i−1][j−1] + 1`, নইলে `max(dp[i−1][j], dp[i][j−1])`
**উদাহরণ:** `X = "AGGTAB"`, `Y = "GXTXAYB"` ⟹ LCS = **"GTAB"**, দৈর্ঘ্য **4**।

## 17.4 Backtracking

> **ধারণা:** সমাধান **ধাপে ধাপে গড়ে** তোলা; কোনো ধাপে **শর্ত ভাঙলে পিছনে ফিরে (backtrack)** অন্য পথ চেষ্টা। **State-space tree**-তে **DFS** ধরনের অনুসন্ধান; অপ্রয়োজনীয় শাখা **ছাঁটা (Pruning)** হয়।

**উদাহরণ:** **N-Queens**, **Sudoku**, **Graph (m-)Coloring**, **Hamiltonian Cycle**, **Subset Sum**, **Rat in a Maze**, Permutation generation।

| N-Queens   | 1   | 2   | 3   | 4     | 5   | 6   | 7   | 8      |
| ---------- | --- | --- | --- | ----- | --- | --- | --- | ------ |
| মোট সমাধান | 1   | 0   | 0   | **2** | 10  | 4   | 40  | **92** |

- Worst case সাধারণত **Exponential** (যেমন O(n!))।

## 17.5 Branch and Bound

> **ধারণা:** **Optimization** সমস্যার জন্য state-space tree অনুসন্ধান; প্রতিটি node-এর জন্য **Bound (সীমা)** হিসাব করে, সম্ভাবনাহীন শাখা **বাদ (prune)** দেওয়া হয়। সাধারণত **BFS / Least-Cost (Priority Queue)** ভিত্তিক।

**উদাহরণ:** **0/1 Knapsack**, **Travelling Salesman Problem**, **Job Assignment Problem**।

|               | **Backtracking**                                | **Branch and Bound**                        |
| ------------- | ----------------------------------------------- | ------------------------------------------- |
| সমস্যার ধরন   | Decision/Enumeration (সব সমাধান বা যেকোনো একটি) | **Optimization** (min/max)                  |
| অনুসন্ধান     | **DFS**                                         | **BFS / Best-first** (Queue/Priority Queue) |
| Bound ব্যবহার | না                                              | **হ্যাঁ** (ছাঁটাইয়ের জন্য)                 |
| উদাহরণ        | N-Queens, Sudoku                                | TSP, Knapsack                               |

## 17.6 📊 কোন Algorithm কোন Technique-এর (Exam-এর প্রিয় প্রশ্ন)

| Technique               | Algorithm/সমস্যা                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| **Divide & Conquer**    | Merge Sort, Quick Sort, Binary Search, Strassen, Karatsuba                                             |
| **Greedy**              | **Prim, Kruskal, Dijkstra**, Huffman, Fractional Knapsack, Activity Selection, Job Sequencing          |
| **Dynamic Programming** | **0/1 Knapsack, LCS, Matrix Chain, Floyd-Warshall, Bellman-Ford**, Edit Distance, Fibonacci (memoized) |
| **Backtracking**        | **N-Queens, Sudoku, Graph Coloring, Hamiltonian Cycle**, Subset Sum                                    |
| **Branch & Bound**      | **TSP, 0/1 Knapsack** (বিকল্প পদ্ধতি), Job Assignment                                                  |

## 17.7 Technique-এর তুলনা

| বিষয়              | **D&C**                   | **Greedy**                   | **DP**                       |
| ------------------ | ------------------------- | ---------------------------- | ---------------------------- |
| উপ-সমস্যা          | স্বাধীন                   | একটি সিদ্ধান্ত পরপর          | **Overlapping**              |
| সিদ্ধান্ত          | সব ভাগ সমাধান করে combine | **একবার নিয়ে আর বদলায় না** | সব সম্ভাবনা বিবেচনা, সংরক্ষণ |
| Optimal গ্যারান্টি | সমস্যা-নির্ভর             | **সবসময় নয়**               | **হ্যাঁ** (শর্ত মানলে)       |
| গতি/Memory         | মাঝারি                    | **দ্রুত, কম memory**         | বেশি memory (table)          |

## 17.8 🔴 Common Confusions & Exam Traps

- 🔴 **Fractional Knapsack = Greedy; 0/1 Knapsack = DP** (Greedy সঠিক নয়)।
- 🔴 **Dijkstra, Prim, Kruskal = Greedy**; **Floyd-Warshall, Bellman-Ford = DP**।
- 🔴 **Merge/Quick sort = D&C**; **Binary Search-ও D&C**।
- 🔴 **D&C-তে উপ-সমস্যা স্বাধীন; DP-তে Overlapping**।
- 🔴 **Backtracking = DFS + Pruning (Decision problem)**; **Branch & Bound = Optimization + Bound**।
- 🔴 **N-Queens = Backtracking**; 4-Queens-এ **২টি**, 8-Queens-এ **৯২টি** সমাধান।
- 🔴 **Greedy-তে পিছনে ফেরা নেই**; Backtracking-এ আছে।
- 🔴 **0/1 Knapsack O(nW) = Pseudo-polynomial** (W-এর **মানের** ওপর নির্ভর, input-এর bit দৈর্ঘ্যের ওপর নয়)।

---

# 18. P, NP, NP-Complete, NP-Hard

## 18.1 মূল ধারণা

> **Decision Problem:** যার উত্তর **হ্যাঁ/না**।
> **Polynomial time:** O(nᵏ) (k ধ্রুবক), যেমন O(n), O(n²), O(n log n)। এগুলোকে "দক্ষ" ধরা হয়। **Exponential (2ⁿ, n!)** কে অদক্ষ ধরা হয়।

| Class                                        | সংজ্ঞা                                                                                                                                                                                   |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **P**                                        | যেসব decision problem **Deterministic** machine-এ **Polynomial time**-এ **সমাধান** করা যায়                                                                                              |
| **NP** (**N**ondeterministic **P**olynomial) | যেসব decision problem-এর **প্রদত্ত সমাধান (certificate) Polynomial time-এ যাচাই (verify)** করা যায় (সমতুল্য: Non-deterministic machine-এ polynomial time-এ সমাধানযোগ্য)                 |
| **NP-Hard**                                  | যেকোনো NP সমস্যা যার প্রতি **Polynomial-time-এ reduce** করা যায়; অর্থাৎ **NP-এর সবচেয়ে কঠিনদের মতোই কঠিন বা তার চেয়ে কঠিন** (NP-তে থাকা বাধ্যতামূলক নয়, Decision problem হওয়াও নয়) |
| **NP-Complete (NPC)**                        | **NP-তে আছে এবং NP-Hard** (NP-এর "সবচেয়ে কঠিন" সমস্যা)                                                                                                                                  |

> **সম্পর্ক:** **P ⊆ NP** (প্রমাণিত)। **P = NP কি না — এখনও অমীমাংসিত** (Clay Millennium Prize সমস্যা, পুরস্কার US$ 1 মিলিয়ন)।
> **NPC = NP ∩ NP-Hard**।

```
   (P ≠ NP ধরলে সাধারণ চিত্র)

   ┌───────────────────────── NP-Hard ─────────────────────────┐
   │                                                            │
   │     ┌──────────────── NP ────────────────┐                 │
   │     │   ┌──── P ────┐     ┌── NP-Complete ──┐              │
   │     │   │           │     │                 │              │
   │     │   └───────────┘     └─────────────────┘              │
   │     └────────────────────────────────────────┘             │
   │       (Halting problem: NP-Hard, কিন্তু NP-তে নেই)          │
   └────────────────────────────────────────────────────────────┘
```

## 18.2 Reduction ও গুরুত্বপূর্ণ ফল

- **Reduction (A ≤ₚ B):** সমস্যা A-কে polynomial time-এ B-তে রূপান্তর; B সমাধান হলে A-ও সমাধান।
- **Cook–Levin Theorem (১৯৭১):** **SAT (Boolean Satisfiability)** হলো **প্রথম প্রমাণিত NP-Complete** সমস্যা।
- **Karp (১৯৭২):** ২১টি সমস্যা NP-Complete প্রমাণ।
- **কোনো একটি NPC সমস্যা Polynomial time-এ সমাধান হলে ⟹ P = NP**।
- নতুন সমস্যা NPC প্রমাণ: (১) সমস্যাটি NP-তে আছে দেখাও (২) পরিচিত একটি NPC সমস্যা এর প্রতি reduce করো।

## 18.3 উদাহরণ

| Class                                    | সমস্যা                                                                                                                                                                                                                        |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **P**                                    | Sorting, Searching, **Shortest Path (Dijkstra)**, **MST (Prim/Kruskal)**, GCD, Linear Programming, 2-SAT, **Primality Testing (AKS)**, Bipartite check, 2-Coloring                                                            |
| **NP-Complete**                          | **SAT, 3-SAT**, **Clique**, **Vertex Cover**, **Independent Set**, **Hamiltonian Cycle/Path**, **TSP (Decision)**, **Subset Sum**, **0/1 Knapsack (Decision)**, **Graph Coloring (k ≥ 3)**, Partition, Bin Packing (Decision) |
| **NP-Hard (NP-তে নেই)**                  | **Halting Problem**, **TSP/Knapsack-এর Optimization রূপ**                                                                                                                                                                     |
| **NP-তে আছে, NPC/P কোনোটি প্রমাণিত নয়** | **Integer Factorization**, **Graph Isomorphism**                                                                                                                                                                              |

⚠️ **TSP নিয়ে পরিভাষাগত মতভেদ:** কঠোরভাবে **TSP-এর Decision version ("দৈর্ঘ্য ≤ k এমন tour আছে কি?") NP-Complete**, আর **Optimization version NP-Hard**। অনেক বইয়ে "TSP is NP-complete" বলা হয়। **MCQ-তে "NP-Hard" ও "NP-Complete" দুটোর একটি থাকলে প্রশ্নের শব্দ দেখো; দুটিই থাকলে সাধারণত Decision = NPC, Optimization = NP-Hard।**

🏦 **ব্যাংকিং/Cyber Security প্রেক্ষাপট:** **RSA Encryption**-এর নিরাপত্তা **Integer Factorization**-এর কঠিনতার ওপর নির্ভর করে (এটি NP-তে আছে, কিন্তু P-তে আছে বলে জানা নেই, এটি NP-Complete কি না **অজানা**)। অনলাইন ব্যাংকিং ও Digital Signature এই ধারণার ওপর দাঁড়িয়ে।

## 18.4 NP-Hard সমস্যার মোকাবিলা

**Approximation Algorithm**, **Heuristic/Metaheuristic** (Genetic Algorithm ইত্যাদি), **Branch & Bound**, **Dynamic Programming** (ছোট ইনপুটে), **বিশেষ ক্ষেত্রে সীমাবদ্ধ করা**।

## 18.5 🔴 Common Confusions & Exam Traps

- 🔴 **NP = "Not Polynomial" ভুল!** সঠিক: **Non-deterministic Polynomial**।
- 🔴 **P ⊆ NP** সত্য; **P = NP** অমীমাংসিত; **P ≠ NP-ও এখনো প্রমাণিত নয়**।
- 🔴 **NP-Hard ≠ NP-Complete**: NPC = **NP + NP-Hard**; NP-Hard সমস্যা NP-তে নাও থাকতে পারে।
- 🔴 **Halting Problem NP-Hard, কিন্তু NP-তে নেই** (এমনকি Undecidable)।
- 🔴 **2-SAT ∈ P, কিন্তু 3-SAT NPC**; **2-Coloring ∈ P, 3-Coloring NPC**।
- 🔴 **Dijkstra, MST, Sorting P-তে**; **Hamiltonian Cycle, Clique, Subset Sum NPC**।
- 🔴 **0/1 Knapsack-এর O(nW) polynomial নয়, pseudo-polynomial**; তাই সমস্যাটি NPC হিসেবেই গণ্য।
- 🔴 **Cook-Levin = SAT প্রথম NPC**।
- 🔴 **NP-Complete সমস্যা সমাধান করা যায় না তা নয়**; ছোট input-এ সম্ভব, বড় input-এ কোনো পরিচিত দক্ষ পদ্ধতি নেই।

---

# 19. Part 4-এর MCQs

> **Difficulty:** 🟢 Easy (5টি) | 🟡 Medium (6টি) | 🔴 Tricky (5টি)
> **উত্তর বণ্টন:** ক = 4, খ = 4, গ = 4, ঘ = 4

### Q1. 🟢 Tower of Hanoi-তে n টি disk সরাতে সর্বনিম্ন কয়টি move লাগে?

ক) 2ⁿ − 1 খ) 2ⁿ গ) n² ঘ) 2n − 1

**✅ উত্তর: ক) 2ⁿ − 1**
**ব্যাখ্যা:** `T(n) = 2T(n−1) + 1` ⟹ 2ⁿ − 1 (n = 3 → 7)। খ ও ঘ সাধারণ ভুল সূত্র; গ বহুপদী, কিন্তু Hanoi exponential।

---

### Q2. 🟢 Infinite recursion এড়াতে Recursive function-এ অবশ্যই কী থাকতে হবে?

ক) Loop খ) Base case গ) Global variable ঘ) Pointer

**✅ উত্তর: খ) Base case**
**ব্যাখ্যা:** Base case-ই recursion থামায়। বাকিগুলো আবশ্যক নয়।

---

### Q3. 🟢 Recursion-এ function call-এর তথ্য কোথায় জমা থাকে?

ক) Queue খ) Tree গ) Stack ঘ) Hash table

**✅ উত্তর: গ) Stack**
**ব্যাখ্যা:** Call Stack-এ প্রতিটি call-এর Stack Frame থাকে (LIFO)। Queue FIFO, তাই call-return-এর ক্রম মেলে না।

---

### Q4. 🟢 Merge Sort কোন algorithm design technique-এর উদাহরণ?

ক) Greedy খ) Dynamic Programming গ) Backtracking ঘ) Divide and Conquer

**✅ উত্তর: ঘ) Divide and Conquer**
**ব্যাখ্যা:** ভাগ করো, আলাদা sort করো, Merge করো। উপ-সমস্যা স্বাধীন, তাই DP নয়।

---

### Q5. 🟢 Fibonacci সংজ্ঞা `F(0)=0, F(1)=1` হলে F(7) কত?

ক) 13 খ) 8 গ) 21 ঘ) 11

**✅ উত্তর: ক) 13**
**ব্যাখ্যা:** 0, 1, 1, 2, 3, 5, 8, **13**। 8 হলো F(6); 21 হলো F(8)।

---

### Q6. 🟡 Fractional Knapsack কোন technique-এ সঠিক সর্বোত্তম সমাধান দেয়?

ক) Dynamic Programming খ) Backtracking গ) Greedy ঘ) Branch and Bound

**✅ উত্তর: গ) Greedy**
**ব্যাখ্যা:** Value/Weight অনুপাত অনুযায়ী Greedy-ই optimal (অংশ ভাঙা যায় বলে)। DP ব্যবহার হয় 0/1 Knapsack-এ।

---

### Q7. 🟡 0/1 Knapsack সমস্যা সাধারণত কোন technique-এ সমাধান করা হয়?

ক) Greedy (অনুপাত ধরে) খ) Divide and Conquer গ) শুধু Backtracking ঘ) Dynamic Programming

**✅ উত্তর: ঘ) Dynamic Programming**
**ব্যাখ্যা:** Time O(nW)। অনুপাত-Greedy 0/1-এ ভুল ফল দিতে পারে; D&C-তে উপ-সমস্যা overlap করে।

---

### Q8. 🟡 Dynamic Programming প্রয়োগের দুটি মূল শর্ত কী?

ক) Overlapping subproblems ও Optimal substructure
খ) Greedy choice ও Pruning
গ) Divide ও Combine
ঘ) Randomization ও Heuristic

**✅ উত্তর: ক)**
**ব্যাখ্যা:** খ Greedy/Backtracking-এর ধারণা; গ D&C-র; ঘ আলাদা পদ্ধতি।

---

### Q9. 🟡 N-Queens সমস্যা কোন technique-এর ক্লাসিক উদাহরণ?

ক) Greedy খ) Backtracking গ) Dynamic Programming ঘ) Divide and Conquer

**✅ উত্তর: খ) Backtracking**
**ব্যাখ্যা:** Queen বসাতে বসাতে শর্ত ভাঙলে পিছনে ফিরে অন্য ঘর চেষ্টা করা হয়।

---

### Q10. 🟡 নিচের কোনটি Greedy algorithm **নয়**?

ক) Prim খ) Kruskal গ) Floyd-Warshall ঘ) Huffman Coding

**✅ উত্তর: গ) Floyd-Warshall**
**ব্যাখ্যা:** Floyd-Warshall হলো Dynamic Programming (O(V³))। বাকি তিনটি Greedy।

---

### Q11. 🟡 4-Queens সমস্যার মোট (ভিন্ন) সমাধান সংখ্যা কত?

ক) 1 খ) 2 গ) 4 ঘ) 8

**✅ উত্তর: খ) 2**
**ব্যাখ্যা:** 4×4 বোর্ডে ঠিক ২টি বিন্যাস সম্ভব। 8-Queens-এ ৯২টি।

---

### Q12. 🔴 কোন সমস্যাকে NP-Complete বলা হয়?

ক) যা NP-তে আছে এবং NP-Hard খ) যা শুধু NP-Hard গ) যা P-তে আছে ঘ) যা Undecidable

**✅ উত্তর: ক)**
**ব্যাখ্যা:** NPC = NP ∩ NP-Hard। খ-তে NP-তে থাকার শর্ত নেই (যেমন Halting); গ হলে সমস্যাটি সহজ শ্রেণির; ঘ Decidability সংক্রান্ত, ভিন্ন ধারণা।

---

### Q13. 🔴 নিচের কোন সমস্যাটি (Decision version) NP-Complete?

ক) Dijkstra-র Shortest Path খ) MST নির্ণয় গ) Hamiltonian Cycle ঘ) Sorting

**✅ উত্তর: গ) Hamiltonian Cycle**
**ব্যাখ্যা:** ক, খ, ঘ তিনটিই P-তে (পলিনোমিয়াল সময়ে সমাধানযোগ্য)।

---

### Q14. 🔴 0/1 Knapsack: Weight `[1, 3, 4, 5]`, Value `[1, 4, 5, 7]`, ক্ষমতা 7। সর্বোচ্চ Value কত?

ক) 8 খ) 9 গ) 10 ঘ) 12

**✅ উত্তর: খ) 9**
**ব্যাখ্যা:** Item 2 + Item 3 (w = 3+4 = 7, v = 4+5 = 9)। Greedy অনুপাত-পদ্ধতিতে 8 আসে (ফাঁদ)। 10 ও 12 ক্ষমতা ছাড়িয়ে যায়।

---

### Q15. 🔴 Tower of Hanoi-তে ৪টি disk থাকলে সবচেয়ে ছোট disk মোট কতবার move হয়?

ক) 4 খ) 7 গ) 15 ঘ) 8

**✅ উত্তর: ঘ) 8**
**ব্যাখ্যা:** ছোটতম disk **2^(n−1) = 2³ = 8** বার সরে। 15 হলো মোট move; 7 হলো n = 3-এর মোট move।

---

### Q16. 🔴 Naive recursive Fibonacci `fib(5)` গণনায় মোট কয়টি function call হয় (`fib(0)`, `fib(1)`-ও গণ্য)?

ক) 8 খ) 11 গ) 13 ঘ) 15

**✅ উত্তর: ঘ) 15**
**ব্যাখ্যা:** `C(n) = C(n−1) + C(n−2) + 1`: C(2)=3, C(3)=5, C(4)=9, C(5)=15। 8 হলো F(6) এর মান, call সংখ্যা নয়।

---

# 20. Final MCQ Bank

> **সম্পূর্ণ Chapter (Subtopic ১–১৪) থেকে মিশ্র ২৫টি MCQ**
> **Difficulty:** 🟢 Easy ৮টি (৩২%) | 🟡 Medium ১০টি (৪০%) | 🔴 Tricky ৭টি (২৮%)
> **উত্তর বণ্টন:** ক = 6, খ = 6, গ = 6, ঘ = 7

### Q1. 🟢 Queue ADT-কে কোন data structure দিয়ে implement করা যায়?

ক) শুধু Array খ) শুধু Linked List গ) Array ও Linked List উভয় দিয়ে ঘ) কোনোটি দিয়েই নয়

**✅ উত্তর: গ)**
**ব্যাখ্যা:** ADT implementation-নিরপেক্ষ; ক ও খ আংশিক সত্য মাত্র।

---

### Q2. 🟢 `m × n` 2D array (0-based) Row-major order-এ `A[i][j]`-এর Base থেকে element-offset কত?

ক) m·j + i খ) n·i + j গ) m·i + j ঘ) n·j + i

**✅ উত্তর: খ) n·i + j**
**ব্যাখ্যা:** Row-major-এ আগের i সংখ্যক row (প্রতিটিতে n) পার হয়ে j। ক হলো Column-major-এর রূপ।

---

### Q3. 🟢 n টি node-ওয়ালা Doubly Linked List-এ মোট pointer field কয়টি?

ক) n খ) n + 1 গ) 2n ঘ) 2n + 1

**✅ উত্তর: গ) 2n**
**ব্যাখ্যা:** প্রতি node-এ `prev` ও `next` (NULL সহ)। ক Singly list-এর।

---

### Q4. 🟢 `A*B+C`-এর Postfix রূপ কোনটি?

ক) `AB*C+` খ) `ABC*+` গ) `*AB+C` ঘ) `AB+C*`

**✅ উত্তর: ক) `AB*C+`**
**ব্যাখ্যা:** আগে `A*B` ⟹ `AB*`, তারপর `+C`। খ হলো `A+B*C`-এর; গ Prefix-ধাঁচের; ঘ `(A+B)*C`-এর।

---

### Q5. 🟢 একটি undirected graph-এ ৭টি edge থাকলে সব vertex-এর degree-এর যোগফল কত?

ক) 7 খ) 14 গ) 21 ঘ) 49

**✅ উত্তর: খ) 14**
**ব্যাখ্যা:** Handshaking Lemma: ∑deg = 2E = 14।

---

### Q6. 🟢 Hash function `h(k) = k mod 7`-এ `k = 50` হলে index কত?

ক) 1 খ) 7 গ) 6 ঘ) 0

**✅ উত্তর: ক) 1**
**ব্যাখ্যা:** 50 = 7×7 + 1। Remainder সর্বদা 0–6 পরিসরে, তাই খ হতে পারে না।

---

### Q7. 🟢 ৬টি vertex-এর একটি connected graph-এর Spanning Tree-তে কয়টি edge থাকে?

ক) 6 খ) 4 গ) 7 ঘ) 5

**✅ উত্তর: ঘ) 5**
**ব্যাখ্যা:** Spanning tree-তে edge = V − 1 = 5।

---

### Q8. 🟢 `f(n) = 4n³ + 2n + 7` হলে Θ কত?

ক) Θ(n) খ) Θ(n²) গ) Θ(n⁴) ঘ) Θ(n³)

**✅ উত্তর: ঘ) Θ(n³)**
**ব্যাখ্যা:** সর্বোচ্চ ঘাত রাখো, ধ্রুবক ও নিম্নপদ বাদ।

---

### Q9. 🟡 Circular Queue-র MAX = 6, front = 3, rear = 1 (front থেকে rear পর্যন্ত wrap করে element আছে)। element সংখ্যা কত?

ক) 2 খ) 4 গ) 5 ঘ) 3

**✅ উত্তর: গ) 5**
**ব্যাখ্যা:** Index 3, 4, 5, 0, 1 ⟹ `(rear − front + MAX) % MAX + 1 = (1−3+6)%6 + 1 = 5`।

---

### Q10. 🟡 একটি Perfect Binary Tree-তে মোট ৩১টি node। Height কত (Root height = 0)?

ক) 3 খ) 4 গ) 5 ঘ) 15

**✅ উত্তর: খ) 4**
**ব্যাখ্যা:** 2^(h+1) − 1 = 31 ⟹ h = 4। (Root level = 1 ধরলে 5 লেভেল, ⚠️ convention।)

---

### Q11. 🟡 Radix Sort-এ প্রতি digit-এর sort-এ কোন বৈশিষ্ট্য আবশ্যক?

ক) In-place খ) Comparison-based গ) Recursive ঘ) Stable

**✅ উত্তর: ঘ) Stable**
**ব্যাখ্যা:** আগের digit-এর ক্রম রক্ষা করতে Stable sort (সাধারণত Counting sort) লাগে।

---

### Q12. 🟡 সমবণ্টিত sorted data-তে Interpolation Search-এর গড় time complexity?

ক) O(log log n) খ) O(n) গ) O(√n) ঘ) O(n log n)

**✅ উত্তর: ক) O(log log n)**
**ব্যাখ্যা:** মান অনুযায়ী অনুমান করে লাফ দেয়। Worst case O(n); O(√n) হলো Jump Search।

---

### Q13. 🟡 Recursive `factorial(n)`-এর call stack space complexity কত?

ক) O(1) খ) O(log n) গ) O(n²) ঘ) O(n)

**✅ উত্তর: ঘ) O(n)**
**ব্যাখ্যা:** n টি Stack Frame একসাথে থাকে। Iterative সংস্করণে O(1)।

---

### Q14. 🟡 Activity Selection (Greedy)-এ activity কোন ক্রমে বাছাই করা হয়?

ক) শুরুর সময় বড়টি আগে খ) সময়কাল দীর্ঘটি আগে গ) Random ঘ) শেষ হওয়ার সময় ছোটটি আগে

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** দ্রুত শেষ হওয়া activity বাকিদের জন্য সর্বোচ্চ সময় রাখে। অন্য ক্রমগুলো optimal নয়।

---

### Q15. 🟡 Cook–Levin Theorem প্রথম কোন সমস্যাকে NP-Complete প্রমাণ করে?

ক) SAT খ) TSP গ) Clique ঘ) Vertex Cover

**✅ উত্তর: ক) SAT**
**ব্যাখ্যা:** SAT প্রথম NPC; বাকিগুলো পরে Karp-এর reduction-এ প্রমাণিত।

---

### Q16. 🟡 Max-Heap array `[50, 30, 40, 10, 20, 35]` (0-based)-এ index 2-এর Left child কোনটি?

ক) 10 খ) 20 গ) 50 ঘ) 35

**✅ উত্তর: ঘ) 35**
**ব্যাখ্যা:** Left child = 2×2 + 1 = index 5 ⟹ 35। 10 ও 20 হলো index 1-এর সন্তান।

---

### Q17. 🟡 Binary Heap ও Adjacency List দিয়ে Dijkstra-র time complexity?

ক) O((V + E) log V) খ) O(V²) গ) O(V·E) ঘ) O(V³)

**✅ উত্তর: ক)**
**ব্যাখ্যা:** খ হলো Array-ভিত্তিক সংস্করণ; গ Bellman-Ford; ঘ Floyd-Warshall।

---

### Q18. 🟡 Floyd-Warshall algorithm কোন paradigm-এর?

ক) Greedy খ) Backtracking গ) Divide and Conquer ঘ) Dynamic Programming

**✅ উত্তর: ঘ) Dynamic Programming**
**ব্যাখ্যা:** মধ্যবর্তী vertex ধরে উপ-সমস্যার ফল সংরক্ষণ করে; Time O(V³)।

---

### Q19. 🔴 BST-তে ক্রমান্বয়ে 15, 10, 20, 8, 12 insert করার পর Root (15) delete করা হলো (Inorder Successor ব্যবহার করে)। নতুন Root কত?

ক) 10 খ) 12 গ) 20 ঘ) 8

**✅ উত্তর: গ) 20**
**ব্যাখ্যা:** Right subtree-র সর্বনিম্ন মান = 20 (right subtree-তে শুধু 20)। 12 হতো Inorder **Predecessor** (left subtree-র সর্বোচ্চ) নিলে।

---

### Q20. 🔴 কোন Complete Graph-এ Euler Circuit আছে?

ক) K₄ খ) K₅ গ) K₆ ঘ) K₂

**✅ উত্তর: খ) K₅**
**ব্যাখ্যা:** Euler Circuit-এর জন্য সব vertex-এর degree জোড় হতে হবে। K₅-এ প্রতি degree = 4 (জোড়); K₄ ও K₆-এ 3, 5 (বিজোড়); K₂-এ 1।

---

### Q21. 🔴 নিচের কোনটি প্রমাণিত সত্য?

ক) P ⊆ NP খ) P = NP গ) P ≠ NP ঘ) NP ⊆ P

**✅ উত্তর: ক) P ⊆ NP**
**ব্যাখ্যা:** P = NP বা P ≠ NP কোনোটিই এখনো প্রমাণিত নয়। ঘ সত্য হলে P = NP হতো, যা অজানা।

---

### Q22. 🔴 Table size 7, `h(k) = k mod 7`, Linear Probing। 10, 17, 24 ক্রমে insert করলে 24 কোন index-এ বসবে?

ক) 3 খ) 4 গ) 5 ঘ) 6

**✅ উত্তর: গ) 5**
**ব্যাখ্যা:** 10→3; 17→3 দখলকৃত, তাই 4; 24→3, 4 দখলকৃত, তাই 5।

---

### Q23. 🔴 AVL tree-এর height 3 (edge গণনায়) হলে সর্বনিম্ন node সংখ্যা কত?

ক) 6 খ) 7 গ) 8 ঘ) 12

**✅ উত্তর: খ) 7**
**ব্যাখ্যা:** `N(h) = N(h−1) + N(h−2) + 1`: N(0)=1, N(1)=2, N(2)=4, N(3)=7। 12 হলো h = 4-এর।

---

### Q24. 🔴 `T(n) = 3T(n/2) + n`-এর সমাধান (Master Theorem)?

ক) Θ(n log n) খ) Θ(n²) গ) Θ(n^(log₂3)) ঘ) Θ(n)

**✅ উত্তর: গ) Θ(n^(log₂3)) ≈ Θ(n^1.58)**
**ব্যাখ্যা:** n^(log₂3) ≈ n^1.58 > f(n) = n ⟹ Case 1। (Karatsuba-র recurrence।)

---

### Q25. 🔴 1, 2, 3, 4 ক্রমে push করে (মাঝে pop সহ) মোট কয়টি ভিন্ন pop sequence সম্ভব?

ক) 24 খ) 14 গ) 16 ঘ) 12

**✅ উত্তর: খ) 14**
**ব্যাখ্যা:** Catalan(4) = C(8,4)/5 = 70/5 = 14। 24 = 4! সব ক্রম সম্ভব নয়।

---

# 21. Chapter Master Cheat Sheet

## 21.1 Data Structure Operation Complexity

| Data Structure         | Access            | Search                       | Insert   | Delete   | মন্তব্য                    |
| ---------------------- | ----------------- | ---------------------------- | -------- | -------- | -------------------------- |
| **Array**              | O(1)              | O(n)                         | O(n)     | O(n)     | Sorted হলে Search O(log n) |
| **Singly Linked List** | O(n)              | O(n)                         | O(1)\*   | O(1)\*   | \*Position জানা থাকলে      |
| **Stack / Queue**      | —                 | O(n)                         | O(1)     | O(1)     | Push/Pop, Enqueue/Dequeue  |
| **BST**                | —                 | O(log n) avg, **O(n)** worst | same     | same     | Skewed হলে O(n)            |
| **AVL / Red-Black**    | —                 | **O(log n)**                 | O(log n) | O(log n) | Worst-ও O(log n)           |
| **Heap**               | Find-max/min O(1) | O(n)                         | O(log n) | O(log n) | Build = O(n)               |
| **Hash Table**         | —                 | **O(1) avg**, O(n) worst     | O(1) avg | O(1) avg | α = n/m                    |

## 21.2 Sorting Master Table (সংক্ষেপে)

| Sort      | Best    | Avg     | Worst   | Space | Stable |
| --------- | ------- | ------- | ------- | ----- | ------ |
| Bubble    | O(n)\*  | n²      | n²      | 1     | ✅     |
| Selection | n²      | n²      | n²      | 1     | ❌     |
| Insertion | n       | n²      | n²      | 1     | ✅     |
| Merge     | n log n | n log n | n log n | n     | ✅     |
| Quick     | n log n | n log n | **n²**  | log n | ❌     |
| Heap      | n log n | n log n | n log n | 1     | ❌     |
| Counting  | n+k     | n+k     | n+k     | n+k   | ✅     |
| Radix     | d(n+b)  | d(n+b)  | d(n+b)  | n+b   | ✅     |

## 21.3 Graph Algorithm সারাংশ

| Algorithm        | Time           | Paradigm                  |
| ---------------- | -------------- | ------------------------- |
| BFS / DFS        | O(V + E)       | Traversal (Queue / Stack) |
| Prim             | O(E log V)     | Greedy                    |
| Kruskal          | O(E log V)     | Greedy                    |
| Dijkstra         | O((V+E) log V) | Greedy                    |
| Bellman-Ford     | O(VE)          | DP                        |
| Floyd-Warshall   | O(V³)          | DP                        |
| Topological Sort | O(V + E)       | DFS / Kahn (DAG)          |

## 21.4 শীর্ষ ২০টি Exam Trap (এক নজরে)

1. **Linked List = Linear** (যদিও memory-তে পাশাপাশি নয়)
2. **Stack/Queue = ADT**; Array বা Linked List-এ implement
3. **Column-major = Fortran/MATLAB**; **C = Row-major**
4. **Postfix evaluation-এ প্রথম pop = ডান operand**
5. **Pre + Post দিয়ে Tree Unique নয়**
6. **BST inorder = Sorted**; **Skewed BST = O(n)**
7. **Build-heap = O(n)**, n বার insert = O(n log n)
8. **B+ tree-তে data শুধু leaf-এ, leaf linked**
9. **BFS = Queue, DFS = Stack**
10. **Dijkstra negative edge-এ ব্যর্থ**
11. **Spanning tree edge = V − 1**
12. **Hash average O(1), worst O(n)**
13. **Quick sort worst O(n²)**; **Heap = in-place + n log n**
14. **Stable: Bubble, Insertion, Merge, Counting, Radix**
15. **Binary search-এ Sorted + Random access আবশ্যক**
16. **O = Upper, Ω = Lower, Θ = Tight**
17. **Hanoi = 2ⁿ − 1**; **Naive Fibonacci = Exponential**
18. **0/1 Knapsack = DP; Fractional = Greedy**
19. **Backtracking = DFS+Pruning; Branch & Bound = Optimization + Bound**
20. **NP ≠ "Not Polynomial"**; **NP-Hard ≠ NP-Complete**; **P ⊆ NP**

## 21.5 💡 Mnemonics

- **"Hanoi তে বিশাল: 2ⁿ − 1"**: ৩ disk → ৭, ৪ disk → ১৫।
- **"Prim-Kruskal-Dijkstra = Greedy তিন বন্ধু"**; **"Floyd-Bellman = DP জুটি"**।
- **"NPC = NP + Hard"**: দুটোই লাগবে।
- **"SAT প্রথম"**: Cook-Levin।
- **"N-Queens ৪→২, ৮→৯২"**।

---

## ✅ Chapter সম্পন্ন

**মোট:** ৪টি Part • ৩০+ Topic • **৮০+ MCQ** (Part 1: ২০, Part 2: ২০, Part 3: ২০, Part 4: ১৬ + Final Bank ২৫)

**পরামর্শ:** পরীক্ষার আগে প্রতিটি Part-এর **🔴 Exam Trap** ও **Quick Revision** আবার পড়ো এবং **Final MCQ Bank** সময় ধরে সমাধান করো (প্রতি ভুলে ০.২৫ কাটা যায়, তাই ভুল অপশন বাদ দিয়ে তবেই উত্তর দাও)।
