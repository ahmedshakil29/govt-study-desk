# ch05-DataCom & Net.- Part 1

# 📘 Data Communication and Networking — Part 1

### Physical Layer Fundamentals (Subtopic 1–5)

**Bangladesh Bank Assistant Director (ICT) | Preliminary MCQ Focus**

> **এই Part-এ যা আছে:** Section 1 (Data Communication Basics) → Section 2 (Performance Metrics) → Section 3 (Transmission Media) → Section 4 (Multiplexing & Switching) → Section 5 (Error Detection & Correction) → Exam Traps → Quick Revision → **20টি MCQ**
>
> **Source:** নিজের জ্ঞান। যেখানে বইভেদে মতভেদ আছে সেখানে ⚠️ দেওয়া হয়েছে।
>
> ⚠️ **Negative marking: প্রতি ভুলে −0.25।** নিশ্চিত না হলে আন্দাজে উত্তর না দিয়ে elimination করুন।

---

# Section 1: Data Communication Basics

## 1.1 Topic Introduction

**Data Communication** হলো দুই বা ততোধিক device-এর মধ্যে কোনো **transmission medium** ব্যবহার করে data আদান-প্রদানের প্রক্রিয়া।

> **Definition:** _Data communication is the exchange of data between two devices via some form of transmission medium such as a wire cable or wireless link._

বাংলায়: পাঠানো data যেন **সঠিক জায়গায় (Delivery), নির্ভুলভাবে (Accuracy), সময়মতো (Timeliness)** এবং **সমান ব্যবধানে (Jitter কম)** পৌঁছায় — এই চারটি হলো data communication-এর **মৌলিক বৈশিষ্ট্য**।

| বৈশিষ্ট্য      | অর্থ                                                    |
| -------------- | ------------------------------------------------------- |
| **Delivery**   | Data সঠিক গন্তব্যেই পৌঁছাতে হবে                         |
| **Accuracy**   | Data পরিবর্তন/নষ্ট না হয়ে পৌঁছাতে হবে                  |
| **Timeliness** | সময়মতো পৌঁছাতে হবে (real-time audio/video-তে জরুরি)    |
| **Jitter**     | Packet পৌঁছানোর সময়ের অসম ব্যবধান (variation in delay) |

## 1.2 Five Components of Data Communication

```mermaid
flowchart LR
    S["Sender<br/>(Source)"] -- "Message" --> M{{"Transmission<br/>Medium"}} --> R["Receiver<br/>(Destination)"]
    P["Protocol<br/>(নিয়মের সেট)"] -.-> S
    P -.-> R
```

| #   | Component               | ব্যাখ্যা                          | উদাহরণ                            |
| --- | ----------------------- | --------------------------------- | --------------------------------- |
| 1   | **Sender**              | Data পাঠায়                       | Computer, phone, workstation      |
| 2   | **Receiver**            | Data গ্রহণ করে                    | Computer, printer, server         |
| 3   | **Message**             | যে তথ্য পাঠানো হয়                | Text, number, image, audio, video |
| 4   | **Transmission Medium** | যে physical পথ দিয়ে message যায় | Twisted pair, fiber, radio wave   |
| 5   | **Protocol**            | Communication-এর নিয়মকানুন       | TCP/IP, HTTP                      |

> **Protocol না থাকলে** দুই device সংযুক্ত থাকলেও পরস্পরকে বুঝতে পারবে না (যেমন একজন বাংলায়, আরেকজন জাপানি ভাষায় কথা বলছে)।
>
> **Protocol-এর তিনটি মূল উপাদান:** **Syntax** (data-র গঠন/format), **Semantics** (প্রতিটি অংশের অর্থ), **Timing** (কখন ও কত দ্রুত পাঠানো হবে)।

## 1.3 Transmission Modes (Direction of Data Flow)

| Mode            | দিক                                        | বাস্তব উদাহরণ                                          | বৈশিষ্ট্য                                    |
| --------------- | ------------------------------------------ | ------------------------------------------------------ | -------------------------------------------- |
| **Simplex**     | শুধু **এক দিকে**, সবসময়                   | Keyboard → Computer, Monitor, TV/Radio broadcast, CCTV | পুরো channel capacity এক দিকে ব্যবহৃত হয়    |
| **Half-duplex** | **দুই দিকে, কিন্তু একসাথে নয়** (পালা করে) | Walkie-talkie, CB radio, Hub-based Ethernet            | পুরো capacity একবারে একদিকে                  |
| **Full-duplex** | **দুই দিকে একই সময়ে**                     | Telephone, Mobile phone, Switch-based Ethernet         | Capacity দুই দিকে ভাগ হয় (বা আলাদা দুটি পথ) |

```
Simplex       :  A ─────────────▶ B
Half-duplex   :  A ◀────────────▶ B   (একবারে একদিকে)
Full-duplex   :  A ◀═══════════▶ B   (একই সময়ে দুই দিকে)
```

### 🚨 Exam Traps

- Walkie-talkie = **Half-duplex** (Telephone নয়)।
- **Hub** → half-duplex (CSMA/CD লাগে)। **Switch** → full-duplex সম্ভব (collision নেই)।
- Simplex-এ receiver **কখনো** sender-কে feedback পাঠাতে পারে না।
- "Television broadcast" = Simplex; কিন্তু "Video call" = Full-duplex।

## 1.4 Analog vs Digital — Data ও Signal

> **Data** হলো তথ্য; **Signal** হলো সেই তথ্য বহনকারী electromagnetic তরঙ্গ। দুটিই analog বা digital হতে পারে।

| বিষয়           | **Analog**                                 | **Digital**                                    |
| --------------- | ------------------------------------------ | ---------------------------------------------- |
| মান (value)     | **Continuous** (অসংখ্য মান)                | **Discrete** (সীমিত মান, সাধারণত 0 ও 1)        |
| তরঙ্গরূপ        | Sine wave (মসৃণ)                           | Square wave (ধাপযুক্ত)                         |
| Noise-এর প্রভাব | বেশি; noise মেশানো বাদ দেওয়া কঠিন         | কম; **regenerate** করা যায়                    |
| Bandwidth       | সাধারণত কম লাগে                            | বেশি লাগে                                      |
| Attenuation     | Amplifier লাগে (noise-সহ বাড়ায়)          | Repeater লাগে (পরিষ্কার সিগন্যাল পুনর্গঠন করে) |
| উদাহরণ          | Human voice, AM/FM radio, পুরোনো telephone | Computer data, CD/DVD, Ethernet signal         |
| পরিমাপ          | **Hz** (bandwidth)                         | **bps** (data rate)                            |

### Signal-এর তিনটি বৈশিষ্ট্য (Sine wave)

| বৈশিষ্ট্য         | অর্থ                                          | একক           |
| ----------------- | --------------------------------------------- | ------------- |
| **Amplitude**     | তরঙ্গের সর্বোচ্চ উচ্চতা (শক্তি/ voltage)      | Volt          |
| **Frequency (f)** | প্রতি সেকেন্ডে চক্র (cycle) সংখ্যা            | **Hz**        |
| **Phase**         | সময়ের শুরুর বিন্দুর সাপেক্ষে তরঙ্গের অবস্থান | Degree/Radian |

```
Period  T = 1 / f          Frequency  f = 1 / T
উদাহরণ: T = 0.01 s  ⇒  f = 100 Hz
```

- **Periodic signal:** নির্দিষ্ট সময় পরপর নিজেকে পুনরাবৃত্তি করে। **Aperiodic:** পুনরাবৃত্তি করে না।
- **Frequency** খুব দ্রুত পরিবর্তন বোঝায়। যদি signal **তাৎক্ষণিক** (zero time) বদলায় → frequency = **অসীম (∞)**। যদি একেবারেই না বদলায় (DC) → frequency = **0**।
- **Time-domain** plot: amplitude বনাম সময়। **Frequency-domain** plot: amplitude বনাম frequency।
- **Composite signal:** একাধিক sine wave-এর যোগফল। **Bandwidth = f_max − f_min**।

```
উদাহরণ: composite signal-এর frequency 1000 Hz থেকে 5000 Hz
Bandwidth = 5000 − 1000 = 4000 Hz = 4 kHz
```

## 1.5 Data ও Signal-এর রূপান্তর (Conversion)

| Data → Signal         | পদ্ধতি                                     | উদাহরণ                                                             |
| --------------------- | ------------------------------------------ | ------------------------------------------------------------------ |
| **Digital → Digital** | **Line coding**                            | NRZ-L, NRZ-I, RZ, **Manchester**, **Differential Manchester**, AMI |
| **Analog → Digital**  | **Sampling** (PCM — Pulse Code Modulation) | Voice digitization                                                 |
| **Digital → Analog**  | **Digital modulation** (Keying)            | **ASK, FSK, PSK, QAM**                                             |
| **Analog → Analog**   | **Analog modulation**                      | **AM, FM, PM**                                                     |

### Digital → Analog (Modem যা করে)

| Technique                                 | কী পরিবর্তন করে                                                  |
| ----------------------------------------- | ---------------------------------------------------------------- |
| **ASK** (Amplitude Shift Keying)          | Amplitude                                                        |
| **FSK** (Frequency Shift Keying)          | Frequency                                                        |
| **PSK** (Phase Shift Keying)              | Phase                                                            |
| **QAM** (Quadrature Amplitude Modulation) | **Amplitude + Phase** একসাথে (Wi-Fi, cable modem-এ বহুল ব্যবহৃত) |

> **Modem = Modulator + Demodulator।**

### Analog → Analog

| Technique | কী পরিবর্তন করে      | উদাহরণ   |
| --------- | -------------------- | -------- |
| **AM**    | Carrier-এর amplitude | AM radio |
| **FM**    | Carrier-এর frequency | FM radio |
| **PM**    | Carrier-এর phase     | —        |

### PCM (Analog → Digital) — তিন ধাপ

1. **Sampling** — নির্দিষ্ট সময় পরপর signal-এর মান মাপা।
2. **Quantization** — মানকে নির্দিষ্ট level-এ রূপান্তর।
3. **Encoding** — প্রতিটি level-কে binary code-এ রূপান্তর।

> **Nyquist Sampling Theorem:** Sampling rate ≥ **2 × f_max** হতে হবে।

```
উদাহরণ (Telephone voice):
f_max = 4000 Hz  ⇒  Sampling rate = 2 × 4000 = 8000 samples/s
প্রতি sample 8 bit  ⇒  Bit rate = 8000 × 8 = 64,000 bps = 64 kbps  (এটিই DS0)
```

### Line Coding — সংক্ষিপ্ত তথ্য (MCQ-তে আসে)

| Scheme                      | মূল বৈশিষ্ট্য                                                                                        |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **NRZ-L**                   | Bit-এর মান অনুযায়ী voltage level (যেমন 0 = +V, 1 = −V); লম্বা 0/1 sequence-এ synchronization সমস্যা |
| **NRZ-I**                   | **1** এলে level **inverts**, 0 এলে একই থাকে                                                          |
| **RZ**                      | Bit-এর মাঝখানে zero-তে ফিরে যায় (বেশি bandwidth)                                                    |
| **Manchester**              | Bit-এর **মাঝখানে transition** (self-clocking); **10 Mbps Ethernet (IEEE 802.3)**                     |
| **Differential Manchester** | মাঝখানে সবসময় transition + bit-এর শুরুতে transition থাকলে 0; **Token Ring (IEEE 802.5)**            |
| **AMI** (Bipolar)           | 0 = zero voltage; 1 = পর্যায়ক্রমে +V ও −V                                                           |

- **100BASE-TX** = **4B/5B + MLT-3** encoding। (বিস্তারিত মুখস্থ না করলেও চলে, শুধু নামটি মনে রাখুন।)
- Manchester-এ **signal rate = data rate-এর প্রায় দ্বিগুণ** (প্রতি bit-এ দুটি signal element), তাই bandwidth বেশি লাগে।

## 1.6 Serial vs Parallel; Synchronous vs Asynchronous

| বিষয়            | **Parallel**                                        | **Serial**                  |
| ---------------- | --------------------------------------------------- | --------------------------- |
| Bit পাঠানো       | একসাথে **n bit n লাইনে**                            | **এক লাইনে একটি একটি করে**  |
| গতি (কম দূরত্বে) | বেশি                                                | কম                          |
| খরচ              | বেশি (বেশি তার)                                     | কম                          |
| দূরত্ব           | **কম দূরত্বে** (skew ও crosstalk-এর সমস্যা)         | **দূরের জন্য উপযোগী**       |
| উদাহরণ           | Computer-এর internal bus, পুরোনো printer port (LPT) | USB, RS-232, Ethernet, SATA |

| বিষয়    | **Asynchronous**                                                     | **Synchronous**                          |
| -------- | -------------------------------------------------------------------- | ---------------------------------------- |
| Timing   | প্রতিটি byte-এর আগে **Start bit (0)** ও পরে **Stop bit (1, বা 2টি)** | Start/Stop bit নেই; **Clock** দিয়ে sync |
| Gap      | Byte-এর মাঝে gap থাকতে পারে                                          | Data continuous stream-এ যায়            |
| Overhead | **বেশি** (প্রতি byte-এ অতিরিক্ত bit)                                 | কম                                       |
| গতি      | তুলনামূলক ধীর                                                        | **দ্রুত**                                |
| উদাহরণ   | Keyboard, পুরোনো serial terminal                                     | LAN, WAN link, high-speed data transfer  |

> 🚨 **Trap:** Asynchronous-এ **byte-level**-এ asynchronous, কিন্তু প্রতিটি **byte-এর ভেতরে bit-level**-এ receiver ও sender-এর timing synchronized থাকতে হয়।
>
> **Isochronous:** সময়-সংবেদনশীল data (real-time audio/video) নির্দিষ্ট ব্যবধানে পাঠানোর ব্যবস্থা।

---

# Section 2: Performance Metrics

## 2.1 Bandwidth

**Bandwidth** শব্দটির দুটি অর্থ — **MCQ-তে context দেখে বুঝতে হবে:**

| Context                         | সংজ্ঞা                                                                              | একক     |
| ------------------------------- | ----------------------------------------------------------------------------------- | ------- |
| **Bandwidth in Hertz** (analog) | একটি signal/channel-এ সর্বোচ্চ ও সর্বনিম্ন frequency-র পার্থক্য (**f_max − f_min**) | **Hz**  |
| **Bandwidth in bps** (digital)  | একটি channel বা link-এ প্রতি সেকেন্ডে **সর্বোচ্চ** কতটি bit পাঠানো যায়             | **bps** |

> দুটির সম্পর্ক: Hz-bandwidth বাড়লে bps-capacity বাড়ে (Nyquist/Shannon-এর মাধ্যমে)।

## 2.2 Throughput

> **Throughput** = বাস্তবে প্রতি সেকেন্ডে **সফলভাবে** যতটুকু data গন্তব্যে পৌঁছায়।

```
Throughput ≤ Bandwidth     (সবসময়)
```

- Bandwidth = রাস্তার **সর্বোচ্চ ক্ষমতা**; Throughput = আসলে **কত গাড়ি পার হলো**।
- Congestion, error, retransmission, protocol overhead — এগুলোর কারণে throughput কমে যায়।
- **Goodput** = শুধু **ব্যবহারযোগ্য application data** (header/retransmission বাদে)।

```
উদাহরণ: 10 Mbps-এর link দিয়ে 1 মিনিটে 12,000 frame (প্রতিটি 10,000 bit) গেল
Throughput = (12,000 × 10,000) / 60 = 2,000,000 bps = 2 Mbps
```

## 2.3 Latency (Delay)

**Latency** = একটি message-এর সম্পূর্ণ source থেকে destination-এ পৌঁছাতে মোট সময়।

```
Latency = Propagation time + Transmission time + Queuing time + Processing delay
```

| উপাদান                | সূত্র                                          | নির্ভর করে                  |
| --------------------- | ---------------------------------------------- | --------------------------- |
| **Propagation time**  | **দূরত্ব ÷ Propagation speed**                 | Medium ও দূরত্ব             |
| **Transmission time** | **Message size ÷ Bandwidth**                   | Message-এর আকার ও bandwidth |
| **Queuing time**      | Router/device-এ অপেক্ষার সময়                  | Network load/congestion     |
| **Processing delay**  | Header পরীক্ষা, routing সিদ্ধান্ত নেওয়ার সময় | Device-এর গতি               |

> **Propagation speed:** Free space-এ ≈ **3 × 10⁸ m/s**; Cable/fiber-এ ≈ **2 × 10⁸ m/s** (প্রায় 2/3 গুণ)।

### ✏️ Step-by-Step Example

**প্রশ্ন:** 2.5 KB message, bandwidth = 1 Gbps, দূরত্ব = 12,000 km, propagation speed = 2.4 × 10⁸ m/s। Propagation ও transmission time কত?

```
Propagation time = 12,000,000 m / (2.4 × 10⁸ m/s) = 0.05 s = 50 ms
Transmission time = (2500 × 8 bit) / 10⁹ bps = 20,000 / 10⁹ = 0.00002 s = 20 µs
```

> 👉 লম্বা দূরত্বে **propagation time প্রাধান্য পায়**; বড় file ও ধীর link-এ **transmission time প্রাধান্য পায়**।

### Bandwidth-Delay Product (BDP)

```
BDP = Bandwidth (bps) × Delay (s)      →  link-এ একসাথে "ভাসমান" সর্বোচ্চ bit-এর সংখ্যা
উদাহরণ: 1 Mbps × 5 ms = 1,000,000 × 0.005 = 5,000 bit
```

> একে link-কে একটি **পাইপ** ধরলে: পাইপের **প্রস্থ = bandwidth**, **দৈর্ঘ্য = delay**, **আয়তন = BDP**।

## 2.4 Jitter

**Jitter** = packet-গুলোর delay-এর **অসম ব্যবধান**। VoIP/video streaming-এ jitter বেশি হলে মান খারাপ হয়। Latency কম হলেও jitter বেশি থাকতে পারে।

## 2.5 Baud Rate vs Bit Rate

| বিষয়   | **Bit Rate**                                          | **Baud Rate (Signal Rate)**                          |
| ------- | ----------------------------------------------------- | ---------------------------------------------------- |
| সংজ্ঞা  | প্রতি সেকেন্ডে **bit**-এর সংখ্যা                      | প্রতি সেকেন্ডে **signal element (symbol)**-এর সংখ্যা |
| একক     | **bps**                                               | **baud**                                             |
| সম্পর্ক | Bit rate = Baud × (প্রতি signal element-এ bit সংখ্যা) | Baud ≤ Bit rate                                      |

```
প্রতি signal element-এ bit সংখ্যা (n) = log₂ L       (L = signal level সংখ্যা)
Bit rate = Baud rate × log₂ L
```

| Level (L)   | প্রতি element-এ bit | 1000 baud-এ bit rate |
| ----------- | ------------------- | -------------------- |
| 2           | 1                   | 1000 bps             |
| 4           | 2                   | 2000 bps             |
| 8           | 3                   | 3000 bps             |
| 16 (16-QAM) | 4                   | 4000 bps             |

> 🚨 **Trap:** Level = 2 (binary) হলে **Baud rate = Bit rate**। বেশি level হলে baud rate **কম** হয় (একই bit rate-এর জন্য) — তাই modem-এ multi-level ব্যবহার করে কম bandwidth-এ বেশি data পাঠানো হয়।

## 2.6 Nyquist ও Shannon Capacity

### Nyquist Formula — **Noiseless** channel

```
Bit Rate (Max) = 2 × B × log₂ L
   B = Bandwidth (Hz),  L = Signal level সংখ্যা
```

**উদাহরণ 1:** B = 3000 Hz, L = 2 ⇒ 2 × 3000 × log₂2 = **6000 bps**
**উদাহরণ 2:** একই channel, L = 4 ⇒ 2 × 3000 × 2 = **12,000 bps**

> Level বাড়ালে bit rate বাড়ে — কিন্তু receiver-এর পক্ষে অসংখ্য level আলাদা করা কঠিন (noise-এর কারণে)। তাই Nyquist শুধু **তাত্ত্বিক সর্বোচ্চ (ideal)**।

### Shannon Formula — **Noisy** channel

```
Capacity (C) = B × log₂(1 + SNR)
   SNR = Signal-to-Noise Ratio (অনুপাত, dB নয়)
```

**dB থেকে SNR রূপান্তর:**

```
SNR(dB) = 10 × log₁₀(SNR)        ⇒   SNR = 10^(SNR(dB)/10)
```

**উদাহরণ 1 (dB দেওয়া):** B = 3000 Hz, SNR = 35 dB

```
SNR = 10^(35/10) = 10^3.5 ≈ 3162
C = 3000 × log₂(1 + 3162) = 3000 × log₂(3163) ≈ 3000 × 11.63 ≈ 34,880 bps ≈ 34.9 kbps
```

**উদাহরণ 2:** B = 1 MHz, SNR = 63

```
C = 10⁶ × log₂(1 + 63) = 10⁶ × log₂ 64 = 10⁶ × 6 = 6 Mbps
```

**উদাহরণ 3 (Shannon + Nyquist একসাথে):** উপরের channel-এ 6 Mbps কয়টি signal level দিয়ে পাঠানো যায়?

```
6,000,000 = 2 × 10⁶ × log₂ L   ⇒  log₂ L = 3  ⇒  L = 8 level
```

**নিয়ম:** Shannon দেয় **সর্বোচ্চ সীমা** (কত পর্যন্ত যেতে পারবে); Nyquist দেয় **কতগুলো level লাগবে** — বাস্তবে এই দুটির **ছোটটি** প্রযোজ্য।

### 🚨 Nyquist vs Shannon — তুলনা

| বিষয়        | **Nyquist**                  | **Shannon**          |
| ------------ | ---------------------------- | -------------------- |
| Channel      | **Noiseless** (আদর্শ)        | **Noisy** (বাস্তব)   |
| Formula      | 2·B·log₂L                    | B·log₂(1+SNR)        |
| নির্ভর করে   | Bandwidth ও signal **level** | Bandwidth ও **SNR**  |
| Level সংখ্যা | প্রয়োজন                     | **প্রয়োজন নেই**     |
| ফলাফল        | Max bit rate (theoretical)   | Max channel capacity |

> 🚨 **Trap (SNR = 0 dB):** SNR = 0 dB মানে **SNR = 1** (signal power = noise power), capacity **শূন্য নয়!** C = B × log₂(1+1) = **B bps**।
>
> **Trap (3 dB):** প্রতি **+3 dB ≈ power দ্বিগুণ**; **−3 dB ≈ power অর্ধেক**।
>
> **Attenuation-এর dB:** `dB = 10 × log₁₀(P₂ / P₁)`। উদাহরণ: P₂ = P₁/2 ⇒ 10 × log₁₀(0.5) ≈ **−3 dB**।

---

# Section 3: Transmission Media

## 3.1 Classification

```mermaid
flowchart TD
    A[Transmission Media] --> B["Guided (Wired)"]
    A --> C["Unguided (Wireless)"]
    B --> B1[Twisted Pair<br/>UTP / STP]
    B --> B2[Coaxial Cable]
    B --> B3[Optical Fiber<br/>SMF / MMF]
    C --> C1[Radio Waves]
    C --> C2[Microwaves<br/>Terrestrial / Satellite]
    C --> C3[Infrared]
```

## 3.2 Twisted Pair Cable

- দুটি তামার তার একে অপরের সাথে **পেঁচানো (twisted)** থাকে, যাতে **crosstalk ও EMI কমে**।
- **UTP** (Unshielded Twisted Pair): shield নেই — সস্তা, সবচেয়ে প্রচলিত।
- **STP** (Shielded Twisted Pair): প্রতি pair বা সম্পূর্ণ cable-এ metal shield — EMI কম, কিন্তু দামি ও মোটা।
- Connector: **RJ-45** (8P8C) Ethernet-এর জন্য; **RJ-11** টেলিফোনের জন্য।
- **সর্বোচ্চ segment দৈর্ঘ্য: 100 m** (Ethernet-এ)।
- **Straight-through:** ভিন্ন ধরনের device (PC ↔ Switch); **Crossover:** একই ধরনের device (PC ↔ PC, Switch ↔ Switch)। আধুনিক device-এ **Auto MDI-X** থাকায় প্রায় যেকোনো cable চলে।
- Wiring standard: **T568A / T568B**।

### UTP Categories — 🔥 সবচেয়ে বেশি আসে

| Category   | সর্বোচ্চ গতি                            | Frequency | মন্তব্য                                        |
| ---------- | --------------------------------------- | --------- | ---------------------------------------------- |
| **Cat 3**  | 10 Mbps                                 | 16 MHz    | 10BASE-T, পুরোনো telephone                     |
| **Cat 5**  | 100 Mbps                                | 100 MHz   | 100BASE-TX (Fast Ethernet)                     |
| **Cat 5e** | **1 Gbps**                              | 100 MHz   | 1000BASE-T; crosstalk spec উন্নত               |
| **Cat 6**  | 1 Gbps (10 Gbps **শুধু ~55 m পর্যন্ত**) | 250 MHz   | ⚠️ নিচের note দেখুন                            |
| **Cat 6a** | **10 Gbps (পূর্ণ 100 m)**               | 500 MHz   | 10GBASE-T                                      |
| **Cat 7**  | 10 Gbps                                 | 600 MHz   | সম্পূর্ণ shielded (S/FTP); ⚠️ ISO/IEC standard |
| **Cat 8**  | 25/40 Gbps (~30 m)                      | 2000 MHz  | Data centre                                    |

> ⚠️ **মতভেদ:** অনেক বইয়ে "Cat 6 = 10 Gbps" লেখা থাকে। সঠিক তথ্য: Cat 6 **10 Gbps সমর্থন করে কিন্তু শুধু প্রায় 55 m পর্যন্ত**; পূর্ণ 100 m-এ 10 Gbps পেতে **Cat 6a** দরকার। প্রশ্নে "100 m-এ 10 Gbps" থাকলে → **Cat 6a**। শুধু "10 Gbps" থাকলে এবং Cat 6a অপশনে না থাকলে Cat 6 বেছে নিন।
>
> ⚠️ **Cat 7:** ISO/IEC 11801 (Class F) standard; TIA/EIA-এর স্বীকৃত category নয়।

## 3.3 Coaxial Cable

**গঠন (ভেতর থেকে বাইরে):** Central **copper core** → **Insulator** → **Metallic shield (braided)** → **Plastic jacket**।

| Type           | Impedance | ব্যবহার                       |
| -------------- | --------- | ----------------------------- |
| **RG-58**      | **50 Ω**  | Thin Ethernet (**10BASE2**)   |
| **RG-8/RG-11** | **50 Ω**  | Thick Ethernet (**10BASE5**)  |
| **RG-59/RG-6** | **75 Ω**  | **Cable TV**, CCTV, broadband |

| Standard    | নাম      | সর্বোচ্চ segment | মন্তব্য                     |
| ----------- | -------- | ---------------- | --------------------------- |
| **10BASE2** | Thinnet  | **185 m**        | BNC connector, bus topology |
| **10BASE5** | Thicknet | **500 m**        | AUI/vampire tap             |

> ⚠️ **মতভেদ:** 10BASE2-এর নামের "2" দেখে অনেকে **200 m** ভাবেন; নামটি শুধু **প্রায় 200 m (rounded)**। প্রকৃত standard মান **185 m**। MCQ-তে 185 m থাকলে সেটিই বাছুন।
>
> **BNC (Bayonet Neill–Concelman)** connector coaxial-এর জন্য। **10BASE-T-তে "T" = Twisted pair; "F" = Fiber**।

- **সুবিধা:** Twisted pair-এর চেয়ে বেশি bandwidth ও দূরত্ব, ভালো shielding।
- **অসুবিধা:** মোটা, ভারী, bus topology-তে এক জায়গা কাটলে পুরো network বন্ধ; আধুনিক LAN-এ প্রায় বিলুপ্ত।

## 3.4 Optical Fiber

**Principle:** **Total Internal Reflection** — আলো core-এর ভেতর দিয়ে বারবার প্রতিফলিত হয়ে এগোয় (core-এর refractive index > cladding-এর)।

**গঠন:** **Core** (আলো যায়) → **Cladding** (প্রতিফলন ঘটায়) → **Buffer/Jacket** (সুরক্ষা)।

| বিষয়        | **Single-Mode Fiber (SMF)**              | **Multi-Mode Fiber (MMF)**       |
| ------------ | ---------------------------------------- | -------------------------------- |
| Core ব্যাস   | **~8–10 µm** (খুব সরু)                   | **50 / 62.5 µm** (মোটা)          |
| আলোর পথ      | একটি মাত্র (mode)                        | একাধিক (mode)                    |
| Light source | **Laser**                                | **LED / VCSEL**                  |
| তরঙ্গদৈর্ঘ্য | **1310 nm, 1550 nm**                     | **850 nm, 1300 nm**              |
| দূরত্ব       | **অনেক বেশি** (দশ থেকে শত km)            | কম (কয়েকশ m থেকে ~2 km)         |
| Dispersion   | কম                                       | বেশি (modal dispersion)          |
| খরচ          | বেশি                                     | কম                               |
| ব্যবহার      | Long-haul, submarine cable, ISP backbone | Campus/Building LAN, data centre |

- **সুবিধা:** অত্যন্ত বেশি bandwidth, **EMI-মুক্ত**, কম attenuation, নিরাপদ (tap করা কঠিন), হালকা।
- **অসুবিধা:** দামি, ভঙ্গুর, splicing/installation কঠিন, **এক-মুখী (unidirectional) — দুই দিকে data যেতে দুটি fiber লাগে**।
- **Connector:** **SC, LC, ST, FC**।

| Fiber Standard | Medium | প্রায় দূরত্ব |
| -------------- | ------ | ------------- |
| 100BASE-FX     | MMF    | 2 km          |
| 1000BASE-SX    | MMF    | ~550 m        |
| 1000BASE-LX    | SMF    | ~5 km         |
| 10GBASE-SR     | MMF    | ~300 m        |
| 10GBASE-LR     | SMF    | ~10 km        |
| 10GBASE-ER     | SMF    | ~40 km        |

> দূরত্বগুলো আনুমানিক (fiber grade-ভেদে ভিন্ন হয়); MCQ-তে মূলত **SMF = long, MMF = short** মনে রাখাই যথেষ্ট।

## 3.5 Ethernet Cable Standards — সারসংক্ষেপ

| Standard       | গতি      | Medium               | Max length |
| -------------- | -------- | -------------------- | ---------- |
| **10BASE5**    | 10 Mbps  | Thick coax           | 500 m      |
| **10BASE2**    | 10 Mbps  | Thin coax            | 185 m      |
| **10BASE-T**   | 10 Mbps  | Cat 3+ UTP           | 100 m      |
| **100BASE-TX** | 100 Mbps | Cat 5 UTP (2 pair)   | 100 m      |
| **100BASE-FX** | 100 Mbps | MMF                  | 2 km       |
| **1000BASE-T** | 1 Gbps   | Cat 5e+ UTP (4 pair) | 100 m      |
| **10GBASE-T**  | 10 Gbps  | Cat 6a UTP           | 100 m      |

> **নামকরণের নিয়ম:** `গতি` + `BASE` (baseband) + `medium/দৈর্ঘ্য কোড`। যেমন **10BASE-T = 10 Mbps, Baseband, Twisted pair**।

## 3.6 Unguided Media (Wireless)

| Type            | Frequency range   | বৈশিষ্ট্য                                                | ব্যবহার                                   |
| --------------- | ----------------- | -------------------------------------------------------- | ----------------------------------------- |
| **Radio waves** | 3 kHz – 1 GHz     | **Omnidirectional**, দেয়াল ভেদ করতে পারে                | AM/FM radio, TV, cordless phone           |
| **Microwaves**  | 1 GHz – 300 GHz   | **Unidirectional**, **line-of-sight**, দেয়াল ভেদ করে না | Mobile network backhaul, satellite, Wi-Fi |
| **Infrared**    | 300 GHz – 400 THz | স্বল্প দূরত্ব, দেয়াল ভেদ করে না                         | TV remote, IrDA                           |

> 🚨 **Trap:** Wi-Fi (2.4/5 GHz) ও Bluetooth আসলে **microwave frequency range**-এর ভেতরে পড়ে, যদিও সাধারণ ভাষায় "radio" বলা হয়।
>
> **Infrared:** দেয়াল ভেদ করতে পারে না — তাই এক ঘরের remote অন্য ঘরের TV চালায় না, এবং এটি **নিরাপত্তায় সুবিধাজনক**।

### Satellite Communication — কক্ষপথ (Orbit)

| Orbit                   | উচ্চতা (প্রায়)  | মন্তব্য                                                                         |
| ----------------------- | ---------------- | ------------------------------------------------------------------------------- |
| **LEO** (Low Earth)     | ~160–2,000 km    | কম delay; উদাহরণ: **Starlink** (~550 km)                                        |
| **MEO** (Medium Earth)  | ~2,000–35,786 km | উদাহরণ: **GPS** (~20,200 km)                                                    |
| **GEO** (Geostationary) | **~35,786 km**   | পৃথিবীর সাথে একই গতিতে ঘোরে (**স্থির দেখায়**); বেশি delay (~250 ms একমুখী hop) |

> **Geostationary:** orbital period = **24 ঘণ্টা**, নিরক্ষরেখার উপর। ⚠️ Delay-এর মান বইভেদে ভিন্ন (240–280 ms); সংখ্যার চেয়ে "GEO-তে সবচেয়ে বেশি delay" মনে রাখুন।

## 3.7 Transmission Impairments

| Impairment      | অর্থ                                                                                          | প্রতিকার                 |
| --------------- | --------------------------------------------------------------------------------------------- | ------------------------ |
| **Attenuation** | দূরত্বের সাথে signal-এর **শক্তি হ্রাস**                                                       | **Amplifier / Repeater** |
| **Distortion**  | Signal-এর **আকৃতি পরিবর্তন** (বিভিন্ন frequency component ভিন্ন গতিতে চলে — delay distortion) | Equalizer                |
| **Noise**       | অবাঞ্ছিত signal মিশে যাওয়া                                                                   | Shielding, filtering     |

**Noise-এর প্রকার:** **Thermal** (তাপীয় গতিজনিত, সব electronic device-এ), **Induced** (motor/appliance), **Crosstalk** (এক তারের signal পাশের তারে), **Impulse** (হঠাৎ spike — বজ্রপাত, power surge)।

> 🚨 **Trap:** Amplifier signal ও noise **দুটোকেই** বাড়ায়; **digital repeater** signal-কে নতুন করে **regenerate** করে (noise সরিয়ে)।
>
> **Crosstalk কমাতে:** twisting ও shielding। **Fiber-এ crosstalk/EMI নেই।**

## 3.8 🇧🇩 বাংলাদেশ প্রেক্ষাপট

- আন্তর্জাতিক bandwidth মূলত **submarine fiber cable** দিয়ে আসে। **SEA-ME-WE-4** (landing: **Cox's Bazar**) এবং **SEA-ME-WE-5** (landing: **Kuakata, Patuakhali**) — পরিচালনায় **BSCCL (Bangladesh Submarine Cable Company Limited)**।
- ⚠️ নতুন submarine cable (যেমন SEA-ME-WE-6) যুক্ত হওয়ার বর্তমান অবস্থা **নিশ্চিত নই** — পরীক্ষার আগে সর্বশেষ সংবাদ যাচাই করুন।
- Bank-এর **RTGS/BEFTN/NPSB** link-এ নির্ভরযোগ্যতার জন্য সাধারণত **redundant fiber/leased line** ব্যবহৃত হয় (principle: single point of failure এড়ানো)।

---

# Section 4: Multiplexing & Switching

## 4.1 Multiplexing — ধারণা

> **Multiplexing:** একটি **shared link** দিয়ে **একাধিক signal একসাথে** পাঠানোর কৌশল।
> **MUX** = many-to-one (পাঠানোর দিকে); **DEMUX** = one-to-many (গ্রহণের দিকে)।

```
 In-1 ─┐                        ┌─ Out-1
 In-2 ─┼──▶ [MUX] ═══════ [DEMUX] ──┼─ Out-2
 In-3 ─┘      (1 link, n channel)   └─ Out-3
```

```mermaid
flowchart TD
    M[Multiplexing] --> F["FDM (Analog)"]
    M --> T["TDM (Digital)"]
    M --> W["WDM (Optical)"]
    T --> T1[Synchronous TDM]
    T --> T2["Statistical TDM"]
    W --> W1[CWDM]
    W --> W2[DWDM]
```

## 4.2 FDM (Frequency Division Multiplexing)

- **Analog** signal-এর জন্য। পুরো bandwidth-কে **frequency band**-এ ভাগ করে; প্রতিটি source আলাদা **carrier frequency** ব্যবহার করে **একই সময়ে**।
- Channel-এর মাঝে **Guard band** রাখা হয় (interference এড়াতে)।
- **উদাহরণ:** AM/FM radio, Cable TV, পুরোনো telephone trunk।

```
Frequency ▲
  f4 ┤ ░░ Channel 4 ░░
     ┤   (guard band)
  f3 ┤ ░░ Channel 3 ░░
     ┤   (guard band)
  f2 ┤ ░░ Channel 2 ░░
  f1 ┤ ░░ Channel 1 ░░
     └──────────────────▶ Time (সবাই একসাথে)
```

## 4.3 TDM (Time Division Multiplexing)

- **Digital** signal-এর জন্য। সময়কে **slot**-এ ভাগ করে; প্রতিটি source পালা করে নিজের **time slot**-এ পাঠায়।
- Interleaving: **bit-level** বা **byte-level**।

| বিষয়         | **Synchronous TDM**                             | **Statistical (Asynchronous) TDM** |
| ------------- | ----------------------------------------------- | ---------------------------------- |
| Slot বরাদ্দ   | **নির্দিষ্ট** (ডেটা না থাকলেও slot বরাদ্দ থাকে) | **চাহিদা অনুযায়ী (dynamic)**      |
| Data না থাকলে | **Slot খালি যায়, নষ্ট হয়**                    | Slot **বাদ** দেওয়া হয়            |
| Address       | লাগে না (slot-এর অবস্থান থেকেই বোঝা যায়)       | **Address/identifier লাগে**        |
| Link ব্যবহার  | কম efficient                                    | **বেশি efficient**                 |
| Slot সংখ্যা   | = source সংখ্যা                                 | সাধারণত source-এর চেয়ে কম         |

```
Synchronous TDM frame:  | A1 | B1 | C1 | D1 | A2 | B2 | C2 | D2 | ...
(B-এর data না থাকলে)   | A1 | -- | C1 | D1 | A2 | -- | ...   ← slot খালি
```

### Digital Hierarchy (TDM-এর বাস্তব রূপ)

| Standard | Channel                       | Data rate                                       | কোথায়               |
| -------- | ----------------------------- | ----------------------------------------------- | -------------------- |
| **DS0**  | 1 voice                       | **64 kbps**                                     | —                    |
| **T1**   | **24** DS0                    | **1.544 Mbps** (24×64 = 1.536 + 8 kbps framing) | উত্তর আমেরিকা, জাপান |
| **E1**   | **32** (30 voice + 2 control) | **2.048 Mbps**                                  | ইউরোপ ও ITU standard |
| **T3**   | 28 T1 = 672 channel           | **44.736 Mbps**                                 | —                    |

> 🚨 **Trap:** T1 = **24** channel; E1 = **32** timeslot (কিন্তু voice channel **30টি**)।
>
> **SONET/SDH:** optical TDM hierarchy; **STM-1 = 155.52 Mbps** (SDH), **OC-1 = 51.84 Mbps** (SONET)।

## 4.4 WDM (Wavelength Division Multiplexing)

- **Fiber optic**-এ **ভিন্ন তরঙ্গদৈর্ঘ্যের (wavelength/colour) আলো** একসাথে পাঠানো — FDM-এর **optical সংস্করণ**।
- **CWDM (Coarse):** channel spacing বড় (**20 nm**), কম channel (সর্বোচ্চ ~18), সস্তা, **short/medium distance (metro)**।
- **DWDM (Dense):** channel spacing খুব কম (**0.8 nm বা 100 GHz** ও আরও কম), **40/80+ channel**, **long-haul**, দামি।

| বিষয়   | CWDM        | DWDM                        |
| ------- | ----------- | --------------------------- |
| Spacing | বড় (20 nm) | অতি ক্ষুদ্র (~0.8 nm বা কম) |
| Channel | ~8–18       | 40–80+                      |
| দূরত্ব  | কম          | বেশি                        |
| খরচ     | কম          | বেশি                        |

### Multiplexing তুলনা

|         | **FDM**    | **TDM**      | **WDM**        |
| ------- | ---------- | ------------ | -------------- |
| ভাগ করে | Frequency  | **Time**     | **Wavelength** |
| Signal  | Analog     | Digital      | Optical        |
| সময়    | একই সময়ে  | পালাক্রমে    | একই সময়ে      |
| Medium  | Coax/radio | Digital line | **Fiber**      |

> **CDM/CDMA** (Code Division) ও আছে — মোবাইলে (CDMA)। প্রতিটি user আলাদা **code** পায়; একই সময় ও frequency ব্যবহার করে।

## 4.5 Switching

**Switching:** বহু node সংযুক্ত network-এ data-কে source থেকে destination-এ পাঠানোর কৌশল।

```mermaid
flowchart TD
    S[Switching] --> CS["Circuit Switching"]
    S --> PS["Packet Switching"]
    S --> MS["Message Switching"]
    PS --> DG["Datagram<br/>(Connectionless)"]
    PS --> VC["Virtual Circuit<br/>(Connection-oriented)"]
```

### 4.5.1 Circuit Switching

- তিন ধাপ: **Setup → Data transfer → Teardown**।
- পুরো সময়ের জন্য **dedicated path ও bandwidth reserved**।
- Data সরাসরি, **ক্রমানুসারে** পৌঁছায়; **delay স্থির ও কম**; প্রতি data-তে address লাগে না।
- **অসুবিধা:** Idle থাকলেও bandwidth নষ্ট; setup সময় লাগে; একটি পথ ব্যর্থ হলে call শেষ।
- **উদাহরণ:** **PSTN (পুরোনো telephone network)**।
- **Layer:** শুধু **Physical layer**।

### 4.5.2 Packet Switching

- Message-কে **ছোট packet**-এ ভাগ করা হয়; প্রতিটি packet-এ **header (address)** থাকে।
- **Store-and-forward** পদ্ধতিতে router/switch packet গ্রহণ করে পরে এগিয়ে দেয়।
- Bandwidth **shared**; বেশি efficient।

| বিষয়            | **Datagram (Connectionless)**          | **Virtual Circuit (Connection-oriented)** |
| ---------------- | -------------------------------------- | ----------------------------------------- |
| Connection setup | **নেই**                                | **আছে**                                   |
| Routing          | **প্রতিটি packet আলাদাভাবে** route হয় | সব packet **একই path**                    |
| Packet order     | **ক্রম ভাঙতে পারে (out-of-order)**     | **ক্রমানুসারে**                           |
| Header           | সম্পূর্ণ destination address           | **VC identifier (VCI)**                   |
| উদাহরণ           | **Internet (IP)**                      | **X.25, Frame Relay, ATM**                |

### 4.5.3 Message Switching

- **সম্পূর্ণ message** একটি unit হিসেবে node-এ জমা হয় (store) এবং পরে এগিয়ে যায় (forward)।
- Message-এর **আকারের সীমা নেই**; কিন্তু **delay অনেক বেশি**, node-এ বড় storage লাগে; real-time-এর অনুপযোগী।
- **উদাহরণ:** Telegraph, পুরোনো email-সদৃশ ব্যবস্থা।

### ✏️ Delay উদাহরণ (Message vs Packet)

**প্রশ্ন:** 12,000 bit message, প্রতি link-এর rate 1 Mbps, 3টি link (2টি মধ্যবর্তী node)। propagation delay উপেক্ষা করুন।

```
Message switching:  প্রতি link-এ 12,000 / 10⁶ = 12 ms
                    মোট = 3 × 12 = 36 ms

Packet switching (4 packet × 3,000 bit): প্রতি link-এ প্রতি packet = 3 ms
                    মোট = (links + packets − 1) × 3 ms = (3 + 4 − 1) × 3 = 18 ms
```

> 👉 **Packet switching-এ pipelining**-এর কারণে delay কম।

### তিন Switching-এর তুলনা

| বিষয়             | **Circuit**       | **Packet**              | **Message**       |
| ----------------- | ----------------- | ----------------------- | ----------------- |
| Dedicated path    | **হ্যাঁ**         | না                      | না                |
| Store-and-forward | না                | হ্যাঁ                   | হ্যাঁ             |
| Setup time        | লাগে              | Datagram-এ নেই          | নেই               |
| Bandwidth ব্যবহার | কম (idle নষ্ট)    | **বেশি**                | মাঝামাঝি          |
| Delay             | স্থির, কম         | পরিবর্তনশীল             | **সবচেয়ে বেশি**  |
| Data unit         | Continuous stream | **Packet**              | **পূর্ণ message** |
| Real-time (voice) | **উপযোগী**        | VoIP-এ ব্যবহৃত (QoS সহ) | অনুপযোগী          |
| উদাহরণ            | PSTN              | **Internet**            | Telegraph         |

> 🚨 **Traps:**
>
> - **Internet = Packet switching (Datagram)**; PSTN = Circuit switching।
> - **ATM = Virtual circuit, fixed 53-byte cell** (5 byte header + 48 byte payload)।
> - Packet switching-এ packet **ক্রম ভেঙে** আসতে পারে (datagram); reassembly লাগে।
> - **Circuit switching-এ "congestion" হলে call পাওয়া যায় না (busy)**; Packet switching-এ delay/loss বাড়ে।

---

# Section 5: Error Detection & Correction

## 5.1 Introduction

Transmission-এ noise-এর কারণে bit **0↔1** হয়ে যেতে পারে।

| Error type           | অর্থ                                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Single-bit error** | Data unit-এর **শুধু একটি** bit পরিবর্তিত                                                                                  |
| **Burst error**      | **একাধিক** bit পরিবর্তিত; **Burst length = প্রথম ভুল bit থেকে শেষ ভুল bit পর্যন্ত** (মাঝের bit ঠিক থাকলেও গণনায় ধরা হয়) |

- **Burst error বেশি ঘটে** (noise-এর সময়কাল একাধিক bit-এর সমান হয়), বিশেষত **high data rate**-এ।
- মূল ধারণা: **Redundancy** — অতিরিক্ত bit যোগ করে error ধরা বা সংশোধন করা।

```mermaid
flowchart LR
    A[Error Control] --> B["Detection"]
    A --> C["Correction"]
    B --> B1[Parity / VRC, LRC]
    B --> B2[Checksum]
    B --> B3[CRC]
    C --> C1["Hamming Code (FEC)"]
    C --> C2["Retransmission (ARQ)"]
```

## 5.2 Parity Check

**Even parity:** মোট 1-এর সংখ্যা **জোড় (even)** করার জন্য parity bit যোগ। **Odd parity:** মোট 1-এর সংখ্যা **বিজোড়**।

```
ডেটা (7 bit): 1011011   → 1-এর সংখ্যা = 5 (বিজোড়)
Even parity bit = 1  →  প্রেরিত codeword = 10110111  (এখন 1 আছে 6টি → জোড়)
Odd parity bit  = 0  →  প্রেরিত codeword = 10110110  (1 আছে 5টি → বিজোড়)
```

| বিষয়      | **Simple (1D) Parity — VRC**      | **2D Parity — LRC + VRC**                       |
| ---------- | --------------------------------- | ----------------------------------------------- |
| Detect     | সব **বিজোড় সংখ্যক** bit error    | 1, 2, 3-bit error এবং বেশিরভাগ burst error      |
| **ব্যর্থ** | **জোড় সংখ্যক** (2, 4…) bit error | নির্দিষ্ট 4-bit pattern (আয়তক্ষেত্রের চার কোণ) |
| Correction | **না**                            | **Single-bit error সংশোধন সম্ভব**               |
| Overhead   | কম (1 bit)                        | বেশি                                            |

> 🚨 **Trap:** Single parity bit **2-bit error ধরতে পারে না**; এটি শুধু detection করে, correction করে না।

## 5.3 Checksum

- Data-কে সমান আকারের (যেমন 16-bit) অংশে ভাগ করে **ones' complement যোগ** করা হয়; যোগফলের **complement-ই checksum**।
- Receiver সব অংশ ও checksum যোগ করে; ফল **সব 1** (বা complement করলে 0) হলে data গ্রহণযোগ্য।
- **ব্যবহার:** **IP header, TCP, UDP, ICMP** (Network/Transport layer)।

### ✏️ উদাহরণ (4-bit word, সংখ্যা: 7, 11, 12, 0, 6)

```
Sender:
  যোগফল = 7+11+12+0+6 = 36 = (100100)₂
  Wrap-around (carry যোগ): 0100 + 10 = 0110 = 6
  Checksum = 15 − 6 = 9  (1001) [ones' complement]

Receiver:
  7+11+12+0+6+9 = 45 = (101101)₂
  Wrap: 1101 + 10 = 1111 = 15
  Complement = 0000 → ✅ কোনো error নেই
```

> **দুর্বলতা:** word-এর ক্রম বদলে গেলে বা দুটি ভুল পরস্পর বাতিল করলে checksum ধরতে পারে না। CRC-এর চেয়ে কম শক্তিশালী।

## 5.4 CRC (Cyclic Redundancy Check)

- **Modulo-2 division (XOR)**-এর উপর ভিত্তি করে; **শক্তিশালী burst error detection**।
- **Generator polynomial** (যেমন x³ + x + 1 → **1011**)। Degree = r ⇒ data-র শেষে **r টি 0 যোগ** করে ভাগ করা হয়; **remainder-ই CRC**।
- **ব্যবহার:** **Ethernet (CRC-32 — FCS)**, Wi-Fi, HDLC, PPP, storage।

### ✏️ Step-by-Step Example

**ডেটা = 1101, Generator = 1011 (x³ + x + 1)** → degree 3 ⇒ 3টি 0 যোগ: **1101000**

```
        1101000
  ধাপ 1: 1101 ⊕ 1011 = 0110  → বাকি 110, পরের bit 0 নামাও → 1100
  ধাপ 2: 1100 ⊕ 1011 = 0111  → বাকি 111, পরের bit 0 নামাও → 1110
  ধাপ 3: 1110 ⊕ 1011 = 0101  → বাকি 101, পরের bit 0 নামাও → 1010
  ধাপ 4: 1010 ⊕ 1011 = 0001  → Remainder = 001
```

**CRC = 001** ⇒ **প্রেরিত frame = 1101 001 = 1101001**

**Receiver যাচাই:** 1101001 ÷ 1011 → ধাপে: 1101⊕1011=0110 → 1100 → 0111 → 1110 → 0101 → (পরের bit 1) 1011 ⊕ 1011 = **0000** ✅ Remainder 0 ⇒ error নেই।

**CRC-এর ক্ষমতা (সংক্ষেপে):** সব **single-bit error** ধরে (যদি generator-এ একাধিক term ও x⁰ থাকে); **burst length ≤ r** হলে সব ধরে; generator-এ **(x+1)** ফ্যাক্টর থাকলে সব **বিজোড় সংখ্যক** bit error ধরে।

## 5.5 Hamming Code (Error Correction)

### Hamming Distance

> দুটি **সমান দৈর্ঘ্যের** codeword-এর **ভিন্ন bit-এর সংখ্যা** (XOR করে 1 গোনা)।

```
10101 ⊕ 11110 = 01011  →  Hamming distance = 3
```

| উদ্দেশ্য                   | প্রয়োজনীয় **minimum Hamming distance (d_min)** |
| -------------------------- | ------------------------------------------------ |
| **s টি** error **detect**  | **d_min ≥ s + 1**                                |
| **t টি** error **correct** | **d_min ≥ 2t + 1**                               |

উদাহরণ: 1-bit correct করতে d_min = **3**; 2-bit correct করতে d_min = **5**।

### Redundant bit-এর সূত্র

```
2^r ≥ m + r + 1        (m = data bit, r = redundant/parity bit)
```

| m (data) | r (parity) | মোট n              |
| -------- | ---------- | ------------------ |
| 4        | **3**      | 7 (Hamming 7,4)    |
| 7        | **4**      | 11                 |
| 8        | **4**      | 12                 |
| 11       | **4**      | 15 (Hamming 15,11) |

> যাচাই m=7: r=3 হলে 2³=8 ≥ 7+3+1=11 ❌; r=4 হলে 16 ≥ 12 ✅ ⇒ **r = 4**।

### Parity bit-এর অবস্থান ও কভারেজ (Hamming 7,4)

Parity bit থাকে **2-এর ঘাতের position-এ (1, 2, 4, 8…)**।

| Parity | Position | যে position-গুলো যাচাই করে |
| ------ | -------- | -------------------------- |
| **p1** | 1        | 1, 3, 5, 7                 |
| **p2** | 2        | 2, 3, 6, 7                 |
| **p4** | 4        | 4, 5, 6, 7                 |

### ✏️ Step-by-Step (Even parity): ডেটা = 1011

Layout: `p1 p2 d3 p4 d5 d6 d7` → d3=1, d5=0, d6=1, d7=1

```
p1 (1,3,5,7): d3,d5,d7 = 1,0,1 → যোগফল 2 (জোড়) → p1 = 0
p2 (2,3,6,7): d3,d6,d7 = 1,1,1 → যোগফল 3 (বিজোড়) → p2 = 1
p4 (4,5,6,7): d5,d6,d7 = 0,1,1 → যোগফল 2 (জোড়) → p4 = 0

Codeword (pos 1→7) = 0 1 1 0 0 1 1 = 0110011
```

**Error সনাক্তকরণ:** ধরা যাক position **6**-এর bit বদলে গেল ⇒ গৃহীত = **0110001**

```
c1 (1,3,5,7): 0,1,0,1 → 2 (জোড়) → c1 = 0
c2 (2,3,6,7): 1,1,0,1 → 3 (বিজোড়) → c2 = 1
c4 (4,5,6,7): 0,0,0,1 → 1 (বিজোড়) → c4 = 1

Syndrome (c4 c2 c1) = 110 = 6  ⇒ position 6-এ error → bit উল্টে দিলে সংশোধিত ✅
```

> **Syndrome = 0** ⇒ error নেই; **Syndrome ≠ 0** ⇒ তার মানই **ভুল bit-এর position**।
>
> Basic Hamming code (d_min = 3): **1-bit error correct করে**; 2-bit error নির্ভরযোগ্যভাবে আলাদা করতে পারে না (ভুল correction করে ফেলতে পারে)। এজন্য **Extended Hamming (SECDED)** — **Single Error Correct, Double Error Detect** (d_min = 4)।

## 5.6 Detection vs Correction

| বিষয়      | **Error Detection**              | **Error Correction**                                    |
| ---------- | -------------------------------- | ------------------------------------------------------- |
| কাজ        | Error আছে কি না জানা             | Error **কোথায়** জেনে **ঠিক করা**                       |
| Redundancy | কম                               | **বেশি**                                                |
| পদ্ধতি     | Parity, Checksum, **CRC**        | **Hamming**, Reed-Solomon, Convolutional                |
| প্রতিকার   | সাধারণত **Retransmission (ARQ)** | **FEC (Forward Error Correction)** — পুনঃ-প্রেরণ ছাড়াই |
| উপযোগী     | Wired LAN (error কম)             | **Satellite, wireless, real-time**, storage             |

> **FEC vs ARQ:** যেখানে retransmission ব্যয়বহুল/অসম্ভব (satellite, deep-space, live streaming) সেখানে **FEC**; যেখানে error কম ও delay সহনীয় (Ethernet, TCP) সেখানে **detection + ARQ**। (ARQ বিস্তারিত **Part 2**-এ।)

### কোন layer-এ কোন পদ্ধতি?

| Layer                   | ব্যবহৃত                                   |
| ----------------------- | ----------------------------------------- |
| **Data Link**           | **CRC** (Ethernet FCS = CRC-32), parity   |
| **Network (IP)**        | **Header checksum** (শুধু header-এর জন্য) |
| **Transport (TCP/UDP)** | **Checksum** (header + data)              |

---

# ⚠️ Common Confusions & Exam Traps (সারসংক্ষেপ)

1. **Walkie-talkie = Half-duplex;** Telephone = Full-duplex; TV broadcast = Simplex।
2. **Bandwidth** — Hz (analog) **বনাম** bps (digital); প্রশ্নের **একক** দেখে বুঝুন।
3. **Throughput ≤ Bandwidth;** Throughput কখনো bandwidth-এর বেশি হতে পারে না।
4. **Baud ≠ Bit rate।** Level = 2 হলে সমান; বেশি level হলে baud < bit rate।
5. **Nyquist = noiseless, Shannon = noisy।** Shannon-এ level লাগে না; SNR লাগে।
6. **SNR = 0 dB ⇒ SNR = 1 ⇒ C = B** (শূন্য নয়)।
7. **dB ও অনুপাতের গোলমাল:** Shannon-এ **অনুপাত** বসে, dB নয় — আগে রূপান্তর করুন।
8. **Cat 6 vs Cat 6a:** 100 m-এ 10 Gbps = **Cat 6a**।
9. **10BASE2 = 185 m** (নাম অনুযায়ী 200 নয়); 10BASE5 = 500 m; UTP = 100 m।
10. **SMF = Laser + Long distance + সরু core;** MMF = LED + Short distance + মোটা core।
11. **Satellite GEO = ~35,786 km, delay সবচেয়ে বেশি; LEO = কম delay।**
12. **FDM = analog;** **TDM = digital;** **WDM = optical।**
13. **Synchronous TDM-এ খালি slot নষ্ট হয়;** Statistical TDM-এ নয়।
14. **T1 = 24 channel, 1.544 Mbps;** E1 = 32 slot, 2.048 Mbps।
15. **Internet = Datagram packet switching;** PSTN = Circuit; ATM/Frame Relay/X.25 = Virtual circuit।
16. **Single parity জোড় সংখ্যক error ধরতে পারে না।**
17. **CRC = Ethernet FCS (CRC-32);** Checksum = IP/TCP/UDP।
18. **Hamming:** detect s ⇒ d_min = s+1; correct t ⇒ d_min = 2t+1।
19. **Hamming parity bit থাকে 2-এর ঘাত position-এ (1, 2, 4, 8)।**
20. **Amplifier noise-ও বাড়ায়;** digital repeater signal regenerate করে।

---

# 🧠 Quick Revision & Memory Tricks

| বিষয়              | Trick / এক লাইনের সারকথা                                                                                          |
| ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| Transmission modes | **S**implex = **S**ingle way; **H**alf = **H**olding turns (walkie-talkie); **F**ull = **F**ree both ways (phone) |
| Protocol উপাদান    | **SST** → **S**yntax, **S**emantics, **T**iming                                                                   |
| Nyquist/Shannon    | **N**yquist = **N**oiseless: `2·B·log₂L`; **S**hannon = **S**NR: `B·log₂(1+SNR)`                                  |
| Cat গতি            | Cat3→**10M**, Cat5→**100M**, Cat5e→**1G**, Cat6a→**10G**                                                          |
| Coax               | 50 Ω = **Ethernet**; 75 Ω = **TV**                                                                                |
| Fiber              | **S**ingle = **S**ingle path, **S**ilver (সরু), **S**ky-far; **M**ulti = **M**any paths, **M**oderate distance    |
| Multiplexing       | **F**requency→ **F**ixed band (analog); **T**ime→ **T**urn; **W**avelength→ **W**ire of light                     |
| T1 / E1            | T = **T**wenty-four (24); E = **E**xtra (32)                                                                      |
| Switching          | **C**ircuit = **C**all (PSTN); **P**acket = **P**eople-net (Internet)                                             |
| Hamming            | Parity position = **1, 2, 4, 8** (ঘাত); Syndrome = **ভুল bit-এর ঠিকানা**                                          |
| CRC                | Generator degree **r** ⇒ **r টি 0** যোগ; remainder **0** = সঠিক                                                   |

---

# 📝 Important MCQs (20টি)

> **Difficulty:** Easy (Q1–6) | Medium (Q7–14) | Tricky (Q15–20)
> **Answer distribution:** ক = 5, খ = 5, গ = 5, ঘ = 5

### Q1. যে transmission mode-এ data দুই দিকেই যেতে পারে, কিন্তু একই সময়ে নয়, তার নাম কী? _(Easy)_

- ক) Simplex
- খ) Half-duplex
- গ) Full-duplex
- ঘ) Multiplex

**✅ উত্তর: খ) Half-duplex**
**ব্যাখ্যা:** Half-duplex-এ পালা করে দুই দিকে data যায় (যেমন walkie-talkie)। **ক** ভুল — Simplex-এ শুধু এক দিক। **গ** ভুল — Full-duplex-এ একই সময়ে দুই দিকে। **ঘ** ভুল — Multiplex একটি link ভাগ করার কৌশল, transmission mode নয়।

---

### Q2. নিচের কোনটি Data Communication-এর পাঁচটি মৌলিক উপাদানের অন্তর্ভুক্ত **নয়**? _(Easy)_

- ক) Sender
- খ) Message
- গ) Protocol
- ঘ) Router

**✅ উত্তর: ঘ) Router**
**ব্যাখ্যা:** পাঁচটি উপাদান: Sender, Receiver, Message, Transmission Medium, Protocol। Router একটি নেটওয়ার্ক **device**, মৌলিক উপাদান নয়। **ক, খ, গ** সবই মৌলিক উপাদান।

---

### Q3. কোন transmission medium electromagnetic interference (EMI) দ্বারা প্রায় প্রভাবিত হয় **না**? _(Easy)_

- ক) Optical fiber
- খ) UTP cable
- গ) Coaxial cable
- ঘ) Microwave

**✅ উত্তর: ক) Optical fiber**
**ব্যাখ্যা:** Fiber-এ **আলো** ব্যবহৃত হয়, তাই EMI ও crosstalk-মুক্ত। **খ** ভুল — UTP-তে shield নেই, EMI-তে সংবেদনশীল। **গ** ভুল — Coax-এ shield থাকলেও সম্পূর্ণ immune নয়। **ঘ** ভুল — Microwave wireless, interference-এ প্রভাবিত হয়।

---

### Q4. Data transfer শুরুর আগে sender ও receiver-এর মধ্যে **dedicated path** স্থাপন করা হয় কোন switching-এ? _(Easy)_

- ক) Message switching
- খ) Datagram packet switching
- গ) Circuit switching
- ঘ) Store-and-forward switching

**✅ উত্তর: গ) Circuit switching**
**ব্যাখ্যা:** Circuit switching-এ setup → transfer → teardown; পুরো সময় path reserved থাকে (PSTN)। **ক, ঘ** ভুল — এগুলো store-and-forward, dedicated path নেই। **খ** ভুল — Datagram-এ কোনো connection setup নেই।

---

### Q5. Ethernet frame-এর FCS (Frame Check Sequence) field-এ error detection-এর জন্য কোন পদ্ধতি ব্যবহৃত হয়? _(Easy)_

- ক) Simple parity
- খ) Internet checksum
- গ) CRC-32
- ঘ) Hamming code

**✅ উত্তর: গ) CRC-32**
**ব্যাখ্যা:** Ethernet FCS = 32-bit CRC। **ক** ভুল — parity দুর্বল ও এখানে ব্যবহৃত হয় না। **খ** ভুল — checksum IP/TCP/UDP-তে ব্যবহৃত। **ঘ** ভুল — Hamming error **correction** code, Ethernet FCS-এ নয়।

---

### Q6. Multiplexer (MUX)-এর কাজ কোনটি? _(Easy)_

- ক) এক input থেকে অনেক output তৈরি করা
- খ) অনেক input-কে একটি shared link-এ পাঠানো
- গ) Analog signal-কে digital করা
- ঘ) Signal-এর শক্তি বৃদ্ধি করা

**✅ উত্তর: খ) অনেক input-কে একটি shared link-এ পাঠানো**
**ব্যাখ্যা:** MUX = many-to-one। **ক** ভুল — এটি DEMUX-এর কাজ। **গ** ভুল — এটি ADC/PCM-এর কাজ। **ঘ** ভুল — এটি amplifier-এর কাজ।

---

### Q7. একটি system-এ baud rate 2000 এবং প্রতি signal element-এ 3 bit থাকে। Bit rate কত? _(Medium)_

- ক) 2000 bps
- খ) 3000 bps
- গ) 6000 bps
- ঘ) 8000 bps

**✅ উত্তর: গ) 6000 bps**
**ব্যাখ্যা:** Bit rate = Baud × bits per element = 2000 × 3 = **6000 bps** (8 level)। **ক** ভুল — baud rate-কেই bit rate ধরা হয়েছে (শুধু 1 bit/element হলে সঠিক)। **খ** ভুল — 3000 কোনো সূত্র থেকে আসে না। **ঘ** ভুল — প্রতি element-এ 4 bit ধরলে (16 level) হতো; এখানে 3 bit।

---

### Q8. Noiseless channel-এর bandwidth 4 kHz এবং 8টি signal level ব্যবহার হলে Nyquist অনুযায়ী সর্বোচ্চ bit rate কত? _(Medium)_

- ক) 24 kbps
- খ) 12 kbps
- গ) 32 kbps
- ঘ) 8 kbps

**✅ উত্তর: ক) 24 kbps**
**ব্যাখ্যা:** 2 × 4000 × log₂8 = 2 × 4000 × 3 = **24,000 bps**। **খ** ভুল — ভুলভাবে 2 গুণক বাদ দিলে 12k আসে। **গ** ভুল — 2 গুণক বাদ দিয়ে bandwidth × level (4000 × 8) করলে 32k আসে, যা সূত্র নয়। **ঘ** ভুল — শুধু bandwidth × 2 = 8 kbps (level ধরা হয়নি)।

---

### Q9. একটি noisy channel-এর bandwidth 1 MHz এবং SNR = 63। Shannon capacity কত? _(Medium)_

- ক) 1 Mbps
- খ) 6 Mbps
- গ) 63 Mbps
- ঘ) 64 Mbps

**✅ উত্তর: খ) 6 Mbps**
**ব্যাখ্যা:** C = 10⁶ × log₂(1+63) = 10⁶ × log₂64 = **6 Mbps**। **ক** ভুল — SNR = 1 হলে হতো। **গ, ঘ** ভুল — log₂ না নিয়ে সরাসরি SNR বা (SNR+1) ব্যবহার করা হয়েছে।

---

### Q10. Single-mode fiber সম্পর্কে কোন তথ্যটি সঠিক? _(Medium)_

- ক) Core ব্যাস multimode-এর চেয়ে বড় এবং LED ব্যবহার করে
- খ) Multimode-এর চেয়ে সস্তা
- গ) প্রধানত স্বল্প দূরত্বের building LAN-এ ব্যবহৃত
- ঘ) Laser source ব্যবহার করে এবং দীর্ঘ দূরত্বের জন্য উপযোগী

**✅ উত্তর: ঘ) Laser source ব্যবহার করে এবং দীর্ঘ দূরত্বের জন্য উপযোগী**
**ব্যাখ্যা:** SMF-এর core সরু (~8–10 µm), laser ব্যবহার করে, long-haul-এর জন্য। **ক** ভুল — SMF-এর core সরু; LED সাধারণত MMF-এ। **খ** ভুল — SMF সাধারণত বেশি দামি। **গ** ভুল — স্বল্প দূরত্বের LAN-এ MMF বেশি ব্যবহৃত।

---

### Q11. WDM (Wavelength Division Multiplexing)-এ কী multiplex করা হয়? _(Medium)_

- ক) Optical fiber-এ ভিন্ন তরঙ্গদৈর্ঘ্যের আলোক signal
- খ) আলাদা time slot-এ digital data
- গ) আলাদা carrier frequency-তে radio signal
- ঘ) আলাদা code-যুক্ত spread-spectrum signal

**✅ উত্তর: ক) Optical fiber-এ ভিন্ন তরঙ্গদৈর্ঘ্যের আলোক signal**
**ব্যাখ্যা:** WDM = FDM-এর optical রূপ। **খ** ভুল — এটি TDM। **গ** ভুল — এটি FDM। **ঘ** ভুল — এটি CDM/CDMA।

---

### Q12. Datagram packet switching সম্পর্কে সঠিক বক্তব্য কোনটি? _(Medium)_

- ক) Packet সবসময় ক্রমানুসারে গন্তব্যে পৌঁছায়
- খ) Data পাঠানোর আগে connection setup করতে হয়
- গ) প্রতিটি packet-এর জন্য আলাদা bandwidth reserve থাকে
- ঘ) প্রতিটি packet স্বাধীনভাবে route হয় এবং ক্রম ভেঙে পৌঁছাতে পারে

**✅ উত্তর: ঘ) প্রতিটি packet স্বাধীনভাবে route হয় এবং ক্রম ভেঙে পৌঁছাতে পারে**
**ব্যাখ্যা:** Datagram = connectionless; IP এই পদ্ধতি অনুসরণ করে। **ক** ভুল — ক্রম নিশ্চিত নয় (এটি virtual circuit-এর বৈশিষ্ট্য)। **খ** ভুল — setup লাগে না। **গ** ভুল — bandwidth reservation circuit switching-এ।

---

### Q13. 7-bit data **1011011**-এ **even parity** যোগ করলে (parity bit শেষে বসিয়ে) 8-bit codeword কী হবে? _(Medium)_

- ক) 10110110
- খ) 10110111
- গ) 01011011
- ঘ) 11110111

**✅ উত্তর: খ) 10110111**
**ব্যাখ্যা:** 1011011-এ 1 আছে 5টি (বিজোড়); even করতে parity bit = 1 ⇒ **10110111** (1 আছে 6টি)। **ক** ভুল — এতে 1 আছে 5টি (বিজোড়, এটি odd parity)। **গ** ভুল — 5টি 1 (বিজোড়)। **ঘ** ভুল — 7টি 1 (বিজোড়) এবং data-ও বদলে গেছে।

---

### Q14. 7-bit data-র জন্য Hamming code-এ ন্যূনতম কতটি redundant (parity) bit লাগবে? _(Medium)_

- ক) 2
- খ) 3
- গ) 4
- ঘ) 5

**✅ উত্তর: গ) 4**
**ব্যাখ্যা:** শর্ত 2^r ≥ m + r + 1। m = 7: r = 3 ⇒ 8 ≥ 11 ❌; r = 4 ⇒ 16 ≥ 12 ✅। **ক, খ** ভুল — শর্ত পূরণ হয় না। **ঘ** ভুল — কাজ করে, কিন্তু "ন্যূনতম" নয়।

---

### Q15. একটি channel-এর bandwidth 3 kHz এবং SNR = **0 dB**। Shannon capacity কত? _(Tricky)_

- ক) 3000 bps
- খ) 0 bps
- গ) 6000 bps
- ঘ) 9000 bps

**✅ উত্তর: ক) 3000 bps**
**ব্যাখ্যা:** 0 dB ⇒ SNR = 10⁰ = **1**। C = 3000 × log₂(1+1) = 3000 × 1 = **3000 bps**। **খ** ভুল — 0 dB মানে সিগন্যাল পাওয়ারের অনুপাত 1, শূন্য নয় (ফাঁদ)। **গ** ভুল — log₂ 2 = 1, 2 নয়। **ঘ** ভুল — কোনো ভিত্তি নেই।

---

### Q16. **10BASE2** (Thinnet) Ethernet-এর সর্বোচ্চ segment দৈর্ঘ্য কত? _(Tricky)_

- ক) 100 m
- খ) 500 m
- গ) 1000 m
- ঘ) 185 m

**✅ উত্তর: ঘ) 185 m**
**ব্যাখ্যা:** 10BASE2-এর প্রকৃত limit **185 m**; নামের "2" শুধু প্রায় 200 m-এর rounding। ⚠️ কিছু বই "200 m" লেখে — তবে অপশনে 185 থাকলে সেটিই সঠিক। **ক** ভুল — এটি UTP-র limit। **খ** ভুল — এটি 10BASE5-এর। **গ** ভুল — কোনো coax Ethernet standard নয়।

---

### Q17. **পূর্ণ 100 মিটার** দৈর্ঘ্যে 10 Gbps Ethernet (10GBASE-T) চালাতে ন্যূনতম কোন UTP category লাগে? _(Tricky)_

- ক) Cat 5e
- খ) Cat 6
- গ) Cat 6a
- ঘ) Cat 5

**✅ উত্তর: গ) Cat 6a**
**ব্যাখ্যা:** Cat 6a পূর্ণ 100 m-এ 10 Gbps সমর্থন করে। **খ** ভুল — Cat 6 সাধারণত 10 Gbps দেয় শুধু ~55 m পর্যন্ত (⚠️ কিছু বইয়ে "Cat 6 = 10 Gbps" লেখা থাকে, কিন্তু 100 m শর্ত থাকলে 6a)। **ক** ভুল — Cat 5e = 1 Gbps। **ঘ** ভুল — Cat 5 = 100 Mbps।

---

### Q18. Synchronous TDM-এ কোনো source-এর পাঠানোর মতো data না থাকলে তার জন্য বরাদ্দ time slot-এর কী হয়? _(Tricky)_

- ক) Slot বাদ দিয়ে পরের source-কে দেওয়া হয়
- খ) অন্য source-কে dynamic বরাদ্দ করা হয়
- গ) Slot-এ address যোগ করে পাঠানো হয়
- ঘ) Slot খালি অবস্থায় যায় (নষ্ট হয়)

**✅ উত্তর: ঘ) Slot খালি অবস্থায় যায় (নষ্ট হয়)**
**ব্যাখ্যা:** Synchronous TDM-এ slot নির্দিষ্ট; data না থাকলেও slot খালি থাকে (capacity অপচয়)। **ক, খ** ভুল — এটি **Statistical TDM**-এর আচরণ। **গ** ভুল — address Statistical TDM-এ লাগে, Synchronous-এ নয়।

---

### Q19. নিচের কোন প্রযুক্তি **Virtual-circuit (connection-oriented)** পদ্ধতি ব্যবহার করে? _(Tricky)_

- ক) ATM
- খ) IP
- গ) UDP
- ঘ) ICMP

**✅ উত্তর: ক) ATM**
**ব্যাখ্যা:** ATM (সাথে X.25, Frame Relay) virtual-circuit নির্ভর। **খ** ভুল — IP datagram/connectionless। **গ** ভুল — UDP connectionless transport protocol। **ঘ** ভুল — ICMP error/control message protocol, switching technique নয়।

---

### Q20. Simple (single) parity check কোন ধরনের error **ধরতে পারে না**? _(Tricky)_

- ক) Single-bit error
- খ) জোড় সংখ্যক (যেমন 2-bit) error
- গ) তিন-bit error
- ঘ) বিজোড় সংখ্যক bit error

**✅ উত্তর: খ) জোড় সংখ্যক (যেমন 2-bit) error**
**ব্যাখ্যা:** দুটি bit উল্টে গেলে 1-এর সংখ্যার জোড়/বিজোড় অবস্থা অপরিবর্তিত থাকে, তাই ধরা পড়ে না। **ক, গ, ঘ** ভুল — সব **বিজোড় সংখ্যক** error (1, 3, 5…) ধরা পড়ে।

---

## ✅ Answer Key

| Q   | উত্তর | Q   | উত্তর | Q   | উত্তর | Q   | উত্তর |
| --- | ----- | --- | ----- | --- | ----- | --- | ----- |
| 1   | খ     | 6   | খ     | 11  | ক     | 16  | ঘ     |
| 2   | ঘ     | 7   | গ     | 12  | ঘ     | 17  | গ     |
| 3   | ক     | 8   | ক     | 13  | খ     | 18  | ঘ     |
| 4   | গ     | 9   | খ     | 14  | গ     | 19  | ক     |
| 5   | গ     | 10  | ঘ     | 15  | ক     | 20  | খ     |

**ফল:** ক = 5 (Q3, 8, 11, 15, 19) | খ = 5 (Q1, 6, 9, 13, 20) | গ = 5 (Q4, 5, 7, 14, 17) | ঘ = 5 (Q2, 10, 12, 16, 18)

---

_📌 Part 2 (Subtopic 6–8): Network Topology, Devices, OSI vs TCP/IP, Data Link Layer — পরবর্তী ফাইলে।_
