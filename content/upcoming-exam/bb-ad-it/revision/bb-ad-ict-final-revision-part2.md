# BB AD (ICT) – Final Short Revision (Part 2)

**Programming & DSA · Cyber Security · Digital Electronics · Banking IT & Emerging Tech**

---

# ৫. Programming & DSA

## 5.1 C Pointer & Array

**Definition:** *A pointer is a variable that stores the memory address of another variable.* বাড়ি না নিয়ে বাড়ির ঠিকানা রাখা।
**Array:** *A collection of same-type elements in contiguous memory.* পাশাপাশি সাজানো locker।

```c
int a[3] = {10, 20, 30};
int *p = a;              // p = &a[0]
printf("%d", *(p + 1));  // 20
printf("%d", *p + 1);    // 11
```

> 🔥 `a[i] == *(a+i) == i[a]`
> 🔥 `&` = address, `*` = value at address
> 🔥 Array name-কে নতুন address assign করা যায় না (`a++` ভুল)
> 🔥 Dangling pointer = free করা memory-কে point করে

## 5.2 Recursion

**Definition:** *Recursion is when a function calls itself, with a base case to stop.* আয়নার ভেতর আয়না, তবে থামার শর্তসহ।

```c
int fact(int n) {
    if (n <= 1) return 1;        // base case
    return n * fact(n - 1);
}
// fact(4) = 4*3*2*1 = 24
```

> 🔥 Recursion **Stack** ব্যবহার করে · Base case না থাকলে Stack Overflow
> 🔥 Tower of Hanoi move = **2ⁿ − 1**

## 5.3 OOP Concepts

**Definition:** *OOP organizes a program around objects that contain data and methods.* Class = নকশা, Object = নকশা থেকে বানানো বাড়ি।

| Concept | মানে | ব্যাংক উদাহরণ |
|---|---|---|
| Encapsulation | Data ও method একসাথে, সরাসরি access বন্ধ | balance private, `deposit()` দিয়ে বদল |
| Abstraction | জটিলতা লুকানো | ATM-এ শুধু button দেখেন |
| Inheritance | Parent-এর গুণ পাওয়া | SavingsAccount extends Account |
| Polymorphism | এক নাম, ভিন্ন আচরণ | `calculateInterest()` account অনুযায়ী |

> 🔥 Overloading = compile-time · Overriding = run-time
> 🔥 Abstract class-এর object বানানো যায় না

## 5.4 Stack, Queue, Linked List

| Structure | নিয়ম | Operation | উদাহরণ |
|---|---|---|---|
| Stack | LIFO | push, pop | Undo, browser Back |
| Queue | FIFO | enqueue, dequeue | ব্যাংকের token line |
| Linked List | Node = data + pointer | insert, delete | Music playlist |

- Queue-এর ধরন: Circular, Priority, Deque
- **Array vs Linked List:** access O(1) বনাম O(n)। শুরুতে insert O(n) বনাম O(1)।

> 🔥 Infix → Postfix: **Stack** · `(A+B)*C` → `AB+C*`

## 5.5 Tree

**Definition:** *A tree is a hierarchical, connected, acyclic data structure.* Computer-এর folder structure।

**BST:** বামে ছোট, ডানে বড়। Insert: 50, 30, 70, 20, 40

```
        50
       /  \
     30    70
    /  \
  20    40
```

| Traversal | ক্রম | ফল |
|---|---|---|
| Inorder | Left, Root, Right | 20 30 40 50 70 |
| Preorder | Root, Left, Right | 50 30 20 40 70 |
| Postorder | Left, Right, Root | 20 40 30 70 50 |

> 🔥 BST-র inorder সবসময় **sorted**
> 🔥 n node → n−1 edge · Level L-এ সর্বোচ্চ 2^L node (root = 0)
> 🔥 AVL balance factor: −1, 0, +1

## 5.6 Graph, BFS, DFS

**Definition:** *A graph is a set of vertices connected by edges.* শহর ও রাস্তা।

Edge: A–B, A–C, B–D, C–E

| বিষয় | BFS | DFS |
|---|---|---|
| ধরন | Level ধরে | গভীরে আগে |
| Structure | **Queue** | **Stack** / recursion |
| A থেকে ক্রম | A B C D E | A B D C E |
| ব্যবহার | Unweighted shortest path | Cycle detection, topological sort |

> 🔥 Time: O(V+E) (adjacency list)
> 🔥 Dijkstra = shortest path (negative edge নয়) · Prim, Kruskal = MST

## 5.7 Sorting & Searching

| Sort | Best | Average | Worst | Stable |
|---|---|---|---|---|
| Bubble (optimized) | O(n) | O(n²) | O(n²) | ✅ |
| Selection | O(n²) | O(n²) | O(n²) | ❌ |
| Insertion | O(n) | O(n²) | O(n²) | ✅ |
| Merge | O(n log n) | O(n log n) | O(n log n) | ✅ |
| Quick | O(n log n) | O(n log n) | O(n²) | ❌ |
| Heap | O(n log n) | O(n log n) | O(n log n) | ❌ |

- **Linear Search:** একটি একটি করে, O(n)
- **Binary Search:** মাঝখান থেকে অর্ধেক বাদ, O(log n)। Dictionary-তে শব্দ খোঁজা।

> 🔥 Binary search-এর শর্ত: data **sorted**
> 🔥 Merge ও Quick = Divide and Conquer

## 5.8 Big O Notation

**Definition:** *Big O describes the upper bound of an algorithm's growth as input size increases.*

`O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)`

```c
for (i = 1; i < n; i *= 2)   // O(log n)
for (i = 0; i < n; i++)
  for (j = 0; j < n; j++)    // O(n²)
```

---

# ৬. Cyber Security

## 6.1 CIA Triad

| অংশ | মানে | রক্ষার উপায় | ব্যাংক উদাহরণ |
|---|---|---|---|
| Confidentiality | অনুমতি ছাড়া কেউ দেখবে না | Encryption | PIN গোপন |
| Integrity | Data বদলাবে না | Hashing | Transfer amount অপরিবর্তিত |
| Availability | দরকারে পাওয়া যাবে | Backup, redundancy | ATM সচল থাকা |

> 🔥 DDoS আঘাত করে **Availability**-তে
> 🔥 AAA = Authentication, Authorization, Accounting

## 6.2 Encryption – Decryption

**Definition:** *Encryption converts plaintext into ciphertext using a key; decryption reverses it.*

| বিষয় | Symmetric | Asymmetric |
|---|---|---|
| Key | একটি | Public + Private |
| Speed | দ্রুত | ধীর |
| উদাহরণ | AES, DES, 3DES | RSA, ECC |

**উদাহরণ:** HTTPS-এ asymmetric পদ্ধতিতে key ঠিক হয়, তারপর data যায় symmetric-এ।

> 🔥 AES block 128 bit, key 128/192/256 · DES key 56 bit
> 🔥 **Hashing one-way** (SHA-256), encryption two-way
> 🔥 Diffie-Hellman = key exchange

## 6.3 Digital Signature & PKI

**Definition:** *A digital signature verifies the sender's identity and the message's integrity.*

- **Sign:** Message-এর hash → sender-এর **Private key**
- **Verify:** sender-এর **Public key**
- **PKI:** Certificate দেওয়া ও যাচাইয়ের পুরো ব্যবস্থা (CA, RA, Certificate, CRL)

**উদাহরণ:** CA হলো passport office-এর মতো, যে পরিচয় certify করে।

> 🔥 Confidentiality: **receiver-এর public key** দিয়ে encrypt
> 🔥 Signature: **sender-এর private key** দিয়ে sign
> 🔥 Signature দেয় Authentication, Integrity, **Non-repudiation** (Confidentiality নয়)
> 🔥 Certificate standard: **X.509** · বাংলাদেশে CA নিয়ন্ত্রক: **CCA**

## 6.4 Firewall, IDS, IPS

| বিষয় | কাজ | তুলনা |
|---|---|---|
| Firewall | Rule দেখে traffic allow/block | গেটের দারোয়ান |
| IDS | সন্দেহজনক কিছু ধরে **alert** দেয় | CCTV + alarm |
| IPS | ধরে **block** করে (inline) | সশস্ত্র guard |

- Firewall ধরন: Packet filtering, Stateful, Proxy, NGFW, WAF
- Detection: Signature-based (চেনা attack), Anomaly-based (অস্বাভাবিক আচরণ)

## 6.5 VPN

**Definition:** *A VPN creates an encrypted tunnel over a public network.*
**উদাহরণ:** বাসা থেকে নিরাপদে অফিসের server-এ ঢোকা।
- ধরন: Remote Access, Site-to-Site

> 🔥 Protocol: IPSec, SSL/TLS, L2TP, OpenVPN, WireGuard
> 🔥 IPSec: **AH** (integrity, authentication), **ESP** (encryption সহ)

## 6.6 Threats – SQL Injection, XSS, DDoS

**SQL Injection:** *Injecting malicious SQL through user input.*
Login box-এ `' OR '1'='1` লিখে password check ফাঁকি।
✅ প্রতিরোধ: **Prepared statement / Parameterized query**, input validation

**XSS:** *Injecting malicious script into a web page viewed by other users.*
Comment box-এ script, যা অন্যের cookie চুরি করে।
✅ প্রতিরোধ: Output encoding, CSP, HttpOnly cookie
ধরন: Stored, Reflected, DOM-based

**DDoS:** *Flooding a target from many sources to make it unavailable.*
হাজার ভুয়া customer ভিড় করায় আসল customer ঢুকতে না পারা।
✅ প্রতিরোধ: Rate limiting, CDN, scrubbing service

> 🔥 অন্যান্য: Phishing (ভুয়া email), Ransomware (file lock করে টাকা চায়), MITM, Zero-day
> 🔥 Worm নিজে ছড়ায়, Virus-এর host file লাগে, Trojan ভালো সেজে ঢোকে

---

# ৭. Digital Electronics

## 7.1 K-map

**Definition:** *A Karnaugh map is a graphical method to simplify Boolean expressions.*

- Cell সাজানো হয় **Gray code**-এ (00, 01, 11, 10)
- Group হবে 1, 2, 4, 8…; যত বড় group, তত ছোট expression

**Solved:** F(A,B,C) = Σm(0,2,4,5,6)

| A \ BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 |

m0,2,4,6 → C′ এবং m4,5 → AB′। **F = C′ + AB′**

> 🔥 Group of 2ᵏ → k টি variable বাদ
> 🔥 Universal gate: **NAND, NOR**

## 7.2 MUX, DEMUX, Encoder, Decoder

| Circuit | কাজ | Input → Output | উদাহরণ |
|---|---|---|---|
| MUX | অনেক থেকে একটি বাছে | 2ⁿ → 1 (n select) | TV input selector |
| DEMUX | একটি যায় অনেকের একটিতে | 1 → 2ⁿ | চিঠি নির্দিষ্ট box-এ |
| Encoder | Active line → binary code | 2ⁿ → n | Keyboard |
| Decoder | Binary code → একটি line | n → 2ⁿ | Memory address select |

> 🔥 MUX = **Data Selector**, DEMUX = **Data Distributor**
> 🔥 8:1 MUX-এ select line 3
> 🔥 MUX, Decoder সবই **Combinational** circuit; Flip-flop, Counter = Sequential

---

# ৯. Banking IT & Emerging Tech

## 9.1 RTGS, BEFTN, NPSB

| বিষয় | RTGS | BEFTN | NPSB |
|---|---|---|---|
| Full form | Real Time Gross Settlement | Bangladesh Electronic Funds Transfer Network | National Payment Switch Bangladesh |
| ধরন | একটি একটি করে real-time | Batch | Switch, instant |
| ব্যবহার | বড় অঙ্ক | Salary, dividend, pension | ATM, POS, internet transfer |
| চালু | 2015 | 2011 | 2012 |

**উদাহরণ:** জমি কেনার ৫০ লাখ টাকা → RTGS। অফিসের মাসিক salary → BEFTN। রাতে অন্য ব্যাংকের ATM থেকে টাকা তোলা → NPSB।

> 🔥 তিনটিই **Bangladesh Bank** পরিচালনা করে
> 🔥 RTGS-এর সাধারণ minimum **১ লাখ টাকা** (কিছু বিশেষ ক্ষেত্রে ছাড় আছে)
> 🔥 BEFTN paperless **credit ও debit** দুটোই করে
> ⚠️ Transaction limit, fee ও সময়সূচি circular দিয়ে বদলায়; মুখস্থ করলে সর্বশেষটি যাচাই করুন

## 9.2 SWIFT

**Definition:** *SWIFT (Society for Worldwide Interbank Financial Telecommunication) is a global secure messaging network for financial institutions.*

**উদাহরণ:** বিদেশে tuition fee পাঠাতে SWIFT code লাগে।

> 🔥 SWIFT **টাকা পাঠায় না, message পাঠায়**
> 🔥 প্রতিষ্ঠা 1973, সদর দপ্তর Belgium · BIC **8 বা 11 character**
> 🔥 নতুন message standard: **ISO 20022**
> 🔥 2016: Bangladesh Bank reserve চুরিতে ভুয়া SWIFT message ব্যবহৃত হয়

## 9.3 Core Banking, ATM, POS

**Core Banking (CBS):** *CORE = Centralized Online Real-time Exchange.* সব branch একটি central system-এ যুক্ত।
**উদাহরণ:** ঢাকায় account খুলে রাজশাহীর branch থেকে টাকা তোলা।
- Software: Temenos T24, Finacle, Flexcube

**ATM:** *Automated Teller Machine*, teller ছাড়া cash ও banking service।
**POS:** *Point of Sale*, দোকানে card দিয়ে payment-এর terminal।

> 🔥 2FA উদাহরণ: Card (যা আছে) + PIN (যা জানেন)
> 🔥 **EMV chip** card magnetic stripe-এর চেয়ে নিরাপদ
> 🔥 Card security standard: **PCI DSS**
> 🔥 Cheque clearing: **MICR**, BACPS · QR standard: **Bangla QR**

## 9.4 Blockchain

**Definition:** *Blockchain is a distributed, tamper-evident ledger of cryptographically linked blocks.*
**উদাহরণ:** এমন হিসাবের খাতা যার কপি সবার কাছে, তাই একা কেউ গোপনে বদলাতে পারে না।

- Block-এ থাকে: Data, Timestamp, Previous hash, নিজের hash
- Consensus: Proof of Work, Proof of Stake
- ধরন: Public, Private, Consortium

> 🔥 Blockchain ≠ Bitcoin। Bitcoin হলো blockchain-এর একটি application।
> 🔥 **Smart contract** = শর্ত পূরণ হলে নিজে চলা code

## 9.5 AI, ML, IoT

**AI:** *Machines performing tasks that need human-like intelligence.* → Banking chatbot
**ML:** *A subset of AI where systems learn patterns from data.* → Fraud detection
**IoT:** *Network of physical devices with sensors that exchange data.* → Smart meter

| ML ধরন | Data | উদাহরণ |
|---|---|---|
| Supervised | Labeled | Loan default prediction |
| Unsupervised | Unlabeled | Customer segmentation |
| Reinforcement | Reward / penalty | Robot, game |

> 🔥 AI ⊃ ML ⊃ Deep Learning
> 🔥 IoT protocol: **MQTT, CoAP, Zigbee**

## 9.6 Cloud Computing, IaaS, PaaS, SaaS

**Definition:** *Cloud computing is on-demand delivery of computing resources over a network, usually with pay-as-you-go pricing.*
নিজে generator না কিনে বিদ্যুৎ লাইন থেকে বিল দিয়ে ব্যবহার করার মতো।

| Model | আপনি পান | আপনি manage করেন | উদাহরণ | Pizza তুলনা |
|---|---|---|---|---|
| IaaS | VM, storage, network | OS থেকে উপরের সব | AWS EC2 | Frozen pizza এনে বাসায় বানানো |
| PaaS | Development platform | App ও data | Google App Engine | Pizza delivery |
| SaaS | তৈরি software | শুধু ব্যবহার, নিজের data ও access | Gmail | রেস্টুরেন্টে খাওয়া |

- Deployment: **Public, Private, Hybrid, Community**
- NIST-এর ৫ বৈশিষ্ট্য: On-demand self-service, Broad network access, Resource pooling, Rapid elasticity, Measured service

> 🔥 Virtualization-এর মূল: **Hypervisor** (Type 1 bare-metal, Type 2 hosted)

---

# ⚡ শেষ ৫ মিনিটের Checklist

- Router L3, Switch L2 · HTTPS 443, DNS 53, SSH 22
- /26 = 62 host · CRC detect, Hamming correct
- Deadlock ৪ শর্ত · FIFO-তে Belady
- RAID 5 = ১ disk, RAID 6 = ২ disk
- 2NF partial, 3NF transitive
- BFS Queue, DFS Stack · BST inorder sorted
- Sign = private key, Verify = public key
- MUX 2ⁿ→1, Decoder n→2ⁿ
- RTGS বড় অঙ্ক, BEFTN batch, NPSB switch

**শুভকামনা! 🍀** Negative marking থাকলে একেবারে অন্ধ আন্দাজ করবেন না।
