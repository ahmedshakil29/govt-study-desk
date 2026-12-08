# ch02-Programming — Part 2

## Programming (Structured and Object-Oriented) — Part 2

**Functions, Recursion, Arrays, Strings, Pointers, Structure, Union, Enum, Typedef**

> **ধরে নেওয়া হয়েছে:** `char = 1`, `int = 4`, `float = 4`, `double = 8`, pointer = **8 bytes** (64-bit system)।

---

## 1. Functions

### 1.1 Definition

**Function:** _A self-contained block of code that performs a specific task._
অর্থাৎ নির্দিষ্ট কাজের জন্য আলাদা code block, যা বারবার ব্যবহার করা যায়।

**সুবিধা:** Reusability, modularity, সহজ debugging।

### 1.2 তিনটি অংশ

```c
int add(int, int);              // Declaration (Prototype)

int main(void) {
    int s = add(3, 4);          // Call; 3, 4 = actual arguments
    return 0;
}

int add(int a, int b) {         // Definition; a, b = formal parameters
    return a + b;
}
```

| Declaration                             | Definition         |
| --------------------------------------- | ------------------ |
| নাম, return type, parameter type জানায় | Function body থাকে |
| একাধিকবার দেওয়া যায়                   | **একবারই**         |
| শেষে `;`                                | `{ }` block        |

| Actual argument         | Formal parameter       |
| ----------------------- | ---------------------- |
| Call-এর সময় দেওয়া মান | Definition-এর variable |

### 1.3 Types

- **Library function:** `printf()`, `strlen()`, `sqrt()`
- **User-defined function:** programmer-এর লেখা

### 1.4 মনে রাখার নিয়ম

- C-তে **function overloading নেই**।
- C-তে function-এর ভেতরে function **define** করা যায় না (standard C)।
- `return` একটি মানই ফেরাতে পারে। একাধিক ফলের জন্য pointer বা structure ব্যবহার হয়।
- `void f(void)` মানে কোনো argument নেই। C17 পর্যন্ত `void f()` মানে parameter **অনির্দিষ্ট**।

---

## 2. Call by Value vs Call by Reference ⭐

### 2.1 Call by Value

```c
void swap(int a, int b) { int t = a; a = b; b = t; }
// x = 1, y = 2; swap(x, y);  →  x = 1, y = 2 (বদলায় না)
```

### 2.2 Address পাঠানো (C-তে "call by reference")

```c
void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }
// swap(&x, &y);  →  x = 2, y = 1
```

### 2.3 C++ Reference

```cpp
void swap(int &a, int &b) { int t = a; a = b; b = t; }
// swap(x, y);  →  x = 2, y = 1
```

| বিষয়             | Call by Value  | Call by Reference                 |
| ----------------- | -------------- | --------------------------------- |
| কী যায়           | মানের **copy** | আসল variable-এর reference/address |
| Original পরিবর্তন | **হয় না**     | **হয়**                           |
| Memory            | আলাদা copy     | বড় data-তে copy লাগে না          |
| নিরাপত্তা         | বেশি           | কম                                |

⚠️ **মতভেদ:** অনেক বইয়ে pointer পাঠানোকে C-র "call by reference" বলা হয়। কঠোরভাবে **C-তে শুধু call by value**; pointer-এর **মান (address)** copy হয়। MCQ-তে "Does C support true call by reference?" জিজ্ঞেস করলে **No**; "swap করতে কোন পদ্ধতি?" জিজ্ঞেস করলে **call by reference (pointer দিয়ে)**।

```c
void f(int *p) { int y = 20; p = &y; }   // শুধু local copy p বদলায়
// int x = 10; f(&x);  →  x = 10
```

---

## 3. Recursion

### 3.1 Definition

**Recursion:** _A technique in which a function calls itself, directly or indirectly._

দুটি অংশ আবশ্যক:

1. **Base case:** থামার শর্ত
2. **Recursive case:** ছোট সমস্যার জন্য নিজেকে call

Base case না থাকলে সাধারণত **stack overflow** হয়।

### 3.2 Types

| Type              | অর্থ                              |
| ----------------- | --------------------------------- |
| Direct            | `f()` → `f()`                     |
| Indirect (Mutual) | `f()` → `g()` → `f()`             |
| **Tail**          | Recursive call-ই শেষ কাজ          |
| Head              | আগে recursive call, পরে অন্য কাজ  |
| Tree              | একাধিক recursive call (Fibonacci) |

### 3.3 Factorial Trace

```c
int fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }
```

```text
fact(4) = 4 * fact(3)
fact(3) = 3 * fact(2)
fact(2) = 2 * fact(1)
fact(1) = 1                 ← base case
ফেরার পথে: 2 → 6 → 24
```

### 3.4 Print-এর অবস্থান ⭐

```c
void f(int n) { if (n == 0) return; printf("%d", n); f(n - 1); }  // f(3): 321
void g(int n) { if (n == 0) return; g(n - 1); printf("%d", n); }  // g(3): 123
void h(int n) { if (n == 0) return; printf("%d", n); h(n - 1);
                printf("%d", n); }                                 // h(3): 321123
```

### 3.5 Fibonacci

```c
int fib(int n) { return n < 2 ? n : fib(n-1) + fib(n-2); }
```

`fib(0..7) = 0, 1, 1, 2, 3, 5, 8, 13`

```text
fib(4)
├── fib(3)
│   ├── fib(2) ── fib(1), fib(0)
│   └── fib(1)
└── fib(2) ── fib(1), fib(0)
মোট call = 9
```

```text
Total calls C(n) = C(n-1) + C(n-2) + 1,  C(0) = C(1) = 1
C(2)=3, C(3)=5, C(4)=9, C(5)=15
```

### 3.6 GCD ও Tower of Hanoi

```c
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }
// gcd(48,18) → gcd(18,12) → gcd(12,6) → gcd(6,0) = 6
```

```text
Tower of Hanoi minimum moves = 2^n - 1
```

### 3.7 Recursion vs Iteration

| বিষয়          | Recursion                          | Iteration          |
| -------------- | ---------------------------------- | ------------------ |
| ভিত্তি         | Function call                      | Loop               |
| Memory         | বেশি (**stack frame**)             | কম                 |
| গতি            | সাধারণত ধীর                        | দ্রুত              |
| অসীম হলে       | Stack overflow                     | চলতেই থাকে         |
| ব্যবহার        | Tree traversal, divide and conquer | সাধারণ পুনরাবৃত্তি |
| Data structure | **Stack** (implicit)               |                    |

---

## 4. Arrays

### 4.1 Definition

**Array:** _A collection of elements of the same data type stored in contiguous memory locations._

- Index **0** থেকে শুরু। `int a[5]` → `a[0]` থেকে `a[4]`।
- C **bounds checking করে না**; `a[5]` access করা **undefined behavior**।
- Random access **O(1)**।
- Size সাধারণত স্থির।

### 4.2 Initialization

```c
int a[5] = {1, 2};       // {1, 2, 0, 0, 0}
int b[]  = {1, 2, 3};    // size 3
int c[100] = {0};        // সব 0
int d[5];                // local হলে garbage
```

### 4.3 Address Calculation ⭐

**1D:**

```text
Address(A[i]) = Base + (i - LB) × W
```

**2D** (M row, N column; LBr, LBc = lower bound):

```text
Row Major    : Base + W × [ N × (i - LBr) + (j - LBc) ]
Column Major : Base + W × [ M × (j - LBc) + (i - LBr) ]
```

**উদাহরণ:** `A[10][20]`, Base = 1000, W = 4, index 0 থেকে। `A[3][5]` = ?

```text
Row Major    : 1000 + 4 × (20×3 + 5) = 1000 + 4 × 65 = 1260
Column Major : 1000 + 4 × (10×5 + 3) = 1000 + 4 × 53 = 1212
```

- **C/C++** row-major; **FORTRAN** column-major।

### 4.4 2D Array

```c
int m[2][3] = { {1,2,3}, {4,5,6} };
// Memory: 1 2 3 4 5 6
```

Function parameter-এ প্রথম dimension বাদ দেওয়া যায়, বাকিগুলো দিতে হয়: `void f(int m[][3])`।

### 4.5 Array ও Function

```c
void f(int a[]) { printf("%zu", sizeof(a)); }   // pointer size (8)
int x[10];       // main-এ sizeof(x) = 40
```

Function-এ array পাঠালে তা **pointer-এ decay** করে, তাই function-এর ভেতরে পরিবর্তন original-এ পড়ে।

```text
Array length = sizeof(a) / sizeof(a[0])     (শুধু যেখানে a আসল array)
```

---

## 5. Strings

### 5.1 Definition

**String:** _An array of characters terminated by the null character `'\0'`._

```c
char s[] = "BANK";   // sizeof = 5, strlen = 4
```

```text
| B | A | N | K | \0 |
  0   1   2   3   4
```

### 5.2 `char[]` vs `char *`

```c
char a[] = "hello";    // modifiable copy
char *p  = "hello";    // string literal-এর দিকে pointer
a[0] = 'H';            // ✅
p[0] = 'H';            // ❌ undefined behavior
p = "world";           // ✅
a = "world";           // ❌ compile error
```

### 5.3 `<string.h>` Functions ⭐

| Function           | কাজ                                                | Return                                 |
| ------------------ | -------------------------------------------------- | -------------------------------------- |
| `strlen(s)`        | Length (`\0` বাদে)                                 | `size_t`                               |
| `strcpy(d, s)`     | s → d copy                                         | d                                      |
| `strncpy(d, s, n)` | সর্বোচ্চ n character copy; `\0` **নাও থাকতে পারে** | d                                      |
| `strcat(d, s)`     | d-র শেষে s জোড়া                                   | d                                      |
| `strcmp(a, b)`     | Lexicographic তুলনা                                | **0** সমান, **<0** a ছোট, **>0** a বড় |
| `strncmp(a, b, n)` | প্রথম n character তুলনা                            | ঐ                                      |
| `strchr(s, c)`     | প্রথম c খোঁজে                                      | pointer / NULL                         |
| `strstr(s, t)`     | substring খোঁজে                                    | pointer / NULL                         |
| `strtok(s, d)`     | token-এ ভাগ করে                                    | pointer / NULL                         |

- `strrev()`, `strupr()`, `strlwr()` **standard C নয়** (কিছু compiler-এর extension)।
- `strcmp` সবসময় ঠিক -1/1 দেয় না; শুধু **চিহ্ন** নিশ্চিত।
- `toupper()`, `tolower()` আছে `<ctype.h>`-এ।

### 5.4 Input

| Function             | বৈশিষ্ট্য                              |
| -------------------- | -------------------------------------- |
| `scanf("%s", s)`     | **Whitespace**-এ থামে                  |
| `fgets(s, n, stdin)` | Space সহ পড়ে, নিরাপদ, `\n` রাখতে পারে |
| `gets(s)`            | Buffer overflow ঝুঁকি; **C11-এ বাদ**   |

`==` দিয়ে string তুলনা করলে **address** তুলনা হয়; content-এর জন্য `strcmp`।

---

## 6. Pointers

### 6.1 Definition

**Pointer:** _A variable that stores the memory address of another variable._

```c
int x = 10;
int *p = &x;
*p = 20;          // x = 20
```

| Operator | অর্থ                               |
| -------- | ---------------------------------- |
| `&`      | **Address-of**                     |
| `*`      | **Dereference** (value at address) |

```text
   p                x
[ 1000 ] ──────▶ [ 20 ]
 addr 2000        addr 1000
```

- একই system-এ object pointer-এর size সাধারণত সমান (32-bit: 4, 64-bit: 8), pointed type যাই হোক।
- `int *a, b;` → `a` pointer, **`b` শুধু int**।

### 6.2 Pointer Types ⭐

| Type                 | অর্থ                                             |
| -------------------- | ------------------------------------------------ |
| **NULL pointer**     | কোথাও point করে না                               |
| **Wild pointer**     | Initialize করা হয়নি                             |
| **Dangling pointer** | Freed বা lifetime শেষ হওয়া memory-কে point করে  |
| **Void pointer**     | Generic; type cast ছাড়া dereference করা যায় না |
| Function pointer     | Function-এর address রাখে                         |

### 6.3 Pointer Arithmetic

```text
p + n  →  address + n × sizeof(*p)
q - p  →  দুই address-এর মাঝে element সংখ্যা
```

ধরা যাক `int *p` = 1000 → `p + 3` = **1012**। `char *c` = 1000 → `c + 3` = **1003**।

| অনুমোদিত ✅                          | অনুমোদিত নয় ❌       |
| ------------------------------------ | --------------------- |
| pointer ± integer                    | pointer + pointer     |
| pointer - pointer (একই array)        | pointer × / % integer |
| `++`, `--`                           |                       |
| তুলনা (একই array), NULL-এর সাথে `==` |                       |

### 6.4 `*p++` পরিবারের পার্থক্য ⭐

```c
int a[] = {10, 20, 30};
int *p = a;
```

প্রতিটি আলাদাভাবে (p শুরুতে `a`):

| Expression | ফল  | পরে p | পরে array  |
| ---------- | --- | ----- | ---------- |
| `*p++`     | 10  | `a+1` | অপরিবর্তিত |
| `(*p)++`   | 10  | `a`   | a[0] = 11  |
| `*++p`     | 20  | `a+1` | অপরিবর্তিত |
| `++*p`     | 11  | `a`   | a[0] = 11  |

### 6.5 Array ও Pointer সম্পর্ক

```text
a[i]  ≡ *(a + i)  ≡ *(i + a)  ≡ i[a]
&a[i] ≡ a + i
a[i][j] ≡ *(*(a + i) + j)
```

| Array                         | Pointer                         |
| ----------------------------- | ------------------------------- |
| নাম re-assign করা যায় না     | Re-assign করা যায়              |
| `sizeof` পুরো array-র size    | `sizeof` pointer-এর size        |
| `a++` ❌                      | `p++` ✅                        |
| `&a`-র type: pointer to array | `&p`-র type: pointer to pointer |

```c
int a[5];
// ধরি a = 1000
// a + 1   = 1004   (এক element)
// &a + 1  = 1020   (পুরো array)
```

### 6.6 Pointer to Pointer

```c
int x = 5;
int *p = &x;
int **pp = &p;
**pp = 9;        // x = 9
```

```text
pp ──▶ p ──▶ x
```

### 6.7 জটিল Declaration

| Declaration      | অর্থ                                |
| ---------------- | ----------------------------------- |
| `int *a[10]`     | ১০টি int pointer-এর **array**       |
| `int (*a)[10]`   | ১০ int-এর array-র প্রতি **pointer** |
| `int *f(void)`   | Function যা `int *` return করে      |
| `int (*f)(void)` | Function-এর প্রতি **pointer**       |

### 6.8 `const` ও Pointer

| Declaration           | মান বদলানো | Pointer বদলানো |
| --------------------- | ---------- | -------------- |
| `const int *p`        | ❌         | ✅             |
| `int * const p`       | ✅         | ❌             |
| `const int * const p` | ❌         | ❌             |

---

## 7. Structure

### 7.1 Definition

**Structure:** _A user-defined data type that groups variables of different data types under one name._

```c
struct Account {
    int  no;
    char name[30];
    float balance;
};

struct Account a = {101, "Rahim", 5000.0f};
struct Account *p = &a;
a.balance = 6000;       // object → dot
p->balance = 7000;      // pointer → arrow ; একই অর্থ (*p).balance
```

- `*p.balance` ভুল, কারণ `.`-এর precedence বেশি।
- একই type-এর structure `=` দিয়ে copy করা যায়, কিন্তু `==` দিয়ে তুলনা **করা যায় না**।
- নিজের type-এর **pointer** member রাখা যায় (**self-referential structure**, linked list)।

```c
struct Node { int data; struct Node *next; };
```

### 7.2 Padding ⭐

Alignment-এর জন্য compiler ফাঁকা byte যোগ করে।

```c
struct A { char c; int i; char d; };   // সাধারণত 12
struct B { int i; char c; char d; };   // সাধারণত 8
```

```text
struct A: c(1) pad(3) i(4) d(1) pad(3) = 12
struct B: i(4) c(1) d(1) pad(2)        = 8
```

Structure-এর size সাধারণত member-গুলোর যোগফল **বা তার বেশি**।

---

## 8. Union

**Union:** _A user-defined type in which all members share the same memory location._

```c
union U { char c; int i; double d; };   // sizeof = 8
```

```c
union V { int i; float f; } v;
v.i = 10;
v.f = 2.5f;      // i-র আগের মান আর বৈধভাবে নেই
```

### Structure vs Union ⭐

| বিষয়                  | Structure               | Union                    |
| ---------------------- | ----------------------- | ------------------------ |
| Memory                 | প্রতিটি member-এর আলাদা | সবার **shared**          |
| Size                   | ≥ সব member-এর যোগফল    | ≥ **সবচেয়ে বড়** member |
| একসাথে মান             | সব member               | সাধারণত **একটি**         |
| Initialization (`{ }`) | একাধিক member           | একটি member              |
| ব্যবহার                | Record                  | Memory সাশ্রয়           |

- Union-এর size-ও alignment-এর জন্য বড় হতে পারে: `union { char s[5]; int i; }` → সাধারণত **8**।

---

## 9. Enum

**Enumeration:** _A user-defined type consisting of named integer constants._

```c
enum Day { SAT, SUN, MON };          // 0, 1, 2
enum X { A = 5, B, C = 2, D };       // A=5, B=6, C=2, D=3
```

- Default শুরু **0**, পরেরটি আগের **+1**।
- একাধিক নামের **একই মান** হতে পারে।
- একই scope-এ দুই enum-এ **একই নাম** থাকতে পারে না।
- Enum constant-এ পরে assign করা যায় না।

---

## 10. typedef

**typedef:** _A keyword used to create an alias (new name) for an existing type._

```c
typedef unsigned long ulong;
typedef struct { int x, y; } Point;
Point p1;
```

### typedef vs #define ⭐

| বিষয়          | `typedef`          | `#define`           |
| -------------- | ------------------ | ------------------- |
| প্রক্রিয়া করে | **Compiler**       | **Preprocessor**    |
| কাজ            | শুধু type-এর alias | যেকোনো text replace |
| Scope rule     | মানে               | মানে না             |
| শেষে `;`       | **লাগে**           | লাগে না             |

```c
typedef char * T;     T a, b;    // a, b দুটোই pointer
#define D char *      D c, d;    // c pointer, d শুধু char
```

---

## 11. Common Confusions & Exam Traps ⚠️

| Trap                               | সঠিক তথ্য                                  |
| ---------------------------------- | ------------------------------------------ |
| `sizeof("abc")` vs `strlen("abc")` | 4 vs 3                                     |
| `strlen("ab\0cd")`                 | **2**                                      |
| `strcmp` সমান হলে                  | **0** (অর্থাৎ false!)                      |
| Array নাম = pointer?               | সবক্ষেত্রে নয় (`sizeof`, `&`)             |
| `3[a]`                             | বৈধ, `a[3]`-এর সমান                        |
| `void *` arithmetic                | Standard C-তে অনুমোদিত নয় (GCC extension) |
| Local variable-এর address return   | **Dangling pointer**                       |
| Union size                         | যোগফল নয়, বড় member (+padding)           |
| `enum` default                     | 0 থেকে                                     |
| `typedef` নতুন type বানায়?        | **না**, শুধু alias                         |

---

## 12. Important MCQs

### Q1. 🟢 Easy

Recursion সাধারণত কোন data structure ব্যবহার করে?

- ক) Queue
- খ) Stack
- গ) Tree
- ঘ) Graph

**✅ Correct Answer: খ**
**ব্যাখ্যা:** প্রতিটি call-এর stack frame LIFO ক্রমে ফেরে।
**ভুল কেন:** ক FIFO; গ ও ঘ call management-এ ব্যবহৃত হয় না।

### Q2. 🟢 Easy

`char s[] = "ICT";` হলে `sizeof(s)` = ?

- ক) 3
- খ) 8
- গ) 4
- ঘ) 2

**✅ Correct Answer: গ**
**ব্যাখ্যা:** ৩টি character + `'\0'`।
**ভুল কেন:** ক হলো `strlen`; খ pointer size; ঘ ভুল গণনা।

### Q3. 🟢 Easy

Pointer `p` দিয়ে structure member `x` access করার সঠিক syntax কোনটি?

- ক) `p->x`
- খ) `p.x`
- গ) `*p.x`
- ঘ) `p::x`

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `p->x` ≡ `(*p).x`।
**ভুল কেন:** খ object-এর জন্য; গ precedence ভুল; ঘ C++ scope resolution।

### Q4. 🟢 Easy

`enum C {R, G, B};`-তে `B`-এর মান কত?

- ক) 1
- খ) 3
- গ) 0
- ঘ) 2

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** R=0, G=1, B=2।
**ভুল কেন:** ক হলো G; খ 1 থেকে শুরু ধরলে হয়; গ হলো R।

### Q5. 🟢 Easy

`strcmp(s1, s2)` দুটি string সমান হলে কী return করে?

- ক) 1
- খ) 0
- গ) -1
- ঘ) NULL

**✅ Correct Answer: খ**
**ব্যাখ্যা:** পার্থক্য নেই, তাই 0।
**ভুল কেন:** ক s1 বড় হলে positive; গ s1 ছোট হলে negative; ঘ return type `int`।

### Q6. 🟢 Easy

C-তে array function-এ পাঠালে আসলে কী যায়?

- ক) পুরো array-র copy
- খ) Array-র size
- গ) প্রথম element-এর address
- ঘ) শেষ element-এর মান

**✅ Correct Answer: গ**
**ব্যাখ্যা:** Array pointer-এ decay করে।
**ভুল কেন:** ক copy হয় না; খ size আলাদা পাঠাতে হয়; ঘ অপ্রাসঙ্গিক।

### Q7. 🟡 Medium

`int *p;`, `p = 2000`, `sizeof(int) = 4` হলে `p + 5` = ?

- ক) 2040
- খ) 2005
- গ) 2010
- ঘ) 2020

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `2000 + 5 × 4 = 2020`।
**ভুল কেন:** ক 8-byte type-এর হিসাব; খ char pointer-এর; গ 2-byte int-এর।

### Q8. 🟡 Medium

`A[8][10]`, row-major, base 500, W = 2, index 0 থেকে। `A[4][6]`-এর address?

- ক) 592
- খ) 546
- গ) 576
- ঘ) 596

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `500 + 2 × (10×4 + 6) = 500 + 92 = 592`।
**ভুল কেন:** খ-তে W গুণ হয়নি; গ column সংখ্যা 10-এর বদলে 8 ধরার ফল; ঘ হিসাবের ভুল।

### Q9. 🟡 Medium

```c
void f(int x) { x = x * 2; }
void g(int *x) { *x = *x * 3; }
int main() { int a = 5; f(a); g(&a); printf("%d", a); }
```

- ক) 10
- খ) 30
- গ) 15
- ঘ) 5

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `f` copy বদলায়; `g` আসল `a`-কে 15 করে।
**ভুল কেন:** ক শুধু `f` কার্যকর ধরে; খ দুটোই কার্যকর ধরে; ঘ `g` উপেক্ষা করে।

### Q10. 🟡 Medium

```c
union U { int i; double d; char s[10]; };
```

সাধারণ 64-bit system-এ `sizeof(union U)` = ?

- ক) 22
- খ) 16
- গ) 10
- ঘ) 8

**✅ Correct Answer: খ**
**ব্যাখ্যা:** বড় member 10 byte, alignment 8, তাই 16।
**ভুল কেন:** ক যোগফল (structure ধারণা); গ padding উপেক্ষা; ঘ শুধু double ধরে।

### Q11. 🟡 Medium

`int (*p)[5];` কী ঘোষণা করে?

- ক) ৫টি pointer-এর array
- খ) Function pointer
- গ) Pointer to pointer
- ঘ) ৫টি int-এর array-র প্রতি pointer

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** Bracket-এর কারণে `p` আগে pointer।
**ভুল কেন:** ক হলো `int *p[5]`; খ-তে `()` parameter list লাগে; গ হলো `int **p`।

### Q12. 🟡 Medium

```c
int fun(int n) { if (n == 0) return 0; return n % 10 + fun(n / 10); }
```

`fun(4725)` = ?

- ক) 4725
- খ) 5274
- গ) 18
- ঘ) 4

**✅ Correct Answer: গ**
**ব্যাখ্যা:** Digit যোগ: 5+2+7+4 = 18।
**ভুল কেন:** ক মান বদলায় না ধরা; খ reverse নয়; ঘ হলো digit সংখ্যা।

### Q13. 🟡 Medium

Tower of Hanoi-তে 6টি disk সরাতে minimum move?

- ক) 63
- খ) 64
- গ) 36
- ঘ) 31

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `2^6 - 1 = 63`।
**ভুল কেন:** খ-তে -1 বাদ; গ `n²`; ঘ 5 disk-এর।

### Q14. 🟡 Medium

`const int *p;` ঘোষণার ক্ষেত্রে সঠিক কোনটি?

- ক) `p` পরিবর্তন করা যায় না
- খ) `*p` দিয়ে মান পরিবর্তন করা যায় না
- গ) দুটোই পরিবর্তন করা যায় না
- ঘ) দুটোই পরিবর্তন করা যায়

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Pointed data const।
**ভুল কেন:** ক হলো `int * const p`; গ হলো `const int * const p`; ঘ `const` উপেক্ষা করে।

### Q15. 🔴 Tricky

```c
int a[] = {2, 4, 6, 8};
int *p = a;
int x = *p++;
int y = (*p)++;
printf("%d %d %d", x, y, a[1]);
```

- ক) 2 4 4
- খ) 3 4 5
- গ) 4 5 5
- ঘ) 2 4 5

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `x = 2`, p → a[1]; `y = 4`, তারপর a[1] = 5।
**ভুল কেন:** ক `(*p)++`-এর প্রভাব ভুলে যায়; খ `*p++`-কে মান বাড়ানো ধরে; গ prefix ধরে।

### Q16. 🔴 Tricky

```c
void f(int n) { if (n > 0) { f(n - 1); printf("%d", n); f(n - 1); } }
```

`f(3)`-এর output?

- ক) 321
- খ) 1213121
- গ) 123
- ঘ) 3121121

**✅ Correct Answer: খ**
**ব্যাখ্যা:** `f(1)`=1, `f(2)`=1 2 1, `f(3)`=121 3 121।
**ভুল কেন:** ক ও গ দ্বিতীয় call উপেক্ষা করে; ঘ মাঝের print আগে ধরে।

### Q17. 🔴 Tricky

```c
char *s = "BANGLADESH";
printf("%s", s + 6);
```

- ক) BANGLA
- খ) ADESH
- গ) DESH
- ঘ) H

**✅ Correct Answer: গ**
**ব্যাখ্যা:** Index 0–5 = BANGLA, index 6 থেকে DESH।
**ভুল কেন:** ক প্রথম অংশ; খ index 5 থেকে; ঘ `%s` শেষ পর্যন্ত print করে।

### Q18. 🔴 Tricky

```c
#define PTR int *
typedef int * IPTR;
PTR a, b;
IPTR c, d;
```

কোনটি pointer **নয়**?

- ক) b
- খ) a
- গ) c
- ঘ) d

**✅ Correct Answer: ক**
**ব্যাখ্যা:** Macro replace হয়ে `int * a, b;`, তাই `b` int।
**ভুল কেন:** খ a pointer; গ ও ঘ typedef-এর কারণে দুটোই pointer।

### Q19. 🔴 Tricky

```c
int a[5] = {1, 2, 3, 4, 5};
int *p = (int *)(&a + 1);
printf("%d", *(p - 2));
```

- ক) 1
- খ) 2
- গ) 5
- ঘ) 4

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `&a + 1` array-র পরের অবস্থান; দুই int পিছিয়ে 4।
**ভুল কেন:** ক, খ `&a+1`-কে এক element ধরে করা ভুল হিসাব; গ হলো `*(p-1)`।

### Q20. 🔴 Tricky

`fib(5)` (সাধারণ recursive, `n < 2` base case) হিসাব করতে মোট কতবার `fib` call হয় (প্রথম call সহ)?

- ক) 15
- খ) 9
- গ) 5
- ঘ) 8

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `C(5) = C(4) + C(3) + 1 = 9 + 5 + 1 = 15`।
**ভুল কেন:** খ হলো `fib(4)`-এর call; গ হলো `fib(5)`-এর মান; ঘ অসম্পূর্ণ গণনা।

---

## 13. Quick Revision & Memory Tricks

- **Value = ফটোকপি**, **Reference = আসল দলিল**।
- Recursion = **Base case + Self call + Stack**।
- Print আগে → উল্টো ক্রম (321); print পরে → সোজা (123)।
- Row major: **row × column সংখ্যা**; Column major: **column × row সংখ্যা**।
- `sizeof` = `\0` সহ; `strlen` = `\0` ছাড়া।
- `int *a[10]` = **array of pointers**; `int (*a)[10]` = **pointer to array**।
- `const` যার **বাঁয়ে** সেটি constant (সবার বাঁয়ে থাকলে ডানেরটি)।
- **S**tructure = **S**eparate; **U**nion = **U**nited memory।
- `.` object, `->` pointer।

➡️ **Next: Part 3** (Storage Classes, Dynamic Memory, File Handling, Preprocessor)
