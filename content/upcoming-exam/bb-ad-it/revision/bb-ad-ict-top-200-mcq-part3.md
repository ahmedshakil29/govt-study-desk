# BB AD (ICT) – Top 200 MCQ (Part 3: 101–150)

**বিষয়:** Computer Architecture, Programming & DSA

---

## Computer Architecture

### 101. Which is an example of a CISC architecture?

- A. ARM
- B. RISC-V
- **C. x86** ✅
- D. MIPS

**ব্যাখ্যা:** Intel ও AMD-র PC processor x86।

---

### 102. Which memory is fastest?

- **A. CPU register** ✅
- B. L1 cache
- C. RAM
- D. SSD

**ব্যাখ্যা:** Register CPU-র একদম ভেতরে।

---

### 103. Cache memory is usually built with

- **A. SRAM** ✅
- B. DRAM
- C. EEPROM
- D. Flash

**ব্যাখ্যা:** SRAM দ্রুত, refresh লাগে না।

---

### 104. Which memory needs periodic refreshing?

- A. Flash
- **B. DRAM** ✅
- C. SRAM
- D. ROM

**ব্যাখ্যা:** DRAM capacitor-এ bit রাখে।

---

### 105. Reusing recently accessed data soon is called

- **A. Temporal locality** ✅
- B. Virtual locality
- C. Spatial locality
- D. Random locality

**ব্যাখ্যা:** Loop variable বারবার ব্যবহার এর উদাহরণ।

---

### 106. In which cache mapping can a block go into any line?

- A. Segmented mapping
- B. Direct mapping
- **C. Fully associative** ✅
- D. Interleaved mapping

**ব্যাখ্যা:** Flexible কিন্তু search hardware ব্যয়বহুল।

---

### 107. Which write policy updates main memory only when the block is replaced?

- **A. Write-back** ✅
- B. Write-through
- C. No-cache
- D. Write-once-always

**ব্যাখ্যা:** Dirty bit দিয়ে পরিবর্তিত block চেনা হয়।

---

### 108. Hit ratio is 0.8, cache time 20 ns and memory time 120 ns. With simultaneous access, average time is

- A. 100 ns
- B. 28 ns
- C. 44 ns
- **D. 40 ns** ✅

**ব্যাখ্যা:** 0.8×20 + 0.2×120 = 40।

⚠️ **নোট:** Hierarchical access ধরলে 20 + 0.2×120 = 44 ns। প্রশ্নের শর্ত খেয়াল করুন।

---

### 109. How many cycles does a 5-stage pipeline need for 20 instructions without stalls?

- A. 20
- B. 100
- **C. 24** ✅
- D. 25

**ব্যাখ্যা:** k + n − 1 = 5 + 19 = 24।

---

### 110. A branch instruction mainly causes which pipeline hazard?

- A. Data hazard
- B. Memory leak
- C. Structural hazard
- **D. Control hazard** ✅

**ব্যাখ্যা:** পরের কোন instruction আসবে তা আগে জানা যায় না।

---

### 111. Which technique transfers data without CPU handling each byte?

- A. Polling
- **B. DMA** ✅
- C. Programmed I/O
- D. Interrupt-driven I/O per byte

**ব্যাখ্যা:** DMA controller সরাসরি memory-তে data পাঠায়।

---

### 112. In cycle stealing mode, the DMA controller

- A. Uses no bus
- **B. Takes the bus for one cycle at a time** ✅
- C. Holds the bus until the whole block ends
- D. Stops the CPU permanently

**ব্যাখ্যা:** CPU-র কাজ অল্প ধীর হয়, বন্ধ হয় না।

---

### 113. Which interrupt cannot be disabled by software masking?

- A. Timer disabled interrupt
- **B. Non-maskable interrupt** ✅
- C. Software exception only
- D. Maskable interrupt

**ব্যাখ্যা:** গুরুতর hardware সমস্যার জন্য NMI।

---

### 114. What is the correct basic instruction cycle?

- **A. Fetch, Decode, Execute** ✅
- B. Fetch, Execute, Decode
- C. Decode, Fetch, Execute
- D. Execute, Fetch, Decode

**ব্যাখ্যা:** প্রতিটি instruction এই ধাপে চলে।

---

### 115. How many address lines are needed to address 64 KB of byte-addressable memory?

- A. 32
- B. 64
- C. 8
- **D. 16** ✅

**ব্যাখ্যা:** 64 KB = 2^16 byte।

---

## Programming & DSA

### 116. What does the & operator give in `&x`?

- A. Value of x
- **B. Address of x** ✅
- C. Type of x
- D. Size of x

**ব্যাখ্যা:** Unary & address-of operator।

---

### 117. What is printed? `int a[]={5,10,15}; int *p=a; printf("%d",*(p+2));`

- **A. 15** ✅
- B. 5
- C. 10
- D. 7

**ব্যাখ্যা:** p+2 তৃতীয় element-কে point করে।

---

### 118. What is printed? `int x=10; int *p=&x; *p=25; printf("%d",x);`

- A. Compile error
- B. 10
- C. Address of x
- **D. 25** ✅

**ব্যাখ্যা:** Pointer দিয়ে মূল variable বদলানো হয়।

---

### 119. What is printed? `int i=5; printf("%d", i++); `

- A. Undefined
- B. 4
- **C. 5** ✅
- D. 6

**ব্যাখ্যা:** Post-increment আগে মান দেয়, পরে বাড়ায়।

---

### 120. What is printed? `printf("%d", 7/2);`

- A. 3.5
- B. 4
- **C. 3** ✅
- D. 2

**ব্যাখ্যা:** Integer division দশমিক অংশ বাদ দেয়।

---

### 121. A pointer pointing to freed memory is called a

- A. Null pointer
- B. Function pointer
- **C. Dangling pointer** ✅
- D. Void pointer

**ব্যাখ্যা:** free() করার পর NULL assign করা ভালো।

---

### 122. Which function allocates memory and initializes it to zero?

- A. realloc()
- B. malloc()
- C. free()
- **D. calloc()** ✅

**ব্যাখ্যা:** malloc() initialize করে না।

---

### 123. Which data structure is used internally for recursion?

- A. Graph
- B. Hash table
- **C. Stack** ✅
- D. Queue

**ব্যাখ্যা:** প্রতিটি call-এর frame call stack-এ থাকে।

---

### 124. `int f(int n){ if(n==0) return 0; return n+f(n-1); }` What is f(5)?

- A. 5
- **B. 15** ✅
- C. 120
- D. 10

**ব্যাখ্যা:** 5+4+3+2+1+0 = 15।

---

### 125. How many moves are needed for Tower of Hanoi with 4 disks?

- **A. 15** ✅
- B. 7
- C. 16
- D. 8

**ব্যাখ্যা:** 2^n − 1 = 15।

---

### 126. Hiding data and exposing it only through methods is

- **A. Encapsulation** ✅
- B. Inheritance
- C. Recursion
- D. Polymorphism

**ব্যাখ্যা:** private field ও public method।

---

### 127. Method overriding is an example of

- A. Data abstraction only
- B. Compile-time polymorphism
- C. Encapsulation
- **D. Run-time polymorphism** ✅

**ব্যাখ্যা:** Object-এর আসল type অনুযায়ী method চলে।

---

### 128. Which is true about an abstract class in Java?

- A. It must be final
- **B. It cannot be instantiated directly** ✅
- C. It cannot have any concrete method
- D. It cannot be inherited

**ব্যাখ্যা:** Subclass দিয়ে ব্যবহার করতে হয়।

---

### 129. A constructor is called

- **A. When an object is created** ✅
- B. Only manually after creation
- C. When a class is compiled
- D. When a program ends

**ব্যাখ্যা:** Object initialize করতে ব্যবহৃত।

---

### 130. Which data structure follows LIFO?

- A. Tree
- B. Linked list
- C. Queue
- **D. Stack** ✅

**ব্যাখ্যা:** শেষে ঢোকা element আগে বের হয়।

---

### 131. Which data structure follows FIFO?

- A. Binary tree
- B. Heap
- **C. Queue** ✅
- D. Stack

**ব্যাখ্যা:** লাইনের নিয়ম।

---

### 132. The postfix form of A+B*C is

- **A. ABC*+** ✅
- B. AB+C*
- C. +A*BC
- D. ABC+*

**ব্যাখ্যা:** * এর precedence বেশি।

---

### 133. The value of postfix expression 5 3 2 * + is

- A. 13
- B. 16
- **C. 11** ✅
- D. 10

**ব্যাখ্যা:** 3×2 = 6, 5+6 = 11।

---

### 134. Time to insert at the head of a singly linked list is

- A. O(n²)
- **B. O(1)** ✅
- C. O(n)
- D. O(log n)

**ব্যাখ্যা:** শুধু দুটি pointer বদলাতে হয়।

---

### 135. What is the maximum number of nodes in a binary tree of height 3, root height 0?

- A. 7
- **B. 15** ✅
- C. 8
- D. 16

**ব্যাখ্যা:** 2^(h+1) − 1 = 15।

---

### 136. A tree with 10 nodes has how many edges?

- A. 8
- B. 10
- C. 11
- **D. 9** ✅

**ব্যাখ্যা:** Tree-তে edge = n − 1।

---

### 137. Which traversal of a BST gives sorted order?

- A. Preorder
- B. Postorder
- C. Level order
- **D. Inorder** ✅

**ব্যাখ্যা:** Left, Root, Right।

---

### 138. Which is a self-balancing binary search tree?

- A. Expression tree
- B. Trie only
- C. Skewed tree
- **D. AVL tree** ✅

**ব্যাখ্যা:** Balance factor −1, 0, +1 রাখে।

---

### 139. BFS uses which data structure?

- **A. Queue** ✅
- B. Heap
- C. Stack
- D. Array of recursion frames

**ব্যাখ্যা:** Level ধরে ধরে visit করে।

---

### 140. DFS can be implemented using

- A. Hash only
- **B. Stack** ✅
- C. Queue only
- D. Priority queue only

**ব্যাখ্যা:** Recursion-ও stack-ই ব্যবহার করে।

---

### 141. Time complexity of BFS using an adjacency list is

- A. O(V·E)
- B. O(V²·E)
- **C. O(V+E)** ✅
- D. O(log V)

**ব্যাখ্যা:** প্রতিটি vertex ও edge সীমিত বার দেখা হয়।

---

### 142. Which algorithm finds a minimum spanning tree?

- A. Dijkstra's algorithm
- B. Binary search
- **C. Kruskal's algorithm** ✅
- D. Floyd-Warshall

**ব্যাখ্যা:** Prim-ও MST বের করে।

---

### 143. Dijkstra's algorithm may fail with

- **A. Negative edge weights** ✅
- B. Sparse graphs
- C. Directed graphs
- D. Positive weights

**ব্যাখ্যা:** Negative edge থাকলে Bellman-Ford ব্যবহার করুন।

---

### 144. Binary search requires the data to be

- A. Stored in a linked list
- **B. Sorted** ✅
- C. Unique only
- D. Of even size

**ব্যাখ্যা:** অর্ধেক বাদ দিতে ক্রম দরকার।

---

### 145. Maximum comparisons for binary search on 1024 sorted elements is

- **A. 11** ✅
- B. 512
- C. 10
- D. 1024

**ব্যাখ্যা:** floor(log2 1024) + 1 = 11।

---

### 146. Worst-case time complexity of Quick Sort is

- **A. O(n²)** ✅
- B. O(log n)
- C. O(n log n)
- D. O(n)

**ব্যাখ্যা:** খারাপ pivot বারবার পড়লে।

---

### 147. Which sorting algorithm is O(n log n) in all cases and stable?

- A. Heap Sort
- B. Quick Sort
- C. Selection Sort
- **D. Merge Sort** ✅

**ব্যাখ্যা:** অতিরিক্ত O(n) memory লাগে।

---

### 148. Which sort is efficient for a nearly sorted small array?

- A. Reverse bubble sort
- B. Heap Sort
- C. Selection Sort
- **D. Insertion Sort** ✅

**ব্যাখ্যা:** প্রায় O(n) সময়ে শেষ হয়।

---

### 149. The complexity of `for(i=1;i<n;i=i*2)` is

- A. O(n)
- B. O(1)
- **C. O(log n)** ✅
- D. O(n²)

**ব্যাখ্যা:** i প্রতিবার দ্বিগুণ হয়।

---

### 150. Which has the slowest growth rate?

- A. O(n²)
- B. O(n)
- **C. O(log n)** ✅
- D. O(n log n)

**ব্যাখ্যা:** Input বাড়লেও কাজ খুব ধীরে বাড়ে।

---
