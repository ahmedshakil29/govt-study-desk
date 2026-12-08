# ch03-DSA — Part 3

## 📘 Data Structure and Algorithms — Part 3

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Study Note**
**এই Part-এ আছে:** Sorting • Searching • Algorithm Analysis

> **চিহ্নের অর্থ:** 🔴 = Exam Trap | ⚠️ = বইভেদে মতভেদ | 💡 = Memory Trick | 🏦 = Banking প্রেক্ষাপট

## 📑 সূচিপত্র

11. [Sorting Algorithms](#11-sorting-algorithms)
12. [Searching](#12-searching)
13. [Algorithm Analysis](#13-algorithm-analysis)
14. [Important MCQs (20টি)](#14-important-mcqs)
15. [Quick Revision & Memory Tricks](#15-quick-revision--memory-tricks)

> **Section নম্বর:** Part 1-এ Section 1–5, Part 2-এ Section 6–10। তাই এই Part Section 11 থেকে শুরু।

---

# 11. Sorting Algorithms

## 11.1 Introduction ও মূল পরিভাষা

> **Sorting:** _Arranging elements of a list in a specific order (ascending or descending)._

| পরিভাষা                 | অর্থ                                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| **Stable**              | সমান মানের element-গুলোর **আপেক্ষিক ক্রম অপরিবর্তিত** থাকে                                |
| **In-place**            | অতিরিক্ত memory **O(1)** (বা খুব সামান্য, যেমন O(log n) stack) লাগে                       |
| **Adaptive**            | Input আংশিক sorted থাকলে দ্রুত চলে                                                        |
| **Comparison-based**    | Element তুলনা করে sort করে (Bubble, Merge, Quick…)                                        |
| **Non-comparison**      | তুলনা ছাড়াই (Counting, Radix, Bucket)                                                    |
| **Internal / External** | সব data RAM-এ আঁটলে Internal; না আঁটলে (disk ব্যবহার) External (যেমন External Merge Sort) |
| **Inversion**           | `i < j` কিন্তু `A[i] > A[j]` এমন জোড়া                                                    |

**Stable কেন গুরুত্বপূর্ণ?** 🏦 ধরো লেনদেনের তালিকা আগে **তারিখ** অনুযায়ী sorted, এখন **অ্যাকাউন্ট নম্বর** দিয়ে sort করলে **Stable sort** একই অ্যাকাউন্টের লেনদেন তারিখের ক্রমেই রাখবে।

> **Comparison-based sort-এর Lower Bound:** যেকোনো comparison-based sort-এর worst case **Ω(n log n)** (Decision tree: `log₂(n!) ≈ n log n`)। Counting/Radix এই সীমা ভাঙে কারণ তারা তুলনা করে না।

---

## 11.2 Bubble Sort

পাশাপাশি দুই element তুলনা করে বড়টি ডানে সরায়। প্রতি pass-এ **সবচেয়ে বড় element** শেষে চলে যায়।

**Example:** `[5, 1, 4, 2, 8]`

```
Pass 1: (5,1)→swap  [1,5,4,2,8]
        (5,4)→swap  [1,4,5,2,8]
        (5,2)→swap  [1,4,2,5,8]
        (5,8)→no    [1,4,2,5,8]
Pass 2: (4,2)→swap  [1,2,4,5,8]   (বাকি তুলনায় swap নেই)
Pass 3: কোনো swap নেই → থামো (optimized)
```

| Best               | Average | Worst | Space | Stable | In-place |
| ------------------ | ------- | ----- | ----- | ------ | -------- |
| **O(n)** (flag সহ) | O(n²)   | O(n²) | O(1)  | ✅     | ✅       |

- Flag ছাড়া সবসময় **n(n−1)/2** তুলনা; Pass = **n − 1**।
- মোট swap = **Inversion সংখ্যা** (সর্বোচ্চ n(n−1)/2)।
- 🔴 **Optimized (flag সহ) হলে Best = O(n)**; সাধারণ সংস্করণে Best-ও O(n²)।

## 11.3 Selection Sort

প্রতি pass-এ **অবশিষ্ট অংশের সর্বনিম্ন** element খুঁজে সামনে বসায়।

**Example:** `[64, 25, 12, 22, 11]`

```
Pass 1: min=11 ↔ 64   → [11, 25, 12, 22, 64]
Pass 2: min=12 ↔ 25   → [11, 12, 25, 22, 64]
Pass 3: min=22 ↔ 25   → [11, 12, 22, 25, 64]
Pass 4: 25 ঠিক জায়গায় → [11, 12, 22, 25, 64]
```

| Best  | Average | Worst | Space | Stable                    | In-place |
| ----- | ------- | ----- | ----- | ------------------------- | -------- |
| O(n²) | O(n²)   | O(n²) | O(1)  | ❌ (সাধারণ swap-সংস্করণে) | ✅       |

- তুলনা সবসময় **n(n−1)/2**; কিন্তু **swap সর্বোচ্চ n − 1**, তাই **Write কম** (Flash/EEPROM-এ উপযোগী)।
- **Unstable উদাহরণ:** `[4a, 4b, 2]` → প্রথম swap-এ `4a ↔ 2` → `[2, 4b, 4a]`, **4a ও 4b-এর ক্রম উল্টে গেল**।
- 🔴 Selection sort **Adaptive নয়**: Sorted input-এও O(n²)।

## 11.4 Insertion Sort

বাম অংশ sorted রেখে প্রতিটি নতুন element **সঠিক জায়গায় ঢোকায়** (তাসের হাত সাজানোর মতো)।

**Example:** `[5, 2, 4, 6, 1, 3]`

```
i=1: [2, 5, 4, 6, 1, 3]
i=2: [2, 4, 5, 6, 1, 3]
i=3: [2, 4, 5, 6, 1, 3]    (6 যথাস্থানে)
i=4: [1, 2, 4, 5, 6, 3]
i=5: [1, 2, 3, 4, 5, 6]
```

| Best                    | Average | Worst                  | Space | Stable | In-place |
| ----------------------- | ------- | ---------------------- | ----- | ------ | -------- |
| **O(n)** (Sorted input) | O(n²)   | O(n²) (Reverse sorted) | O(1)  | ✅     | ✅       |

- মোট shift = **Inversion সংখ্যা**; Reverse sorted-এ সর্বোচ্চ **n(n−1)/2**।
- **Adaptive ও Online** (নতুন element এলেও চলে)। **ছোট বা প্রায়-sorted data-র জন্য সেরা।**
- Binary Insertion Sort **তুলনা কমায়, shift নয়**; তাই worst O(n²)-ই থাকে।

## 11.5 Merge Sort

**Divide and Conquer:** দুই ভাগে ভাঙো → আলাদা sort → **Merge**।

```
[38, 27, 43, 3]
   /        \
[38, 27]   [43, 3]
 /    \     /    \
[38] [27] [43]  [3]
 \    /     \    /
[27, 38]   [3, 43]
      \      /
  [3, 27, 38, 43]
```

**Recurrence:** `T(n) = 2T(n/2) + O(n)` ⟹ **O(n log n)**।

| Best       | Average    | Worst      | Space    | Stable | In-place      |
| ---------- | ---------- | ---------- | -------- | ------ | ------------- |
| O(n log n) | O(n log n) | O(n log n) | **O(n)** | ✅     | ❌ (Array-তে) |

- **Linked List sort ও External sorting**-এর জন্য সেরা (Linked List-এ extra space O(1) লাগে)।
- সবসময় সমান সময় (Predictable), তবে **অতিরিক্ত O(n) memory** লাগে।

## 11.6 Quick Sort

**Divide and Conquer:** একটি **Pivot** বেছে partition করো: pivot-এর বামে ≤ pivot, ডানে ≥ pivot। তারপর দুই অংশে recursion।

**Partition Example (Lomuto, শেষ element pivot):** `[10, 80, 30, 90, 40, 50, 70]`, pivot = 70

```
ছোট (<70) গুলো বামে সরানো হয়: 10, 30, 40, 50
শেষে pivot নিজের জায়গায়:  [10, 30, 40, 50, 70, 90, 80]
                                                ↑ pivot index 4 (স্থায়ী অবস্থান)
```

| Best       | Average    | Worst     | Space       | Stable | In-place |
| ---------- | ---------- | --------- | ----------- | ------ | -------- |
| O(n log n) | O(n log n) | **O(n²)** | O(log n) ⚠️ | ❌     | ✅       |

- **Worst case:** Pivot সবসময় সর্বনিম্ন/সর্বোচ্চ হলে (যেমন **Already sorted** array-তে প্রথম/শেষ element pivot ধরলে)। Recurrence: `T(n) = T(n−1) + O(n)`।
- **Best/Average:** Pivot মাঝামাঝি পড়লে `T(n) = 2T(n/2) + O(n)`।
- **Worst case এড়াতে:** Random pivot, Median-of-three।
- **Partition scheme:** Lomuto (সহজ), Hoare (কম swap)।
- বাস্তবে **cache-friendly ও দ্রুততম** (গড়ে)।

⚠️ **Space নিয়ে মতভেদ:** বেশিরভাগ বইয়ে **O(log n)** (গড় recursion stack) লেখা হয়। Worst case-এ stack depth **O(n)** হতে পারে। ছোট অংশ আগে recursion করলে O(log n)-এ সীমিত রাখা যায়। **MCQ-তে সাধারণ উত্তর: O(log n)।**

## 11.7 Heap Sort

**ধাপ:** (১) **Max-Heap** তৈরি **O(n)** (২) Root (সর্বোচ্চ) শেষ element-এর সাথে swap, heap size কমাও, heapify **O(log n)** (৩) n−1 বার পুনরাবৃত্তি।

| Best       | Average    | Worst      | Space    | Stable | In-place |
| ---------- | ---------- | ---------- | -------- | ------ | -------- |
| O(n log n) | O(n log n) | O(n log n) | **O(1)** | ❌     | ✅       |

- 🔴 **Heap sort = In-place + Worst O(n log n)** (Merge-এ in-place নয়, Quick-এ worst O(n²))।
- Cache performance Quick sort-এর চেয়ে খারাপ, তাই বাস্তবে সাধারণত ধীর।

## 11.8 Counting Sort

**Non-comparison sort**; Key পূর্ণসংখ্যা, মান **0..k** পরিসরে।

**ধাপ:** (১) Frequency array `count[0..k]` (২) **Prefix sum** (৩) Input **পেছন থেকে** পড়ে output-এ বসাও (এতে **Stable** হয়)।

**Example:** `[4, 2, 2, 8, 3, 3, 1]`

```
count : 1→1, 2→2, 3→2, 4→1, 8→1
Output: [1, 2, 2, 3, 3, 4, 8]
```

| Time                   | Space    | Stable | In-place |
| ---------------------- | -------- | ------ | -------- |
| **O(n + k)** (সব case) | O(n + k) | ✅     | ❌       |

- **k = O(n)** হলে রৈখিক সময়। k অনেক বড় (যেমন 10⁹) হলে অকার্যকর।
- শুধু **পূর্ণসংখ্যা/সীমিত পরিসরের key**-তে প্রযোজ্য।

## 11.9 Radix Sort

অঙ্ক (digit) ধরে ধরে sort। সাধারণত **LSD (Least Significant Digit) থেকে MSD**; প্রতি digit-এ **Stable sort** (সাধারণত Counting sort) ব্যবহার করা হয়।

**Example (LSD):** `[170, 45, 75, 90, 802, 24, 2, 66]`

```
এককের ঘর ধরে : [170, 90, 802, 2, 24, 45, 75, 66]
দশকের ঘর ধরে : [802, 2, 24, 45, 66, 170, 75, 90]
শতকের ঘর ধরে : [2, 24, 45, 66, 75, 90, 170, 802]
```

| Time                                            | Space    | Stable |
| ----------------------------------------------- | -------- | ------ |
| **O(d × (n + b))** (d = digit সংখ্যা, b = base) | O(n + b) | ✅     |

- 🔴 **প্রতি digit-এ ব্যবহৃত sort অবশ্যই Stable** হতে হবে, নইলে Radix sort ভুল।

## 11.10 অতিরিক্ত: Bucket ও Shell Sort (সংক্ষেপে)

| Sort       | মূল ধারণা                                      | Time                                                     | মন্তব্য                           |
| ---------- | ---------------------------------------------- | -------------------------------------------------------- | --------------------------------- |
| **Bucket** | Data-কে বালতিতে ভাগ করে প্রতি বালতি আলাদা sort | Avg **O(n + k)** (সমবণ্টিত input); Worst O(n²)           | Floating point [0,1) data-তে ভালো |
| **Shell**  | Gap ধরে Insertion sort, gap ক্রমে কমে 1        | Gap sequence-নির্ভর (Worst সাধারণত O(n²), ভালো gap-এ কম) | In-place, **Unstable**            |

---

## 11.11 📊 Master Comparison Table

| Algorithm     | Best       | Average    | Worst      | Space    | **Stable** | In-place | Paradigm         |
| ------------- | ---------- | ---------- | ---------- | -------- | ---------- | -------- | ---------------- |
| **Bubble**    | O(n)\*     | O(n²)      | O(n²)      | O(1)     | ✅         | ✅       | —                |
| **Selection** | O(n²)      | O(n²)      | O(n²)      | O(1)     | ❌         | ✅       | —                |
| **Insertion** | O(n)       | O(n²)      | O(n²)      | O(1)     | ✅         | ✅       | —                |
| **Merge**     | O(n log n) | O(n log n) | O(n log n) | **O(n)** | ✅         | ❌       | Divide & Conquer |
| **Quick**     | O(n log n) | O(n log n) | **O(n²)**  | O(log n) | ❌         | ✅       | Divide & Conquer |
| **Heap**      | O(n log n) | O(n log n) | O(n log n) | O(1)     | ❌         | ✅       | —                |
| **Counting**  | O(n+k)     | O(n+k)     | O(n+k)     | O(n+k)   | ✅         | ❌       | Non-comparison   |
| **Radix**     | O(d(n+b))  | O(d(n+b))  | O(d(n+b))  | O(n+b)   | ✅         | ❌       | Non-comparison   |

\* Flag (early exit) সহ।

> **Stable নির্ভরযোগ্য তালিকা:** **Bubble, Insertion, Merge, Counting, Radix** ✅
> **Unstable তালিকা:** **Selection, Quick, Heap, Shell** ❌

### কোন পরিস্থিতিতে কোন Sort?

| পরিস্থিতি                                       | সেরা পছন্দ             |
| ----------------------------------------------- | ---------------------- |
| ছোট বা প্রায়-sorted data                       | **Insertion**          |
| Worst case-এও O(n log n) + Stable               | **Merge**              |
| Worst case O(n log n) + Memory সীমিত (In-place) | **Heap**               |
| সাধারণ ব্যবহারে গড়ে দ্রুততম                    | **Quick** (Randomized) |
| ছোট পরিসরের পূর্ণসংখ্যা                         | **Counting**           |
| বেশি digit-ওয়ালা পূর্ণসংখ্যা/String            | **Radix**              |
| Linked List / External (disk) sorting           | **Merge**              |
| সবচেয়ে কম Write/Swap                           | **Selection**          |

## 11.12 🔴 Common Confusions & Exam Traps

- 🔴 **Quick sort worst case O(n²)**; Merge ও Heap-এ **O(n log n)**।
- 🔴 **Merge sort stable কিন্তু O(n) extra space**; **Heap sort in-place কিন্তু unstable**।
- 🔴 **Selection sort Unstable ও Non-adaptive**; swap সংখ্যা সর্বোচ্চ n−1।
- 🔴 **Insertion/Bubble Best case O(n)** (Bubble-এ flag থাকলে); Selection-এ নয়।
- 🔴 **Already sorted array-তে Quick sort (প্রথম/শেষ pivot) = Worst case**।
- 🔴 **Counting/Radix Comparison-based নয়**; তাই n log n সীমা ভাঙে।
- 🔴 **Heap sort-এ Heap build = O(n)**, কিন্তু মোট = O(n log n)।
- 🔴 **Radix sort-এ Stable sub-sort আবশ্যক**।
- 🔴 **Insertion sort-এ shift সংখ্যা = Inversion সংখ্যা**।

---

# 12. Searching

## 12.1 Linear (Sequential) Search

প্রথম থেকে শেষ পর্যন্ত একটি একটি করে element মেলানো হয়।

```c
for (i = 0; i < n; i++)
    if (A[i] == key) return i;
return -1;
```

| Best                      | Average  | Worst    | Space |
| ------------------------- | -------- | -------- | ----- |
| **O(1)** (প্রথমেই পাওয়া) | **O(n)** | **O(n)** | O(1)  |

- Average তুলনা (সফল search, সমান সম্ভাবনায়) = **(n + 1)/2**।
- **Unsorted data**-তেও চলে; Array ও Linked List দুটোতেই প্রযোজ্য।
- **Sentinel Linear Search:** শেষে key বসিয়ে প্রতি ধাপে "সীমা পার হলো কিনা" যাচাই বাদ দেওয়া হয়।

## 12.2 Binary Search

**শর্ত (দুটিই আবশ্যক):** Data **Sorted** এবং **Random access** সম্ভব (Array)।

**ধারণা:** মাঝের element-এর সাথে মিলিয়ে অর্ধেক বাদ দেওয়া হয় (Divide & Conquer)।

```c
low = 0; high = n - 1;
while (low <= high) {
    mid = low + (high - low) / 2;     // (low+high)/2 এর overflow-safe রূপ
    if (A[mid] == key) return mid;
    else if (A[mid] < key) low = mid + 1;
    else high = mid - 1;
}
return -1;
```

**Example:** `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]`, key = **23**

| Step | low | high | mid | A[mid] | সিদ্ধান্ত                 |
| ---- | --- | ---- | --- | ------ | ------------------------- |
| 1    | 0   | 9    | 4   | 16     | 16 < 23 → ডানে (low = 5)  |
| 2    | 5   | 9    | 7   | 56     | 56 > 23 → বামে (high = 6) |
| 3    | 5   | 6    | 5   | 23     | ✅ পাওয়া গেছে (index 5)  |

| Best | Average      | Worst        | Space (Iterative) | Space (Recursive) |
| ---- | ------------ | ------------ | ----------------- | ----------------- |
| O(1) | **O(log n)** | **O(log n)** | O(1)              | O(log n)          |

- **Recurrence:** `T(n) = T(n/2) + O(1)` ⟹ O(log n)
- **সর্বোচ্চ তুলনা = ⌊log₂ n⌋ + 1**
  - n = 1023 → ⌊9.99⌋ + 1 = **10**
  - n = 1024 → 10 + 1 = **11**
- Linked List-এ কার্যকর নয়, কারণ মাঝে পৌঁছাতে O(n) লাগে।
- 🏦 **ব্যাংকিং প্রেক্ষাপট:** Sorted account number তালিকায় খোঁজা, Database index lookup (B+ tree একই ধারণার বিস্তার)।

## 12.3 Linear বনাম Binary Search

| বিষয়          | **Linear**         | **Binary**                 |
| -------------- | ------------------ | -------------------------- |
| Data-র শর্ত    | কোনো শর্ত নেই      | **Sorted + Random access** |
| Worst time     | O(n)               | **O(log n)**               |
| Best time      | O(1)               | O(1)                       |
| Data structure | Array, Linked List | **Array**                  |
| বাস্তবায়ন     | সহজ                | তুলনামূলক জটিল             |
| ছোট data       | ভালো               | অপ্রয়োজনীয়               |

## 12.4 অন্যান্য Search (সংক্ষেপে)

| Search            | শর্ত                       | Time                             | বৈশিষ্ট্য                                                                   |
| ----------------- | -------------------------- | -------------------------------- | --------------------------------------------------------------------------- |
| **Interpolation** | Sorted ও **সমবণ্টিত** data | Avg **O(log log n)**, Worst O(n) | Probe position = `low + ((x − A[low]) × (high − low)) / (A[high] − A[low])` |
| **Jump**          | Sorted                     | **O(√n)**                        | √n আকারের block-এ লাফ, তারপর block-এ linear                                 |
| **Exponential**   | Sorted/অসীম                | O(log n)                         | 1, 2, 4, 8… ধাপে সীমা খুঁজে binary search                                   |
| **Hash-based**    | Hash table                 | Avg **O(1)**                     | Worst O(n)                                                                  |

## 12.5 🔴 Common Confusions & Exam Traps

- 🔴 **Binary search-এর আগে sort আবশ্যক**; Sort না থাকলে ফল ভুল।
- 🔴 **Linear search sorted array-তেও O(n)** (Sorted হলেও)।
- 🔴 **Binary search Linked List-এ কার্যকর নয়**।
- 🔴 Binary search-এ `(low+high)/2` বড় সংখ্যায় **overflow** করতে পারে; নিরাপদ: `low + (high−low)/2`।
- 🔴 **Best case O(1)** দুটিতেই (প্রথম/মাঝের element-এ পেলে)।
- 🔴 **Unsuccessful search**-এও binary search O(log n)।

---

# 13. Algorithm Analysis

## 13.1 Algorithm-এর বৈশিষ্ট্য

> **Algorithm:** _A finite sequence of well-defined steps to solve a problem._

**৫টি বৈশিষ্ট্য:** **Input**, **Output**, **Definiteness** (স্পষ্ট ধাপ), **Finiteness** (সসীম ধাপে শেষ), **Effectiveness** (সম্ভবপর ধাপ)।

**Algorithm-এর দক্ষতা মাপা হয়:** **Time Complexity** (কত ধাপ) ও **Space Complexity** (কত memory)।

## 13.2 Asymptotic Notations

| Notation    | নাম          | অর্থ                                | সংজ্ঞা                                       |
| ----------- | ------------ | ----------------------------------- | -------------------------------------------- |
| **O(g(n))** | Big-O        | **Upper bound** (ঊর্ধ্বসীমা)        | ∃ c > 0, n₀: `f(n) ≤ c·g(n)` ∀ n ≥ n₀        |
| **Ω(g(n))** | Big-Omega    | **Lower bound** (নিম্নসীমা)         | ∃ c > 0, n₀: `f(n) ≥ c·g(n)` ∀ n ≥ n₀        |
| **Θ(g(n))** | Big-Theta    | **Tight bound** (উভয় সীমা)         | ∃ c₁, c₂ > 0, n₀: `c₁·g(n) ≤ f(n) ≤ c₂·g(n)` |
| **o(g(n))** | Little-o     | **Strict** upper bound (অনুপাত → 0) | f(n) < c·g(n) ∀ c > 0                        |
| **ω(g(n))** | Little-omega | **Strict** lower bound              | f(n) > c·g(n) ∀ c > 0                        |

> **সম্পর্ক:** `f(n) = Θ(g(n))` ⟺ `f(n) = O(g(n))` **এবং** `f(n) = Ω(g(n))`

**Example:** `f(n) = 3n² + 5n + 2` ⟹ **Θ(n²)** (এটি O(n²) ও Ω(n²) উভয়ই)।
(এটি O(n³)-ও, কারণ O ঊর্ধ্বসীমা মাত্র, তবে tight নয়।)

## 13.3 Best, Worst ও Average Case

| Case        | অর্থ                           | উদাহরণ (Linear Search) |
| ----------- | ------------------------------ | ---------------------- |
| **Best**    | সবচেয়ে অনুকূল input           | Key প্রথমে → O(1)      |
| **Worst**   | সবচেয়ে প্রতিকূল input         | Key শেষে/নেই → O(n)    |
| **Average** | সব input-এর গড় (সম্ভাবনা ধরে) | ≈ (n+1)/2 → O(n)       |

⚠️ **ধারণাগত সতর্কতা:** **Case** (কোন input) এবং **Notation** (কোন bound) **আলাদা ধারণা**। যেকোনো case-এর জন্যই O, Ω বা Θ ব্যবহার করা যায় (যেমন "Insertion sort-এর best case Θ(n)")। তবে প্রচলিত পাঠ্যবই ও পরীক্ষায় **"Worst case = Big-O"** হিসেবেই বেশি বলা হয়। **MCQ-তে এই সাধারণ অর্থ ধরো; কিন্তু "O মানেই worst case" একটি সরলীকরণ।**

## 13.4 Growth Rate (ছোট → বড়)

```
O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!) < O(nⁿ)
```

| Complexity | নাম          | উদাহরণ                                                                   |
| ---------- | ------------ | ------------------------------------------------------------------------ |
| O(1)       | Constant     | Array access, Stack push/pop                                             |
| O(log n)   | Logarithmic  | Binary search, BST (balanced) search                                     |
| O(n)       | Linear       | Linear search, Array traversal                                           |
| O(n log n) | Linearithmic | Merge/Heap/Quick (avg) sort                                              |
| O(n²)      | Quadratic    | Bubble/Selection/Insertion sort                                          |
| O(n³)      | Cubic        | সাধারণ Matrix multiplication, Floyd-Warshall (O(V³))                     |
| O(2ⁿ)      | Exponential  | Tower of Hanoi, Naive recursive Fibonacci (প্রায় O(φⁿ), O(2ⁿ)-এর মধ্যে) |
| O(n!)      | Factorial    | সব Permutation, Brute-force TSP                                          |

## 13.5 Complexity নির্ণয়ের নিয়ম

1. **ধ্রুবক (constant) বাদ:** `5n → O(n)`
2. **নিম্নতর পদ বাদ:** `n² + n → O(n²)`
3. **পরপর (sequential) code:** যোগ করে **সর্বোচ্চটি** নাও
4. **Nested loop:** **গুণ** করো
5. **Loop-এ দ্বিগুণ/অর্ধেক হলে:** **log n**

```c
// ১. O(n²)
for (i = 1; i <= n; i++)
    for (j = 1; j <= n; j++)  x++;

// ২. O(log n)  (i প্রতিবার দ্বিগুণ)
for (i = 1; i < n; i *= 2)  x++;

// ৩. O(n²)   (1 + 2 + ... + n = n(n+1)/2)
for (i = 1; i <= n; i++)
    for (j = 1; j <= i; j++)  x++;

// ৪. O(n log n)
for (i = 1; i < n; i *= 2)
    for (j = 1; j <= n; j++)  x++;
```

## 13.6 Recurrence ও Master Theorem

`T(n) = a·T(n/b) + f(n)` (a ≥ 1, b > 1)। তুলনা করো **f(n)** ও **n^(log_b a)**:

| Case  | শর্ত                          | ফল                         |
| ----- | ----------------------------- | -------------------------- |
| **১** | f(n) ছোট (বহুপদী হারে)        | **Θ(n^(log_b a))**         |
| **২** | f(n) সমান                     | **Θ(n^(log_b a) · log n)** |
| **৩** | f(n) বড় (regularity শর্ত সহ) | **Θ(f(n))**                |

| Recurrence                   | ফল                   | উদাহরণ                           |
| ---------------------------- | -------------------- | -------------------------------- |
| `T(n) = T(n/2) + 1`          | **Θ(log n)**         | Binary Search                    |
| `T(n) = 2T(n/2) + n`         | **Θ(n log n)**       | Merge Sort, Quick Sort (best)    |
| `T(n) = 2T(n/2) + 1`         | **Θ(n)**             | Tree traversal-এর মতো            |
| `T(n) = 2T(n/2) + n²`        | **Θ(n²)**            | (Case 3)                         |
| `T(n) = T(n−1) + 1`          | **O(n)**             | Factorial (recursive)            |
| `T(n) = T(n−1) + n`          | **O(n²)**            | Quick sort (worst)               |
| `T(n) = 2T(n−1) + 1`         | **O(2ⁿ)**            | Tower of Hanoi                   |
| `T(n) = T(n−1) + T(n−2) + 1` | প্রায় O(φⁿ) ⊂ O(2ⁿ) | Naive Fibonacci                  |
| `T(n) = 7T(n/2) + n²`        | Θ(n^log₂7) ≈ n^2.81  | Strassen's Matrix Multiplication |

> 🔴 **Master theorem শুধু `T(n/b)` ধরনের recurrence-এ প্রযোজ্য**; `T(n−1)` ধরনে নয়।

## 13.7 Space Complexity

> **Space Complexity = Input space + Auxiliary (অতিরিক্ত) space (recursion stack সহ)।**

| Algorithm                       | Auxiliary Space |
| ------------------------------- | --------------- |
| Iterative Binary Search         | O(1)            |
| Recursive Binary Search         | O(log n)        |
| Recursive Factorial(n)          | O(n) (stack)    |
| Merge Sort (Array)              | O(n)            |
| Quick Sort                      | O(log n) গড়    |
| Heap/Insertion/Selection/Bubble | O(1)            |
| Counting Sort                   | O(n + k)        |

## 13.8 Amortized Analysis (সংক্ষেপে)

বহু operation-এর **গড় খরচ**, একক operation-এর worst নয়। **উদাহরণ:** Dynamic Array (`ArrayList/vector`)-এ append **amortized O(1)** (মাঝে মাঝে resize O(n) হলেও)।

## 13.9 🔴 Common Confusions & Exam Traps

- 🔴 **Big-O = Upper, Omega = Lower, Theta = Tight**। অর্ডার উল্টে প্রশ্ন আসে।
- 🔴 **`2ⁿ` ও `n!`-এর বৃদ্ধি `n²`-এর চেয়ে অনেক দ্রুত**; `n! > 2ⁿ`।
- 🔴 **log n < √n < n** (বড় n-এর জন্য)।
- 🔴 `O(n + m)` ও `O(n·m)` আলাদা (দুই ভিন্ন input হলে)।
- 🔴 **Nested loop-এ i দ্বিগুণ হয়ে ভেতরে n বার হলে O(n log n)**, O(n²) নয়।
- 🔴 **Master theorem-এ T(n−1) ধরন চলে না**।
- 🔴 **Space complexity-তে recursion stack গণ্য হয়**।
- 🔴 **Binary search `T(n) = T(n/2) + 1` → O(log n)**; **Merge sort `2T(n/2) + n` → O(n log n)**।

---

# 14. Important MCQs

> **Difficulty:** 🟢 Easy (6টি) | 🟡 Medium (8টি) | 🔴 Tricky (6টি)
> **উত্তর বণ্টন:** ক = 5, খ = 5, গ = 5, ঘ = 5

### Q1. 🟢 Optimized Bubble Sort (flag সহ)-এর Best case time complexity?

ক) O(n²) খ) O(n) গ) O(log n) ঘ) O(n log n)

**✅ উত্তর: খ) O(n)**
**ব্যাখ্যা:** Sorted input-এ প্রথম pass-এ swap না হলে flag দেখে থেমে যায়। ক হলো flag ছাড়া সংস্করণে।

---

### Q2. 🟢 Binary Search-এর Worst case time complexity?

ক) O(log n) খ) O(n) গ) O(n log n) ঘ) O(1)

**✅ উত্তর: ক) O(log n)**
**ব্যাখ্যা:** প্রতিবার search space অর্ধেক হয়। খ হলো Linear search; ঘ Best case।

---

### Q3. 🟢 Binary Search প্রয়োগের আবশ্যিক শর্ত কোনটি?

ক) সব element distinct খ) Data hash করা গ) Data tree-তে রাখা ঘ) Data sorted ও random access সম্ভব

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Duplicate থাকলেও চলে (ক ভুল)। Hash/Tree আলাদা পদ্ধতি।

---

### Q4. 🟢 Merge Sort-এর Worst case time complexity?

ক) O(n) খ) O(n²) গ) O(n log n) ঘ) O(log n)

**✅ উত্তর: গ) O(n log n)**
**ব্যাখ্যা:** `T(n) = 2T(n/2) + n` ⟹ O(n log n), সব case-এ সমান। খ হলো Quick sort-এর worst।

---

### Q5. 🟢 কোন asymptotic notation **ঊর্ধ্বসীমা (Upper bound)** বোঝায়?

ক) Big-O (O) খ) Big-Omega (Ω) গ) Big-Theta (Θ) ঘ) কোনোটিই নয়

**✅ উত্তর: ক) Big-O**
**ব্যাখ্যা:** Ω নিম্নসীমা, Θ tight (দুই সীমা)।

---

### Q6. 🟢 Quick Sort-এর Worst case time complexity?

ক) O(n log n) খ) O(n) গ) O(n²) ঘ) O(log n)

**✅ উত্তর: গ) O(n²)**
**ব্যাখ্যা:** Pivot বারবার সর্বনিম্ন/সর্বোচ্চ হলে `T(n) = T(n−1) + n`।

---

### Q7. 🟡 নিচের কোনটি Stable Sorting Algorithm?

ক) Quick Sort খ) Heap Sort গ) Selection Sort ঘ) Merge Sort

**✅ উত্তর: ঘ) Merge Sort**
**ব্যাখ্যা:** Merge-এর সময় সমান হলে বাম অংশের element আগে নেওয়া হয়। ক, খ, গ standard রূপে Unstable।

---

### Q8. 🟡 কোন sort-এ **swap সংখ্যা সর্বনিম্ন** (সর্বোচ্চ n − 1)?

ক) Bubble Sort খ) Selection Sort গ) Insertion Sort ঘ) Quick Sort

**✅ উত্তর: খ) Selection Sort**
**ব্যাখ্যা:** প্রতি pass-এ একটি swap। Bubble ও Insertion-এ shift/swap inversion সংখ্যার সমান (O(n²) হতে পারে)।

---

### Q9. 🟡 প্রায় sorted (nearly sorted) ছোট array sort করতে সবচেয়ে উপযুক্ত কোনটি?

ক) Selection Sort খ) Heap Sort গ) Insertion Sort ঘ) Counting Sort

**✅ উত্তর: গ) Insertion Sort**
**ব্যাখ্যা:** Adaptive, প্রায় sorted হলে প্রায় O(n)। Selection সবসময় O(n²); Heap সবসময় O(n log n)।

---

### Q10. 🟡 Heap Sort-এর auxiliary space complexity?

ক) O(1) খ) O(n) গ) O(log n) ঘ) O(n log n)

**✅ উত্তর: ক) O(1)**
**ব্যাখ্যা:** Array-র ভেতরেই heap বানিয়ে sort হয় (In-place)। O(n) হলো Merge sort-এর।

---

### Q11. 🟡 ১০২৩টি element-এর sorted array-তে Binary Search-এ worst case-এ সর্বোচ্চ কয়টি তুলনা লাগে?

ক) 9 খ) 10 গ) 11 ঘ) 1023

**✅ উত্তর: খ) 10**
**ব্যাখ্যা:** ⌊log₂ 1023⌋ + 1 = 9 + 1 = 10। (n = 1024 হলে 11 হতো, ফাঁদ।)

---

### Q12. 🟡 Counting Sort-এর time complexity (n = element সংখ্যা, k = মানের পরিসর)?

ক) O(n log n) খ) O(n²) গ) O(k log n) ঘ) O(n + k)

**✅ উত্তর: ঘ) O(n + k)**
**ব্যাখ্যা:** একবার গণনা (n) ও একবার count array ঘোরা (k)। এটি comparison-based নয়, তাই n log n নয়।

---

### Q13. 🟡 Master theorem অনুযায়ী `T(n) = 2T(n/2) + n`-এর সমাধান?

ক) O(n) খ) O(n²) গ) O(n log n) ঘ) O(log n)

**✅ উত্তর: গ) O(n log n)**
**ব্যাখ্যা:** n^(log₂2) = n = f(n) ⟹ Case 2 ⟹ Θ(n log n)।

---

### Q14. 🟡 কোন growth rate-এর ক্রম (ছোট → বড়) সঠিক?

ক) O(n²) < O(n log n) < O(n)
খ) O(n) < O(log n) < O(n log n)
গ) O(2ⁿ) < O(n²) < O(n!)
ঘ) O(log n) < O(n) < O(n log n) < O(n²)

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** ক ও খ-এ ক্রম ভাঙা। গ-তে 2ⁿ আসলে n²-এর চেয়ে বড়।

---

### Q15. 🔴 কোন Sorting Algorithm একই সাথে **In-place** এবং **Worst case O(n log n)**?

ক) Heap Sort খ) Merge Sort গ) Quick Sort ঘ) Counting Sort

**✅ উত্তর: ক) Heap Sort**
**ব্যাখ্যা:** Merge in-place নয় (O(n) space); Quick-এর worst O(n²); Counting-এর space O(n+k)।

---

### Q16. 🔴 n টি element-এর **Reverse sorted** array Insertion Sort-এ sort করতে মোট shift (inversion) সংখ্যা কত?

ক) n খ) n(n−1)/2 গ) n − 1 ঘ) n²

**✅ উত্তর: খ) n(n−1)/2**
**ব্যাখ্যা:** Reverse sorted-এ প্রতিটি জোড়া inversion; মোট জোড়া C(n,2) = n(n−1)/2। ঘ ভুল, কারণ সব n² জোড়া নয়।

---

### Q17. 🔴 `T(n) = 2T(n−1) + 1, T(1) = 1`-এর সমাধান?

ক) O(n) খ) O(n²) গ) O(2ⁿ) ঘ) O(n log n)

**✅ উত্তর: গ) O(2ⁿ)**
**ব্যাখ্যা:** Tower of Hanoi-এর recurrence (T(n) = 2ⁿ − 1)। এটি `T(n/b)` ধরন নয়, তাই Master theorem চলে না।

---

### Q18. 🔴 নিচের কোন উক্তিটি সবচেয়ে সঠিক?

ক) Big-O মানেই সবসময় Worst case
খ) Big-O একটি upper bound, যা যেকোনো case-এর জন্য ব্যবহার করা যায়
গ) Theta (Θ) শুধু upper bound বোঝায়
ঘ) Omega (Ω) upper bound বোঝায়

**✅ উত্তর: খ)**
**ব্যাখ্যা:** Case ও notation আলাদা ধারণা (⚠️ সাধারণ পাঠ্যে "O = worst case" সরলীকরণ চলে)। গ ও ঘ সম্পূর্ণ ভুল: Θ = tight, Ω = lower।

---

### Q19. 🔴 নিচের code-এর time complexity কত?

```c
for (i = 1; i < n; i *= 2)
    for (j = 1; j <= n; j++)
        x++;
```

ক) O(n log n) খ) O(n²) গ) O(n) ঘ) O(log n)

**✅ উত্তর: ক) O(n log n)**
**ব্যাখ্যা:** বাইরের loop log n বার (i দ্বিগুণ হয়), ভেতরের n বার ⟹ n log n। ফাঁদ: nested দেখে O(n²) ধরা।

---

### Q20. 🔴 কোন sorting algorithm-এর Best case ও Worst case **উভয়ই O(n²)**?

ক) Bubble Sort (optimized) খ) Insertion Sort গ) Merge Sort ঘ) Selection Sort

**✅ উত্তর: ঘ) Selection Sort**
**ব্যাখ্যা:** সবসময় n(n−1)/2 তুলনা। ক ও খ-এর Best O(n); গ-এর সব case O(n log n)।

---

# 15. Quick Revision & Memory Tricks

## ⚡ এক লাইনের পার্থক্য

| তুলনা                         | এক লাইনে                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------ |
| Merge বনাম Quick              | Merge **stable, O(n) space, সবসময় n log n**; Quick **unstable, in-place, worst n²** |
| Merge বনাম Heap               | Merge **stable কিন্তু extra space**; Heap **in-place কিন্তু unstable**               |
| Bubble বনাম Selection         | Bubble **stable, adaptive**; Selection **unstable, non-adaptive, কম swap**           |
| Linear বনাম Binary            | Linear **unsorted-এও চলে (O(n))**; Binary **sorted লাগে (O(log n))**                 |
| O বনাম Ω বনাম Θ               | **Upper / Lower / Tight**                                                            |
| Counting বনাম Comparison sort | Counting **O(n+k), তুলনা করে না**                                                    |

## 📌 মনে রাখার তালিকা

- **Stable ✅:** Bubble, Insertion, Merge, Counting, Radix
- **Unstable ❌:** Selection, Quick, Heap, Shell
- **O(n²) worst:** Bubble, Selection, Insertion, **Quick**
- **O(n log n) সব case:** **Merge, Heap**
- **Best O(n):** Insertion, Bubble (flag সহ)
- **O(1) space:** Bubble, Selection, Insertion, Heap
- **Binary search সর্বোচ্চ তুলনা = ⌊log₂ n⌋ + 1**
- **Growth:** `1 < log n < √n < n < n log n < n² < n³ < 2ⁿ < n! < nⁿ`
- **Master:** `2T(n/2)+n → n log n`; `T(n/2)+1 → log n`; `2T(n−1)+1 → 2ⁿ`
- **Comparison sort lower bound = Ω(n log n)**

## 💡 Mnemonics

- **Unstable = "Quick Heap Selects (Shell)"** → **Q**uick, **H**eap, **S**election, **S**hell অস্থির।
- **Stable = "BIM-CR"** → **B**ubble, **I**nsertion, **M**erge, **C**ounting, **R**adix।
- **"Heap = In-place + n log n"; "Merge = Memory বেশি"**
- **Selection = "Select করে একবারেই swap"** → সর্বোচ্চ n−1 swap।
- **"i \*= 2 মানে log"**: লুপে দ্বিগুণ হলে log n।

---

**➡️ পরবর্তী:** Part 4 (Recursion, Design Techniques, P/NP + Final MCQ Bank)। _"Part 4"_ লিখলে শুরু করব।
