# ch03-DSA — Part 1

## 📘 Data Structure and Algorithms — Part 1

**Bangladesh Bank Assistant Director (ICT) | Exam-Oriented Study Note**
**এই Part-এ আছে:** DS Basics • Array • Linked List • Stack • Queue

> **চিহ্নের অর্থ:** 🔴 = Exam Trap | ⚠️ = বইভেদে মতভেদ | 💡 = Memory Trick | 🏦 = Banking প্রেক্ষাপট

## 📑 সূচিপত্র

1. [Data Structure Basics, Classification ও ADT](#1-data-structure-basics-classification-ও-adt)
2. [Array](#2-array)
3. [Linked List](#3-linked-list)
4. [Stack](#4-stack)
5. [Queue](#5-queue)
6. [Important MCQs (20টি)](#6-important-mcqs)
7. [Quick Revision & Memory Tricks](#7-quick-revision--memory-tricks)

---

# 1. Data Structure Basics, Classification ও ADT

## 1.1 Topic Introduction

- **Data** = কাঁচা তথ্য (raw facts), যেমন: `25`, `"Rakib"`।
- **Information** = Processed data যার একটি অর্থ আছে।

> **Data Structure:** _A data structure is a particular way of organizing, storing and managing data in a computer so that it can be accessed and modified efficiently._

**বাংলায়:** Data Structure হলো Data সাজিয়ে রাখার এমন একটি কাঠামো, যাতে **search, insert, delete, update** দ্রুত ও কম memory-তে করা যায়।

**বাস্তব উদাহরণ:** বইয়ের তাকে বই সাজানো (Array), রেলের বগি জোড়া (Linked List), থালার স্তূপ (Stack), ব্যাংকের টোকেন লাইন (Queue), পরিবারের বংশতালিকা (Tree), শহরের রাস্তার নেটওয়ার্ক (Graph)।

## 1.2 Classification

```mermaid
graph TD
  DS["Data Structure"] --> P["Primitive: int, float, char, boolean"]
  DS --> NP["Non-Primitive"]
  NP --> L["Linear"]
  NP --> NL["Non-Linear"]
  L --> A["Array"]
  L --> LL["Linked List"]
  L --> S["Stack"]
  L --> Q["Queue"]
  NL --> T["Tree"]
  NL --> G["Graph"]
```

### Linear বনাম Non-Linear

| বিষয়            | **Linear**                                 | **Non-Linear**                                     |
| ---------------- | ------------------------------------------ | -------------------------------------------------- |
| Data সাজানো      | ক্রমানুসারে (sequence)                     | Hierarchical বা Network আকারে                      |
| Element-এর সংযোগ | প্রতিটির একটি predecessor ও একটি successor | একটি element একাধিক element-এর সাথে যুক্ত হতে পারে |
| Traversal        | এক রানে (single run) সব element            | এক রানে সম্ভব নয় (BFS/DFS লাগে)                   |
| উদাহরণ           | Array, Linked List, Stack, Queue           | Tree, Graph                                        |
| Memory ব্যবহার   | তুলনামূলক কম efficient হতে পারে            | Memory ব্যবহার বেশি সুসংগঠিত                       |
| Implementation   | সহজ                                        | জটিল                                               |

### Static বনাম Dynamic

| বিষয়             | **Static**              | **Dynamic**                              |
| ----------------- | ----------------------- | ---------------------------------------- |
| Size              | Fixed, আগে থেকে ঠিক করা | Runtime-এ বাড়ে/কমে                      |
| Memory allocation | Compile time            | Run time (heap)                          |
| Memory waste      | হতে পারে (অব্যবহৃত অংশ) | কম                                       |
| উদাহরণ            | Array                   | Linked List, Tree, Graph (pointer-based) |
| Access            | দ্রুত (index)           | তুলনামূলক ধীর                            |

### Homogeneous বনাম Heterogeneous

| Homogeneous         | Heterogeneous                  |
| ------------------- | ------------------------------ |
| সব element একই type | Element-এর type ভিন্ন হতে পারে |
| **Array**           | **Structure/Record (struct)**  |

## 1.3 Abstract Data Type (ADT)

> **ADT:** _An Abstract Data Type is a mathematical model for a data type, defined by its data and the set of operations on that data, independent of any implementation._

**বাংলায়:** ADT বলে **"কী করা যাবে (What)"**, কিন্তু বলে না **"কীভাবে করা হবে (How)"**।

| ADT              | সম্ভাব্য Implementation (Data Structure)   |
| ---------------- | ------------------------------------------ |
| Stack            | Array বা Linked List                       |
| Queue            | Array (circular) বা Linked List            |
| List             | Array বা Linked List                       |
| Priority Queue   | Heap (সবচেয়ে ভালো), sorted/unsorted array |
| Map / Dictionary | Hash Table, BST                            |
| Set              | Hash Table, BST                            |

| **ADT**                          | **Data Structure**               |
| -------------------------------- | -------------------------------- |
| Logical/Abstract view            | Physical/Concrete implementation |
| "What"                           | "How"                            |
| Programming language-independent | Language-এ implement করা হয়     |

## 1.4 Basic Operations

**Traversing • Searching • Insertion • Deletion • Sorting • Merging**

## 1.5 🔴 Common Confusions & Exam Traps

- 🔴 **Linked List একটি Linear DS**, যদিও memory-তে এর node গুলো পাশাপাশি থাকে না। **Linear মানে logical ক্রম, physical পাশাপাশি থাকা নয়।**
- 🔴 **Stack ও Queue হলো ADT**; এদের Array বা Linked List দিয়ে implement করা যায়। তাই "Stack কি Static নাকি Dynamic?" — নির্ভর করে implementation-এর ওপর।
- 🔴 **Array = Static** (size fixed)। কিন্তু `vector`/`ArrayList` হলো **Dynamic Array** (resize হয়)।
- 🔴 **Heap** logically **Tree** (non-linear), কিন্তু সাধারণত **Array** দিয়ে store করা হয়।
- 🔴 **Tree ও Graph = Non-linear**। এই দুটিই Non-linear-এর প্রধান উদাহরণ।
- 🔴 **Primitive DS:** int, float, char, boolean, pointer। এগুলো Non-primitive-এর মধ্যে পড়ে না।

---

# 2. Array

## 2.1 Definition

> **Array:** _A collection of homogeneous elements stored in contiguous memory locations, accessed using an index._

**বাংলায়:** একই type-এর একাধিক মান পাশাপাশি memory-তে রাখা হয় এবং index দিয়ে সরাসরি (**Random Access**) যেকোনো মান পাওয়া যায়।

- **Length** = `UB − LB + 1` (UB = Upper Bound, LB = Lower Bound)
- C, C++, Java-তে সাধারণত index শুরু হয় **0** থেকে।

## 2.2 One-Dimensional (1D) Array — Address Calculation

```
LOC(A[k]) = Base + w × (k − LB)
```

- **Base** = প্রথম element-এর address, **w** = প্রতিটি element-এর size (bytes)
- 0-based হলে: `LOC(A[k]) = Base + w × k`

**উদাহরণ:** `A[-5..10]`, Base = 2000, w = 2 bytes। `A[3]`-এর address কত?

```
LOC(A[3]) = 2000 + 2 × (3 − (−5))
          = 2000 + 2 × 8
          = 2016
```

## 2.3 Two-Dimensional (2D) Array

m × n Array = m সংখ্যক row, n সংখ্যক column।

### Row-Major vs Column-Major

|             | **Row-Major Order**                      | **Column-Major Order**                      |
| ----------- | ---------------------------------------- | ------------------------------------------- |
| সাজানোর ধরন | এক row-এর সব element শেষ করে পরের row    | এক column-এর সব element শেষ করে পরের column |
| ব্যবহার করে | **C, C++, Java, Python (NumPy default)** | **Fortran, MATLAB, R**                      |

### Formula (0-based, m rows, n columns)

```
Row-Major   : LOC(A[i][j]) = Base + w × (n × i + j)
Column-Major: LOC(A[i][j]) = Base + w × (m × j + i)
```

### Formula (সাধারণ — Lower Bound সহ)

```
Row-Major   : Base + w × [ (i − L1) × (U2 − L2 + 1) + (j − L2) ]
Column-Major: Base + w × [ (j − L2) × (U1 − L1 + 1) + (i − L1) ]
```

যেখানে `L1,U1` = row-এর bound, `L2,U2` = column-এর bound।

### Step-by-Step Example 1 (0-based)

`A[10][5]`, Base = 1000, w = 4। `A[3][2]`-এর address?

```
m = 10, n = 5, i = 3, j = 2

Row-Major   : 1000 + 4 × (5×3 + 2) = 1000 + 4 × 17 = 1068
Column-Major: 1000 + 4 × (10×2 + 3) = 1000 + 4 × 23 = 1092
```

### Step-by-Step Example 2 (Lower Bound সহ)

`A[1..5][1..4]`, Base = 200, w = 2। `A[3][2]`?

```
Rows = 5, Columns = 4
Row-Major   : 200 + 2 × [(3−1)×4 + (2−1)] = 200 + 2 × 9 = 218
Column-Major: 200 + 2 × [(2−1)×5 + (3−1)] = 200 + 2 × 7 = 214
```

💡 **Trick:** Row-major-এ **Column সংখ্যা (n)** দিয়ে গুণ, Column-major-এ **Row সংখ্যা (m)** দিয়ে গুণ।

## 2.4 Array Operations ও Complexity

| Operation                   | Complexity | মন্তব্য                |
| --------------------------- | ---------- | ---------------------- |
| Access (index দিয়ে)        | **O(1)**   | Random access          |
| Search (unsorted)           | O(n)       | Linear search          |
| Search (sorted)             | O(log n)   | Binary search          |
| Insert (শেষে, জায়গা থাকলে) | O(1)       |                        |
| Insert (শুরুতে/মাঝে)        | **O(n)**   | Element shift করতে হয় |
| Delete (শেষে)               | O(1)       |                        |
| Delete (শুরু/মাঝ থেকে)      | **O(n)**   | Element shift করতে হয় |

## 2.5 Sparse Matrix ও Special Matrix

- **Sparse Matrix:** যে matrix-এর বেশিরভাগ element **0**। Memory বাঁচাতে শুধু non-zero element রাখা হয়।
- **Triplet (3-tuple) Representation:** প্রতিটি non-zero element = `(row, column, value)`। t সংখ্যক non-zero থাকলে array হবে **(t + 1) × 3** (প্রথম row-এ মোট row, column, non-zero সংখ্যা)।
- **Lower Triangular Matrix (n × n):** মোট store করতে হয় **n(n+1)/2** টি element।
  - 1-based row-major-এ: `LOC(A[i][j]) = Base + w × [ i(i−1)/2 + (j−1) ]` (যেখানে i ≥ j)

## 2.6 Array বনাম Linked List

| বিষয়             | **Array**       | **Linked List**            |
| ----------------- | --------------- | -------------------------- |
| Memory            | Contiguous      | Non-contiguous             |
| Size              | Fixed (static)  | Dynamic                    |
| Access            | **O(1)** random | **O(n)** sequential        |
| Insert/Delete     | O(n) (shift)    | O(1) (position জানা থাকলে) |
| Extra memory      | নেই             | প্রতি node-এ pointer লাগে  |
| Binary Search     | সম্ভব           | কার্যকর নয়                |
| Cache performance | ভালো            | খারাপ                      |

## 2.7 🔴 Common Confusions & Exam Traps

- 🔴 Array-তে insertion/deletion **O(n)**, কিন্তু access **O(1)**। উল্টো করে প্রশ্ন আসে।
- 🔴 **Column-major**-এ ব্যবহার করে **Fortran/MATLAB**, C নয়।
- 🔴 Address calculation-এ **Lower Bound ≠ 0** হলে `(k − LB)` বাদ দিলে ভুল হবে।
- 🔴 Row-major আর Column-major উত্তর আলাদা; প্রশ্নে ক্রম উল্লেখ না থাকলে সাধারণত **Row-major** ধরা হয়।
- 🔴 Array-এর নাম C-তে **প্রথম element-এর address** নির্দেশ করে।

---

# 3. Linked List

## 3.1 Definition

> **Linked List:** _A linear collection of nodes where each node contains data and a reference (pointer) to the next node; nodes need not be stored contiguously._

**Node structure (C):**

```c
struct Node {
    int data;
    struct Node *next;   // Doubly হলে: struct Node *prev; ও থাকবে
};
```

## 3.2 প্রকারভেদ

### (ক) Singly Linked List — শুধু `next` pointer

```
head
 │
 ▼
[10 | •]──►[20 | •]──►[30 | •]──►[40 | NULL]
```

### (খ) Doubly Linked List — `prev` ও `next`

```
NULL ◄──[ • | 10 | • ]◄──►[ • | 20 | • ]◄──►[ • | 30 | • ]──► NULL
```

### (গ) Circular Linked List — শেষ node প্রথম node-কে নির্দেশ করে (NULL নেই)

```
      ┌───────────────────────────┐
      ▼                           │
[10 | •]──►[20 | •]──►[30 | •]────┘
```

- **Circular Doubly** — শেষ node-এর `next` → প্রথম, প্রথম node-এর `prev` → শেষ।

## 3.3 Operations ও Complexity

| Operation                            | Singly                                                   | Doubly            | মন্তব্য                    |
| ------------------------------------ | -------------------------------------------------------- | ----------------- | -------------------------- |
| Traverse                             | O(n)                                                     | O(n)              |                            |
| Search                               | O(n)                                                     | O(n)              | Binary search কার্যকর নয়  |
| Insert at beginning                  | **O(1)**                                                 | O(1)              |                            |
| Insert at end                        | O(n) (tail pointer ছাড়া); **O(1)** (tail pointer থাকলে) | O(1) (tail থাকলে) |                            |
| Insert after a given node            | O(1)                                                     | O(1)              |                            |
| Delete at beginning                  | **O(1)**                                                 | O(1)              |                            |
| Delete at end                        | **O(n)** (tail থাকলেও)                                   | O(1) (tail থাকলে) | Singly-তে predecessor লাগে |
| Delete a given node (pointer দেওয়া) | O(n) (predecessor খুঁজতে) ⚠️                             | **O(1)**          | নিচের ⚠️ দেখো              |

### Code Snippets

```c
// Insert at beginning (Singly)
newNode->next = head;
head = newNode;

// Insert after node p (Singly)
newNode->next = p->next;
p->next = newNode;

// Delete first node (Singly)
temp = head;
head = head->next;
free(temp);

// Insert after node p (Doubly)
newNode->next = p->next;
newNode->prev = p;
if (p->next != NULL) p->next->prev = newNode;
p->next = newNode;

// Reverse a Singly Linked List — Time O(n), Space O(1)
prev = NULL; curr = head;
while (curr != NULL) {
    next = curr->next;
    curr->next = prev;
    prev = curr;
    curr = next;
}
head = prev;
```

⚠️ **Singly list-এ "given node delete" নিয়ে মতভেদ:** সাধারণ পাঠ্যবইয়ে predecessor খুঁজতে **O(n)** ধরা হয় এবং Doubly-কে O(1) বলা হয় (Standard উত্তর)। তবে একটি কৌশলে (পরের node-এর data কপি করে পরের node মুছে) Singly-তেও O(1) সম্ভব, শুধু **শেষ node ছাড়া**। **পরীক্ষায় Standard উত্তর: Doubly = O(1)।**

## 3.4 Circular Linked List-এর বিশেষত্ব

- কোনো node-এ NULL pointer থাকে না, যেকোনো node থেকে পুরো list traverse করা যায়।
- **শুধু tail pointer** রাখলে শুরু ও শেষ উভয় জায়গায় insert **O(1)**।
- **Application:** Round Robin CPU Scheduling, Josephus Problem, Multiplayer game-এর turn, OS-এ circular buffer।

## 3.5 অন্যান্য গুরুত্বপূর্ণ ধারণা

- **Header Linked List:** শুরুতে একটি বিশেষ header node থাকে (যেখানে সাধারণত node সংখ্যা বা অন্য তথ্য থাকে)।
- **Underflow:** খালি list থেকে delete করার চেষ্টা। **Overflow:** নতুন node-এর জন্য free memory (AVAIL list) না থাকা।
- **Floyd's Cycle Detection (Tortoise-Hare):** দুটি pointer, একটি ১ ধাপ, অন্যটি ২ ধাপ করে চলে। Loop থাকলে মিলে যায়।
- **Middle element:** Slow/Fast pointer পদ্ধতিতে এক pass-এ পাওয়া যায়।
- **XOR Linked List:** Doubly list-এর memory-efficient রূপ (prev ও next-এর XOR এক pointer-এ রাখে)।
- **Dangling pointer:** মুছে ফেলা memory-র দিকে pointer। **Memory leak:** `free()` না করা।

## 3.6 🔴 Common Confusions & Exam Traps

- 🔴 Singly list-এ **শেষ node delete = O(n)** (tail pointer থাকলেও, কারণ শেষের আগের node দরকার)।
- 🔴 Linked list-এ **Binary Search কার্যকর নয়**, কারণ Random access নেই।
- 🔴 **Doubly list**-এ n টি node-এ মোট pointer = **2n**; Singly-তে **n**।
- 🔴 Circular list-এ শেষ node-এর `next` **NULL নয়**।
- 🔴 Linked list-এ **Insert/Delete O(1)** মানে "position জানা থাকলে"; position খুঁজতে O(n) লাগে।
- 🔴 Linked list **Dynamic** হলেও প্রতি node-এ **extra pointer memory** লাগে।

---

# 4. Stack

## 4.1 Definition

> **Stack:** _A linear data structure that follows the LIFO (Last In, First Out) principle; insertion and deletion happen only at one end called the **top**._

**উদাহরণ:** থালার স্তূপ, যে থালা সবার শেষে রাখা হয় সেটাই আগে তোলা হয়।

## 4.2 Operations

| Operation            | কাজ                                  | Complexity |
| -------------------- | ------------------------------------ | ---------- |
| **Push**             | Top-এ নতুন element যোগ               | O(1)       |
| **Pop**              | Top থেকে element সরানো ও ফেরত দেওয়া | O(1)       |
| **Peek / Top**       | Top element দেখা (সরানো ছাড়া)       | O(1)       |
| **isEmpty / isFull** | খালি/ভর্তি যাচাই                     | O(1)       |

```c
// Array implementation (top = -1 মানে খালি)
push(x): if (top == MAX-1) printf("Overflow");
         else stack[++top] = x;

pop():   if (top == -1) printf("Underflow");
         else return stack[top--];
```

- **Stack Overflow:** ভর্তি stack-এ push। **Stack Underflow:** খালি stack-এ pop।
- Linked list দিয়ে implement করলে push/pop হয় **head-এ** (O(1))।

## 4.3 Applications

- Function call / Recursion (**Call Stack**)
- Expression **evaluation** ও **conversion** (infix → postfix/prefix)
- **Parenthesis matching** (balanced brackets)
- **Undo/Redo**, Browser-এর Back button
- **DFS** (Depth First Search), Backtracking
- String reverse, Tower of Hanoi (recursion-এর মাধ্যমে)

## 4.4 Expression Notation

| Notation    | অন্য নাম                      | Operator-এর অবস্থান | উদাহরণ  |
| ----------- | ----------------------------- | ------------------- | ------- |
| **Infix**   | —                             | Operand-এর **মাঝে** | `A + B` |
| **Prefix**  | Polish Notation               | Operand-এর **আগে**  | `+ A B` |
| **Postfix** | Reverse Polish Notation (RPN) | Operand-এর **পরে**  | `A B +` |

- Polish Notation উদ্ভাবন করেন **Jan Łukasiewicz**।
- **Prefix ও Postfix-এ parentheses লাগে না**; Infix-এ লাগে।

### Operator Precedence ও Associativity

| Precedence (উচ্চ → নিম্ন) | Operator       | Associativity    |
| ------------------------- | -------------- | ---------------- |
| 1 (সর্বোচ্চ)              | `^` (Exponent) | **Right → Left** |
| 2                         | `*`, `/`, `%`  | Left → Right     |
| 3                         | `+`, `-`       | Left → Right     |

💡 **BODMAS-এর মতো:** আগে `^`, তারপর `* /`, শেষে `+ -`।

## 4.5 Infix → Postfix (Stack দিয়ে)

**Algorithm:**

```mermaid
flowchart TD
  A["Infix expression বাম থেকে ডানে scan করো"] --> B{"Symbol কী?"}
  B -->|Operand| C["সরাসরি Output-এ যোগ করো"]
  B -->|"( "| D["Stack-এ push করো"]
  B -->|") "| E["'(' না পাওয়া পর্যন্ত pop করে Output-এ দাও, '(' ফেলে দাও"]
  B -->|Operator| F["Top-এর precedence >= বর্তমানের হলে pop করে Output-এ দাও (^ এর জন্য শুধু > হলে), তারপর push"]
  C --> G["শেষে Stack-এর সব pop করে Output-এ দাও"]
  D --> G
  E --> G
  F --> G
```

**নিয়ম:** Left-associative operator-এর জন্য `precedence(top) >= precedence(current)` হলে pop; **`^` (Right-assoc)**-এর জন্য শুধু `>` হলে pop।

### Example 1: `(A+B)*C-D/E`

| Symbol | Stack                        | Output          |
| ------ | ---------------------------- | --------------- |
| `(`    | `(`                          |                 |
| `A`    | `(`                          | `A`             |
| `+`    | `( +`                        | `A`             |
| `B`    | `( +`                        | `A B`           |
| `)`    | (খালি)                       | `A B +`         |
| `*`    | `*`                          | `A B +`         |
| `C`    | `*`                          | `A B + C`       |
| `-`    | `-` (আগে `*` pop)            | `A B + C *`     |
| `D`    | `-`                          | `A B + C * D`   |
| `/`    | `- /` (`/` উচ্চতর, তাই push) | `A B + C * D`   |
| `E`    | `- /`                        | `A B + C * D E` |
| শেষ    | pop all                      | **`AB+C*DE/-`** |

### আরও উদাহরণ

| Infix         | Postfix   | Prefix    |
| ------------- | --------- | --------- |
| `A+B*C`       | `ABC*+`   | `+A*BC`   |
| `A+B*C-D`     | `ABC*+D-` | `-+A*BCD` |
| `(A+B)*C`     | `AB+C*`   | `*+ABC`   |
| `(A-B)/(C+D)` | `AB-CD+/` | `/-AB+CD` |
| `A^B^C`       | `ABC^^`   | `^A^BC`   |

## 4.6 Infix → Prefix

**পদ্ধতি:** (১) Infix **reverse** করো এবং `(` ↔ `)` অদলবদল করো → (২) Postfix-এ রূপান্তর → (৩) ফলাফল **reverse** করো।

**উদাহরণ:** `A+B*C`

```
Reverse      : C*B+A
Postfix      : CB*A+
Reverse করে  : +A*BC   ✔ (Prefix)
```

⚠️ **সতর্কতা:** `^` থাকলে এই পদ্ধতিতে associativity-র নিয়ম উল্টে যায় (reverse-এর কারণে); তাই `^` থাকলে সরাসরি expression tree/পদ্ধতিগত বিশ্লেষণ করাই নিরাপদ।

## 4.7 Postfix Evaluation

**নিয়ম:** বাম → ডান scan। Operand হলে **push**; Operator হলে **দুটি pop** করে হিসাব, ফলাফল **push**।

> 🔴 **প্রথম pop = ডান operand (B)**, **দ্বিতীয় pop = বাম operand (A)**। হিসাব হবে `A op B`।

**Example:** `5 3 + 8 2 - *`

| Symbol | Action   | Stack (নিচ → উপর) |
| ------ | -------- | ----------------- |
| 5      | push     | 5                 |
| 3      | push     | 5, 3              |
| +      | 5+3 = 8  | 8                 |
| 8      | push     | 8, 8              |
| 2      | push     | 8, 8, 2           |
| −      | 8−2 = 6  | 8, 6              |
| \*     | 8×6 = 48 | **48**            |

**আরও অনুশীলন (যাচাইকৃত):**

| Postfix             | ফলাফল                              |
| ------------------- | ---------------------------------- |
| `6 2 / 3 - 4 2 * +` | (6/2)=3, 3−3=0, 4×2=8, 0+8 = **8** |
| `2 3 1 * + 9 -`     | 3×1=3, 2+3=5, 5−9 = **−4**         |

## 4.8 Prefix Evaluation

**নিয়ম:** **ডান → বাম** scan। Operator পেলে **প্রথম pop = বাম operand**, **দ্বিতীয় pop = ডান operand** (Postfix-এর উল্টো)।

**Example:** `+ * 2 3 4` → `(2*3)+4 = 10`

**Example:** `- * + 4 3 2 5` → `((4+3)*2) − 5 = 9`

## 4.9 গুরুত্বপূর্ণ Formula ও তথ্য

```
Binary operator-সহ expression: Operand সংখ্যা = Operator সংখ্যা + 1

Stack Permutation: n টি element (1,2,...,n ক্রমে push) থেকে সম্ভাব্য
ভিন্ন pop sequence = Catalan Number = (1/(n+1)) × C(2n, n)
n = 3 → 5   (3! = 6, তবে 3 1 2 সম্ভব নয়)
n = 4 → 14
```

## 4.10 🔴 Common Confusions & Exam Traps

- 🔴 **Postfix ≠ Prefix-এর reverse** (সাধারণভাবে)। উদাহরণ: `A−B`-এর Prefix `−AB`, Postfix `AB−`; Prefix-কে reverse করলে `BA−` হয় যা ভিন্ন।
- 🔴 Postfix evaluation-এ **প্রথম pop = ডান operand**। উল্টো করলে `a−b`, `a/b` ভুল হবে।
- 🔴 Prefix evaluation scan হয় **ডান → বাম**।
- 🔴 **`^` Right-associative:** `A^B^C = A^(B^C)`।
- 🔴 **Recursion-এর জন্য Stack**, **BFS-এর জন্য Queue**, **DFS-এর জন্য Stack**।
- 🔴 Empty stack-এ pop = **Underflow**, full stack-এ push = **Overflow**।
- 🏦 **ব্যাংকিং প্রেক্ষাপট:** Software-এ **Undo/Redo**, নেস্টেড function call এবং expression/formula parsing (যেমন spreadsheet বা interest calculator) Stack ব্যবহার করে।

---

# 5. Queue

## 5.1 Definition

> **Queue:** _A linear data structure that follows the FIFO (First In, First Out) principle; insertion at the **rear** and deletion at the **front**._

**উদাহরণ:** ব্যাংকের টোকেন লাইন, টিকিট কাউন্টারের সারি।

| Operation      | কাজ              | Complexity |
| -------------- | ---------------- | ---------- |
| **Enqueue**    | Rear-এ যোগ       | O(1)       |
| **Dequeue**    | Front থেকে সরানো | O(1)       |
| **Front/Peek** | Front দেখা       | O(1)       |

## 5.2 Simple (Linear) Queue ও তার সমস্যা

```
Index :  0    1    2    3    4
        [  ][  ][ 30][ 40][ 50]
                  ↑front      ↑rear (= MAX−1)
```

Dequeue করার পর সামনের ঘর খালি হলেও `rear == MAX−1` হওয়ায় নতুন element ঢোকানো যায় না। একে **False Overflow** (Memory wastage) বলে। **সমাধান: Circular Queue।**

## 5.3 Circular Queue

শেষ ঘর প্রথম ঘরের সাথে যুক্ত থাকে (logically বৃত্ত)।

```c
rear  = (rear + 1)  % MAX;    // Enqueue-এর সময়
front = (front + 1) % MAX;    // Dequeue-এর সময়
```

| Condition | সূত্র                                                       |
| --------- | ----------------------------------------------------------- |
| **Full**  | `(rear + 1) % MAX == front`                                 |
| **Empty** | `front == -1` (বা `front == rear`, implementation অনুযায়ী) |

⚠️ **মতভেদ (Implementation-ভেদে):** "একটি ঘর খালি রেখে" implement করলে **সর্বোচ্চ MAX − 1** টি element ধারণ করে এবং Empty হলো `front == rear`। আবার `count` variable বা `front = -1` পদ্ধতিতে **MAX** টি element রাখা যায়। **পরীক্ষায় প্রশ্নে যে পদ্ধতি দেওয়া থাকে সেটি অনুসরণ করো; না থাকলে Full = `(rear+1)%MAX == front` ধরো।**

## 5.4 Deque (Double-Ended Queue)

দুই প্রান্ত (front ও rear) থেকেই insert ও delete করা যায়। একই Deque **Stack ও Queue উভয়ের** কাজ করতে পারে।

| প্রকার                      | নিয়ম                                                        |
| --------------------------- | ------------------------------------------------------------ |
| **Input-Restricted Deque**  | Insertion **এক প্রান্তে** (rear), Deletion **দুই প্রান্তে**  |
| **Output-Restricted Deque** | Deletion **এক প্রান্তে** (front), Insertion **দুই প্রান্তে** |

💡 **Trick:** "Input restricted" = ইনপুট (insert) সীমিত, আউটপুট (delete) মুক্ত।

## 5.5 Priority Queue

প্রতিটি element-এর একটি **priority** থাকে; **সর্বোচ্চ priority** আগে service পায়।

⚠️ **একই priority হলে:** সাধারণ পাঠ্যবইয়ে FIFO ধরা হয়, তবে **Heap-ভিত্তিক implementation-এ এই order নিশ্চিত থাকে না**।

| Implementation                 | Insert       | Delete (highest) | Peek |
| ------------------------------ | ------------ | ---------------- | ---- |
| Unsorted Array/List            | O(1)         | O(n)             | O(n) |
| Sorted Array/List              | O(n)         | O(1)             | O(1) |
| **Binary Heap (সবচেয়ে ভালো)** | **O(log n)** | **O(log n)**     | O(1) |

**Application:** CPU Scheduling (Priority), **Dijkstra**, **Prim**, **Huffman Coding**, Event simulation, Network packet priority।

## 5.6 Queue-এর অন্যান্য Application

- CPU scheduling (**FCFS, Round Robin**), Printer spooling
- **BFS** (Breadth First Search)
- Keyboard/IO Buffer, Router-এ packet queue
- 🏦 **ব্যাংকিং:** ব্যাংকের Token system এবং Payment system-এ অপেক্ষমাণ লেনদেন সারিবদ্ধ রাখার সাধারণ ধারণা (সিস্টেমভেদে বিস্তারিত ভিন্ন, নির্দিষ্ট বাংলাদেশি সিস্টেমের Queue-ব্যবস্থা সম্পর্কে **নিশ্চিত নই**)।

## 5.7 Stack বনাম Queue

| বিষয়       | **Stack**                        | **Queue**               |
| ----------- | -------------------------------- | ----------------------- |
| নীতি        | LIFO                             | FIFO                    |
| Insert      | Top-এ (Push)                     | Rear-এ (Enqueue)        |
| Delete      | Top থেকে (Pop)                   | Front থেকে (Dequeue)    |
| Pointer     | একটি (top)                       | দুটি (front, rear)      |
| Application | Recursion, DFS, Undo, Expression | BFS, Scheduling, Buffer |

## 5.8 🔴 Common Confusions & Exam Traps

- 🔴 **BFS = Queue**, **DFS = Stack**। উল্টো করে প্রশ্ন আসে।
- 🔴 **Round Robin scheduling = Circular Queue**।
- 🔴 Circular Queue-র সূত্রে **`% MAX`** আছে; Simple Queue-তে নেই।
- 🔴 **Deque** দিয়ে Stack ও Queue দুটোই বানানো যায়।
- 🔴 **Priority Queue** আসলে FIFO নয়; এর best implementation **Heap**।
- 🔴 Queue-র দুটি প্রান্ত (front, rear) আলাদা; Stack-এর এক প্রান্ত।

---

# 6. Important MCQs

> **Difficulty:** 🟢 Easy (6টি) | 🟡 Medium (8টি) | 🔴 Tricky (6টি)
> **উত্তর বণ্টন:** ক = 5, খ = 5, গ = 5, ঘ = 5

### Q1. 🟢 নিচের কোনটি Non-linear data structure?

ক) Stack খ) Queue গ) Tree ঘ) Array

**✅ উত্তর: গ) Tree**
**ব্যাখ্যা:** Tree hierarchical, তাই Non-linear। ক, খ, ঘ সবই Linear।

---

### Q2. 🟢 Stack কোন নীতি অনুসরণ করে?

ক) FIFO খ) LIFO গ) LILO ঘ) Random Access

**✅ উত্তর: খ) LIFO**
**ব্যাখ্যা:** শেষে ঢোকানো element আগে বের হয়। FIFO হলো Queue-র নীতি; LILO এখানে প্রযোজ্য নয়; Random access Array-র বৈশিষ্ট্য।

---

### Q3. 🟢 Queue-তে নতুন element কোথায় যোগ করা হয়?

ক) Front খ) Middle গ) Top ঘ) Rear

**✅ উত্তর: ঘ) Rear**
**ব্যাখ্যা:** Enqueue = Rear-এ, Dequeue = Front থেকে। Top হলো Stack-এর পরিভাষা।

---

### Q4. 🟢 Array-র ith element access করার time complexity কত?

ক) O(1) খ) O(log n) গ) O(n) ঘ) O(n²)

**✅ উত্তর: ক) O(1)**
**ব্যাখ্যা:** Index দিয়ে সরাসরি address হিসাব করা যায় (Random access)। O(n) হলো Linked List-এ।

---

### Q5. 🟢 Abstract Data Type (ADT) কী?

ক) একটি programming language
খ) Memory-তে data রাখার hardware
গ) Data ও তার operation-এর model, implementation-নিরপেক্ষ
ঘ) একটি sorting technique

**✅ উত্তর: গ)**
**ব্যাখ্যা:** ADT বলে "কী করা যাবে", "কীভাবে" নয়। ক, খ, ঘ সম্পূর্ণ ভিন্ন ধারণা।

---

### Q6. 🟡 `A+B*C-D`-এর Postfix কোনটি?

ক) `ABC*+D-` খ) `AB+C*D-` গ) `ABCD*+-` ঘ) `ABC+*D-`

**✅ উত্তর: ক) `ABC*+D-`**
**ব্যাখ্যা:** `*` আগে: `BC*`, তারপর `A+` → `ABC*+`, শেষে `−D`। খ-তে `+` আগে করা হয়েছে (ভুল precedence); গ ও ঘ ভিন্ন expression-এর ফল।

---

### Q7. 🟡 Postfix expression `5 3 + 8 2 - *`-এর মান কত?

ক) 40 খ) 36 গ) 42 ঘ) 48

**✅ উত্তর: ঘ) 48**
**ব্যাখ্যা:** (5+3) = 8; (8−2) = 6; 8×6 = 48। অন্য মানগুলো হিসাবের ভুল ফল।

---

### Q8. 🟡 `A[10][5]` (0-based), Row-major, Base = 1000, w = 4 হলে `A[3][2]`-এর address?

ক) 1092 খ) 1068 গ) 1060 ঘ) 1072

**✅ উত্তর: খ) 1068**
**ব্যাখ্যা:** 1000 + 4 × (5×3 + 2) = 1000 + 68 = 1068। **1092** হলো Column-major-এর উত্তর (ফাঁদ)।

---

### Q9. 🟡 Circular Queue-তে rear এক ঘর এগোনোর সঠিক সূত্র কোনটি?

ক) `rear = (rear + 1) % MAX` খ) `rear = rear + 1`
গ) `rear = (rear − 1) % MAX` ঘ) `rear = rear % MAX + 2`

**✅ উত্তর: ক)**
**ব্যাখ্যা:** Modulo ব্যবহার করে শেষ ঘর থেকে প্রথম ঘরে ফেরা হয়। খ-তে wrap হয় না; গ উল্টো দিকে যায়; ঘ ঘর লাফ দেয়।

---

### Q10. 🟡 Singly Linked List-এর **শেষ node delete** করার time complexity (tail pointer থাকলেও)?

ক) O(1) খ) O(log n) গ) O(n) ঘ) O(n²)

**✅ উত্তর: গ) O(n)**
**ব্যাখ্যা:** শেষের আগের node-এর `next` NULL করতে হয়, যা পেতে traverse করতে হয়। Tail pointer এতে সাহায্য করে না।

---

### Q11. 🔴 1, 2, 3 এই ক্রমে push করা হলো (মাঝে pop করা যায়)। কয়টি ভিন্ন pop sequence সম্ভব?

ক) 3 খ) 5 গ) 6 ঘ) 4

**✅ উত্তর: খ) 5**
**ব্যাখ্যা:** Catalan(3) = (1/4) × C(6,3) = 5। 3! = 6 হলেও `3 1 2` সম্ভব নয়, তাই গ ভুল।

---

### Q12. 🔴 কোন উক্তিটি সঠিক?

ক) Postfix সবসময় Prefix-এর হুবহু reverse
খ) Prefix expression বাম থেকে ডানে scan করে evaluate করা হয়
গ) Postfix expression-এ parentheses আবশ্যক
ঘ) Prefix ও Postfix-এ parentheses প্রয়োজন হয় না

**✅ উত্তর: ঘ)**
**ব্যাখ্যা:** Evaluation order নিজেই notation-এ নির্ধারিত। ক ভুল (`A−B`: Prefix `−AB`, Postfix `AB−`)। খ ভুল, Prefix scan হয় ডান → বাম। গ ভুল, Postfix-এ parentheses লাগে না।

---

### Q13. 🟡 Round Robin scheduling ও Josephus problem-এর জন্য কোন structure সবচেয়ে উপযুক্ত?

ক) Circular Linked List খ) Stack গ) BST ঘ) Heap

**✅ উত্তর: ক) Circular Linked List**
**ব্যাখ্যা:** শেষ node প্রথম node-এ ফিরে যায়, তাই বারবার ঘুরে আসা সহজ। Stack (LIFO) ও BST/Heap এই ঘূর্ণন-কাজের জন্য নয়।

---

### Q14. 🟢 খালি Stack-এ pop করলে কী ঘটে?

ক) Overflow খ) Deadlock গ) Underflow ঘ) Dangling pointer

**✅ উত্তর: গ) Underflow**
**ব্যাখ্যা:** Overflow হয় ভর্তি stack-এ push করলে। Deadlock ও Dangling pointer ভিন্ন ধারণা।

---

### Q15. 🟡 BFS (Breadth First Search)-এ কোন data structure ব্যবহার হয়?

ক) Stack খ) Queue গ) Tree ঘ) Heap

**✅ উত্তর: খ) Queue**
**ব্যাখ্যা:** Level-by-level ঘোরার জন্য FIFO দরকার। Stack ব্যবহার করে DFS।

---

### Q16. 🔴 `A[-5..5]` array, Base address (A[−5]-এর) = 500, w = 2। `A[2]`-এর address?

ক) 504 খ) 510 গ) 512 ঘ) 514

**✅ উত্তর: ঘ) 514**
**ব্যাখ্যা:** 500 + 2 × (2 − (−5)) = 500 + 2 × 7 = 514। ফাঁদ: LB = 0 ধরে নিলে 504 আসে (ভুল)।

---

### Q17. 🔴 Prefix expression `- * + 4 3 2 5`-এর মান কত?

ক) 9 খ) 14 গ) 5 ঘ) 19

**✅ উত্তর: ক) 9**
**ব্যাখ্যা:** ((4+3) × 2) − 5 = 14 − 5 = 9। 14 হলো মাঝের ধাপের ফল, শেষ নয়।

---

### Q18. 🟡 Priority Queue-র সেরা implementation কোনটি (insert ও delete উভয়ই O(log n))?

ক) Unsorted Array খ) Sorted Array গ) Binary Heap ঘ) Stack

**✅ উত্তর: গ) Binary Heap**
**ব্যাখ্যা:** Unsorted-এ delete O(n); Sorted-এ insert O(n); Stack priority বোঝে না।

---

### Q19. 🔴 Input-Restricted Deque বলতে কী বোঝায়?

ক) Insertion দুই প্রান্তে, Deletion এক প্রান্তে
খ) Insertion এক প্রান্তে, Deletion দুই প্রান্তে
গ) Insertion ও Deletion শুধু এক প্রান্তে
ঘ) কোনো প্রান্তেই operation করা যায় না

**✅ উত্তর: খ)**
**ব্যাখ্যা:** Input (insert) সীমিত, Output (delete) মুক্ত। ক হলো Output-Restricted Deque। গ হলো সাধারণ Stack-এর আচরণ।

---

### Q20. 🔴 কোন programming language-এ Array সাধারণত **Column-major** order-এ store হয়?

ক) C খ) Java গ) Python (NumPy default) ঘ) Fortran

**✅ উত্তর: ঘ) Fortran**
**ব্যাখ্যা:** Fortran (ও MATLAB, R) Column-major। C, Java ও NumPy-এর default Row-major।

---

# 7. Quick Revision & Memory Tricks

## ⚡ এক লাইনের পার্থক্য

| তুলনা                          | এক লাইনে                                                                            |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| Array বনাম Linked List         | Array = **O(1) access**, Linked List = **O(1) insert/delete** (position জানা থাকলে) |
| Singly বনাম Doubly             | Doubly-তে `prev` আছে, তাই **পেছনে যাওয়া ও given node delete সহজ**                  |
| Stack বনাম Queue               | **LIFO** বনাম **FIFO**                                                              |
| Prefix বনাম Postfix evaluation | Prefix **ডান → বাম**, Postfix **বাম → ডান**                                         |
| Simple বনাম Circular Queue     | Circular-এ **`% MAX`** আছে, False Overflow নেই                                      |
| Row-major বনাম Column-major    | **C = Row**, **Fortran = Column**                                                   |

## 📌 মনে রাখার তালিকা

- **Array:** Contiguous, static, **access O(1)**, insert/delete **O(n)**
- **Address:** `Base + w × (k − LB)`; 2D Row-major: `Base + w × (n×i + j)`
- **Stack:** LIFO, push/pop **O(1)**; Applications = **Recursion, DFS, Undo, Parenthesis, Expression**
- **Queue:** FIFO; Applications = **BFS, Scheduling, Buffer, Spooling**
- **Operands = Operators + 1**
- **Stack permutation = Catalan number** (n=3 → 5, n=4 → 14)
- **Circular List:** Round Robin, Josephus
- **Priority Queue best = Heap** (insert/delete O(log n))

## 💡 Mnemonics

- **"Stack = থালা, Queue = লাইন"**: থালার শেষটা আগে তোলা, লাইনের প্রথম জন আগে যায়।
- **"Pre = আগে, Post = পরে"**: Operator Operand-এর আগে বা পরে।
- **"Postfix-এ আগে Right (B), পরে Left (A)"**: প্রথম pop ডান operand।
- **"Input-Restricted = ইনপুটে তালা"**: ঢোকানো সীমিত, বের করা দুই দিকে।
- **"Fortran = Column"**: **F** for **F**ull **C**olumn (Fortran Column-major)।

---

**➡️ পরবর্তী:** Part 2 (Tree, Graph, Hashing)। _"Part 2"_ লিখলে শুরু করব।
