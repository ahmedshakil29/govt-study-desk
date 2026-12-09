# ch11-ET & Big Data - Part 1

# 🤖 Emerging Technologies and Big Data — Part 1

### AI, Machine Learning, Deep Learning, NLP, Computer Vision, Generative AI ও AI Ethics

> **লক্ষ্য:** Bangladesh Bank Assistant Director (ICT) Preliminary MCQ (Negative marking: ভুল উত্তরে −0.25)
> **এই Part-এ আছে:** Section 1–5 + Quick Revision + ২০টি MCQ
> **Source:** নিজের জ্ঞান (Book/PDF দেওয়া হয়নি)। যেখানে নিশ্চিত নই বা মতভেদ আছে সেখানে ⚠️ দেওয়া হয়েছে।

---

## 📑 সূচিপত্র

1. [Artificial Intelligence](#section-1-artificial-intelligence)
2. [Machine Learning](#section-2-machine-learning)
3. [Deep Learning ও Neural Network](#section-3-deep-learning-ও-neural-network)
4. [NLP ও Computer Vision](#section-4-nlp-ও-computer-vision)
5. [Generative AI, LLM ও AI Ethics](#section-5-generative-ai-llm-ও-ai-ethics)
6. [Quick Revision ও Memory Tricks](#quick-revision-ও-memory-tricks-part-1)
7. [Important MCQs (২০টি)](#important-mcqs--part-1)

---

# Section 1: Artificial Intelligence

## 1.1 Introduction

**Artificial Intelligence (AI)** হলো কম্পিউটার বিজ্ঞানের সেই শাখা, যেখানে মেশিনকে এমনভাবে তৈরি করা হয় যাতে সে সাধারণত **মানুষের বুদ্ধিমত্তা প্রয়োজন হয় এমন কাজ** (শেখা, যুক্তি করা, সমস্যা সমাধান, ভাষা বোঝা, সিদ্ধান্ত নেওয়া) করতে পারে।

### 📜 গুরুত্বপূর্ণ ইতিহাস (MCQ-তে আসে)

| সাল            | ঘটনা                                                                                                                 |
| -------------- | -------------------------------------------------------------------------------------------------------------------- |
| **1950**       | **Alan Turing** — _"Computing Machinery and Intelligence"_ পেপারে **Turing Test** প্রস্তাব                           |
| **1956**       | **Dartmouth Conference** — **John McCarthy** "Artificial Intelligence" শব্দটি চালু করেন; এটিই AI-এর জন্মবর্ষ ধরা হয় |
| 1966           | **ELIZA** — প্রথম দিকের chatbot (Joseph Weizenbaum)                                                                  |
| 1997           | IBM **Deep Blue** দাবায় Garry Kasparov-কে হারায়                                                                    |
| 2011           | IBM **Watson** — Jeopardy! জেতে                                                                                      |
| 2016           | Google DeepMind-এর **AlphaGo** — Lee Sedol-কে Go-তে হারায়                                                           |
| 2017           | **Transformer** architecture (Google, "Attention Is All You Need")                                                   |
| 2022 (নভেম্বর) | **ChatGPT** চালু — Generative AI জনপ্রিয় হয়                                                                        |

> **Turing Test:** যদি একজন মানুষ প্রশ্ন করে বুঝতে না পারে যে উত্তরদাতা মেশিন না মানুষ, তাহলে মেশিনটি "বুদ্ধিমান" ধরা হবে।
> ⚠️ **Trap:** Turing Test-এর প্রবর্তক **Alan Turing**, কিন্তু "AI" শব্দের প্রবর্তক **John McCarthy**।

## 1.2 Types of AI

### (ক) ক্ষমতা অনুযায়ী (Capability-based)

| Type                             | ব্যাখ্যা                                                                                | অবস্থা             |
| -------------------------------- | --------------------------------------------------------------------------------------- | ------------------ |
| **Narrow AI (ANI / Weak AI)**    | নির্দিষ্ট একটি কাজে দক্ষ (Siri, Face ID, Recommendation, ChatGPT-ও এই শ্রেণিতে ধরা হয়) | ✅ **আজকের সব AI** |
| **General AI (AGI / Strong AI)** | মানুষের মতো যেকোনো বুদ্ধিবৃত্তিক কাজ শিখতে ও করতে পারবে                                 | ❌ এখনো তৈরি হয়নি |
| **Super AI (ASI)**               | মানুষের বুদ্ধিকে সব ক্ষেত্রে ছাড়িয়ে যাবে                                              | ❌ তাত্ত্বিক       |

### (খ) কার্যকারিতা অনুযায়ী (Functionality-based, Arend Hintze)

| Type                 | বৈশিষ্ট্য                                        | উদাহরণ                                    |
| -------------------- | ------------------------------------------------ | ----------------------------------------- |
| **Reactive Machine** | কোনো স্মৃতি নেই, শুধু বর্তমান input-এ সাড়া দেয় | **Deep Blue**                             |
| **Limited Memory**   | অতীত ডেটা কিছুটা সময়ের জন্য ব্যবহার করে         | Self-driving car, বর্তমান chatbot/ML মডেল |
| **Theory of Mind**   | মানুষের আবেগ, উদ্দেশ্য বুঝবে                     | ❌ গবেষণা পর্যায়ে                        |
| **Self-aware**       | নিজের অস্তিত্ব সম্পর্কে সচেতন                    | ❌ কাল্পনিক                               |

> ⚠️ **Exam Trap:** "বর্তমানে ব্যবহৃত বেশিরভাগ AI কোন ধরনের?" → **Narrow AI** এবং **Limited Memory**। "Self-aware AI আছে" — **ভুল**।

## 1.3 Search Algorithms in AI

AI-তে সমস্যাকে **State Space**-এর (Initial state → Goal state) গ্রাফ/ট্রি হিসেবে ধরে সমাধান খোঁজা হয়।

### Uninformed (Blind) Search — Goal সম্পর্কে অতিরিক্ত তথ্য ব্যবহার করে না

| Algorithm                       | Data Structure               | বৈশিষ্ট্য                                                                   |
| ------------------------------- | ---------------------------- | --------------------------------------------------------------------------- |
| **BFS** (Breadth-First)         | **Queue (FIFO)**             | Level by level; **Complete**; সব step cost সমান হলে **Optimal**; Space বেশি |
| **DFS** (Depth-First)           | **Stack (LIFO)** / Recursion | গভীরে আগে যায়; Space কম; **Optimal নয়**, infinite depth-এ আটকে যেতে পারে  |
| **UCS** (Uniform Cost)          | Priority Queue               | সর্বনিম্ন **path cost g(n)** অনুযায়ী; Optimal                              |
| **DLS** (Depth-Limited)         | Stack                        | DFS + depth limit                                                           |
| **IDDFS** (Iterative Deepening) | Stack                        | BFS-এর completeness + DFS-এর কম space                                       |

### Complexity তুলনা (b = branching factor, d = goal depth, m = max depth)

| Algorithm | Time           | Space      | Complete?           | Optimal?           |
| --------- | -------------- | ---------- | ------------------- | ------------------ |
| BFS       | O(b^d)         | O(b^d)     | হ্যাঁ               | হ্যাঁ (equal cost) |
| DFS       | O(b^m)         | **O(b·m)** | না (infinite depth) | না                 |
| UCS       | O(b^(1+C\*/ε)) | একই        | হ্যাঁ               | হ্যাঁ              |
| IDDFS     | O(b^d)         | O(b·d)     | হ্যাঁ               | হ্যাঁ (equal cost) |

### Informed (Heuristic) Search — Heuristic function **h(n)** ব্যবহার করে

| Algorithm                | Evaluation Function    | মন্তব্য                                                                                  |
| ------------------------ | ---------------------- | ---------------------------------------------------------------------------------------- |
| **Greedy Best-First**    | **f(n) = h(n)**        | শুধু goal-এর কাছাকাছি দেখে; Optimal **নয়**                                              |
| **A\***                  | **f(n) = g(n) + h(n)** | g = শুরু থেকে এ পর্যন্ত খরচ, h = goal পর্যন্ত আনুমানিক খরচ; **h admissible** হলে Optimal |
| **Hill Climbing**        | local improvement      | **Local maxima**-য় আটকে যেতে পারে                                                       |
| **Simulated Annealing**  | probabilistic          | local maxima থেকে বের হতে পারে                                                           |
| **Minimax / Alpha-Beta** | —                      | দুই-খেলোয়াড়ের গেমে (দাবা) ব্যবহৃত; Alpha-Beta pruning অপ্রয়োজনীয় branch কাটে         |

```text
A* ধারণা:   f(n) = g(n) + h(n)
Admissible heuristic:  h(n) ≤ আসল খরচ  (কখনো overestimate করে না)
```

```mermaid
flowchart TD
    S[Search Algorithms] --> U[Uninformed / Blind]
    S --> I[Informed / Heuristic]
    U --> BFS[BFS - Queue]
    U --> DFS[DFS - Stack]
    U --> UCS[UCS - Priority Queue]
    I --> G[Greedy Best-First: f=h]
    I --> A[A*: f=g+h]
    I --> H[Hill Climbing]
```

## 1.4 Expert System

**Definition:** _An Expert System is an AI program that emulates the decision-making ability of a human expert in a specific domain using a knowledge base and inference rules._
→ নির্দিষ্ট বিষয়ে **মানব বিশেষজ্ঞের মতো সিদ্ধান্ত** দেয়।

### Components

| Component                 | কাজ                                                           |
| ------------------------- | ------------------------------------------------------------- |
| **Knowledge Base**        | Domain-এর facts ও **IF–THEN rules**                           |
| **Inference Engine**      | Rule প্রয়োগ করে নতুন সিদ্ধান্ত/উপসংহার টানে (**"মস্তিষ্ক"**) |
| **User Interface**        | ব্যবহারকারীর সাথে যোগাযোগ                                     |
| **Explanation Facility**  | কেন এই সিদ্ধান্ত—তা ব্যাখ্যা করে                              |
| **Knowledge Acquisition** | বিশেষজ্ঞ থেকে জ্ঞান সংগ্রহ                                    |

### Inference Strategy

|           | **Forward Chaining**              | **Backward Chaining**                       |
| --------- | --------------------------------- | ------------------------------------------- |
| Driven by | **Data-driven** (facts থেকে শুরু) | **Goal-driven** (hypothesis/goal থেকে শুরু) |
| দিক       | Facts → Conclusion                | Goal → প্রমাণ খোঁজে                         |
| উদাহরণ    | Monitoring, planning              | **Diagnosis (MYCIN)**                       |

### বিখ্যাত Expert Systems

- **MYCIN** — ব্যাকটেরিয়া সংক্রমণ নির্ণয় ও antibiotic প্রস্তাব (Stanford, 1970s)
- **DENDRAL** — রসায়নে অণুর গঠন নির্ণয়
- **XCON (R1)** — DEC কম্পিউটার configuration
- ভাষা/টুল: **LISP, PROLOG, CLIPS**

> ⚠️ **Trap:** Expert System **নিজে শেখে না** (Machine Learning নয়); rule হাতে লিখে দিতে হয়। এর সীমাবদ্ধতা: common sense নেই, নতুন পরিস্থিতিতে দুর্বল (**brittle**)।

---

# Section 2: Machine Learning

## 2.1 Introduction

**Machine Learning (ML):** _A subset of AI in which systems learn patterns from data and improve performance without being explicitly programmed._ (Arthur Samuel, 1959 — "Machine Learning" শব্দ)
→ **স্পষ্ট প্রোগ্রাম না লিখেও ডেটা থেকে শেখে।**

```text
AI  ⊃  Machine Learning  ⊃  Deep Learning
(বৃহত্তম)                      (সবচেয়ে ছোট)
```

## 2.2 Types of Machine Learning

| Type                | ডেটা                                   | লক্ষ্য                              | উদাহরণ                                     |
| ------------------- | -------------------------------------- | ----------------------------------- | ------------------------------------------ |
| **Supervised**      | **Labeled** data (input + সঠিক output) | Output predict করা                  | Spam detection, house price, loan default  |
| **Unsupervised**    | **Unlabeled** data                     | লুকানো pattern/structure খোঁজা      | Customer segmentation, anomaly detection   |
| **Semi-supervised** | অল্প labeled + অনেক unlabeled          | Label খরচ কমানো                     | Medical image, web content classification  |
| **Reinforcement**   | **Reward/Penalty** (label নেই)         | Policy শিখে মোট reward সর্বোচ্চ করা | Game AI (AlphaGo), robot, self-driving     |
| _Self-supervised_   | ডেটা থেকেই label তৈরি                  | Representation শেখা                 | **LLM pre-training** (পরবর্তী শব্দ অনুমান) |

### Supervised → দুই ভাগ

|           | **Classification**                                        | **Regression**                  |
| --------- | --------------------------------------------------------- | ------------------------------- |
| Output    | **Discrete category/class**                               | **Continuous number**           |
| উদাহরণ    | Spam/Not spam, Fraud/Genuine                              | বাড়ির দাম, তাপমাত্রা           |
| Algorithm | Logistic Regression, SVM, KNN, Decision Tree, Naive Bayes | Linear Regression, Ridge, Lasso |
| Metric    | Accuracy, Precision, Recall, F1                           | MSE, RMSE, MAE, R²              |

### Unsupervised → প্রধান কাজ

| কাজ                          | ব্যাখ্যা                 | Algorithm                         |
| ---------------------------- | ------------------------ | --------------------------------- |
| **Clustering**               | একই ধরনের ডেটা গ্রুপ করা | **K-Means**, Hierarchical, DBSCAN |
| **Association**              | "A কিনলে B-ও কেনে"       | **Apriori**, FP-Growth            |
| **Dimensionality Reduction** | Feature কমানো            | **PCA**, t-SNE                    |
| **Anomaly Detection**        | অস্বাভাবিক ডেটা শনাক্ত   | Isolation Forest                  |

### Reinforcement Learning-এর উপাদান

```text
Agent ──action──▶ Environment
  ▲                   │
  └──state, reward────┘
```

- **Agent, Environment, State, Action, Reward, Policy**
- **Q-Learning:** model-free RL; Q-table-এ প্রতিটি (state, action)-এর মান রাখে
  `Q(s,a) ← Q(s,a) + α [ r + γ·max Q(s',a') − Q(s,a) ]`
  (α = learning rate, γ = discount factor)

## 2.3 Overfitting, Underfitting ও Bias–Variance

|                 | **Overfitting**                                 | **Underfitting**            |
| --------------- | ----------------------------------------------- | --------------------------- |
| সমস্যা          | Training data **মুখস্থ** করে ফেলে, noise-ও শেখে | Pattern-ই ধরতে পারে না      |
| Training error  | **খুব কম**                                      | **বেশি**                    |
| Test error      | **বেশি**                                        | **বেশি**                    |
| Bias / Variance | Low Bias, **High Variance**                     | **High Bias**, Low Variance |
| কারণ            | অতিরিক্ত জটিল মডেল, কম ডেটা                     | অতিরিক্ত সরল মডেল           |

### Overfitting প্রতিরোধ

- আরও ডেটা, **Cross-validation**
- **Regularization:** **L1 (Lasso)** — কিছু weight ০ করে (feature selection); **L2 (Ridge)** — weight ছোট রাখে
- **Dropout** (Neural Network), **Early stopping**, মডেল সরল করা, **Pruning** (Decision Tree)
- **Ensemble** (Random Forest)

### Cross-Validation ও Data Split

- **Train / Validation / Test** — Training-এ শেখা, Validation-এ tuning, Test-এ চূড়ান্ত মূল্যায়ন (Test data আগে ব্যবহার করা যাবে না)
- **k-fold CV:** ডেটাকে k ভাগে ভাগ করে k বার train/test; গড় ফলাফল নেয়

> **Bias–Variance Tradeoff:** মডেল জটিল করলে Bias কমে কিন্তু Variance বাড়ে। লক্ষ্য — **মাঝামাঝি ভারসাম্য**।

## 2.4 Common Algorithms (দ্রুত তুলনা)

| Algorithm                        | Type                            | মূল ধারণা                                                                 | মনে রাখার বিষয়                                |
| -------------------------------- | ------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------- |
| **Linear Regression**            | Supervised – Regression         | সরলরেখা `y = mx + c`                                                      | Continuous মান predict                         |
| **Logistic Regression**          | Supervised – **Classification** | **Sigmoid** দিয়ে probability (0–1)                                       | ⚠️ নামে "Regression" হলেও **Classification**   |
| **Decision Tree**                | Supervised (উভয়)               | Tree-আকারে IF–ELSE; **Gini / Entropy / Information Gain**                 | সহজে বোঝা যায়, overfit করে                    |
| **Random Forest**                | Ensemble (**Bagging**)          | অনেক Decision Tree-র ভোট                                                  | Overfitting কমায়                              |
| **SVM**                          | Supervised                      | দুই class-এর মাঝে **সর্বোচ্চ margin**-এর **hyperplane**; **Kernel trick** | High-dimension-এ ভালো                          |
| **KNN**                          | Supervised                      | কাছের k প্রতিবেশীর ভোট                                                    | **Lazy learner** (training নেই, predict-এ ধীর) |
| **Naive Bayes**                  | Supervised                      | **Bayes' Theorem** + feature স্বাধীন ধরে নেওয়া                           | Spam filter, text classification               |
| **K-Means**                      | **Unsupervised**                | k সংখ্যক cluster, centroid-এর কাছাকাছি গ্রুপ                              | **k আগে ঠিক করতে হয়**                         |
| **PCA**                          | Unsupervised                    | Dimensionality reduction                                                  | Variance সর্বোচ্চ রাখে                         |
| **Apriori**                      | Unsupervised                    | Association rule                                                          | Market basket                                  |
| **Q-Learning**                   | **Reinforcement**               | Reward-ভিত্তিক শেখা                                                       | Model-free                                     |
| **Boosting** (AdaBoost, XGBoost) | Ensemble                        | আগের ভুল শুধরে ক্রমান্বয়ে মডেল                                           | Bagging-এর বিপরীতে sequential                  |

> **Bagging vs Boosting:** Bagging = **parallel**, variance কমায় (Random Forest)। Boosting = **sequential**, bias কমায় (XGBoost)।

## 2.5 Evaluation Metrics

### Confusion Matrix

|                     | **Predicted Positive** | **Predicted Negative** |
| ------------------- | ---------------------- | ---------------------- |
| **Actual Positive** | **TP**                 | **FN**                 |
| **Actual Negative** | **FP**                 | **TN**                 |

### Formulas

```text
Accuracy  = (TP + TN) / (TP + TN + FP + FN)
Precision = TP / (TP + FP)          ← "যা Positive বললাম, তার কত ঠিক?"
Recall    = TP / (TP + FN)          ← "আসল Positive-এর কত ধরতে পারলাম?" (Sensitivity / TPR)
F1 Score  = 2 × (Precision × Recall) / (Precision + Recall)   [Harmonic Mean]
Specificity = TN / (TN + FP)
```

### 🧮 Step-by-Step উদাহরণ

ধরা যাক: **TP = 40, FP = 10, FN = 20, TN = 130** (মোট = 200)

1. Accuracy = (40 + 130) / 200 = 170/200 = **85%**
2. Precision = 40 / (40 + 10) = 40/50 = **80%**
3. Recall = 40 / (40 + 20) = 40/60 = **66.67%**
4. F1 = 2 × 0.80 × 0.6667 / (0.80 + 0.6667) = 1.0667 / 1.4667 = **0.7273 ≈ 72.73%**
   (যাচাই: F1 = 2TP / (2TP + FP + FN) = 80/110 = 0.7273 ✓)

### কখন কোন Metric?

| পরিস্থিতি                                                         | গুরুত্বপূর্ণ Metric                                 |
| ----------------------------------------------------------------- | --------------------------------------------------- |
| Imbalanced data (যেমন fraud 1%)                                   | **Precision / Recall / F1** (Accuracy বিভ্রান্তিকর) |
| রোগ/ফ্রড মিস করা বিপজ্জনক (False Negative ক্ষতিকর)                | **Recall**                                          |
| Spam-এ ভালো মেইল ভুলে spam হওয়া ক্ষতিকর (False Positive ক্ষতিকর) | **Precision**                                       |

> ⚠️ **Exam Trap:** ডেটার ৯৫% negative হলে "সবসময় negative বলা" মডেলের **Accuracy ৯৫% কিন্তু Recall = 0**।

---

# Section 3: Deep Learning ও Neural Network

## 3.1 Definition

**Deep Learning (DL):** _A subset of ML that uses multi-layered artificial neural networks to learn hierarchical representations from large data._
→ **অনেক hidden layer**-যুক্ত Neural Network; বিপুল ডেটা ও GPU লাগে; **নিজেই feature শেখে** (manual feature engineering কম)।

## 3.2 Artificial Neuron ও Network

```text
x1 ──w1──┐
x2 ──w2──┼─▶ Σ(wi·xi) + b ─▶ [Activation f] ─▶ output
x3 ──w3──┘
```

- **Weight (w):** ইনপুটের গুরুত্ব; **Bias (b):** সামঞ্জস্য
- **Layers:** **Input → Hidden (এক বা একাধিক) → Output**
- **Perceptron** (Rosenblatt, 1958): সবচেয়ে সরল neuron/single layer। ⚠️ **XOR** সমাধান করতে পারে না (Minsky & Papert, 1969) → Multi-Layer Perceptron (MLP) দরকার।

## 3.3 Activation Functions

| Function       | Output Range               | ব্যবহার                                    |
| -------------- | -------------------------- | ------------------------------------------ |
| **Sigmoid**    | **0 থেকে 1**               | Binary classification output               |
| **Tanh**       | **−1 থেকে +1**             | Hidden layer (zero-centered)               |
| **ReLU**       | `max(0, x)` → 0 থেকে ∞     | **Hidden layer-এ সবচেয়ে জনপ্রিয়**; দ্রুত |
| **Leaky ReLU** | ঋণাত্মকেও সামান্য ঢাল      | "Dying ReLU" সমস্যা কমায়                  |
| **Softmax**    | সব output-এর যোগফল **= 1** | **Multi-class** output (probability)       |

> **Activation না থাকলে** সব layer মিলে শুধু linear function হতো — non-linear সমস্যা সমাধান হতো না।

## 3.4 Training Process

1. **Forward Propagation** — input থেকে output হিসাব
2. **Loss** হিসাব — (MSE regression-এ; **Cross-Entropy** classification-এ)
3. **Backpropagation** — **chain rule** দিয়ে error উল্টো দিকে পাঠিয়ে gradient বের করা (Rumelhart, Hinton, Williams — 1986)
4. **Gradient Descent** (SGD, **Adam**) দিয়ে weight আপডেট
5. **Epoch** = পুরো ডেটা একবার; **Batch** = ছোট অংশ; **Learning rate** = আপডেটের ধাপের আকার

> ⚠️ **Learning rate** খুব বড় → minimum পেরিয়ে যায় (diverge); খুব ছোট → ধীর।
> **Vanishing Gradient:** গভীর নেটওয়ার্কে gradient খুব ছোট হয়ে শেখা থেমে যায় (Sigmoid/Tanh-এ বেশি)।

## 3.5 Major Architectures

| Architecture                              | মূল ব্যবহার                                     | বৈশিষ্ট্য                                                                                                                              |
| ----------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **CNN** (Convolutional NN)                | **Image/Video**                                 | Convolution + **Pooling** + Fully Connected; Filter/Kernel দিয়ে feature (edge, shape) বের করে; LeNet (Yann LeCun), **AlexNet (2012)** |
| **RNN** (Recurrent NN)                    | **Sequential data** (text, speech, time series) | আগের step-এর "memory" রাখে; **Vanishing gradient** সমস্যা                                                                              |
| **LSTM** (Hochreiter & Schmidhuber, 1997) | লম্বা sequence                                  | **Forget, Input, Output gate**; RNN-এর vanishing gradient কমায়                                                                        |
| **GRU**                                   | LSTM-এর সরল রূপ                                 | কম gate                                                                                                                                |
| **Autoencoder**                           | Compression, denoising                          | Encoder → Latent → Decoder                                                                                                             |
| **GAN** (Ian Goodfellow, **2014**)        | নকল ছবি/ডেটা তৈরি                               | **Generator** (নকল বানায়) বনাম **Discriminator** (আসল/নকল ধরে)                                                                        |
| **Transformer** (2017)                    | NLP, LLM, Vision                                | **Self-Attention**; parallel processing; recurrence নেই                                                                                |

```mermaid
flowchart LR
    A[Input Image] --> B[Convolution]
    B --> C[ReLU]
    C --> D[Pooling]
    D --> E[Flatten]
    E --> F[Fully Connected]
    F --> G[Softmax Output]
```

> 🏆 **Fact:** **Geoffrey Hinton, Yoshua Bengio, Yann LeCun** — 2018 Turing Award (Deep Learning অবদানে)। 2024 সালে **John Hopfield ও Geoffrey Hinton** পদার্থবিজ্ঞানে Nobel পান (Neural Network-এর ভিত্তিমূলক কাজের জন্য)।

### ML বনাম Deep Learning

| বিষয়           | Machine Learning             | Deep Learning        |
| --------------- | ---------------------------- | -------------------- |
| Feature         | প্রায়ই মানুষকে বের করতে হয় | **নিজেই শেখে**       |
| ডেটা            | কম ডেটায়ও চলে               | **বিপুল ডেটা** দরকার |
| Hardware        | CPU-ই যথেষ্ট                 | **GPU/TPU**          |
| ব্যাখ্যাযোগ্যতা | তুলনামূলক সহজ                | **Black box**        |

---

# Section 4: NLP ও Computer Vision

## 4.1 Natural Language Processing (NLP)

**Definition:** _NLP enables computers to understand, interpret and generate human language._
→ **NLU** (Understanding) + **NLG** (Generation)।

### Typical Pipeline

```text
Raw Text → Tokenization → Stop-word Removal → Stemming/Lemmatization
        → POS Tagging → Parsing → NER → Sentiment/Translation/QA
```

| Term                    | ব্যাখ্যা                                                               | উদাহরণ                                 |
| ----------------------- | ---------------------------------------------------------------------- | -------------------------------------- |
| **Tokenization**        | টেক্সটকে শব্দ/উপশব্দে ভাঙা                                             | "I love AI" → [I, love, AI]            |
| **Stop words**          | অর্থহীন সাধারণ শব্দ বাদ                                                | is, the, a                             |
| **Stemming**            | শব্দের শেষ অংশ কেটে মূল রূপ (**নিয়মভিত্তিক, ফলাফল অর্থহীন হতে পারে**) | studies → **studi**                    |
| **Lemmatization**       | **অভিধানসম্মত** মূল রূপ (অর্থপূর্ণ, ধীর)                               | studies → **study**, better → **good** |
| **POS Tagging**         | Noun, Verb ইত্যাদি চিহ্নিত                                             |                                        |
| **NER**                 | নাম, স্থান, সংস্থা শনাক্ত                                              | "Dhaka" → Location                     |
| **Sentiment Analysis**  | মতামত Positive/Negative/Neutral                                        | Product review                         |
| **Machine Translation** | এক ভাষা থেকে অন্য ভাষা                                                 | Google Translate (Neural MT)           |
| **Word Embedding**      | শব্দকে vector-এ রূপ                                                    | **Word2Vec**, GloVe                    |
| **TF-IDF**              | শব্দের গুরুত্ব পরিমাপ                                                  |                                        |

**NLP Applications:** Chatbot, Voice Assistant, Spam filter, Search engine, Speech Recognition (ASR), Text-to-Speech, Summarization।

> **Trap:** Stemming দ্রুত কিন্তু ভুল রূপ দিতে পারে; Lemmatization নির্ভুল কিন্তু ধীর।
> **BERT** (Google, 2018) = **Encoder**, দ্বিমুখী (bidirectional) বোঝা; **GPT** = **Decoder**, পরের শব্দ অনুমান (generative)।
> ⚠️ বাংলা NLP **low-resource language** — ডেটা কম, তাই চ্যালেঞ্জিং।

## 4.2 Computer Vision (CV)

**Definition:** _Computer Vision enables machines to interpret and understand visual information from images and videos._

| Task                     | ব্যাখ্যা                           | উদাহরণ/Model         |
| ------------------------ | ---------------------------------- | -------------------- |
| **Image Classification** | ছবিতে কী আছে (একটি label)          | বিড়াল/কুকুর         |
| **Object Detection**     | কী আছে + **কোথায়** (bounding box) | **YOLO**, R-CNN, SSD |
| **Image Segmentation**   | পিক্সেল স্তরে বিভাজন               | Medical scan         |
| **OCR**                  | ছবি থেকে লেখা বের করা              | Cheque/NID স্ক্যান   |
| **Face Recognition**     | মুখ দেখে ব্যক্তি শনাক্ত            | Face ID, **e-KYC**   |
| **Pose Estimation**      | শরীরের অঙ্গভঙ্গি                   |                      |

- **Dataset:** **ImageNet** (CV-র বিখ্যাত dataset); AlexNet 2012 সালে ImageNet-এ বিপ্লব আনে।
- **Applications:** Self-driving car, Medical imaging, নজরদারি, কৃষি (রোগ শনাক্ত), **ব্যাংকিং**-এ **e-KYC** (NID ও মুখ মিলিয়ে অ্যাকাউন্ট খোলা)।

> 🇧🇩 **বাংলাদেশ প্রেক্ষাপট:** Bangladesh Bank-এর অধীন **BFIU** e-KYC গাইডলাইন (২০২০) দ্বারা **ডিজিটাল পদ্ধতিতে গ্রাহক শনাক্তকরণ** অনুমোদিত — এতে Face matching ও NID যাচাই ব্যবহৃত হয়। ⚠️ সালটি আমার স্মৃতি থেকে; নিশ্চিত হতে BFIU গাইডলাইন দেখুন।
> **ব্যাংকিং-এ AI:** Fraud detection, Credit scoring, Chatbot, AML (Anti-Money Laundering) monitoring।

---

# Section 5: Generative AI, LLM ও AI Ethics

## 5.1 Generative AI

**Definition:** _Generative AI creates new content (text, image, audio, video, code) by learning patterns from training data._

|        | **Discriminative**           | **Generative**              |
| ------ | ---------------------------- | --------------------------- |
| কাজ    | Class আলাদা করা/ভবিষ্যদ্বাণী | **নতুন ডেটা তৈরি**          |
| উদাহরণ | Spam classifier              | ChatGPT, DALL·E, Midjourney |

**Main model families:** **Transformer-based LLM**, **GAN**, **Diffusion Model** (Stable Diffusion, DALL·E — noise থেকে ছবি বানায়), **VAE**।

## 5.2 LLM (Large Language Model) Basics

**Definition:** _An LLM is a very large neural network (usually Transformer-based) trained on massive text data to predict the next token and generate human-like language._

| Term                                     | ব্যাখ্যা                                                                                                 |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Token**                                | টেক্সটের ক্ষুদ্র একক (শব্দ/উপশব্দ/অক্ষর) — মডেল token ধরে কাজ করে                                        |
| **Parameter**                            | মডেলের শেখা weight (বিলিয়ন–ট্রিলিয়ন)                                                                   |
| **Context Window**                       | একবারে মডেল কতটা token "মনে" রাখতে পারে                                                                  |
| **Prompt / Prompt Engineering**          | মডেলকে দেওয়া নির্দেশ ও তা ভালোভাবে সাজানোর কৌশল                                                         |
| **Temperature**                          | উত্তরের এলোমেলোভাব/সৃজনশীলতা (কম = নির্ধারিত, বেশি = বৈচিত্র্য)                                          |
| **Hallucination**                        | মডেল **আত্মবিশ্বাসের সাথে ভুল/বানানো তথ্য** দেয়                                                         |
| **Fine-tuning**                          | নির্দিষ্ট ডেটায় মডেলকে আরও প্রশিক্ষণ (weight বদলায়)                                                    |
| **RAG** (Retrieval-Augmented Generation) | বাইরের নির্ভরযোগ্য ডকুমেন্ট খুঁজে এনে উত্তর দেওয়া → **Hallucination কমায়**, মডেল পুনঃপ্রশিক্ষণ লাগে না |
| **RLHF**                                 | মানুষের feedback দিয়ে reinforcement learning — উত্তর আরও সহায়ক/নিরাপদ করা                              |
| **Multimodal**                           | টেক্সট + ছবি + অডিও একসাথে বোঝে                                                                          |

### LLM তৈরির ধাপ

```text
Pre-training (বিপুল টেক্সট, self-supervised) → Fine-tuning / Instruction tuning → RLHF
```

### Prompting vs RAG vs Fine-tuning

|                      | Prompting  | RAG      | Fine-tuning         |
| -------------------- | ---------- | -------- | ------------------- |
| Weight বদলায়?       | না         | না       | **হ্যাঁ**           |
| নতুন/সাম্প্রতিক তথ্য | সীমিত      | **ভালো** | পুনঃপ্রশিক্ষণ দরকার |
| খরচ                  | সবচেয়ে কম | মাঝারি   | বেশি                |

> ⚠️ **Trap:** LLM "জানে" না, সম্ভাবনার ভিত্তিতে **পরের token অনুমান** করে — তাই Hallucination হয়। LLM-এর **knowledge cutoff** থাকে।
> **Transformer-এর মূল শক্তি = Self-Attention** (কোন শব্দ কোন শব্দের সাথে সম্পর্কিত তা মাপে), RNN-এর মতো ক্রমিক নয় — সমান্তরালে প্রসেস করে।

## 5.3 AI Ethics

| নীতি                                    | ব্যাখ্যা                                                                                     |
| --------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Bias & Fairness**                     | পক্ষপাতদুষ্ট training data → বৈষম্যমূলক ফল (যেমন hiring/loan-এ লিঙ্গ বা অঞ্চলভিত্তিক বৈষম্য) |
| **Transparency & Explainability (XAI)** | মডেল কেন সিদ্ধান্ত নিল তা বোঝা যাওয়া; "**Black box**" সমস্যা; টুল: **LIME, SHAP**           |
| **Accountability**                      | ভুলের দায় কার?                                                                              |
| **Privacy & Data Protection**           | ব্যক্তিগত ডেটার অপব্যবহার, নজরদারি                                                           |
| **Safety & Security**                   | Adversarial attack, data poisoning                                                           |
| **Deepfake**                            | AI দিয়ে বানানো নকল ভিডিও/অডিও/ছবি — প্রতারণা, ভুয়া তথ্য                                    |
| **Job displacement**                    | স্বয়ংক্রিয়করণে চাকরি হারানোর ঝুঁকি                                                         |
| **Copyright/IP**                        | Training data ও তৈরি কনটেন্টের মালিকানা                                                      |

**আন্তর্জাতিক কাঠামো:**

- **EU AI Act** (2024) — **ঝুঁকিভিত্তিক** (Unacceptable / High / Limited / Minimal) নিয়ন্ত্রণ — বিশ্বের প্রথম ব্যাপক AI আইন হিসেবে পরিচিত।
- **UNESCO** — AI-এর নীতি-নৈতিকতা বিষয়ক সুপারিশ (2021)।

> 🇧🇩 **বাংলাদেশ:** জাতীয় AI কৌশল/নীতিমালার খসড়া ICT বিভাগ তৈরি করেছে। ⚠️ **চূড়ান্ত অনুমোদন ও সাম্প্রতিক অবস্থা সম্পর্কে নিশ্চিত নই** — পরীক্ষার আগে সর্বশেষ সংবাদ দেখে নিন।

---

# Quick Revision ও Memory Tricks (Part 1)

### এক লাইনের পার্থক্য

| তুলনা                        | সংক্ষেপে                                       |
| ---------------------------- | ---------------------------------------------- |
| BFS vs DFS                   | **Queue** vs **Stack**                         |
| Greedy vs A\*                | **h(n)** vs **g(n)+h(n)**                      |
| Forward vs Backward chaining | **Data-driven** vs **Goal-driven**             |
| Classification vs Regression | **Category** vs **Number**                     |
| Overfitting vs Underfitting  | **High variance** vs **High bias**             |
| Precision vs Recall          | **FP-সচেতন** vs **FN-সচেতন**                   |
| Stemming vs Lemmatization    | **কাটছাঁট** vs **অভিধানসম্মত**                 |
| Bagging vs Boosting          | **Parallel** vs **Sequential**                 |
| Fine-tuning vs RAG           | **Weight বদলায়** vs **বাইরের ডকুমেন্ট জোড়ে** |
| Generator vs Discriminator   | **বানায়** vs **ধরে**                          |

### 🧠 Mnemonics

- **Supervised = Teacher আছে (label)**; **Unsupervised = Teacher নেই**; **Reinforcement = পুরস্কার/শাস্তি**।
- **Precision = P for "Predicted"** (denominator-এ TP+FP = predicted positive); **Recall = R for "Real"** (TP+FN = real positive)।
- **ReLU → Hidden, Sigmoid → Binary, Softmax → Multi-class।**
- **LSTM = ৩ gate: F-I-O (Forget, Input, Output)।**
- **Logistic ≠ Regression task** — Classification!
- **K-Means-এ K আগে দাও; KNN-এ K প্রতিবেশী।**

### ⚠️ Top Exam Traps

1. Turing = Test; **McCarthy = "AI" নাম, 1956**।
2. আজকের AI সবই **Narrow AI**।
3. **Logistic Regression = Classification**।
4. **K-Means = Unsupervised**, KNN = Supervised।
5. Imbalanced data-তে **Accuracy-তে ভরসা নয়**।
6. DFS-এর space কম কিন্তু **optimal নয়**।
7. A\* optimal হতে **admissible heuristic** লাগে।
8. Expert System **ML নয়** — rule-based।
9. **RAG hallucination কমায়, পুরোপুরি দূর করে না।**

---

# Important MCQs — Part 1

> **Difficulty:** Easy = ১–৬ | Medium = ৭–১৪ | Tricky = ১৫–২০
> **Answer বণ্টন:** ক = ৫, খ = ৫, গ = ৫, ঘ = ৫

---

**১. (Easy)** "Artificial Intelligence" শব্দটি প্রথম চালু করেন কে?
ক) Alan Turing খ) John McCarthy গ) Marvin Minsky ঘ) Geoffrey Hinton

✅ **উত্তর: খ) John McCarthy**
📝 1956 সালের Dartmouth Conference-এ তিনি শব্দটি চালু করেন।
❌ ক) Turing — **Turing Test**-এর প্রস্তাবক, "AI" নামকর্তা নন। গ) Minsky — AI-এর অগ্রদূত কিন্তু নামকর্তা নন। ঘ) Hinton — Deep Learning-এর অন্যতম পথিকৃৎ।

---

**২. (Easy)** নিচের কোনটি Supervised Learning Algorithm নয়?
ক) Linear Regression খ) Decision Tree গ) K-Means ঘ) SVM

✅ **উত্তর: গ) K-Means**
📝 K-Means labeled data ছাড়া cluster করে — **Unsupervised**।
❌ ক, খ, ঘ — তিনটিই labeled data নিয়ে কাজ করে (Supervised)।

---

**৩. (Easy)** A\* Search Algorithm-এর Evaluation Function কোনটি?
ক) f(n) = h(n) খ) f(n) = g(n) গ) f(n) = g(n) − h(n) ঘ) f(n) = g(n) + h(n)

✅ **উত্তর: ঘ) f(n) = g(n) + h(n)**
📝 g = শুরু থেকে খরচ, h = goal পর্যন্ত আনুমানিক খরচ।
❌ ক) এটি Greedy Best-First-এর। খ) এটি Uniform Cost Search-এর। গ) এমন কোনো সূত্র নেই।

---

**৪. (Easy)** কোন Activation Function-এর output 0 থেকে 1-এর মধ্যে সীমাবদ্ধ?
ক) Sigmoid খ) Tanh গ) ReLU ঘ) Leaky ReLU

✅ **উত্তর: ক) Sigmoid**
📝 Sigmoid = 1/(1+e^−x), রেঞ্জ (0,1)।
❌ খ) Tanh: −1 থেকে +1। গ) ReLU: 0 থেকে ∞। ঘ) Leaky ReLU-এর output ঋণাত্মকও হতে পারে (সীমাহীন)।
⚠️ নোট: Softmax-এর প্রতিটি output-ও 0–1 এবং যোগফল ১ — তাই পরীক্ষায় অপশনে Sigmoid ও Softmax একসাথে থাকলে প্রশ্নের শর্ত (binary/multi-class) দেখে নিন।

---

**৫. (Easy)** Expert System-এর কোন উপাদান Knowledge Base-এর rule প্রয়োগ করে সিদ্ধান্তে পৌঁছায়?
ক) User Interface খ) Inference Engine গ) Explanation Facility ঘ) Database Server

✅ **উত্তর: খ) Inference Engine**
📝 এটি Expert System-এর "মস্তিষ্ক"।
❌ ক) শুধু যোগাযোগ করে। গ) সিদ্ধান্তের কারণ ব্যাখ্যা করে। ঘ) Expert System-এর নির্দিষ্ট উপাদান নয়।

---

**৬. (Easy)** ডেটার Dimension (feature সংখ্যা) কমানোর জন্য বহুল ব্যবহৃত কৌশল কোনটি?
ক) Backpropagation খ) Dropout গ) PCA ঘ) Q-Learning

✅ **উত্তর: গ) PCA**
📝 Principal Component Analysis — variance ধরে রেখে feature কমায়।
❌ ক) Neural Network-এর training পদ্ধতি। খ) Overfitting রোধের কৌশল। ঘ) Reinforcement Learning algorithm।

---

**৭. (Medium)** Precision-এর সূত্র কোনটি?
ক) TP / (TP + FN) খ) (TP + TN) / মোট গ) TN / (TN + FP) ঘ) TP / (TP + FP)

✅ **উত্তর: ঘ) TP / (TP + FP)**
📝 Positive বলা ফলাফলের মধ্যে কতগুলো সঠিক।
❌ ক) Recall। খ) Accuracy। গ) Specificity।

---

**৮. (Medium)** Logistic Regression সাধারণত কোন কাজে ব্যবহৃত হয়?
ক) Classification খ) Clustering গ) Dimensionality reduction ঘ) Continuous মান predict

✅ **উত্তর: ক) Classification**
📝 Sigmoid দিয়ে probability বের করে class নির্ধারণ করে।
❌ খ) Unsupervised কাজ। গ) PCA-এর কাজ। ঘ) এটি Linear Regression-এর কাজ — নামের বিভ্রান্তি।

---

**৯. (Medium)** একটি মডেলের Training accuracy 99% কিন্তু Test accuracy 70%। সমস্যাটি কী?
ক) Underfitting খ) Overfitting গ) High Bias ঘ) Vanishing Gradient

✅ **উত্তর: খ) Overfitting**
📝 Training data মুখস্থ করেছে, নতুন ডেটায় সাধারণীকরণ (generalization) দুর্বল।
❌ ক, গ) Underfitting/High Bias হলে training accuracy-ও কম হতো। ঘ) গভীর নেটওয়ার্কের gradient সংক্রান্ত সমস্যা, এখানে প্রাসঙ্গিক নয়।

---

**১০. (Medium)** Q-Learning কোন ধরনের Machine Learning?
ক) Supervised খ) Unsupervised গ) Semi-supervised ঘ) Reinforcement

✅ **উত্তর: ঘ) Reinforcement**
📝 Agent reward-এর ভিত্তিতে (state, action)-এর Q-মান শেখে।
❌ ক, খ, গ — এগুলোতে reward-ভিত্তিক পরিবেশের সাথে মিথস্ক্রিয়া নেই।

---

**১১. (Medium)** GAN-এর দুটি মূল অংশ কী কী?
ক) Generator ও Discriminator খ) Encoder ও Decoder গ) Agent ও Environment ঘ) Mapper ও Reducer

✅ **উত্তর: ক) Generator ও Discriminator**
📝 Generator নকল ডেটা বানায়, Discriminator আসল/নকল যাচাই করে; প্রতিযোগিতায় দুটোই উন্নত হয়।
❌ খ) Autoencoder/Transformer-এর অংশ। গ) Reinforcement Learning-এর উপাদান। ঘ) MapReduce-এর অংশ।

---

**১২. (Medium)** RNN-এর Vanishing Gradient সমস্যা কমাতে কোন architecture তৈরি হয়েছে?
ক) CNN খ) LSTM গ) GAN ঘ) Autoencoder

✅ **উত্তর: খ) LSTM**
📝 Forget/Input/Output gate দিয়ে দীর্ঘ নির্ভরতা ধরে রাখে।
❌ ক) ছবির জন্য। গ) ডেটা তৈরির জন্য। ঘ) Compression/denoising-এর জন্য।

---

**১৩. (Medium)** "studies" শব্দটিকে অভিধানসম্মত মূল রূপ "study"-তে আনা হয় কোন প্রক্রিয়ায়?
ক) Tokenization খ) Stemming গ) Lemmatization ঘ) Stop-word removal

✅ **উত্তর: গ) Lemmatization**
📝 Lemmatization অর্থপূর্ণ base word দেয়।
❌ খ) Stemming সাধারণত "studi"-র মতো অর্থহীন রূপ দিতে পারে। ক) শব্দ ভাঙে। ঘ) অপ্রয়োজনীয় শব্দ বাদ দেয়।

---

**১৪. (Medium)** LLM-এর Hallucination কমাতে সবচেয়ে উপযোগী পদ্ধতি কোনটি, যেখানে মডেলকে পুনঃপ্রশিক্ষণ করতে হয় না?
ক) Learning rate বাড়ানো খ) Dropout যোগ করা গ) Parameter সংখ্যা কমানো ঘ) RAG ব্যবহার

✅ **উত্তর: ঘ) RAG**
📝 বাইরের নির্ভরযোগ্য ডকুমেন্ট খুঁজে এনে উত্তর তৈরির সময় প্রসঙ্গ হিসেবে দেয়।
❌ ক, খ) training-সংক্রান্ত কৌশল, hallucination-এর সরাসরি সমাধান নয়। গ) এতে ক্ষমতা কমে, সমাধান হয় না।

---

**১৫. (Tricky)** Backward Chaining সম্পর্কে কোন বিবৃতিটি সঠিক?
ক) Goal/hypothesis থেকে শুরু করে সমর্থনকারী facts খোঁজে খ) Facts থেকে শুরু করে নতুন conclusion বের করে গ) শুধু probability নিয়ে কাজ করে ঘ) শুধু Neural Network-এ ব্যবহৃত হয়

✅ **উত্তর: ক)**
📝 Backward chaining = **Goal-driven** (যেমন MYCIN-এর diagnosis)।
❌ খ) এটি Forward chaining (Data-driven)। গ, ঘ) ভিত্তিহীন।

---

**১৬. (Tricky)** A\* Search Optimal সমাধান নিশ্চিত করে যদি heuristic h(n)—
ক) সবসময় আসল খরচের চেয়ে বড় হয় খ) সবসময় শূন্য হয় না গ) কখনো আসল খরচকে ছাড়িয়ে না যায় (admissible) ঘ) goal-এ গিয়ে ঋণাত্মক হয়

✅ **উত্তর: গ) Admissible (overestimate করে না)**
📝 h(n) ≤ প্রকৃত খরচ হলে A\* optimal।
❌ ক) এতে overestimate হয়ে optimal ফল নাও মিলতে পারে। খ, ঘ) শর্ত হিসেবে অর্থহীন/ভুল।

---

**১৭. (Tricky)** একটি Fraud Detection ডেটায় ৯৯% লেনদেন বৈধ, ১% জালিয়াতি। কোনো মডেল সব লেনদেনকে "বৈধ" বলে ৯৯% Accuracy পেল। মডেলের ব্যর্থতা সবচেয়ে ভালোভাবে ধরা পড়বে কোন metric-এ?
ক) Accuracy খ) Specificity গ) Precision (Legitimate class) ঘ) Fraud class-এর Recall

✅ **উত্তর: ঘ) Fraud class-এর Recall**
📝 মডেল কোনো fraud ধরেনি → Recall = 0।
❌ ক) বিভ্রান্তিকরভাবে ৯৯% দেখাবে। খ) Specificity এখানে ১০০% — ভালো দেখাবে। গ) বৈধ class-এর precision-ও ৯৯% — ভালো দেখাবে।

---

**১৮. (Tricky)** K-Means সম্পর্কে কোন বিবৃতিটি সঠিক?
ক) Cluster সংখ্যা k আগেই নির্ধারণ করতে হয় খ) এটি Supervised Learning গ) Labeled data আবশ্যক ঘ) Initialization যাই হোক ফল সবসময় একই

✅ **উত্তর: ক)**
📝 K আগে দিতে হয়; শুরুর centroid ভিন্ন হলে ফলও ভিন্ন হতে পারে (local optimum)।
❌ খ, গ) এটি Unsupervised, label লাগে না। ঘ) Initialization-এর ওপর নির্ভরশীল।

---

**১৯. (Tricky)** Transformer architecture-এর মূল প্রযুক্তিগত উদ্ভাবন কোনটি, যা RNN-এর ক্রমিক প্রক্রিয়াকরণ থেকে মুক্তি দেয়?
ক) Recurrence খ) Self-Attention গ) Convolution ঘ) Pooling

✅ **উত্তর: খ) Self-Attention**
📝 "Attention Is All You Need" (2017) — Recurrence ছাড়াই sequence-এর সব অংশ সমান্তরালে প্রসেস করে।
❌ ক) RNN-এর বৈশিষ্ট্য, Transformer বাদ দিয়েছে। গ, ঘ) CNN-এর উপাদান।

---

**২০. (Tricky)** অতীতের পক্ষপাতদুষ্ট নিয়োগ-ডেটায় প্রশিক্ষিত একটি AI নারী প্রার্থীদের অন্যায়ভাবে কম নম্বর দিচ্ছে। এটি কোন ধরনের সমস্যা?
ক) Overfitting খ) Hallucination গ) Algorithmic Bias ঘ) Vanishing Gradient

✅ **উত্তর: গ) Algorithmic Bias**
📝 Training data-র বৈষম্য মডেলে প্রতিফলিত হয় — AI Ethics-এর Fairness সমস্যা।
❌ ক) Training-test পারফরম্যান্সের ফাঁক। খ) LLM-এর বানানো তথ্য। ঘ) গভীর নেটওয়ার্কের প্রশিক্ষণ-সংক্রান্ত সমস্যা।

---

> ✅ **Part 1 সমাপ্ত।** পরবর্তী: `emerging-technologies-big-data-notes-part2.md` (IoT, Big Data, Data Mining/Warehouse/Lake, Analytics, BI)
