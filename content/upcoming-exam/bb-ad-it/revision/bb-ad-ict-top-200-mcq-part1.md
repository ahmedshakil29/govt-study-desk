# BB AD (ICT) – Top 200 MCQ (Part 1: 01–50)

**বিষয়:** Networking, Operating System

---

## Networking

### 01. Which OSI layer is responsible for routing?

- A. Session layer
- B. Transport layer
- C. Data Link layer
- **D. Network layer** ✅

**ব্যাখ্যা:** Network layer (Layer 3) IP address দেখে best path ঠিক করে।

---

### 02. What is the PDU of the Transport layer in TCP?

- A. Packet
- B. Frame
- **C. Segment** ✅
- D. Bit

**ব্যাখ্যা:** TCP-তে PDU হলো Segment; UDP-তে Datagram।

---

### 03. Which device works mainly at the Data Link layer?

- **A. Switch** ✅
- B. Router
- C. Repeater
- D. Hub

**ব্যাখ্যা:** Switch MAC address table দেখে frame forward করে।

**ভুল অপশন:** Hub ও Repeater Layer 1, Router Layer 3।

---

### 04. Encryption and data format conversion belong to which OSI layer?

- A. Network
- B. Application
- C. Session
- **D. Presentation** ✅

**ব্যাখ্যা:** Presentation layer translation, encryption, compression করে।

⚠️ **নোট:** এটি OSI model অনুযায়ী; বাস্তবে TLS বিভিন্ন layer-এর মাঝে ধরা হয়।

---

### 05. How many layers does the classic TCP/IP model have?

- A. 6
- **B. 4** ✅
- C. 7
- D. 5

**ব্যাখ্যা:** Application, Transport, Internet, Network Access।

⚠️ **নোট:** কিছু বইয়ে 5-layer hybrid model দেখানো হয়।

---

### 06. What is the size of an IPv6 address?

- A. 32 bits
- B. 48 bits
- **C. 128 bits** ✅
- D. 64 bits

**ব্যাখ্যা:** IPv6 128 bit, hexadecimal-এ লেখা হয়।

---

### 07. How many bits are in a MAC address?

- **A. 48** ✅
- B. 128
- C. 32
- D. 64

**ব্যাখ্যা:** MAC address 48 bit; প্রথম 24 bit OUI (manufacturer)।

---

### 08. Which is a private IP address?

- A. 192.169.1.1
- **B. 172.20.5.1** ✅
- C. 172.32.0.1
- D. 11.0.0.1

**ব্যাখ্যা:** Private range: 10/8, 172.16/12 (172.16–172.31), 192.168/16।

---

### 09. What is the default subnet mask of a Class C network?

- A. 255.0.0.0
- **B. 255.255.255.0** ✅
- C. 255.255.255.255
- D. 255.255.0.0

**ব্যাখ্যা:** Class C-তে 24 bit network, 8 bit host।

---

### 10. How many usable hosts are available in a /27 subnet?

- **A. 30** ✅
- B. 14
- C. 32
- D. 62

**ব্যাখ্যা:** Host bit 5; 2^5 − 2 = 30।

---

### 11. What is the broadcast address of 192.168.1.70/26?

- A. 192.168.1.95
- B. 192.168.1.63
- **C. 192.168.1.127** ✅
- D. 192.168.1.255

**ব্যাখ্যা:** Block size 64; 70 পড়ে 64–127 block-এ।

---

### 12. Which subnet mask corresponds to /28?

- A. 255.255.255.224
- B. 255.255.255.248
- C. 255.255.255.192
- **D. 255.255.255.240** ✅

**ব্যাখ্যা:** শেষ octet 11110000 = 240।

---

### 13. How many /26 subnets can be created from one /24 network?

- **A. 4** ✅
- B. 16
- C. 2
- D. 8

**ব্যাখ্যা:** 2 bit ধার নেওয়া হয়; 2^2 = 4।

---

### 14. Which address is used for loopback testing?

- A. 0.0.0.0
- B. 169.254.0.1
- **C. 127.0.0.1** ✅
- D. 255.255.255.255

**ব্যাখ্যা:** নিজের machine-এর TCP/IP stack test করতে ব্যবহৃত হয়।

---

### 15. Which protocol resolves an IP address to a MAC address?

- A. RARP
- **B. ARP** ✅
- C. DHCP
- D. DNS

**ব্যাখ্যা:** ARP broadcast করে জানতে চায় এই IP কার।

---

### 16. Which port does HTTPS use by default?

- A. 8080
- B. 80
- C. 22
- **D. 443** ✅

**ব্যাখ্যা:** HTTPS = HTTP over TLS, port 443।

---

### 17. Which protocol is used to send email between mail servers?

- **A. SMTP** ✅
- B. IMAP
- C. POP3
- D. SNMP

**ব্যাখ্যা:** SMTP (port 25) mail পাঠায়; POP3/IMAP গ্রহণ করে।

---

### 18. Which port is used by DNS?

- A. 110
- B. 23
- **C. 53** ✅
- D. 67

**ব্যাখ্যা:** DNS সাধারণত UDP 53; zone transfer ও বড় response-এ TCP 53।

---

### 19. Which sequence correctly describes DHCP address assignment?

- A. Discover, Request, Offer, Acknowledge
- **B. Discover, Offer, Request, Acknowledge** ✅
- C. Request, Offer, Discover, Acknowledge
- D. Offer, Discover, Request, Acknowledge

**ব্যাখ্যা:** মনে রাখুন DORA।

---

### 20. The TCP three-way handshake is

- A. ACK, SYN, SYN-ACK
- B. SYN, FIN, ACK
- C. SYN, ACK, FIN
- **D. SYN, SYN-ACK, ACK** ✅

**ব্যাখ্যা:** Connection স্থাপনে এই তিন ধাপ লাগে।

---

### 21. Which statement about UDP is true?

- A. It performs flow control
- B. It guarantees delivery
- **C. It is connectionless** ✅
- D. It orders packets

**ব্যাখ্যা:** UDP দ্রুত কিন্তু delivery guarantee দেয় না।

---

### 22. The ping command uses which protocol?

- **A. ICMP** ✅
- B. ARP
- C. UDP
- D. IGMP

**ব্যাখ্যা:** Ping ICMP Echo Request ও Echo Reply ব্যবহার করে।

---

### 23. Which is a link-state routing protocol?

- A. IGRP
- B. BGP
- C. RIP
- **D. OSPF** ✅

**ব্যাখ্যা:** OSPF Dijkstra algorithm ব্যবহার করে।

**ভুল অপশন:** RIP ও IGRP distance vector; BGP path vector।

---

### 24. What is the maximum usable hop count in RIP?

- A. 16
- **B. 15** ✅
- C. 255
- D. 32

**ব্যাখ্যা:** 16 hop মানে unreachable।

---

### 25. Which protocol is used for routing between autonomous systems?

- A. OSPF
- B. EIGRP
- **C. BGP** ✅
- D. RIP

**ব্যাখ্যা:** BGP হলো Internet-এর প্রধান Exterior Gateway Protocol।

---

### 26. Which topology needs n(n-1)/2 links for n devices?

- **A. Full mesh** ✅
- B. Bus
- C. Ring
- D. Star

**ব্যাখ্যা:** প্রতিটি device অন্য সবার সাথে সরাসরি যুক্ত।

---

### 27. CSMA/CD is associated with

- **A. Traditional half-duplex Ethernet** ✅
- B. Token Ring
- C. Frame Relay
- D. Wi-Fi

**ব্যাখ্যা:** Collision detect করে আবার পাঠায়।

**ভুল অপশন:** Wi-Fi ব্যবহার করে CSMA/CA।

---

### 28. Which IEEE standard defines Wireless LAN?

- A. 802.15
- **B. 802.11** ✅
- C. 802.16
- D. 802.3

**ব্যাখ্যা:** 802.3 Ethernet, 802.15 Bluetooth/PAN, 802.16 WiMAX।

---

### 29. CRC is based on which operation?

- A. Matrix multiplication
- B. Bit shifting only
- **C. Modulo-2 division** ✅
- D. Decimal addition

**ব্যাখ্যা:** XOR ভিত্তিক ভাগ করে remainder-ই CRC।

---

### 30. For a generator polynomial of degree 3, how many CRC bits are appended?

- A. 2
- **B. 3** ✅
- C. 8
- D. 4

**ব্যাখ্যা:** CRC bit সংখ্যা = polynomial-এর degree।

---

### 31. How many parity bits does Hamming code need for 4 data bits?

- A. 4
- B. 5
- C. 2
- **D. 3** ✅

**ব্যাখ্যা:** 2^r ≥ m + r + 1; r = 3 হলে 8 ≥ 8।

---

### 32. What minimum Hamming distance is needed to correct a single-bit error?

- A. 4
- B. 1
- C. 2
- **D. 3** ✅

**ব্যাখ্যা:** Correct করতে 2d+1 = 3।

---

### 33. Which protocol translates private IP addresses to public IP addresses?

- A. ARP
- B. ICMP
- **C. NAT** ✅
- D. DNS

**ব্যাখ্যা:** Router NAT দিয়ে অনেক private device-কে public IP-তে Internet দেয়।

⚠️ **নোট:** NAT প্রচলিত অর্থে technique; একে protocol বলা পুরোপুরি সঠিক নয়।

---

### 34. Which transmission medium is least affected by electromagnetic interference?

- A. UTP cable
- B. STP cable
- C. Coaxial cable
- **D. Optical fiber** ✅

**ব্যাখ্যা:** Fiber আলো দিয়ে data পাঠায়, তাই EMI প্রভাব ফেলে না।

---

### 35. Which device separates broadcast domains?

- A. Unmanaged switch
- **B. Router** ✅
- C. Repeater
- D. Hub

**ব্যাখ্যা:** Router broadcast forward করে না।

⚠️ **নোট:** Layer 3 switch ও VLAN দিয়েও broadcast domain আলাদা করা যায়।

---

## Operating System

### 36. What is a process?

- A. A compiler
- B. A hardware unit
- **C. A program in execution** ✅
- D. A file on disk

**ব্যাখ্যা:** Disk-এর program চালু হলে process হয়।

---

### 37. Which is NOT shared among threads of the same process?

- **A. Stack** ✅
- B. Data section
- C. Code section
- D. Open files

**ব্যাখ্যা:** প্রতিটি thread-এর নিজস্ব stack, register ও PC।

---

### 38. Where is the information about a process stored?

- A. TLB
- **B. PCB** ✅
- C. ALU
- D. FAT

**ব্যাখ্যা:** Process Control Block-এ state, PC, register ইত্যাদি থাকে।

---

### 39. Which scheduler controls the degree of multiprogramming?

- A. I/O scheduler
- B. Dispatcher
- C. Short-term scheduler
- **D. Long-term scheduler** ✅

**ব্যাখ্যা:** Long-term scheduler কোন job memory-তে আসবে তা ঠিক করে।

---

### 40. Which algorithm gives the minimum average waiting time when all processes arrive together?

- **A. SJF** ✅
- B. Priority
- C. FCFS
- D. Round Robin

**ব্যাখ্যা:** ছোট job আগে করলে অন্যদের অপেক্ষা কমে।

---

### 41. The convoy effect is associated with

- A. Round Robin
- **B. FCFS** ✅
- C. Multilevel feedback queue
- D. SRTF

**ব্যাখ্যা:** বড় process আগে এলে ছোটগুলো আটকে থাকে।

---

### 42. Which scheduling algorithm is designed for time-sharing systems?

- A. LJF
- B. SJF
- **C. Round Robin** ✅
- D. FCFS

**ব্যাখ্যা:** প্রতিটি process নির্দিষ্ট time quantum পায়।

---

### 43. Burst times are 6, 3 and 3 ms in this order with all arriving at time 0. The FCFS average waiting time is

- A. 4 ms
- B. 6 ms
- **C. 5 ms** ✅
- D. 3 ms

**ব্যাখ্যা:** Waiting 0, 6, 9; গড় = 15/3 = 5।

---

### 44. Aging is a solution to

- A. Thrashing
- B. Fragmentation
- C. Deadlock
- **D. Starvation** ✅

**ব্যাখ্যা:** অনেকক্ষণ অপেক্ষারত process-এর priority ধীরে বাড়ানো হয়।

---

### 45. A section of code that accesses shared resources is called

- **A. Critical section** ✅
- B. Kernel panic
- C. Boot sector
- D. Page table

**ব্যাখ্যা:** একসাথে একাধিক process ঢুকলে race condition হতে পারে।

---

### 46. Which is NOT a necessary condition for deadlock?

- **A. Preemption** ✅
- B. Circular wait
- C. Mutual exclusion
- D. Hold and wait

**ব্যাখ্যা:** শর্ত হলো No Preemption।

---

### 47. Banker's algorithm is used for

- A. Disk scheduling
- B. Deadlock recovery
- C. Page replacement
- **D. Deadlock avoidance** ✅

**ব্যাখ্যা:** Safe state থাকলেই resource দেওয়া হয়।

---

### 48. In Banker's algorithm, Need equals

- A. Available − Max
- **B. Max − Allocation** ✅
- C. Max + Allocation
- D. Allocation − Available

**ব্যাখ্যা:** Process-এর আর কত resource লাগতে পারে।

---

### 49. A binary semaphore can take which values?

- A. −1 and 1
- B. Any integer
- C. Only 1
- **D. 0 and 1** ✅

**ব্যাখ্যা:** Mutual exclusion-এর জন্য ব্যবহৃত হয়।

⚠️ **নোট:** Mutex-এর ownership থাকে, binary semaphore-এর থাকে না।

---

### 50. Which memory technique suffers from internal fragmentation?

- A. Dynamic allocation
- **B. Paging** ✅
- C. Pure segmentation
- D. Variable partitioning

**ব্যাখ্যা:** শেষ page পুরো ভর্তি না হলে জায়গা নষ্ট হয়।

---
