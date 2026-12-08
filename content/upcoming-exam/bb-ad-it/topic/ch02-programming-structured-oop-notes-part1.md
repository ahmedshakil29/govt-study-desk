# ch02-Programming — Part 1

## Programming (Structured and Object-Oriented) — Part 1

**Language Generations, Translators, C Basics, Control Statements**
🎯 Target: Bangladesh Bank AD (ICT), BCS, Assistant Programmer ও অন্যান্য সরকারি IT পরীক্ষা

> **ধরে নেওয়া হয়েছে:** Standard C (C99/C11), `char = 1 byte`, `int = 4 bytes`। পুরনো Turbo C-ভিত্তিক বইয়ে `int = 2 bytes` ধরা হয়।

---

## 1. Programming Language Generations

### 1.1 Definition

**Programming Language:** _A formal language used to write instructions that a computer can execute._
অর্থাৎ computer-কে নির্দেশ দেওয়ার নিয়মবদ্ধ ভাষা।

### 1.2 Five Generations

| Generation | নাম                             | বৈশিষ্ট্য                                    | উদাহরণ                        | Translator                 |
| ---------- | ------------------------------- | -------------------------------------------- | ----------------------------- | -------------------------- |
| **1GL**    | Machine Language                | শুধু 0 ও 1; CPU সরাসরি বোঝে                  | Binary code                   | লাগে না                    |
| **2GL**    | Assembly Language               | Mnemonic ব্যবহার (`MOV`, `ADD`)              | 8086 Assembly                 | **Assembler**              |
| **3GL**    | High-level, Procedural/OOP      | English-এর কাছাকাছি, portable                | FORTRAN, COBOL, C, C++, Java  | **Compiler / Interpreter** |
| **4GL**    | Very High-level, Non-procedural | **কী** চাই বলা হয়, **কীভাবে** তা কম বলা হয় | SQL, report generator, MATLAB | Compiler / Interpreter     |
| **5GL**    | Constraint/Logic-based, AI      | Constraint ও rule দিলে system সমাধান খোঁজে   | **Prolog**, Mercury, OPS5     | Compiler / Interpreter     |

⚠️ **মতভেদ (LISP):** অনেক বাংলাদেশি guide-এ LISP-কে AI language হিসেবে **5GL** বলা হয়। কিন্তু ইতিহাস ও গঠন অনুযায়ী LISP একটি high-level (**3GL**) language। Option-এ Prolog থাকলে 5GL-এর উত্তর হিসেবে **Prolog** বেছে নিন।

⚠️ **মতভেদ (Python):** কিছু বইয়ে Python-কে 4GL বলা হয়, তবে সাধারণভাবে এটি **high-level general-purpose** language হিসেবে 3GL ধরা হয়।

### 1.3 Low-level vs High-level

| বিষয়              | Low-level (Machine, Assembly) | High-level                     |
| ------------------ | ----------------------------- | ------------------------------ |
| Machine dependency | **Machine dependent**         | Machine independent (portable) |
| Execution speed    | দ্রুত                         | তুলনামূলক ধীর                  |
| লেখা ও debug       | কঠিন                          | সহজ                            |
| Hardware control   | বেশি                          | কম                             |

- **C**-কে প্রায়ই **Middle-level language** বলা হয়, কারণ এতে high-level structure এবং pointer/bit operation দুটোই আছে।

### 1.4 মনে রাখার মতো তথ্য

| Language | Developer                                               | সময়                          |
| -------- | ------------------------------------------------------- | ----------------------------- |
| FORTRAN  | John Backus-এর team (IBM)                               | 1957 (প্রথম compiler release) |
| COBOL    | CODASYL committee (Grace Hopper-এর কাজ দ্বারা প্রভাবিত) | 1959                          |
| **C**    | **Dennis Ritchie** (Bell Labs)                          | 1972                          |
| **C++**  | **Bjarne Stroustrup**                                   | 1979-এ শুরু, 1983-এ C++ নাম   |
| Python   | Guido van Rossum                                        | 1991                          |
| **Java** | **James Gosling** (Sun Microsystems)                    | 1995                          |

---

## 2. Translators

**Translator:** _System software that converts a program written in one language into another, usually machine code._

### 2.1 তিন ধরনের Translator

| Translator      | Input → Output                                                            |
| --------------- | ------------------------------------------------------------------------- |
| **Assembler**   | Assembly → Machine code                                                   |
| **Compiler**    | High-level → Assembly / Machine / Intermediate code (পুরো program একসাথে) |
| **Interpreter** | High-level program statement ধরে ধরে execute করে                          |

### 2.2 Compiler vs Interpreter ⭐

| বিষয়           | Compiler                                    | Interpreter                                        |
| --------------- | ------------------------------------------- | -------------------------------------------------- |
| Translation     | পুরো program একসাথে                         | একটি একটি statement                                |
| Object code     | **তৈরি করে**                                | স্থায়ী object code তৈরি করে না                    |
| Error দেখানো    | পুরো source পরীক্ষা করে **error list** দেয় | প্রথম error যেখানে পায় সেখানে থামে                |
| Execution speed | **দ্রুত**                                   | ধীর                                                |
| পুনরায় run     | Recompile লাগে না                           | প্রতিবার interpret করতে হয়                        |
| Debugging       | তুলনামূলক কঠিন                              | সহজ                                                |
| উদাহরণ          | C, C++                                      | Python, JavaScript, BASIC (প্রচলিত implementation) |

> 💡 **Trap:** "Compiled" বা "Interpreted" আসলে **implementation**-এর বৈশিষ্ট্য। CPython প্রথমে bytecode compile করে, তারপর interpret করে। তবু MCQ-তে Python = **interpreted** ধরা হয়।

### 2.3 Java-র Hybrid Model

```mermaid
flowchart LR
    A[Hello.java] -->|javac compiler| B[Hello.class Bytecode]
    B --> C[JVM: Interpreter + JIT]
    C --> D[Native Machine Code Execution]
```

- **Bytecode** platform independent।
- **JVM** platform **dependent**।
- **JIT (Just-In-Time) Compiler:** বারবার চলা code runtime-এ native code-এ compile করে, ফলে গতি বাড়ে।

| Term    | অন্তর্ভুক্ত                                 | কাজ                      |
| ------- | ------------------------------------------- | ------------------------ |
| **JVM** | Execution engine                            | Bytecode চালায়          |
| **JRE** | JVM + core libraries                        | Java program **run**     |
| **JDK** | JRE + development tools (`javac`, debugger) | Java program **develop** |

### 2.4 অন্যান্য System Program

| Program            | কাজ                                                                      |
| ------------------ | ------------------------------------------------------------------------ |
| **Preprocessor**   | `#include`, `#define` প্রক্রিয়া করে                                     |
| **Linker**         | একাধিক object file ও library যুক্ত করে **executable** বানায়             |
| **Loader**         | Executable-কে **main memory**-তে load করে execution-এর জন্য প্রস্তুত করে |
| **Debugger**       | Error খুঁজতে program ধাপে ধাপে চালায়                                    |
| **Cross compiler** | এক platform-এ চলে, **অন্য** platform-এর code বানায়                      |
| **Decompiler**     | Low-level থেকে high-level code ফেরানোর চেষ্টা করে                        |
| **Bootstrapping**  | কোনো language-এর compiler সেই language দিয়েই তৈরি করা                   |

---

## 3. Translation Process

### 3.1 C Program-এর যাত্রা ⭐

```text
prog.c      (Source code)
   │  Preprocessor     → macro expand, header include, comment বাদ
prog.i      (Expanded source)
   │  Compiler         → assembly code
prog.s
   │  Assembler        → machine code
prog.o / prog.obj      (Object code)
   │  Linker           → library যুক্ত
a.out / prog.exe       (Executable)
   │  Loader           → memory-তে load
Execution
```

### 3.2 Phases of Compiler

| #   | Phase                            | কাজ                      | Output                       | ধরা পড়া error-এর উদাহরণ           |
| --- | -------------------------------- | ------------------------ | ---------------------------- | ---------------------------------- |
| 1   | **Lexical Analysis** (Scanner)   | Character থেকে **token** | Token stream                 | অবৈধ character                     |
| 2   | **Syntax Analysis** (Parser)     | Grammar পরীক্ষা          | **Parse tree / Syntax tree** | `;` বা `)` নেই                     |
| 3   | **Semantic Analysis**            | অর্থ ও **type checking** | Annotated tree               | Undeclared variable, type mismatch |
| 4   | **Intermediate Code Generation** | যেমন Three-address code  | IR                           |                                    |
| 5   | **Code Optimization**            | দ্রুত ও ছোট code         | Optimized IR                 |                                    |
| 6   | **Code Generation**              | Target code              | Assembly/Machine code        |                                    |

- **Symbol Table** ও **Error Handler** সব phase-এর সাথে যুক্ত।
- **Front end** (1–4): মূলত source language-নির্ভর। **Back end** (5–6): মূলত target machine-নির্ভর।
- ⚠️ Optimization-কে কিছু বইয়ে "middle end" হিসেবে আলাদা ধরা হয়।

**Mnemonic:** **"L**azy **S**tudents **S**tudy **I**n **O**ld **C**lassrooms" → Lexical, Syntax, Semantic, Intermediate, Optimization, Code generation।

### 3.3 Error Types ⭐

| Error              | কখন                             | উদাহরণ                                                             |
| ------------------ | ------------------------------- | ------------------------------------------------------------------ |
| **Syntax error**   | Compile time                    | `int x = 5` (`;` নেই)                                              |
| **Semantic error** | Compile time (type/declaration) | Declare না করা variable                                            |
| **Linker error**   | Link time                       | Function declare আছে কিন্তু definition নেই (`undefined reference`) |
| **Runtime error**  | Execution time                  | Integer divide by zero, invalid memory access                      |
| **Logical error**  | Compiler ধরে না                 | `+`-এর জায়গায় `-` লেখা, ভুল output                               |

---

## 4. C Basics

### 4.1 Tokens

**Token:** _The smallest individual unit of a program._

C-র token: **Keyword, Identifier, Constant, String literal, Operator, Punctuator (special symbol)**।

- C89/C90-এ keyword **32টি**; C99-এ **37টি**; C11-এ **44টি**। MCQ-তে সাধারণত উত্তর **32**।
- `main` এবং `printf` **keyword নয়**।

### 4.2 Identifier Rules

1. Letter, digit, underscore ব্যবহার করা যায়।
2. **প্রথম character digit হতে পারবে না।**
3. Space বা `@ $ -` ইত্যাদি নয় (`$` কিছু compiler-এর extension)।
4. Keyword হতে পারবে না।
5. **Case sensitive:** `Sum` ≠ `sum`।

| বৈধ ✅                     | অবৈধ ❌                          |
| -------------------------- | -------------------------------- |
| `_count`, `total_2`, `Int` | `2total`, `my var`, `int`, `a-b` |

### 4.3 Data Types

| Type           | সাধারণ size                           | Format specifier             | মন্তব্য                                      |
| -------------- | ------------------------------------- | ---------------------------- | -------------------------------------------- |
| `char`         | **1 byte** (standard অনুযায়ী সবসময়) | `%c`                         | signed না unsigned তা implementation-defined |
| `short`        | 2                                     | `%hd`                        |                                              |
| `int`          | 4 (Turbo C: 2)                        | `%d`, `%i`                   |                                              |
| `unsigned int` | 4                                     | `%u`                         |                                              |
| `long`         | 4 (Windows) / 8 (64-bit Linux)        | `%ld`                        |                                              |
| `long long`    | 8                                     | `%lld`                       |                                              |
| `float`        | 4                                     | `%f`                         | প্রায় 6–7 digit precision                   |
| `double`       | 8                                     | `%lf` (scanf), `%f` (printf) | প্রায় 15–16 digit                           |
| `long double`  | Compiler-নির্ভর                       | `%Lf`                        |                                              |
| `void`         | মান নেই                               |                              |                                              |

**Range formula (two's complement, n bit):**

```text
Signed   : -2^(n-1)  to  2^(n-1) - 1
Unsigned : 0         to  2^n - 1
```

| Type                | Range           |
| ------------------- | --------------- |
| signed char         | -128 to 127     |
| unsigned char       | 0 to 255        |
| 2-byte signed int   | -32768 to 32767 |
| 2-byte unsigned int | 0 to 65535      |

**Classification:** Primary (`int`, `char`, `float`, `double`, `void`), Derived (array, pointer, function), User-defined (`struct`, `union`, `enum`; `typedef` দিয়ে নতুন নাম)।

### 4.4 Variables ও Constants

- **Declaration:** নাম ও type জানানো। **Definition:** memory বরাদ্দ। **Initialization:** প্রথম মান দেওয়া।
- Uninitialized **local** variable-এ **garbage (indeterminate) value**; **global** ও **static**-এ **0**।

| Constant লেখা | অর্থ                       | Decimal মান |
| ------------- | -------------------------- | ----------- |
| `10`          | Decimal                    | 10          |
| `012`         | **Octal** (শুরুতে 0)       | 10          |
| `0x1A`        | Hexadecimal                | 26          |
| `'A'`         | Character constant (ASCII) | 65          |
| `"A"`         | String: `'A'` + `'\0'`     | 2 bytes     |

ASCII মনে রাখুন: `'0' = 48`, `'A' = 65`, `'a' = 97`।

| `const`                           | `#define`                               |
| --------------------------------- | --------------------------------------- |
| Compiler প্রক্রিয়া করে, type আছে | Preprocessor text replace করে, type নেই |
| Scope মানে                        | `#undef` বা file শেষ পর্যন্ত কার্যকর    |

---

## 5. Operators ও Precedence

### 5.1 Types

| Category                  | Operators                            |
| ------------------------- | ------------------------------------ |
| Arithmetic                | `+ - * / %`                          |
| Relational                | `< > <= >= == !=`                    |
| Logical                   | `&& \|\| !`                          |
| Bitwise                   | `& \| ^ ~ << >>`                     |
| Assignment                | `= += -= *= /= %= &= ^= \|= <<= >>=` |
| Increment/Decrement       | `++ --`                              |
| Conditional (**ternary**) | `?:`                                 |
| Others                    | `sizeof`, `&`, `*`, `,`, `.`, `->`   |

- Operand সংখ্যা অনুযায়ী: **Unary** (`++`, `!`, `sizeof`), **Binary** (`+`), **Ternary** (`?:`)।

### 5.2 Precedence ও Associativity ⭐ (উচ্চ থেকে নিম্ন)

| Level | Operators                                | Associativity    |
| ----- | ---------------------------------------- | ---------------- |
| 1     | `() [] . ->`, postfix `++ --`            | Left → Right     |
| 2     | Unary: `! ~ ++ -- + - * & (type) sizeof` | **Right → Left** |
| 3     | `* / %`                                  | L → R            |
| 4     | `+ -`                                    | L → R            |
| 5     | `<< >>`                                  | L → R            |
| 6     | `< <= > >=`                              | L → R            |
| 7     | `== !=`                                  | L → R            |
| 8     | `&`                                      | L → R            |
| 9     | `^`                                      | L → R            |
| 10    | `\|`                                     | L → R            |
| 11    | `&&`                                     | L → R            |
| 12    | `\|\|`                                   | L → R            |
| 13    | `?:`                                     | **R → L**        |
| 14    | `=`, `+=` ইত্যাদি                        | **R → L**        |
| 15    | `,`                                      | L → R            |

**Mnemonic:** **U**nary → **A**rithmetic → **S**hift → **R**elational → **B**itwise → **L**ogical → **C**onditional → **A**ssignment → **C**omma

### 5.3 Step-by-Step Evaluation

```c
int x = 2 + 3 * 4 / 2 % 4;
```

```text
3 * 4  = 12
12 / 2 = 6
6 % 4  = 2
2 + 2  = 4      → x = 4
```

```c
int y = 10 > 5 > 1;     // (10 > 5) > 1  →  1 > 1  →  0
int z = 5 & 3 == 3;     // 5 & (3 == 3)  →  5 & 1  →  1
```

### 5.4 Prefix vs Postfix

```c
int a = 5, b;
b = ++a;   // আগে বৃদ্ধি: a = 6, b = 6
b = a++;   // আগে মান ব্যবহার: b = 6, a = 7
```

### 5.5 Short-circuit Evaluation ⭐

- `A && B`: A false হলে B **evaluate হয় না**।
- `A || B`: A true হলে B **evaluate হয় না**।

```c
int i = 0, j = 5;
if (i && ++j) { }
printf("%d", j);     // 5
```

### 5.6 Bitwise Examples

`5 = 0101`, `3 = 0011`

| Expression | Binary         | মান    |
| ---------- | -------------- | ------ |
| `5 & 3`    | 0001           | 1      |
| `5 \| 3`   | 0111           | 7      |
| `5 ^ 3`    | 0110           | 6      |
| `~5`       | সব bit উল্টানো | **-6** |
| `5 << 1`   | 1010           | 10     |
| `20 >> 2`  | 00101          | 5      |

```text
~n     = -(n + 1)
n << k = n × 2^k      (non-negative, overflow না হলে)
n >> k = n / 2^k      (non-negative integer division)
```

### 5.7 `sizeof`

- এটি **operator**, function নয়।
- সাধারণত **compile time**-এ নির্ণীত (ব্যতিক্রম: variable length array)।
- `sizeof(i++)` করলে `i` **বাড়ে না**।
- `sizeof('a')`: C-তে `sizeof(int)` (সাধারণত 4), C++-এ **1**।

---

## 6. Type Casting

| Implicit (Type promotion) | Explicit (Casting)          |
| ------------------------- | --------------------------- |
| Compiler নিজে করে         | Programmer করে: `(float) x` |

```text
char, short → int → unsigned int → long → unsigned long
            → long long → float → double → long double
```

(এটি সরলীকৃত ক্রম; signed/unsigned মিশ্রণের সূক্ষ্ম নিয়ম type-এর size-এর ওপর নির্ভর করে।)

```c
int a = 5, b = 2;
float r1 = a / b;            // 2.0  (আগে integer division)
float r2 = (float)a / b;     // 2.5
float r3 = (float)(a / b);   // 2.0
float r4 = a / 2.0;          // 2.5
int   r5 = 3.9;              // 3    (truncate, round নয়)
int   r6 = -7 / 2;           // -3   (zero-র দিকে truncate, C99+)
int   r7 = -7 % 2;           // -1   (চিহ্ন dividend-এর মতো)
int   r8 = 7 % -2;           // 1
```

- `%` operator **float/double**-এ ব্যবহার করা যায় না (এর জন্য `fmod()`)।
- `'A' + 1` → **66**; `%c` দিয়ে print করলে `B`।

---

## 7. Control Statements

### 7.1 Classification

| ধরন                  | Statements                            |
| -------------------- | ------------------------------------- |
| Selection / Decision | `if`, `if-else`, `else-if`, `switch`  |
| Iteration / Loop     | `for`, `while`, `do-while`            |
| Jump                 | `break`, `continue`, `goto`, `return` |

**Structured programming-এর ৩টি control structure:** **Sequence, Selection, Iteration**।

### 7.2 `if-else` ও Dangling Else

```c
int a = 5, b = 0;
if (a > 0)
    if (b > 0)
        printf("X");
else                  // নিকটতম unmatched if (b > 0)-এর সাথে যুক্ত
    printf("Y");
// Output: Y
```

- C-তে **0 = false**, যেকোনো **non-zero = true** (negative-ও)।
- `if (x = 0)` → assignment, মান 0, তাই false। `if (x = 5)` সবসময় true।

### 7.3 `switch` Rules ⭐

1. Expression অবশ্যই **integer type** (`int`, `char`, `enum`)। `float` বা string চলবে না (C-তে)।
2. `case` label অবশ্যই **constant expression** এবং **unique**।
3. `default` optional এবং যেকোনো স্থানে থাকতে পারে।
4. `break` না থাকলে **fall-through** হয়।

```c
int x = 2;
switch (x) {
    case 1: printf("A");
    case 2: printf("B");
    case 3: printf("C"); break;
    default: printf("D");
}
// Output: BC
```

> Java 7 থেকে `switch`-এ `String` ব্যবহার করা যায়; C/C++-এ যায় না।

| `if-else`                   | `switch`                                |
| --------------------------- | --------------------------------------- |
| Range ও জটিল condition পারে | শুধু constant value-র সমতা (standard C) |
| Float পরীক্ষা পারে          | পারে না                                 |
| অনেক শাখায় ধীর হতে পারে    | Jump table হলে দ্রুত                    |

### 7.4 Loops

| বিষয়             | `for`                 | `while`              | `do-while`               |
| ----------------- | --------------------- | -------------------- | ------------------------ |
| ধরন               | **Entry controlled**  | **Entry controlled** | **Exit controlled**      |
| Minimum execution | 0                     | 0                    | **1**                    |
| শেষে `;`          | না                    | না                   | **হ্যাঁ**: `while(c);`   |
| উপযোগী            | Iteration সংখ্যা জানা | অজানা                | অন্তত একবার দরকার (menu) |

```mermaid
flowchart TD
    I[Initialization] --> C{Condition true?}
    C -- Yes --> B[Body]
    B --> U[Update]
    U --> C
    C -- No --> E[Exit]
```

- `for(;;)` ও `while(1)` → **infinite loop**।
- `for`-এর তিনটি অংশই optional। Condition না থাকলে true ধরা হয়।

### 7.5 `break` vs `continue`

| `break`                                   | `continue`                                                           |
| ----------------------------------------- | -------------------------------------------------------------------- |
| Loop বা `switch` থেকে **বের হয়**         | চলতি iteration-এর বাকি অংশ **বাদ** দেয়                              |
| Nested হলে শুধু **ভেতরেরটি** থেকে বের হয় | `for`-এ **update**-এ যায়; `while`/`do-while`-এ **condition**-এ যায় |
| `switch`-এ চলে                            | শুধু loop-এ (loop-এর ভেতরের `switch`-এ লিখলে loop-এর ওপর কাজ করে)    |

`goto` এক label-এ লাফ দেয়। এটি code-কে "spaghetti code" বানাতে পারে, তাই structured programming-এ নিরুৎসাহিত।

---

## 8. Output Prediction ⭐

### 8.1 Loop-এর পরে Semicolon

```c
int i;
for (i = 0; i < 5; i++);
printf("%d", i);          // 5 (একবারই)
```

### 8.2 Postfix in Condition

```c
int i = 3;
while (i--)
    printf("%d", i);      // 210
printf(" %d", i);         // -1
```

### 8.3 `do-while`

```c
int i = 10;
do { printf("%d", i); i++; } while (i < 5);   // 10
```

### 8.4 `continue`

```c
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue;
    printf("%d", i);
}                          // 1245
```

### 8.5 Nested Loop Count

```c
int c = 0;
for (int i = 0; i < 4; i++)
    for (int j = 0; j <= i; j++)
        c++;
// c = 1 + 2 + 3 + 4 = 10
```

### 8.6 Doubling Loop

```c
int c = 0;
for (int i = 1; i < 100; i *= 2) c++;
// i = 1,2,4,8,16,32,64  → c = 7
```

### 8.7 `printf` Return Value

```c
printf("%d", printf("Hello"));    // Hello5
```

---

## 9. Important Formulas

```text
for (i = a; i <  b; i++)  → iteration = b - a        (b > a)
for (i = a; i <= b; i++)  → iteration = b - a + 1    (b >= a)
Nested: j = 0..i, i = 0..n-1  → n(n+1)/2
i = 1; i < n; i *= 2          → ceil(log2 n)          (n > 1)
```

---

## 10. Common Confusions & Exam Traps ⚠️

| Trap                         | সঠিক তথ্য                                                               |
| ---------------------------- | ----------------------------------------------------------------------- |
| `=` vs `==`                  | Assignment vs comparison                                                |
| `&` vs `&&`                  | Bitwise (দুই পাশই evaluate) vs Logical (short-circuit)                  |
| `5/2`                        | `2`, `2.5` নয়                                                          |
| `012`                        | Octal, মান 10                                                           |
| `'a'` vs `"a"`               | Character vs string (`\0` সহ)                                           |
| `i = i++ + ++i;`             | **Undefined behavior**; নির্দিষ্ট output দাবি করা যায় না               |
| `printf("%d %d", i++, i++);` | Argument evaluation order নির্দিষ্ট নয়, এবং এটি **undefined behavior** |
| `float f = 0.1; f == 0.1`    | সাধারণত **false** (float বনাম double precision)                         |
| `float f = 0.5; f == 0.5`    | **true** (0.5 binary-তে নিখুঁত)                                         |
| `-1 > 1U`                    | **true**, কারণ -1 unsigned-এ রূপান্তরিত হয়                             |
| Linker vs Loader             | Linker **যুক্ত করে**, Loader **memory-তে তোলে**                         |
| JVM platform independent?    | **না**, bytecode independent                                            |

⚠️ **পুরনো বইয়ের মতভেদ:** `i = 5; j = ++i + ++i;`-এর উত্তর অনেক guide-এ 13 বা 14 লেখা থাকে। Standard অনুযায়ী এটি **undefined behavior**। Option-এ "Undefined/Compiler dependent" থাকলে সেটিই সঠিক।

---

## 11. Important MCQs

### Q1. 🟢 Easy

Which language is directly understood by the CPU?

- ক) Assembly language
- খ) High-level language
- গ) Machine language
- ঘ) 4GL

**✅ Correct Answer: গ**
**ব্যাখ্যা:** Machine language binary, তাই translator লাগে না।
**ভুল কেন:** ক-তে assembler লাগে; খ-তে compiler/interpreter লাগে; ঘ আরও উচ্চস্তরের।

### Q2. 🟢 Easy

Assembly language-কে machine language-এ রূপান্তর করে কোনটি?

- ক) Assembler
- খ) Compiler
- গ) Interpreter
- ঘ) Loader

**✅ Correct Answer: ক**
**ব্যাখ্যা:** Assembler-এর কাজই এটি।
**ভুল কেন:** খ ও গ high-level language-এর জন্য; ঘ translate করে না, load করে।

### Q3. 🟢 Easy

নিচের কোনটি বৈধ C identifier?

- ক) `2sum`
- খ) `_sum2`
- গ) `sum-2`
- ঘ) `float`

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Underscore দিয়ে শুরু করা বৈধ।
**ভুল কেন:** ক digit দিয়ে শুরু; গ-তে `-`; ঘ keyword।

### Q4. 🟢 Easy

Which loop executes its body at least once?

- ক) `for`
- খ) `while`
- গ) Nested `for`
- ঘ) `do-while`

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** Condition পরে পরীক্ষা হয় (exit controlled)।
**ভুল কেন:** ক, খ, গ entry controlled, শূন্যবারও চলতে পারে।

### Q5. 🟢 Easy

SQL সাধারণত কোন generation-এর language?

- ক) 2GL
- খ) 3GL
- গ) 4GL
- ঘ) 1GL

**✅ Correct Answer: গ**
**ব্যাখ্যা:** SQL non-procedural; কী data চাই তা বলা হয়।
**ভুল কেন:** ক assembly; খ procedural high-level; ঘ machine language।

### Q6. 🟢 Easy

`int x = 7 / 2;` হলে x = ?

- ক) 3.5
- খ) 3
- গ) 4
- ঘ) 1

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Integer division-এ দশমিক অংশ বাদ যায়।
**ভুল কেন:** ক integer-এ রাখা যায় না; গ round হয় না; ঘ হলো `7 % 2`।

### Q7. 🟡 Medium

Compiler-এর কোন phase-এ parse tree তৈরি হয়?

- ক) Lexical analysis
- খ) Syntax analysis
- গ) Code optimization
- ঘ) Code generation

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Parser token থেকে grammar অনুযায়ী tree বানায়।
**ভুল কেন:** ক token বানায়; গ code উন্নত করে; ঘ target code বানায়।

### Q8. 🟡 Medium

একটি function declare ও call করা হয়েছে, কিন্তু কোথাও define করা হয়নি। কোন error হবে?

- ক) Syntax error
- খ) Logical error
- গ) Runtime error
- ঘ) Linker error

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** Linker function-এর definition খুঁজে পায় না।
**ভুল কেন:** ক grammar ঠিক আছে; খ-তে program চলে কিন্তু ভুল ফল দেয়; গ পর্যন্ত executable-ই তৈরি হয় না।

### Q9. 🟡 Medium

`int x = 10 - 4 - 3 * 2 / 3;` হলে x = ?

- ক) 2
- খ) 3
- গ) 4
- ঘ) 7

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `3*2=6`, `6/3=2`, `10-4=6`, `6-2=4`।
**ভুল কেন:** ক, খ ভুল হিসাব; ঘ আসে বাম থেকে ডানে associativity না মানলে।

### Q10. 🟡 Medium

```c
int a = 0, b = 4;
int c = a && b++;
printf("%d %d", b, c);
```

- ক) 4 0
- খ) 5 0
- গ) 4 1
- ঘ) 5 1

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `a` false, তাই short-circuit-এ `b++` চলে না।
**ভুল কেন:** খ ও ঘ ধরে নেয় `b++` চলেছে; গ ও ঘ-তে `c = 1` ভুল।

### Q11. 🟡 Medium

```c
int x = 1;
switch (x) {
    default: printf("D");
    case 1:  printf("A");
    case 2:  printf("B"); break;
    case 3:  printf("C");
}
```

- ক) A
- খ) AB
- গ) DAB
- ঘ) ABC

**✅ Correct Answer: খ**
**ব্যাখ্যা:** সরাসরি `case 1`-এ যায়, `break` পর্যন্ত fall-through।
**ভুল কেন:** ক fall-through ধরে না; গ match থাকলে `default` থেকে শুরু হয় না; ঘ `break`-এর পর যায় না।

### Q12. 🟡 Medium

Which statement about Java is correct?

- ক) JVM is platform independent
- খ) `javac` produces native machine code
- গ) JRE contains the full development kit
- ঘ) Bytecode is platform independent

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** একই `.class` যেকোনো platform-এর JVM-এ চলে।
**ভুল কেন:** ক JVM platform-নির্ভর; খ bytecode বানায়; গ উল্টো, JDK-র মধ্যে JRE-র উপাদান থাকে।

### Q13. 🟡 Medium

```c
int a = 5, b = 2;
float f = (float)(a / b) + (float)a / b;
printf("%.1f", f);
```

- ক) 5.0
- খ) 4.0
- গ) 4.5
- ঘ) 2.5

**✅ Correct Answer: গ**
**ব্যাখ্যা:** প্রথম অংশ `2.0`, দ্বিতীয় অংশ `2.5`; যোগফল `4.5`।
**ভুল কেন:** ক দুই অংশই 2.5 ধরে; খ দুই অংশই 2.0 ধরে; ঘ শুধু এক অংশ।

### Q14. 🟡 Medium

```c
int s = 0;
for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) continue;
    if (i > 7) break;
    s += i;
}
printf("%d", s);
```

- ক) 16
- খ) 25
- গ) 28
- ঘ) 9

**✅ Correct Answer: ক**
**ব্যাখ্যা:** বিজোড় `1+3+5+7 = 16`; `i = 9`-এ `break`।
**ভুল কেন:** খ-তে 9 ধরা হয়েছে; গ হলো 1–7 সব যোগ; ঘ অসম্পূর্ণ যোগ।

### Q15. 🔴 Tricky

```c
int i = 0;
while (i++ < 3);
printf("%d", i);
```

- ক) 3
- খ) 0123
- গ) 123
- ঘ) 4

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** শেষ পরীক্ষায় `3 < 3` false, তবু `i` বেড়ে 4 হয়।
**ভুল কেন:** ক শেষ increment ভুলে যায়; খ ও গ ধরে নেয় `printf` loop-এর ভেতরে।

### Q16. 🔴 Tricky

`int i = 5; i = i++ + ++i;` সম্পর্কে সঠিক কোনটি?

- ক) i = 12
- খ) Behavior is undefined
- গ) i = 13
- ঘ) Syntax error

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Sequence point ছাড়া একই variable একাধিকবার modify হয়েছে।
**ভুল কেন:** ক ও গ নির্দিষ্ট compiler-এর ফল হতে পারে, standard নিশ্চয়তা দেয় না; ঘ grammar বৈধ।

### Q17. 🔴 Tricky

```c
int x = 10;
printf("%zu %d", sizeof(x++), x);
```

(`sizeof(int) = 4`)

- ক) 4 11
- খ) 2 10
- গ) 4 10
- ঘ) 11 11

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `sizeof`-এর operand evaluate হয় না।
**ভুল কেন:** ক ধরে নেয় `x++` চলেছে; খ int size 4 দেওয়া আছে; ঘ `sizeof` মান নয়, size দেয়।

### Q18. 🔴 Tricky

```c
float f = 0.1;
if (f == 0.1) printf("Yes");
else printf("No");
```

(IEEE 754 system)

- ক) No
- খ) Yes
- গ) Compile error
- ঘ) YesNo

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `0.1` হলো double; float-এ রাখা আসন্ন মান তার সমান নয়।
**ভুল কেন:** খ precision পার্থক্য উপেক্ষা করে; গ তুলনা বৈধ; ঘ `if-else`-এর দুটো একসাথে চলে না।

### Q19. 🔴 Tricky

```c
int x = 0;
if (x = 0) printf("A");
else if (x == 0) printf("B");
else printf("C");
```

- ক) A
- খ) C
- গ) Compile error
- ঘ) B

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `x = 0`-এর মান 0 (false), এরপর `x == 0` true।
**ভুল কেন:** ক assignment-এর মান 0; খ দ্বিতীয় condition true; গ condition-এ assignment বৈধ।

### Q20. 🔴 Tricky

```c
int a = 1, b = 2, c = 3;
int r = a > b ? a : b > c ? b : c;
printf("%d", r);
```

- ক) 3
- খ) 2
- গ) 1
- ঘ) 0

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `?:` right associative: `a>b ? a : (b>c ? b : c)` → `c = 3`।
**ভুল কেন:** খ `b>c` false; গ `a>b` false; ঘ কোনো শাখায় 0 নেই।

---

## 12. Quick Revision & Memory Tricks

- **1GL** Machine, **2GL** Assembly, **3GL** High-level, **4GL** SQL, **5GL** Prolog।
- Compiler = **পুরো বই অনুবাদ**; Interpreter = **দোভাষী, বাক্য ধরে ধরে**।
- Pipeline: **P-C-A-L-L** → Preprocessor, Compiler, Assembler, Linker, Loader।
- Lexical → **Token**; Syntax → **Tree**; Semantic → **Type**।
- JDK ⊃ JRE ⊃ JVM।
- `do-while` = **আগে কাজ, পরে প্রশ্ন**।
- `break` = **বের হও**; `continue` = **পরেরটায় যাও**।
- `~n = -(n+1)`।
- Dangling `else` → **নিকটতম** unmatched `if`।

➡️ **Next: Part 2** (Functions, Arrays, Strings, Pointers, Structure, Union, Enum, Typedef)
