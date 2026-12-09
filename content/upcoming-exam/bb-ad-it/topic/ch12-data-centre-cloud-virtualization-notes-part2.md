# ch12-Data Center & Cloud - Part 2

# 📘 Data Centre, Cloud Computing and Virtualization — Part 2

### Cloud Computing, Service/Deployment Models, Security, Virtualization, Containers, Network ও Storage Virtualization

> **Exam:** Bangladesh Bank Assistant Director (ICT) — Preliminary MCQ (ভুল উত্তরে −0.25)
> **Source:** নিজের জ্ঞান (NIST SP 800-145 ও প্রধান cloud provider-দের সাধারণ ধারণা)
> **Part 2 কভার করে:** Subtopic 5–10 | **Part 1:** Subtopic 1–4 | **Part 3:** Bangladesh Context

---

## 📑 সূচিপত্র

- [Section E: Cloud Computing মূল ধারণা](#section-e-cloud-computing-মূল-ধারণা)
- [Section F: Service ও Deployment Models](#section-f-service-ও-deployment-models)
- [Section G: Cloud Security, Migration, Cost ও Serverless](#section-g-cloud-security-migration-cost-ও-serverless)
- [Section H: Virtualization](#section-h-virtualization)
- [Section I: Containers](#section-i-containers)
- [Section J: Network ও Storage Virtualization](#section-j-network-ও-storage-virtualization)
- [Common Confusions & Exam Traps](#-common-confusions--exam-traps-part-2)
- [Quick Revision ও Mnemonics](#-quick-revision--memory-tricks-part-2)
- [MCQ (20টি)](#-important-mcqs-part-2)

---

# Section E: Cloud Computing মূল ধারণা

## E.1 NIST Definition (SP 800-145)

> **Cloud computing** is a model for enabling ubiquitous, convenient, **on-demand network access** to a **shared pool of configurable computing resources** (e.g., networks, servers, storage, applications, services) that can be **rapidly provisioned and released** with **minimal management effort or service provider interaction**.

বাংলায়: ইন্টারনেটের মাধ্যমে প্রয়োজনমতো server, storage, application ইত্যাদি **ভাড়া নিয়ে** ব্যবহার করা এবং ব্যবহারের পর ছেড়ে দেওয়া — নিজে hardware কিনে রাখতে হয় না।

**উদাহরণ:** বিদ্যুৎ নিজে তৈরি না করে গ্রিড থেকে ব্যবহারমতো কেনা — Cloud-ও তেমন: **ব্যবহার করো, যতটুকু ব্যবহার ততটুকু বিল**।

## E.2 NIST-এর কাঠামো (৫-৩-৪)

```
NIST Cloud Model
├── 5 Essential Characteristics
├── 3 Service Models   → SaaS, PaaS, IaaS
└── 4 Deployment Models → Private, Community, Public, Hybrid
```

> ⚠️ **Exam Trap:** NIST-এ **FaaS ও Multi-cloud নেই**। FaaS/Serverless ও multi-cloud পরবর্তী শিল্প-ধারণা। Service model = **৩টি**, Deployment model = **৪টি**।

## E.3 পাঁচটি Essential Characteristics

| #   | Characteristic             | অর্থ                                                                                               | উদাহরণ                                    |
| --- | -------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| 1   | **On-demand self-service** | ব্যবহারকারী নিজে (provider-এর মানুষের সাহায্য ছাড়া) resource নিতে পারে                            | Console থেকে নিজেই VM তৈরি                |
| 2   | **Broad network access**   | নেটওয়ার্কের মাধ্যমে বিভিন্ন device (phone, laptop) থেকে access                                    | মোবাইল ও PC থেকে Google Drive             |
| 3   | **Resource pooling**       | Provider-এর resource **multi-tenant** মডেলে অনেক গ্রাহকের মধ্যে ভাগ হয়; **location independence** | একই physical server-এ একাধিক কোম্পানির VM |
| 4   | **Rapid elasticity**       | চাহিদা অনুযায়ী দ্রুত **scale out/in** (প্রায় স্বয়ংক্রিয়)                                       | Eid sale-এ server বাড়ানো, পরে কমানো      |
| 5   | **Measured service**       | ব্যবহার **মাপা, পর্যবেক্ষণ ও বিল** হয় (**metering**)                                              | ঘণ্টা/GB অনুযায়ী বিল                     |

> 🔑 **Scalability vs Elasticity:** Scalability = বাড়ানোর **সক্ষমতা**; **Elasticity** = চাহিদা অনুযায়ী **স্বয়ংক্রিয়ভাবে বাড়ানো ও কমানো**।
> 🔑 **Scale up (vertical)** = একই machine শক্তিশালী করা; **Scale out (horizontal)** = আরও machine যোগ করা।

## E.4 Benefits ও Risks

| ✅ Benefits                             | ⚠️ Risks / Limitations                                 |
| --------------------------------------- | ------------------------------------------------------ |
| **CapEx → OpEx** (প্রাথমিক বিনিয়োগ কম) | **Data security/privacy** ও compliance ঝুঁকি           |
| দ্রুত deployment, global reach          | **Vendor lock-in**                                     |
| Elasticity ও pay-per-use                | **Internet/connectivity নির্ভরতা**                     |
| Provider-এর অবকাঠামো ও HA/DR সুবিধা     | Provider **outage** (control কম)                       |
| Maintenance বোঝা কমে                    | **Data sovereignty/residency** (ডেটা কোন দেশে থাকবে)   |
| Innovation (AI, big data) সহজ           | লুকানো খরচ (data **egress** fee), **misconfiguration** |

---

# Section F: Service ও Deployment Models

## F.1 Service Models: IaaS, PaaS, SaaS, FaaS

> **IaaS (Infrastructure as a Service):** virtual server, storage, network ভাড়া। **PaaS (Platform as a Service):** application তৈরি/চালানোর প্ল্যাটফর্ম। **SaaS (Software as a Service):** সম্পূর্ণ software সেবা হিসেবে। **FaaS (Function as a Service):** event-ভিত্তিক ছোট function চালানো।

| বিষয়                    | **IaaS**                      | **PaaS**                  | **SaaS**                             | **FaaS**                       |
| ------------------------ | ----------------------------- | ------------------------- | ------------------------------------ | ------------------------------ |
| Provider দেয়            | Virtual hardware              | Runtime + OS + middleware | পুরো application                     | Function execution environment |
| ব্যবহারকারী পরিচালনা করে | **OS, middleware, app, data** | **App ও data**            | **শুধু ব্যবহার/কনফিগ ও data**        | **শুধু function code**         |
| নিয়ন্ত্রণ               | **সর্বোচ্চ**                  | মাঝারি                    | সর্বনিম্ন                            | কোড-স্তরে                      |
| লক্ষ্য ব্যবহারকারী       | System admin                  | **Developer**             | **End user**                         | Developer                      |
| উদাহরণ (AWS)             | **EC2**, S3, EBS              | Elastic Beanstalk         | WorkMail/Chime                       | **Lambda**                     |
| উদাহরণ (Azure)           | Virtual Machines              | **App Service**           | Microsoft 365                        | **Azure Functions**            |
| উদাহরণ (GCP)             | **Compute Engine**            | **App Engine**            | Google Workspace (Gmail)             | **Cloud Functions**            |
| অন্য উদাহরণ              | Rackspace                     | Heroku                    | **Gmail, Salesforce, Zoom, Dropbox** | Cloud Run functions            |

```
         Customer-managed হয় (↑ বেশি নিয়ন্ত্রণ)
On-prem    IaaS       PaaS       SaaS
App        App        App        ░ Provider
Data       Data       Data       ░ Provider
Runtime    Runtime    ░ Prov.    ░ Provider
Middleware Middleware ░ Prov.    ░ Provider
OS         OS         ░ Prov.    ░ Provider
Virtual.   ░ Prov.    ░ Prov.    ░ Provider
Server     ░ Prov.    ░ Prov.    ░ Provider
Storage    ░ Prov.    ░ Prov.    ░ Provider
Network    ░ Prov.    ░ Prov.    ░ Provider
```

**সহজ উপমা (Pizza as a Service):** IaaS = আটা/উপকরণ কিনে নিজে বানানো; PaaS = ঘরে অর্ডার করে ওভেনে সেঁকা; SaaS = রেস্তোরাঁয় তৈরি পিৎজা খাওয়া।

> ⚠️ **Traps:**
>
> - Gmail = **SaaS** (IaaS নয়)।
> - **EC2 = IaaS**; **Lambda = FaaS**; **S3 = IaaS-স্তরের storage সেবা** (object storage)।
> - Developer-এর জন্য = **PaaS**, End-user = **SaaS**।
> - Others: **DBaaS, DaaS (Desktop as a Service), CaaS (Containers as a Service)**, XaaS।

## F.2 Deployment Models

| Model           | বর্ণনা                                                      | সুবিধা                                          | অসুবিধা                     | উদাহরণ                                                 |
| --------------- | ----------------------------------------------------------- | ----------------------------------------------- | --------------------------- | ------------------------------------------------------ |
| **Public**      | Provider-এর অবকাঠামো, **সবার জন্য উন্মুক্ত (multi-tenant)** | কম খরচ, দ্রুত                                   | কম নিয়ন্ত্রণ               | AWS, Azure, GCP                                        |
| **Private**     | **একটি প্রতিষ্ঠানের একচ্ছত্র** (on-premises বা hosted)      | **নিয়ন্ত্রণ ও নিরাপত্তা** বেশি                 | ব্যয়বহুল, ব্যবস্থাপনা জটিল | ব্যাংকের নিজস্ব cloud, OpenStack/VMware private cloud  |
| **Hybrid**      | **Public + Private (বা on-prem)** একত্রে, সংযুক্ত           | সংবেদনশীল ডেটা private-এ, peak-এ public-এ burst | জটিল ইন্টিগ্রেশন            | ব্যাংকের core private + web public                     |
| **Community**   | **একই স্বার্থ/compliance-এর কয়েকটি সংগঠন** share করে       | খরচ ভাগ, সমান নিয়ম                             | সীমিত সদস্য                 | সরকারি বিভাগসমূহের সাধারণ cloud, ব্যাংকগুলোর যৌথ cloud |
| **Multi-cloud** | **একাধিক public cloud provider** একই সাথে                   | Lock-in কমে, best-of-breed                      | জটিলতা, skill দরকার         | AWS + Azure একসাথে                                     |

> ⚠️ **Hybrid vs Multi-cloud (বারবার আসে):**
>
> - **Hybrid** = Public **+ Private/on-prem**।
> - **Multi-cloud** = **একাধিক Public** cloud (AWS + Azure)। On-prem থাকা বাধ্যতামূলক নয়।
> - **Bursting:** private cloud-এ চাহিদা বাড়লে অতিরিক্ত অংশ public cloud-এ চালানো (hybrid-এর কৌশল)।
> - **Government cloud** সাধারণত **community/private** ধরনের হয়।

## F.3 প্রধান Provider-এর সেবা-ম্যাপিং

| ধারণা                   | **AWS**        | **Azure**                                  | **GCP**             |
| ----------------------- | -------------- | ------------------------------------------ | ------------------- |
| Virtual Machine (IaaS)  | **EC2**        | Virtual Machines                           | **Compute Engine**  |
| Object storage          | **S3**         | **Blob Storage**                           | **Cloud Storage**   |
| Block storage           | **EBS**        | Managed Disks                              | Persistent Disk     |
| File storage            | **EFS**        | Azure Files                                | Filestore           |
| Serverless (FaaS)       | **Lambda**     | **Azure Functions**                        | **Cloud Functions** |
| Managed Kubernetes      | **EKS**        | **AKS**                                    | **GKE**             |
| Relational DB (managed) | **RDS**        | Azure SQL Database                         | Cloud SQL           |
| Virtual network         | **VPC**        | **VNet**                                   | VPC                 |
| Identity                | **IAM**        | **Microsoft Entra ID** (পূর্বনাম Azure AD) | Cloud IAM           |
| CDN                     | **CloudFront** | Azure CDN/Front Door                       | Cloud CDN           |
| DNS                     | **Route 53**   | Azure DNS                                  | Cloud DNS           |
| Monitoring              | **CloudWatch** | Azure Monitor                              | Cloud Monitoring    |
| Data warehouse          | Redshift       | Synapse                                    | **BigQuery**        |

> 🔑 **Region** = ভৌগোলিক এলাকা; **Availability Zone (AZ)** = একই region-এর ভিতরে আলাদা DC (আলাদা power/cooling)। HA-র জন্য **একাধিক AZ**; DR-র জন্য **একাধিক Region**।

---

# Section G: Cloud Security, Migration, Cost ও Serverless

## G.1 Shared Responsibility Model

> **মূল নীতি:** Provider দায়ী **security OF the cloud** (cloud-এর অবকাঠামো); Customer দায়ী **security IN the cloud** (cloud-এ রাখা ডেটা ও কনফিগ)।

| স্তর                              | **On-Prem** | **IaaS**     | **PaaS**     | **SaaS**     |
| --------------------------------- | ----------- | ------------ | ------------ | ------------ |
| Physical DC, hardware, power      | Customer    | **Provider** | **Provider** | **Provider** |
| Network infrastructure            | Customer    | **Provider** | **Provider** | **Provider** |
| Hypervisor/virtualization         | Customer    | **Provider** | **Provider** | **Provider** |
| Operating System                  | Customer    | **Customer** | **Provider** | **Provider** |
| Runtime/Middleware                | Customer    | **Customer** | **Provider** | **Provider** |
| Application                       | Customer    | **Customer** | **Customer** | **Provider** |
| **Data**                          | Customer    | **Customer** | **Customer** | **Customer** |
| **Identity & Access (IAM/users)** | Customer    | **Customer** | **Customer** | **Customer** |

> 🔑 **সর্বদা Customer-এর দায়িত্ব (যে মডেলই হোক):** নিজের **Data**, **Identity/Access management**, ও (শেষ-ব্যবহারকারী) device। এটি exam-এর প্রিয় প্রশ্ন।
> ⚠️ Cloud-এ সবচেয়ে সাধারণ breach-কারণ = **customer-এর misconfiguration** (যেমন public S3 bucket), provider-এর hardware ব্যর্থতা নয়।

### Cloud security-র মূল উপাদান

- **IAM, MFA, Least privilege**
- **Encryption:** at rest ও in transit; **KMS** (Key Management Service); **BYOK**
- **CASB, WAF, DDoS protection**
- **Compliance:** ISO 27001, SOC 2, PCI DSS (কার্ড), **Data residency**
- **Logging & monitoring** (CloudTrail ধরনের audit log)
- **Zero Trust** ধারণা: "কাউকে বিশ্বাস নয়, সবসময় যাচাই"

## G.2 Cloud Migration — "6 Rs"

| R   | নাম                         | অর্থ                                                      | উদাহরণ                   |
| --- | --------------------------- | --------------------------------------------------------- | ------------------------ |
| 1   | **Rehost**                  | **Lift-and-shift**: কোনো পরিবর্তন ছাড়া সরানো             | on-prem VM → EC2         |
| 2   | **Replatform**              | **Lift-tinker-and-shift**: সামান্য অপ্টিমাইজ              | নিজস্ব DB → managed RDS  |
| 3   | **Refactor / Re-architect** | নতুন করে **cloud-native** (microservices/serverless) নকশা | Monolith → microservices |
| 4   | **Repurchase**              | **Drop-and-shop**: SaaS-এ যাওয়া                          | নিজস্ব CRM → Salesforce  |
| 5   | **Retire**                  | অপ্রয়োজনীয় application বন্ধ করা                         | পুরনো অব্যবহৃত system    |
| 6   | **Retain**                  | এখনই সরানো নয়; on-prem-এ রাখা (পরে বিবেচনা)              | Compliance/legacy কারণে  |

> ⚠️ কিছু উৎসে 7th R = **Relocate** (hypervisor-স্তরে সরানো, যেমন VMware workload)। মূল "6 Rs" তালিকায় তা নেই। **দ্রুততম/সহজতম = Rehost; সবচেয়ে বেশি প্রচেষ্টা কিন্তু সর্বোচ্চ cloud-সুবিধা = Refactor।**

**Migration ধাপ (সাধারণ):** Assess → Plan → Migrate (pilot) → Validate/Test → Optimize।

## G.3 Cost Models

|       | **CapEx**                                                 | **OpEx**                                                   |
| ----- | --------------------------------------------------------- | ---------------------------------------------------------- |
| অর্থ  | Capital Expenditure — **অগ্রিম** বিনিয়োগ (hardware কেনা) | Operational Expenditure — **চলমান** খরচ (ব্যবহার অনুযায়ী) |
| মডেল  | On-premise DC                                             | **Cloud (pay-as-you-go)**                                  |
| ঝুঁকি | Over/under-provisioning                                   | স্বচ্ছন্দে scale                                           |

### Pricing options (সাধারণভাবে AWS/Azure/GCP-তে)

| Model                         | বর্ণনা                                                                                | কখন                          |
| ----------------------------- | ------------------------------------------------------------------------------------- | ---------------------------- |
| **On-Demand / Pay-as-you-go** | কোনো প্রতিশ্রুতি ছাড়া ব্যবহারমতো দাম; **সবচেয়ে নমনীয়, দাম বেশি**                   | অনিশ্চিত/স্বল্পমেয়াদি কাজ   |
| **Reserved / Committed use**  | **১–৩ বছরের প্রতিশ্রুতি** দিয়ে বড় ছাড়                                              | স্থির, দীর্ঘমেয়াদি workload |
| **Spot / Preemptible**        | অব্যবহৃত capacity **অত্যন্ত কম দামে**, কিন্তু provider **যেকোনো সময় ফেরত নিতে পারে** | Fault-tolerant, batch কাজ    |
| **Savings Plans**             | নির্দিষ্ট ঘণ্টা-খরচের প্রতিশ্রুতি                                                     | নমনীয় দীর্ঘমেয়াদি          |

- **TCO (Total Cost of Ownership):** cloud বনাম on-prem মোট খরচ তুলনা।
- ⚠️ **Hidden costs:** **Data egress (ডেটা বাইরে পাঠানোর চার্জ)**; ডেটা **ভেতরে আনা (ingress)** সাধারণত বিনামূল্যে।
- **FinOps:** cloud খরচ পরিচালনার অনুশীলন।

## G.4 Serverless

> **Serverless:** developer **server পরিচালনা করে না**; provider স্বয়ংক্রিয়ভাবে infrastructure বরাদ্দ, scale ও পরিচালনা করে; **ব্যবহৃত execution অনুযায়ী বিল**।

- **দুটি অংশ:** **FaaS** (Lambda/Functions) + **BaaS** (Backend as a Service — managed DB, auth, storage)।
- **বৈশিষ্ট্য:** **Event-driven** (HTTP request, file upload, timer trigger), **stateless**, **auto-scale** (শূন্য থেকে), **per-execution billing**।
- **সীমাবদ্ধতা:** **Cold start** (দীর্ঘ বিরতির পর প্রথম call-এ দেরি), execution **সময়সীমা**, **vendor lock-in**, debugging কঠিন।
- ⚠️ **"Serverless" মানে server নেই নয়** — server আছে, কিন্তু **provider পরিচালনা করে**।

```mermaid
flowchart LR
    E[Event: file upload / HTTP / timer] --> F[Function চলে]
    F --> D[(Database/Storage)]
    F -.->|কাজ শেষ → resource মুক্ত| X[বিল শুধু execution সময়ের]
```

## G.5 Vendor Lock-in

- এক provider-এর বিশেষ সেবায় এমনভাবে নির্ভরতা যে অন্যত্র সরানো কঠিন/ব্যয়বহুল।
- **কমানোর উপায়:** open standards (Kubernetes, Docker), **multi-cloud**, abstraction layer, data portability।

---

# Section H: Virtualization

## H.1 ধারণা

> **Virtualization:** একটি physical hardware-এর ওপর **একাধিক বিচ্ছিন্ন virtual environment (VM)** তৈরির প্রযুক্তি — hardware resource (CPU, RAM, disk, NIC) **অ্যাবস্ট্র্যাক্ট করে ভাগ** করা হয়।

- **VM (Virtual Machine):** সফটওয়্যারে তৈরি কম্পিউটার; নিজস্ব OS (**Guest OS**) চালায়।
- **Host:** যে physical machine; **Guest:** তার ওপরের VM।
- **Hypervisor (VMM — Virtual Machine Monitor):** যে software VM তৈরি, চালনা ও resource ভাগ করে।
- **সুবিধা:** hardware ব্যবহারে দক্ষতা (consolidation), খরচ সাশ্রয়, **isolation**, snapshot/clone, দ্রুত provisioning, **live migration** (চলমান VM এক host থেকে অন্যে সরানো — VMware **vMotion**), DR সহজ।
- **অসুবিধা:** hypervisor **overhead**, host ব্যর্থ হলে অনেক VM বন্ধ (SPOF), VM sprawl, **VM escape** ঝুঁকি।
- Virtualization **Cloud computing-এর ভিত্তি প্রযুক্তি**।

## H.2 Hypervisor: Type 1 বনাম Type 2

```
Type 1 (Bare-metal)          Type 2 (Hosted)
┌─────┐ ┌─────┐              ┌─────┐ ┌─────┐
│ VM1 │ │ VM2 │              │ VM1 │ │ VM2 │
└─────┘ └─────┘              ├─────┴─┴─────┤
┌───────────────┐            │ Hypervisor  │
│  Hypervisor   │            ├─────────────┤
├───────────────┤            │  Host OS    │
│   Hardware    │            ├─────────────┤
└───────────────┘            │  Hardware   │
                             └─────────────┘
```

| বিষয়              | **Type 1 (Bare-metal / Native)**                                | **Type 2 (Hosted)**                                         |
| ------------------ | --------------------------------------------------------------- | ----------------------------------------------------------- |
| অবস্থান            | **সরাসরি hardware-এর ওপর**                                      | **Host OS-এর ওপর** application হিসেবে                       |
| Performance        | **বেশি** (মাঝে OS নেই)                                          | তুলনামূলক কম                                                |
| Security/Stability | বেশি                                                            | Host OS-এর ওপর নির্ভরশীল                                    |
| ব্যবহার            | **Data Centre, Enterprise, Cloud**                              | ডেভেলপমেন্ট, টেস্ট, ব্যক্তিগত                               |
| উদাহরণ             | **VMware ESXi, Microsoft Hyper-V, Xen, KVM, Citrix Hypervisor** | **VirtualBox, VMware Workstation/Player/Fusion, Parallels** |

### VMware, KVM, Hyper-V

| Product                                | Type                               | মূল কথা                                                                                                                              |
| -------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **VMware ESXi**                        | **Type 1**                         | Enterprise-এ বহুল ব্যবহৃত; ব্যবস্থাপনা **vCenter** দিয়ে; ফিচার: vMotion, HA, DRS                                                    |
| **KVM** (Kernel-based Virtual Machine) | **Type 1** (প্রচলিত শ্রেণিবিন্যাস) | **Linux kernel-এর ভেতরেই মডিউল**; Linux নিজেই hypervisor হয়; **QEMU** সাথে ব্যবহৃত; OpenStack/অনেক cloud-এর ভিত্তি; **open source** |
| **Microsoft Hyper-V**                  | **Type 1**                         | Windows Server-এ built-in role; **Windows-এ চালালেও Type 1** (hypervisor hardware-এর ওপর, Windows "parent partition")                |
| **VirtualBox**                         | **Type 2**                         | Oracle; বিনামূল্যে open source                                                                                                       |
| **Xen**                                | **Type 1**                         | AWS-এর প্রাথমিক EC2 ভিত্তি (পরে **Nitro/KVM-ভিত্তিক**); para-virtualization-এর জন্য প্রসিদ্ধ                                         |

> ⚠️ **KVM-এর শ্রেণি নিয়ে মতভেদ:** KVM Linux (একটি host OS)-এর ভেতর module হওয়ায় কেউ একে Type 2 বলেন; কিন্তু যেহেতু এটি kernel-এর অংশ হয়ে সরাসরি hardware নিয়ন্ত্রণ করে, **অধিকাংশ পাঠ্যবই/exam-এ Type 1** ধরা হয়। MCQ-তে বিকল্পে Type 2 হিসেবে VirtualBox/Workstation থাকলে সেটিই উত্তর।
> ⚠️ **Hyper-V = Type 1** (যদিও Windows-এ install হয়) — বড় trap।

## H.3 Full vs Para-virtualization (ও Hardware-assisted)

| বিষয়             | **Full Virtualization**               | **Para-virtualization**               | **Hardware-assisted**                |
| ----------------- | ------------------------------------- | ------------------------------------- | ------------------------------------ |
| Guest OS পরিবর্তন | **লাগে না** (unmodified)              | **লাগে** (modified, hypervisor-aware) | লাগে না                              |
| কৌশল              | **Binary translation** (সফটওয়্যার)   | **Hypercalls**                        | CPU এক্সটেনশন: **Intel VT-x, AMD-V** |
| Performance       | ভালো (translation overhead কিছুটা)    | **ভালো (কম overhead)**                | **সর্বোচ্চ**                         |
| Compatibility     | **বেশি** (যেকোনো OS)                  | কম (শুধু modified OS)                 | বেশি                                 |
| উদাহরণ            | VMware, VirtualBox, KVM (HW-assisted) | **Xen PV**                            | আধুনিক সব hypervisor                 |

- **Hypercall:** guest OS থেকে hypervisor-কে সরাসরি অনুরোধ (system call-এর মতো)।
- **Emulation (পূর্ণ):** সফটওয়্যারে CPU পুরো অনুকরণ (QEMU একা) — সবচেয়ে ধীর, কিন্তু ভিন্ন architecture চালানো সম্ভব।
- **Hardware virtualization চালু না থাকলে** BIOS/UEFI থেকে VT-x/AMD-V enable করতে হয়।

> 🔑 **এক লাইনে:** Full = Guest জানে না যে সে virtual; Para = Guest জানে এবং hypervisor-এর সাথে সহযোগিতা করে (OS modified)।

---

# Section I: Containers

## I.1 Container ও Docker

> **Container:** একটি application ও তার সব dependency (library, config) **একসাথে প্যাকেজ** করে **host OS kernel share** করে চালানো **lightweight, isolated** পরিবেশ।

- **Isolation কীভাবে:** Linux **namespaces** (প্রক্রিয়া/নেটওয়ার্ক/ফাইল আলাদা দেখা) ও **cgroups** (CPU/RAM সীমা)।
- **"It works on my machine" সমস্যার সমাধান** — একই container সর্বত্র একইভাবে চলে (portability)।

### Docker-এর মূল উপাদান

| উপাদান                   | অর্থ                                                                |
| ------------------------ | ------------------------------------------------------------------- |
| **Dockerfile**           | Image তৈরির **নির্দেশিকা (রেসিপি)** (`FROM`, `COPY`, `RUN`, `CMD`)  |
| **Image**                | **Read-only template/snapshot** (layered); application + dependency |
| **Container**            | Image-এর **চলমান instance**                                         |
| **Registry**             | Image রাখার ভাণ্ডার — **Docker Hub**, AWS ECR, Azure ACR, Harbor    |
| **Docker Engine/Daemon** | Container তৈরি ও পরিচালনা করে                                       |
| **Volume**               | Container-এর বাইরে **persistent data**                              |

```
Dockerfile ──(docker build)──► Image ──(docker run)──► Container
                                  ▲
                       (docker push/pull) Registry
```

> 🔑 **Image vs Container (উপমা):** Image = **Class/রেসিপি/ছাঁচ**; Container = **Object/রান্না করা খাবার**। এক image থেকে অনেক container চালানো যায়।
> ⚠️ Container মুছলে ভেতরের writable ডেটা হারায় (volume না থাকলে) — **ephemeral**।

```bash
docker build -t myapp:1.0 .     # Image তৈরি
docker run -d -p 80:80 myapp:1.0  # Container চালানো
docker ps                        # চলমান container
docker pull / docker push        # Registry থেকে নামানো/তোলা
```

## I.2 Kubernetes (K8s) বেসিক

> **Kubernetes:** Container **orchestration** platform — বহু container-এর **deployment, scaling, load balancing, self-healing** স্বয়ংক্রিয়ভাবে পরিচালনা করে। Google তৈরি করেছে (Borg-এর অভিজ্ঞতা থেকে); এখন **CNCF** পরিচালিত open source।

| ধারণা                      | অর্থ                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------ |
| **Cluster**                | Control plane + Worker nodes-এর সমষ্টি                                               |
| **Node**                   | একটি machine (VM/physical) যেখানে workload চলে                                       |
| **Control plane (master)** | cluster পরিচালনা: **API Server, etcd (state store), Scheduler, Controller Manager**  |
| **Worker node components** | **kubelet**, **kube-proxy**, container runtime                                       |
| **Pod**                    | **সবচেয়ে ছোট deployable unit**; এক বা একাধিক container (একই network/storage শেয়ার) |
| **Deployment**             | Pod-এর **কাঙ্ক্ষিত অবস্থা** (replica সংখ্যা), **rolling update/rollback**            |
| **ReplicaSet**             | নির্দিষ্ট সংখ্যক Pod চালু রাখে                                                       |
| **Service**                | Pod-এর জন্য **স্থির IP/DNS + load balancing** (Pod-এর IP বদলায়)                     |
| **Namespace**              | cluster-এর ভেতর যৌক্তিক বিভাজন                                                       |
| **ConfigMap / Secret**     | কনফিগ / সংবেদনশীল তথ্য                                                               |
| **Ingress**                | বাইরে থেকে HTTP(S) routing                                                           |

> ⚠️ **Traps:**
>
> - K8s-এ **ক্ষুদ্রতম unit = Pod** (container নয়)।
> - Docker একটি container **engine/runtime**; Kubernetes একটি **orchestrator** — দুটি আলাদা কাজ।
> - **Self-healing:** ব্যর্থ Pod আবার তৈরি করে।
> - Managed K8s: **EKS, AKS, GKE**।

## I.3 Containers বনাম VMs

| বিষয়               | **Virtual Machine**                  | **Container**                    |
| ------------------- | ------------------------------------ | -------------------------------- |
| Virtualization স্তর | **Hardware** স্তরে                   | **OS (kernel)** স্তরে            |
| OS                  | প্রতি VM-এর **নিজস্ব Guest OS**      | **Host kernel share**            |
| আকার                | GB (ভারী)                            | **MB (হালকা)**                   |
| Startup সময়        | মিনিট                                | **সেকেন্ড/মিলিসেকেন্ড**          |
| Isolation           | **শক্তিশালী** (আলাদা kernel)         | তুলনামূলক দুর্বল (kernel share)  |
| Resource দক্ষতা     | কম                                   | **বেশি** (একই host-এ অনেক বেশি)  |
| ভিন্ন OS চালানো     | **সম্ভব** (Linux host-এ Windows VM)  | সাধারণত **একই kernel** দরকার     |
| Portability         | মাঝারি                               | **উচ্চ**                         |
| Tool                | Hypervisor (ESXi, KVM)               | Docker, containerd, Podman       |
| উপযুক্ত             | Legacy app, শক্ত isolation, ভিন্ন OS | **Microservices, CI/CD, DevOps** |

> 🔑 **মূল পার্থক্য:** VM = **পুরো OS সহ**; Container = **শুধু app + dependency, kernel share**।
> ⚠️ Container "VM-এর বিকল্প" নয়, **পরিপূরক** — প্রায়শই container VM-এর ভেতরেই চলে।

---

# Section J: Network ও Storage Virtualization

## J.1 SDN (Software-Defined Networking)

> **SDN:** Network-এর **Control plane** কে **Data plane** থেকে আলাদা করে **কেন্দ্রীভূত software controller**-এর মাধ্যমে নেটওয়ার্ক প্রোগ্রাম করা।

| Plane                       | কাজ                      | ঐতিহ্যবাহী              | SDN-এ                       |
| --------------------------- | ------------------------ | ----------------------- | --------------------------- |
| **Control plane**           | সিদ্ধান্ত (routing/path) | প্রতিটি device-এ বিতরিত | **কেন্দ্রীয় Controller-এ** |
| **Data plane (Forwarding)** | প্যাকেট ফরওয়ার্ড        | device-এ                | switch/router-এ (সরল)       |
| **Management plane**        | কনফিগ/পর্যবেক্ষণ         |                         |                             |

```
   Application Layer  (Firewall app, Load balancer app)
          │  Northbound API (REST)
   ┌──────▼──────┐
   │ SDN Controller │  ← কেন্দ্রীয় "মস্তিষ্ক"
   └──────┬──────┘
          │  Southbound API (OpenFlow)
   Switch   Switch   Switch  (Data plane)
```

- **OpenFlow:** Controller ও switch-এর মধ্যে **southbound** protocol।
- **Northbound API:** application ↔ controller (সাধারণত REST)।
- **সুবিধা:** কেন্দ্রীয় ব্যবস্থাপনা, programmability, automation, দ্রুত পরিবর্তন।
- **ঝুঁকি:** Controller **SPOF** — তাই controller cluster।
- উদাহরণ: **OpenDaylight, ONOS, Cisco ACI, VMware NSX**।

## J.2 NFV (Network Functions Virtualization)

> **NFV:** Firewall, router, load balancer, IDS/IPS, **vEPC** ইত্যাদি **network function-কে বিশেষায়িত hardware থেকে সরিয়ে commodity server-এ software (VNF)** হিসেবে চালানো। (ETSI মানদণ্ড)

|                 | **SDN**                                             | **NFV**                              |
| --------------- | --------------------------------------------------- | ------------------------------------ |
| মূল ধারণা       | Control ও data plane **আলাদা**                      | Network function **virtualize**      |
| লক্ষ্য          | নেটওয়ার্ক **নিয়ন্ত্রণ ও programmability**         | **Hardware appliance বদলে software** |
| প্রধান প্রোটোকল | OpenFlow                                            | সাধারণত নির্দিষ্ট নয় (VNF, MANO)    |
| সংস্থা          | ONF                                                 | ETSI                                 |
| সম্পর্ক         | **পরিপূরক** (একটি অপরটি ছাড়াও চলে), প্রায়ই একসাথে |                                      |

## J.3 VLAN (Virtual LAN)

> **VLAN:** একটি physical switch-এর ওপর **যুক্তিগতভাবে আলাদা broadcast domain** তৈরি (physical অবস্থান নির্বিশেষে)।

- **IEEE 802.1Q** — VLAN **tagging** standard; frame-এ **৪ byte tag** যোগ হয়।
- Tag-এ **VLAN ID = ১২ bit** → মোট 4096 মান; **0 ও 4095 সংরক্ষিত** → ব্যবহারযোগ্য **4094** (1–4094)।
- **Access port:** একটি VLAN-এর end device (untagged); **Trunk port:** একাধিক VLAN বহন (tagged)।
- **Native VLAN:** trunk-এ untagged ট্র্যাফিকের VLAN।
- **সুবিধা:** broadcast কমে, **নিরাপত্তা (segmentation)**, নমনীয়তা।
- **ভিন্ন VLAN-এর মধ্যে যোগাযোগ** → **Layer 3 (router বা L3 switch)** লাগে (**inter-VLAN routing**, router-on-a-stick)।
- **VXLAN:** 24-bit VNI → ~**১.৬ কোটি (16 million)** segment; cloud/DC-তে **overlay**।

| VLAN             | VXLAN                          |
| ---------------- | ------------------------------ |
| 12-bit ID → 4094 | 24-bit VNI → ~16 million       |
| Layer 2          | L2 over L3 (UDP encapsulation) |

## J.4 VPN (Virtual Private Network)

> **VPN:** সর্বজনীন নেটওয়ার্ক (Internet)-এ **এনক্রিপ্টেড tunnel** তৈরি করে ব্যক্তিগত নেটওয়ার্কের মতো নিরাপদ যোগাযোগ।

|                 | **Site-to-Site VPN**                   | **Remote Access VPN**                   |
| --------------- | -------------------------------------- | --------------------------------------- |
| সংযোগ           | **দুই নেটওয়ার্ক (গেটওয়ে ↔ গেটওয়ে)** | **একক ব্যবহারকারী/device ↔ নেটওয়ার্ক** |
| উদাহরণ          | ব্যাংকের শাখা ↔ প্রধান কার্যালয়       | Work-from-home কর্মী                    |
| Client software | সাধারণত লাগে না (গেটওয়েতে কনফিগ)      | লাগে (বা browser)                       |

|            | **IPsec VPN**                           | **SSL/TLS VPN**                              |
| ---------- | --------------------------------------- | -------------------------------------------- |
| স্তর       | **Network layer (L3)**                  | **Application/Transport স্তর (TLS)**         |
| ব্যবহার    | **Site-to-site** প্রধান                 | **Remote access**, browser-ভিত্তিক           |
| মূল উপাদান | **AH, ESP, IKE**; Tunnel/Transport mode | **HTTPS (port 443)** — firewall সহজে পার হয় |

- **Tunneling protocols:** **IPsec, L2TP/IPsec, OpenVPN, WireGuard, SSTP, GRE**; **PPTP পুরনো ও দুর্বল**।
- **IPsec:** **AH** = অখণ্ডতা + প্রমাণীকরণ (**এনক্রিপশন নেই**); **ESP** = **এনক্রিপশন** + অখণ্ডতা; **IKE** = key বিনিময়।
- ⚠️ **VPN ≠ সম্পূর্ণ নিরাপত্তা:** ট্র্যাফিক এনক্রিপ্ট করে, কিন্তু endpoint malware থেকে রক্ষা করে না।

## J.5 Storage Virtualization

> **Storage virtualization:** একাধিক **physical storage device**-কে একত্র করে **একটি যৌক্তিক (logical) storage pool** হিসেবে উপস্থাপন, যাতে ব্যবহারকারী physical অবস্থান জানতে না হয়।

- **Pooling:** বিভিন্ন vendor/array-এর disk একত্রে একটি pool।
- **Abstraction:** logical volume/**LUN** (Logical Unit Number) physical disk থেকে আলাদা।
- **Thin provisioning:** **প্রকৃত ব্যবহারের সময়** space বরাদ্দ; logical size বড় দেখানো যায় (over-subscription)। **Thick provisioning:** শুরুতেই পুরো space বরাদ্দ।
- **Other features:** **Snapshot, Deduplication, Compression, Auto-tiering, Replication, Non-disruptive data migration**।
- **ধরন:** **Block-level** (SAN) বনাম **File-level** (NAS); বাস্তবায়ন **Host-based, Array-based, Network-based (in-band / out-of-band)**।
- **সুবিধা:** ব্যবহার-দক্ষতা, কেন্দ্রীয় ব্যবস্থাপনা, নমনীয় scaling, সহজ migration।
- **উদাহরণ:** **LVM** (Linux), **VMware vSAN**, **Software-defined storage (Ceph)**, **RAID (storage virtualization-এর প্রাচীন রূপ)**।

> ⚠️ **Thin provisioning ঝুঁকি:** over-subscription-এ pool ভরে গেলে সব volume ব্যর্থ হতে পারে — তাই পর্যবেক্ষণ জরুরি।

---

# ⚠️ Common Confusions & Exam Traps (Part 2)

| #   | Trap                  | সঠিক ধারণা                                                                    |
| --- | --------------------- | ----------------------------------------------------------------------------- |
| 1   | NIST-এর model সংখ্যা  | **৫ characteristics, ৩ service, ৪ deployment**; FaaS ও Multi-cloud NIST-এ নেই |
| 2   | Gmail কোন model?      | **SaaS**                                                                      |
| 3   | EC2 / Lambda / S3     | EC2 = IaaS; Lambda = **FaaS**; S3 = **object storage (IaaS)**                 |
| 4   | Hybrid vs Multi-cloud | Hybrid = **Public + Private**; Multi = **একাধিক Public**                      |
| 5   | Community cloud       | **একই স্বার্থের কয়েকটি সংগঠন** share করে (একক নয়)                           |
| 6   | Shared responsibility | **Data ও Identity সর্বদা Customer-এর**                                        |
| 7   | "Serverless"          | Server আছে; **provider পরিচালনা করে**; per-execution billing                  |
| 8   | Hyper-V কোন type?     | **Type 1**                                                                    |
| 9   | VirtualBox কোন type?  | **Type 2**                                                                    |
| 10  | Full vs Para          | Full = Guest **unmodified**; Para = Guest **modified (hypercall)**            |
| 11  | Image vs Container    | Image = **read-only template**; Container = **চলমান instance**                |
| 12  | K8s-এর ক্ষুদ্রতম unit | **Pod**                                                                       |
| 13  | Docker vs Kubernetes  | Docker = container **চালানো/build**; K8s = **orchestration**                  |
| 14  | Container vs VM       | Container = **kernel share, হালকা**; VM = **নিজস্ব OS, শক্ত isolation**       |
| 15  | SDN-এ Control plane   | **কেন্দ্রীয় Controller-এ**                                                   |
| 16  | SDN vs NFV            | SDN = control/data আলাদা; NFV = **network function virtualize**               |
| 17  | VLAN সংখ্যা           | 12-bit → **4094** ব্যবহারযোগ্য (4096 নয়)                                     |
| 18  | VLAN-এর মধ্যে যোগাযোগ | **Layer 3** device লাগে                                                       |
| 19  | IPsec AH বনাম ESP     | AH = এনক্রিপশন **নেই**; ESP = এনক্রিপশন **আছে**                               |
| 20  | Spot instance         | সস্তা কিন্তু **interrupt হতে পারে**                                           |
| 21  | Lift-and-shift        | **Rehost**                                                                    |
| 22  | Egress                | ডেটা **বাইরে** পাঠানোর খরচ (সাধারণত ingress free)                             |

---

# 🧠 Quick Revision & Memory Tricks (Part 2)

### এক লাইনের পার্থক্য

- **NIST ৫-৩-৪** → ৫ বৈশিষ্ট্য, ৩ service, ৪ deployment।
- **IaaS → PaaS → SaaS:** নিয়ন্ত্রণ **কমে**, ব্যবহারে সহজতা **বাড়ে**।
- **Shared responsibility:** Provider = **OF** the cloud; Customer = **IN** the cloud।
- **Type 1 = Bare-metal (ESXi, Hyper-V, KVM, Xen)**; **Type 2 = Hosted (VirtualBox, Workstation)**।
- **Container = Kernel share; VM = Own OS।**
- **VLAN = 802.1Q = 4094**; **VXLAN = ~16M**।
- **SDN = Control separate | NFV = Function virtual।**

### Mnemonics

- **৫ Characteristics → "ও-ব্র-রি-র‍্যা-মে"**: **O**n-demand, **B**road access, **R**esource pooling, **R**apid elasticity, **M**easured service → "**OBRRM**"।
- **6 Rs →** **"RRRRRR"**: Rehost, Replatform, Refactor, Repurchase, Retire, Retain (**লিফট → ট্যুইক → রিডিজাইন → কিনে নাও → বাদ → রাখো**)।
- **Docker চেইন:** **D**ockerfile → **I**mage → **C**ontainer ("**ডিক**")।
- **K8s অনুক্রম:** Cluster ⊃ Node ⊃ **Pod** ⊃ Container।
- **Hypervisor Type 1:** "**E-H-X-K**" = **E**SXi, **H**yper-V, **X**en, **K**VM।
- **Pricing ছাড়ের ক্রম:** On-demand (দামি) > Reserved > **Spot (সবচেয়ে সস্তা কিন্তু অনিশ্চিত)**।

---

# 📝 Important MCQs (Part 2)

> **বণ্টন:** Easy ৬ (Q1–6) | Medium ৮ (Q7–14) | Tricky ৬ (Q15–20) | উত্তর: ক, খ, গ, ঘ প্রতিটি ৫টি করে

---

**Q1. (Easy)** NIST (SP 800-145) অনুযায়ী Cloud computing-এর **Essential Characteristics** কয়টি?
ক) ৫ খ) ৩ গ) ৪ ঘ) ৬

✅ **উত্তর: ক**
**ব্যাখ্যা:** On-demand self-service, Broad network access, Resource pooling, Rapid elasticity, Measured service।
❌ খ) ৩ = service model; গ) ৪ = deployment model; ঘ) NIST-এ ৬ নয়।

---

**Q2. (Easy)** Gmail কোন Cloud service model-এর উদাহরণ?
ক) IaaS খ) SaaS গ) PaaS ঘ) FaaS

✅ **উত্তর: খ**
**ব্যাখ্যা:** সম্পূর্ণ তৈরি application সেবা হিসেবে → SaaS।
❌ ক) অবকাঠামো ভাড়া; গ) developer-প্ল্যাটফর্ম; ঘ) function execution।

---

**Q3. (Easy)** AWS Lambda কোন ধরনের সেবা?
ক) IaaS খ) SaaS গ) FaaS (Serverless) ঘ) Private cloud

✅ **উত্তর: গ**
**ব্যাখ্যা:** Lambda event-ভিত্তিক function চালায়; per-execution billing।
❌ ক) EC2 IaaS; খ) সম্পূর্ণ application নয়; ঘ) deployment model, service model নয়।

---

**Q4. (Easy)** VMware ESXi কোন ধরনের hypervisor?
ক) Type 2 খ) Container engine গ) Emulator ঘ) Type 1 (bare-metal)

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** ESXi সরাসরি hardware-এর ওপর বসে।
❌ ক) VirtualBox/Workstation ধরনের; খ) Docker ধরনের; গ) সফটওয়্যারে পূর্ণ অনুকরণ।

---

**Q5. (Easy)** Docker image-এর **চলমান instance**-কে কী বলে?
ক) Container খ) Pod গ) Node ঘ) Registry

✅ **উত্তর: ক**
**ব্যাখ্যা:** Image = template; তা চালালে Container।
❌ খ) Kubernetes unit; গ) machine; ঘ) image রাখার ভাণ্ডার।

---

**Q6. (Easy)** VLAN tagging-এর IEEE standard কোনটি?
ক) 802.3 খ) 802.1Q গ) 802.11 ঘ) 802.1X

✅ **উত্তর: খ**
**ব্যাখ্যা:** 802.1Q frame-এ VLAN tag যোগ করে।
❌ ক) Ethernet; গ) Wi-Fi; ঘ) port-based authentication।

---

**Q7. (Medium)** IaaS মডেলে নিচের কোনটি **Customer-এর দায়িত্ব নয়**?
ক) Guest OS patching খ) Application data গ) Physical data centre security ঘ) IAM কনফিগারেশন

✅ **উত্তর: গ**
**ব্যাখ্যা:** Physical DC, hardware, hypervisor সবই provider-এর।
❌ ক) IaaS-এ OS customer-এর; খ) ডেটা সর্বদা customer-এর; ঘ) identity customer-এর।

---

**Q8. (Medium)** Kubernetes-এ **Pod** কী?
ক) Physical server খ) Image store গ) Load balancer ঘ) ক্ষুদ্রতম deployable unit, যাতে এক বা একাধিক container থাকে

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** Pod-এর container-গুলো একই network ও storage শেয়ার করে।
❌ ক) এটি Node; খ) Registry; গ) Service-এর কাজ।

---

**Q9. (Medium)** "Lift-and-shift" কোন migration কৌশলের নাম?
ক) Rehost খ) Refactor গ) Retire ঘ) Repurchase

✅ **উত্তর: ক**
**ব্যাখ্যা:** কোনো পরিবর্তন ছাড়া application cloud-এ সরানো = Rehost।
❌ খ) নতুন নকশা; গ) বন্ধ করা; ঘ) SaaS-এ যাওয়া।

---

**Q10. (Medium)** Container VM-এর চেয়ে হালকা ও দ্রুত কেন?
ক) প্রতিটির নিজস্ব Guest OS আছে খ) Host OS kernel share করে গ) Hypervisor ছাড়া চলে না ঘ) হার্ডওয়্যার সরাসরি অনুকরণ করে

✅ **উত্তর: খ**
**ব্যাখ্যা:** আলাদা OS boot করতে হয় না; শুধু app ও dependency।
❌ ক) এটি VM-এর বৈশিষ্ট্য; গ) container-এ hypervisor লাগে না; ঘ) hardware অনুকরণ VM করে।

---

**Q11. (Medium)** SDN-এ **Control plane** কোথায় থাকে?
ক) প্রতিটি switch-এ আলাদা আলাদা খ) Cable-এ গ) কেন্দ্রীভূত controller-এ ঘ) End host-এ

✅ **উত্তর: গ**
**ব্যাখ্যা:** SDN control ও data plane আলাদা করে controller-কে "মস্তিষ্ক" করে।
❌ ক) ঐতিহ্যবাহী নেটওয়ার্ক; খ, ঘ) অপ্রাসঙ্গিক।

---

**Q12. (Medium)** **Spot instance**-এর বৈশিষ্ট্য কোনটি?
ক) গ্যারান্টিযুক্ত uptime খ) সবচেয়ে বেশি দাম গ) ৩ বছরের চুক্তি বাধ্যতামূলক ঘ) কম দামে, কিন্তু provider যেকোনো সময় ফেরত নিতে পারে

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** অব্যবহৃত capacity সস্তায় বিক্রি; interruption সম্ভব — batch/fault-tolerant কাজে ভালো।
❌ ক) Reserved/On-demand-এ বেশি নিশ্চয়তা; খ) বরং সস্তা; গ) এটি Reserved।

---

**Q13. (Medium)** **Thin provisioning** কী?
ক) প্রকৃত ব্যবহারের সাথে সাথে storage বরাদ্দ করা খ) শুরুতেই পুরো space বরাদ্দ করা গ) একটি RAID level ঘ) শুধু ডেটা compress করা

✅ **উত্তর: ক**
**ব্যাখ্যা:** logical size বড় দেখালেও physical space ব্যবহারমতো নেওয়া হয়।
❌ খ) Thick provisioning; গ) ভুল; ঘ) compression আলাদা বৈশিষ্ট্য।

---

**Q14. (Medium)** **Full virtualization**-এ Guest OS-এর ক্ষেত্রে কোনটি সত্য?
ক) অবশ্যই modify করতে হয় খ) modify ছাড়াই চলে গ) hypercall বাধ্যতামূলক ঘ) কোনো OS চলে না

✅ **উত্তর: খ**
**ব্যাখ্যা:** Guest OS জানেই না যে সে virtual — unmodified চলে।
❌ ক, গ) Para-virtualization-এর বৈশিষ্ট্য; ঘ) ভুল।

---

**Q15. (Tricky)** NIST SP 800-145-এর **Deployment model**-এর তালিকায় **নেই** কোনটি?
ক) Private খ) Community গ) Multi-cloud ঘ) Hybrid

✅ **উত্তর: গ**
**ব্যাখ্যা:** NIST-এর ৪টি: Private, Community, Public, Hybrid। Multi-cloud পরবর্তী শিল্প-ধারণা।
❌ ক, খ, ঘ) তিনটিই NIST-এর অংশ।

---

**Q16. (Tricky)** IEEE 802.1Q অনুযায়ী ব্যবহারযোগ্য VLAN-এর সর্বোচ্চ সংখ্যা কত?
ক) 4096 খ) 4095 গ) 1024 ঘ) 4094

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** VLAN ID 12-bit → 4096 মান; 0 ও 4095 সংরক্ষিত → 4094।
❌ ক) মোট মান, ব্যবহারযোগ্য নয়; খ) একটি সংরক্ষিত বাদ পড়েনি; গ) 10-bit-এর মান।

---

**Q17. (Tricky)** নিচের কোনটি **Type 2 hypervisor**?
ক) Oracle VirtualBox খ) VMware ESXi গ) Xen ঘ) Microsoft Hyper-V

✅ **উত্তর: ক**
**ব্যাখ্যা:** VirtualBox Host OS-এর ওপর application হিসেবে চলে।
❌ খ, গ, ঘ) সবই Type 1 (Hyper-V Windows-এ install হলেও Type 1)।

---

**Q18. (Tricky)** **SaaS** মডেলেও Customer-এর দায়িত্বে সর্বদা কোনটি থাকে?
ক) Physical server খ) নিজের ডেটা ও user access (identity) ব্যবস্থাপনা গ) Hypervisor patching ঘ) Provider-এর নেটওয়ার্ক

✅ **উত্তর: খ**
**ব্যাখ্যা:** Data ও Identity/Access সব মডেলে customer-এর দায়িত্ব।
❌ ক, গ, ঘ) provider-এর দায়িত্ব।

---

**Q19. (Tricky)** একটি কোম্পানি AWS ও Azure দুটি public cloud ব্যবহার করে; কোনো on-premises বা private cloud নেই। এটি কী?
ক) Hybrid cloud খ) Private cloud গ) Multi-cloud ঘ) Community cloud

✅ **উত্তর: গ**
**ব্যাখ্যা:** একাধিক public provider = Multi-cloud।
❌ ক) Hybrid-এ public + private/on-prem লাগে; খ) private নয়; ঘ) যৌথ গোষ্ঠী নয়।

---

**Q20. (Tricky)** Serverless computing সম্পর্কে কোনটি সঠিক?
ক) এতে কোনো server থাকে না খ) সবসময় চলমান VM-এর বিল হয় গ) দীর্ঘ-চলমান stateful কাজের জন্য আদর্শ ঘ) server আছে, কিন্তু provider পরিচালনা করে; event-driven ও per-execution billing

✅ **উত্তর: ঘ**
**ব্যাখ্যা:** Serverless মানে developer server পরিচালনা করে না; scale ও বিল স্বয়ংক্রিয়।
❌ ক) server আছে, অদৃশ্য; খ) per-execution বিল; গ) stateless, স্বল্পস্থায়ী কাজে উপযুক্ত।

---

_Part 2 সমাপ্ত। পরবর্তী: Part 3 (Bangladesh Context)।_
