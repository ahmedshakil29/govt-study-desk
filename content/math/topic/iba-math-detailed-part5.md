# IBA Based Math: Detailed Notes (Part 5)

**পড়ার নিয়ম**

1. আগে বাংলা ব্যাখ্যা ও সূত্র পড়ো।
2. সমাধান ঢেকে রেখে প্রশ্নটি নিজে করো।
3. প্রথমে **Written**, তারপর **MCQ Shortcut** শেখো।
4. প্রতিটি sub-topic এ 2টি MCQ আছে।

---

# Chapter 18: Coordinate Geometry

## 18.1 Distance and Midpoint (দূরত্ব ও মধ্যবিন্দু)

### ব্যাখ্যা
- দূরত্ব: `√[(x₂−x₁)² + (y₂−y₁)²]`
- মধ্যবিন্দু: `((x₁+x₂)/2, (y₁+y₂)/2)`

### Q1. Find the distance between (−2, 3) and (3, 15). (দূরত্ব কত?)

A) 11  B) 12  C) 13  D) 17

**Written**
```
d² = (3 - (-2))² + (15 - 3)²
= 25 + 144
= 169
d = 13
Answer: C) 13
```
**MCQ Shortcut**
```
Differences 5, 12 → 13
```

### Q2. The midpoint of AB is (4, 5) and A is (1, 2). Find B. (B বিন্দু কত?)

A) (5, 7)  B) (7, 8)  C) (3, 3)  D) (8, 10)

**Written**
```
(1 + x)/2 = 4 → x = 7
(2 + y)/2 = 5 → y = 8
Answer: B) (7, 8)
```
**MCQ Shortcut**
```
B = 2 × midpoint - A
```

## 18.2 Slope and Straight Line (ঢাল ও সরলরেখা)

### ব্যাখ্যা
- ঢাল `m = (y₂−y₁)/(x₂−x₁)`
- রেখা: `y = mx + c`
- সমান্তরাল: `m₁ = m₂`
- লম্ব: `m₁ × m₂ = −1`

### Q1. Find the equation of the line with slope 2 passing through (1, 5). (রেখার সমীকরণ কী?)

A) y = 2x + 3  B) y = 2x + 5  C) y = 2x − 3  D) y = x + 4

**Written**
```
y - 5 = 2(x - 1)
y = 2x + 3
Answer: A) y = 2x + 3
```
**MCQ Shortcut**
```
Put x = 1: 2 + 3 = 5 ✓
```

### Q2. What is the slope of a line perpendicular to y = 4x − 1? (লম্ব রেখার ঢাল কত?)

A) 4  B) −4  C) 1/4  D) −1/4

**Written**
```
4 × m = -1
m = -1/4
Answer: D) -1/4
```
**MCQ Shortcut**
```
Flip and change the sign
```

## 18.3 Area of a Triangle (ত্রিভুজের ক্ষেত্রফল)

### ব্যাখ্যা
`Area = ½ |x₁(y₂−y₃) + x₂(y₃−y₁) + x₃(y₁−y₂)|`

### Q1. Find the area of the triangle with vertices (0,0), (6,0), (0,4). (ক্ষেত্রফল কত?)

A) 10  B) 12  C) 20  D) 24

**Written**
```
Base = 6, Height = 4
Area = ½ × 6 × 4 = 12
Answer: B) 12
```
**MCQ Shortcut**
```
Right triangle: product/2
```

### Q2. Find the area of the triangle with vertices (1,1), (4,1), (4,5). (ক্ষেত্রফল কত?)

A) 5  B) 6  C) 7.5  D) 12

**Written**
```
Base = 4 - 1 = 3
Height = 5 - 1 = 4
Area = 6
Answer: B) 6
```
**MCQ Shortcut**
```
3 × 4/2 = 6
```

---

# Chapter 19: Permutation and Combination

## 19.1 Counting Principle (গণনার মূলনীতি)

### ব্যাখ্যা
- "এবং" (and) হলে **গুণ**
- "অথবা" (or) হলে **যোগ**

### Q1. A man has 4 shirts and 3 trousers. How many different outfits can he wear? (কত রকম পোশাক?)

A) 7  B) 12  C) 24  D) 64

**Written**
```
4 × 3 = 12
Answer: B) 12
```
**MCQ Shortcut**
```
Shirt and trouser → multiply
```

### Q2. How many 3-digit numbers can be made from 1, 2, 3, 4, 5 without repetition? (পুনরাবৃত্তি ছাড়া কতটি?)

A) 10  B) 60  C) 100  D) 125

**Written**
```
1st place: 5 choices
2nd place: 4 choices
3rd place: 3 choices
Total = 60
Answer: B) 60
```
**MCQ Shortcut**
```
5P3 = 5 × 4 × 3
```

## 19.2 Permutation (বিন্যাস)

### ব্যাখ্যা
- `nPr = n!/(n−r)!`
- বৃত্তাকার বিন্যাস: `(n−1)!`
- একত্রে রাখতে হলে তাদের **একটি একক** ধরো।

### Q1. In how many ways can 5 people sit around a round table? (গোল টেবিলে কত ভাবে?)

A) 20  B) 24  C) 60  D) 120

**Written**
```
(5 - 1)! = 4! = 24
Answer: B) 24
```
**MCQ Shortcut**
```
Round table: (n-1)!
```

### Q2. In how many ways can the letters of "TABLE" be arranged so that the vowels are together? (vowel একত্রে রেখে কত ভাবে?)

A) 24  B) 48  C) 72  D) 120

**Written**
```
Vowels A, E form one unit
Units: (AE), T, B, L = 4
Arrangements = 4! = 24
Inside vowels = 2! = 2
Total = 48
Answer: B) 48
```
**MCQ Shortcut**
```
4! × 2! = 48
```

## 19.3 Combination (সমাবেশ)

### ব্যাখ্যা
- `nCr = n!/[r!(n−r)!]`
- `nCr = nC(n−r)`
- Handshake: `nC2`

### Q1. 10 people shake hands with each other once. How many handshakes occur? (মোট করমর্দন কত?)

A) 20  B) 45  C) 90  D) 100

**Written**
```
10C2 = 10 × 9/2
= 45
Answer: B) 45
```
**MCQ Shortcut**
```
n(n-1)/2
```

### Q2. A team of 3 is chosen from 7 people, and one particular person must be included. How many ways? (একজনকে অবশ্যই রেখে কত ভাবে?)

A) 15  B) 20  C) 21  D) 35

**Written**
```
1 person is fixed
Choose 2 from remaining 6
6C2 = 15
Answer: A) 15
```
**MCQ Shortcut**
```
6C2 = 15
```

---

# Chapter 20: Probability

## 20.1 Coins and Dice (মুদ্রা ও ছক্কা)

### ব্যাখ্যা
- `P = অনুকূল / মোট`
- n টি মুদ্রা: মোট `2ⁿ`
- n টি ছক্কা: মোট `6ⁿ`

### Q1. Two coins are tossed. Find the probability of exactly one head. (ঠিক একটি Head এর সম্ভাবনা?)

A) 1/4  B) 1/2  C) 3/4  D) 1

**Written**
```
Outcomes: HH, HT, TH, TT
Favourable: HT, TH
P = 2/4 = 1/2
Answer: B) 1/2
```
**MCQ Shortcut**
```
2C1/2² = 1/2
```

### Q2. A die is thrown. Find the probability of getting a prime number. (মৌলিক সংখ্যা আসার সম্ভাবনা?)

A) 1/6  B) 1/3  C) 1/2  D) 2/3

**Written**
```
Primes: 2, 3, 5
P = 3/6 = 1/2
Answer: C) 1/2
```
**MCQ Shortcut**
```
1 is not prime
```

## 20.2 Cards and Balls (তাস ও বল)

### ব্যাখ্যা
- তাস 52টি: 4 suit, প্রতিটিতে 13
- লাল 26, কালো 26
- Face card (J, Q, K): 12

### Q1. One card is drawn. Find the probability that it is a king or a heart. (King অথবা Heart?)

A) 4/13  B) 17/52  C) 1/4  D) 1/13

**Written**
```
Kings = 4, Hearts = 13
King of hearts counted twice = 1
Favourable = 4 + 13 - 1 = 16
P = 16/52 = 4/13
Answer: A) 4/13
```
**MCQ Shortcut**
```
13 hearts + 3 other kings = 16
```

### Q2. A bag has 5 red and 3 blue balls. Two are drawn together. Find the probability that both are red. (দুটিই লাল?)

A) 5/14  B) 25/64  C) 5/8  D) 2/7

**Written**
```
P = 5/8 × 4/7
= 20/56
= 5/14
Answer: A) 5/14
```
**MCQ Shortcut**
```
5C2/8C2 = 10/28
```

## 20.3 Complement and Independent Events (পূরক ও স্বাধীন ঘটনা)

### ব্যাখ্যা
- `P(না) = 1 − P(হ্যাঁ)`
- স্বাধীন ঘটনা: `P(A ও B) = P(A) × P(B)`

### Q1. A solves a problem with probability 1/2 and B with 1/3, independently. Find the probability that the problem is solved. (সমাধান হওয়ার সম্ভাবনা?)

A) 1/6  B) 1/3  C) 2/3  D) 5/6

**Written**
```
Both fail = 1/2 × 2/3 = 1/3
Solved = 1 - 1/3 = 2/3
Answer: C) 2/3
```
**MCQ Shortcut**
```
1 - (product of failures)
```

### Q2. The probability of rain on each of two days is 0.3, independently. Find the probability of no rain on both days. (দুই দিনই বৃষ্টি না হওয়া?)

A) 0.09  B) 0.40  C) 0.49  D) 0.70

**Written**
```
No rain in a day = 0.7
Both days = 0.7 × 0.7 = 0.49
Answer: C) 0.49
```
**MCQ Shortcut**
```
0.7² = 0.49
```

---

# Chapter 21: Data Interpretation

## 21.1 Table (সারণি)

### ব্যাখ্যা
- আগে শিরোনাম ও একক পড়ো।
- `Percent share = অংশ / মোট × 100`

| Branch | Male | Female |
|---|---|---|
| Dhaka | 60 | 40 |
| Khulna | 30 | 20 |

### Q1. What percent of all employees are female? (মোট কর্মীর কত % নারী?)

A) 30%  B) 40%  C) 50%  D) 60%

**Written**
```
Female = 40 + 20 = 60
Total = 100 + 50 = 150
% = 60/150 × 100 = 40%
Answer: B) 40%
```
**MCQ Shortcut**
```
Both branches are 40%, so overall 40%
```

### Q2. What is the ratio of male employees in Dhaka to Khulna? (পুরুষ কর্মীর অনুপাত?)

A) 1:2  B) 2:1  C) 3:2  D) 4:3

**Written**
```
60 : 30 = 2 : 1
Answer: B) 2:1
```
**MCQ Shortcut**
```
60 is double of 30
```

## 21.2 Bar and Line Chart (বার ও লাইন চার্ট)

### ব্যাখ্যা
- `Growth% = (নতুন − পুরনো)/পুরনো × 100`
- নিচে চার্টের মানগুলো দেওয়া হলো।

```
Profit (crore Tk)
2022 | ████ 40
2023 | █████ 50
2024 | ████ 40
2025 | ██████ 60
```

### Q1. Which year had the highest growth over the previous year? (কোন বছরে প্রবৃদ্ধি সবচেয়ে বেশি?)

A) 2023  B) 2024  C) 2025  D) 2022

**Written**
```
2023: 10/40 = 25%
2024: decrease
2025: 20/40 = 50%
Answer: C) 2025
```
**MCQ Shortcut**
```
Biggest jump on the smallest base
```

### Q2. Find the average yearly profit. (গড় মুনাফা কত?)

A) 45  B) 47.5  C) 50  D) 52.5

**Written**
```
Total = 40 + 50 + 40 + 60 = 190
Average = 190/4 = 47.5
Answer: B) 47.5
```
**MCQ Shortcut**
```
40 + (0 + 10 + 0 + 20)/4 = 47.5
```

## 21.3 Pie Chart (পাই চার্ট)

### ব্যাখ্যা
- `100% = 360°`, `1% = 3.6°`

**Monthly budget = Tk 40000:** Rent 30%, Food 40%, Transport 10%, Savings 20%

### Q1. How much more is spent on food than on rent? (ভাড়ার চেয়ে খাবারে কত বেশি?)

A) 2000  B) 4000  C) 6000  D) 8000

**Written**
```
Difference = 40% - 30% = 10%
10% of 40000 = 4000
Answer: B) 4000
```
**MCQ Shortcut**
```
Subtract percentages first
```

### Q2. What is the central angle for Savings? (Savings এর কোণ কত?)

A) 20°  B) 36°  C) 72°  D) 90°

**Written**
```
20 × 3.6 = 72°
Answer: C) 72°
```
**MCQ Shortcut**
```
1/5 of 360 = 72
```

---

# Chapter 22: Clock, Calendar and Puzzles

## 22.1 Clock (ঘড়ি)

### ব্যাখ্যা
- কোণ `= |30H − 5.5M|` (180° এর বেশি হলে 360 থেকে বিয়োগ)
- মিনিটের কাঁটা: 6°/মিনিট
- ঘণ্টার কাঁটা: 0.5°/মিনিট
- 12 ঘণ্টায় দুই কাঁটা মেলে 11 বার।

### Q1. Find the angle between the hands at 7:20. (কোণ কত?)

A) 90°  B) 100°  C) 110°  D) 120°

**Written**
```
Hour hand = 210 + 10 = 220°
Minute hand = 120°
Angle = 100°
Answer: B) 100°
```
**MCQ Shortcut**
```
|210 - 110| = 100
```

### Q2. How many times do the hands of a clock coincide in 24 hours? (24 ঘণ্টায় কতবার মেলে?)

A) 11  B) 12  C) 22  D) 24

**Written**
```
In 12 hours = 11 times
In 24 hours = 22 times
Answer: C) 22
```
**MCQ Shortcut**
```
11 × 2 = 22
```

## 22.2 Calendar (ক্যালেন্ডার)

### ব্যাখ্যা
- `দিন সংখ্যা ÷ 7` এর ভাগশেষ = odd days
- Leap year: 4 দিয়ে ভাগ যায়; শতবর্ষ হলে 400 দিয়ে যেতে হবে।

### Q1. If 1 January 2026 is Thursday, what day is 26 March 2026? (26 মার্চ কী বার?)

A) Wednesday  B) Thursday  C) Friday  D) Saturday

**Written**
```
Days after 1 January:
January = 30
February = 28
March = 26
Total = 84
84 ÷ 7 = 12, remainder 0
Answer: B) Thursday
```
**MCQ Shortcut**
```
84 is a multiple of 7 → same day
```

### Q2. Which of these is a leap year? (কোনটি leap year?)

A) 1900  B) 2100  C) 2000  D) 2026

**Written**
```
1900 and 2100 are not divisible by 400
2026 is not divisible by 4
2000 is divisible by 400
Answer: C) 2000
```
**MCQ Shortcut**
```
Century year → check 400
```

## 22.3 Logic Puzzles (যুক্তির ধাঁধা)

### ব্যাখ্যা
- ধারা: পার্থক্য, গুণ বা বর্গ খোঁজো।
- দিক ও অবস্থান: ছবি আঁকো।

### Q1. Find the next number: 2, 6, 12, 20, 30, ? (পরের সংখ্যা কত?)

A) 36  B) 40  C) 42  D) 44

**Written**
```
Differences: 4, 6, 8, 10
Next difference = 12
30 + 12 = 42
Answer: C) 42
```
**MCQ Shortcut**
```
n(n+1): 6 × 7 = 42
```

### Q2. In a row, Rahim is 7th from the left and 12th from the right. How many people are in the row? (সারিতে কতজন?)

A) 17  B) 18  C) 19  D) 20

**Written**
```
Total = 7 + 12 - 1
= 18
Answer: B) 18
```
**MCQ Shortcut**
```
Left + Right - 1
```

---

## শেষ কথা: Revision Plan

1. প্রতিদিন 2টি chapter আবার দেখো।
2. ভুল করা প্রশ্নে চিহ্ন দাও।
3. সপ্তাহে অন্তত 2টি timed mock test দাও।
4. পরীক্ষার আগে শুধু সূত্র ও ভুল প্রশ্নগুলো revise করো।
