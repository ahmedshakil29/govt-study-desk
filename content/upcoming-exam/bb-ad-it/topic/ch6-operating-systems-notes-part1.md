# ch06-OS - Part 1

# Operating Systems — Exam Notes (Part 1)

**Bangladesh Bank Assistant Director (ICT) | BCS | সরকারি IT Recruitment**
**Part 1 কভার করে:** (1) OS Basics, Functions, Types, Kernel → (2) System Calls, Modes, Interrupts, Booting → (3) Process → (4) Threads

> 📌 Preliminary MCQ-তে প্রতিটি ভুল উত্তরে **0.25** কাটা যায়। তাই এই Notes-এ **Differences** ও **Exam Traps** সবচেয়ে গুরুত্ব পেয়েছে।
> ⚠️ চিহ্নিত অংশে বই/সোর্সে মতভেদ আছে।

---

# 1. OS Basics, Functions, Types, Kernel

## 1.1 Topic Introduction

**Operating System (OS)** is system software that manages computer hardware and software resources and provides common services for application programs.

OS হলো **User/Application ও Hardware-এর মাঝখানের মধ্যস্থতাকারী (intermediary)**। OS না থাকলে প্রতিটি Program-কে নিজেই CPU, Memory, Disk নিয়ন্ত্রণ করতে হতো।

```
+-----------------------------------+
|   User                            |
+-----------------------------------+
|   Application Programs (Word,...) |
+-----------------------------------+
|   Operating System                |
+-----------------------------------+
|   Hardware (CPU, RAM, Disk, I/O)  |
+-----------------------------------+
```

**OS-এর দুটি মূল Goal:**

- **Convenience** — ব্যবহারকারীর জন্য কম্পিউটার ব্যবহার সহজ করা
- **Efficiency** — Hardware Resource-এর দক্ষ ব্যবহার

**দুই ভূমিকা:**

- **Resource Manager (Resource Allocator)** — CPU, Memory, I/O ভাগ করে দেয়
- **Control Program** — Program-এর ভুল ও অপব্যবহার ঠেকায়

## 1.2 Functions of OS

| Function                         | কাজ                                                                           |
| -------------------------------- | ----------------------------------------------------------------------------- |
| **Process Management**           | Process create/terminate, CPU Scheduling, Synchronization, Deadlock handling  |
| **Memory Management**            | Memory allocate/deallocate, Virtual Memory, কে কোন অংশ ব্যবহার করছে তার হিসাব |
| **File Management**              | File/Directory তৈরি, মোছা, Access control                                     |
| **Device (I/O) Management**      | Device Driver, Buffering, Caching, Spooling                                   |
| **Secondary Storage Management** | Free space, Disk Scheduling                                                   |
| **Security & Protection**        | Authentication, Authorization, Access control                                 |
| **User Interface**               | CLI, GUI                                                                      |
| **Error Detection & Handling**   | Hardware/Software error ধরা ও সামলানো                                         |

## 1.3 Types of Operating Systems

### (ক) Batch OS

- একই ধরনের Job একত্র করে (**batch**) একসাথে চালানো হয়; **ব্যবহারকারীর সাথে সরাসরি Interaction নেই**।
- Job Operator দিয়ে জমা হতো (Punch card যুগ)।
- ❌ অসুবিধা: **CPU প্রায়ই Idle থাকে** (I/O-র সময়), Turnaround Time বেশি, Debug কঠিন।
- 🏦 **Banking উদাহরণ:** **End-of-Day (EOD) processing**, Payroll, Statement generation — এখনও Batch Processing-এর ধারণায় চলে।

### (খ) Multiprogramming OS

- **একাধিক Job একসাথে Memory-তে** থাকে। একটি Job I/O-র জন্য অপেক্ষা করলে CPU আরেকটিকে দেওয়া হয়।
- **লক্ষ্য: CPU Utilization সর্বোচ্চ করা।**
- Memory-তে থাকা Job সংখ্যাকে বলে **Degree of Multiprogramming**।
- এখানে CPU সাধারণত Job নিজে ছাড়লে (I/O বা শেষ হলে) বদলায়; Time-slice বাধ্যতামূলক নয়।

### (গ) Multitasking / Time-Sharing OS

- Multiprogramming-এর সম্প্রসারণ; CPU কে খুব ছোট **Time Quantum (Time Slice)** দিয়ে Process-দের মধ্যে দ্রুত ঘোরানো হয় (**Round-robin-style**)।
- **লক্ষ্য: Response Time কমানো**, Interactive ব্যবহার।
- উদাহরণ: UNIX/Linux, Windows, macOS।

### (ঘ) Multiprocessing OS

- **একাধিক CPU/Core** (tightly coupled) একই Memory ও Bus শেয়ার করে।
- সুবিধা: **Throughput বাড়ে**, Reliability বাড়ে (Graceful degradation)।
- দুই ধরন: **SMP (Symmetric)** — সব CPU সমান ক্ষমতা, একই OS কপি চালায়; **AMP (Asymmetric)** — Master–Slave।

### (ঙ) Real-Time OS (RTOS)

নির্দিষ্ট **Deadline**-এর মধ্যে Response দিতে হয়।

| বৈশিষ্ট্য                        | **Hard RTOS**                              | **Soft RTOS**                              |
| -------------------------------- | ------------------------------------------ | ------------------------------------------ |
| Deadline মিস হলে                 | **সিস্টেম ব্যর্থ/ক্ষতিকর**                 | কর্মক্ষমতা কমে, তবে চলে                    |
| Deadline                         | কঠোরভাবে বাধ্যতামূলক                       | নমনীয়                                     |
| উদাহরণ                           | Pacemaker, Airbag, Missile, Flight control | Video streaming, Online gaming, Multimedia |
| Secondary storage/Virtual memory | সাধারণত নেই                                | থাকতে পারে                                 |

> **Firm RTOS** (তৃতীয় ধরন): Deadline পেরোলে ফলাফল **মূল্যহীন** কিন্তু বড় ক্ষতি নয়।

### (চ) Distributed OS

- **একাধিক স্বাধীন কম্পিউটার** Network দিয়ে যুক্ত, কিন্তু ব্যবহারকারীর কাছে **একটি একক সিস্টেম** মনে হয় (**Transparency**)। **Loosely coupled**।
- সুবিধা: Resource Sharing, Load Sharing, Reliability, Speedup।

### (ছ) Network OS (NOS)

- প্রতিটি কম্পিউটার **নিজ নিজ OS** চালায়; ব্যবহারকারী **জানে** যে আলাদা মেশিন আছে এবং নিজে Remote Machine-এ Login/File Copy করে।
- উদাহরণ: Windows Server, Novell NetWare, UNIX Server।

### (জ) অন্যান্য

- **Embedded OS** — নির্দিষ্ট Device-এ (Router, ATM, Smart TV)।
- **Mobile OS** — Android, iOS (বাংলাদেশে **MFS App** — bKash, Nagad — এসব OS-এ চলে)।

### 📊 Comparison: Multiprogramming vs Multitasking vs Multiprocessing

| বিষয়          | **Multiprogramming** | **Multitasking**       | **Multiprocessing**        |
| -------------- | -------------------- | ---------------------- | -------------------------- |
| মূল ধারণা      | একাধিক Job Memory-তে | CPU Time-slice করে ভাগ | একাধিক **CPU**             |
| লক্ষ্য         | **CPU Utilization**  | **Response Time**      | **Throughput/Reliability** |
| CPU সংখ্যা     | ১টি যথেষ্ট           | ১টি যথেষ্ট             | **একাধিক**                 |
| Context switch | I/O বা Job শেষে      | Time quantum শেষে      | প্রতি CPU-তে               |

### 📊 Comparison: Distributed OS vs Network OS

| বিষয়              | **Distributed OS**                  | **Network OS**            |
| ------------------ | ----------------------------------- | ------------------------- |
| ব্যবহারকারীর ধারণা | **একটি একক সিস্টেম** (Transparency) | **একাধিক আলাদা মেশিন**    |
| OS কপি             | একটি Global OS-এর মতো আচরণ          | প্রতি মেশিনে স্বতন্ত্র OS |
| Coupling           | বেশি Integrated                     | তুলনামূলক Loose           |

## 1.4 Kernel

**Kernel** is the core component of an OS that always resides in main memory and has complete control over everything in the system.

> **Shell** হলো ব্যবহারকারী ও Kernel-এর মধ্যে Interface (Command Interpreter)। **Kernel ≠ Shell।**

### Kernel-এর প্রকারভেদ

```
Monolithic Kernel           Microkernel
+-------------------+       +--------------------+
| FS | Drivers | IPC|       | User space:        |
| Memory | Scheduler|       |  FS, Drivers, Net  |
|  (সব Kernel space)|       +--------------------+
+-------------------+       | Kernel: IPC, basic |
                            | Mem, Scheduling    |
                            +--------------------+
```

| Kernel          | বৈশিষ্ট্য                                                                                                                                 | উদাহরণ                                      |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **Monolithic**  | সব OS Service **একটি বড় Kernel space-এ**; দ্রুত, কিন্তু একটি Bug পুরো সিস্টেম Crash করাতে পারে                                           | **Linux**, Traditional UNIX, MS-DOS         |
| **Microkernel** | Kernel-এ **শুধু ন্যূনতম সেবা** (IPC, Basic scheduling, Memory); বাকি সব **User space**-এ; নিরাপদ ও Modular, কিন্তু **IPC Overhead-এ ধীর** | **MINIX**, QNX, Mach                        |
| **Hybrid**      | Monolithic + Microkernel-এর মিশ্রণ                                                                                                        | **Windows NT (Windows 10/11)**, macOS (XNU) |
| **Exokernel**   | Hardware Resource সরাসরি Application-কে দেয়, Abstraction ন্যূনতম                                                                         | গবেষণা-ভিত্তিক (MIT)                        |

### 📊 Monolithic vs Microkernel

| বিষয়                | **Monolithic**                | **Microkernel**       |
| -------------------- | ----------------------------- | --------------------- |
| Service-এর অবস্থান   | Kernel space                  | User space (বেশিরভাগ) |
| Speed                | **দ্রুত**                     | তুলনামূলক ধীর         |
| Reliability/Security | কম (Bug-এ পুরো সিস্টেম Crash) | **বেশি**              |
| Size                 | বড়                           | ছোট                   |
| Extensibility        | কঠিন                          | সহজ                   |

> ⚠️ **মতভেদ:** Linux **Monolithic**, তবে **Loadable Kernel Modules (LKM)** সমর্থন করে (Modular monolithic)। Windows NT-কে Microsoft **Hybrid** বলে; কিছু পণ্ডিত এটিকে কার্যত Monolithic মনে করেন। MCQ-তে সাধারণ উত্তর: **Linux = Monolithic, Windows = Hybrid, MINIX = Microkernel**।
> 📱 **Android** Linux Kernel ব্যবহার করে।

## 1.5 🏦 Bangladesh / Banking Context

- **Data Centre**-তে Server OS হিসেবে **Linux ও Windows Server** বহুল ব্যবহৃত; **Mainframe**-এ **Batch Processing** (EOD) এখনও গুরুত্বপূর্ণ।
- Virtualization-এ একটি **Hypervisor** একাধিক Virtual Machine (প্রতিটি নিজস্ব OS) চালায় — Cloud-এর ভিত্তি।

## 1.6 ❗ Exam Traps (Subtopic 1)

1. **Kernel ≠ Shell** — Shell হলো Interface, Kernel হলো Core।
2. **Multiprogramming-এর লক্ষ্য CPU Utilization; Time-sharing-এর লক্ষ্য Response Time।**
3. **Hard RTOS = Deadline মিস মানেই ব্যর্থতা**; Video streaming **Soft**।
4. **Distributed OS** = ব্যবহারকারী একটি সিস্টেম দেখে; **Network OS** = আলাদা মেশিন দেখে।
5. Multiprocessing মানে **একাধিক CPU**; Multitasking মানে **একাধিক Task** (এক CPU-তেও সম্ভব)।
6. **Microkernel ধীর** (IPC overhead) কিন্তু **বেশি নিরাপদ**।
7. Batch OS-এ **Interaction নেই**।

## 1.7 ⚡ Quick Revision (Subtopic 1)

- **Mnemonic (OS Functions):** **"P-M-F-D-S"** = Process, Memory, File, Device, Security।
- **এক লাইনের পার্থক্য:** Multiprogramming = _অনেক Job Memory-তে_; Multitasking = _CPU ঘুরিয়ে ঘুরিয়ে_; Multiprocessing = _অনেক CPU_।
- Linux = Monolithic | Windows = Hybrid | MINIX = Micro।

---

# 2. System Calls, User/Kernel Mode, Interrupts, Booting

## 2.1 System Call

**System Call** is the programmatic way in which a user program requests a service from the OS kernel.

- User Program সরাসরি Hardware বা Kernel Code ব্যবহার করতে পারে না; System Call হলো **Kernel-এ ঢোকার নিয়ন্ত্রিত দরজা**।
- সাধারণত Programmer সরাসরি System Call না ডেকে **API** (যেমন POSIX, Win32) ব্যবহার করে; API Function ভেতরে System Call ডাকে।

### System Call-এর ধরন

| ধরন                         | উদাহরণ (UNIX/Linux)                      | উদাহরণ (Windows)                   |
| --------------------------- | ---------------------------------------- | ---------------------------------- |
| **Process Control**         | `fork()`, `exec()`, `exit()`, `wait()`   | `CreateProcess()`, `ExitProcess()` |
| **File Management**         | `open()`, `read()`, `write()`, `close()` | `CreateFile()`, `ReadFile()`       |
| **Device Management**       | `ioctl()`, `read()`, `write()`           | `ReadConsole()`                    |
| **Information Maintenance** | `getpid()`, `alarm()`, `sleep()`         | `GetCurrentProcessID()`            |
| **Communication**           | `pipe()`, `shmget()`, `socket()`         | `CreatePipe()`                     |
| **Protection**              | `chmod()`, `chown()`, `umask()`          | `SetFileSecurity()`                |

**Parameter Passing-এর তিন পদ্ধতি:** (১) **Register**-এ, (২) **Memory Block/Table**-এ (ঠিকানা Register-এ), (৩) **Stack**-এ।

### System Call-এর ধাপ

```
User program → library wrapper → TRAP (software interrupt)
→ mode bit: user → kernel → kernel কাজ করে
→ return → mode bit: kernel → user
```

## 2.2 User Mode vs Kernel Mode

OS **Dual-Mode Operation** দিয়ে নিজেকে ও সিস্টেমকে রক্ষা করে, **Mode Bit** দিয়ে।

| বিষয়                  | **User Mode**  | **Kernel Mode** (Supervisor/Privileged)    |
| ---------------------- | -------------- | ------------------------------------------ |
| Mode bit               | **1**          | **0**                                      |
| ক্ষমতা                 | সীমিত          | **সম্পূর্ণ Hardware access**               |
| Privileged instruction | চালানো যায় না | চালানো যায়                                |
| Crash হলে              | শুধু ঐ Process | **পুরো সিস্টেম Crash (BSOD/Kernel Panic)** |
| কে চলে                 | Application    | OS Kernel, Driver                          |

> ⚠️ Mode bit-এর মান (0/1) সোর্সভেদে ভিন্ন হতে পারে; **Silberschatz-এ Kernel = 0, User = 1** (সবচেয়ে প্রচলিত)। Intel x86-এ Ring 0 = Kernel, Ring 3 = User।

**Privileged Instructions (শুধু Kernel Mode):**

- I/O Instruction, Interrupt Disable/Enable
- Timer-এর মান Set করা
- Memory Management Register পরিবর্তন
- Mode bit নিজে পরিবর্তন করা

**User Mode-এ করা যায়:** System Clock **পড়া**, সাধারণ Arithmetic, **Trap Instruction** চালানো।

> User Mode-এ Privileged Instruction চালালে CPU **Trap** (exception) দেয় এবং OS Process-টি বন্ধ করে।

**Timer:** CPU কে এক Process যেন চিরকাল দখল না রাখে, তাই OS **Timer Interrupt** সেট করে।

## 2.3 Interrupt, Trap, Exception

**Interrupt** is a signal to the CPU that an event needs immediate attention. CPU বর্তমান কাজ সংরক্ষণ করে **ISR** চালায়, তারপর আগের কাজে ফেরে।

### শ্রেণিবিভাগ

| ধরন                           | উৎস                    | প্রকৃতি          | উদাহরণ                                                |
| ----------------------------- | ---------------------- | ---------------- | ----------------------------------------------------- |
| **Hardware Interrupt**        | বাহ্যিক Device         | **Asynchronous** | Keyboard, Disk I/O শেষ, Timer                         |
| **Software Interrupt / Trap** | Program-এর Instruction | **Synchronous**  | System Call (`int 0x80`)                              |
| **Exception**                 | CPU-র ভেতর ত্রুটি      | **Synchronous**  | Divide by zero, Invalid memory access, **Page Fault** |

**Exception-এর উপবিভাগ:**

- **Trap** — ইচ্ছাকৃত (System call, Debug breakpoint); পরের Instruction-এ ফেরে
- **Fault** — পুনরুদ্ধারযোগ্য (যেমন **Page Fault**); **একই Instruction আবার** চালানো হয়
- **Abort** — অপুনরুদ্ধারযোগ্য গুরুতর ত্রুটি

**মূল শব্দ:**

- **ISR (Interrupt Service Routine / Handler)** — Interrupt সামলানোর Code
- **Interrupt Vector Table (IVT)** — প্রতিটি Interrupt-এর ISR-এর ঠিকানার তালিকা
- **Maskable** (বন্ধ করা যায়) vs **Non-maskable (NMI)** (বন্ধ করা যায় না, যেমন Hardware failure)

### Interrupt vs Polling

| বিষয়       | **Interrupt**             | **Polling**                                 |
| ----------- | ------------------------- | ------------------------------------------- |
| ধারণা       | Device নিজে CPU কে জানায় | CPU বারবার Device-এর অবস্থা **পরীক্ষা** করে |
| CPU ব্যবহার | **দক্ষ**                  | **CPU Cycle নষ্ট** (Busy waiting)           |
| কখন ভালো    | সাধারণ ক্ষেত্রে           | খুব দ্রুত, ঘন ঘন Event হলে                  |

> **DMA (Direct Memory Access):** বড় Data ট্রান্সফারে CPU বাদ দিয়ে Device সরাসরি Memory-তে লেখে; শেষে **একটি Interrupt** দেয়।

## 2.3a ⚙️ Interrupt Handling Steps

```
1. Interrupt আসে
2. CPU বর্তমান Process-এর state (PC, registers) সংরক্ষণ করে
3. IVT থেকে ISR-এর ঠিকানা পায়
4. ISR চলে (Kernel Mode)
5. সংরক্ষিত state ফিরিয়ে Process পুনরায় চলে
```

## 2.4 Booting

**Booting** is the process of starting a computer and loading the OS kernel into main memory. **Bootstrap Program** সাধারণত **ROM/EEPROM (Firmware)**-এ থাকে।

### Boot Sequence

```mermaid
flowchart LR
  A[Power ON] --> B[BIOS/UEFI Firmware]
  B --> C[POST]
  C --> D[Boot Device খোঁজা]
  D --> E[Bootloader<br/>GRUB / Windows Boot Manager]
  E --> F[Kernel Load]
  F --> G[init / systemd<br/>বা smss.exe]
  G --> H[Login / Desktop]
```

1. **Power ON** → CPU Firmware (BIOS/UEFI) চালু করে
2. **POST (Power-On Self-Test)** — RAM, CPU, Keyboard ইত্যাদি Hardware পরীক্ষা
3. Firmware **Boot Device** (HDD/SSD/USB) খোঁজে
4. **Bootloader** চালু (BIOS-এ **MBR**-এর Code; UEFI-তে **EFI System Partition**-এর `.efi` ফাইল)
5. Bootloader **Kernel** Memory-তে Load করে
6. Kernel Initialize হয়; **প্রথম Process** চালু — Linux-এ **init/systemd (PID 1)**, Windows-এ **smss.exe**
7. Login/Desktop

| OS          | Bootloader                                         | Kernel                  |
| ----------- | -------------------------------------------------- | ----------------------- |
| **Linux**   | **GRUB**                                           | `vmlinuz` (+ initramfs) |
| **Windows** | **Windows Boot Manager (bootmgr)** → `winload.exe` | `ntoskrnl.exe`          |

### BIOS vs UEFI

| বিষয়            | **BIOS**                  | **UEFI**                              |
| ---------------- | ------------------------- | ------------------------------------- |
| পূর্ণরূপ         | Basic Input/Output System | Unified Extensible Firmware Interface |
| Partition Scheme | **MBR**                   | **GPT** (MBR-ও সমর্থন করতে পারে)      |
| Mode             | 16-bit                    | 32/64-bit                             |
| Boot Speed       | ধীর                       | **দ্রুত**                             |
| Interface        | Text-only                 | **GUI + Mouse** সম্ভব                 |
| Security         | নেই                       | **Secure Boot**                       |
| Disk size সীমা   | ~2 TB (MBR)               | **অনেক বড়** (GPT)                    |

### MBR vs GPT

| বিষয়              | **MBR**                                                                         | **GPT**                              |
| ------------------ | ------------------------------------------------------------------------------- | ------------------------------------ |
| পূর্ণরূপ           | Master Boot Record                                                              | GUID Partition Table                 |
| সর্বোচ্চ Disk size | **~2 TB**                                                                       | প্রায় **9.4 ZB** (প্রচলিত ধরা হয়)  |
| Primary Partition  | সর্বোচ্চ **4টি**                                                                | **128টি** পর্যন্ত (Windows-এ)        |
| Boot sector আকার   | **512 bytes** (446 byte Boot code + 64 byte Partition table + 2 byte Signature) | —                                    |
| Redundancy         | নেই                                                                             | **আছে** (Backup header Disk-এর শেষে) |

### Cold Boot vs Warm Boot

| বিষয়  | **Cold Boot (Hard)** | **Warm Boot (Soft)**          |
| ------ | -------------------- | ----------------------------- |
| অবস্থা | Power বন্ধ থেকে চালু | **Power বন্ধ না করে** Restart |
| উপায়  | Power Button         | Restart, `Ctrl+Alt+Del`       |
| POST   | **পূর্ণ**            | সাধারণত **এড়িয়ে যেতে পারে** |

## 2.5 ❗ Exam Traps (Subtopic 2)

1. **Trap = Software interrupt (Synchronous)**; **Hardware interrupt = Asynchronous**।
2. **Page Fault = Fault (Exception)**, ও Instruction আবার চালানো হয়।
3. **System Clock পড়া User Mode-এ সম্ভব**, কিন্তু **Set করা Kernel Mode-এ**।
4. **Trap Instruction নিজে Privileged নয়** — এটাই User থেকে Kernel-এ যাওয়ার উপায়।
5. **MBR = 4 Primary Partition, ~2 TB**; GPT-তে এই সীমা নেই।
6. **Boot Sequence-এ প্রথমে Firmware/POST**, তারপর Bootloader, তারপর Kernel।
7. **Linux-এর প্রথম Process PID 1 = init/systemd**।
8. Polling-এ **CPU ব্যস্ত থেকে অপেক্ষা** করে।

## 2.6 ⚡ Quick Revision (Subtopic 2)

- **Boot Mnemonic:** **"P-P-B-K-I"** = Power → POST → Bootloader → Kernel → Init।
- Mode bit: **Kernel 0, User 1**।
- MBR: **446 + 64 + 2 = 512 byte**।

---

# 3. Process

## 3.1 Process vs Program

**Process** is a program in execution.

| বিষয়    | **Program**               | **Process**            |
| -------- | ------------------------- | ---------------------- |
| প্রকৃতি  | **Passive** (Disk-এ ফাইল) | **Active** (চলমান)     |
| অবস্থান  | Secondary storage         | **Main memory**        |
| আয়ু     | দীর্ঘস্থায়ী              | সীমিত (শুরু–শেষ)       |
| Resource | প্রয়োজন নেই              | CPU, Memory, I/O দরকার |
| PCB      | নেই                       | **আছে**                |

> একই Program-এর একাধিক Process থাকতে পারে (যেমন দুটি Chrome Window)।

### Process-এর Memory Layout

```
High address
+-----------+
|   Stack   |  ← Function call, local variable (নিচের দিকে বাড়ে)
|     ↓     |
|           |
|     ↑     |
|   Heap    |  ← Dynamic memory (malloc/new) (উপরের দিকে বাড়ে)
+-----------+
|   Data    |  ← Global/Static variable
+-----------+
|   Text    |  ← Program code (Read-only)
+-----------+
Low address
```

## 3.2 Process States (5-State Model)

```mermaid
stateDiagram-v2
  [*] --> New
  New --> Ready : Admitted
  Ready --> Running : Scheduler dispatch
  Running --> Ready : Interrupt / Time-out
  Running --> Waiting : I/O or event wait
  Waiting --> Ready : I/O or event completion
  Running --> Terminated : Exit
  Terminated --> [*]
```

| State                 | অর্থ                             |
| --------------------- | -------------------------------- |
| **New**               | Process তৈরি হচ্ছে               |
| **Ready**             | CPU-র জন্য অপেক্ষা (Ready Queue) |
| **Running**           | CPU-তে চলছে                      |
| **Waiting / Blocked** | I/O বা Event-এর জন্য অপেক্ষা     |
| **Terminated**        | শেষ                              |

> ❗ **Waiting → Running সরাসরি যায় না**; আগে **Ready** হতে হয়।
> **একটি Single CPU-তে একসময়ে সর্বোচ্চ একটি Process Running।**

**Suspended States (7-state model):** _Suspend Ready_ ও _Suspend Wait_ — Process Memory থেকে Disk-এ **Swap out** হলে।

### তিন ধরনের Scheduler

| Scheduler       | অন্য নাম          | কাজ                                                                            | গতি               |
| --------------- | ----------------- | ------------------------------------------------------------------------------ | ----------------- |
| **Long-term**   | Job Scheduler     | Disk থেকে কোন Job Memory-তে আনা হবে; **Degree of Multiprogramming** নিয়ন্ত্রণ | সবচেয়ে ধীর       |
| **Short-term**  | **CPU Scheduler** | Ready Queue থেকে কোন Process CPU পাবে                                          | **সবচেয়ে দ্রুত** |
| **Medium-term** | Swapper           | Process সাময়িকভাবে Memory থেকে সরানো (Swapping)                               | মাঝারি            |

> ⚠️ Medium-term Scheduler-ও Degree of Multiprogramming কমাতে পারে; তবে প্রচলিত MCQ-উত্তর: **Long-term Scheduler**।
> **Dispatcher** হলো সেই Module যা Short-term Scheduler-এর নির্বাচিত Process-কে CPU দেয় (Context switch করে)।

## 3.3 PCB (Process Control Block)

**PCB** হলো প্রতিটি Process-এর তথ্য রাখার Kernel Data Structure।

| উপাদান                     | বিবরণ                              |
| -------------------------- | ---------------------------------- |
| **Process State**          | New/Ready/Running...               |
| **Process ID (PID)**       | অনন্য শনাক্তকারী                   |
| **Program Counter**        | পরবর্তী Instruction-এর ঠিকানা      |
| **CPU Registers**          | Accumulator, Stack pointer ইত্যাদি |
| **CPU Scheduling Info**    | Priority, Queue pointer            |
| **Memory Management Info** | Page table / Base-limit register   |
| **Accounting Info**        | CPU ব্যবহারের সময়, Time limit     |
| **I/O Status Info**        | খোলা File, বরাদ্দ Device           |

## 3.4 Context Switch

**Context Switch** হলো CPU এক Process থেকে অন্যটিতে দেওয়ার সময় আগেরটির **State PCB-তে Save** এবং পরেরটির State **PCB থেকে Load** করা।

```
Process P0 running → Interrupt/System call
→ Save state of P0 into PCB0
→ Load state of P1 from PCB1
→ Process P1 running
```

- Context switch সময় CPU **কোনো কার্যকর কাজ করে না** → **Pure Overhead**।
- সময় নির্ভর করে: Hardware সহায়তা, Register সংখ্যা, Memory গতি।
- **Process Context Switch Thread Context Switch-এর চেয়ে ধীর** (কারণ Address space বদলাতে হয়)।

## 3.5 Process Creation ও Termination

- একটি **Parent Process** **Child Process** তৈরি করে → **Process Tree** (Linux-এ root = **init/systemd, PID 1**)।
- UNIX-এ: `fork()` → `exec()` → `wait()` → `exit()`।

| System Call  | কাজ                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------- |
| **`fork()`** | বর্তমান Process-এর **প্রায় হুবহু কপি** (Child) তৈরি করে                                    |
| **`exec()`** | বর্তমান Process-এর Memory Space **নতুন Program দিয়ে বদলে দেয়** (নতুন Process তৈরি করে না) |
| **`wait()`** | Parent Child-এর শেষ হওয়ার জন্য অপেক্ষা করে                                                 |
| **`exit()`** | Process শেষ করে                                                                             |

```c
pid_t pid = fork();
if (pid == 0) {
    /* Child process */
} else if (pid > 0) {
    /* Parent process: pid = child's PID */
} else {
    /* fork failed: pid = -1 */
}
```

**`fork()`-এর Return Value:**

- **Child-কে → 0**
- **Parent-কে → Child-এর PID (>0)**
- **ব্যর্থ হলে → -1**

**Fork Counting Rule:** পরপর **n টি `fork()`** (কোনো শর্ত ছাড়া) → মোট Process = **2ⁿ** (Original সহ), নতুন Child = **2ⁿ − 1**।

- `fork(); fork();` → মোট **4**
- `fork(); fork(); fork();` → মোট **8**

> **Copy-on-Write (COW):** fork-এ Memory সরাসরি কপি না করে শেয়ার করা হয়; কোনো এক পক্ষ **লিখতে চাইলে** তবেই কপি।
> Windows-এ সমতুল্য: `CreateProcess()`।

### Zombie vs Orphan

| বিষয়            | **Zombie Process**                              | **Orphan Process**                   |
| ---------------- | ----------------------------------------------- | ------------------------------------ |
| অবস্থা           | Child **শেষ**, কিন্তু Parent **`wait()` করেনি** | **Parent শেষ হয়ে গেছে**, Child চলছে |
| Process Table-এ  | **Entry থেকে যায়** (Exit status-এর জন্য)       | Entry স্বাভাবিক                      |
| Linux-এ প্রদর্শন | `Z` / `<defunct>`                               | —                                    |
| সমাধান           | Parent `wait()` করলে/Parent মারলে মুছে যায়     | **init/systemd দত্তক নেয়**          |
| কি চলমান?        | ❌ না (Dead)                                    | ✅ হ্যাঁ                             |

> Zombie-কে `kill` করা যায় না কারণ সে আগে থেকেই মৃত; Parent-কে `wait()` করাতে হয় বা Parent বন্ধ করতে হয়।

## 3.6 Inter-Process Communication (IPC)

**Independent** Process অন্যকে প্রভাবিত করে না; **Cooperating** Process করে → তাই IPC দরকার।

### দুটি মূল Model

| বিষয়           | **Shared Memory**                       | **Message Passing**               |
| --------------- | --------------------------------------- | --------------------------------- |
| পদ্ধতি          | একটি Memory অঞ্চল Process-রা শেয়ার করে | `send()` / `receive()`            |
| গতি             | **দ্রুত** (শুধু সেটআপে Kernel লাগে)     | ধীর (প্রতি Message-এ Kernel)      |
| Synchronization | **Programmer-কে করতে হয়**              | OS সামলায়                        |
| উপযোগী          | একই মেশিনে, বড় Data                    | **ছোট Data, Distributed সিস্টেম** |
| Conflict        | বেশি ঝুঁকি                              | কম                                |

### IPC Mechanism

| Mechanism             | বৈশিষ্ট্য                                                                                           |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| **Pipe (Anonymous)**  | **Unidirectional**, সাধারণত **Parent–Child (সম্পর্কিত)** Process-এর মধ্যে; `ls \| grep txt`         |
| **Named Pipe (FIFO)** | **নামযুক্ত** (File System-এ থাকে), **অসম্পর্কিত Process**-এর মধ্যেও কাজ করে; Bidirectional হতে পারে |
| **Message Queue**     | Kernel-এ Message-এর সারি                                                                            |
| **Shared Memory**     | **সবচেয়ে দ্রুত IPC**                                                                               |
| **Socket**            | **Network** জুড়ে (বিভিন্ন Host-এর মধ্যে)                                                           |
| **Signal**            | **Asynchronous** নোটিফিকেশন (যেমন `SIGKILL`, `SIGTERM`, `SIGINT`)                                   |

**গুরুত্বপূর্ণ Signal:**

| Signal      | নম্বর | অর্থ                                        |
| ----------- | ----- | ------------------------------------------- |
| **SIGINT**  | 2     | `Ctrl+C` — Interrupt                        |
| **SIGKILL** | 9     | **জোর করে মারা — Catch/Ignore করা যায় না** |
| **SIGTERM** | 15    | ভদ্রভাবে বন্ধ করার অনুরোধ (Catch করা যায়)  |

> **Producer–Consumer** হলো IPC-র ক্লাসিক Paradigm (Bounded/Unbounded Buffer)।
> Communication হতে পারে **Direct/Indirect (Mailbox)** এবং **Synchronous (Blocking)/Asynchronous (Non-blocking)**।

## 3.7 ❗ Exam Traps (Subtopic 3)

1. **Program = Passive; Process = Active।**
2. **`exec()` নতুন Process তৈরি করে না**, বর্তমানটিকে বদলে দেয়; **`fork()` নতুন Process তৈরি করে।**
3. **fork() Child-এ 0 দেয়**, Parent-এ Child-এর PID।
4. **Zombie** = Child শেষ, Parent জানে না; **Orphan** = Parent শেষ, Child চলছে।
5. **Waiting থেকে সরাসরি Running নয়।**
6. **Shared Memory দ্রুততম** কিন্তু Synchronization নিজে করতে হয়।
7. **Anonymous Pipe = সম্পর্কিত Process**; **Named Pipe = অসম্পর্কিত Process**।
8. **SIGKILL (9) Catch করা যায় না**; SIGTERM (15) যায়।
9. **Short-term Scheduler = সবচেয়ে দ্রুত; Long-term = সবচেয়ে ধীর।**
10. **Context Switch = Overhead; কোনো কার্যকর কাজ হয় না।**

## 3.8 ⚡ Quick Revision (Subtopic 3)

- **5 States:** **N-R-R-W-T** = New, Ready, Running, Waiting, Terminated।
- **Memory Layout:** **"Text–Data–Heap–Stack"** (নিচ থেকে উপরে)।
- **Zombie = মৃত Child, জীবিত Parent; Orphan = মৃত Parent, জীবিত Child।**
- **n টি fork → 2ⁿ Process।**

---

# 4. Threads

## 4.1 Thread

**Thread** is the smallest unit of CPU execution — a lightweight process.

**একটি Thread-এর নিজস্ব:** Thread ID, **Program Counter**, **Register Set**, **Stack**
**একই Process-এর Thread-রা শেয়ার করে:** **Code (Text), Data (Global), Heap, Open Files, Signals**

```
Process
+--------------------------------------------+
| Code | Data | Heap | Open Files  (shared)  |
|                                            |
|  Thread 1        Thread 2        Thread 3  |
| [PC,Reg,Stack] [PC,Reg,Stack] [PC,Reg,Stack]
+--------------------------------------------+
```

**Multithreading-এর সুবিধা:**

1. **Responsiveness** — একটি Thread আটকালেও অন্যগুলো চলে
2. **Resource Sharing** — Memory/Resource ডিফল্টভাবে শেয়ার
3. **Economy** — Create/Switch সস্তা
4. **Scalability** — Multiprocessor-এ সমান্তরাল চলা

> **Concurrency vs Parallelism:** Concurrency = একাধিক Task অগ্রগতি করছে (এক CPU-তেও সম্ভব, পালা করে); **Parallelism = একাধিক Task আক্ষরিক অর্থে একই মুহূর্তে (একাধিক Core দরকার)।**

## 4.2 📊 Thread vs Process

| বিষয়                | **Thread**                               | **Process**                     |
| -------------------- | ---------------------------------------- | ------------------------------- |
| সংজ্ঞা               | Process-এর অংশ (**Lightweight**)         | চলমান Program (**Heavyweight**) |
| Memory               | **Address space শেয়ার**                 | **নিজস্ব Address space**        |
| Creation/Termination | **দ্রুত**                                | ধীর                             |
| Context Switch       | **দ্রুত**                                | ধীর                             |
| Communication        | সহজ (শেয়ার্ড Data)                      | **IPC দরকার**                   |
| Isolation            | কম (একটির Bug অন্যকে প্রভাবিত করতে পারে) | **বেশি**                        |
| একটি Crash হলে       | পুরো Process প্রভাবিত হতে পারে           | অন্য Process অক্ষত              |

## 4.3 User-Level vs Kernel-Level Thread

| বিষয়                                     | **User-Level Thread (ULT)**                        | **Kernel-Level Thread (KLT)**      |
| ----------------------------------------- | -------------------------------------------------- | ---------------------------------- |
| কে পরিচালনা করে                           | **User-space Thread Library**                      | **OS Kernel**                      |
| Kernel জানে?                              | ❌ না (শুধু একটি Process দেখে)                     | ✅ হ্যাঁ                           |
| Creation/Switch                           | **দ্রুত** (Kernel mode switch লাগে না)             | ধীর                                |
| একটি Thread **Blocking System Call** দিলে | **পুরো Process Block**                             | **শুধু ঐ Thread Block**            |
| একাধিক CPU কাজে লাগানো                    | ❌ **পারে না**                                     | ✅ পারে                            |
| Portability                               | বেশি                                               | কম                                 |
| উদাহরণ                                    | Green threads, কিছু Java-র প্রাথমিক Implementation | Windows, Linux (Pthreads), Solaris |

**Thread Library:** **POSIX Pthreads**, **Windows Threads**, **Java Threads**।

## 4.4 Multithreading Models (User ↔ Kernel Thread Mapping)

```
Many-to-One         One-to-One          Many-to-Many
U U U               U   U   U           U U U U
 \|/                |   |   |            \|/|/
  K                 K   K   K             K K
```

| Model            | বর্ণনা                                                 | সুবিধা                                                       | অসুবিধা                                                                | উদাহরণ                          |
| ---------------- | ------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------- |
| **Many-to-One**  | অনেক User Thread → **১টি** Kernel Thread               | দক্ষ, ছোট Overhead                                           | **একটি Blocking Call-এ সব Block**; **Multiprocessor-এ সমান্তরাল নয়**  | Green threads (প্রাচীন Solaris) |
| **One-to-One**   | প্রতি User Thread → **১টি** Kernel Thread              | বেশি Concurrency, Blocking-এ অন্যরা চলে, **সমান্তরাল সম্ভব** | **প্রতি Thread-এ Kernel Thread তৈরি → Overhead; Thread সংখ্যায় সীমা** | **Linux, Windows**              |
| **Many-to-Many** | অনেক User Thread → **সমান বা কম সংখ্যক** Kernel Thread | নমনীয়, সমান্তরাল ও Blocking সামলায়                         | **Implement কঠিন**                                                     | Solaris (পুরনো সংস্করণ)         |
| **Two-Level**    | Many-to-Many + কিছু Thread **Bound**                   | —                                                            | —                                                                      | IRIX, HP-UX (পুরনো)             |

> Linux-এ Thread তৈরির System Call: **`clone()`**।

## 4.5 🏦 Context

- Bank-এর **Web Server/Application Server** (যেমন Internet Banking) প্রতি অনুরোধে **Thread** চালিয়ে বহু ব্যবহারকারী একসাথে সামলায় — Thread ছাড়া প্রতিটির জন্য আলাদা Process দামি হতো।

## 4.6 ❗ Exam Traps (Subtopic 4)

1. **Thread নিজস্ব Stack ও Register রাখে; Heap ও Global Data শেয়ার করে।** (Stack শেয়ার হয় — এটি ভুল!)
2. **User-Level Thread-এ Blocking System Call পুরো Process আটকায়।**
3. **User-Level Thread-এ Kernel Thread-এর মতো একাধিক CPU ব্যবহার সম্ভব নয়।**
4. **Linux ও Windows = One-to-One Model।**
5. **Many-to-One = Parallelism নেই।**
6. **Process Switch Thread Switch-এর চেয়ে ধীর।**
7. **Concurrency ≠ Parallelism।**

## 4.7 ⚡ Quick Revision (Subtopic 4)

- **Thread-এর নিজস্ব:** **S-P-R** = Stack, PC, Registers। **শেয়ার:** **C-D-H-F** = Code, Data, Heap, Files।
- ULT = Kernel অজানা, দ্রুত, কিন্তু Block-এ সব বন্ধ।
- KLT = Kernel-এর জানা, ধীর, Parallel সম্ভব।
- **1:1 = Linux/Windows।**

---

# 5. 📝 Important MCQs (Part 1) — 20টি

> **Difficulty:** Easy 6 | Medium 8 | Tricky 6 — **উত্তর বণ্টন:** ক=5, খ=5, গ=5, ঘ=5

**Q1. (Easy)** OS-এর যে অংশ সবসময় Main Memory-তে থাকে এবং সিস্টেমের সম্পূর্ণ নিয়ন্ত্রণ রাখে, তাকে কী বলে?
ক) Shell খ) Kernel গ) Compiler ঘ) BIOS
**✅ উত্তর: খ) Kernel**
_ব্যাখ্যা:_ Kernel হলো OS-এর Core।
❌ ক) Shell শুধু User–Kernel Interface। ❌ গ) Compiler Program অনুবাদ করে। ❌ ঘ) BIOS হলো Firmware।

**Q2. (Easy)** Pacemaker বা Airbag Control System-এ কোন ধরনের OS ব্যবহৃত হয়?
ক) Hard Real-Time OS খ) Batch OS গ) Time-sharing OS ঘ) Network OS
**✅ উত্তর: ক) Hard Real-Time OS**
_ব্যাখ্যা:_ Deadline মিস হলে মারাত্মক ক্ষতি।
❌ খ) Batch-এ Interaction/Deadline নেই। ❌ গ) Time-sharing Response Time-এর জন্য, কঠোর Deadline নয়। ❌ ঘ) Network OS Resource Sharing-এর জন্য।

**Q3. (Easy)** নিচের কোনটি Process-এর 5-State Model-এর State **নয়**?
ক) Ready খ) Waiting গ) Terminated ঘ) Compiling
**✅ উত্তর: ঘ) Compiling**
_ব্যাখ্যা:_ States হলো New, Ready, Running, Waiting, Terminated।
❌ ক, খ, গ — তিনটিই বৈধ State।

**Q4. (Medium)** `fork()` সফল হলে **Child Process**-কে কোন মান Return করা হয়?
ক) Child-এর PID খ) -1 গ) 0 ঘ) Parent-এর PID
**✅ উত্তর: গ) 0**
_ব্যাখ্যা:_ Child-এ 0, Parent-এ Child-এর PID।
❌ ক) এটি Parent পায়। ❌ খ) -1 হলো ব্যর্থতা। ❌ ঘ) Parent-এর PID Return হয় না (`getppid()` দেয়)।

**Q5. (Medium)** নিচের কোন Instruction শুধুমাত্র **Kernel Mode**-এ চালানো যায়?
ক) সব Interrupt Disable করা খ) System Clock পড়া গ) Trap Instruction চালানো ঘ) Register-এ মান Load করা
**✅ উত্তর: ক) সব Interrupt Disable করা**
_ব্যাখ্যা:_ Interrupt Control Privileged।
❌ খ) Clock **পড়া** User Mode-এ সম্ভব (Set করা Privileged)। ❌ গ) Trap-ই User থেকে Kernel-এ যাওয়ার উপায়। ❌ ঘ) সাধারণ Register Load User Mode-এ সম্ভব।

**Q6. (Medium)** Child Process শেষ হয়েছে কিন্তু Parent `wait()` করেনি এবং Process Table-এ Entry রয়ে গেছে — একে কী বলে?
ক) Orphan খ) Daemon গ) Thread ঘ) Zombie
**✅ উত্তর: ঘ) Zombie**
_ব্যাখ্যা:_ Exit status Parent-এর জন্য সংরক্ষিত থাকে।
❌ ক) Orphan-এর Parent মৃত। ❌ খ) Daemon ব্যাকগ্রাউন্ডে চলা Service। ❌ গ) Thread Process-এর অংশ।

**Q7. (Medium)** Degree of Multiprogramming নিয়ন্ত্রণ করে কোন Scheduler?
ক) Short-term খ) Dispatcher গ) Long-term ঘ) Interrupt Handler
**✅ উত্তর: গ) Long-term Scheduler**
_ব্যাখ্যা:_ এটি Memory-তে কোন Job আসবে ঠিক করে। (⚠️ Medium-term-ও কমাতে পারে, তবে প্রচলিত উত্তর Long-term।)
❌ ক) Short-term CPU বণ্টন করে। ❌ খ) Dispatcher শুধু Context switch করে। ❌ ঘ) Interrupt সামলায়।

**Q8. (Tricky)** একই Process-এর Thread-রা নিচের কোনটি **শেয়ার করে**?
ক) Stack খ) Heap গ) Registers ঘ) Program Counter
**✅ উত্তর: খ) Heap**
_ব্যাখ্যা:_ Code, Data, Heap, Open files শেয়ার হয়।
❌ ক, গ, ঘ — Stack, Registers, PC প্রতি Thread-এর নিজস্ব।

**Q9. (Medium)** সবচেয়ে দ্রুত IPC Mechanism কোনটি?
ক) Pipe খ) Message Queue গ) Socket ঘ) Shared Memory
**✅ উত্তর: ঘ) Shared Memory**
_ব্যাখ্যা:_ Setup-এর পর Kernel জড়িত থাকে না।
❌ ক, খ, গ — প্রতিটিতে Kernel-এর মাধ্যমে Data কপি হয়, তাই ধীর।

**Q10. (Easy)** নিচের কোনটি **Microkernel-ভিত্তিক** OS?
ক) MINIX খ) Linux গ) MS-DOS ঘ) Traditional UNIX
**✅ উত্তর: ক) MINIX**
_ব্যাখ্যা:_ MINIX, QNX, Mach Microkernel।
❌ খ) Linux Monolithic। ❌ গ) MS-DOS Monolithic/সরল। ❌ ঘ) Traditional UNIX Monolithic।

**Q11. (Tricky)** User-Level Thread সম্পর্কে কোন তথ্যটি **সঠিক**?
ক) Kernel সরাসরি Schedule করে খ) একাধিক CPU-তে একসাথে চলতে পারে গ) একটি Thread Blocking System Call দিলে পুরো Process Block হয় ঘ) Switch-এ Kernel Mode-এ যেতে হয়
**✅ উত্তর: গ)**
_ব্যাখ্যা:_ Kernel ULT সম্পর্কে অজ্ঞ, শুধু একটি Process দেখে।
❌ ক) Kernel ULT জানেই না। ❌ খ) Kernel একটি Process দেখে, তাই এক CPU-তেই। ❌ ঘ) ULT Switch-এ Kernel লাগে না — এটিই সুবিধা।

**Q12. (Easy)** কম্পিউটার চালুর পর **প্রথমে** কোন ধাপ ঘটে?
ক) Bootloader Kernel Load করে খ) POST গ) init Process শুরু ঘ) Login Prompt
**✅ উত্তর: খ) POST**
_ব্যাখ্যা:_ Firmware চালু হয়ে Hardware পরীক্ষা (POST) করে।
❌ ক, গ, ঘ — এগুলো POST-এর পরের ধাপ।

**Q13. (Easy)** MBR Partition Scheme সর্বোচ্চ প্রায় কত বড় Disk সমর্থন করে?
ক) 2 TB খ) 4 TB গ) 512 GB ঘ) 1 TB
**✅ উত্তর: ক) 2 TB**
_ব্যাখ্যা:_ MBR-এ 32-bit সেক্টর ঠিকানা (512-byte sector)।
❌ খ, গ, ঘ — ভুল সীমা। (GPT-তে এই সীমা নেই।)

**Q14. (Tricky)** একটি Program-এ শর্তহীনভাবে পরপর `fork(); fork(); fork();` আছে। Original সহ মোট কতটি Process থাকবে?
ক) 3 খ) 4 গ) 6 ঘ) 8
**✅ উত্তর: ঘ) 8**
_ব্যাখ্যা:_ 2³ = 8 (নতুন Child 7টি)।
❌ ক) 3 — রৈখিক বৃদ্ধি ধরা ভুল। ❌ খ) 4 — দুটি fork-এর ফল। ❌ গ) 6 — কোনো সূত্রে মেলে না।

**Q15. (Medium)** Multiprogramming-এর মূল লক্ষ্য কোনটি?
ক) Response Time কমানো খ) CPU Utilization সর্বোচ্চ করা গ) একাধিক CPU ব্যবহার ঘ) Memory ছোট করা
**✅ উত্তর: খ) CPU Utilization সর্বোচ্চ করা**
_ব্যাখ্যা:_ I/O-র সময় CPU অন্য Job-কে দেওয়া হয়।
❌ ক) এটি Time-sharing-এর লক্ষ্য। ❌ গ) এটি Multiprocessing। ❌ ঘ) সম্পর্কহীন।

**Q16. (Tricky)** কোন OS-এ ব্যবহারকারী জানে যে একাধিক আলাদা কম্পিউটার আছে এবং Remote Machine-এ নিজে Login করে কাজ করে?
ক) Distributed OS খ) Multiprogramming OS গ) Network OS ঘ) Batch OS
**✅ উত্তর: গ) Network OS**
_ব্যাখ্যা:_ Network OS-এ Transparency নেই।
❌ ক) Distributed OS-এ ব্যবহারকারী একটি সিস্টেম দেখে। ❌ খ, ঘ) Network-সংক্রান্ত নয়।

**Q17. (Tricky)** 5-State Process Model-এ নিচের কোন Transition **সম্ভব নয়**?
ক) Ready → Running খ) Running → Waiting গ) Running → Ready ঘ) Waiting → Running
**✅ উত্তর: ঘ) Waiting → Running**
_ব্যাখ্যা:_ I/O শেষে Process আগে Ready Queue-তে যায়, পরে Scheduler Running করে।
❌ ক) Dispatch। ❌ খ) I/O Request। ❌ গ) Time-out/Preemption।

**Q18. (Medium)** কোন Signal Process Catch বা Ignore করতে পারে না?
ক) SIGKILL খ) SIGINT গ) SIGTERM ঘ) SIGHUP
**✅ উত্তর: ক) SIGKILL (9)**
_ব্যাখ্যা:_ Process জোর করে শেষ করে (সাথে SIGSTOP-ও)।
❌ খ) SIGINT (Ctrl+C) Handle করা যায়। ❌ গ) SIGTERM Handle করা যায়। ❌ ঘ) SIGHUP Handle করা যায়।

**Q19. (Medium)** অসম্পর্কিত (Unrelated) দুটি Process-এর মধ্যে File System-এ নাম থাকা Pipe দিয়ে যোগাযোগকে কী বলে?
ক) Anonymous Pipe খ) Named Pipe (FIFO) গ) Signal ঘ) Shared Stack
**✅ উত্তর: খ) Named Pipe (FIFO)**
_ব্যাখ্যা:_ নামযুক্ত বলে যেকোনো Process Open করতে পারে।
❌ ক) Anonymous Pipe শুধু সম্পর্কিত Process-এ। ❌ গ) Signal ডেটা পাঠানোর মাধ্যম নয়, নোটিফিকেশন। ❌ ঘ) Shared Stack বলে কোনো IPC নেই।

**Q20. (Tricky)** Linux ও Windows কোন Multithreading Model ব্যবহার করে?
ক) Many-to-One খ) Many-to-Many গ) One-to-One ঘ) Two-Level
**✅ উত্তর: গ) One-to-One**
_ব্যাখ্যা:_ প্রতি User Thread-এর জন্য একটি Kernel Thread।
❌ ক) Many-to-One পুরনো Green threads। ❌ খ) Many-to-Many জটিল, প্রধান আধুনিক OS-এ ডিফল্ট নয়। ❌ ঘ) Two-Level পুরনো IRIX/HP-UX।

---

# 6. ✅ Part 1 — Last-Minute Revision Sheet

| বিষয়                      | মনে রাখুন                                            |
| -------------------------- | ---------------------------------------------------- |
| Multiprogramming লক্ষ্য    | **CPU Utilization**                                  |
| Time-sharing লক্ষ্য        | **Response Time**                                    |
| Hard RTOS                  | Deadline মিস = **ব্যর্থতা**                          |
| Linux / Windows / MINIX    | **Monolithic / Hybrid / Micro**                      |
| Mode bit                   | **Kernel 0, User 1**                                 |
| Trap                       | **Synchronous**; Hardware Interrupt **Asynchronous** |
| Boot                       | **Power → POST → Bootloader → Kernel → Init**        |
| MBR                        | **446 + 64 + 2 = 512 B; 4 Primary; 2 TB**            |
| Process States             | **New, Ready, Running, Waiting, Terminated**         |
| `fork()` Return            | **Child 0, Parent PID, Fail -1**                     |
| n টি fork                  | **2ⁿ** Process                                       |
| Zombie / Orphan            | **মৃত Child / মৃত Parent**                           |
| দ্রুততম IPC                | **Shared Memory**                                    |
| SIGKILL                    | **9** (Catch অসম্ভব)                                 |
| Thread নিজস্ব              | **Stack, PC, Registers**                             |
| Linux/Windows Thread Model | **One-to-One**                                       |

---

_➡️ পরবর্তী: **Part 2** (Subtopic 5–8: CPU Scheduling, Process Synchronization, Deadlock, Memory Management)।_
