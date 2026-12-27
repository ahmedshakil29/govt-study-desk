# IBA Based Math: Detailed Notes (Part 1)

**পড়ার নিয়ম**

1. আগে বাংলা ব্যাখ্যা ও সূত্র পড়ো।
2. সমাধান ঢেকে রেখে প্রশ্নটি নিজে করো।
3. প্রথমে **Written**, তারপর **MCQ Shortcut** শেখো।
4. প্রতিটি sub-topic এ 2টি MCQ আছে।

---

# Chapter 1: Number System

## 1.1 Divisibility (বিভাজ্যতা)

### ব্যাখ্যা
ভাগ না করেই বোঝা যায় একটি সংখ্যা আরেকটি দিয়ে নিঃশেষে ভাগ যাবে কিনা।

| ভাজক | শর্ত |
|---|---|
| 2 | শেষ অঙ্ক জোড় |
| 3 | অঙ্কের যোগফল 3 দিয়ে ভাগ যায় |
| 4 | শেষ 2 অঙ্ক 4 দিয়ে ভাগ যায় |
| 5 | শেষ অঙ্ক 0 বা 5 |
| 8 | শেষ 3 অঙ্ক 8 দিয়ে ভাগ যায় |
| 9 | অঙ্কের যোগফল 9 দিয়ে ভাগ যায় |
| 11 | একান্তর অঙ্কগুলোর যোগফলের পার্থক্য 0 বা 11 এর গুণিতক |

যৌগিক ভাজকের জন্য সহমৌলিক অংশে ভাঙো: 72 = 8 × 9

### Q1. If 5x72 is divisible by 9, find x. (5x72 যদি 9 দ্বারা বিভাজ্য হয়, x কত?)

A) 2  B) 3  C) 4  D) 5

**Written**
```
Sum of digits = 5 + x + 7 + 2
= 14 + x
It must be a multiple of 9
14 + x = 18
x = 4
Answer: C) 4
```
**MCQ Shortcut**
```
Next multiple of 9 after 14 is 18
18 - 14 = 4
```

### Q2. Which number is divisible by 11? (কোনটি 11 দ্বারা বিভাজ্য?)

A) 4832  B) 2728  C) 5314  D) 6253

**Written**
```
For 2728, from the right:
Odd places: 8 + 7 = 15
Even places: 2 + 2 = 4
Difference = 11
So 2728 is divisible by 11
Answer: B) 2728
```
**MCQ Shortcut**
```
2728 = 11 × 248
```

## 1.2 Prime Numbers (মৌলিক সংখ্যা)

### ব্যাখ্যা
- যার উৎপাদক শুধু 1 ও সে নিজে, সেটি মৌলিক সংখ্যা। 1 মৌলিক নয়।
- 2 একমাত্র জোড় মৌলিক সংখ্যা।
- 1 থেকে 100 এর মধ্যে মৌলিক সংখ্যা 25টি।
- **যাচাই:** √n পর্যন্ত মৌলিক সংখ্যা দিয়ে ভাগ করে দেখো।
- **উৎপাদক সংখ্যা:** n = aᵖ × bᑫ হলে (p+1)(q+1)

### Q1. Which is a prime number? (কোনটি মৌলিক সংখ্যা?)

A) 91  B) 87  C) 97  D) 119

**Written**
```
91 = 7 × 13
87 = 3 × 29
119 = 7 × 17
97 is not divisible by 2, 3, 5 or 7
Answer: C) 97
```
**MCQ Shortcut**
```
√97 < 10, so check only 2, 3, 5, 7
```

### Q2. How many positive divisors does 72 have? (72 এর ধনাত্মক উৎপাদক কয়টি?)

A) 8  B) 10  C) 12  D) 14

**Written**
```
72 = 2³ × 3²
Number of divisors = (3+1)(2+1)
= 4 × 3
= 12
Answer: C) 12
```
**MCQ Shortcut**
```
Add 1 to each power, then multiply
```

## 1.3 LCM and HCF (ল.সা.গু ও গ.সা.গু)

### ব্যাখ্যা
- **HCF:** সবচেয়ে বড় সাধারণ ভাজক (common prime এর ছোট power)।
- **LCM:** সবচেয়ে ছোট সাধারণ গুণিতক (সব prime এর বড় power)।
- `LCM × HCF = a × b` (দুটি সংখ্যার জন্য)

### Q1. The HCF of two numbers is 12 and their LCM is 180. If one number is 36, find the other. (দুটি সংখ্যার গ.সা.গু 12, ল.সা.গু 180, একটি 36 হলে অপরটি কত?)

A) 48  B) 60  C) 72  D) 90

**Written**
```
a × b = HCF × LCM
36 × b = 12 × 180
36b = 2160
b = 60
Answer: B) 60
```
**MCQ Shortcut**
```
180/36 = 5
12 × 5 = 60
```

### Q2. Three bells ring every 6, 8 and 12 minutes. They ring together now. After how many minutes will they ring together again? (তিনটি ঘণ্টা 6, 8, 12 মিনিট পর পর বাজে, আবার কখন একত্রে বাজবে?)

A) 12  B) 24  C) 36  D) 48

**Written**
```
6 = 2 × 3
8 = 2³
12 = 2² × 3
LCM = 2³ × 3 = 24
Answer: B) 24
```
**MCQ Shortcut**
```
Smallest option divisible by 6, 8, 12 is 24
```

## 1.4 Remainder (ভাগশেষ)

### ব্যাখ্যা
- `ভাজ্য = ভাজক × ভাগফল + ভাগশেষ`
- গুণফলের ভাগশেষ = আলাদা আলাদা ভাগশেষের গুণফলের ভাগশেষ।

### Q1. A number leaves remainder 5 when divided by 12. What is the remainder when it is divided by 6? (কোনো সংখ্যাকে 12 দিয়ে ভাগ করলে 5 থাকে, 6 দিয়ে করলে কত থাকবে?)

A) 1  B) 3  C) 4  D) 5

**Written**
```
N = 12k + 5
12k is divisible by 6
5 ÷ 6 gives remainder 5
Answer: D) 5
```
**MCQ Shortcut**
```
Take N = 17
17 ÷ 6 → remainder 5
```

### Q2. Find the remainder when 17 × 23 is divided by 5. (17 × 23 কে 5 দিয়ে ভাগ করলে ভাগশেষ কত?)

A) 1  B) 2  C) 3  D) 4

**Written**
```
17 mod 5 = 2
23 mod 5 = 3
2 × 3 = 6
6 mod 5 = 1
Answer: A) 1
```
**MCQ Shortcut**
```
Unit digit of 17 × 23 is 1
1 mod 5 = 1
```

## 1.5 Unit Digit (একক স্থানের অঙ্ক)

### ব্যাখ্যা
| অঙ্ক | চক্র |
|---|---|
| 0, 1, 5, 6 | সবসময় একই |
| 4 | 4, 6 |
| 9 | 9, 1 |
| 2 | 2, 4, 8, 6 |
| 3 | 3, 9, 7, 1 |
| 7 | 7, 9, 3, 1 |
| 8 | 8, 4, 2, 6 |

### Q1. Find the unit digit of 3^42. (3^42 এর একক অঙ্ক কত?)

A) 1  B) 3  C) 7  D) 9

**Written**
```
Cycle of 3: 3, 9, 7, 1
42 ÷ 4 = 10, remainder 2
2nd term = 9
Answer: D) 9
```
**MCQ Shortcut**
```
3² = 9
```

### Q2. Find the unit digit of 4^13 × 9^8. (একক অঙ্ক কত?)

A) 2  B) 4  C) 6  D) 8

**Written**
```
4^odd ends in 4
9^even ends in 1
4 × 1 = 4
Answer: B) 4
```
**MCQ Shortcut**
```
Check only odd or even powers
```

---

# Chapter 2: Percentage

## 2.1 Fraction Conversion (ভগ্নাংশে রূপান্তর)

### ব্যাখ্যা
`x% = x/100`

| % | ভগ্নাংশ | % | ভগ্নাংশ |
|---|---|---|---|
| 50 | 1/2 | 16⅔ | 1/6 |
| 33⅓ | 1/3 | 14²⁄₇ | 1/7 |
| 25 | 1/4 | 12½ | 1/8 |
| 20 | 1/5 | 11¹⁄₉ | 1/9 |

### Q1. What is 37.5% of 640? (640 এর 37.5% কত?)

A) 200  B) 220  C) 240  D) 260

**Written**
```
37.5% = 37.5/100 = 3/8
3/8 × 640 = 240
Answer: C) 240
```
**MCQ Shortcut**
```
640/8 = 80
80 × 3 = 240
```

### Q2. 16⅔% of a number is 45. Find the number. (কোনো সংখ্যার 16⅔% = 45 হলে সংখ্যাটি কত?)

A) 180  B) 225  C) 270  D) 300

**Written**
```
16⅔% = 1/6
x/6 = 45
x = 270
Answer: C) 270
```
**MCQ Shortcut**
```
45 × 6 = 270
```

## 2.2 Increase and Decrease (বৃদ্ধি ও হ্রাস)

### ব্যাখ্যা
- `% পরিবর্তন = পরিবর্তন / পুরনো মান × 100`
- r% বাড়লে নতুন মান = পুরনো × (100+r)/100
- r% কমলে নতুন মান = পুরনো × (100−r)/100

### Q1. A price rises from 80 to 100. Find the percentage increase. (দাম 80 থেকে 100 হলে কত % বাড়ল?)

A) 20%  B) 25%  C) 30%  D) 80%

**Written**
```
Increase = 100 - 80 = 20
% = 20/80 × 100
= 25%
Answer: B) 25%
```
**MCQ Shortcut**
```
20 is one fourth of 80 → 25%
```

### Q2. After a 15% decrease, a population is 6800. What was it before? (15% কমে জনসংখ্যা 6800 হলে আগে কত ছিল?)

A) 7820  B) 8000  C) 8200  D) 8500

**Written**
```
85% of x = 6800
x = 6800 × 100/85
x = 8000
Answer: B) 8000
```
**MCQ Shortcut**
```
85% of 8000 = 6800
```

## 2.3 Successive Change (পরপর পরিবর্তন)

### ব্যাখ্যা
`মোট পরিবর্তন = a + b + ab/100`
বাড়লে (+), কমলে (−)।

### Q1. Find the single discount equal to successive discounts of 20% and 10%. (20% ও 10% পরপর ছাড় কত % একক ছাড়ের সমান?)

A) 28%  B) 29%  C) 30%  D) 32%

**Written**
```
Let price = 100
After 20% off = 80
10% of 80 = 8
Final = 72
Discount = 28%
Answer: A) 28%
```
**MCQ Shortcut**
```
20 + 10 - (20 × 10)/100 = 28
```

### Q2. The length of a rectangle increases by 25% and the width decreases by 20%. What happens to the area? (দৈর্ঘ্য 25% বাড়ে, প্রস্থ 20% কমে; ক্ষেত্রফলের কী হয়?)

A) 5% increase  B) 5% decrease  C) No change  D) 10% increase

**Written**
```
New area factor = 5/4 × 4/5
= 1
Answer: C) No change
```
**MCQ Shortcut**
```
25 - 20 - 500/100 = 0
```

## 2.4 Comparison (তুলনা)

### ব্যাখ্যা
- A, B এর চেয়ে r% বেশি হলে B, A এর চেয়ে কম: `r/(100+r) × 100`
- A, B এর চেয়ে r% কম হলে B, A এর চেয়ে বেশি: `r/(100−r) × 100`

### Q1. A's income is 20% less than B's. B's income is what percent more than A's? (A এর আয় B এর চেয়ে 20% কম হলে B এর আয় A এর চেয়ে কত % বেশি?)

A) 20%  B) 22%  C) 25%  D) 30%

**Written**
```
B = 100
A = 80
Difference = 20
% = 20/80 × 100 = 25%
Answer: C) 25%
```
**MCQ Shortcut**
```
20/(100-20) × 100 = 25%
```

### Q2. If A is 150% of B, then B is what percent of A? (A, B এর 150% হলে B, A এর কত %?)

A) 50%  B) 60%  C) 66⅔%  D) 75%

**Written**
```
A = 1.5B
B/A = 1/1.5 = 2/3
= 66⅔%
Answer: C) 66⅔%
```
**MCQ Shortcut**
```
A:B = 3:2 → B/A = 2/3
```

---

# Chapter 3: Profit, Loss and Discount

## 3.1 Cost Price and Selling Price (ক্রয় ও বিক্রয়মূল্য)

### ব্যাখ্যা
- Profit = SP − CP
- Loss = CP − SP
- Profit বা Loss % সবসময় **CP** এর উপর।

### Q1. An item bought for Tk 800 is sold for Tk 920. Find the profit percent. (800 টাকায় কিনে 920 টাকায় বিক্রি করলে লাভ কত %?)

A) 12%  B) 13%  C) 15%  D) 20%

**Written**
```
Profit = 920 - 800 = 120
Profit% = 120/800 × 100
= 15%
Answer: C) 15%
```
**MCQ Shortcut**
```
10% = 80, 5% = 40
120 = 15%
```

### Q2. The cost price of 12 pens equals the selling price of 10 pens. Find the profit percent. (12টি কলমের ক্রয়মূল্য 10টির বিক্রয়মূল্যের সমান হলে লাভ কত %?)

A) 16⅔%  B) 20%  C) 25%  D) 12%

**Written**
```
12 × CP = 10 × SP
SP/CP = 12/10 = 1.2
Profit = 20%
Answer: B) 20%
```
**MCQ Shortcut**
```
(12 - 10)/10 × 100 = 20%
```

## 3.2 Marked Price (লিখিত মূল্য)

### ব্যাখ্যা
- MP = দোকানে লেখা দাম।
- `MP/CP = (100 + Profit%) / (100 − Discount%)`

### Q1. A shopkeeper wants 17% profit after giving a 10% discount. By what percent above cost should he mark the goods? (10% ছাড় দিয়ে 17% লাভ করতে ক্রয়মূল্যের কত % বেশি দাম লিখতে হবে?)

A) 25%  B) 27%  C) 30%  D) 33%

**Written**
```
Let CP = 100
SP = 117
90% of MP = 117
MP = 130
Markup = 30%
Answer: C) 30%
```
**MCQ Shortcut**
```
117/0.9 = 130
```

### Q2. An item costing Tk 600 is marked at Tk 900 and sold at a 25% discount. Find the profit. (600 টাকার পণ্য 900 লিখে 25% ছাড়ে বিক্রি করলে লাভ কত টাকা?)

A) 50  B) 75  C) 100  D) 125

**Written**
```
Discount = 25% of 900 = 225
SP = 900 - 225 = 675
Profit = 675 - 600 = 75
Answer: B) 75
```
**MCQ Shortcut**
```
900 × 3/4 = 675
```

## 3.3 Discount (ছাড়)

### ব্যাখ্যা
- Discount = MP − SP
- `Discount% = Discount/MP × 100`

### Q1. A shirt marked Tk 1200 is sold for Tk 960. Find the discount percent. (1200 টাকার শার্ট 960 টাকায় বিক্রি হলে ছাড় কত %?)

A) 15%  B) 20%  C) 25%  D) 30%

**Written**
```
Discount = 1200 - 960 = 240
% = 240/1200 × 100 = 20%
Answer: B) 20%
```
**MCQ Shortcut**
```
960/1200 = 4/5 → 20% off
```

### Q2. "Buy 4, get 1 free" is equal to what discount? (4টি কিনলে 1টি ফ্রি মানে কত % ছাড়?)

A) 15%  B) 20%  C) 25%  D) 30%

**Written**
```
Items received = 5
Items paid for = 4
Free = 1
Discount = 1/5 × 100 = 20%
Answer: B) 20%
```
**MCQ Shortcut**
```
Free / Total received = 1/5
```

## 3.4 False Weight (ভুল ওজন)

### ব্যাখ্যা
দোকানি ক্রয়মূল্যে বিক্রি করার কথা বলে কম ওজন দিলে:
`Profit% = কম দেওয়া পরিমাণ / আসলে দেওয়া পরিমাণ × 100`

### Q1. A trader sells at cost price but gives 800 g instead of 1 kg. Find his profit percent. (1 kg এর বদলে 800 g দিলে লাভ কত %?)

A) 20%  B) 22%  C) 25%  D) 30%

**Written**
```
Gets money for 1000 g
Gives only 800 g
Gain = 200 g
Profit% = 200/800 × 100 = 25%
Answer: C) 25%
```
**MCQ Shortcut**
```
200/800 = 1/4
```

### Q2. A trader marks the price 10% above cost and also gives 10% less weight. Find his actual profit. (দাম 10% বেশি ও ওজন 10% কম দিলে প্রকৃত লাভ কত?)

A) 20%  B) 21%  C) 22²⁄₉%  D) 25%

**Written**
```
Let cost of 1 g = 1
He charges for 100 g = 110
He gives 90 g, which costs him 90
Profit = 20
Profit% = 20/90 × 100 = 22²⁄₉%
Answer: C) 22²⁄₉%
```
**MCQ Shortcut**
```
110/90 = 11/9
Gain = 2/9
```

---

# Chapter 4: Simple and Compound Interest

## 4.1 Simple Interest (সরল সুদ)

### ব্যাখ্যা
- `I = Prn/100`
- `A = P + I`
- প্রতি বছর সুদ একই থাকে।

### Q1. Find the simple interest on Tk 8000 at 9% for 3 years. (8000 টাকার 9% হারে 3 বছরের সরল সুদ কত?)

A) 1960  B) 2060  C) 2160  D) 2260

**Written**
```
I = 8000 × 9 × 3/100
I = 2160
Answer: C) 2160
```
**MCQ Shortcut**
```
Total rate = 27%
27% of 8000 = 2160
```

### Q2. A sum amounts to Tk 6200 in 2 years and Tk 6800 in 3 years at simple interest. Find the principal. (2 বছরে সুদাসল 6200, 3 বছরে 6800 হলে আসল কত?)

A) 4800  B) 5000  C) 5200  D) 5600

**Written**
```
1 year interest = 6800 - 6200 = 600
2 years interest = 1200
Principal = 6200 - 1200 = 5000
Answer: B) 5000
```
**MCQ Shortcut**
```
6200 - 2 × 600 = 5000
```

## 4.2 Compound Interest (চক্রবৃদ্ধি সুদ)

### ব্যাখ্যা
- `A = P(1 + r/100)ⁿ`
- `CI = A − P`
- বছরে 2 বার হলে হার `r/2`, সময় `2n`।

### Q1. Find the compound interest on Tk 5000 at 10% for 2 years. (5000 টাকার 10% হারে 2 বছরের চক্রবৃদ্ধি সুদ কত?)

A) 1000  B) 1050  C) 1100  D) 1150

**Written**
```
1st year interest = 500
2nd year interest = 10% of 5500 = 550
CI = 1050
Answer: B) 1050
```
**MCQ Shortcut**
```
10 + 10 + 1 = 21%
21% of 5000 = 1050
```

### Q2. Find the amount of Tk 10000 for 1 year at 20% per year, compounded half-yearly. (ষাণ্মাসিক চক্রবৃদ্ধিতে সুদাসল কত?)

A) 12000  B) 12100  C) 12200  D) 12400

**Written**
```
Rate per half year = 10%
Periods = 2
A = 10000 × 1.1 × 1.1
A = 12100
Answer: B) 12100
```
**MCQ Shortcut**
```
21% of 10000 = 2100
```

## 4.3 Difference of CI and SI (CI ও SI এর পার্থক্য)

### ব্যাখ্যা
- **2 বছর:** `D = P(r/100)²`
- **3 বছর:** `D = P(r/100)² × (3 + r/100)`

### Q1. Find CI − SI on Tk 4000 for 2 years at 5%. (পার্থক্য কত?)

A) 5  B) 10  C) 15  D) 20

**Written**
```
SI = 4000 × 5 × 2/100 = 400
CI = 4000 × (1.05)² - 4000 = 410
Difference = 10
Answer: B) 10
```
**MCQ Shortcut**
```
4000 × (1/20)² = 4000/400 = 10
```

### Q2. Find CI − SI on Tk 1000 for 3 years at 10%. (3 বছরের পার্থক্য কত?)

A) 21  B) 30  C) 31  D) 33

**Written**
```
SI = 300
CI = 1000 × 1.331 - 1000 = 331
Difference = 31
Answer: C) 31
```
**MCQ Shortcut**
```
1000 × 0.01 × 3.1 = 31
```

---

**পরের অংশ (Part 2):** Ratio, Average, Mixture, Ages
