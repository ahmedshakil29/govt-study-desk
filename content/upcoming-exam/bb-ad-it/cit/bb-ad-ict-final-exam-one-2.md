# Final Exam One

### 01. What is the output of the following C code? `int i; if (printf("4")) i = 6; else i = 1; printf("%d", i);`

- A. 41
- B. 1
- **C. 46** ✅
- D. 6

**ব্যাখ্যা:** `printf("4")` screen-এ `4` print করে এবং print হওয়া character সংখ্যা (`1`) return করে। `1` মানে true, তাই `i = 6` হয়।

**ঘটনাক্রম:**

1. `if` condition-এর `printf` থেকে `4` print হয়।
2. Return value `1` (true), তাই `i = 6`।
3. শেষ `printf` থেকে `6` print হয়, মোট output `46`।

---

### 02. How many times will the loop iterate? `for (i = 1; i != 9; i += 2) printf("%d", i);`

- A. Infinite
- B. 9
- **C. 4** ✅
- D. 5

**ব্যাখ্যা:** `i`-এর মান 2 করে বাড়ে। `i = 9` হলে condition false হয়ে loop থামে।

**সমাধান:**

```text
i = 1  → 1 != 9 (true)   iteration 1
i = 3  → 3 != 9 (true)   iteration 2
i = 5  → 5 != 9 (true)   iteration 3
i = 7  → 7 != 9 (true)   iteration 4
i = 9  → 9 != 9 (false)  loop শেষ
মোট iteration = 4
```

---

### 03. Which statement terminates a loop immediately in C?

- A. continue
- B. exit loop
- C. return only
- **D. break** ✅

**ব্যাখ্যা:** `break` statement সবচেয়ে ভেতরের loop বা `switch` থেকে সাথে সাথে বের করে দেয়।

**ভুল অপশন:** `continue` শুধু বর্তমান iteration skip করে। `exit loop` C-তে কোনো statement নয়। `return` পুরো function থেকে বের হয়।

---

### 04. Suppose a C program has the floating constant 2.5. What is the best way to treat it as a float data type?

- A. 2.5d
- B. float(2.5)
- **C. 2.5f** ✅
- D. (double)2.5

**ব্যাখ্যা:** C-তে suffix ছাড়া `2.5` হলো `double`। শেষে `f` বা `F` দিলে সেটি `float` constant হয়।

**ভুল অপশন:** `float(2.5)` হলো C++ style, C-তে valid নয়। `(double)2.5` `double`-ই থাকে।

---

### 05. What is the output of: `char *s = "Computer"; printf("%d", strlen(s));`

- A. 9
- B. 7
- C. Undefined
- **D. 8** ✅

**ব্যাখ্যা:** `strlen()` null character `\0` বাদ দিয়ে character গণনা করে। `C-o-m-p-u-t-e-r` = 8।

⚠️ **নোট:** `strlen()` `size_t` return করে, তাই standard অনুযায়ী `%zu` ব্যবহার করা উচিত। MCQ-তে intended answer `8`।

---

### 06. The statement `printf("%d", 4 ? 0 ? 3 : 8 : 5);` prints

- **A. 8** ✅
- B. 3
- C. 5
- D. 0

**ব্যাখ্যা:** Nested ternary operator ডান দিক থেকে group হয়: `4 ? (0 ? 3 : 8) : 5`।

**সমাধান:**

```text
4 ? (0 ? 3 : 8) : 5
4 হলো true, তাই ভেতরের অংশ evaluate হবে
0 ? 3 : 8
0 হলো false, তাই result = 8
```

---

### 07. `#define SQ(x) x*x` What is printed by `printf("%d", SQ(4+1));`

- **A. 9** ✅
- B. 16
- C. 10
- D. 25

**ব্যাখ্যা:** Macro শুধু text replacement করে, argument আগে হিসাব করে না।

**সমাধান:**

```text
SQ(4+1)
= 4+1*4+1
= 4+4+1
= 9
```

⚠️ **নোট:** `25` পেতে হলে লিখতে হবে `#define SQ(x) ((x)*(x))`।

---

### 08. Which keyword is used to define a function in Python?

- **A. def** ✅
- B. function
- C. define
- D. func

**ব্যাখ্যা:** Python-এ `def` keyword দিয়ে function define করা হয়, যেমন `def add(a, b):`।

---

### 09. What is the time complexity of inserting a new node at the beginning of a singly linked list?

- A. O(n)
- B. O(n²)
- C. O(log n)
- **D. O(1)** ✅

**ব্যাখ্যা:** শুধু new node-এর `next`-এ পুরনো head বসিয়ে head update করতে হয়। কোনো traversal লাগে না।

---

### 10. Keys 8, 3, 10, 1, 6 are inserted into an empty BST. Its inorder traversal is

- A. 10, 8, 6, 3, 1
- B. 8, 3, 1, 6, 10
- **C. 1, 3, 6, 8, 10** ✅
- D. 1, 6, 3, 10, 8

**ব্যাখ্যা:** BST-র inorder traversal (Left → Root → Right) সবসময় ascending order দেয়।

**ভুল অপশন:** `8, 3, 1, 6, 10` হলো preorder। `1, 6, 3, 10, 8` হলো postorder।

---

### 11. Which data structure is required to check whether an expression has balanced parentheses?

- A. Queue
- B. Tree
- **C. Stack** ✅
- D. Array only

**ব্যাখ্যা:** Opening bracket push করা হয়, closing bracket পেলে pop করে match করা হয়। এটি LIFO নিয়ম।

---

### 12. Keys 12, 5, 18, 2, 9, 15, 20, 1 are inserted into an empty BST. How many nodes are in the left subtree of the root?

- A. 3
- B. 7
- **C. 4** ✅
- D. 5

**ব্যাখ্যা:** Root হলো প্রথম key `12`। `12`-এর চেয়ে ছোট সব key left subtree-তে যায়।

**সমাধান:**

```text
Root = 12
12-এর চেয়ে ছোট key: 5, 2, 9, 1
Left subtree-র node সংখ্যা = 4
```

---

### 13. A binary tree has root 20, left child 10 and right child 30. Its post-order traversal is

- A. 30, 10, 20
- **B. 10, 30, 20** ✅
- C. 20, 10, 30
- D. 10, 20, 30

**ব্যাখ্যা:** Post-order হলো Left → Right → Root, অর্থাৎ `10, 30, 20`।

**ভুল অপশন:** `20, 10, 30` হলো preorder। `10, 20, 30` হলো inorder।

---

### 14. What is the maximum number of edges in a simple graph with 6 vertices?

- **A. 15** ✅
- B. 6
- C. 12
- D. 30

**ব্যাখ্যা:** Simple undirected graph-এ প্রতি জোড়া vertex-এর মধ্যে সর্বোচ্চ একটি edge থাকে।

**সমাধান:**

```text
Maximum edges = n(n − 1) / 2
= 6 × 5 / 2
= 30 / 2
= 15
```

⚠️ **নোট:** Directed graph হলে (self-loop ছাড়া) উত্তর হতো `30`।

---

### 15. Keys 25, 10, 12, 15, 30, 28, 35 are inserted into an empty BST. What is its height (maximum distance of a leaf from the root)?

- A. 2
- B. 6
- **C. 3** ✅
- D. 4

**ব্যাখ্যা:** Root থেকে সবচেয়ে দূরের leaf পর্যন্ত edge সংখ্যাই height।

**সমাধান:**

```text
Root = 25
10 → 25-এর left
12 → 10-এর right
15 → 12-এর right
30 → 25-এর right
28 → 30-এর left
35 → 30-এর right
দীর্ঘতম path: 25 → 10 → 12 → 15
Height = 3
```

---

### 16. The value of the postfix expression `4 5 + 3 *` is

- A. 19
- B. 23
- **C. 27** ✅
- D. 17

**ব্যাখ্যা:** Postfix-এ operand stack-এ push হয়, operator পেলে উপরের দুটি pop করে হিসাব হয়।

**সমাধান:**

```text
Push 4          Stack: 4
Push 5          Stack: 4, 5
+  → 4 + 5 = 9  Stack: 9
Push 3          Stack: 9, 3
*  → 9 × 3 = 27 Stack: 27
```

---

### 17. Which sorting algorithm is best suited to sort a random linked list with minimum time complexity?

- A. Heap sort
- **B. Merge sort** ✅
- C. Quick sort
- D. Insertion sort

**ব্যাখ্যা:** Merge sort-এ random access লাগে না এবং worst case-এও `O(n log n)`।

**ভুল অপশন:** Heap sort-এ random access দরকার। Quick sort-এর worst case `O(n²)`। Insertion sort average case-এ `O(n²)`।

---

### 18. Which data structure is used for Breadth First Traversal of a graph?

- **A. Queue** ✅
- B. Stack
- C. Array
- D. Tree

**ব্যাখ্যা:** BFS level by level চলে, তাই FIFO অর্থাৎ Queue ব্যবহার হয়।

**ভুল অপশন:** Stack ব্যবহার হয় DFS-এ।

---

### 19. Which of the following correctly describes bubble sort?

- A. It repeatedly selects the smallest element
- B. It divides the list in halves and merges them
- C. It inserts each element into the sorted part
- **D. It repeatedly compares adjacent elements and swaps them if they are out of order** ✅

**ব্যাখ্যা:** Bubble sort পাশাপাশি দুটি element compare করে ভুল order-এ থাকলে swap করে।

**ভুল অপশন:** A = Selection sort, B = Merge sort, C = Insertion sort।

---

### 20. What is the time complexity of binary search?

- A. O(n log n)
- **B. O(log n)** ✅
- C. O(1)
- D. O(n)

**ব্যাখ্যা:** প্রতি ধাপে search space অর্ধেক হয়। Array অবশ্যই sorted হতে হবে।

⚠️ **নোট:** এটি worst ও average case। Best case `O(1)`।

---

### 21. For randomized quicksort (random pivot), the average-case and worst-case time complexities are

- **A. O(n log n) and O(n²)** ✅
- B. O(n log n) and O(n)
- C. O(n²) and O(n²)
- D. O(n) and O(n²)

**ব্যাখ্যা:** Random pivot খারাপ partition-এর সম্ভাবনা কমায়, তাই expected time `O(n log n)`। তবে worst case `O(n²)`-ই থাকে।

---

### 22. Which of the following algorithms uses divide and conquer?

- A. Bubble sort
- B. Selection sort
- **C. Merge sort** ✅
- D. Linear search

**ব্যাখ্যা:** Merge sort array-কে ভাগ করে (divide), আলাদাভাবে sort করে (conquer) এবং merge করে।

---

### 23. Solve `T(n) = 2T(n/2) + n`.

- **A. Θ(n log n)** ✅
- B. Θ(n²)
- C. Θ(log n)
- D. Θ(n)

**ব্যাখ্যা:** Master Theorem-এর Case 2 প্রযোজ্য। এটি Merge sort-এর recurrence।

**সমাধান:**

```text
a = 2, b = 2, f(n) = n
n^(log_b a) = n^(log₂ 2) = n
f(n) = Θ(n), তাই Case 2
T(n) = Θ(n log n)
```

---

### 24. How many swaps does bubble sort need to sort `3, 1, 2` in ascending order?

- A. 1
- B. 6
- **C. 2** ✅
- D. 3

**ব্যাখ্যা:** পাশাপাশি element ভুল order-এ থাকলেই কেবল swap হয়।

**সমাধান:**

```text
শুরু: 3, 1, 2
3 > 1 → swap → 1, 3, 2   (swap 1)
3 > 2 → swap → 1, 2, 3   (swap 2)
মোট swap = 2
```

---

### 25. Which sorting algorithm is the best choice for an almost sorted array?

- A. Merge sort
- B. Selection sort
- C. Heap sort
- **D. Insertion sort** ✅

**ব্যাখ্যা:** প্রায় sorted data-তে shift খুব কম লাগে, তাই Insertion sort প্রায় `O(n)` সময়ে কাজ করে।

---

### 26. Which of the following is a greedy algorithm?

- A. Floyd-Warshall algorithm
- B. Merge sort
- C. Bellman-Ford algorithm
- **D. Kruskal's algorithm** ✅

**ব্যাখ্যা:** Kruskal প্রতি ধাপে cycle তৈরি না করা সবচেয়ে কম weight-এর edge বেছে নিয়ে MST বানায়।

**ভুল অপশন:** Floyd-Warshall ও Bellman-Ford হলো Dynamic Programming। Merge sort হলো Divide and Conquer।

---

### 27. Which SQL command is used to retrieve data from a database?

- A. UPDATE
- B. INSERT
- C. DELETE
- **D. SELECT** ✅

**ব্যাখ্যা:** `SELECT` দিয়ে table থেকে data পড়া হয়।

---

### 28. Which SQL clause is used to filter rows in a query?

- A. ORDER BY
- **B. WHERE** ✅
- C. SELECT
- D. GROUP BY

**ব্যাখ্যা:** `WHERE` condition অনুযায়ী row filter করে।

⚠️ **নোট:** Group filter করতে `HAVING` ব্যবহার হয়।

---

### 29. Which normal form is used to remove partial dependency?

- **A. Second Normal Form (2NF)** ✅
- B. None of the above
- C. Third Normal Form (3NF)
- D. First Normal Form (1NF)

**ব্যাখ্যা:** 2NF-এ non-key attribute পুরো primary key-র উপর নির্ভরশীল হতে হয়।

**ভুল অপশন:** 1NF atomic value নিশ্চিত করে। 3NF transitive dependency দূর করে।

---

### 30. Which symbol is used as a wildcard in the SQL LIKE operator?

- **A. %** ✅
- B. @
- C. #
- D. &

**ব্যাখ্যা:** `%` শূন্য বা তার বেশি যেকোনো character বোঝায়।

⚠️ **নোট:** ঠিক একটি character-এর জন্য `_` ব্যবহার হয়।

---

### 31. Which SQL command gives a user permission to access a table?

- **A. GRANT** ✅
- B. COMMIT
- C. CREATE
- D. REVOKE

**ব্যাখ্যা:** `GRANT` permission দেয়। এটি DCL command।

**ভুল অপশন:** `REVOKE` permission ফিরিয়ে নেয়। `COMMIT` transaction save করে।

---

### 32. Which key uniquely identifies each row of a table and cannot be NULL?

- A. Composite attribute
- B. Index only
- **C. Primary key** ✅
- D. Foreign key

**ব্যাখ্যা:** Primary key unique এবং NOT NULL।

**ভুল অপশন:** Foreign key অন্য table-কে reference করে এবং NULL হতে পারে।

---

### 33. In an ER diagram, a relationship is represented by a

- A. Circle
- **B. Diamond** ✅
- C. Rectangle
- D. Ellipse

**ব্যাখ্যা:** ER diagram-এ relationship বোঝাতে Diamond ব্যবহার হয়।

**ভুল অপশন:** Rectangle = Entity, Ellipse = Attribute।

---

### 34. Which SQL command removes all rows of a table but keeps the table structure?

- A. DELETE DATABASE
- B. DROP
- **C. TRUNCATE** ✅
- D. ALTER

**ব্যাখ্যা:** `TRUNCATE` সব row দ্রুত মুছে দেয় কিন্তু structure রেখে দেয়।

**ভুল অপশন:** `DROP` structure-সহ table মুছে ফেলে। `ALTER` structure পরিবর্তন করে।

---

### 35. How many layers are there in the OSI model?

- **A. 7** ✅
- B. 4
- C. 5
- D. 6

**ব্যাখ্যা:** Physical, Data Link, Network, Transport, Session, Presentation, Application: মোট 7টি।

⚠️ **নোট:** TCP/IP model-এ সাধারণত 4টি layer ধরা হয়।

---

### 36. Routing is performed at which layer of the OSI model?

- A. Physical layer
- **B. Network layer** ✅
- C. Transport layer
- D. Data Link layer

**ব্যাখ্যা:** Network layer (Layer 3) IP address দেখে packet-এর path নির্ধারণ করে।

---

### 37. What is the default port number of HTTPS?

- A. 21
- B. 80
- C. 25
- **D. 443** ✅

**ব্যাখ্যা:** HTTPS port `443` ব্যবহার করে।

**ভুল অপশন:** `21` = FTP, `80` = HTTP, `25` = SMTP।

---

### 38. DNS is used to

- A. Assign IP addresses automatically
- **B. Convert a domain name into an IP address** ✅
- C. Filter packets
- D. Encrypt traffic

**ব্যাখ্যা:** DNS domain name-কে IP address-এ resolve করে।

**ভুল অপশন:** Automatic IP দেয় DHCP। Packet filter করে Firewall।

---

### 39. What is the broadcast address of `192.168.5.70/26`?

- A. 192.168.5.126
- **B. 192.168.5.127** ✅
- C. 192.168.5.63
- D. 192.168.5.255

**ব্যাখ্যা:** `/26` মানে subnet mask `255.255.255.192`।

**সমাধান:**

```text
Host bit = 32 − 26 = 6
Block size = 2^6 = 64
Subnet range: 0–63, 64–127, 128–191, 192–255
70 পড়ে 64–127 range-এ
Network address = 192.168.5.64
Broadcast address = 192.168.5.127
```

---

### 40. How many usable host addresses are there in a `/28` network?

- A. 15
- B. 30
- C. 16
- **D. 14** ✅

**ব্যাখ্যা:** Network ও broadcast address host-কে দেওয়া যায় না।

**সমাধান:**

```text
Host bit = 32 − 28 = 4
মোট address = 2^4 = 16
Usable host = 16 − 2 = 14
```

---

### 41. Which of the following is a private IP address?

- A. 8.8.4.4
- B. 100.1.1.1
- C. 11.0.0.1
- **D. 172.20.1.5** ✅

**ব্যাখ্যা:** Private range: `10.0.0.0/8`, `172.16.0.0/12` (172.16–172.31), `192.168.0.0/16`।

---

### 42. What is the first message sent by a DHCP client?

- A. Acknowledge
- B. Offer
- **C. Discover** ✅
- D. Request

**ব্যাখ্যা:** Client প্রথমে DHCP server খুঁজতে `Discover` broadcast করে।

**ঘটনাক্রম:**

**DORA:**
1. Discover (client)
2. Offer (server)
3. Request (client)
4. Acknowledge (server)

---

### 43. A switch forwards frames using the

- A. DNS cache
- B. IP routing table only
- **C. MAC address table** ✅
- D. Port number list

**ব্যাখ্যা:** Layer 2 switch destination MAC address দেখে নির্দিষ্ট port-এ frame পাঠায়।

---

### 44. What is the primary function of Network Address Translation (NAT)?

- **A. Convert private IP addresses into public IP addresses** ✅
- B. Block viruses
- C. Assign MAC addresses
- D. Encrypt network traffic

**ব্যাখ্যা:** NAT private IP-কে public IP-তে রূপান্তর করে internet access দেয় এবং IPv4 address সাশ্রয় করে।

---

### 45. The CIA triad stands for

- A. Confidentiality, Identity, Authorization
- B. Control, Identity, Access
- C. Cipher, Integrity, Authentication
- **D. Confidentiality, Integrity, Availability** ✅

**ব্যাখ্যা:** Information security-র তিনটি মূল লক্ষ্য: Confidentiality (গোপনীয়তা), Integrity (অখণ্ডতা), Availability (প্রাপ্যতা)।

---

### 46. A DoS attack mainly affects which goal of the CIA triad?

- A. Authentication
- B. Integrity
- **C. Availability** ✅
- D. Confidentiality

**ব্যাখ্যা:** DoS attack server-কে অতিরিক্ত request দিয়ে ব্যস্ত রাখে, ফলে আসল user service পায় না।

---

### 47. Which of the following is mainly used to check the integrity of a file?

- A. A proxy
- **B. A hash function** ✅
- C. A VPN
- D. A firewall

**ব্যাখ্যা:** File বদলালে hash value বদলে যায়, যেমন SHA-256।

---

### 48. What is a firewall?

- **A. A network security system that filters traffic using rules** ✅
- B. A device for printing documents
- C. A device for storing data
- D. A software for creating presentations

**ব্যাখ্যা:** Firewall নির্দিষ্ট rule অনুযায়ী incoming ও outgoing traffic allow বা block করে।

---

### 49. Which statement about IDS and IPS is correct?

- A. Both only block
- **B. IDS detects and alerts; IPS detects and blocks** ✅
- C. Both only alert
- D. IDS blocks, IPS only alerts

**ব্যাখ্যা:** IDS (Intrusion Detection System) সতর্ক করে। IPS (Intrusion Prevention System) সরাসরি বাধা দেয়।

---

### 50. Which of the following is a passive attack?

- A. Replay attack
- **B. Packet sniffing** ✅
- C. DoS
- D. IP spoofing

**ব্যাখ্যা:** Passive attack data পরিবর্তন করে না, শুধু পর্যবেক্ষণ করে।

**ভুল অপশন:** Replay, DoS ও IP spoofing হলো active attack।

---

### 51. Which malware spreads by itself across a network without needing a host file?

- A. Virus
- **B. Worm** ✅
- C. Trojan
- D. Adware

**ব্যাখ্যা:** Worm নিজে নিজে copy হয়ে network-এ ছড়ায়।

**ভুল অপশন:** Virus-এর host file লাগে। Trojan দরকারি software সেজে আসে। Adware বিজ্ঞাপন দেখায়।

---

### 52. Which cryptographic algorithm is asymmetric?

- A. Triple DES
- B. AES
- C. DES
- **D. RSA** ✅

**ব্যাখ্যা:** RSA public key ও private key জোড়া ব্যবহার করে।

**ভুল অপশন:** DES, Triple DES ও AES হলো symmetric।

---

### 53. If the time quantum of round-robin scheduling becomes very large, the algorithm degenerates into

- **A. First-Come-First-Served (FCFS)** ✅
- B. Priority scheduling
- C. Shortest Job First
- D. Shortest Time Remaining

**ব্যাখ্যা:** Quantum খুব বড় হলে প্রতিটি process এক বারেই শেষ হয়, তাই arrival order অনুযায়ী চলে।

---

### 54. Which of the following is NOT a necessary condition for deadlock?

- **A. Preemption** ✅
- B. Circular wait
- C. Hold and wait
- D. Mutual exclusion

**ব্যাখ্যা:** Deadlock-এর শর্ত হলো **No** preemption, Preemption নয়।

⚠️ **নোট:** চারটি শর্ত: Mutual exclusion, Hold and wait, No preemption, Circular wait।

---

### 55. Thrashing in an operating system means

- **A. Excessive paging that slows the system** ✅
- B. CPU overheating
- C. A virus attack
- D. A deadlock between processes

**ব্যাখ্যা:** যথেষ্ট frame না থাকলে বারবার page fault হয় এবং system execution-এর চেয়ে paging-এ বেশি সময় দেয়।

---

### 56. Paging divides memory into

- A. Variable-size blocks
- **B. Fixed-size blocks** ✅
- C. Files
- D. Only two parts

**ব্যাখ্যা:** Physical memory-র fixed-size block হলো frame, logical memory-র হলো page।

**ভুল অপশন:** Variable-size block ব্যবহার হয় Segmentation-এ।

---

### 57. Which of the following memories needs refreshing?

- A. SRAM
- **B. DRAM** ✅
- C. ROM
- D. All of them

**ব্যাখ্যা:** DRAM capacitor-এ data রাখে। Charge leak করে বলে নিয়মিত refresh লাগে।

**ভুল অপশন:** SRAM flip-flop ব্যবহার করে। ROM non-volatile।

---

### 58. Which of the following is at the top (fastest) of the memory hierarchy?

- A. Secondary storage
- **B. Registers** ✅
- C. Magnetic tape
- D. Main memory

**ব্যাখ্যা:** Registers CPU-র ভেতরে থাকে, তাই সবচেয়ে দ্রুত।

**ঘটনাক্রম:**

দ্রুত থেকে ধীর: Registers → Cache → Main memory → Secondary storage → Magnetic tape

---

### 59. Which RAID level gives the highest speed at the cost of reliability?

- A. RAID 5
- **B. RAID 0** ✅
- C. RAID 6
- D. RAID 1

**ব্যাখ্যা:** RAID 0 শুধু striping করে। Redundancy নেই, তাই একটি disk নষ্ট হলে সব data হারায়।

**ভুল অপশন:** RAID 1 = mirroring, RAID 5 = single parity, RAID 6 = double parity।

---

### 60. Which gate is called a universal gate?

- A. OR
- **B. NAND** ✅
- C. XOR
- D. AND

**ব্যাখ্যা:** শুধু NAND gate দিয়ে যেকোনো logic function বানানো যায়।

⚠️ **নোট:** NOR-ও universal gate, তবে অপশনে নেই।

---

### 61. The word length of a computer is measured in

- A. Millimeters
- B. Metres
- **C. Bits** ✅
- D. Pixels

**ব্যাখ্যা:** CPU একবারে যত bit process করতে পারে সেটিই word length, যেমন 32-bit বা 64-bit।

---

### 62. Which OOP feature allows the same operation to behave differently depending on the object?

- A. Abstraction
- B. Inheritance
- C. Encapsulation
- **D. Polymorphism** ✅

**ব্যাখ্যা:** Polymorphism মানে বহুরূপতা, যেমন method overriding।

---

### 63. Which OOP characteristic binds data and methods together as one unit?

- A. Projection
- **B. Encapsulation** ✅
- C. Polymorphism
- D. Inheritance

**ব্যাখ্যা:** Encapsulation data ও method-কে class-এর ভেতরে একত্র করে এবং access নিয়ন্ত্রণ করে।

---

### 64. Testing done by real users in the real environment with actual data is

- A. Alpha testing
- B. Smoke testing
- C. Unit testing
- **D. Beta testing** ✅

**ব্যাখ্যা:** Beta testing release-এর আগে real user-রা নিজেদের environment-এ করে।

**ভুল অপশন:** Alpha testing developer-এর site-এ হয়। Unit testing আলাদা module পরীক্ষা করে। Smoke testing মূল function চলে কি না দেখে।

---

### 65. Which SDLC model is built around risk analysis in every cycle?

- A. Big bang model
- B. Waterfall model
- C. Code-and-fix model
- **D. Spiral model** ✅

**ব্যাখ্যা:** Spiral model-এর প্রতিটি cycle-এ risk analysis করা হয়।

---

### 66. Which programming languages are traditionally associated with Artificial Intelligence?

- A. HTML and CSS
- B. SQL and XML
- C. COBOL and FORTRAN
- **D. LISP and PROLOG** ✅

**ব্যাখ্যা:** LISP (symbolic processing) ও PROLOG (logic programming) classic AI language।

---

### 67. In the A* search algorithm, the evaluation function is

- **A. f(n) = g(n) + h(n)** ✅
- B. f(n) = h(n) only
- C. f(n) = g(n) − h(n)
- D. f(n) = g(n) × h(n)

**ব্যাখ্যা:** `g(n)` = start থেকে n পর্যন্ত actual cost। `h(n)` = n থেকে goal পর্যন্ত estimated cost।

**ভুল অপশন:** শুধু `h(n)` ব্যবহার করে Greedy Best-First Search।

---

### 68. Book : Cover :: Painting : ?

- A. Wall
- B. Example
- **C. Frame** ✅
- D. Colour

**ব্যাখ্যা:** Cover যেমন Book-কে ঘিরে রক্ষা করে, Frame তেমনি Painting-কে।

---

### 69. 13 : 169 :: 17 : ?

- A. 259
- B. 279
- C. 299
- **D. 289** ✅

**ব্যাখ্যা:** দ্বিতীয় সংখ্যাটি প্রথমটির square।

**সমাধান:**

```text
13² = 169
17² = 289
```

---

### 70. What comes next in the series `2, 6, 12, 20, 30, ?`

- A. 44
- B. 36
- **C. 42** ✅
- D. 40

**ব্যাখ্যা:** পার্থক্য প্রতিবার 2 করে বাড়ে।

**সমাধান:**

```text
6 − 2 = 4
12 − 6 = 6
20 − 12 = 8
30 − 20 = 10
পরের পার্থক্য = 12
পরের পদ = 30 + 12 = 42
```
