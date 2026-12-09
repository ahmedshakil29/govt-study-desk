# ch11-ET & Big Data - Part 2

# 🌐 Emerging Technologies and Big Data — Part 2

### IoT, Industry 4.0, Smart City, Big Data, Hadoop/Spark/NoSQL, Data Mining, Data Warehouse, Data Lake, Analytics ও BI

> **লক্ষ্য:** Bangladesh Bank Assistant Director (ICT) Preliminary MCQ (ভুল উত্তরে −0.25)
> **এই Part-এ আছে:** Section 6–8 + Quick Revision + ২০টি MCQ
> **Source:** নিজের জ্ঞান। সন্দেহজনক/মতভেদের তথ্যে ⚠️ দেওয়া হয়েছে।

---

## 📑 সূচিপত্র

1. [Internet of Things (IoT)](#section-6-internet-of-things-iot)
2. [Big Data](#section-7-big-data)
3. [Data Mining, Warehouse, Lake ও Analytics](#section-8-data-mining-data-warehouse-data-lake-ও-analytics)
4. [Quick Revision ও Memory Tricks](#quick-revision-ও-memory-tricks-part-2)
5. [Important MCQs (২০টি)](#important-mcqs--part-2)

---

# Section 6: Internet of Things (IoT)

## 6.1 Introduction

**Definition:** _The Internet of Things (IoT) is a network of physical objects ("things") embedded with sensors, software and connectivity that collect and exchange data over the internet._
→ সেন্সর ও সংযোগযুক্ত **ভৌত বস্তুর নেটওয়ার্ক**, যারা ইন্টারনেটের মাধ্যমে ডেটা আদান-প্রদান করে।

- **"Internet of Things"** শব্দটি চালু করেন **Kevin Ashton (1999)**।
- IoT = **Sensing → Connectivity → Processing → Action**।
- প্রতিটি device-এর অনন্য পরিচয় দরকার → **IPv6** গুরুত্বপূর্ণ (IPv4 ঠিকানা সংকট)।

## 6.2 IoT Architecture

### ৩-স্তর (সবচেয়ে প্রচলিত)

| Layer                          | কাজ                              | উপাদান                                            |
| ------------------------------ | -------------------------------- | ------------------------------------------------- |
| **Perception (Sensing) Layer** | ভৌত জগৎ থেকে ডেটা সংগ্রহ/ক্রিয়া | Sensor, Actuator, RFID, Microcontroller           |
| **Network (Transport) Layer**  | ডেটা পাঠানো                      | Wi-Fi, Bluetooth, Zigbee, LoRaWAN, 4G/5G, Gateway |
| **Application Layer**          | ব্যবহারকারীকে সেবা               | Smart home app, Dashboard                         |

### ৪/৫-স্তর (বিস্তৃত)

```text
5. Business Layer        — সিদ্ধান্ত, ব্যবসায়িক মডেল
4. Application Layer     — ব্যবহারকারী সেবা
3. Processing/Middleware — Storage, Analytics, Cloud, Big Data
2. Network Layer         — Transmission
1. Perception Layer      — Sensor/Actuator
```

```mermaid
flowchart LR
    A[Sensors / Devices] --> B[Gateway]
    B --> C[Cloud / Edge Processing]
    C --> D[Analytics & Storage]
    D --> E[Application / Dashboard]
    E -->|Command| F[Actuator]
```

## 6.3 Sensors ও Actuators

|        | **Sensor**                                                                                                                     | **Actuator**                                         |
| ------ | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------- |
| কাজ    | ভৌত রাশি → **বৈদ্যুতিক সংকেত** (Input)                                                                                         | বৈদ্যুতিক সংকেত → **ভৌত ক্রিয়া** (Output)           |
| উদাহরণ | Temperature, Humidity, **PIR** (motion), **LDR** (light), **Ultrasonic**, Gas (MQ-series), Accelerometer, Gyroscope, Proximity | Motor, **Relay**, Servo, Solenoid valve, Buzzer, LED |

**Hardware:**
| Device | বৈশিষ্ট্য |
|---|---|
| **Arduino** | Microcontroller board; সাধারণত নিজে Wi-Fi থাকে না |
| **ESP8266 / ESP32** | **Wi-Fi** (ESP32-তে Bluetoothও) যুক্ত Microcontroller — IoT-তে জনপ্রিয় |
| **Raspberry Pi** | **Single Board Computer (Microprocessor)**, Linux চালায় |

> ⚠️ **Trap:** Arduino = **Microcontroller-ভিত্তিক**; Raspberry Pi = **Microprocessor-ভিত্তিক SBC**।
> **RFID** = Radio Frequency Identification (ট্যাগ পড়ে); **NFC** = খুব কাছের দূরত্বের (≈ ১০ সেমি) RFID-ভিত্তিক যোগাযোগ।

## 6.4 IoT Protocols

| Protocol                                       | Model / Transport                                                            | বৈশিষ্ট্য                                                                            |
| ---------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **MQTT** (Message Queuing Telemetry Transport) | **Publish–Subscribe** via **Broker**; **TCP**; Port **1883** (TLS: **8883**) | হালকা, কম bandwidth; **QoS 0, 1, 2**; IBM (Andy Stanford-Clark ও Arlen Nipper, 1999) |
| **CoAP** (Constrained Application Protocol)    | **Request–Response** (REST-এর মতো); **UDP**; Port **5683**                   | সীমিত-ক্ষমতার device-এর জন্য                                                         |
| **HTTP/HTTPS**                                 | Request–Response; TCP                                                        | ভারী header, IoT-তে কম উপযোগী                                                        |
| **AMQP**                                       | Message queuing                                                              | নির্ভরযোগ্য messaging                                                                |
| **Zigbee**                                     | **IEEE 802.15.4**; 2.4 GHz; **Mesh**; কম শক্তি                               | Smart home, কম রেঞ্জ                                                                 |
| **Bluetooth Low Energy (BLE)**                 | কম শক্তি; ছোট রেঞ্জ                                                          | Wearable                                                                             |
| **LoRaWAN**                                    | **LPWAN**; অনেক দূর (কিমি) + খুব কম শক্তি                                    | Smart agriculture, metering                                                          |
| **Wi-Fi**                                      | উচ্চ গতি, বেশি শক্তি                                                         | Home IoT                                                                             |
| **6LoWPAN**                                    | IPv6 over low-power networks                                                 | Constrained device-এ IPv6                                                            |

### MQTT QoS Levels

| QoS   | অর্থ                                          |
| ----- | --------------------------------------------- |
| **0** | At most once (**fire & forget**, হারাতে পারে) |
| **1** | At least once (**ডুপ্লিকেট** হতে পারে)        |
| **2** | **Exactly once** (সবচেয়ে নিরাপদ, ধীর)        |

```mermaid
flowchart LR
    P1[Publisher: Temp Sensor] -->|topic: home/temp| B((MQTT Broker))
    B -->|home/temp| S1[Subscriber: Mobile App]
    B -->|home/temp| S2[Subscriber: Dashboard]
```

> ⚠️ **Exam Trap:** MQTT-তে publisher ও subscriber **সরাসরি পরিচিত নয়** — মাঝে **Broker** থাকে। MQTT **TCP**, CoAP **UDP**।
> LPWAN-এর জনপ্রিয় নাম: **LoRaWAN, Sigfox, NB-IoT**।

## 6.5 IoT Applications

| ক্ষেত্র               | উদাহরণ                                                                          |
| --------------------- | ------------------------------------------------------------------------------- |
| Smart Home            | Smart light, thermostat, CCTV                                                   |
| Healthcare (IoMT)     | Wearable, remote patient monitoring                                             |
| Agriculture           | Soil moisture, স্বয়ংক্রিয় সেচ (**Smart farming**)                             |
| Industrial (**IIoT**) | Predictive maintenance                                                          |
| Transport             | Fleet tracking, Smart traffic                                                   |
| Energy                | **Smart meter**, Smart grid                                                     |
| **Banking**           | ATM/শাখার নজরদারি ও নিরাপত্তা সেন্সর, Data Centre-এর তাপমাত্রা/আর্দ্রতা মনিটরিং |

**Challenges:** Security ও Privacy (দুর্বল device → **Botnet**, যেমন **Mirai**), Interoperability (standard ভিন্ন), Power, Scalability।

## 6.6 Industry 4.0

**Definition:** _Industry 4.0 is the Fourth Industrial Revolution — the integration of cyber-physical systems, IoT, AI, Big Data, cloud and automation into manufacturing and services._
→ শব্দটি **জার্মানি (Hannover Messe, 2011)** থেকে এসেছে।

| বিপ্লব  | মূল প্রযুক্তি                                 | সময় (আনুমানিক) |
| ------- | --------------------------------------------- | --------------- |
| **1st** | বাষ্পীয় ইঞ্জিন, যান্ত্রিকীকরণ                | ১৮শ শতকের শেষ   |
| **2nd** | বিদ্যুৎ, **Mass production**                  | ১৯শ শতকের শেষ   |
| **3rd** | **Electronics, কম্পিউটার, Automation**        | ১৯৬০-৭০-এর দশক  |
| **4th** | **Cyber-Physical Systems, IoT, AI, Big Data** | ২০১০-এর দশক~    |

**Industry 4.0-এর স্তম্ভ:** IoT/IIoT, AI/ML, Big Data Analytics, Cloud, **Cyber-Physical Systems**, Robotics, **Additive Manufacturing (3D printing)**, **Digital Twin**, AR/VR, Cybersecurity।

> **Industry 5.0** = **মানুষ-কেন্দ্রিক** সহযোগিতা (মানুষ + মেশিন)।
> **4IR** = Fourth Industrial Revolution (বাংলাদেশের ডিজিটাল পরিকল্পনায় বহুল ব্যবহৃত শব্দ)।

## 6.7 Smart City

**Definition:** _A Smart City uses ICT, IoT and data analytics to improve urban services, efficiency, sustainability and quality of life._

**উপাদান (Smart X):** Smart Governance, Smart Mobility/Traffic, Smart Energy (Smart Grid), Smart Water/Waste, Smart Environment, Smart Safety (CCTV, e-Policing), Smart Healthcare, Smart Buildings।
**বিশ্বের উদাহরণ:** Singapore, Barcelona, Songdo (দক্ষিণ কোরিয়া)।

> 🇧🇩 বাংলাদেশে "Smart City" ধারণা **Smart Bangladesh Vision 2041**-এর অংশ (বিস্তারিত Part 3-এ)।

---

# Section 7: Big Data

## 7.1 Definition ও 5 Vs

**Big Data:** _Extremely large, fast-growing and varied datasets that cannot be efficiently processed using traditional database tools._
→ এত বিশাল, দ্রুত ও বৈচিত্র্যময় ডেটা যা প্রচলিত DBMS-এ প্রক্রিয়া করা কঠিন।

| V            | অর্থ                     | ব্যাখ্যা/উদাহরণ                                              |
| ------------ | ------------------------ | ------------------------------------------------------------ |
| **Volume**   | **পরিমাণ**               | TB, PB, EB — Facebook/ব্যাংকিং লেনদেনের ডেটা                 |
| **Velocity** | **গতি**                  | ডেটা কত দ্রুত তৈরি/প্রক্রিয়া — Real-time stream, Stock tick |
| **Variety**  | **বৈচিত্র্য**            | Text, image, video, log, sensor, JSON                        |
| **Veracity** | **সত্যতা/নির্ভরযোগ্যতা** | ডেটার গুণমান, noise, ভুল, অনিশ্চয়তা                         |
| **Value**    | **মূল্য**                | ডেটা থেকে ব্যবসায়িক সুবিধা বের করা                          |

> প্রথমে **3 Vs** (Volume, Velocity, Variety — Doug Laney, 2001); পরে Veracity, Value যোগ। ⚠️ কিছু উৎসে **Variability, Validity, Volatility, Visualization** ইত্যাদিও যোগ করা হয় (৭ Vs/১০ Vs) — প্রশ্নে "৫ Vs" থাকলে উপরের পাঁচটিই উত্তর।

## 7.2 Structured, Semi-structured ও Unstructured Data

|         | **Structured**                   | **Semi-structured**                       | **Unstructured**                                |
| ------- | -------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| গঠন     | নির্দিষ্ট **schema** (সারি-কলাম) | **Tags/keys** আছে কিন্তু কঠোর schema নেই  | নির্দিষ্ট কাঠামো নেই                            |
| উদাহরণ  | **RDBMS table**, Excel           | **JSON, XML**, Email (header), HTML, YAML | **Image, Video, Audio, PDF, Social media text** |
| Storage | RDBMS (MySQL, Oracle)            | NoSQL (MongoDB)                           | Data Lake, HDFS, Object storage                 |
| Query   | **SQL**                          | কিছু ধরনে সহজ                             | কঠিন                                            |

> ⚠️ **Trap:** **CSV** সাধারণত structured (tabular) ধরা হয়; **JSON/XML = semi-structured**; **Email body/Video = unstructured**।
> বিশ্বের ডেটার **অধিকাংশই unstructured** (সাধারণভাবে বহুল উদ্ধৃত দাবি ~৮০%+; সঠিক শতাংশ উৎসভেদে ভিন্ন)।

## 7.3 Hadoop

**Definition:** _Apache Hadoop is an open-source framework for distributed storage and processing of large datasets across clusters of commodity hardware._

- নির্মাতা: **Doug Cutting ও Mike Cafarella** (প্রায় 2006); **Google-এর GFS ও MapReduce পেপার** দ্বারা অনুপ্রাণিত। নামটি Doug Cutting-এর ছেলের খেলনা হাতির নাম থেকে।
- **Java**-তে লেখা; **Apache** প্রকল্প; **Commodity (সস্তা) hardware**-এ চলে।
- **Scale-out (Horizontal scaling)**; **Fault tolerant**; **"Move computation to data"** (ডেটার কাছে প্রসেসিং)।

### Hadoop Core Components

| Component         | কাজ                                                        |
| ----------------- | ---------------------------------------------------------- |
| **HDFS**          | Distributed **storage**                                    |
| **MapReduce**     | Distributed **processing** (batch)                         |
| **YARN**          | **Resource management** ও job scheduling (Hadoop 2.x থেকে) |
| **Hadoop Common** | সাধারণ utilities/library                                   |

### Hadoop Ecosystem (একনজরে)

| Tool          | কাজ                                                                   |
| ------------- | --------------------------------------------------------------------- |
| **Hive**      | **SQL-like (HiveQL)** query; ডেটা warehousing (Facebook)              |
| **Pig**       | **Pig Latin** scripting (Yahoo)                                       |
| **HBase**     | **Column-oriented NoSQL**, HDFS-এর ওপর (Google **Bigtable**-এর মতো)   |
| **Sqoop**     | **RDBMS ↔ Hadoop** ডেটা আমদানি/রপ্তানি                                |
| **Flume**     | **Log/streaming ডেটা** সংগ্রহ (Hadoop-এ আনা)                          |
| **ZooKeeper** | Coordination/configuration service                                    |
| **Oozie**     | Workflow scheduler                                                    |
| **Mahout**    | ML library                                                            |
| **Kafka**     | Distributed **streaming/messaging** (LinkedIn; Hadoop-এর মূল অংশ নয়) |

## 7.4 HDFS (Hadoop Distributed File System)

**Architecture: Master–Slave**

| Node                   | ভূমিকা                                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------- |
| **NameNode** (Master)  | **Metadata** (ফাইলের নাম, block-এর অবস্থান) রাখে; **ডেটা নিজে রাখে না**                 |
| **DataNode** (Slave)   | **আসল ডেটা block** সংরক্ষণ; NameNode-কে **Heartbeat** পাঠায়                            |
| **Secondary NameNode** | **Checkpointing** (edit log মার্জ করে fsimage হালনাগাদ) — ⚠️ **Hot standby/backup নয়** |

**মূল বৈশিষ্ট্য:**

- ফাইল **Block**-এ ভাঙা হয়; **Default block size = 128 MB** (Hadoop 2.x+); Hadoop 1.x-এ **64 MB**।
- **Default Replication Factor = 3** (একই block তিনটি DataNode-এ)।
- **Write-once, read-many** মডেল।
- বড় ফাইলের জন্য উপযুক্ত; **অনেক ছোট ফাইল** ও **low-latency random access**-এ দুর্বল।

```text
Example: 500 MB ফাইল, block = 128 MB
Blocks = 500 / 128 = 3.9 → 4টি block (128 + 128 + 128 + 116 MB)
Replication 3 → মোট block কপি = 4 × 3 = 12
মোট সংরক্ষিত ডেটা ≈ 500 MB × 3 = 1500 MB
```

```mermaid
flowchart TD
    C[Client] --> N[NameNode - Metadata]
    N -.heartbeat.- D1[DataNode 1]
    N -.heartbeat.- D2[DataNode 2]
    N -.heartbeat.- D3[DataNode 3]
    C --> D1
    D1 --> D2
    D2 --> D3
```

> ⚠️ **High Availability:** Hadoop 2.x+ এ **Standby NameNode** থাকতে পারে (HA setup) — এটি Secondary NameNode **থেকে আলাদা**।

## 7.5 MapReduce

**Definition:** _A programming model for processing large datasets in parallel using Map and Reduce functions._

```text
Input → Split → MAP → Shuffle & Sort → REDUCE → Output
```

- **Map:** ডেটাকে **(key, value)** জোড়ায় রূপান্তর।
- **Shuffle & Sort:** একই key-এর ডেটা একত্রে সাজায়।
- **Reduce:** একই key-এর মান সংহত/যোগ করে।

### Word Count উদাহরণ

```text
Input:  "to be or not to be"
Map:    (to,1) (be,1) (or,1) (not,1) (to,1) (be,1)
Shuffle: to→[1,1]   be→[1,1]   or→[1]   not→[1]
Reduce: (to,2) (be,2) (or,1) (not,1)
```

> **Disk-based** (মধ্যবর্তী ফল disk-এ লেখে) → **ধীর**; **batch** কাজের উপযোগী।

## 7.6 Apache Spark

**Definition:** _An open-source, in-memory distributed data processing engine for batch, streaming, ML and graph workloads._

- তৈরি: **UC Berkeley AMPLab** (Matei Zaharia, ~2009); পরে Apache।
- মূল ধারণা: **RDD** (Resilient Distributed Dataset), **DAG** execution।
- **Scala**-য় লেখা; Python (PySpark), Java, R সমর্থন।
- মডিউল: **Spark Core, Spark SQL, Spark Streaming, MLlib, GraphX**।

### Hadoop MapReduce বনাম Spark

| বিষয়              | **Hadoop MapReduce** | **Spark**                                                     |
| ------------------ | -------------------- | ------------------------------------------------------------- |
| প্রসেসিং           | **Disk-based**       | **In-memory**                                                 |
| গতি                | ধীর                  | **অনেক দ্রুত** (in-memory-তে ~১০০x পর্যন্ত দাবি; disk-এ ~১০x) |
| ধরন                | শুধু **Batch**       | Batch + **Real-time/Streaming** + ML + Graph                  |
| Iterative কাজ (ML) | দুর্বল               | **ভালো**                                                      |
| নিজস্ব storage     | **HDFS আছে**         | **নেই** (HDFS, S3 ইত্যাদি ব্যবহার করে)                        |
| Cluster manager    | YARN                 | YARN, Mesos, Kubernetes, Standalone                           |

> ⚠️ **Trap:** Spark = **Hadoop-এর বিকল্প নয় সম্পূর্ণ**, বরং **MapReduce-এর বিকল্প (processing engine)**; storage-এর জন্য HDFS-এর ওপর চলতে পারে। "~১০০ গুণ দ্রুত" একটি বহুল প্রচলিত দাবি, সব workload-এ নয়।

## 7.7 NoSQL

**Definition:** _"Not Only SQL" — non-relational databases designed for scalability, flexible schema and distributed data._

| Type                            | মডেল                   | উদাহরণ                    | ব্যবহার                                             |
| ------------------------------- | ---------------------- | ------------------------- | --------------------------------------------------- |
| **Key-Value**                   | Key → Value            | **Redis**, DynamoDB, Riak | Caching, Session                                    |
| **Document**                    | **JSON/BSON ডকুমেন্ট** | **MongoDB**, CouchDB      | CMS, Catalog                                        |
| **Column-family (Wide-column)** | কলাম-গোষ্ঠী            | **Cassandra**, **HBase**  | বিপুল write, Time-series                            |
| **Graph**                       | Node + Edge            | **Neo4j**, Amazon Neptune | Social network, **Fraud detection**, Recommendation |

### RDBMS বনাম NoSQL

|             | RDBMS                | NoSQL                      |
| ----------- | -------------------- | -------------------------- |
| Schema      | **কঠোর/নির্দিষ্ট**   | **নমনীয়/Dynamic**         |
| Scaling     | সাধারণত **Vertical** | **Horizontal** (scale-out) |
| Consistency | **ACID**             | সাধারণত **BASE**           |
| Query       | SQL                  | ভিন্ন (API/JSON-query)     |
| Join        | শক্তিশালী            | সীমিত                      |

**ACID:** Atomicity, Consistency, Isolation, Durability। **BASE:** **B**asically **A**vailable, **S**oft state, **E**ventually consistent।

### CAP Theorem (Eric Brewer)

বিতরিত (distributed) সিস্টেম একসাথে তিনটির **মাত্র দুটি** নিশ্চিত করতে পারে:

- **C**onsistency — সব node একই সর্বশেষ ডেটা দেখায়
- **A**vailability — প্রতিটি অনুরোধের উত্তর মেলে
- **P**artition tolerance — নেটওয়ার্ক বিচ্ছিন্ন হলেও চলে

> বাস্তবে **Partition অনিবার্য**, তাই partition ঘটলে **C ও A-এর মধ্যে বেছে নিতে হয়** (CP বা AP)।
> সাধারণ শ্রেণিবিন্যাস: **MongoDB, HBase → CP-প্রবণ**; **Cassandra, DynamoDB → AP-প্রবণ**। ⚠️ এগুলো configuration-নির্ভর — বইভেদে ভিন্ন শ্রেণিতে দেখানো হতে পারে।
> **RDBMS-কে সাধারণত CA** ধরা হয় (একক node-এ)।

## 7.8 Big Data ও ব্যাংকিং (বাংলাদেশ প্রেক্ষাপট)

- **Fraud detection**, **Credit scoring**, গ্রাহক segmentation, **AML/CFT** monitoring।
- **RTGS, BEFTN, NPSB ও MFS** লেনদেনের বিপুল ডেটা → বিশ্লেষণের উৎস।
- **Bangladesh Bank**-এর **Data Warehouse/MIS** — বিভিন্ন ব্যাংক থেকে প্রাপ্ত ডেটা একত্রীকরণ (Central Bank-এর reporting, CIB ইত্যাদি)। ⚠️ নির্দিষ্ট সিস্টেমের নাম/বিস্তারিত নিয়ে আমি নিশ্চিত নই।

---

# Section 8: Data Mining, Data Warehouse, Data Lake ও Analytics

## 8.1 Data Mining ও KDD

**Definition:** _Data Mining is the process of discovering previously unknown, valid patterns and relationships from large datasets._
→ বিপুল ডেটা থেকে **লুকানো pattern/জ্ঞান আবিষ্কার**।

### KDD (Knowledge Discovery in Databases) ধাপ

```text
Selection → Preprocessing (Cleaning) → Transformation → DATA MINING → Interpretation/Evaluation → Knowledge
```

> **Data Mining হলো KDD-এর একটি ধাপ**, পুরো KDD নয়।
> **CRISP-DM** (Business Understanding → Data Understanding → Preparation → Modeling → Evaluation → Deployment) — জনপ্রিয় প্রক্রিয়া মডেল।

### Data Mining Techniques

| Technique                     | কাজ                            | উদাহরণ               |
| ----------------------------- | ------------------------------ | -------------------- |
| **Classification**            | পূর্বনির্ধারিত class-এ ফেলা    | ঋণ ঝুঁকিপূর্ণ/নিরাপদ |
| **Clustering**                | সদৃশ ডেটার গ্রুপ (label ছাড়া) | গ্রাহক segmentation  |
| **Association Rule Mining**   | আইটেমের সম্পর্ক (**Apriori**)  | Market basket        |
| **Regression**                | সংখ্যা predict                 | বিক্রি পূর্বাভাস     |
| **Anomaly/Outlier Detection** | অস্বাভাবিক খোঁজা               | Fraud                |
| **Sequential Pattern**        | ক্রমিক pattern                 | ক্রয়ের ধারা         |
| **Summarization**             | সংক্ষিপ্তকরণ                   |                      |

### Association Rule — Support, Confidence, Lift

```text
Support(A→B)    = (A ও B উভয় আছে এমন লেনদেন) / মোট লেনদেন
Confidence(A→B) = (A ও B উভয়) / (A আছে এমন লেনদেন)
Lift(A→B)       = Confidence(A→B) / Support(B)
```

**🧮 উদাহরণ:** মোট ১০০ লেনদেন; রুটি আছে ৪০টিতে; রুটি+মাখন ২০টিতে; মাখন আছে ৩০টিতে।

- Support = 20/100 = **20%**
- Confidence(রুটি→মাখন) = 20/40 = **50%**
- Lift = 0.50 / 0.30 = **1.67** (>1 মানে ইতিবাচক সম্পর্ক)

## 8.2 Data Warehouse

**Definition (Bill Inmon):** _A Data Warehouse is a **subject-oriented, integrated, time-variant, non-volatile** collection of data in support of management's decision-making process._

| বৈশিষ্ট্য            | অর্থ                                                |
| -------------------- | --------------------------------------------------- |
| **Subject-oriented** | বিষয়ভিত্তিক (বিক্রয়, গ্রাহক)                      |
| **Integrated**       | একাধিক উৎস থেকে একীভূত                              |
| **Time-variant**     | ঐতিহাসিক ডেটা, সময়ের সাথে                          |
| **Non-volatile**     | একবার লোড হলে **সাধারণত পরিবর্তন/মুছে ফেলা হয় না** |

### Inmon বনাম Kimball

|        | **Bill Inmon**                                  | **Ralph Kimball**                            |
| ------ | ----------------------------------------------- | -------------------------------------------- |
| পদ্ধতি | **Top-down** (আগে Enterprise DW, পরে Data Mart) | **Bottom-up** (আগে Data Mart, পরে একত্রীকরণ) |
| মডেল   | Normalized                                      | **Dimensional** (Star schema)                |

### ETL

```text
Extract (উৎস থেকে তোলা) → Transform (পরিষ্কার/রূপান্তর) → Load (DW-তে)
```

- **ETL:** Transform আগে, তারপর Load (প্রচলিত Data Warehouse)।
- **ELT:** আগে **Load**, তারপর Transform (আধুনিক Cloud/Data Lake)।

### OLTP বনাম OLAP

| বিষয়       | **OLTP**                 | **OLAP**                          |
| ----------- | ------------------------ | --------------------------------- |
| উদ্দেশ্য    | দৈনন্দিন **লেনদেন**      | **বিশ্লেষণ ও সিদ্ধান্ত**          |
| ডেটা        | **বর্তমান**, বিস্তারিত   | **ঐতিহাসিক**, সংহত                |
| Query       | সরল, ছোট (INSERT/UPDATE) | **জটিল**, read-heavy              |
| Schema      | Normalized (3NF)         | **Denormalized** (Star/Snowflake) |
| ব্যবহারকারী | কেরানি, ATM, গ্রাহক      | বিশ্লেষক, ম্যানেজার               |
| উদাহরণ      | ব্যাংকের টাকা তোলা/জমা   | মাসিক শাখাভিত্তিক বিশ্লেষণ        |

### OLAP Operations

| Operation          | অর্থ                                      |
| ------------------ | ----------------------------------------- |
| **Roll-up**        | বিস্তারিত থেকে **সংক্ষিপ্ত** (শহর → দেশ)  |
| **Drill-down**     | সংক্ষিপ্ত থেকে **বিস্তারিত** (বছর → মাস)  |
| **Slice**          | একটি dimension-এর **একটি মান** নিয়ে কাটা |
| **Dice**           | **একাধিক dimension** দিয়ে সাব-কিউব       |
| **Pivot (Rotate)** | অক্ষ ঘোরানো                               |

### Star বনাম Snowflake Schema

|         | **Star**                                                    | **Snowflake**                            |
| ------- | ----------------------------------------------------------- | ---------------------------------------- |
| গঠন     | **কেন্দ্রে Fact table** + সরাসরি **Denormalized** Dimension | Dimension **Normalized**, উপ-টেবিলে ভাঙা |
| Query   | **সহজ, দ্রুত** (কম join)                                    | বেশি join, জটিল                          |
| Storage | বেশি redundancy                                             | কম redundancy                            |

```text
Star Schema:
            [Dim: Time]
                 |
[Dim: Branch]--[FACT: Sales]--[Dim: Product]
                 |
            [Dim: Customer]
```

> **Fact table** = পরিমাপযোগ্য মান (বিক্রয় পরিমাণ) + Foreign key; **Dimension table** = বর্ণনামূলক (পণ্য, সময়, শাখা)।
> **Data Mart** = কোনো একক বিভাগের (যেমন বিপণন) জন্য ছোট Data Warehouse।

## 8.3 Data Lake

**Definition:** _A Data Lake is a centralized repository that stores vast amounts of **raw** data in its native format (structured, semi-structured, unstructured) until it is needed._

| বিষয়       | **Data Warehouse**              | **Data Lake**                   |
| ----------- | ------------------------------- | ------------------------------- |
| ডেটা        | **প্রক্রিয়াজাত/Structured**    | **Raw** (সব ধরনের)              |
| Schema      | **Schema-on-Write** (লোডের আগে) | **Schema-on-Read** (পড়ার সময়) |
| ব্যবহারকারী | Business analyst                | **Data Scientist**, Engineer    |
| Storage খরচ | বেশি                            | **কম**                          |
| নমনীয়তা    | কম                              | **বেশি**                        |
| ব্যবহার     | BI/Reporting                    | ML, Advanced Analytics          |
| ঝুঁকি       | —                               | অব্যবস্থাপনায় **"Data Swamp"** |

> **Data Lakehouse** = Lake-এর নমনীয়তা + Warehouse-এর ব্যবস্থাপনা/ACID (যেমন Delta Lake)।
> ⚠️ **Trap:** Data Lake = **Schema-on-Read**; Data Warehouse = **Schema-on-Write**।

## 8.4 Data Analytics-এর ধরন

| Type             | প্রশ্ন                                | উদাহরণ                          |
| ---------------- | ------------------------------------- | ------------------------------- |
| **Descriptive**  | **কী ঘটেছে?** (What happened?)        | গত মাসের মোট বিক্রি/লেনদেন      |
| **Diagnostic**   | **কেন ঘটেছে?** (Why?)                 | বিক্রি কমল কেন?                 |
| **Predictive**   | **কী ঘটবে?** (What will happen?)      | আগামী বছরের ঋণ খেলাপি পূর্বাভাস |
| **Prescriptive** | **কী করা উচিত?** (What should we do?) | মুনাফা সর্বোচ্চ করতে কোন কৌশল   |

> জটিলতা ও মূল্য: **Descriptive → Diagnostic → Predictive → Prescriptive** (ক্রমবর্ধমান)।
> **Real-time Analytics**, **Text analytics**, **Big Data Analytics** — অতিরিক্ত শ্রেণি।

## 8.5 Business Intelligence (BI)

**Definition:** _BI refers to technologies, tools and practices that collect, integrate, analyse and present business data to support better decisions._

- ডেটা → তথ্য → জ্ঞান → **সিদ্ধান্ত**।
- উপাদান: **Data Source → ETL → Data Warehouse → OLAP → Reporting/Dashboard**।
- জনপ্রিয় টুল: **Power BI, Tableau, QlikView, Looker**।
- ফলাফল: **Dashboard, KPI, Report, Scorecard**।

| BI বনাম Data Mining                                               |
| ----------------------------------------------------------------- |
| **BI** = অতীত/বর্তমান **কী ঘটছে** দেখায় (রিপোর্ট, dashboard)     |
| **Data Mining** = **লুকানো pattern** আবিষ্কার ও ভবিষ্যৎ পূর্বাভাস |

---

# Quick Revision ও Memory Tricks (Part 2)

### এক লাইনের পার্থক্য

| তুলনা                   | সংক্ষেপে                                             |
| ----------------------- | ---------------------------------------------------- |
| MQTT vs CoAP            | **Pub-Sub/TCP/Broker** vs **Request-Response/UDP**   |
| Sensor vs Actuator      | **ইনপুট (মাপে)** vs **আউটপুট (ক্রিয়া করে)**         |
| Arduino vs Raspberry Pi | **Microcontroller** vs **Microprocessor SBC**        |
| NameNode vs DataNode    | **Metadata** vs **Data block**                       |
| MapReduce vs Spark      | **Disk** vs **Memory**                               |
| RDBMS vs NoSQL          | **ACID/কঠোর schema** vs **BASE/নমনীয়**              |
| OLTP vs OLAP            | **লেনদেন** vs **বিশ্লেষণ**                           |
| ETL vs ELT              | **আগে Transform** vs **আগে Load**                    |
| Warehouse vs Lake       | **Schema-on-Write** vs **Schema-on-Read**            |
| Star vs Snowflake       | **Denormalized, দ্রুত** vs **Normalized, বেশি join** |
| Roll-up vs Drill-down   | **বিস্তারিত→সংক্ষিপ্ত** vs **সংক্ষিপ্ত→বিস্তারিত**   |

### 🧠 Mnemonics

- **5 Vs = V-V-V-V-V:** **Volume, Velocity, Variety, Veracity, Value**।
- **HDFS = "128 MB, 3 কপি"** (Block 128 MB, Replication 3)।
- **MapReduce = Map → Shuffle → Reduce।**
- **CAP = C-A-P: একসাথে ২টি।**
- **4 Analytics = D-D-P-P** → **Descriptive, Diagnostic, Predictive, Prescriptive** (কী ঘটেছে → কেন → কী ঘটবে → কী করব)।
- **Inmon = "In-Top"** (Top-down); **Kimball = Bottom-up**।
- **Data Warehouse = SINT:** Subject-oriented, Integrated, Non-volatile, Time-variant।

### ⚠️ Top Exam Traps

1. **Secondary NameNode ≠ Backup NameNode।**
2. **MQTT = TCP; CoAP = UDP।**
3. **JSON/XML = Semi-structured।**
4. **Spark-এর নিজস্ব storage নেই।**
5. **Data Mining = KDD-এর একটি ধাপ।**
6. **Data Lake = Schema-on-Read।**
7. **Hive = SQL-like; HBase = NoSQL column store; Sqoop = RDBMS↔Hadoop।**
8. Hadoop-এর default block: **128 MB** (Hadoop 1: 64 MB)।
9. **Kafka Hadoop-এর মূল অংশ নয়।**

---

# Important MCQs — Part 2

> **Difficulty:** Easy = ১–৬ | Medium = ৭–১৪ | Tricky = ১৫–২০
> **Answer বণ্টন:** ক = ৫, খ = ৫, গ = ৫, ঘ = ৫

---

**১. (Easy)** MQTT প্রোটোকল কোন যোগাযোগ মডেলে কাজ করে?
ক) Publish–Subscribe খ) Client–Server (সরাসরি) গ) Peer-to-Peer (কেবল) ঘ) Broadcast-only

✅ **উত্তর: ক) Publish–Subscribe**
📝 Publisher ও Subscriber-এর মাঝে **Broker** থাকে।
❌ খ) HTTP/CoAP-এর মতো request–response মডেল। গ, ঘ) MQTT-এর প্রধান মডেল নয়।

---

**২. (Easy)** HDFS-এ ডিফল্ট Replication Factor কত?
ক) 1 খ) 3 গ) 5 ঘ) 2

✅ **উত্তর: খ) 3**
📝 প্রতিটি block সাধারণত তিনটি DataNode-এ রাখা হয়।
❌ ক, গ, ঘ — ডিফল্ট মান নয়।

---

**৩. (Easy)** নিচের কোনটি Big Data-এর ৫ Vs-এর অন্তর্ভুক্ত নয়?
ক) Volume খ) Veracity গ) Visibility ঘ) Variety

✅ **উত্তর: গ) Visibility**
📝 ৫ Vs = Volume, Velocity, Variety, Veracity, Value।
❌ ক, খ, ঘ — তিনটিই ৫ Vs-এর অংশ।

---

**৪. (Easy)** নিচের কোনটি Document-oriented NoSQL Database?
ক) Redis খ) Neo4j গ) Cassandra ঘ) MongoDB

✅ **উত্তর: ঘ) MongoDB**
📝 JSON/BSON ডকুমেন্ট আকারে ডেটা রাখে।
❌ ক) Key-Value। খ) Graph। গ) Column-family।

---

**৫. (Easy)** JSON ও XML ফাইলের ডেটা কোন শ্রেণির?
ক) Semi-structured খ) Structured গ) Unstructured ঘ) Relational

✅ **উত্তর: ক) Semi-structured**
📝 Tag/key আছে কিন্তু কঠোর টেবিল-schema নেই।
❌ খ) RDBMS table-এর মতো কঠোর নয়। গ) কাঠামো পুরোপুরি অনুপস্থিত নয়। ঘ) ডেটার শ্রেণি নয়, মডেল।

---

**৬. (Easy)** Descriptive Analytics কোন প্রশ্নের উত্তর দেয়?
ক) কী করা উচিত? খ) কী ঘটেছে? গ) কেন ঘটেছে? ঘ) কী ঘটবে?

✅ **উত্তর: খ) কী ঘটেছে?**
📝 অতীত ডেটা সংক্ষেপে উপস্থাপন করে।
❌ ক) Prescriptive। গ) Diagnostic। ঘ) Predictive।

---

**৭. (Medium)** HDFS-এ ফাইলের Metadata (block-এর অবস্থান ইত্যাদি) কোন node সংরক্ষণ করে?
ক) DataNode খ) Secondary NameNode গ) NameNode ঘ) ResourceManager

✅ **উত্তর: গ) NameNode**
📝 NameNode = Master, শুধু Metadata রাখে; আসল ডেটা DataNode-এ।
❌ ক) ডেটা block রাখে। খ) Checkpoint করে। ঘ) YARN-এর সংস্থান ব্যবস্থাপক।

---

**৮. (Medium)** Hadoop-এ Resource Management ও Job Scheduling-এর দায়িত্বে থাকে কোনটি?
ক) HDFS খ) Hive গ) Sqoop ঘ) YARN

✅ **উত্তর: ঘ) YARN**
📝 Yet Another Resource Negotiator — Hadoop 2.x থেকে।
❌ ক) Storage। খ) SQL-like query। গ) RDBMS↔Hadoop ডেটা স্থানান্তর।

---

**৯. (Medium)** Iterative কাজে Spark সাধারণত MapReduce-এর চেয়ে দ্রুত হওয়ার প্রধান কারণ কী?
ক) In-memory প্রসেসিং খ) বেশি replication গ) শুধু ছোট ফাইল ব্যবহার ঘ) RDBMS ব্যবহার

✅ **উত্তর: ক) In-memory প্রসেসিং**
📝 মধ্যবর্তী ফল RAM-এ রাখে, বারবার disk I/O লাগে না।
❌ খ) এতে গতি বাড়ে না। গ) Spark বড় ডেটার জন্য। ঘ) প্রাসঙ্গিক নয়।

---

**১০. (Medium)** Data Lake-এর ডেটা পড়ার সময় কাঠামো নির্ধারণ করা হয়। এই পদ্ধতির নাম কী?
ক) Schema-on-Write খ) Schema-on-Read গ) Normalization ঘ) Indexing

✅ **উত্তর: খ) Schema-on-Read**
📝 Raw ডেটা আগে রাখা হয়, ব্যবহারের সময় schema প্রয়োগ।
❌ ক) Data Warehouse-এর পদ্ধতি। গ, ঘ) ভিন্ন ধারণা।

---

**১১. (Medium)** CoAP প্রোটোকল কোন Transport protocol ব্যবহার করে?
ক) TCP খ) SCTP গ) UDP ঘ) ICMP

✅ **উত্তর: গ) UDP**
📝 সীমিত-ক্ষমতার device-এর জন্য হালকা; ডিফল্ট Port 5683।
❌ ক) MQTT/HTTP TCP ব্যবহার করে। খ, ঘ) সাধারণ নয়।

---

**১২. (Medium)** OLAP-এ শহরভিত্তিক বিক্রয় থেকে দেশভিত্তিক বিক্রয়ে যাওয়ার ক্রিয়াকে কী বলে?
ক) Drill-down খ) Slice গ) Dice ঘ) Roll-up

✅ **উত্তর: ঘ) Roll-up**
📝 বিস্তারিত স্তর থেকে সংক্ষিপ্ত/উচ্চতর স্তরে সংহত করা।
❌ ক) উল্টো (সংক্ষিপ্ত→বিস্তারিত)। খ) একটি dimension-এর একটি মান বাছাই। গ) একাধিক dimension দিয়ে সাব-কিউব।

---

**১৩. (Medium)** Star Schema সম্পর্কে সঠিক বিবৃতি কোনটি?
ক) কেন্দ্রে একটি Fact table এবং তার চারপাশে Denormalized Dimension table খ) কেন্দ্রে Dimension table, চারপাশে Fact গ) সব table-ই Normalized ও বহু-স্তরযুক্ত ঘ) শুধু একটি টেবিল থাকে

✅ **উত্তর: ক)**
📝 কম join, দ্রুত query — Data Warehouse-এ জনপ্রিয়।
❌ খ) উল্টো। গ) এটি Snowflake-এর বৈশিষ্ট্য। ঘ) ভুল।

---

**১৪. (Medium)** IoT-এর ৩-স্তর স্থাপত্যে সেন্সর কোন স্তরের অন্তর্ভুক্ত?
ক) Application খ) Perception গ) Network ঘ) Business

✅ **উত্তর: খ) Perception**
📝 Sensing layer ভৌত জগৎ থেকে ডেটা সংগ্রহ করে।
❌ ক) ব্যবহারকারী সেবা। গ) ডেটা পরিবহন। ঘ) ৫-স্তর মডেলের ব্যবসায়িক স্তর।

---

**১৫. (Tricky)** Hadoop-এর Secondary NameNode সম্পর্কে সঠিক কোনটি?
ক) NameNode ব্যর্থ হলে স্বয়ংক্রিয়ভাবে তার জায়গা নেয় খ) DataNode-এর ডেটার দ্বিতীয় কপি রাখে গ) মূলত checkpointing-এ সাহায্য করে (edit log + fsimage মার্জ) ঘ) NameNode-এর অনুলিপি (hot standby)

✅ **উত্তর: গ)**
📝 নাম বিভ্রান্তিকর — এটি **backup/hot standby নয়**।
❌ ক, ঘ) এগুলো Standby NameNode (HA)-এর বৈশিষ্ট্য। খ) DataNode-এর কাজ।

---

**১৬. (Tricky)** CAP Theorem অনুযায়ী, নেটওয়ার্ক Partition ঘটলে একটি বিতরিত সিস্টেমকে সাধারণত কোন দুটির মধ্যে বেছে নিতে হয়?
ক) Consistency ও Partition tolerance খ) Availability ও Partition tolerance গ) Atomicity ও Durability ঘ) Consistency ও Availability

✅ **উত্তর: ঘ) Consistency ও Availability**
📝 Partition অনিবার্য ধরে নিলে C ও A একসাথে দেওয়া যায় না।
❌ ক, খ) P ইতিমধ্যে ধরে নেওয়া — বাছাইয়ের বিষয় নয়। গ) ACID-এর অংশ, CAP-এর নয়।

---

**১৭. (Tricky)** ১০০টি লেনদেনের মধ্যে ৪০টিতে রুটি, ২০টিতে রুটি ও মাখন উভয়ই আছে। রুটি → মাখন নিয়মের Confidence কত?
ক) 50% খ) 20% গ) 40% ঘ) 200%

✅ **উত্তর: ক) 50%**
📝 Confidence = (রুটি+মাখন) / (রুটি) = 20/40 = 0.5।
❌ খ) এটি **Support** (20/100)। গ) রুটির নিজস্ব support। ঘ) অসম্ভব (>100%)।

---

**১৮. (Tricky)** ELT পদ্ধতিতে Transformation কখন ঘটে?
ক) Source-এ থাকাকালীন খ) লক্ষ্য সিস্টেমে ডেটা Load করার পরে গ) ডেটা Extract করার আগে ঘ) কখনোই ঘটে না

✅ **উত্তর: খ) Load করার পরে**
📝 ELT = Extract → **Load** → Transform (Cloud/Data Lake-এ জনপ্রিয়)।
❌ ক, গ) এতে ETL-এর মতো আগে-রূপান্তর নেই। ঘ) Transformation আছে, শুধু ক্রম ভিন্ন।

---

**১৯. (Tricky)** নিচের কোন জোড়াটি **ভুলভাবে** মেলানো হয়েছে?
ক) Redis – Key-Value খ) Neo4j – Graph গ) HBase – Document ঘ) Cassandra – Column-family

✅ **উত্তর: গ) HBase – Document**
📝 HBase হলো **Column-oriented** NoSQL (Google Bigtable-ভিত্তিক)।
❌ ক, খ, ঘ — সঠিক জোড়া।

---

**২০. (Tricky)** "মুনাফা সর্বোচ্চ করতে কোন কৌশল নেওয়া উচিত?" — এই প্রশ্ন কোন Analytics-এর অন্তর্ভুক্ত?
ক) Descriptive খ) Diagnostic গ) Predictive ঘ) Prescriptive

✅ **উত্তর: ঘ) Prescriptive**
📝 "কী করা উচিত" (সুপারিশ/সিদ্ধান্ত) — Prescriptive।
❌ ক) কী ঘটেছে। খ) কেন। গ) কী ঘটবে (ভবিষ্যদ্বাণী) — সুপারিশ নয়।

---

> ✅ **Part 2 সমাপ্ত।** পরবর্তী: `emerging-technologies-big-data-notes-part3.md` (Blockchain, 5G/6G, Edge/Fog, AR/VR/MR, Quantum, Green Computing, Digital/Smart Bangladesh)
