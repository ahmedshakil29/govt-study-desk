# BTCL Technical Final Model Test (EEE/CSE) — সমাধান ও ব্যাখ্যা

**অপশন:** ক = A, খ = B, গ = C, ঘ = D

**মোট প্রশ্ন:** ৪০টি (PDF-এর মূল ক্রম ও নম্বর অপরিবর্তিত)

## PDF-এ পাওয়া ভুল ও অসঙ্গতি

PDF-টি একটি ফাঁকা Google Form, এতে কোনো উত্তর চিহ্নিত বা উত্তরমালা দেওয়া নেই। তাই নিচের সব উত্তর স্বাধীনভাবে যাচাই করে দেওয়া। টেবিলে প্রশ্নপত্রের ভুলগুলো দেখানো হলো।

| প্রশ্ন | সমস্যা | সঠিক অবস্থা |
|---|---|---|
| ১ | অপশন ঘ-তে "0 Kion" লেখা | হবে "0 Kelvin" |
| ২ | একই প্রশ্ন দুইবার এসেছে | দুটিই রাখা হয়েছে, উত্তর একই (খ) |
| ৪ | অপশন খ ও ঘ হুবহু একই | দুটিই সঠিক বক্তব্য |
| ৫ | ৫ নম্বর প্রশ্ন নেই | ৪-এর পরেই ৬ |
| ২৪ | অপশন ঘ-তে "sinusoida" | হবে "sinusoidal" |
| ২৮ | "$f_s$" কাঁচা কোড হিসেবে দেখাচ্ছে | হবে fₛ |
| ৪০ | 81.2% পাঠ্যবইয়ের আসন্ন মান | নিখুঁত হিসাবে 81.06% |

---

### ১. Resistance of a wire doubles if:

- **ক. Length doubles, area constant** ✅
- খ. Area doubles, length constant
- গ. Length halves, area constant
- ঘ. Temperature drops to 0 Kion

**ব্যাখ্যা:** তারের রোধ দৈর্ঘ্যের সমানুপাতিক এবং প্রস্থচ্ছেদের ক্ষেত্রফলের ব্যস্তানুপাতিক। উপাদান ও তাপমাত্রা স্থির থাকলে দৈর্ঘ্য দ্বিগুণ করলে রোধও দ্বিগুণ হয়।

**সমাধান:**

```text
R = ρL/A
L' = 2L, A' = A
R' = ρ(2L)/A
R' = 2 × (ρL/A)
R' = 2R
```

⚠️ **নোট:** এখানে ধরা হয়েছে দৈর্ঘ্য বাড়লেও ক্ষেত্রফল স্থির। তার টেনে দ্বিগুণ লম্বা করলে (আয়তন স্থির) ক্ষেত্রফল অর্ধেক হয় এবং রোধ ৪ গুণ হয়।

**যাচাই:** ρ = 1, L = 2, A = 1 হলে R = 2। L = 4 করলে R = 4, অর্থাৎ দ্বিগুণ।

**ভুল অপশন:**
- খ: ক্ষেত্রফল দ্বিগুণ হলে রোধ অর্ধেক হয়।
- গ: দৈর্ঘ্য অর্ধেক হলে রোধ অর্ধেক হয়।
- ঘ: তাপমাত্রা কমলে ধাতুর রোধ কমে, দ্বিগুণ হয় না।

---

### ২. In Thevenin's theorem, V(th) equals:

- ক. Short-circuit terminal current
- **খ. Open-circuit load terminal voltage** ✅
- গ. Source voltage divided by load resistance
- ঘ. Maximum load power

**ব্যাখ্যা:** Thevenin উপপাদ্য অনুযায়ী যেকোনো রৈখিক দ্বি-প্রান্ত নেটওয়ার্ককে একটি ভোল্টেজ উৎস V_th এবং তার সিরিজে একটি রোধ R_th দিয়ে প্রকাশ করা যায়। লোড খুলে ফেলে সেই দুই প্রান্তে যে ভোল্টেজ পাওয়া যায় সেটিই V_th। R_th বের করতে স্বাধীন ভোল্টেজ উৎস short এবং স্বাধীন কারেন্ট উৎস open করা হয়।

**ভুল অপশন:**
- ক: short-circuit current হলো Norton কারেন্ট I_N।
- গ: ভোল্টেজকে রোধ দিয়ে ভাগ করলে কারেন্ট পাওয়া যায়, ভোল্টেজ নয়।
- ঘ: এটি ক্ষমতা, ভোল্টেজ নয়।

---

### ২. In Thevenin's theorem, V(th) equals: (পুনরাবৃত্ত প্রশ্ন)

- ক. Short-circuit terminal current
- **খ. Open-circuit load terminal voltage** ✅
- গ. Source voltage divided by load resistance
- ঘ. Maximum load power

**ব্যাখ্যা:** V_th হলো লোড বিচ্ছিন্ন অবস্থায় টার্মিনালের open-circuit voltage (V_oc)। সম্পর্কটি মনে রাখো: R_th = V_oc / I_sc। অর্থাৎ V_th = I_N × R_th।

⚠️ **নোট:** PDF-এ প্রশ্নটি হুবহু দুইবার আছে।

**ভুল অপশন:**
- ক: এটি Norton কারেন্ট।
- গ: এটি একটি কারেন্টের রাশি।
- ঘ: Maximum power হলো V_th² / (4R_th), যা V_th থেকে আলাদা।

---

### ৩. Maximum DC power transfer occurs when load resistance R_L equals:

- ক. 0
- খ. 2Rₛ
- **গ. Rₛ** ✅
- ঘ. ∞

**ব্যাখ্যা:** Maximum Power Transfer Theorem অনুযায়ী লোড রোধ উৎসের অভ্যন্তরীণ (বা Thevenin) রোধের সমান হলে লোডে সর্বোচ্চ ক্ষমতা যায়। তখন দক্ষতা মাত্র 50%।

**সমাধান:**

```text
I = V / (Rₛ + R_L)
P = I² R_L
P = V² R_L / (Rₛ + R_L)²

সর্বোচ্চ মানের শর্ত: dP/dR_L = 0

dP/dR_L = V² (Rₛ − R_L) / (Rₛ + R_L)³
Rₛ − R_L = 0
R_L = Rₛ

P_max = V² / (4Rₛ)
```

**যাচাই:** V = 10 V, Rₛ = 5 Ω ধরলে:

```text
R_L = 2.5 Ω  →  P = 4.44 W
R_L = 5 Ω    →  P = 5.00 W
R_L = 10 Ω   →  P = 4.44 W
```

**ভুল অপশন:**
- ক: R_L = 0 হলে লোডের ভোল্টেজ শূন্য, তাই P = 0।
- খ: ক্ষমতা সর্বোচ্চ মানের চেয়ে কম হয়।
- ঘ: কারেন্ট শূন্য, তাই P = 0।

---

### ৪. Purely inductive AC current:

- ক. Leads voltage by 90 degree
- **খ. Lags voltage by 90 degree** ✅
- গ. Is in phase with voltage
- **ঘ. Lags voltage by 90 degree** ✅

**ব্যাখ্যা:** ইন্ডাক্টর কারেন্টের পরিবর্তনে বাধা দেয়, v = L(di/dt)। i = I_m sin ωt হলে v = ωL I_m sin(ωt + 90°)। তাই কারেন্ট ভোল্টেজ থেকে 90° পিছিয়ে থাকে। মনে রাখার সূত্র **ELI the ICE man**: L-এ E আগে, C-তে I আগে।

⚠️ **নোট:** অপশন খ ও ঘ একই, তাই দুটিই সঠিক। Form-এ কোনটি সঠিক ধরা হয়েছে তা PDF থেকে জানা যায় না।

**ভুল অপশন:**
- ক: এটি বিশুদ্ধ ক্যাপাসিটিভ সার্কিটের বৈশিষ্ট্য।
- গ: এটি বিশুদ্ধ রোধক সার্কিটের বৈশিষ্ট্য।

---

### ৬. A DC generator commutator converts:

- ক. DC to AC
- **খ. AC to DC** ✅
- গ. AC to AC
- ঘ. DC to DC

**ব্যাখ্যা:** DC generator-এর armature conductor-এ আসলে AC EMF উৎপন্ন হয়, কারণ conductor পর্যায়ক্রমে N ও S pole-এর নিচ দিয়ে যায়। Commutator ও brush মিলে mechanical rectifier হিসেবে কাজ করে বাইরের সার্কিটে একমুখী (DC) আউটপুট দেয়।

**ভুল অপশন:**
- ক: DC motor-এ commutator DC সরবরাহকে armature-এ AC বানায়, generator-এ উল্টো।
- গ: AC থেকে AC রূপান্তর করে transformer বা cycloconverter।
- ঘ: DC থেকে DC করে chopper বা DC-DC converter।

---

### ৭. Interpoles in a DC machine primarily:

- ক. Reduce hysteresis loss
- **খ. Improve commutation** ✅
- গ. Increase flux per pole
- ঘ. Cool the stator

**ব্যাখ্যা:** Interpole (commutating pole) হলো main pole-গুলোর মাঝে বসানো ছোট pole, যার winding armature-এর সাথে সিরিজে থাকে। এটি commutation-এর সময় coil-এ reactance voltage-এর বিপরীত EMF তৈরি করে, ফলে brush-এ sparking কমে। Interpolar অঞ্চলে armature reaction-ও প্রশমিত হয়।

**ভুল অপশন:**
- ক: Hysteresis loss কমাতে ভালো মানের silicon steel ব্যবহার হয়।
- গ: Flux per pole মূলত main field winding দেয়।
- ঘ: Cooling-এর কাজ fan ও ventilation duct-এর।

---

### ৮. Synchronous speed of a 4-pole, 50 Hz machine is:

- ক. 1000 rpm
- খ. 1200 rpm
- **গ. 1500 rpm** ✅
- ঘ. 3000 rpm

**ব্যাখ্যা:** Synchronous speed হলো ঘূর্ণায়মান চৌম্বক ক্ষেত্রের গতি, যা frequency-র সমানুপাতিক ও pole সংখ্যার ব্যস্তানুপাতিক।

**সমাধান:**

```text
Ns = 120f / P
f = 50 Hz, P = 4
Ns = (120 × 50) / 4
Ns = 6000 / 4
Ns = 1500 rpm
```

**যাচাই:** f = P × Ns / 120 = (4 × 1500) / 120 = 50 Hz

**ভুল অপশন:**
- ক: 50 Hz-এ 6-pole মেশিনের গতি।
- খ: 60 Hz-এ 6-pole মেশিনের গতি।
- ঘ: 50 Hz-এ 2-pole মেশিনের গতি।

---

### ৯. A synchronous motor is:

- ক. Inherently self-starting
- **খ. Not self-starting** ✅
- গ. Always runs below N_s
- ঘ. Independent of frequency

**ব্যাখ্যা:** Stator-এর ঘূর্ণায়মান ক্ষেত্র সাথে সাথেই synchronous speed-এ ঘোরে, কিন্তু ভারী rotor জড়তার কারণে তা ধরতে পারে না। ফলে প্রতি অর্ধচক্রে torque-এর দিক উল্টে গড় starting torque শূন্য হয়। চালু করতে damper winding, pony motor বা VFD লাগে।

**ভুল অপশন:**
- ক: সাধারণ synchronous motor-এর নিজস্ব starting torque নেই।
- গ: এটি ঠিক N_s-এ চলে। N_s-এর নিচে চলে induction motor।
- ঘ: N_s = 120f/P, তাই গতি frequency-র উপর নির্ভরশীল।

---

### ১০. A transformer open-circuit (OC) test gives:

- ক. Full-load copper loss
- **খ. Core loss and magnetizing current** ✅
- গ. Equivalent leakage reactance
- ঘ. Short-circuit impedance

**ব্যাখ্যা:** OC test-এ সাধারণত LV পাশে rated voltage ও rated frequency দেওয়া হয় এবং HV পাশ খোলা থাকে। Rated voltage-এ flux পূর্ণ মাত্রায় থাকে, আর no-load current খুব কম বলে copper loss নগণ্য। তাই wattmeter-এর পাঠ কার্যত core loss। এখান থেকে R₀ ও Xₘ বের হয়।

**ভুল অপশন:**
- ক, গ, ঘ: তিনটিই short-circuit (SC) test থেকে পাওয়া যায়।

---

### ১১. Transformer core lamination reduces:

- ক. Hysteresis loss
- **খ. Eddy current loss** ✅
- গ. Copper loss
- ঘ. Dielectric loss

**ব্যাখ্যা:** পরিবর্তনশীল flux core-এ ঘূর্ণি কারেন্ট আবিষ্ট করে। Core-কে পাতলা, পরস্পর অন্তরিত পাতে ভাগ করলে সেই কারেন্টের পথ ছোট ও রোধ বেশি হয়। Eddy current loss, Pₑ ∝ Bₘ² f² t², যেখানে t হলো পাতের পুরুত্ব।

**ভুল অপশন:**
- ক: Hysteresis loss কমে silicon steel বা CRGO ব্যবহারে।
- গ: Copper loss (I²R) কমে মোটা ও কম রোধের conductor-এ।
- ঘ: Dielectric loss হয় insulation-এ, lamination-এর সাথে এর সম্পর্ক নেই।

---

### ১২. An auto-transformer's main disadvantage is:

- ক. Poor efficiency
- খ. High copper loss
- **গ. Lack of electrical isolation** ✅
- ঘ. Inability to step down voltage

**ব্যাখ্যা:** Auto-transformer-এ primary ও secondary একই winding-এর অংশ, তাই দুই পাশে সরাসরি বৈদ্যুতিক সংযোগ থাকে। Common winding খুলে গেলে LV পাশে পূর্ণ HV চলে আসতে পারে।

**ভুল অপশন:**
- ক: সমমানের two-winding transformer-এর চেয়ে এর দক্ষতা বেশি।
- খ: কম copper লাগে, তাই copper loss-ও কম।
- ঘ: এটি step-up ও step-down দুটোই করতে পারে।

---

### ১৩. The most common fault in a power system is:

- ক. Three-phase (L-L-L)
- খ. Line-to-line (L-L)
- **গ. Single line-to-ground (L-G)** ✅
- ঘ. Double line-to-ground (L-L-G)

**ব্যাখ্যা:** Overhead line-এ বজ্রপাত, গাছের ডাল বা insulator flashover-এ সাধারণত একটি phase মাটির সাথে যুক্ত হয়। পাঠ্যবই অনুযায়ী মোট fault-এর প্রায় ৭০–৮০% L-G।

**ভুল অপশন:**
- ক: সবচেয়ে বিরল (প্রায় ৫% বা কম), তবে সাধারণত সবচেয়ে তীব্র। এটি symmetrical fault।
- খ: L-G-র চেয়ে অনেক কম ঘটে (প্রায় ১৫%)।
- ঘ: আরও কম ঘটে (প্রায় ১০%)।

---

### ১৪. In AC circuit breakers, arc extinction is aided because:

- **ক. Current naturally passes through zero** ✅
- খ. Supply frequency is variable
- গ. Contact gap is infinite
- ঘ. Resistance is zero

**ব্যাখ্যা:** AC কারেন্ট প্রতি চক্রে দুইবার শূন্য হয় (50 Hz-এ সেকেন্ডে ১০০ বার)। Current zero-তে arc-এ শক্তি সরবরাহ ক্ষণিকের জন্য বন্ধ হয়। সেই সময় gap-এর dielectric strength যথেষ্ট দ্রুত ফিরলে arc আর জ্বলে না।

**ঘটনাক্রম:**
1. Contact আলাদা হয় এবং arc তৈরি হয়।
2. কারেন্ট শূন্যে পৌঁছালে arc নিভে যায়।
3. Contact-এর মাঝে restriking voltage দ্রুত বাড়ে।
4. Dielectric strength সেই voltage-এর চেয়ে দ্রুত বাড়লে arc স্থায়ীভাবে নেভে।

**ভুল অপশন:**
- খ: Grid frequency কার্যত স্থির।
- গ: Contact gap সসীম।
- ঘ: Arc-এর রোধ শূন্য নয়, বরং রোধ বাড়ানোই লক্ষ্য।

---

### ১৫. A Buchholz relay is used for:

- ক. Transmission line distance protection
- **খ. Gas/oil fault protection in oil-filled transformers** ✅
- গ. Feeder overcurrent protection
- ঘ. Generator loss-of-excitation protection

**ব্যাখ্যা:** Buchholz relay হলো gas-actuated relay, যা conservator সহ oil-immersed transformer-এর main tank ও conservator-এর মাঝের পাইপে বসে। ছোট internal fault-এ তেল ভেঙে ধীরে গ্যাস জমলে alarm দেয়। বড় fault-এ তেলের তীব্র প্রবাহে trip করে।

**ভুল অপশন:**
- ক: এর জন্য distance (impedance/mho) relay।
- গ: এর জন্য overcurrent relay (যেমন IDMT)।
- ঘ: এর জন্য সাধারণত offset mho relay।

---

### ১৬. Base-load power plants are characterized by:

- ক. Frequent start-stop operation
- **খ. Continuous operation at high efficiency** ✅
- গ. Lowest capital cost
- ঘ. Operation only during peak hours

**ব্যাখ্যা:** Base load হলো সারাক্ষণ বিদ্যমান ন্যূনতম চাহিদা। এটি মেটাতে কম running cost ও উচ্চ load factor-এর কেন্দ্র একটানা চালানো হয়, যেমন nuclear ও বড় coal বা combined-cycle কেন্দ্র।

**ভুল অপশন:**
- ক ও ঘ: এগুলো peak-load কেন্দ্রের বৈশিষ্ট্য।
- গ: Base-load কেন্দ্রের capital cost সাধারণত বেশি, running cost কম।

---

### ১৭. In a nuclear reactor, control rods:

- ক. Slow down fast neutrons
- **খ. Absorb excess neutrons to control chain reaction** ✅
- গ. Transfer heat to steam
- ঘ. Reflect core radiation

**ব্যাখ্যা:** Control rod তৈরি হয় boron, cadmium বা hafnium-এর মতো neutron শোষক পদার্থে। Rod ভেতরে ঢোকালে reaction কমে, বের করলে বাড়ে।

**ভুল অপশন:**
- ক: এটি moderator-এর কাজ (পানি, heavy water, graphite)।
- গ: এটি coolant-এর কাজ।
- ঘ: Neutron ফেরত পাঠায় reflector।

---

### ১৮. Barrier potential of a silicon PN junction diode at room temperature is roughly:

- ক. 0.1 V
- খ. 0.3 V
- **গ. 0.7 V** ✅
- ঘ. 1.2 V

**ব্যাখ্যা:** Silicon diode-এর barrier potential প্রায় 0.6–0.7 V, পরীক্ষায় 0.7 V ধরা হয়। তাপমাত্রা 1°C বাড়লে এটি প্রায় 2 mV কমে।

**ভুল অপশন:**
- ক: Silicon বা germanium কোনোটিরই প্রচলিত মান নয়।
- খ: Germanium diode-এর মান।
- ঘ: 1.2 V হলো silicon-এর band gap (প্রায় 1.12 eV)-এর কাছাকাছি সংখ্যা, barrier potential নয়।

---

### ১৯. A Zener diode operates as a voltage regulator in:

- ক. Forward bias
- **খ. Reverse breakdown region** ✅
- গ. Cutoff region
- ঘ. Saturation region

**ব্যাখ্যা:** Reverse breakdown অঞ্চলে কারেন্ট অনেকটা বদলালেও Zener-এর দুই প্রান্তের ভোল্টেজ প্রায় V_Z-এ স্থির থাকে। সিরিজ রোধ দিয়ে কারেন্ট সীমিত রাখতে হয়।

**ভুল অপশন:**
- ক: Forward bias-এ এটি সাধারণ diode-এর মতো আচরণ করে।
- গ ও ঘ: এগুলো মূলত transistor-এর operating region।

---

### ২০. A MOSFET is primarily a:

- ক. Current-controlled bipolar device
- **খ. Voltage-controlled unipolar device** ✅
- গ. Current-controlled unipolar device
- ঘ. Voltage-controlled bipolar device

**ব্যাখ্যা:** MOSFET-এ gate voltage (V_GS) channel নিয়ন্ত্রণ করে। Gate oxide দিয়ে অন্তরিত, তাই DC gate current প্রায় শূন্য। পরিবাহনে এক ধরনের carrier অংশ নেয় (n-channel-এ electron, p-channel-এ hole)।

**ভুল অপশন:**
- ক: এটি BJT।
- গ: MOSFET কারেন্ট দিয়ে নিয়ন্ত্রিত নয়।
- ঘ: MOSFET bipolar নয়। Voltage-controlled bipolar আচরণের উদাহরণ IGBT।

---

### ২১. Ideal op-amp input impedance is:

- ক. Zero
- খ. Equal to R_f
- **গ. Infinite** ✅
- ঘ. Equal to R_(in)

**ব্যাখ্যা:** আদর্শ op-amp-এর বৈশিষ্ট্য: অসীম input impedance, শূন্য output impedance, অসীম open-loop gain, অসীম bandwidth ও CMRR। অসীম input impedance-এর কারণে input terminal-এ কোনো কারেন্ট ঢোকে না।

**ভুল অপশন:**
- ক: শূন্য হলো আদর্শ output impedance।
- খ: R_f বাইরের feedback রোধ।
- ঘ: R_in দিয়ে inverting amplifier circuit-এর input রোধ ঠিক হয়, op-amp-এর নিজের নয়।

---

### ২২. Conduction angle of a Class A amplifier in degree:

- ক. 90
- খ. 180
- গ. 270
- **ঘ. 360** ✅

**ব্যাখ্যা:** Class A-তে Q-point এমনভাবে রাখা হয় যে input-এর পুরো চক্রে transistor ON থাকে। এতে distortion কম, কিন্তু দক্ষতা কম (series-fed-এ সর্বোচ্চ 25%, transformer-coupled-এ 50%)।

**ভুল অপশন:**
- ক: 180°-এর কম হলে Class C।
- খ: Class B।
- গ: 180° ও 360°-এর মাঝে হলে Class AB।

---

### ২৩. An SCR is a:

- ক. Bidirectional voltage-controlled switch
- **খ. Unidirectional latching thyristor controlled in forward bias** ✅
- গ. Normally-on depletion device
- ঘ. Linear small-signal amplifier

**ব্যাখ্যা:** SCR চার স্তরের (PNPN) তিন টার্মিনালের device। Forward bias অবস্থায় gate pulse দিলে ON হয় এবং latch করে থাকে, তখন gate সরালেও বন্ধ হয় না। Anode current holding current-এর নিচে নামলে বন্ধ হয়।

**ভুল অপশন:**
- ক: Bidirectional thyristor হলো TRIAC।
- গ: SCR স্বাভাবিকভাবে OFF থাকে।
- ঘ: SCR switch হিসেবে কাজ করে, linear amplifier নয়।

---

### ২৪. A Buck DC-DC converter produces an output voltage that is:

- ক. Greater than input voltage
- **খ. Less than or equal to input voltage** ✅
- গ. Always negative
- ঘ. Purely sinusoida

**ব্যাখ্যা:** Buck হলো step-down converter। আদর্শ অবস্থায় (continuous conduction mode) output = duty cycle × input।

**সমাধান:**

```text
V_o = D × V_in
0 ≤ D ≤ 1
সুতরাং 0 ≤ V_o ≤ V_in
```

**যাচাই:** V_in = 12 V ও D = 0.5 হলে V_o = 6 V। D = 1 হলে V_o = 12 V।

**ভুল অপশন:**
- ক: এটি Boost converter।
- গ: Output polarity উল্টায় Buck-Boost ও Ćuk converter।
- ঘ: Output DC। Sinusoidal output দেয় inverter।

---

### ২৫. Which pair represents universal logic gates?

- ক. AND, OR
- খ. XOR, XNOR
- **গ. NAND, NOR** ✅
- ঘ. NOT, Buffer

**ব্যাখ্যা:** শুধু NAND অথবা শুধু NOR দিয়ে যেকোনো Boolean function বানানো যায়। যেমন NAND দিয়ে: NOT = (A·A)', AND = NAND-এর পরে NOT, OR = (A'·B')'।

**ভুল অপশন:**
- ক: AND ও OR দিয়ে NOT বানানো যায় না।
- খ: XOR ও XNOR একা universal নয়।
- ঘ: এগুলো এক input-এর gate, AND/OR বানাতে পারে না।

---

### ২৬. In Boolean algebra, A + A' equals:

- ক. 0
- **খ. 1** ✅
- গ. A
- ঘ. A'

**ব্যাখ্যা:** এটি Complement Law। A ও A'-এর একটি সবসময় 1, তাই OR করলে ফল 1।

**সমাধান:**

```text
A = 0 হলে: 0 + 1 = 1
A = 1 হলে: 1 + 0 = 1
```

**যাচাই:** সম্ভাব্য দুটি মানেই ফল 1।

**ভুল অপশন:**
- ক: A · A' = 0 (AND-এর ক্ষেত্রে)।
- গ ও ঘ: ফল A-র মানের উপর নির্ভর করে না।

---

### ২৭. An SR flip-flop has an invalid/indeterminate state when:

- ক. S=0, R=0
- খ. S=1, R=0
- গ. S=0, R=1
- **ঘ. S=1, R=1** ✅

**ব্যাখ্যা:** S=R=1 মানে একই সাথে set ও reset করার নির্দেশ। NOR latch-এ তখন Q ও Q' দুটোই 0 হয়। এরপর দুই input একসাথে 0 করলে পরের অবস্থা অনিশ্চিত।

⚠️ **নোট:** উত্তরটি standard (active-HIGH বা NOR-ভিত্তিক) SR-এর জন্য। NAND-ভিত্তিক active-LOW latch-এ invalid অবস্থা S̄=0, R̄=0। প্রশ্নে ধরন বলা না থাকলে standard SR ধরা হয়।

**ভুল অপশন:**
- ক: আগের অবস্থা বজায় থাকে (no change)।
- খ: Set, Q = 1।
- গ: Reset, Q = 0।

---

### ২৮. According to the Nyquist sampling theorem, sampling frequency fₛ must be at least:

- ক. fmax/2
- খ. fmax
- **গ. 2fmax** ✅
- ঘ. 4fmax

**ব্যাখ্যা:** Band-limited signal পুনর্গঠন করতে সর্বোচ্চ frequency-র অন্তত দ্বিগুণ হারে sample নিতে হয়। 2fmax-কে Nyquist rate বলে।

⚠️ **নোট:** কঠোর তাত্ত্বিকভাবে fmax-এ sinusoidal উপাদান থাকলে fₛ > 2fmax প্রয়োজন। MCQ-তে "at least 2fmax"-ই প্রচলিত উত্তর।

**ভুল অপশন:**
- ক ও খ: Aliasing হবে।
- ঘ: কাজ করবে, কিন্তু ন্যূনতম শর্ত নয়।

---

### ২৯. In a unity-feedback system, steady-state error for a step input is:

- ক. 1/Kp
- **খ. 1/(1+Kp)** ✅
- গ. 1/Kv
- ঘ. 1/Ka

**ব্যাখ্যা:** Final value theorem থেকে পাওয়া যায়। Kp = lim G(s) (s → 0) হলো position error constant। সূত্রটি unit step ও stable closed-loop system-এর জন্য।

**সমাধান:**

```text
E(s) = R(s) / [1 + G(s)]
R(s) = 1/s

e_ss = lim (s→0) s × E(s)
e_ss = lim (s→0) s × (1/s) / [1 + G(s)]
e_ss = 1 / [1 + lim (s→0) G(s)]
e_ss = 1 / (1 + Kp)
```

⚠️ **নোট:** Step-এর মান A হলে e_ss = A/(1+Kp)।

**যাচাই:** G(s) = 9/(s+1) হলে Kp = 9 এবং e_ss = 0.1। Closed-loop DC gain = 9/10 = 0.9, তাই error = 1 − 0.9 = 0.1।

**ভুল অপশন:**
- ক: "1+" অংশটি বাদ পড়েছে।
- গ: Ramp input-এর error।
- ঘ: Parabolic input-এর error।

---

### ৩০. In 8086 microprocessor, the instruction pointer (IP) holds:

- ক. Top of stack address
- **খ. Offset address of the next instruction** ✅
- গ. Arithmetic flag status
- ঘ. Segment base address

**ব্যাখ্যা:** IP হলো 16-bit register, যা code segment-এর ভেতরে পরবর্তী instruction-এর offset রাখে। Physical address = CS × 10H + IP। যেমন CS = 2000H ও IP = 0100H হলে address = 20100H।

**ভুল অপশন:**
- ক: Stack-এর top-এর offset রাখে SP।
- গ: Flag status থাকে Flag register-এ।
- ঘ: Segment base থাকে CS, DS, SS, ES-এ।

---

### ৩১. Which transmission medium has the highest bandwidth?

- ক. Twisted pair cable
- খ. Coaxial cable
- **গ. Optical fiber** ✅
- ঘ. Microwave link

**ব্যাখ্যা:** Optical fiber-এ আলোর carrier frequency প্রায় 10¹⁴ Hz মাত্রার, তাই এর bandwidth THz পর্যায়ের।

**ভুল অপশন:**
- ক: তিনটি তারের মাধ্যমের মধ্যে সবচেয়ে কম।
- খ: Twisted pair-এর চেয়ে বেশি, কিন্তু fiber-এর চেয়ে অনেক কম।
- ঘ: GHz পর্যায়ের, fiber-এর তুলনায় কম।

---

### ৩২. Optical fiber works on the principle of:

- **ক. Total internal reflection** ✅
- খ. Diffraction
- গ. Polarization
- ঘ. Doppler effect

**ব্যাখ্যা:** Core-এর refractive index (n₁) cladding-এর (n₂) চেয়ে বেশি। আলো critical angle-এর চেয়ে বড় কোণে আপতিত হলে পুরোটা core-এর ভেতরে প্রতিফলিত হয়। sin θc = n₂/n₁।

**ভুল অপশন:**
- খ: Diffraction হলো বাধার কিনারায় আলোর বেঁকে যাওয়া।
- গ: Polarization আলোর কম্পনের দিক সংক্রান্ত।
- ঘ: Doppler effect আপেক্ষিক গতির কারণে frequency পরিবর্তন।

---

### ৩৩. Which transmission medium is immune to electromagnetic interference (EMI)?

- ক. Coaxial cable
- খ. Twisted pair
- **গ. Optical fiber** ✅
- ঘ. Open-wire line

**ব্যাখ্যা:** Fiber কাচ বা plastic-এর অপরিবাহী মাধ্যম এবং সংকেত যায় আলো হিসেবে। তাই বাইরের তড়িৎচৌম্বক ক্ষেত্র এতে noise আবিষ্ট করতে পারে না।

**ভুল অপশন:**
- ক: Shield EMI কমায়, পুরোপুরি দূর করে না।
- খ: Twisting EMI কমায়, কিন্তু immune নয়।
- ঘ: খোলা তার সবচেয়ে বেশি EMI-প্রবণ।

---

### ৩৪. Attenuation in an optical fiber mainly increases due to:

- ক. Thermal noise
- **খ. Absorption and scattering** ✅
- গ. Crosstalk
- ঘ. Skin effect

**ব্যাখ্যা:** কাচের অপদ্রব্য (যেমন OH⁻ আয়ন) আলো শোষণ করে। কাচের ঘনত্বের ক্ষুদ্র তারতম্যে Rayleigh scattering হয়, যা 1/λ⁴-এর সমানুপাতিক। Bending-ও অতিরিক্ত loss ঘটায়।

**ভুল অপশন:**
- ক: Thermal noise receiver-এর noise, signal attenuation নয়।
- গ: Crosstalk এক channel থেকে অন্যটিতে সংকেত ঢোকা।
- ঘ: Skin effect ধাতব পরিবাহীতে ঘটে।

---

### ৩৫. Wavelength division multiplexing (WDM) is mainly used in:

- ক. AM radio
- **খ. Fiber optic communication** ✅
- গ. Analog TV
- ঘ. DC power lines

**ব্যাখ্যা:** WDM-এ ভিন্ন ভিন্ন wavelength-এর আলোতে আলাদা data একই fiber দিয়ে পাঠানো হয়। এর দুটি প্রধান ধরন CWDM ও DWDM। ধারণাগতভাবে এটি optical অঞ্চলের FDM।

**ভুল অপশন:**
- ক ও গ: এগুলোতে frequency division ব্যবহার হয়।
- ঘ: DC line-এ wavelength বা carrier ভাগের এই পদ্ধতি প্রযোজ্য নয়।

---

### ৩৬. In Amplitude Modulation (AM), the carrier wave itself contains:

- ক. Full message information
- খ. Half of the message information
- **গ. No message information** ✅
- ঘ. Only phase information

**ব্যাখ্যা:** AM spectrum-এ একটি carrier ও দুটি sideband থাকে। Message থাকে শুধু sideband-এ, প্রতিটিতে পূর্ণ তথ্য। Single-tone modulation-এ m = 1 হলেও মোট ক্ষমতার দুই-তৃতীয়াংশ carrier-এ অপচয় হয়।

**ভুল অপশন:**
- ক ও খ: Carrier-এর amplitude ও frequency উপাদান message-এর সাথে বদলায় না।
- ঘ: AM-এ phase-এ কোনো message রাখা হয় না।

---

### ৩৭. Which analog modulation requires the least bandwidth?

- ক. AM
- খ. DSB-FC
- **গ. SSB** ✅
- ঘ. Wideband FM

**ব্যাখ্যা:** SSB কেবল একটি sideband পাঠায়, তাই bandwidth message-এর সর্বোচ্চ frequency fm-এর সমান।

| পদ্ধতি | Bandwidth |
|---|---|
| AM / DSB-FC | 2fm |
| SSB | fm |
| Wideband FM | প্রায় 2(Δf + fm) (Carson's rule) |

**ভুল অপশন:**
- ক ও খ: প্রচলিত AM আসলে DSB-FC, উভয়ের bandwidth 2fm।
- ঘ: সবচেয়ে বেশি bandwidth লাগে।

---

### ৩৮. Aliasing occurs in sampling when:

- ক. fₛ > 2fmax
- **খ. fₛ < 2fmax** ✅
- গ. fₛ = 10fmax
- ঘ. Signal is DC

**ব্যাখ্যা:** Sampling rate Nyquist rate-এর কম হলে spectrum-এর কপিগুলো একে অপরের উপর পড়ে। তখন উচ্চ frequency কম frequency হিসেবে দেখা দেয়। এটি ঠেকাতে sampling-এর আগে anti-aliasing low-pass filter দেওয়া হয়।

**ভুল অপশন:**
- ক ও গ: Nyquist শর্ত পূরণ হয়, aliasing হয় না।
- ঘ: DC-র frequency শূন্য।

---

### ৩৯. Which digital modulation scheme carries 2 bits per symbol?

- ক. BPSK
- **খ. QPSK** ✅
- গ. ASK
- ঘ. OOK

**ব্যাখ্যা:** QPSK-তে চারটি phase থাকে (যেমন 45°, 135°, 225°, 315°)। প্রতিটি phase দুটি bit বোঝায়: 00, 01, 11, 10।

**সমাধান:**

```text
bits per symbol = log₂M
QPSK-তে M = 4
bits = log₂4
bits = 2
```

**যাচাই:** 2² = 4টি symbol

**ভুল অপশন:**
- ক: BPSK-তে 1 bit।
- গ: Binary ASK-তে 1 bit (M-ary ASK-তে বেশি হতে পারে)।
- ঘ: OOK-তে 1 bit।

---

### ৪০. A full-wave rectifier has a theoretical maximum efficiency of about:

- ক. 40.6%
- খ. 50%
- **গ. 81.2%** ✅
- ঘ. 100%

**ব্যাখ্যা:** Rectification efficiency হলো DC output power ও AC input power-এর অনুপাত। আদর্শ diode ধরলে (diode-এর রোধ শূন্য) সর্বোচ্চ মান পাওয়া যায়।

**সমাধান:**

```text
I_dc = 2Im / π
I_rms = Im / √2

η = P_dc / P_ac
η = (I_dc² R_L) / (I_rms² R_L)
η = (4Im² / π²) / (Im² / 2)
η = 8 / π²
η = 0.8106
η ≈ 81.06%
```

⚠️ **নোট:** নিখুঁত মান 81.06%। অনেক পাঠ্যবই আসন্ন হিসাবের কারণে 81.2% লেখে, তাই অপশন গ-ই উদ্দিষ্ট উত্তর।

**যাচাই:** Half-wave-এর আদর্শ দক্ষতা 4/π² = 40.53%। Full-wave তার দ্বিগুণ, 81.06%।

**ভুল অপশন:**
- ক: Half-wave rectifier-এর পাঠ্যবইয়ের মান।
- খ: Rectifier efficiency-র প্রচলিত মান নয়।
- ঘ: Output-এ ripple থাকে, তাই এই সংজ্ঞায় 100% হয় না।
