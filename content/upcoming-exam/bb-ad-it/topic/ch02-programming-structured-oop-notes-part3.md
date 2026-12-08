# ch02-Programming — Part 3

## Programming (Structured and Object-Oriented) — Part 3

**Storage Classes, Dynamic Memory Allocation, File Handling, Preprocessor Directives**

---

## 1. Storage Classes

### 1.1 Definition

**Storage Class:** _Defines the scope, lifetime, storage location and linkage of a variable._

| Term         | অর্থ                             |
| ------------ | -------------------------------- |
| **Scope**    | কোথা থেকে নামটি ব্যবহার করা যায় |
| **Lifetime** | কতক্ষণ memory-তে থাকে            |
| **Linkage**  | অন্য file থেকে দেখা যায় কিনা    |

### 1.2 Master Table ⭐

| Storage Class       | Storage                   | Default value | Scope                           | Lifetime          |
| ------------------- | ------------------------- | ------------- | ------------------------------- | ----------------- |
| **auto**            | Memory (stack)            | **Garbage**   | Block                           | Block শেষ পর্যন্ত |
| **register**        | CPU register (**অনুরোধ**) | **Garbage**   | Block                           | Block শেষ পর্যন্ত |
| **static** (local)  | Data/BSS segment          | **0**         | Block                           | **পুরো program**  |
| **static** (global) | Data/BSS segment          | **0**         | File (internal linkage)         | পুরো program      |
| **extern / global** | Data/BSS segment          | **0**         | Program-wide (external linkage) | পুরো program      |

> C standard-এ `_Thread_local` (C11) ও `typedef`-ও syntax অনুযায়ী storage-class specifier। MCQ-তে "C-তে কয়টি storage class?" → উত্তর **4**।

### 1.3 auto

```c
void f() { auto int x = 5; }    // int x = 5; এর সমান
```

- Local variable-এর **default**।
- C++11 থেকে `auto`-র অর্থ **type deduction**; এটি আর storage class নয়।

### 1.4 register

```c
register int i;
```

- দ্রুত access-এর জন্য compiler-কে **hint**; মানা বাধ্যতামূলক নয়।
- C-তে `register` variable-এর **address (`&i`) নেওয়া যায় না**, এমনকি register-এ না রাখা হলেও।
- Global হিসেবে ঘোষণা করা যায় না (standard C)।
- C++17-এ `register` specifier বাদ দেওয়া হয়েছে।

### 1.5 static ⭐

```c
void f() {
    static int c = 0;
    int d = 0;
    c++; d++;
    printf("%d%d ", c, d);
}
// f(); f(); f();  →  11 21 31
```

- Static local **একবারই initialize** হয় এবং মান ধরে রাখে।
- Static global / static function শুধু **নিজের file**-এ দৃশ্যমান।
- C-তে static variable-এর initializer অবশ্যই **constant expression**।

### 1.6 extern

```c
// file1.c
int count = 10;            // definition

// file2.c
extern int count;          // declaration (নতুন memory নেয় না)
```

| Declaration          | Definition                      |
| -------------------- | ------------------------------- |
| `extern int x;`      | `int x;` বা `extern int x = 5;` |
| Memory বরাদ্দ করে না | Memory বরাদ্দ করে               |
| বহুবার               | একবার                           |

### 1.7 Variable Shadowing

```c
int x = 10;
int main() {
    int x = 20;
    { int x = 30; printf("%d ", x); }
    printf("%d", x);
}
// 30 20
```

ভেতরের (local) variable বাইরেরটিকে **আড়াল** করে।

---

## 2. Memory Layout of a C Program

```text
High address
┌──────────────────┐
│ Stack            │  local variable, function call   ↓
│        ↕         │
│ Heap             │  malloc / calloc / realloc       ↑
├──────────────────┤
│ BSS              │  uninitialized/zero global, static
│ Data             │  initialized global, static
│ Text (Code)      │  machine instructions
└──────────────────┘
Low address
```

(এটি প্রচলিত implementation model; C standard এই layout বাধ্য করে না।)

### Stack vs Heap ⭐

| বিষয়      | Stack          | Heap                           |
| ---------- | -------------- | ------------------------------ |
| Allocation | Automatic      | **Manual** (`malloc`)          |
| Free       | Automatic      | `free()` (বা GC, Java-তে)      |
| গতি        | দ্রুত          | ধীর                            |
| Size       | সীমিত          | তুলনামূলক বড়                  |
| সমস্যা     | Stack overflow | **Memory leak**, fragmentation |

---

## 3. Dynamic Memory Allocation

### 3.1 Definition

**DMA:** _Allocation of memory during program execution (runtime) from the heap._
Header: **`<stdlib.h>`**

| Static allocation       | Dynamic allocation     |
| ----------------------- | ---------------------- |
| Compile time-এ size ঠিক | **Runtime**-এ size ঠিক |
| পরিবর্তন করা যায় না    | `realloc` দিয়ে যায়   |

### 3.2 Four Functions ⭐

| Function  | Syntax                   | কাজ                | Initial value                             |
| --------- | ------------------------ | ------------------ | ----------------------------------------- |
| `malloc`  | `malloc(size)`           | একটি block         | **Garbage (indeterminate)**               |
| `calloc`  | `calloc(n, size)`        | n element-এর array | **সব bit 0**                              |
| `realloc` | `realloc(ptr, new_size)` | Size পরিবর্তন      | পুরনো data থাকে; বাড়তি অংশ indeterminate |
| `free`    | `free(ptr)`              | Memory ছেড়ে দেয়  | Return `void`                             |

```c
int *p = malloc(5 * sizeof(int));
if (p == NULL) return 1;              // ব্যর্থ হলে NULL

int *q = calloc(5, sizeof(int));

int *t = realloc(p, 10 * sizeof(int));
if (t != NULL) p = t;                 // নিরাপদ পদ্ধতি

free(p);  p = NULL;
free(q);  q = NULL;
```

### 3.3 malloc vs calloc

| বিষয়          | `malloc`      | `calloc`           |
| -------------- | ------------- | ------------------ |
| Argument       | **1**         | **2**              |
| Initialization | নেই           | Zero               |
| গতি            | সাধারণত দ্রুত | সাধারণত কিছুটা ধীর |
| Return         | `void *`      | `void *`           |

- C-তে `void *` cast করা **optional**; C++-এ **আবশ্যক**।

### 3.4 realloc-এর বিশেষ নিয়ম

| Call               | ফল                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------ |
| `realloc(NULL, n)` | `malloc(n)`-এর মতো                                                                   |
| ব্যর্থ হলে         | `NULL`; **পুরনো block অক্ষত**                                                        |
| জায়গা না হলে      | নতুন স্থানে সরিয়ে পুরনোটি free করে                                                  |
| `realloc(p, 0)`    | ⚠️ Implementation-নির্ভর (C23-এ undefined)। অনেক বইয়ে "`free(p)`-এর সমান" লেখা থাকে |

`p = realloc(p, n);` ঝুঁকিপূর্ণ: ব্যর্থ হলে পুরনো address হারিয়ে **leak** হয়।

### 3.5 Memory Errors ⭐

| সমস্যা               | অর্থ                                             | উদাহরণ                            |
| -------------------- | ------------------------------------------------ | --------------------------------- |
| **Memory leak**      | Allocated memory free হয়নি, আর পৌঁছানোও যায় না | `p = malloc(10); p = malloc(20);` |
| **Dangling pointer** | Free করা memory-র pointer                        | `free(p); *p = 5;`                |
| **Double free**      | একই block দুবার free                             | `free(p); free(p);`               |
| **Invalid free**     | Heap-এর নয় এমন address free                     | `free(&x);`                       |
| **Buffer overflow**  | সীমার বাইরে লেখা                                 | `p[10]` যখন size 10               |

- `free(NULL)` **নিরাপদ**, কিছুই করে না।
- `free(p)` করার পরও `p`-তে আগের address থাকে, তাই `p = NULL` করা ভালো।
- Memory leak-এর **বিপরীত** dangling pointer: leak-এ memory আছে pointer নেই; dangling-এ pointer আছে memory নেই।

```c
void f() { int *p = malloc(100); }   // return-এর আগে free নেই → leak
```

---

## 4. File Handling

### 4.1 Definition

**File:** _A named collection of data stored on secondary storage._

```c
FILE *fp = fopen("data.txt", "r");
if (fp == NULL) { perror("Open failed"); return 1; }
/* কাজ */
fclose(fp);
```

### 4.2 File Modes ⭐

| Mode | Read | Write | File না থাকলে | থাকলে                    | লেখার স্থান          |
| ---- | ---- | ----- | ------------- | ------------------------ | -------------------- |
| `r`  | ✅   | ❌    | **NULL**      | অক্ষত                    |                      |
| `w`  | ❌   | ✅    | তৈরি          | **মুছে যায় (truncate)** | শুরু                 |
| `a`  | ❌   | ✅    | তৈরি          | অক্ষত                    | **শেষে**             |
| `r+` | ✅   | ✅    | NULL          | অক্ষত                    | যেকোনো               |
| `w+` | ✅   | ✅    | তৈরি          | **মুছে যায়**            | যেকোনো               |
| `a+` | ✅   | ✅    | তৈরি          | অক্ষত                    | লেখা **সবসময় শেষে** |

Binary mode: `rb`, `wb`, `ab`, `rb+` ইত্যাদি।

### 4.3 File Functions

| Function                    | কাজ                           |
| --------------------------- | ----------------------------- |
| `fopen` / `fclose`          | খোলা / বন্ধ                   |
| `fgetc` / `fputc`           | একটি character                |
| `fgets` / `fputs`           | String                        |
| `fscanf` / `fprintf`        | Formatted text                |
| `fread` / `fwrite`          | **Binary** block              |
| `fseek(fp, offset, origin)` | Position পরিবর্তন             |
| `ftell(fp)`                 | বর্তমান position              |
| `rewind(fp)`                | শুরুতে ফেরা                   |
| `feof(fp)`                  | End-of-file indicator পরীক্ষা |
| `ferror(fp)`                | Error পরীক্ষা                 |
| `fflush(fp)`                | Output buffer লিখে ফেলা       |
| `remove` / `rename`         | File মোছা / নাম বদল           |

| `fseek` origin | মান (প্রচলিত) | অর্থ    |
| -------------- | ------------- | ------- |
| `SEEK_SET`     | 0             | শুরু    |
| `SEEK_CUR`     | 1             | বর্তমান |
| `SEEK_END`     | 2             | শেষ     |

```c
fseek(fp, 0, SEEK_END);
long size = ftell(fp);      // binary stream-এ byte সংখ্যা (সাধারণ system-এ)
```

### 4.4 EOF ⭐

- `EOF` একটি **negative integer constant** (সাধারণত -1)।
- `fgetc` return করে **`int`**, তাই `int ch` ব্যবহার করুন।
- `feof()` true হয় শেষ পার করে পড়ার চেষ্টা **ব্যর্থ হওয়ার পর**।

```c
int ch;
while ((ch = fgetc(fp)) != EOF)     // সঠিক পদ্ধতি
    putchar(ch);
```

### 4.5 Text vs Binary File

| Text                                   | Binary            |
| -------------------------------------- | ----------------- |
| মানুষের পড়ার উপযোগী                   | Raw byte          |
| Newline translation হতে পারে (Windows) | Translation নেই   |
| `fprintf`, `fscanf`                    | `fwrite`, `fread` |

**Standard streams:** `stdin`, `stdout`, `stderr`।

---

## 5. Preprocessor Directives

### 5.1 Definition

**Preprocessor:** _A program that processes the source code before compilation._

- `#` দিয়ে শুরু, শেষে সাধারণত **`;` নেই**।

| Directive                         | কাজ                       |
| --------------------------------- | ------------------------- |
| `#include`                        | Header file যুক্ত         |
| `#define` / `#undef`              | Macro তৈরি / বাতিল        |
| `#ifdef` / `#ifndef`              | Macro আছে / নেই পরীক্ষা   |
| `#if`, `#elif`, `#else`, `#endif` | Conditional compilation   |
| `#error`                          | Compile error বার্তা      |
| `#pragma`                         | Compiler-specific নির্দেশ |
| `#line`                           | Line number পরিবর্তন      |

### 5.2 `#include`

| `<file.h>`                  | `"file.h"`                                                |
| --------------------------- | --------------------------------------------------------- |
| System include path-এ খোঁজে | সাধারণত **আগে source file-এর directory**, পরে system path |

### 5.3 Macro Traps ⭐

```c
#define SQR(x) x*x
SQR(2+3)          // 2+3*2+3 = 11
100/SQR(5)        // 100/5*5 = 100

#define SQR2(x) ((x)*(x))
SQR2(2+3)         // 25
100/SQR2(5)       // 4
```

```c
#define MAX(a,b) ((a)>(b)?(a):(b))
int i = 5, j = 3;
int m = MAX(i++, j);   // i++ দুবার evaluate: m = 6, i = 7
```

### 5.4 Macro vs Function

| বিষয়         | Macro                             | Function                |
| ------------- | --------------------------------- | ----------------------- |
| প্রক্রিয়া    | Preprocessing (text replace)      | Compile, runtime-এ call |
| Type checking | **নেই**                           | আছে                     |
| Call overhead | নেই                               | আছে                     |
| Code size     | বাড়তে পারে                       | সাধারণত কম              |
| Side effect   | Argument বহুবার evaluate হতে পারে | একবার                   |
| Debugging     | কঠিন                              | সহজ                     |

C++-এ `inline` function macro-র নিরাপদ বিকল্প।

### 5.5 Header Guard

```c
#ifndef BANK_H
#define BANK_H
/* declarations */
#endif
```

একই header-এর বিষয়বস্তু একাধিকবার অন্তর্ভুক্ত হওয়া রোধ করে।

### 5.6 `#` ও `##`

```c
#define STR(x)   #x        // stringizing:  STR(abc) → "abc"
#define CAT(a,b) a##b      // token pasting: CAT(x,1) → x1
```

**Predefined macro:** `__FILE__`, `__LINE__`, `__DATE__`, `__TIME__`, `__STDC__`।

---

## 6. Common Confusions & Exam Traps ⚠️

| Trap                                    | সঠিক তথ্য                             |
| --------------------------------------- | ------------------------------------- |
| Static local-এর scope পুরো program?     | **না**, scope block, lifetime program |
| `register` মানেই register-এ থাকবে?      | না, শুধু অনুরোধ                       |
| `extern int x;` memory নেয়?            | না                                    |
| `calloc(5, 4)`                          | 20 byte, zero                         |
| `free(p)` করলে `p` NULL হয়?            | **না**                                |
| `sizeof(p)` দিয়ে malloc block-এর size? | **পাওয়া যায় না**, pointer size আসে  |
| `w` mode পুরনো data রাখে?               | না, মুছে ফেলে                         |
| `EOF` একটি character?                   | না, `int` constant                    |
| Macro-র type check হয়?                 | না                                    |
| `#define N 10;`                         | `;`-সহ replace হবে, error ঘটাতে পারে  |

---

## 7. Important MCQs

### Q1. 🟢 Easy

Dynamic memory কোথা থেকে বরাদ্দ হয়?

- ক) Stack
- খ) Register
- গ) Heap
- ঘ) Text segment

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `malloc` পরিবার heap ব্যবহার করে।
**ভুল কেন:** ক local variable; খ CPU storage; ঘ instruction রাখে।

### Q2. 🟢 Easy

কোন function allocated memory zero দিয়ে initialize করে?

- ক) `malloc`
- খ) `realloc`
- গ) `free`
- ঘ) `calloc`

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `calloc` সব bit 0 করে।
**ভুল কেন:** ক garbage; খ বাড়তি অংশ initialize করে না; গ memory ছাড়ে।

### Q3. 🟢 Easy

Local `static int x;`-এর default value?

- ক) 0
- খ) Garbage
- গ) 1
- ঘ) -1

**✅ Correct Answer: ক**
**ব্যাখ্যা:** Static storage-এর object zero-initialized।
**ভুল কেন:** খ auto/register-এর; গ ও ঘ কোনো default নয়।

### Q4. 🟢 Easy

বিদ্যমান file-এর data অক্ষত রেখে শেষে লিখতে কোন mode?

- ক) `w`
- খ) `a`
- গ) `r`
- ঘ) `w+`

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Append mode।
**ভুল কেন:** ক ও ঘ মুছে ফেলে; গ শুধু পড়ে।

### Q5. 🟢 Easy

Preprocessor directive কোন symbol দিয়ে শুরু হয়?

- ক) `$`
- খ) `@`
- গ) `#`
- ঘ) `&`

**✅ Correct Answer: গ**
**ব্যাখ্যা:** যেমন `#include`।
**ভুল কেন:** ক, খ, ঘ directive নির্দেশ করে না।

### Q6. 🟢 Easy

Local variable-এর default storage class কোনটি?

- ক) static
- খ) extern
- গ) register
- ঘ) auto

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** কিছু না লিখলে `auto`।
**ভুল কেন:** ক, খ, গ স্পষ্টভাবে লিখতে হয়।

### Q7. 🟡 Medium

```c
void f() { static int n = 5; n += 2; printf("%d ", n); }
int main() { f(); f(); f(); }
```

- ক) 7 9 11
- খ) 7 7 7
- গ) 5 7 9
- ঘ) 7 8 9

**✅ Correct Answer: ক**
**ব্যাখ্যা:** একবার initialize, প্রতি call-এ +2।
**ভুল কেন:** খ auto হলে; গ বৃদ্ধি print-এর আগে হয়; ঘ বৃদ্ধি 2, 1 নয়।

### Q8. 🟡 Medium

কোনটি memory leak ঘটায়?

- ক) `free(p); p = NULL;`
- খ) `p = malloc(10); p = malloc(20);`
- গ) `free(NULL);`
- ঘ) `p = NULL; free(p);`

**✅ Correct Answer: খ**
**ব্যাখ্যা:** প্রথম block-এর address হারিয়ে যায়।
**ভুল কেন:** ক সঠিক practice; গ ও ঘ নিরাপদ, কোনো allocation হারায় না।

### Q9. 🟡 Medium

কোন variable-এর address `&` দিয়ে C-তে নেওয়া যায় না?

- ক) static
- খ) extern
- গ) register
- ঘ) auto

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `register` object-এ `&` constraint violation।
**ভুল কেন:** ক, খ, ঘ-র address নেওয়া যায়।

### Q10. 🟡 Medium

`fseek(fp, -10, SEEK_END);` কী করে?

- ক) শুরু থেকে 10 byte আগে যায়
- খ) শেষ 10 byte মুছে ফেলে
- গ) বর্তমান অবস্থান থেকে 10 byte পিছায়
- ঘ) শেষ থেকে 10 byte আগে position নেয়

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** Origin হলো file-এর শেষ।
**ভুল কেন:** ক শুরুর আগে যাওয়া যায় না; খ `fseek` মোছে না; গ হলো `SEEK_CUR`।

### Q11. 🟡 Medium

```c
#define ADD(a,b) a+b
int r = 5 * ADD(2,3);
```

`r` = ?

- ক) 13
- খ) 25
- গ) 30
- ঘ) 10

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `5*2+3 = 13`।
**ভুল কেন:** খ bracket থাকলে হতো; গ ভুল গুণ; ঘ অসম্পূর্ণ।

### Q12. 🟡 Medium

`extern int x;` সম্পর্কে সঠিক কোনটি?

- ক) নতুন local variable তৈরি করে
- খ) অন্যত্র defined variable declare করে
- গ) `x`-কে 0 দিয়ে define করে
- ঘ) `x`-কে register-এ রাখে

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Declaration মাত্র।
**ভুল কেন:** ক ও গ definition নয়; ঘ register-এর কাজ।

### Q13. 🟡 Medium

`realloc` ব্যর্থ হলে কী ঘটে?

- ক) পুরনো block free হয়
- খ) Program অবশ্যই বন্ধ হয়
- গ) NULL return করে, পুরনো block অক্ষত থাকে
- ঘ) ছোট block বরাদ্দ করে

**✅ Correct Answer: গ**
**ব্যাখ্যা:** (non-zero size-এর ক্ষেত্রে) পুরনো memory অপরিবর্তিত।
**ভুল কেন:** ক free হয় না; খ বাধ্যতামূলক নয়; ঘ আংশিক allocation নেই।

### Q14. 🟡 Medium

File না থাকলে কোন mode-এ `fopen` NULL return করে?

- ক) `w`
- খ) `a`
- গ) `w+`
- ঘ) `r+`

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `r` ও `r+` বিদ্যমান file চায়।
**ভুল কেন:** ক, খ, গ নতুন file তৈরি করে।

### Q15. 🔴 Tricky

```c
#define SQ(x) x*x
int r = 36 / SQ(3);
```

- ক) 36
- খ) 4
- গ) 12
- ঘ) 108

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `36/3*3 = 12*3 = 36`।
**ভুল কেন:** খ bracket ধরে নেয়; গ শুধু একবার ভাগ; ঘ আগে গুণ ও ভুল ক্রম।

### Q16. 🔴 Tricky

```c
int x = 1;
int main() {
    int x = 2;
    { extern int x; printf("%d", x); }
    printf("%d", x);
}
```

- ক) 22
- খ) 12
- গ) 21
- ঘ) 11

**✅ Correct Answer: খ**
**ব্যাখ্যা:** `extern` global `x = 1` নির্দেশ করে; block-এর পরে local 2।
**ভুল কেন:** ক `extern` উপেক্ষা করে; গ ক্রম উল্টো; ঘ local-এ ফেরা ভুলে যায়।

### Q17. 🔴 Tricky

```c
int *p = malloc(sizeof(int));
int *q = p;
free(p);
p = NULL;
```

এখন `q` কী?

- ক) NULL pointer
- খ) Valid pointer
- গ) Dangling pointer
- ঘ) Void pointer

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `q`-তে freed address রয়ে গেছে।
**ভুল কেন:** ক শুধু `p` NULL হয়েছে; খ memory আর বৈধ নয়; ঘ `q`-র type `int *`।

### Q18. 🔴 Tricky

```c
#define A 10
#define B A+A
printf("%d", B*B);
```

- ক) 400
- খ) 200
- গ) 40
- ঘ) 120

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `10+10*10+10 = 120`।
**ভুল কেন:** ক bracket ধরে নেয়; খ ও গ ভুল expansion।

### Q19. 🔴 Tricky

```c
int c = 0;
int next() { static int s; return ++s; }
int main() {
    for (int i = 0; i < 4; i++) c += next();
    printf("%d", c);
}
```

- ক) 10
- খ) 4
- গ) 6
- ঘ) 16

**✅ Correct Answer: ক**
**ব্যাখ্যা:** Return 1, 2, 3, 4; যোগ 10।
**ভুল কেন:** খ `s` static না ধরলে; গ post-increment ধরলে; ঘ প্রতিবার 4 ধরলে।

### Q20. 🔴 Tricky

```c
#define INC(x) ((x)+(x))
int i = 3;
int r = INC(++i);
```

সঠিক মন্তব্য কোনটি?

- ক) r নিশ্চিতভাবে 8
- খ) Behavior undefined
- গ) r নিশ্চিতভাবে 9
- ঘ) r নিশ্চিতভাবে 10

**✅ Correct Answer: খ**
**ব্যাখ্যা:** `((++i)+(++i))`: sequence point ছাড়া দুবার modify।
**ভুল কেন:** ক, গ, ঘ compiler-ভেদে আসতে পারে, কিন্তু নিশ্চয়তা নেই।

---

## 8. Quick Revision & Memory Tricks

- Storage class **"ARSE"** → **A**uto, **R**egister, **S**tatic, **E**xtern।
- **Garbage:** auto, register। **Zero:** static, extern।
- Static = **"জন্ম একবার, স্মৃতি চিরকাল"**।
- **m**alloc = **m**essy (garbage); **c**alloc = **c**lean (zero)।
- Leak = **চাবি হারানো ঘর**; Dangling = **ভাঙা ঘরের চাবি**।
- `r` read, `w` **wipe** ও write, `a` append।
- Macro-তে **প্রতিটি parameter ও পুরো expression** bracket-এ রাখুন।

➡️ **Next: Part 4** (Object-Oriented Programming, C++ vs Java vs Python)
