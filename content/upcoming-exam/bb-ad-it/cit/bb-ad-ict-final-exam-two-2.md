# Final Exam Two

### 01. What is the output of the following C code? `int i; if (printf("ab") > 1) i = 7; else i = 2; printf("%d", i);`

- A. 2
- B. ab2
- **C. ab7** ✅
- D. 7

**ব্যাখ্যা:** `printf("ab")` `ab` print করে এবং `2` return করে। `2 > 1` true, তাই `i = 7`।

**ঘটনাক্রম:**

1. `ab` print হয়।
2. `2 > 1` true, তাই `i = 7`।
3. `7` print হয়, মোট output `ab7`।

---

### 02. The statement `printf("%d", 0 ? 5 : 3 ? 9 : 1);` prints

- A. 1
- B. 3
- **C. 9** ✅
- D. 5

**ব্যাখ্যা:** Ternary operator right-to-left associative।

**সমাধান:**

```text
0 ? 5 : (3 ? 9 : 1)
0 false, তাই ডান পাশের অংশ
3 ? 9 : 1
3 true, তাই result = 9
```

---

### 03. `#define MUL(a,b) a*b` `int x = 4; printf("%d", MUL(x+2, x+3));` What is printed?

- A. 42
- B. 35
- C. 30
- **D. 15** ✅

**ব্যাখ্যা:** Macro bracket ছাড়া text replacement করে, তাই operator precedence বদলে যায়।

**সমাধান:**

```text
MUL(x+2, x+3)
= x+2*x+3
= 4 + 2*4 + 3
= 4 + 8 + 3
= 15
```

---

### 04. `int a[] = {3, 6, 9, 12, 15}; int *p = a + 1; printf("%d", *(p+2) - p[-1]);` prints

- A. 3
- B. 6
- **C. 9** ✅
- D. 12

**ব্যাখ্যা:** `p` array-র index 1-কে point করে। `p[-1]` মানে তার আগের element।

**সমাধান:**

```text
p = &a[1]
*(p+2) = a[3] = 12
p[-1] = a[0] = 3
12 − 3 = 9
```

---

### 05. On a typical 64-bit platform (char=1, int=4, double=8, natural alignment), the size of `struct S { int a; char b; double c; char d; }` is

- A. 16 bytes
- B. 14 bytes
- C. 20 bytes
- **D. 24 bytes** ✅

**ব্যাখ্যা:** Alignment-এর জন্য padding যোগ হয় এবং মোট size সবচেয়ে বড় member-এর (8) গুণিতক হয়।

**সমাধান:**

```text
int a     = 4 byte (offset 0–3)
char b    = 1 byte (offset 4)
padding   = 3 byte (offset 5–7)
double c  = 8 byte (offset 8–15)
char d    = 1 byte (offset 16)
padding   = 7 byte (offset 17–23)
মোট = 24 byte
```

---

### 06. How many times does the following loop execute? `for (i = 1; i <= 100; i *= 3) printf("%d", i);`

- **A. 5** ✅
- B. 33
- C. 100
- D. 4

**ব্যাখ্যা:** `i` প্রতিবার 3 গুণ হয়।

**সমাধান:**

```text
i = 1   iteration 1
i = 3   iteration 2
i = 9   iteration 3
i = 27  iteration 4
i = 81  iteration 5
i = 243 > 100, loop শেষ
```

---

### 07. What does `printf("%d", x > y > z);` print for x = 5, y = 3, z = 1?

- **A. 0** ✅
- B. 5
- C. 3
- D. 1

**ব্যাখ্যা:** Relational operator left-to-right কাজ করে এবং result `0` বা `1` হয়।

**সমাধান:**

```text
(x > y) > z
= (5 > 3) > 1
= 1 > 1
= 0
```

---

### 08. What is the output of `printf("%d", 12 & 10 | 3);`

- **A. 11** ✅
- B. 15
- C. 8
- D. 3

**ব্যাখ্যা:** Bitwise AND `&`-এর precedence OR `|`-এর চেয়ে বেশি।

**সমাধান:**

```text
12 = 1100
10 = 1010
12 & 10 = 1000 = 8
 3 = 0011
8 | 3 = 1011 = 11
```

---

### 09. The value of the postfix expression `9 3 / 4 2 * + 6 -` is

- A. 11
- B. 14
- C. 8
- **D. 5** ✅

**ব্যাখ্যা:** Operator পেলে stack-এর উপরের দুটি operand দিয়ে হিসাব হয়।

**সমাধান:**

```text
9 3 /   → 3
4 2 *   → 8
3 8 +   → 11
11 6 -  → 5
```

---

### 10. The operations PUSH(4), PUSH(7), POP, PUSH(2), POP, PUSH(9), POP, POP are performed on an empty stack. The values popped, in order, are

- A. 4, 7, 2, 9
- B. 7, 9, 2, 4
- **C. 7, 2, 9, 4** ✅
- D. 7, 2, 4, 9

**ব্যাখ্যা:** Stack LIFO নিয়মে চলে।

**ঘটনাক্রম:**

1. PUSH 4, PUSH 7 → POP = `7`
2. PUSH 2 → POP = `2`
3. PUSH 9 → POP = `9`
4. POP = `4`

---

### 11. Keys 50, 30, 70, 20, 40, 60, 80, 35 are inserted into an empty BST. Its preorder traversal is

- A. 50, 30, 20, 35, 40, 70, 60, 80
- B. 20, 35, 40, 30, 60, 80, 70, 50
- **C. 50, 30, 20, 40, 35, 70, 60, 80** ✅
- D. 50, 30, 70, 20, 40, 60, 80, 35

**ব্যাখ্যা:** Preorder হলো Root → Left → Right। `35` বসে `40`-এর left child হিসেবে।

**ভুল অপশন:** B হলো postorder। D হলো insertion order (level order-এর মতো)।

---

### 12. The minimum number of nodes in an AVL tree of height 4 (a single node has height 0) is

- A. 7
- B. 20
- **C. 12** ✅
- D. 16

**ব্যাখ্যা:** Minimum node-এর recurrence: `N(h) = N(h−1) + N(h−2) + 1`।

**সমাধান:**

```text
N(0) = 1
N(1) = 2
N(2) = 2 + 1 + 1 = 4
N(3) = 4 + 2 + 1 = 7
N(4) = 7 + 4 + 1 = 12
```

---

### 13. A strictly binary tree (every node has 0 or 2 children) has 13 leaves. The total number of nodes is

- A. 13
- **B. 25** ✅
- C. 26
- D. 24

**ব্যাখ্যা:** Strictly binary tree-তে internal node সংখ্যা leaf-এর চেয়ে ১টি কম।

**সমাধান:**

```text
Total = 2L − 1
= 2 × 13 − 1
= 25
```

---

### 14. Insert 1 into the min-heap array [2, 5, 8, 9, 6, 10]. The resulting array is

- **A. [1, 5, 2, 9, 6, 10, 8]** ✅
- B. [1, 2, 8, 9, 6, 10, 5]
- C. [1, 5, 8, 9, 6, 10, 2]
- D. [2, 5, 8, 9, 6, 10, 1]

**ব্যাখ্যা:** নতুন element শেষে বসে, তারপর parent ছোট না হওয়া পর্যন্ত উপরে ওঠে (heapify-up)।

**সমাধান:**

```text
শেষে বসাও:        [2, 5, 8, 9, 6, 10, 1]
1 < 8, swap:      [2, 5, 1, 9, 6, 10, 8]
1 < 2, swap:      [1, 5, 2, 9, 6, 10, 8]
```

---

### 15. A hash table of size 7 uses `h(k) = k mod 7` with linear probing. After inserting 15, 22, 8, 29, 1 in this order, at which index is key 1 stored?

- A. 1
- B. 6
- **C. 5** ✅
- D. 4

**ব্যাখ্যা:** Collision হলে linear probing পরের খালি index-এ রাখে।

**সমাধান:**

```text
15 mod 7 = 1 → index 1
22 mod 7 = 1 → index 2
 8 mod 7 = 1 → index 3
29 mod 7 = 1 → index 4
 1 mod 7 = 1 → index 5
```

---

### 16. A circular queue uses an array of size 6. The front is at index 4 and the rear (last element) is at index 1. How many elements does it hold?

- A. 3
- B. 2
- **C. 4** ✅
- D. 5

**ব্যাখ্যা:** Rear ঘুরে শুরুতে চলে এসেছে।

**সমাধান:**

```text
Count = (rear − front + size) mod size + 1
= (1 − 4 + 6) mod 6 + 1
= 3 + 1
= 4
Index: 4, 5, 0, 1
```

---

### 17. The preorder traversal of a BST is 7, 3, 1, 5, 9, 8. Its postorder traversal is

- A. 1, 5, 3, 9, 8, 7
- **B. 1, 5, 3, 8, 9, 7** ✅
- C. 1, 3, 5, 7, 8, 9
- D. 5, 1, 3, 8, 9, 7

**ব্যাখ্যা:** Preorder-এর প্রথমটি root। BST property দিয়ে tree বানানো যায়।

**সমাধান:**

```text
Root = 7
Left subtree: 3 (left 1, right 5)
Right subtree: 9 (left 8)
Postorder = 1, 5, 3, 8, 9, 7
```

---

### 18. The number of spanning trees of the complete graph with 5 vertices is

- **A. 125** ✅
- B. 25
- C. 60
- D. 120

**ব্যাখ্যা:** Cayley's formula অনুযায়ী complete graph `Kn`-এ spanning tree `n^(n−2)`টি।

**সমাধান:**

```text
= 5^(5−2)
= 5^3
= 125
```

---

### 19. Solve `T(n) = 4T(n/2) + n²`.

- A. Θ(n²)
- B. Θ(n³)
- C. Θ(n log n)
- **D. Θ(n² log n)** ✅

**ব্যাখ্যা:** Master Theorem Case 2।

**সমাধান:**

```text
a = 4, b = 2
n^(log₂ 4) = n²
f(n) = n², দুটো সমান
T(n) = Θ(n² log n)
```

---

### 20. A machine needs 150 sec to sort 3000 names by quick sort. The time needed to sort 300 names is approximately

- A. 5 sec
- **B. 10.7 sec** ✅
- C. 30 sec
- D. 15 sec

**ব্যাখ্যা:** Average case-এ Quick sort-এর সময় `n log n`-এর সমানুপাতিক।

**সমাধান:**

```text
T₂ / T₁ = (300 × log 300) / (3000 × log 3000)
log 300 = 2.477
log 3000 = 3.477
T₂ = 150 × 0.1 × (2.477 / 3.477)
= 15 × 0.712
≈ 10.7 sec
```

---

### 21. A machine took 100 sec to sort 100 names using bubble sort. In 900 sec, it can sort approximately

- **A. 300 names** ✅
- B. 900 names
- C. 200 names
- D. 600 names

**ব্যাখ্যা:** Bubble sort-এর সময় `n²`-এর সমানুপাতিক।

**সমাধান:**

```text
900 / 100 = (n / 100)²
9 = (n / 100)²
3 = n / 100
n = 300
```

---

### 22. The number of swaps bubble sort needs to sort 7, 3, 9, 2, 8, 1 in ascending order is

- A. 9
- B. 11
- **C. 10** ✅
- D. 15

**ব্যাখ্যা:** Bubble sort-এর swap সংখ্যা = inversion সংখ্যা।

**সমাধান:**

```text
7 → (3, 2, 1) = 3
3 → (2, 1)    = 2
9 → (2, 8, 1) = 3
2 → (1)       = 1
8 → (1)       = 1
মোট = 10
```

---

### 23. The maximum number of comparisons needed to merge two sorted lists of sizes 14 and 11 is

- **A. 24** ✅
- B. 154
- C. 11
- D. 25

**ব্যাখ্যা:** Worst case-এ শেষ element ছাড়া প্রতিটির জন্য একটি comparison লাগে।

**সমাধান:**

```text
Max = m + n − 1
= 14 + 11 − 1
= 24
```

---

### 24. Undirected weighted graph: AB=7, AC=9, AF=14, BC=10, BD=15, CD=11, CF=2, DE=6, EF=9. The shortest distance from A to E is

- A. 21
- B. 24
- **C. 20** ✅
- D. 22

**ব্যাখ্যা:** Dijkstra's algorithm প্রয়োগ করা হয়েছে।

**সমাধান:**

```text
A = 0
B = 7
C = 9
F = min(14, 9 + 2) = 11
D = min(7 + 15, 9 + 11) = 20
E = min(11 + 9, 20 + 6) = 20
Path: A → C → F → E
```

---

### 25. For the same graph (AB=7, AC=9, AF=14, BC=10, BD=15, CD=11, CF=2, DE=6, EF=9), the weight of the minimum spanning tree is

- A. 38
- B. 31
- C. 35
- **D. 33** ✅

**ব্যাখ্যা:** Kruskal's algorithm: ছোট edge আগে, cycle হলে বাদ।

**সমাধান:**

```text
CF = 2  নাও
DE = 6  নাও
AB = 7  নাও
AC = 9  নাও
EF = 9  নাও
6টি vertex-এর 5টি edge পূর্ণ
Weight = 2 + 6 + 7 + 9 + 9 = 33
```

---

### 26. The length of the longest common subsequence of ABCDGH and AEDFHR is

- A. 4
- B. 5
- C. 2
- **D. 3** ✅

**ব্যাখ্যা:** দুই string-এ একই ক্রমে থাকা দীর্ঘতম subsequence হলো `ADH`।

**সমাধান:**

```text
ABCDGH → A, D, H
AEDFHR → A, D, H
LCS length = 3
```

---

### 27. 0/1 knapsack: weights {2,3,4,5}, values {3,4,5,6} and capacity 5. The maximum value is

- A. 8
- B. 6
- C. 9
- **D. 7** ✅

**ব্যাখ্যা:** Capacity-র মধ্যে সব combination তুলনা করতে হবে।

**সমাধান:**

```text
{2}    → value 3
{3}    → value 4
{4}    → value 5
{5}    → value 6
{2, 3} → weight 5, value 7
Maximum = 7
```

---

### 28. Huffman coding is applied to frequencies 3, 5, 7, 9, 12. The total weighted code length (sum of frequency × code length) is

- A. 76
- **B. 80** ✅
- C. 72
- D. 84

**ব্যাখ্যা:** প্রতিবার সবচেয়ে ছোট দুটি frequency merge হয়। সব merge-এর যোগফলই উত্তর।

**সমাধান:**

```text
3 + 5   = 8
7 + 8   = 15
9 + 12  = 21
15 + 21 = 36
Total = 8 + 15 + 21 + 36 = 80
```

---

### 29. R(A,B,C,D) has the FDs AB→C, C→D and D→A. How many candidate keys does R have?

- **A. 3** ✅
- B. 4
- C. 2
- D. 1

**ব্যাখ্যা:** `B` কোনো FD-র ডান পাশে নেই, তাই প্রতিটি key-তে `B` থাকবে।

**সমাধান:**

```text
B+  = {B}
AB+ = {A,B,C,D}  key
BC+ = {A,B,C,D}  key
BD+ = {A,B,C,D}  key
মোট candidate key = 3
```

---

### 30. R(A,B,C) has the FDs AB→C and C→B. The highest normal form of R is

- **A. 3NF** ✅
- B. 1NF
- C. BCNF
- D. 2NF

**ব্যাখ্যা:** Candidate key `AB` ও `AC`, তাই সব attribute prime। `C→B`-তে `C` superkey নয়, তাই BCNF হয় না, কিন্তু `B` prime বলে 3NF হয়।

---

### 31. Schedule: r1(x) r2(x) w1(x) w2(x). Is it conflict serializable?

- **A. No, the precedence graph has a cycle** ✅
- B. Yes, equivalent to T2 then T1
- C. Only if x is not shared
- D. Yes, equivalent to T1 then T2

**ব্যাখ্যা:** Conflicting operation থেকে দুই দিকেই edge তৈরি হয়।

**সমাধান:**

```text
r1(x) আগে w2(x) → T1 → T2
r2(x) আগে w1(x) → T2 → T1
Cycle আছে, তাই serializable নয়
```

---

### 32. R(A,B,C) has candidate keys A and BC. How many superkeys does R have?

- A. 6
- B. 7
- **C. 5** ✅
- D. 4

**ব্যাখ্যা:** যে attribute set-এ কোনো candidate key আছে সেটিই superkey।

**সমাধান:**

```text
A থাকা set: A, AB, AC, ABC = 4
BC থাকা set: BC, ABC = 2
Common: ABC = 1
মোট = 4 + 2 − 1 = 5
```

---

### 33. Block size 2048 B, key 12 B, block pointer 8 B. The maximum order p of a B+ tree internal node is

- A. 204
- **B. 103** ✅
- C. 102
- D. 170

**ব্যাখ্যা:** Order `p` মানে `p`টি pointer ও `p−1`টি key।

**সমাধান:**

```text
p × 8 + (p − 1) × 12 ≤ 2048
20p − 12 ≤ 2048
20p ≤ 2060
p = 103
```

---

### 34. Table emp has rows (A,CSE), (B,CSE), (C,EEE), (D,ICT), (E,ICT), (F,ICT). How many rows does `SELECT dept, COUNT(*) FROM emp GROUP BY dept HAVING COUNT(*) > 1;` return?

- A. 6
- B. 1
- **C. 2** ✅
- D. 3

**ব্যাখ্যা:** `HAVING` group-এর উপর filter করে।

**সমাধান:**

```text
CSE = 2  (থাকবে)
EEE = 1  (বাদ)
ICT = 3  (থাকবে)
Result = 2 row
```

---

### 35. R has 12 tuples and 3 attributes; S has 5 tuples and 4 attributes. R × S (Cartesian product) has

- **A. 60 tuples and 7 attributes** ✅
- B. 17 tuples and 7 attributes
- C. 60 tuples and 12 attributes
- D. 17 tuples and 12 attributes

**ব্যাখ্যা:** Cartesian product-এ tuple গুণ হয়, attribute যোগ হয়।

**সমাধান:**

```text
Tuples = 12 × 5 = 60
Attributes = 3 + 4 = 7
```

---

### 36. Which SQL clause is evaluated first when a query is executed?

- A. ORDER BY
- **B. FROM** ✅
- C. SELECT
- D. WHERE

**ব্যাখ্যা:** Query প্রথমে ঠিক করে কোন table থেকে data আসবে।

**ঘটনাক্রম:**

FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

---

### 37. What is the broadcast address of `172.20.130.45/21`?

- A. 172.20.131.255
- B. 172.20.130.255
- C. 172.20.143.255
- **D. 172.20.135.255** ✅

**ব্যাখ্যা:** `/21`-এ তৃতীয় octet-এর block size 8।

**সমাধান:**

```text
Mask = 255.255.248.0
Block size = 256 − 248 = 8
130 পড়ে 128–135 range-এ
Network = 172.20.128.0
Broadcast = 172.20.135.255
```

---

### 38. The number of usable host addresses in a `/22` network is

- A. 1024
- **B. 1022** ✅
- C. 2046
- D. 510

**ব্যাখ্যা:** Network ও broadcast address বাদ যায়।

**সমাধান:**

```text
Host bit = 32 − 22 = 10
2^10 − 2
= 1022
```

---

### 39. What is the network address of `10.5.77.200/18`?

- A. 10.5.0.0
- **B. 10.5.64.0** ✅
- C. 10.5.77.0
- D. 10.5.128.0

**ব্যাখ্যা:** `/18`-এ তৃতীয় octet-এর block size 64।

**সমাধান:**

```text
Mask = 255.255.192.0
Block size = 64
77 পড়ে 64–127 range-এ
Network = 10.5.64.0
```

---

### 40. Stop-and-wait: transmission time 2 ms, one-way propagation delay 10 ms. The link utilisation is approximately

- A. 8.3%
- B. 20%
- C. 16.7%
- **D. 9.09%** ✅

**ব্যাখ্যা:** Utilisation = `Tt / (Tt + 2Tp)`।

**সমাধান:**

```text
U = 2 / (2 + 2 × 10)
= 2 / 22
= 0.0909
≈ 9.09%
```

---

### 41. The maximum sender window size in Go-Back-N with 5-bit sequence numbers is

- A. 32
- B. 16
- C. 15
- **D. 31** ✅

**ব্যাখ্যা:** Go-Back-N-এ sender window সর্বোচ্চ `2^m − 1`।

**সমাধান:**

```text
2^5 − 1
= 31
```

⚠️ **নোট:** Selective Repeat হলে `2^(m−1) = 16`।

---

### 42. A router transmits at 1 Gbps. Eight 1500-byte packets arrive at once. The queuing delay of the 8th packet is

- A. 72 µs
- B. 96 µs
- **C. 84 µs** ✅
- D. 12 µs

**ব্যাখ্যা:** 8ম packet-কে আগের 7টি packet পাঠানো পর্যন্ত অপেক্ষা করতে হয়।

**সমাধান:**

```text
1 packet = 1500 × 8 = 12000 bit
Transmission time = 12000 / 10^9 = 12 µs
Queuing delay = 7 × 12 µs
= 84 µs
```

---

### 43. Minimum number of parity bits needed in a Hamming code for 7 data bits is

- A. 5
- B. 3
- **C. 4** ✅
- D. 7

**ব্যাখ্যা:** শর্ত: `2^r ≥ m + r + 1`।

**সমাধান:**

```text
r = 3: 8 ≥ 11   (হয় না)
r = 4: 16 ≥ 12  (হয়)
r = 4
```

---

### 44. The maximum number of usable hosts in a Class B network (no subnetting) is

- **A. 65534** ✅
- B. 16382
- C. 254
- D. 65536

**ব্যাখ্যা:** Class B-তে host bit 16টি।

**সমাধান:**

```text
2^16 − 2
= 65536 − 2
= 65534
```

---

### 45. Propagation delay of a 2000 km link with signal speed 2 × 10⁸ m/s is

- A. 20 ms
- B. 1 ms
- C. 100 ms
- **D. 10 ms** ✅

**ব্যাখ্যা:** Propagation delay = distance / speed।

**সমাধান:**

```text
Distance = 2000 km = 2 × 10^6 m
Delay = (2 × 10^6) / (2 × 10^8)
= 0.01 s
= 10 ms
```

---

### 46. A DHCP server listens for client messages on UDP port

- A. 80
- B. 53
- **C. 67** ✅
- D. 68

**ব্যাখ্যা:** DHCP server UDP `67` port ব্যবহার করে।

**ভুল অপশন:** `68` = DHCP client, `53` = DNS, `80` = HTTP।

---

### 47. Which pair consists of two active attacks?

- A. Eavesdropping and replay
- **B. Man-in-the-middle and replay** ✅
- C. Packet sniffing and MITM
- D. Sniffing and eavesdropping

**ব্যাখ্যা:** Active attack communication-এ হস্তক্ষেপ করে বা data পাঠায়/বদলায়।

**ভুল অপশন:** Eavesdropping ও sniffing হলো passive attack।

---

### 48. Which control stops a replay attack even when the message is encrypted?

- **A. A nonce or timestamp** ✅
- B. A longer key
- C. A bigger firewall rule set
- D. A proxy cache

**ব্যাখ্যা:** Nonce বা timestamp দিয়ে পুরনো message পুনরায় পাঠানো ধরা যায়।

---

### 49. A digital signature is created with the ____ and verified with the ____.

- A. shared key, shared key
- **B. sender's private key, sender's public key** ✅
- C. receiver's public key, receiver's private key
- D. sender's public key, sender's private key

**ব্যাখ্যা:** শুধু sender-এর কাছে private key থাকে, তাই signature তার পরিচয় প্রমাণ করে। Public key দিয়ে যে কেউ verify করতে পারে।

---

### 50. RSA with p = 5, q = 11, e = 3 (so d = 27). Encrypting m = 4 gives the ciphertext

- A. 64
- **B. 9** ✅
- C. 12
- D. 27

**ব্যাখ্যা:** Encryption: `c = m^e mod n`।

**সমাধান:**

```text
n = p × q = 55
c = 4^3 mod 55
= 64 mod 55
= 9
```

---

### 51. Diffie-Hellman with p = 23, g = 5, Alice's secret a = 4 and Bob's secret b = 3. The shared secret key is

- A. 10
- **B. 18** ✅
- C. 4
- D. 5

**ব্যাখ্যা:** দুই পক্ষ অন্যের public value-তে নিজের secret power দেয়।

**সমাধান:**

```text
A = 5^4 mod 23 = 625 mod 23 = 4
B = 5^3 mod 23 = 125 mod 23 = 10
Key = B^a mod p
= 10^4 mod 23
= 18
যাচাই: A^b = 4^3 mod 23 = 64 mod 23 = 18
```

---

### 52. An attacker secretly changes the transaction amount while a message is in transit. This is an active attack that violates

- A. Non-repudiation only
- B. Confidentiality
- C. Availability
- **D. Integrity** ✅

**ব্যাখ্যা:** Data অননুমোদিতভাবে পরিবর্তন করলে Integrity নষ্ট হয়।

---

### 53. The reference string 7,0,1,2,0,3,0,4,2,3,0,3,2 is processed with 3 frames using LRU. The number of page faults is

- **A. 9** ✅
- B. 12
- C. 8
- D. 10

**ব্যাখ্যা:** LRU সবচেয়ে বেশি সময় আগে ব্যবহৃত page সরায়।

**সমাধান:**

```text
7 → F1  {7}
0 → F2  {7,0}
1 → F3  {7,0,1}
2 → F4  {2,0,1}
0 → hit
3 → F5  {2,0,3}
0 → hit
4 → F6  {4,0,3}
2 → F7  {4,0,2}
3 → F8  {4,3,2}
0 → F9  {0,3,2}
3 → hit
2 → hit
মোট page fault = 9
```

---

### 54. TLB access 10 ns, memory access 80 ns, TLB hit ratio 90%. The effective memory access time is

- **A. 98 ns** ✅
- B. 81 ns
- C. 170 ns
- D. 90 ns

**ব্যাখ্যা:** TLB miss হলে page table ও data মিলিয়ে দুইবার memory access লাগে।

**সমাধান:**

```text
Hit time = 10 + 80 = 90 ns
Miss time = 10 + 80 + 80 = 170 ns
EMAT = 0.9 × 90 + 0.1 × 170
= 81 + 17
= 98 ns
```

---

### 55. Four processes arrive at time 0 with CPU bursts 6, 8, 7 and 3. The average waiting time under SJF is

- **A. 7** ✅
- B. 6
- C. 9
- D. 8

**ব্যাখ্যা:** SJF সবচেয়ে ছোট burst আগে চালায়।

**সমাধান:**

```text
Order: 3, 6, 7, 8
Waiting time: 0, 3, 9, 16
Total = 28
Average = 28 / 4 = 7
```

---

### 56. 32-bit virtual addresses, 8 KB pages, 4-byte page table entries, single-level page table. The page table size is

- A. 4 MB
- **B. 2 MB** ✅
- C. 512 KB
- D. 1 MB

**ব্যাখ্যা:** Page table size = entry সংখ্যা × entry size।

**সমাধান:**

```text
8 KB = 2^13
Entry সংখ্যা = 2^32 / 2^13 = 2^19
Size = 2^19 × 4 byte
= 2^21 byte
= 2 MB
```

---

### 57. The disk head is at 50. Requests: 82, 170, 43, 140, 24, 16, 190. The total head movement using SSTF is

- A. 310
- **B. 208** ✅
- C. 264
- D. 190

**ব্যাখ্যা:** SSTF বর্তমান head-এর সবচেয়ে কাছের request আগে নেয়।

**সমাধান:**

```text
50 → 43   = 7
43 → 24   = 19
24 → 16   = 8
16 → 82   = 66
82 → 140  = 58
140 → 170 = 30
170 → 190 = 20
Total = 208
```

---

### 58. The IEEE 754 single-precision hexadecimal representation of 10.25 is

- A. 41A40000
- **B. 41240000** ✅
- C. 40A40000
- D. 41200000

**ব্যাখ্যা:** Format: 1 sign bit, 8 exponent bit (bias 127), 23 mantissa bit।

**সমাধান:**

```text
10.25 = 1010.01₂
= 1.01001 × 2^3
Sign = 0
Exponent = 127 + 3 = 130 = 10000010
Mantissa = 01001000000000000000000
Hex = 41240000
```

---

### 59. A 64 KB direct-mapped cache with 32-byte blocks and 32-bit addresses has how many tag bits?

- A. 17
- **B. 16** ✅
- C. 11
- D. 15

**ব্যাখ্যা:** Address = Tag + Index + Offset।

**সমাধান:**

```text
Offset = log₂ 32 = 5
Line = 64 KB / 32 B = 2048
Index = log₂ 2048 = 11
Tag = 32 − 11 − 5 = 16
```

---

### 60. The 8-bit two's complement representation of −58 is

- A. 11000101
- **B. 11000110** ✅
- C. 00111010
- D. 10111010

**ব্যাখ্যা:** Positive মানের bit উল্টে `1` যোগ করতে হয়।

**সমাধান:**

```text
+58 = 00111010
1's complement = 11000101
+1
2's complement = 11000110
```

---

### 61. The simplified expression of `F(A,B,C) = Σm(1,3,5,7)` is

- A. A
- B. B
- **C. C** ✅
- D. A + B

**ব্যাখ্যা:** সব minterm-এ `C = 1`।

**সমাধান:**

```text
m1 = 001
m3 = 011
m5 = 101
m7 = 111
A ও B বদলায়, C সবসময় 1
F = C
```

---

### 62. A 4-stage pipeline executes 200 instructions with no stalls (non-pipelined: 4 cycles each). The speedup is approximately

- A. 2.0
- B. 4.00
- C. 3.5
- **D. 3.94** ✅

**ব্যাখ্যা:** Pipeline-এ মোট cycle = `k + n − 1`।

**সমাধান:**

```text
Non-pipelined = 200 × 4 = 800
Pipelined = 4 + 200 − 1 = 203
Speedup = 800 / 203
≈ 3.94
```

---

### 63. A control-flow graph has 14 edges and 11 nodes (one connected component). The cyclomatic complexity is

- A. 25
- **B. 5** ✅
- C. 4
- D. 3

**ব্যাখ্যা:** `V(G) = E − N + 2P`।

**সমাধান:**

```text
V(G) = 14 − 11 + 2 × 1
= 5
```

---

### 64. Which testing technique uses knowledge of the internal code structure?

- A. Black-box testing
- B. Acceptance testing
- C. Beta testing
- **D. White-box testing** ✅

**ব্যাখ্যা:** White-box testing code-এর ভেতরের logic ও path পরীক্ষা করে।

---

### 65. A good software design should have

- A. High cohesion and high coupling
- B. Low cohesion and high coupling
- C. Low cohesion and low coupling
- **D. High cohesion and low coupling** ✅

**ব্যাখ্যা:** Module-এর ভেতরের কাজ ঘনিষ্ঠ (cohesion) এবং module-গুলোর পারস্পরিক নির্ভরতা (coupling) কম হওয়া উচিত।

---

### 66. Minimax: a MAX root has three MIN children with leaf values [5,3], [6,9] and [1,2]. The value of the root is

- A. 3
- B. 5
- C. 9
- **D. 6** ✅

**ব্যাখ্যা:** MIN node ছোট মান এবং MAX node বড় মান নেয়।

**সমাধান:**

```text
MIN(5, 3) = 3
MIN(6, 9) = 6
MIN(1, 2) = 1
MAX(3, 6, 1) = 6
```

---

### 67. 2% of people have a disease. A test has 95% sensitivity and a 4% false-positive rate. P(disease | positive test) is approximately

- **A. 32.6%** ✅
- B. 50%
- C. 95%
- D. 2%

**ব্যাখ্যা:** Bayes' theorem প্রয়োগ করতে হবে।

**সমাধান:**

```text
P(D) = 0.02
True positive = 0.02 × 0.95 = 0.019
False positive = 0.98 × 0.04 = 0.0392
P(D | +) = 0.019 / (0.019 + 0.0392)
= 0.019 / 0.0582
≈ 32.6%
```

---

### 68. Pen : Write :: Knife : ?

- A. Sharp
- B. Steel
- **C. Cut** ✅
- D. Kitchen

**ব্যাখ্যা:** Pen-এর কাজ লেখা, Knife-এর কাজ কাটা।

---

### 69. What comes next in the series 3, 8, 15, 24, 35, ?

- A. 46
- B. 50
- C. 45
- **D. 48** ✅

**ব্যাখ্যা:** পার্থক্য প্রতিবার 2 করে বাড়ে।

**সমাধান:**

```text
8 − 3 = 5
15 − 8 = 7
24 − 15 = 9
35 − 24 = 11
পরের পার্থক্য = 13
35 + 13 = 48
```

---

### 70. What comes next in the series B, E, H, K, ?

- A. O
- B. L
- **C. N** ✅
- D. M

**ব্যাখ্যা:** প্রতিবার 3 ঘর করে এগোয়।

**সমাধান:**

```text
B = 2
E = 5
H = 8
K = 11
পরেরটি 14 = N
```
