# BB AD (ICT) EXAM FOUR - ALL

> Subject: Operating System, Process/Memory Management, Computer Architecture, Microprocessor (8085/8086), MIPS
> মোট প্রশ্ন: ৫০ টি
> Practice Mode

---

### ⚠️ যেসব প্রশ্নে বিশেষ সতর্কতা আছে

| প্রশ্ন | কারণ                                                                                           |
| ------ | ---------------------------------------------------------------------------------------------- |
| ১৭     | "Logical address" ও "Virtual address" সমার্থক ধরা হয়; কিছু বইয়ে compile-time binding-এ আলাদা |
| ২৭     | Seek time vs Access time পার্থক্য                                                              |
| ২৮     | "Preemption" বনাম "No preemption" শব্দের ফাঁদ                                                  |
| ৩১     | $s1 = g ধরে নেওয়া হয়েছে (প্রশ্নে স্পষ্ট নেই)                                                 |
| ৩৫     | 8086 = ৬ বাইট, 8088 = ৪ বাইট                                                                   |
| ৪২     | $s4-এ int array-এর base ধরে নেওয়া হয়েছে                                                      |
| ৪৪     | কম্পিউটার জেনারেশনে LSI/VLSI নিয়ে বইভেদ                                                       |

---

### ১. Which of the following best describes an operating system?

- ক. A program that translates source code into machine code
- **খ. Software that acts as an interface between the user and the computer hardware** ✅
- গ. A hardware chip that stores the BIOS
- ঘ. An application used only for managing files

**ব্যাখ্যা:** অপারেটিং সিস্টেম (OS) হলো সিস্টেম সফটওয়্যার, যা ব্যবহারকারী ও হার্ডওয়্যারের মধ্যে মধ্যস্থতাকারী (interface) হিসেবে কাজ করে এবং হার্ডওয়্যার রিসোর্স (CPU, মেমরি, I/O, ফাইল) ব্যবস্থাপনা করে। উদাহরণ: Windows, Linux, Android।

**ভুল অপশন:**

- ক. এটি **compiler/translator**-এর কাজ।
- গ. BIOS রাখা হয় ROM/firmware চিপে; সেটি OS নয়।
- ঘ. ফাইল ম্যানেজমেন্ট OS-এর অনেক কাজের একটি মাত্র; "only" শব্দটিই ভুল।

---

### ২. When a computer is powered on, the bootstrap program that starts it is usually stored in:

- ক. RAM
- খ. Cache memory
- গ. The swap area of the hard disk
- **ঘ. ROM or EEPROM (firmware)** ✅

**ব্যাখ্যা:** পাওয়ার অন করলে RAM খালি থাকে (volatile)। তাই প্রথম প্রোগ্রাম, অর্থাৎ **bootstrap program (BIOS/UEFI)**, non-volatile মেমরি ROM বা EEPROM/Flash-এ থাকে। এটি হার্ডওয়্যার পরীক্ষা (POST) করে এবং OS kernel-কে মেমরিতে লোড করে।

**ভুল অপশন:**

- ক. RAM volatile, বিদ্যুৎ গেলে ডেটা মুছে যায়।
- খ. Cache-ও volatile ও CPU-নিয়ন্ত্রিত দ্রুত মেমরি।
- গ. Swap area ডিস্কে থাকে এবং OS চালু হওয়ার পরেই ব্যবহৃত হয়।

---

### ৩. Which part of the operating system is loaded into memory first during booting and stays there for the whole session?

- **ক. Kernel** ✅
- খ. Shell
- গ. Terminal
- ঘ. Text editor

**ব্যাখ্যা:** **Kernel** হলো OS-এর মূল অংশ। বুটের সময় bootstrap loader এটিকে মেমরিতে লোড করে এবং সেশন শেষ না হওয়া পর্যন্ত এটি মেমরিতে (protected area-তে) থাকে। এটি process, memory, device ও file ব্যবস্থাপনা করে।

**ভুল অপশন:**

- খ. Shell হলো কমান্ড ইন্টারপ্রেটার, ব্যবহারকারীর ইন্টারফেস।
- গ. Terminal ইনপুট-আউটপুট ইন্টারফেস/প্রোগ্রাম।
- ঘ. Text editor সাধারণ অ্যাপ্লিকেশন।

---

### ৪. A user program asks the operating system for a service, such as reading a file, through a:

- ক. Bootstrap loader
- খ. Page table
- **গ. System call** ✅
- ঘ. Device controller

**ব্যাখ্যা:** **System call** হলো user mode প্রোগ্রাম ও kernel-এর মধ্যে ইন্টারফেস। ফাইল পড়া (`read()`), প্রসেস তৈরি (`fork()`), মেমরি বরাদ্দ ইত্যাদি সেবা প্রোগ্রাম system call-এর মাধ্যমে চায়। এতে trap ঘটে এবং CPU user mode থেকে kernel mode-এ যায়।

**ভুল অপশন:**

- ক. Bootstrap loader শুধু OS চালু করে।
- খ. Page table ভার্চুয়াল-থেকে-ফিজিক্যাল অ্যাড্রেস ম্যাপিং রাখে।
- ঘ. Device controller হার্ডওয়্যার ডিভাইস নিয়ন্ত্রণ করে; প্রোগ্রামের সেবা-অনুরোধের পথ নয়।

---

### ৫. In which type of kernel are most operating system services run in a separate address space from the core kernel?

- ক. Monolithic kernel
- **খ. Microkernel** ✅
- গ. Batch kernel
- ঘ. Spooling kernel

**ব্যাখ্যা:** **Microkernel**-এ kernel-এ শুধু ন্যূনতম কাজ (IPC, basic scheduling, basic memory management) থাকে। ফাইল সিস্টেম, ড্রাইভার, নেটওয়ার্কিং ইত্যাদি সেবা user space-এ আলাদা address space-এ সার্ভার হিসেবে চলে। ফলে নিরাপত্তা ও স্থিতিশীলতা বাড়ে, তবে IPC-র কারণে কিছুটা ধীর। উদাহরণ: Minix, QNX, Mach।

**ভুল অপশন:**

- ক. Monolithic kernel-এ সব সেবা একই kernel address space-এ চলে (যেমন Linux-এর ঐতিহ্যবাহী নকশা)।
- গ, ঘ. "Batch kernel" ও "Spooling kernel" নামে স্বীকৃত কোনো kernel ধরন নেই।

---

### ৬. The program that reads and interprets the commands typed by a user is called the:

- **ক. Shell** ✅
- খ. Kernel
- গ. Loader
- ঘ. Linker

**ব্যাখ্যা:** **Shell** হলো কমান্ড ইন্টারপ্রেটার। ব্যবহারকারীর টাইপ করা কমান্ড (যেমন `ls`, `cp`) পড়ে ব্যাখ্যা করে kernel-কে সেবা চাইতে বলে। উদাহরণ: bash, zsh, cmd।

**ভুল অপশন:**

- খ. Kernel OS-এর কেন্দ্রীয় অংশ, কমান্ড ইন্টারপ্রেটার নয়।
- গ. Loader প্রোগ্রামকে মেমরিতে লোড করে।
- ঘ. Linker একাধিক object file জুড়ে executable বানায়।

---

### ৭. In a batch operating system:

- ক. Users interact with the computer directly through a terminal
- খ. Every task must respond within a strict time limit
- **গ. Users prepare jobs offline and submit them to an operator, with no direct interaction** ✅
- ঘ. Processors in different machines share the workload

**ব্যাখ্যা:** **Batch OS**-এ একই ধরনের job একসাথে জড়ো করে (batch) অপারেটরের কাছে জমা দেওয়া হয় (পুরনো যুগে punched card)। job চলার সময় ব্যবহারকারীর সাথে কোনো সরাসরি ইন্টারঅ্যাকশন থাকে না। CPU ব্যবহার বাড়ানোই লক্ষ্য।

**ভুল অপশন:**

- ক. এটি **Time-sharing/Interactive** OS-এর বৈশিষ্ট্য।
- খ. এটি **Real-time OS**-এর বৈশিষ্ট্য।
- ঘ. এটি **Distributed OS**-এর বৈশিষ্ট্য।

---

### ৮. Which type of operating system suits military and space systems, where input must be processed within a very short, fixed time?

- ক. Batch OS
- খ. Time-sharing OS
- গ. Network OS
- **ঘ. Real-time OS** ✅

**ব্যাখ্যা:** **Real-time OS (RTOS)**-এ নির্দিষ্ট ডেডলাইনের মধ্যে প্রতিক্রিয়া দেওয়া বাধ্যতামূলক। সামরিক ক্ষেপণাস্ত্র নিয়ন্ত্রণ, মহাকাশযান, বিমানের ফ্লাইট কন্ট্রোল, চিকিৎসা যন্ত্রে এটি ব্যবহৃত হয়। দুই ধরন: **Hard RTOS** (ডেডলাইন মিস মানে ব্যর্থতা) ও **Soft RTOS**।

**ভুল অপশন:**

- ক. Batch OS-এ সময়ের কঠোর সীমা নেই।
- খ. Time-sharing-এ সময় ভাগ হয়, কিন্তু নির্দিষ্ট কঠোর ডেডলাইন থাকে না।
- গ. Network OS নেটওয়ার্ক রিসোর্স শেয়ারিংয়ের জন্য।

---

### ৯. Which statement about a 64-bit operating system is correct?

- ক. It can run only on a 32-bit processor
- **খ. It can address far more RAM than a 32-bit operating system** ✅
- গ. It processes only 32 bits of data at a time
- ঘ. It cannot run any 64-bit applications

**ব্যাখ্যা:** 32-bit সিস্টেমে সর্বোচ্চ 2³² বাইট = **4 GB** অ্যাড্রেসযোগ্য। 64-bit সিস্টেমে তাত্ত্বিকভাবে 2⁶⁴ বাইট (বাস্তবে OS/হার্ডওয়্যার সীমাসহ অনেক TB) অ্যাড্রেস করা যায়। তাই বেশি RAM ব্যবহার সম্ভব।

**ভুল অপশন:**

- ক. 64-bit OS-এর জন্য 64-bit প্রসেসর দরকার।
- গ. এটি একসাথে 64 বিট প্রসেস করে।
- ঘ. এটি 64-bit অ্যাপ্লিকেশন চালাতে পারে (এবং সাধারণত 32-bit অ্যাপও)।

---

### ১০. A process that has all the resources it needs and is waiting only to be assigned the CPU is in which state?

- ক. New
- খ. Waiting
- গ. Terminated
- **ঘ. Ready** ✅

**ব্যাখ্যা:** **Ready** অবস্থায় প্রসেসের CPU ছাড়া আর সব রিসোর্স প্রস্তুত থাকে, এবং সে ready queue-তে scheduler-এর নির্বাচনের অপেক্ষা করে।

**ঘটনাক্রম (প্রসেস স্টেট):**

- New → (admitted) → Ready
- Ready → (scheduler dispatch) → Running
- Running → (I/O বা event wait) → Waiting
- Waiting → (I/O শেষ) → Ready
- Running → (time slice শেষ/interrupt) → Ready
- Running → (exit) → Terminated

**ভুল অপশন:**

- ক. New: প্রসেস সদ্য তৈরি হচ্ছে।
- খ. Waiting: প্রসেস I/O বা কোনো event-এর অপেক্ষায়, CPU-র জন্য নয়।
- গ. Terminated: কাজ শেষ।

---

### ১১. A running process moves to the Waiting state when it:

- **ক. Requests an I/O operation or waits for an event** ✅
- খ. Is admitted into the system
- গ. Is selected by the scheduler dispatch
- ঘ. Finishes its execution

**ব্যাখ্যা:** Running প্রসেস I/O চাইলে (যেমন ডিস্ক রিড) বা কোনো event-এর (সিগন্যাল, সেমাফোর) জন্য অপেক্ষা করলে CPU ছেড়ে **Waiting (Blocked)** অবস্থায় যায়। I/O শেষ হলে সে Ready-তে ফেরে (সরাসরি Running-এ নয়)।

**ভুল অপশন:**

- খ. Admitted হলে New → Ready হয়।
- গ. Scheduler dispatch করলে Ready → Running হয়।
- ঘ. কাজ শেষ করলে Running → Terminated হয়।

---

### ১২. Information such as process ID, process state, priority and program counter is stored in the:

- ক. Page table
- খ. File Allocation Table
- **গ. Process Control Block (PCB)** ✅
- ঘ. Frame table

**ব্যাখ্যা:** প্রতিটি প্রসেসের জন্য OS একটি **PCB (Task Control Block)** রাখে। এতে থাকে: PID, process state, program counter, CPU registers, scheduling info (priority), memory-management info, I/O status, accounting info। Context switch-এর সময় PCB-তে অবস্থা সংরক্ষণ ও পুনরুদ্ধার হয়।

**ভুল অপশন:**

- ক. Page table পেজ-ফ্রেম ম্যাপিং রাখে।
- খ. FAT ডিস্কে ফাইলের ব্লক-চেইন রাখে।
- ঘ. Frame table ফিজিক্যাল ফ্রেমের বরাদ্দ-তথ্য রাখে।

---

### ১৩. Which statement is TRUE when comparing threads with processes?

- ক. Threads take more time to create than processes
- **খ. Threads of the same process share code, data and files** ✅
- গ. Context switching between threads is slower than between processes
- ঘ. Threads are heavyweight while processes are lightweight

**ব্যাখ্যা:** একই প্রসেসের থ্রেডগুলো **code section, data section ও open files** শেয়ার করে। প্রতিটি থ্রেডের নিজস্ব থাকে: thread ID, program counter, register set ও stack। তাই থ্রেড তৈরি ও context switch **দ্রুততর ও কম খরচের**।

**ভুল অপশন:**

- ক. থ্রেড তৈরি প্রসেসের চেয়ে দ্রুত।
- গ. থ্রেডের context switch প্রসেসের চেয়ে দ্রুত।
- ঘ. থ্রেড **lightweight**, প্রসেস **heavyweight**; অপশনটি উল্টো।

---

### ১৪. The main advantage of multiprogramming is that it:

- **ক. Keeps the CPU busy by always having a job to run, increasing CPU utilization** ✅
- খ. Allows only one program in memory at a time
- গ. Removes the need for an operating system
- ঘ. Requires at least two processors

**ব্যাখ্যা:** **Multiprogramming**-এ মেমরিতে একাধিক প্রোগ্রাম থাকে। একটি I/O-র জন্য অপেক্ষা করলে CPU আরেকটিকে চালায়। ফলে CPU কখনো বেকার থাকে না এবং **CPU utilization** বাড়ে। এতে একটি CPU-ই যথেষ্ট।

**ভুল অপশন:**

- খ. এটি single-programming-এর বৈশিষ্ট্য।
- গ. Multiprogramming পরিচালনার জন্য OS অপরিহার্য।
- ঘ. একাধিক প্রসেসর লাগে **multiprocessing**-এ, multiprogramming-এ নয়।

---

### ১৫. The ability of a computer system to use two or more CPUs at the same time is called:

- ক. Multiprogramming
- খ. Multithreading
- গ. Batch processing
- **ঘ. Multiprocessing** ✅

**ব্যাখ্যা:** **Multiprocessing** মানে একাধিক CPU/core একসাথে কাজ করা (প্রকৃত সমান্তরালতা)।

**ভুল অপশন:**

- ক. Multiprogramming: এক CPU-তে একাধিক প্রোগ্রাম মেমরিতে রেখে পালা করে চালানো।
- খ. Multithreading: এক প্রসেসে একাধিক থ্রেড।
- গ. Batch processing: জব জমা করে একসাথে চালানো।

---

### ১৬. In UNIX, a child process that has terminated but whose exit status has not yet been read by its parent is called a(n):

- ক. Orphan process
- খ. Daemon process
- **গ. Zombie process** ✅
- ঘ. Sleeping process

**ব্যাখ্যা:** চাইল্ড প্রসেস শেষ হলেও parent যদি `wait()` কল করে exit status না পড়ে, তাহলে process table-এ তার এন্ট্রি থেকে যায়। একে **Zombie (defunct) process** বলে। Parent `wait()` করলে এন্ট্রি মুছে যায়।

**ভুল অপশন:**

- ক. Orphan: parent আগে শেষ হয়ে গেছে, চাইল্ড চলছে (init/systemd তাকে দত্তক নেয়)।
- খ. Daemon: ব্যাকগ্রাউন্ডে চলা সার্ভিস প্রসেস।
- ঘ. Sleeping: event-এর অপেক্ষায় থাকা প্রসেস।

---

### ১৭. The address generated by the CPU, which is mapped to a physical address at run time, is also known as a(n):

- ক. Absolute address
- **খ. Virtual address** ✅
- গ. Frame address
- ঘ. Symbolic address

**ব্যাখ্যা:** CPU-র তৈরি করা address হলো **logical address**, যাকে execution-time binding-এ **virtual address**-ও বলা হয়। MMU এটিকে রানটাইমে physical address-এ রূপান্তর করে।

⚠️ **নোট:** Compile-time/load-time binding-এ logical ও physical address একই হয়। তবে প্রশ্নে "mapped to physical address at run time" থাকায় **Virtual address** সঠিক। বাকি অপশনের মধ্যে এটিই একমাত্র গ্রহণযোগ্য।

**ভুল অপশন:**

- ক. Absolute address = বাস্তব/ফিজিক্যাল মেমরির সুনির্দিষ্ট ঠিকানা।
- গ. Frame address = ফিজিক্যাল মেমরির frame-এর ঠিকানা।
- ঘ. Symbolic address = সোর্স কোডের নাম (variable/label)।

---

### ১৮. Which hardware unit translates virtual addresses into physical addresses while a program is running?

- **ক. Memory Management Unit (MMU)** ✅
- খ. Arithmetic Logic Unit (ALU)
- গ. DMA controller
- ঘ. Program counter

**ব্যাখ্যা:** **MMU** হার্ডওয়্যার রানটাইমে virtual/logical address-কে physical address-এ রূপান্তর করে (relocation register/page table ও TLB ব্যবহার করে) এবং memory protection দেয়।

**ভুল অপশন:**

- খ. ALU গাণিতিক ও লজিক্যাল অপারেশন করে।
- গ. DMA controller CPU ছাড়া মেমরি ও I/O-র মধ্যে ডেটা সরায়।
- ঘ. Program counter পরবর্তী ইনস্ট্রাকশনের ঠিকানা রাখে।

---

### ১৯. In paging, physical memory is divided into fixed-size blocks called **\_\_**, and logical memory is divided into blocks of the same size called **\_\_**.

- ক. pages, frames
- খ. segments, pages
- গ. sectors, tracks
- **ঘ. frames, pages** ✅

**ব্যাখ্যা:** Paging-এ **physical memory → frames** এবং **logical memory → pages**; দুটির আকার সমান। Page table পেজ থেকে ফ্রেমে ম্যাপিং রাখে।

**ভুল অপশন:**

- ক. ক্রম উল্টো।
- খ. Segment আলাদা ধারণা (পরিবর্তনশীল আকার, segmentation-এ)।
- গ. Sector/track ডিস্কের গঠন।

---

### ২০. What causes a data hazard in pipelining?

- ক. Simultaneous access to memory
- খ. Instructions requiring the same resource
- **গ. An instruction depending on the result of a previous instruction** ✅
- ঘ. Branch instructions

**ব্যাখ্যা:** **Data hazard** ঘটে যখন একটি ইনস্ট্রাকশন আগের ইনস্ট্রাকশনের ফলাফলের উপর নির্ভর করে, অথচ ফলাফল তখনও লেখা হয়নি। উদাহরণ (RAW): `add $t1,$t2,$t3` এর পরেই `sub $t4,$t1,$t5`। সমাধান: forwarding, stall/bubble, instruction reordering।

**ভুল অপশন:**

- ক ও খ. এগুলো **structural hazard** (একই resource-এর দ্বন্দ্ব)।
- ঘ. Branch থেকে **control hazard** হয়।

---

### ২১. In demand paging, the lazy swapper brings a page into memory:

- **ক. Only when that page is actually needed** ✅
- খ. All pages of the process at once, before execution
- গ. Only pages that were modified
- ঘ. In random order at fixed intervals

**ব্যাখ্যা:** **Demand paging**-এ পেজ শুধু প্রয়োজন হলেই (page fault ঘটলে) মেমরিতে আনা হয়। "Lazy swapper" (pager) অপ্রয়োজনীয় পেজ কখনো আনে না। এতে মেমরি ও I/O সাশ্রয় হয়।

**ভুল অপশন:**

- খ. সব পেজ একসাথে আনা non-demand (pre-paging/swapping) পদ্ধতি।
- গ. Modified (dirty) পেজ হলো বের করার সময়কার বিবেচনা।
- ঘ. এলোমেলো বা নির্দিষ্ট বিরতিতে আনার নীতি নয়।

---

### ২২. Which page replacement algorithm replaces the page that has not been used for the longest period of time?

- ক. FIFO
- **খ. LRU** ✅
- গ. Optimal
- ঘ. MFU

**ব্যাখ্যা:** **LRU (Least Recently Used)** সেই পেজ সরায় যা সবচেয়ে দীর্ঘ সময় ব্যবহৃত হয়নি। এটি locality of reference-এর ধারণায় কাজ করে এবং Belady's anomaly থেকে মুক্ত (stack algorithm)।

**ভুল অপশন:**

- ক. FIFO: সবচেয়ে পুরনো (আগে ঢোকা) পেজ সরায়।
- গ. Optimal: ভবিষ্যতে সবচেয়ে দেরিতে ব্যবহৃত হবে এমন পেজ সরায় (বাস্তবে বাস্তবায়ন অসম্ভব)।
- ঘ. MFU: সবচেয়ে বেশি ব্যবহৃত পেজ সরায়।

---

### ২৩. Which CPU scheduling algorithm gives each process a fixed time quantum in turn?

- ক. First-Come First-Served
- খ. Shortest Job First
- গ. Priority scheduling
- **ঘ. Round Robin** ✅

**ব্যাখ্যা:** **Round Robin (RR)** preemptive অ্যালগরিদম। প্রতিটি প্রসেস পালাক্রমে নির্দিষ্ট **time quantum** পায়; শেষ না হলে ready queue-র শেষে ফেরে। Time-sharing সিস্টেমের জন্য উপযোগী।

**ভুল অপশন:**

- ক. FCFS: আগমনের ক্রমে, quantum নেই।
- খ. SJF: সবচেয়ে ছোট CPU burst আগে।
- গ. Priority: অগ্রাধিকার অনুযায়ী।

---

### ২৪. After the short-term scheduler selects a process, which module actually gives that process control of the CPU?

- **ক. Dispatcher** ✅
- খ. Loader
- গ. Spooler
- ঘ. Linker

**ব্যাখ্যা:** Short-term (CPU) scheduler প্রসেস **নির্বাচন** করে; **Dispatcher** তাকে CPU-র নিয়ন্ত্রণ **হস্তান্তর** করে। কাজ: context switch, user mode-এ যাওয়া, প্রোগ্রামের সঠিক স্থানে jump করা। Dispatch latency = প্রসেস থামিয়ে অন্যটি শুরুর সময়।

**ভুল অপশন:**

- খ. Loader প্রোগ্রাম মেমরিতে লোড করে।
- গ. Spooler আউটপুট/ইনপুট ডেটা বাফার করে (যেমন প্রিন্ট স্পুলিং)।
- ঘ. Linker object file জোড়া লাগায়।

---

### ২৫. Which scheduling criterion is defined as the number of processes completed per unit time?

- ক. Turnaround time
- খ. Response time
- **গ. Throughput** ✅
- ঘ. Waiting time

**ব্যাখ্যা:** **Throughput** = প্রতি একক সময়ে সম্পন্ন প্রসেসের সংখ্যা।

**ভুল অপশন:**

- ক. Turnaround time = জমা দেওয়া থেকে সম্পূর্ণ শেষ হওয়া পর্যন্ত মোট সময়।
- খ. Response time = জমা দেওয়ার পর প্রথম সাড়া পাওয়া পর্যন্ত সময়।
- ঘ. Waiting time = ready queue-তে অপেক্ষার মোট সময়।

---

### ২৬. What is the primary advantage of instruction pipelining?

- ক. Reduced memory usage
- **খ. Increased throughput** ✅
- গ. Simplified control unit
- ঘ. Reduced instruction count

**ব্যাখ্যা:** Pipelining-এ একাধিক ইনস্ট্রাকশনের বিভিন্ন ধাপ (fetch, decode, execute, memory, write-back) একসাথে চলে। তাই একটি ইনস্ট্রাকশনের latency কমে না, কিন্তু প্রতি একক সময়ে সম্পন্ন ইনস্ট্রাকশনের সংখ্যা, অর্থাৎ **throughput** বাড়ে (আদর্শভাবে প্রতি ক্লক সাইকেলে ১টি)।

**ভুল অপশন:**

- ক. মেমরি ব্যবহার কমে না।
- গ. Pipeline control unit আরও জটিল করে (hazard handling লাগে)।
- ঘ. ইনস্ট্রাকশন সংখ্যা প্রোগ্রাম/কম্পাইলারের বিষয়।

---

### ২৭. The time taken by a disk's read/write head to move to the required track is called:

- ক. Latency time
- **খ. Seek time** ✅
- গ. Transfer time
- ঘ. Rotational delay

**ব্যাখ্যা:** **Seek time** = read/write head-কে প্রয়োজনীয় track/cylinder-এ নিয়ে যেতে সময়।

⚠️ **নোট:** Rotational delay ও Latency time প্রায় সমার্থক, অর্থাৎ track পাওয়ার পর সঠিক sector ঘুরে আসার অপেক্ষা। Access time = seek + rotational latency + transfer।

**ভুল অপশন:**

- ক ও ঘ. Latency/Rotational delay = sector head-এর নিচে আসার অপেক্ষা।
- গ. Transfer time = ডেটা আসলে পড়া/লেখার সময়।

---

### ২৮. Which of the following is NOT one of the four necessary conditions for a deadlock?

- ক. Mutual exclusion
- খ. Hold and wait
- **গ. Preemption** ✅
- ঘ. Circular wait

**ব্যাখ্যা:** Deadlock-এর চারটি Coffman condition: **১. Mutual exclusion, ২. Hold and wait, ৩. No preemption, ৪. Circular wait।**

⚠️ **নোট:** চতুর্থ শর্তটি হলো **"No preemption"**, শুধু "Preemption" নয়। Preemption থাকলে (রিসোর্স জোর করে কেড়ে নেওয়া গেলে) deadlock হতো না। তাই "Preemption" শর্ত নয়।

**ভুল অপশন:** ক, খ, ঘ তিনটিই বৈধ শর্ত।

---

### ২৯. Banker's algorithm is used for:

- **ক. Deadlock avoidance** ✅
- খ. Page replacement
- গ. Disk scheduling
- ঘ. CPU scheduling

**ব্যাখ্যা:** Dijkstra-র **Banker's algorithm** রিসোর্স বরাদ্দের আগে পরীক্ষা করে সিস্টেম **safe state**-এ থাকবে কিনা। Unsafe হলে অনুরোধ স্থগিত রাখা হয়। এটি deadlock **avoidance**-এর ক্লাসিক অ্যালগরিদম।

**ভুল অপশন:**

- খ. Page replacement: FIFO, LRU, Optimal।
- গ. Disk scheduling: FCFS, SSTF, SCAN, C-SCAN।
- ঘ. CPU scheduling: FCFS, SJF, RR ইত্যাদি।

---

### ৩০. Requiring every process to request resources in a fixed, increasing order of resource types prevents which deadlock condition?

- ক. Mutual exclusion
- খ. Hold and wait
- গ. No preemption
- **ঘ. Circular wait** ✅

**ব্যাখ্যা:** রিসোর্স টাইপকে ক্রমিক সংখ্যা দিয়ে শুধু বাড়তি ক্রমে অনুরোধের নিয়ম করলে অপেক্ষার চক্র (cycle) তৈরি হতে পারে না। তাই **circular wait** প্রতিরোধ হয়।

**ভুল অপশন:**

- ক. কিছু রিসোর্স স্বভাবতই non-sharable, তাই mutual exclusion বাদ দেওয়া যায় না।
- খ. Hold and wait ঠেকাতে সব রিসোর্স একসাথে চাওয়া বা আগের রিসোর্স ছেড়ে দেওয়ার নিয়ম লাগে।
- গ. No preemption ঠেকাতে রিসোর্স জোর করে কেড়ে নেওয়ার নিয়ম লাগে।

---

### ৩১. What is the result of executing this MIPS instruction sequence? `lw $t0, 24($s4)` , `add $t1, $s1, $t0`, `sw $t1, 16($s4)`

- ক. A[4] = A[6] − g
- **খ. A[4] = A[6] + g** ✅
- গ. A[6] = A[4] + g
- ঘ. A[4] = A[6] + 24

**ব্যাখ্যা:** ধরা হয়েছে array A-এর base address `$s4`-এ এবং চলক `g` `$s1`-এ আছে। MIPS-এ word = 4 বাইট, তাই `A[i]`-এর offset = `4 × i`।

**সমাধান:**

- ধাপ ১: `lw $t0, 24($s4)` → offset 24 = 4 × 6, তাই `$t0 = A[6]`
- ধাপ ২: `add $t1, $s1, $t0` → `$t1 = g + A[6]`
- ধাপ ৩: `sw $t1, 16($s4)` → offset 16 = 4 × 4, তাই `A[4] = $t1`
- ফল: `A[4] = A[6] + g`

⚠️ **নোট:** `$s1 = g` প্রশ্নে স্পষ্ট লেখা নেই; এটি এই ক্লাসিক Patterson–Hennessy ধাঁচের প্রশ্নের স্বাভাবিক ধারণা। অপশনগুলোর মধ্যে কেবল খ-ই মেলে।

**যাচাই:** ধরি g = 10, A[6] = 5 → `$t1 = 15` → `A[4] = 15`। A[6] + g = 5 + 10 = 15 ✔

**ভুল অপশন:**

- ক. `add`-এর বদলে `sub` হলে হতো; এখানে যোগ আছে।
- গ. Store হয়েছে offset 16 (A[4]), A[6] নয়।
- ঘ. 24 হলো offset (বাইট), index নয়; এটি g-এর পরিবর্তে ধ্রুবক যোগ করছে, যা ভুল।

---

### ৩২. Intel 4004, the first microprocessor (introduced in 1971), was a:

- **ক. 4-bit processor** ✅
- খ. 8-bit processor
- গ. 16-bit processor
- ঘ. 32-bit processor

**ব্যাখ্যা:** Intel 4004 (১৯৭১) পৃথিবীর প্রথম বাণিজ্যিক মাইক্রোপ্রসেসর, **4-bit**। এটি ক্যালকুলেটরের জন্য (Busicom) বানানো হয়েছিল।

**ঘটনাক্রম (ইন্টেল প্রসেসর):** 4004 (1971, 4-bit) → 8008 (1972, 8-bit) → 8080 (1974) → 8085 (1976, 8-bit) → 8086 (1978, 16-bit) → 80386 (1985, 32-bit)

**ভুল অপশন:** 8-bit (8008/8085), 16-bit (8086), 32-bit (80386) পরবর্তী প্রজন্মের।

---

### ৩৩. Given that the array A is stored at base address in $s4 and each element is 4 bytes, what is the byte offset for A[4]?

- ক. 8
- **খ. 16** ✅
- গ. 12
- ঘ. 24

**ব্যাখ্যা:** Byte offset = element index × element size।

**সমাধান:**

- index = 4
- element size = 4 বাইট
- offset = 4 × 4
- offset = 16 বাইট

**যাচাই:** 16 ÷ 4 = 4 ✔ (এবং `lw $t0, 16($s4)` মানে A[4], যা প্রশ্ন ৩১-এর `sw` অংশের সাথে মেলে)।

**ভুল অপশন:**

- ক. 8 = A[2]-এর offset।
- গ. 12 = A[3]-এর offset।
- ঘ. 24 = A[6]-এর offset।

---

### ৩৪. Which statement correctly compares the 8085 and 8086 microprocessors?

- ক. 8085 is a 16-bit processor and 8086 is an 8-bit processor
- খ. 8085 has a 20-bit address bus
- গ. 8085 supports a pipelined architecture but 8086 does not
- **ঘ. 8086 can access 1 MB of memory while 8085 can access only 64 KB** ✅

**ব্যাখ্যা:**

| বৈশিষ্ট্য     | 8085        | 8086                                    |
| ------------- | ----------- | --------------------------------------- |
| ডেটা প্রসেসিং | 8-bit       | 16-bit                                  |
| Address bus   | 16-bit      | 20-bit                                  |
| মেমরি         | 2¹⁶ = 64 KB | 2²⁰ = 1 MB                              |
| Pipelining    | নেই         | আছে (fetch ও execute overlap, BIU + EU) |

**ভুল অপশন:**

- ক. ক্রম উল্টো; 8085 = 8-bit, 8086 = 16-bit।
- খ. 8085-এর address bus **16-bit**; 20-bit হলো 8086-এর।
- গ. উল্টো; pipelining আছে **8086**-এ, 8085-এ নেই।

---

### ৩৫. In the 8086, the fetch stage can prefetch up to how many instruction bytes into the instruction queue?

- ক. 4
- **খ. 6** ✅
- গ. 8
- ঘ. 16

**ব্যাখ্যা:** 8086-এর **BIU (Bus Interface Unit)** ইনস্ট্রাকশন **queue**-তে সর্বোচ্চ **৬ বাইট** আগাম আনতে (prefetch) পারে। EU (Execution Unit) queue থেকে নিয়ে execute করে।

⚠️ **নোট:** 8088-এর queue **৪ বাইটের**। তাই অপশন ক (4) হলো 8088-এর মান, ফাঁদ। প্রশ্নটি 8086 নিয়ে, সঠিক উত্তর ৬।

**ভুল অপশন:** 4 (8088), 8 ও 16 কোনো 8086 queue-র আকার নয়।

---

### ৩৬. Which register holds the memory address of the next instruction to be fetched and executed?

- ক. Accumulator
- খ. Stack pointer
- **গ. Program counter** ✅
- ঘ. Instruction register

**ব্যাখ্যা:** **Program Counter (PC)** পরবর্তী ইনস্ট্রাকশনের মেমরি ঠিকানা ধারণ করে। প্রতিটি fetch-এর পর এটি স্বয়ংক্রিয়ভাবে বাড়ে (8086-এ IP, Instruction Pointer)।

**ভুল অপশন:**

- ক. Accumulator ALU-র ফলাফল ও অপারেন্ড রাখে।
- খ. Stack pointer stack-এর শীর্ষ ঠিকানা রাখে।
- ঘ. Instruction register **বর্তমানে fetch করা** ইনস্ট্রাকশন নিজেই রাখে (ঠিকানা নয়)।

---

### ৩৭. Zero, Carry and Sign bits, which are set or reset after an ALU operation, are known as:

- **ক. Flags** ✅
- খ. Opcodes
- গ. Mnemonics
- ঘ. Address lines

**ব্যাখ্যা:** ALU অপারেশনের পর অবস্থা জানাতে কিছু বিট সেট/রিসেট হয়, এগুলো **Flags** (Flag register/PSW)। 8085-এর ৫টি ফ্ল্যাগ: **S (Sign), Z (Zero), AC (Auxiliary Carry), P (Parity), CY (Carry)**।

**ভুল অপশন:**

- খ. Opcode = অপারেশন কোড (ইনস্ট্রাকশনের কী করতে হবে অংশ)।
- গ. Mnemonic = ইনস্ট্রাকশনের স্মারক নাম (MOV, ADD)।
- ঘ. Address lines = মেমরি ঠিকানার বাস।

---

### ৩৮. The 8085 instruction MVI B, 45H (load the value 45H into register B) uses which addressing mode?

- ক. Direct
- খ. Register
- গ. Register indirect
- **ঘ. Immediate** ✅

**ব্যাখ্যা:** ইনস্ট্রাকশনেই ডেটা (45H) সরাসরি দেওয়া থাকে। **MVI = Move Immediate**। তাই **Immediate addressing**।

**ভুল অপশন:**

- ক. Direct-এ ডেটার মেমরি ঠিকানা দেওয়া থাকে (যেমন LDA 3050H)।
- খ. Register addressing-এ উৎস ও গন্তব্য উভয়ই রেজিস্টার (MOV B, C)।
- গ. Register indirect-এ ঠিকানা রেজিস্টার-জোড়ে (HL) থাকে (MOV B, M)।

---

### ৩৯. The instruction LDA 3050H (load the accumulator with the content of memory location 3050H) uses:

- ক. Immediate addressing
- **খ. Direct addressing** ✅
- গ. Implicit addressing
- ঘ. Register addressing

**ব্যাখ্যা:** ইনস্ট্রাকশনে ডেটার **সরাসরি মেমরি ঠিকানা (3050H)** দেওয়া আছে। সেই ঠিকানার content accumulator-এ যায়। তাই **Direct addressing**।

**ভুল অপশন:**

- ক. Immediate-এ ডেটাই থাকে, ঠিকানা নয়।
- গ. Implicit-এ কোনো অপারেন্ড ঠিকানা বলা থাকে না (যেমন CMA)।
- ঘ. Register addressing-এ অপারেন্ড রেজিস্টারে থাকে।

---

### ৪০. In the 8085 instruction MOV B, M, the memory address of the operand is taken from the HL register pair. This is:

- ক. Direct addressing
- খ. Immediate addressing
- **গ. Register indirect addressing** ✅
- ঘ. Implicit addressing

**ব্যাখ্যা:** `M` মানে HL রেজিস্টার-জোড় যে মেমরি ঠিকানা নির্দেশ করে সেই লোকেশন। অপারেন্ডের ঠিকানা সরাসরি লেখা নেই, রেজিস্টারের ভেতরে আছে। এটিই **Register indirect addressing**।

**ভুল অপশন:**

- ক. Direct-এ ঠিকানা ইনস্ট্রাকশনে থাকে।
- খ. Immediate-এ ডেটা ইনস্ট্রাকশনে থাকে।
- ঘ. Implicit-এ অপারেন্ড ইনস্ট্রাকশনের অন্তর্নিহিত থাকে।

---

### ৪১. Instructions such as RLC and RRC, which work only on the accumulator and need no operand address, use:

- **ক. Implicit addressing** ✅
- খ. Direct addressing
- গ. Immediate addressing
- ঘ. Register indirect addressing

**ব্যাখ্যা:** RLC (Rotate Left Accumulator), RRC (Rotate Right Accumulator) অপারেন্ড ছাড়াই accumulator-এর উপর কাজ করে। অপারেন্ড ইনস্ট্রাকশনের অন্তর্নিহিত, তাই **Implicit (Implied) addressing**। অনুরূপ উদাহরণ: CMA, STC, DAA।

**ভুল অপশন:** খ, গ, ঘ-তে ঠিকানা বা ডেটা/রেজিস্টার-জোড় স্পষ্টভাবে লাগে, যা এখানে নেই।

---

### ৪২. What is the purpose of the following instruction: `lw $t0, 24($s4)`

- ক. Load the base address of array A into $t0.
- **খ. Load the value of A[6] into $t0.** ✅
- গ. Store the value at $t0 into memory.
- ঘ. Add 24 to the value in $s4 and store in $t0.

**ব্যাখ্যা:** `lw` = load word। এটি memory address `24 + $s4` থেকে ১টি word (৪ বাইট) `$t0`-তে লোড করে।

**সমাধান:**

- ঠিকানা = `$s4 + 24`
- word = 4 বাইট, তাই index = 24 ÷ 4
- index = 6
- সুতরাং `$t0 = A[6]`

⚠️ **নোট:** ধরা হয়েছে `$s4`-এ int array A-এর base address আছে (প্রশ্ন ৩১ ও ৩৩-এর সাথে সঙ্গতিপূর্ণ)।

**যাচাই:** 6 × 4 = 24 ✔

**ভুল অপশন:**

- ক. Base address লোড করতে `la` বা `move` লাগে; `lw` মেমরি থেকে মান আনে।
- গ. মেমরিতে রাখার কাজ করে `sw`।
- ঘ. `$s4 + 24` হিসাব হয় শুধু ঠিকানা বের করতে; যোগফল `$t0`-তে যায় না (সেটার কাজ `addi`)।

---

### ৪৩. A processor with multiple pipelines that can execute more than one instruction per clock cycle is called a:

- ক. Scalar processor
- **খ. Superscalar processor** ✅
- গ. Microcontroller
- ঘ. Co-processor

**ব্যাখ্যা:** **Superscalar processor**-এ একাধিক execution unit/pipeline থাকে, তাই প্রতি ক্লক সাইকেলে একাধিক ইনস্ট্রাকশন issue ও execute করা যায় (IPC > 1)। উদাহরণ: Intel Pentium (প্রথম x86 superscalar)।

**ভুল অপশন:**

- ক. Scalar: প্রতি ক্লকে সর্বোচ্চ ১টি ইনস্ট্রাকশন।
- গ. Microcontroller: CPU, মেমরি ও I/O একই চিপে (এমবেডেড কাজের জন্য)।
- ঘ. Co-processor: মূল CPU-কে সহায়তাকারী বিশেষ প্রসেসর (যেমন math co-processor)।

---

### ৪৪. Fourth-generation computers are mainly based on:

- ক. Vacuum tubes
- খ. Transistors
- **গ. VLSI circuits** ✅
- ঘ. Artificial intelligence

**ব্যাখ্যা:** চতুর্থ প্রজন্ম (১৯৭১–বর্তমান) **LSI/VLSI** ও **মাইক্রোপ্রসেসর**-ভিত্তিক। একটি চিপে হাজার থেকে লক্ষ লক্ষ ট্রানজিস্টর। পার্সোনাল কম্পিউটার এই যুগের ফসল।

**ঘটনাক্রম (প্রজন্ম):**

- ১ম (1940–56): Vacuum tube
- ২য় (1956–63): Transistor
- ৩য় (1964–71): Integrated Circuit (IC)
- ৪র্থ (1971–): Microprocessor, LSI/VLSI
- ৫ম: AI-কেন্দ্রিক ধারণা

⚠️ **নোট:** কিছু বইয়ে ৪র্থ প্রজন্ম "LSI" ও ৫ম প্রজন্ম "VLSI/ULSI" বলা হয়। এই প্রশ্নে অপশনে LSI নেই, তাই **VLSI**-ই সঠিক।

**ভুল অপশন:**

- ক. Vacuum tube = ১ম প্রজন্ম।
- খ. Transistor = ২য় প্রজন্ম।
- ঘ. AI = ৫ম প্রজন্মের লক্ষ্য।

---

### ৪৫. Cache memory improves performance because programs tend to access the same and nearby memory locations repeatedly. This principle is called:

- **ক. Locality of reference** ✅
- খ. Virtual addressing
- গ. Memory interleaving
- ঘ. Demand paging

**ব্যাখ্যা:** **Locality of reference** দুই ধরনের: **Temporal** (সম্প্রতি ব্যবহৃত ডেটা আবার ব্যবহৃত হবে) ও **Spatial** (কাছাকাছি ঠিকানার ডেটাও লাগবে)। এই নীতির কারণেই cache-এ রাখা ডেটার hit ratio বেশি হয়।

**ভুল অপশন:**

- খ. Virtual addressing: ঠিকানা ম্যাপিং কৌশল।
- গ. Memory interleaving: মেমরি ব্যাংক ভাগ করে ব্যান্ডউইথ বাড়ানো।
- ঘ. Demand paging: প্রয়োজনে পেজ আনা (cache-এর নীতি নয়)।

---

### ৪৬. The small, extremely fast memory placed between the CPU and main memory is called:

- ক. Virtual memory
- খ. Secondary memory
- গ. ROM
- **ঘ. Cache memory** ✅

**ব্যাখ্যা:** **Cache memory** (SRAM) CPU ও main memory-র গতির ব্যবধান কমায়। ছোট, অতি দ্রুত, ব্যয়বহুল; স্তর L1, L2, L3।

**ভুল অপশন:**

- ক. Virtual memory: ডিস্ক ব্যবহার করে মেমরির বিভ্রম।
- খ. Secondary memory: ডিস্ক/SSD, ধীর।
- গ. ROM: স্থায়ী, শুধু পঠনযোগ্য মেমরি।

---

### ৪৭. A program written in a high-level language, before it is compiled, is called a(n):

- ক. Object program
- **খ. Source program** ✅
- গ. Executable program
- ঘ. Machine code

**ব্যাখ্যা:** উচ্চস্তরীয় ভাষায় (C, Java, Python) লেখা, compile-এর আগের প্রোগ্রামকে **Source program (source code)** বলে। রূপান্তর-ক্রম: Source → (Compiler) → Object → (Linker) → Executable।

**ভুল অপশন:**

- ক. Object program = compile-এর ফল (machine code-এর খণ্ড)।
- গ. Executable = linker-এর পর চালানোর উপযোগী ফাইল।
- ঘ. Machine code = 0/1-এ লেখা নির্দেশ।

---

### ৪৮. Which unit of the CPU tells the memory, ALU and I/O devices how to respond to a program's instructions?

- ক. Arithmetic Logic Unit
- খ. Input unit
- **গ. Control unit** ✅
- ঘ. Output unit

**ব্যাখ্যা:** **Control Unit (CU)** ইনস্ট্রাকশন fetch ও decode করে এবং control signal পাঠিয়ে মেমরি, ALU ও I/O ডিভাইসের কাজ সমন্বয় করে। একে কম্পিউটারের "স্নায়ুকেন্দ্র" বলা হয়।

**ভুল অপশন:**

- ক. ALU শুধু গাণিতিক/লজিক্যাল গণনা করে।
- খ, ঘ. Input/Output unit ডেটা আদান-প্রদানের মাধ্যম।

---

### ৪৯. Main memory (RAM) is generally made of:

- **ক. Semiconductors** ✅
- খ. Magnetic platters
- গ. Optical discs
- ঘ. Magnetic tape

**ব্যাখ্যা:** RAM **semiconductor** (সিলিকনভিত্তিক IC) দিয়ে তৈরি: DRAM (capacitor + transistor) ও SRAM (flip-flop)। দ্রুত, volatile।

**ভুল অপশন:**

- খ. Magnetic platters = হার্ড ডিস্ক।
- গ. Optical discs = CD/DVD/Blu-ray।
- ঘ. Magnetic tape = ব্যাকআপ/আর্কাইভ স্টোরেজ।

---

### ৫০. Which of the following is NOT one of the main functional units of a computer?

- ক. Input unit
- খ. Arithmetic & Logic Unit
- গ. Control unit
- **ঘ. Compiler** ✅

**ব্যাখ্যা:** কম্পিউটারের প্রধান functional unit: **Input unit, Memory unit, ALU, Control unit, Output unit** (ALU + CU মিলে CPU)। **Compiler** একটি **সফটওয়্যার (translator)**, হার্ডওয়্যার ইউনিট নয়।

**ভুল অপশন:** ক, খ, গ তিনটিই প্রধান functional unit।

---
