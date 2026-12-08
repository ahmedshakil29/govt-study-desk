# ch02-Programming — Part 4

## Programming (Structured and Object-Oriented) — Part 4

**Structured vs OOP, OOP Concepts, Constructor/Destructor, Inheritance, Polymorphism, C++ vs Java vs Python**

> উদাহরণ মূলত **C++**-এ; যেখানে Java/Python আলাদা, সেখানে উল্লেখ করা হয়েছে।

---

## 1. Programming Paradigms

### 1.1 Definitions

- **Structured Programming:** _A paradigm that builds programs using sequence, selection, iteration and modular blocks._
- **OOP:** _A paradigm that organizes a program around objects which combine data and behavior._

### 1.2 Structured vs OOP ⭐

| বিষয়                    | Structured / Procedural | Object-Oriented          |
| ------------------------ | ----------------------- | ------------------------ |
| ভিত্তি                   | **Function**            | **Object**               |
| Approach                 | **Top-down**            | **Bottom-up**            |
| গুরুত্ব                  | Procedure               | **Data**                 |
| Data security            | কম (global data খোলা)   | বেশি (access control)    |
| Reusability              | Function পর্যন্ত        | Inheritance, composition |
| Overloading, Inheritance | সাধারণত নেই             | আছে                      |
| উদাহরণ                   | C, Pascal               | C++, Java, Python, C#    |

⚠️ "Procedural" ও "Structured" হুবহু একই নয়: structured মূলত **control flow-এর শৃঙ্খলা**, procedural হলো **procedure-ভিত্তিক সংগঠন**। MCQ-তে সাধারণত C-কে দুটোই বলা হয়।

### 1.3 Language Classification

| ধরন                                     | উদাহরণ                 |
| --------------------------------------- | ---------------------- |
| প্রথম OOP concept-সম্পন্ন language      | **Simula** (Simula 67) |
| **Pure** OOP language হিসেবে পরিচিত     | **Smalltalk**          |
| Hybrid / Multi-paradigm                 | C++, Python            |
| Object-based (inheritance সীমিত বা নেই) | পুরনো Visual Basic     |

⚠️ **Java pure OOP নয়**, কারণ এতে primitive type (`int`, `char`) ও `static` member আছে। **Python**-এ সবকিছু object, তবে procedural style-ও চলে, তাই multi-paradigm।

---

## 2. Class ও Object

- **Class:** _A blueprint or template for creating objects._
- **Object:** _An instance of a class._

```cpp
class Account {
private:
    double balance = 0;
public:
    void deposit(double a) { if (a > 0) balance += a; }
    double getBalance() const { return balance; }
};

Account a1, a2;     // দুটি object, আলাদা balance
```

| Class                                 | Object          |
| ------------------------------------- | --------------- |
| Logical template                      | বাস্তব instance |
| সাধারণ instance data-র memory নেয় না | **Memory নেয়** |
| একবার define                          | বহু তৈরি        |

### Access Specifiers ⭐

**C++:**

| Specifier   | Same class | Derived class | বাইরে |
| ----------- | ---------- | ------------- | ----- |
| `public`    | ✅         | ✅            | ✅    |
| `protected` | ✅         | ✅            | ❌    |
| `private`   | ✅         | ❌            | ❌    |

(`friend` function/class private member access করতে পারে।)

**Java:**

| Modifier    | Class | Package | Subclass (অন্য package)     | সবাই |
| ----------- | ----- | ------- | --------------------------- | ---- |
| `public`    | ✅    | ✅      | ✅                          | ✅   |
| `protected` | ✅    | ✅      | ✅ (inheritance-এর মাধ্যমে) | ❌   |
| default     | ✅    | ✅      | ❌                          | ❌   |
| `private`   | ✅    | ❌      | ❌                          | ❌   |

### `class` vs `struct` in C++

| `class`                     | `struct`           |
| --------------------------- | ------------------ |
| Default access **private**  | Default **public** |
| Default inheritance private | Default public     |

**Python:** প্রকৃত private নেই; `_name` convention, `__name` → **name mangling**।

---

## 3. Four Pillars of OOP ⭐

**Mnemonic: A PIE** → Abstraction, Polymorphism, Inheritance, Encapsulation

### 3.1 Encapsulation

_Wrapping data and the methods that operate on it into a single unit._
উদাহরণ: `Account` class-এ `balance` private, access শুধু method দিয়ে।

### 3.2 Abstraction

_Showing only essential features and hiding implementation details._
উদাহরণ: ATM-এ "Withdraw" চাপেন, ভেতরের transaction process দেখেন না।

### 3.3 Inheritance

_A mechanism where a new class acquires properties and behavior of an existing class._
সম্পর্ক: **IS-A** (SavingsAccount is an Account)।

### 3.4 Polymorphism

_The ability of the same interface or name to take many forms._
উদাহরণ: `calculateInterest()` ভিন্ন account type-এ ভিন্নভাবে কাজ করে।

### 3.5 পার্থক্য

| Abstraction               | Encapsulation               | Data Hiding                 |
| ------------------------- | --------------------------- | --------------------------- |
| **কী** করে তা দেখানো      | Data ও method **একত্র করা** | বাইরের access **সীমিত করা** |
| Design level              | Implementation level        | Security/access level       |
| Abstract class, interface | Class                       | `private`                   |

### 3.6 Object Relationships

| সম্পর্ক         | অর্থ                                | উদাহরণ               |
| --------------- | ----------------------------------- | -------------------- |
| Association     | সাধারণ সংযোগ (uses-a)               | Customer – Bank      |
| **Aggregation** | HAS-A, দুর্বল; part আলাদা টিকে থাকে | Department – Teacher |
| **Composition** | HAS-A, শক্ত; whole ধ্বংস হলে part-ও | House – Room         |

**Message passing:** Object-রা method call-এর মাধ্যমে যোগাযোগ করে।

---

## 4. Constructors

### 4.1 Definition

**Constructor:** _A special member function that initializes an object when it is created._

**Rules:**

1. নাম **class-এর নামের সমান**।
2. **কোনো return type নেই** (`void`-ও নয়)।
3. Object তৈরির সময় **automatically** call হয়।
4. **Overload** করা যায়।
5. C++-এ **virtual হতে পারে না**; inherit হয় না (C++11-এ `using Base::Base;` দিয়ে আনা যায়)।

### 4.2 Types

```cpp
class P {
    int x;
public:
    P() : x(0) {}                    // Default
    P(int a) : x(a) {}               // Parameterized
    P(const P &o) : x(o.x) {}        // Copy
};

P a;          // default
P b(5);       // parameterized
P c = b;      // copy constructor
a = b;        // copy ASSIGNMENT, constructor নয়
P d();        // object নয়, function declaration
```

- কোনো constructor না লিখলে compiler **default constructor** দেয়। যেকোনো constructor লিখলে স্বয়ংক্রিয় default constructor আর থাকে না।
- Copy constructor-এর parameter **reference** হতেই হবে, নইলে অসীম recursion হতো (compiler অনুমোদন করে না)।

### 4.3 Shallow vs Deep Copy

| Shallow copy                | Deep copy                    |
| --------------------------- | ---------------------------- |
| Pointer-এর **address** copy | Pointed data-র **নতুন copy** |
| Memory shared               | আলাদা                        |
| Double free ঝুঁকি           | নিরাপদ                       |

---

## 5. Destructors

**Destructor:** _A special member function called automatically when an object is destroyed._

```cpp
~P() { }
```

- নাম `~ClassName`; **argument ও return type নেই**।
- Class-এ **একটিই**; **overload হয় না**।
- C++-এ **virtual হতে পারে**।
- Local object-গুলো তৈরির **উল্টো ক্রমে** ধ্বংস হয়।
- `new` দিয়ে তৈরি object-এর destructor চলে `delete` করলে।
- **Java**-তে destructor নেই (GC আছে)। **Python**-এ `__del__` আছে, তবে কখন চলবে তা নিয়ে নির্ভর করা ঠিক নয়।

### 5.1 Constructor vs Destructor

| বিষয়              | Constructor        | Destructor         |
| ------------------ | ------------------ | ------------------ |
| কাজ                | Initialize         | Cleanup            |
| Parameter          | থাকতে পারে         | নেই                |
| Overload           | ✅                 | ❌                 |
| Virtual (C++)      | ❌                 | ✅                 |
| Inheritance-এ ক্রম | **Base → Derived** | **Derived → Base** |

```cpp
struct B { B(){cout<<"B";}  ~B(){cout<<"b";} };
struct D : B { D(){cout<<"D";} ~D(){cout<<"d";} };
// { D obj; }  →  BDdb
```

---

## 6. `this` Pointer

_An implicit pointer that refers to the current object._

```cpp
class S {
    int id;
public:
    S& setId(int id) { this->id = id; return *this; }
};
```

- ব্যবহার: নামের সংঘাত দূর করা, **method chaining**, current object return।
- **Static member function-এ `this` নেই।**
- Java-তে `this` হলো reference; `this()` দিয়ে অন্য constructor call করা যায়।
- Python-এ প্রথম parameter প্রচলিতভাবে `self` (keyword নয়)।

---

## 7. Static Members

```cpp
class Acc {
public:
    static int count;
    Acc() { count++; }
    static int getCount() { return count; }
};
int Acc::count = 0;           // class-এর বাইরে definition
// Acc a, b, c;  → Acc::getCount() == 3
```

| Static member                     | Instance member       |
| --------------------------------- | --------------------- |
| **Class**-এর; সব object share করে | প্রতি object-এর আলাদা |
| Object ছাড়া access               | Object লাগে           |
| একটি copy                         | বহু copy              |

**Static function-এর সীমা:**

- সরাসরি শুধু **static** member access করে (object reference পেলে সেটির মাধ্যমে অন্য member পারে)।
- `this` নেই।
- `virtual` হতে পারে না।
- Java-তে static method **override হয় না, hide হয়**।

---

## 8. Inheritance

### 8.1 Types ⭐

```text
Single        Multilevel     Hierarchical      Multiple
  A               A               A            A     B
  │               │              / \            \   /
  B               B             B   C             C
                  │
                  C

Hybrid (Diamond):
        A
       / \
      B   C
       \ /
        D
```

| Type         | অর্থ                | C++ | Java (class)         | Python |
| ------------ | ------------------- | --- | -------------------- | ------ |
| Single       | 1 base, 1 derived   | ✅  | ✅                   | ✅     |
| Multilevel   | Chain               | ✅  | ✅                   | ✅     |
| Hierarchical | 1 base, বহু derived | ✅  | ✅                   | ✅     |
| **Multiple** | বহু base            | ✅  | ❌ (interface দিয়ে) | ✅     |
| Hybrid       | মিশ্রণ              | ✅  | শুধু interface-সহ    | ✅     |

### 8.2 Diamond Problem

`D`-তে `A`-র দুটি copy আসায় ambiguity হয়।

```cpp
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};   // A-র একটিই copy
```

- সমাধান: C++-এ **virtual inheritance**; Python-এ **MRO (Method Resolution Order)**; Java class-এর multiple inheritance নিষিদ্ধ করে।

### 8.3 Inheritance Mode (C++) ⭐

| Base member ↓ / Mode → | public           | protected    | private      |
| ---------------------- | ---------------- | ------------ | ------------ |
| public                 | public           | protected    | private      |
| protected              | protected        | protected    | private      |
| private                | **inaccessible** | inaccessible | inaccessible |

Private member derived object-এর অংশ হিসেবে থাকে, কিন্তু সরাসরি access করা যায় না।

**Keywords:** C++ `:`; Java `extends` (class), `implements` (interface), `super`; Python `class B(A):`, `super()`।

---

## 9. Polymorphism

```mermaid
flowchart TD
    P[Polymorphism] --> C[Compile-time / Static]
    P --> R[Run-time / Dynamic]
    C --> O1[Function Overloading]
    C --> O2[Operator Overloading]
    C --> O3[Templates]
    R --> V[Method Overriding + Virtual Function]
```

### 9.1 Overloading vs Overriding ⭐⭐

| বিষয়          | Overloading                       | Overriding               |
| -------------- | --------------------------------- | ------------------------ |
| কোথায়         | সাধারণত **একই class** (একই scope) | **Base ও derived** class |
| Method নাম     | একই                               | একই                      |
| Parameter list | **অবশ্যই ভিন্ন**                  | **অবশ্যই একই**           |
| Return type    | শুধু এটি বদলে overload **হয় না** | একই বা covariant         |
| Binding        | **Compile time (early)**          | **Runtime (late)**       |
| Inheritance    | আবশ্যক নয়                        | **আবশ্যক**               |
| C++ keyword    |                                   | `virtual`, `override`    |

```cpp
int  add(int, int);
double add(double, double);   // ✅ overload
// float add(int, int);       // ❌ শুধু return type ভিন্ন
```

- C++ **operator overloading** সমর্থন করে; `::`, `.`, `.*`, `?:`, `sizeof` overload করা **যায় না**।
- **Java** programmer-defined operator overloading সমর্থন করে না।
- **Python** একই নামের বহু method-এ **শেষ definition** রাখে; default argument বা `*args` দিয়ে কাজ চালানো হয়। Operator overloading হয় `__add__` ইত্যাদি দিয়ে।
- Java override-এ access আরও সংকুচিত করা যায় না। `private`, `static`, `final` method override হয় না।

### 9.2 Virtual Function (C++)

_A member function declared with `virtual` in the base class so that the call is resolved at runtime according to the actual object type._

```cpp
struct Base {
    virtual void show() { cout << "Base"; }
    void print()        { cout << "Base"; }
};
struct Derived : Base {
    void show() override { cout << "Derived"; }
    void print()         { cout << "Derived"; }
};

Base *p = new Derived;
p->show();    // Derived  (virtual → object type)
p->print();   // Base     (non-virtual → pointer type)
```

- প্রচলিত implementation: **vtable** (class প্রতি) ও **vptr** (object প্রতি)।
- Base pointer দিয়ে derived object `delete` করলে base destructor **virtual** হওয়া আবশ্যক, নইলে **undefined behavior** (বাস্তবে প্রায়ই leak)।
- **Java**-তে non-static, non-private, non-final method **default-ভাবে virtual**।

---

## 10. Abstract Class vs Interface

### 10.1 Pure Virtual Function

```cpp
class Shape {
public:
    virtual double area() = 0;     // pure virtual
    virtual ~Shape() {}
};
```

- অন্তত **একটি pure virtual function** থাকলে C++ class **abstract**।
- Abstract class-এর **object তৈরি করা যায় না**, কিন্তু **pointer/reference** রাখা যায়।
- Derived class সব pure virtual implement না করলে সেটিও abstract।

### 10.2 Java তুলনা ⭐

| বিষয়       | Abstract class              | Interface                                                |
| ----------- | --------------------------- | -------------------------------------------------------- |
| Keyword     | `abstract class`, `extends` | `interface`, `implements`                                |
| Method      | Abstract ও concrete         | Abstract; Java 8+ `default`, `static`; Java 9+ `private` |
| Field       | যেকোনো ধরনের                | শুধু `public static final`                               |
| Constructor | **আছে**                     | **নেই**                                                  |
| Multiple    | একটি মাত্র extend           | **বহু** implement                                        |
| Object      | ❌                          | ❌                                                       |

⚠️ পুরনো বইয়ে "interface-এ শুধু abstract method" লেখা থাকে, যা **Java 7 পর্যন্ত** সত্য।

- Abstract class-এ abstract method **না থাকলেও** চলে (Java)।
- C++-এ `interface` keyword নেই; সব pure virtual function-এর class দিয়ে বানানো হয়।

---

## 11. C++ vs Java vs Python ⭐

| বিষয়                        | C++                            | Java                             | Python                                      |
| ---------------------------- | ------------------------------ | -------------------------------- | ------------------------------------------- |
| Execution                    | Compiled                       | Bytecode + JVM                   | Interpreted (bytecode + VM)                 |
| Typing                       | Static                         | Static                           | **Dynamic**                                 |
| Platform                     | Source portable, binary নির্ভর | Bytecode portable                | Interpreter থাকলে portable                  |
| Pointer                      | ✅                             | Explicit pointer নেই (reference) | নেই (reference)                             |
| Memory                       | Manual / smart pointer         | **GC**                           | **Reference counting + cycle GC** (CPython) |
| Multiple inheritance (class) | ✅                             | ❌                               | ✅                                          |
| Operator overloading         | ✅                             | ❌                               | ✅                                          |
| Destructor                   | ✅                             | ❌                               | `__del__`                                   |
| Global function              | ✅                             | ❌                               | ✅                                          |
| `goto`                       | ✅                             | Reserved, ব্যবহার নেই            | ❌                                          |
| Template/Generic             | Template                       | Generics                         | Duck typing                                 |
| Block                        | `{ }`                          | `{ }`                            | **Indentation**                             |

### Argument Passing

| Language | পদ্ধতি                                                          |
| -------- | --------------------------------------------------------------- |
| C        | Pass by value                                                   |
| C++      | Value **ও** reference                                           |
| **Java** | **সবসময় pass by value** (object-এর ক্ষেত্রে reference-এর copy) |
| Python   | **Pass by object reference** (call by sharing)                  |

```python
def f(a):
    a.append(4)    # একই list বদলায়
    a = [9]        # শুধু local নাম নতুন object-এ

x = [1, 2, 3]
f(x)
print(x)           # [1, 2, 3, 4]
```

---

## 12. Exception Handling

**Exception:** _An abnormal event that occurs during execution and disrupts the normal flow._

| কাজ        | C++            | Java      | Python    |
| ---------- | -------------- | --------- | --------- |
| Try        | `try`          | `try`     | `try`     |
| Handle     | `catch`        | `catch`   | `except`  |
| Throw      | `throw`        | `throw`   | `raise`   |
| সবসময় চলে | নেই (**RAII**) | `finally` | `finally` |
| ঘোষণা      | `noexcept`     | `throws`  |           |

```java
try {
    int x = 10 / 0;
} catch (ArithmeticException e) {
    System.out.print("C");
} finally {
    System.out.print("F");
}
// CF
```

### Java Hierarchy

```text
Throwable
├── Error                    (OutOfMemoryError, StackOverflowError)
└── Exception
    ├── RuntimeException     → Unchecked (NullPointer, Arithmetic,
    │                                     ArrayIndexOutOfBounds)
    └── অন্যান্য               → Checked  (IOException, SQLException)
```

| Checked                                       | Unchecked              |
| --------------------------------------------- | ---------------------- |
| Compiler handle বা declare করতে **বাধ্য করে** | বাধ্য করে না           |
| `IOException`                                 | `NullPointerException` |

| `throw`                   | `throws`                     |
| ------------------------- | ---------------------------- |
| Exception **নিক্ষেপ** করে | Method signature-এ **ঘোষণা** |
| Body-তে                   | Header-এ                     |

| `final`                                | `finally`      | `finalize()`                                   |
| -------------------------------------- | -------------- | ---------------------------------------------- |
| Keyword: পরিবর্তন/override/inherit রোধ | Block: cleanup | Method: GC-র আগে ডাকা হতে পারে; **deprecated** |

- `finally` সাধারণত সবসময় চলে; ব্যতিক্রম: `System.exit()`, JVM crash।
- Specific `catch` আগে, general পরে (Java-তে উল্টো করলে compile error)।
- Java-তে floating `10.0 / 0` exception দেয় **না**, ফল `Infinity`।
- Python-এ `else` block চলে যখন exception **হয় না**।

---

## 13. Garbage Collection

**Garbage Collection:** _Automatic reclamation of memory occupied by objects that are no longer reachable._

- Java-তে object **eligible** হয় যখন আর **reachable** থাকে না।
- `System.gc()` শুধু **অনুরোধ**, নিশ্চয়তা নেই।
- প্রধান algorithm: **Mark-and-Sweep**, Mark-Compact, Copying, **Generational**।
- **Reference counting** একা **circular reference** পরিষ্কার করতে পারে না; CPython এজন্য অতিরিক্ত cyclic GC চালায়।
- GC থাকলেও memory leak **সম্ভব** (অপ্রয়োজনীয় object-এর reference ধরে রাখলে)।

| Java heap অংশ                     | বিষয়                      |
| --------------------------------- | -------------------------- |
| Young generation (Eden, Survivor) | নতুন object; **Minor GC**  |
| Old (Tenured) generation          | দীর্ঘজীবী object; Major GC |

---

## 14. Common Confusions & Exam Traps ⚠️

| Trap                                | সঠিক তথ্য                             |
| ----------------------------------- | ------------------------------------- |
| Constructor-এর return type `void`?  | কোনো return type নেই                  |
| Destructor overload?                | না                                    |
| Virtual constructor (C++)?          | না                                    |
| Overloading = runtime polymorphism? | না, **compile time**                  |
| Abstract class-এর pointer?          | রাখা যায়                             |
| `private` member inherit হয়?       | Object-এ থাকে, access নেই             |
| Java multiple inheritance?          | Class-এ না, interface-এ হ্যাঁ         |
| Java pass by reference?             | **না**                                |
| `b = a;` (existing object)          | Copy assignment, copy constructor নয় |
| GC মানে leak অসম্ভব?                | না                                    |

---

## 15. Important MCQs

### Q1. 🟢 Easy

Wrapping data and methods into a single unit is called —

- ক) Inheritance
- খ) Polymorphism
- গ) Encapsulation
- ঘ) Message passing

**✅ Correct Answer: গ**
**ব্যাখ্যা:** এটাই encapsulation-এর সংজ্ঞা।
**ভুল কেন:** ক property অর্জন; খ বহুরূপ; ঘ object যোগাযোগ।

### Q2. 🟢 Easy

OOP সাধারণত কোন design approach অনুসরণ করে?

- ক) Top-down
- খ) Bottom-up
- গ) শুধু Linear
- ঘ) শুধু Sequential

**✅ Correct Answer: খ**
**ব্যাখ্যা:** ছোট object থেকে বড় system গঠন।
**ভুল কেন:** ক structured-এর; গ ও ঘ design approach হিসেবে OOP-র বৈশিষ্ট্য নয়।

### Q3. 🟢 Easy

C++ class-এর member-এর default access কোনটি?

- ক) public
- খ) protected
- গ) friend
- ঘ) private

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `class`-এ default private।
**ভুল কেন:** ক `struct`-এর default; খ default নয়; গ access specifier নয়।

### Q4. 🟢 Easy

কোন function-এর কোনো return type নেই এবং object তৈরির সময় call হয়?

- ক) Constructor
- খ) Static function
- গ) Virtual function
- ঘ) Friend function

**✅ Correct Answer: ক**
**ব্যাখ্যা:** Constructor object initialize করে।
**ভুল কেন:** খ, গ, ঘ-র return type লাগে এবং স্বয়ংক্রিয়ভাবে call হয় না।

### Q5. 🟢 Easy

Function overloading কোন ধরনের polymorphism?

- ক) Runtime
- খ) Compile-time
- গ) Dynamic
- ঘ) Late binding

**✅ Correct Answer: খ**
**ব্যাখ্যা:** Compiler parameter দেখে function বাছে।
**ভুল কেন:** ক, গ, ঘ overriding/virtual-এর।

### Q6. 🟢 Easy

Java-তে class inherit করতে কোন keyword?

- ক) `implements`
- খ) `inherits`
- গ) `extends`
- ঘ) `super`

**✅ Correct Answer: গ**
**ব্যাখ্যা:** `class B extends A`।
**ভুল কেন:** ক interface-এর জন্য; খ Java keyword নয়; ঘ parent reference।

### Q7. 🟡 Medium

Multilevel inheritance কোনটি?

- ক) A → C এবং B → C
- খ) A → B → C
- গ) A → B এবং A → C
- ঘ) শুধু A → B

**✅ Correct Answer: খ**
**ব্যাখ্যা:** ধাপে ধাপে chain।
**ভুল কেন:** ক multiple; গ hierarchical; ঘ single।

### Q8. 🟡 Medium

C++-এ কোন class-এর object তৈরি করা যায় না?

- ক) শুধু constructor থাকা class
- খ) Static member থাকা class
- গ) Virtual destructor (pure নয়) থাকা class
- ঘ) Pure virtual function থাকা class

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** সেটি abstract class।
**ভুল কেন:** ক, খ, গ একা class-কে abstract করে না (ক-তে constructor public ধরা হলো)।

### Q9. 🟡 Medium

Static member function সম্পর্কে সঠিক কোনটি?

- ক) `this` pointer নেই
- খ) শুধু object দিয়ে call হয়
- গ) সরাসরি সব non-static member access করে
- ঘ) `virtual` হতে পারে

**✅ Correct Answer: ক**
**ব্যাখ্যা:** এটি কোনো নির্দিষ্ট object-এর নয়।
**ভুল কেন:** খ class নাম দিয়েও হয়; গ object ছাড়া পারে না; ঘ পারে না।

### Q10. 🟡 Medium

Java interface সম্পর্কে ভুল কোনটি?

- ক) একটি class বহু interface implement করতে পারে
- খ) Field-গুলো `public static final`
- গ) Interface-এর constructor থাকতে পারে
- ঘ) Java 8 থেকে default method রাখা যায়

**✅ Correct Answer: গ**
**ব্যাখ্যা:** Interface-এ constructor নেই।
**ভুল কেন:** (অর্থাৎ বাকিগুলো সত্য) ক বৈধ; খ implicit নিয়ম; ঘ Java 8 feature।

### Q11. 🟡 Medium

কোনটি Java-র checked exception?

- ক) `NullPointerException`
- খ) `ArithmeticException`
- গ) `ArrayIndexOutOfBoundsException`
- ঘ) `IOException`

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** Compiler handle/declare করতে বাধ্য করে।
**ভুল কেন:** ক, খ, গ `RuntimeException`-এর subclass, unchecked।

### Q12. 🟡 Medium

Diamond problem সমাধানে C++ কী ব্যবহার করে?

- ক) Virtual inheritance
- খ) Static member
- গ) Friend class
- ঘ) Function overloading

**✅ Correct Answer: ক**
**ব্যাখ্যা:** Common base-এর একটিই copy থাকে।
**ভুল কেন:** খ shared member; গ access দেয়; ঘ ambiguity-র base copy সরায় না।

### Q13. 🟡 Medium

"House – Room" সম্পর্ক, যেখানে House ধ্বংস হলে Room-ও থাকে না, হলো —

- ক) Inheritance
- খ) Aggregation
- গ) Composition
- ঘ) Polymorphism

**✅ Correct Answer: গ**
**ব্যাখ্যা:** শক্তিশালী ownership।
**ভুল কেন:** ক IS-A; খ-তে part স্বাধীন; ঘ সম্পর্ক নয়।

### Q14. 🟡 Medium

Reference counting একা কোনটি পরিষ্কার করতে পারে না?

- ক) Local object
- খ) Circular reference
- গ) String object
- ঘ) Reference শূন্য হওয়া object

**✅ Correct Answer: খ**
**ব্যাখ্যা:** পরস্পরকে ধরে রাখায় count শূন্য হয় না।
**ভুল কেন:** ক ও গ cycle না থাকলে পরিষ্কার হয়; ঘ-ই এর মূল কাজ।

### Q15. 🔴 Tricky

```cpp
struct A { A(){cout<<1;} ~A(){cout<<2;} };
struct B : A { B(){cout<<3;} ~B(){cout<<4;} };
int main() { B b; }
```

- ক) 3124
- খ) 1324
- গ) 3142
- ঘ) 1342

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** Construct: A(1), B(3); destroy: B(4), A(2)।
**ভুল কেন:** ক, গ derived আগে construct ধরে; খ destructor-এর ক্রম ভুল।

### Q16. 🔴 Tricky

```cpp
struct B { virtual void f(){cout<<"B";} void g(){cout<<"b";} };
struct D : B { void f(){cout<<"D";} void g(){cout<<"d";} };
int main() { D d; B *p = &d; p->f(); p->g(); }
```

- ক) Db
- খ) Dd
- গ) Bb
- ঘ) Bd

**✅ Correct Answer: ক**
**ব্যাখ্যা:** `f` virtual (D); `g` non-virtual (pointer type B)।
**ভুল কেন:** খ `g`-কে virtual ধরে; গ `f`-কে non-virtual ধরে; ঘ দুটোই উল্টো।

### Q17. 🔴 Tricky

```java
static int f() {
    try { return 1; }
    finally { return 2; }
}
```

`f()` কী return করে?

- ক) 1
- খ) 2
- গ) 3
- ঘ) Runtime exception

**✅ Correct Answer: খ**
**ব্যাখ্যা:** `finally`-র `return` আগেরটিকে override করে।
**ভুল কেন:** ক override উপেক্ষা; গ যোগ হয় না; ঘ কোনো exception নেই।

### Q18. 🔴 Tricky

```java
static void change(int[] a) { a[0] = 9; a = new int[]{5}; }
// int[] x = {1}; change(x); System.out.print(x[0]);
```

- ক) 1
- খ) 5
- গ) 9
- ঘ) Compile error

**✅ Correct Answer: গ**
**ব্যাখ্যা:** Reference-এর copy দিয়ে element বদলায়; পরে re-assign শুধু local।
**ভুল কেন:** ক প্রথম পরিবর্তন উপেক্ষা; খ pass by reference ধরে; ঘ code বৈধ।

### Q19. 🔴 Tricky

```cpp
class T { public: static int n; T(){n++;} T(const T&){n+=10;} };
int T::n = 0;
void h(T x) {}
int main() { T a; T b = a; h(b); T *p; cout << T::n; }
```

- ক) 3
- খ) 12
- গ) 22
- ঘ) 21

**✅ Correct Answer: ঘ**
**ব্যাখ্যা:** `a`: +1; `b = a`: +10; by value `h(b)`: +10; pointer `p` কোনো object বানায় না।
**ভুল কেন:** ক copy-কে +1 ধরে; খ `h`-এর copy ভুলে অন্য কিছু যোগ করে; গ `p`-কে object ধরে।

### Q20. 🔴 Tricky

```python
class A:
    def f(self): return "A"
class B(A):
    def f(self): return "B"
class C(A):
    def f(self): return "C"
class D(B, C): pass
print(D().f())
```

- ক) B
- খ) A
- গ) C
- ঘ) Error

**✅ Correct Answer: ক**
**ব্যাখ্যা:** MRO: D → B → C → A → object।
**ভুল কেন:** খ ও গ আগে `B`-তেই method পাওয়া যায়; ঘ MRO ambiguity দূর করে।

---

## 16. Quick Revision & Memory Tricks

- **A PIE** → Abstraction, Polymorphism, Inheritance, Encapsulation।
- Abstraction = **কী**; Encapsulation = **মোড়ক**; Data hiding = **তালা**।
- Over**load** = **same class, different parameters**; Over**ride** = **child, same signature**।
- Construct: **বাবা আগে**; Destruct: **সন্তান আগে**।
- Virtual → **object**-এর type; non-virtual → **pointer**-এর type।
- `= 0` → pure virtual → abstract class।
- Aggregation = **আলগা HAS-A**; Composition = **অবিচ্ছেদ্য HAS-A**।
- `throw` ছোড়ে, `throws` জানায়।
- **Simula** প্রথম, **Smalltalk** pure।

🎯 **Chapter সমাপ্ত।** Revision-এর জন্য প্রতিটি Part-এর "Exam Traps" table আগে পড়ুন, তারপর MCQ।
