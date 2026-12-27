# IBA Based Math: Detailed Notes (Part 4)

**পড়ার নিয়ম**

1. আগে বাংলা ব্যাখ্যা ও সূত্র পড়ো।
2. সমাধান ঢেকে রেখে প্রশ্নটি নিজে করো।
3. প্রথমে **Written**, তারপর **MCQ Shortcut** শেখো।
4. প্রতিটি sub-topic এ 2টি MCQ আছে।

---

# Chapter 13: Exponents, Surds and Logarithms

## 13.1 Laws of Indices (সূচকের সূত্র)

### ব্যাখ্যা
- `aᵐ × aⁿ = aᵐ⁺ⁿ`
- `aᵐ ÷ aⁿ = aᵐ⁻ⁿ`
- `(aᵐ)ⁿ = aᵐⁿ`
- `a⁻ⁿ = 1/aⁿ`, `a⁰ = 1` (a ≠ 0)

### Q1. Find the value of 8^(2/3). (মান কত?)

A) 2  B) 4  C) 6  D) 16

**Written**
```
8 = 2³
(2³)^(2/3) = 2²
= 4
Answer: B) 4
```
**MCQ Shortcut**
```
Cube root of 8 = 2, then square = 4
```

### Q2. If 3^x + 3^(x+1) = 108, find x. (x কত?)

A) 2  B) 3  C) 4  D) 5

**Written**
```
3^x (1 + 3) = 108
3^x = 27
x = 3
Answer: B) 3
```
**MCQ Shortcut**
```
x = 3: 27 + 81 = 108 ✓
```

## 13.2 Surds (করণী)

### ব্যাখ্যা
- `√(ab) = √a × √b`
- হরে করণী থাকলে **অনুবন্ধী** (conjugate) দিয়ে গুণ করো।

### Q1. Simplify √50 + √18. (সরল করো)

A) √68  B) 8√2  C) 15√2  D) 34

**Written**
```
√50 = 5√2
√18 = 3√2
Sum = 8√2
Answer: B) 8√2
```
**MCQ Shortcut**
```
Take out the square factors: 5 + 3 = 8
```

### Q2. Simplify 1/(√3 − √2). (হর মূলদ করো)

A) √3 − √2  B) √3 + √2  C) √5  D) 1

**Written**
```
Multiply by (√3 + √2)
Denominator = 3 - 2 = 1
Result = √3 + √2
Answer: B) √3 + √2
```
**MCQ Shortcut**
```
If a - b = 1, then 1/(√a - √b) = √a + √b
```

## 13.3 Logarithms (লগারিদম)

### ব্যাখ্যা
- `aˣ = N` হলে `log_a N = x`
- `log mn = log m + log n`
- `log m/n = log m − log n`
- `log mⁿ = n log m`

### Q1. Find log₁₀25 + log₁₀4. (মান কত?)

A) 1  B) 2  C) 29  D) 100

**Written**
```
log(25 × 4)
= log 100
= 2
Answer: B) 2
```
**MCQ Shortcut**
```
100 = 10²
```

### Q2. If log₃(x − 1) = 2, find x. (x কত?)

A) 7  B) 8  C) 9  D) 10

**Written**
```
x - 1 = 3²
x - 1 = 9
x = 10
Answer: D) 10
```
**MCQ Shortcut**
```
log₃9 = 2, so x - 1 = 9
```

---

# Chapter 14: Sequence and Series

## 14.1 Arithmetic Progression (সমান্তর ধারা)

### ব্যাখ্যা
- সাধারণ অন্তর `d`
- n-তম পদ: `a + (n−1)d`
- যোগফল: `n/2 × [2a + (n−1)d]`

### Q1. Find the 15th term of 4, 7, 10, ... (15তম পদ কত?)

A) 43  B) 46  C) 49  D) 52

**Written**
```
a = 4, d = 3
T15 = 4 + 14 × 3
= 46
Answer: B) 46
```
**MCQ Shortcut**
```
nth term = 3n + 1 → 46
```

### Q2. Find the sum of the first 20 terms of 2, 5, 8, ... (প্রথম 20 পদের যোগফল কত?)

A) 590  B) 600  C) 610  D) 650

**Written**
```
Sum = 20/2 × (2×2 + 19×3)
= 10 × 61
= 610
Answer: C) 610
```
**MCQ Shortcut**
```
Last term = 59
(2 + 59) × 10 = 610
```

## 14.2 Geometric Progression (গুণোত্তর ধারা)

### ব্যাখ্যা
- সাধারণ অনুপাত `r`
- n-তম পদ: `arⁿ⁻¹`
- যোগফল: `a(rⁿ−1)/(r−1)`
- অসীম ধারা (|r| < 1): `a/(1−r)`

### Q1. Find the sum of the first 6 terms of 2, 4, 8, ... (6 পদের যোগফল কত?)

A) 62  B) 64  C) 126  D) 128

**Written**
```
Sum = 2(2⁶ - 1)/(2 - 1)
= 2 × 63
= 126
Answer: C) 126
```
**MCQ Shortcut**
```
Next term (128) - first term (2) = 126
```

### Q2. Find the sum: 12 + 6 + 3 + ... to infinity. (অসীম যোগফল কত?)

A) 21  B) 22.5  C) 24  D) 36

**Written**
```
a = 12, r = 1/2
Sum = 12/(1 - 1/2)
= 24
Answer: C) 24
```
**MCQ Shortcut**
```
When r = 1/2, sum = 2a
```

## 14.3 Special Sums (বিশেষ যোগফল)

### ব্যাখ্যা
- `1+2+...+n = n(n+1)/2`
- প্রথম n বিজোড় সংখ্যার যোগফল = `n²`
- প্রথম n জোড় সংখ্যার যোগফল = `n(n+1)`
- `1²+2²+...+n² = n(n+1)(2n+1)/6`

### Q1. Find the sum of the first 25 odd numbers. (যোগফল কত?)

A) 600  B) 625  C) 650  D) 676

**Written**
```
Sum = n²
= 25²
= 625
Answer: B) 625
```
**MCQ Shortcut**
```
25² = 625
```

### Q2. Find 1² + 2² + ... + 10². (বর্গের যোগফল কত?)

A) 285  B) 355  C) 385  D) 3025

**Written**
```
= 10 × 11 × 21/6
= 385
Answer: C) 385
```
**MCQ Shortcut**
```
10×11×21 = 2310
2310/6 = 385
```

---

# Chapter 15: Sets

## 15.1 Two Sets (দুটি সেট)

### ব্যাখ্যা
- `n(A∪B) = n(A) + n(B) − n(A∩B)`
- শুধু A = `n(A) − n(A∩B)`

### Q1. In a group of 80 people, everyone reads at least one of two papers. 50 read X and 45 read Y. How many read both? (উভয়টি কতজন পড়ে?)

A) 5  B) 15  C) 30  D) 35

**Written**
```
80 = 50 + 45 - both
both = 15
Answer: B) 15
```
**MCQ Shortcut**
```
50 + 45 - 80 = 15
```

### Q2. 40 students play cricket, of whom 12 also play football. How many play only cricket? (শুধু ক্রিকেট কতজন?)

A) 12  B) 28  C) 40  D) 52

**Written**
```
Only cricket = 40 - 12 = 28
Answer: B) 28
```
**MCQ Shortcut**
```
Total of A minus common part
```

## 15.2 Three Sets (তিনটি সেট)

### ব্যাখ্যা
`n(A∪B∪C) = A + B + C − AB − BC − CA + ABC`
এখানে AB মানে A ও B উভয়ে আছে।

### Q1. A=30, B=25, C=20, AB=10, BC=8, CA=6 and ABC=4. Find the number in at least one set. (অন্তত একটিতে কতজন?)

A) 51  B) 55  C) 59  D) 75

**Written**
```
= 75 - 24 + 4
= 55
Answer: B) 55
```
**MCQ Shortcut**
```
Singles - pairs + triple
```

### Q2. Using the data of Q1, how many are in exactly two sets? (ঠিক দুটিতে কতজন?)

A) 12  B) 16  C) 20  D) 24

**Written**
```
Exactly two = (AB + BC + CA) - 3 × ABC
= 24 - 12
= 12
Answer: A) 12
```
**MCQ Shortcut**
```
6 + 4 + 2 = 12
```

## 15.3 Subsets (উপসেট)

### ব্যাখ্যা
- n টি উপাদানের উপসেট `2ⁿ`
- প্রকৃত উপসেট `2ⁿ − 1`

### Q1. How many subsets does {a, b, c, d} have? (উপসেট কয়টি?)

A) 4  B) 8  C) 15  D) 16

**Written**
```
n = 4
2⁴ = 16
Answer: D) 16
```
**MCQ Shortcut**
```
2ⁿ
```

### Q2. A set has 31 proper subsets. How many elements does it have? (উপাদান কয়টি?)

A) 4  B) 5  C) 6  D) 31

**Written**
```
2ⁿ - 1 = 31
2ⁿ = 32
n = 5
Answer: B) 5
```
**MCQ Shortcut**
```
31 + 1 = 2⁵
```

---

# Chapter 16: Geometry

## 16.1 Lines and Angles (রেখা ও কোণ)

### ব্যাখ্যা
- সরলরেখায় কোণের যোগফল 180°
- সম্পূরক কোণ: যোগফল 180°, পূরক কোণ: যোগফল 90°
- বিপ্রতীপ কোণ সমান।

### Q1. Two supplementary angles are in the ratio 4:5. Find the smaller. (ছোট কোণটি কত?)

A) 40°  B) 80°  C) 100°  D) 110°

**Written**
```
4x + 5x = 180
x = 20
Smaller = 80°
Answer: B) 80°
```
**MCQ Shortcut**
```
180 × 4/9 = 80
```

### Q2. An angle is 20° more than its complement. Find the angle. (কোণটি কত?)

A) 35°  B) 55°  C) 70°  D) 100°

**Written**
```
x + (x - 20) = 90
2x = 110
x = 55°
Answer: B) 55°
```
**MCQ Shortcut**
```
(90 + 20)/2 = 55
```

## 16.2 Triangles (ত্রিভুজ)

### ব্যাখ্যা
- তিন কোণের যোগফল 180°
- বহিঃকোণ = বিপরীত দুই অন্তঃকোণের যোগফল
- যেকোনো দুই বাহুর যোগফল তৃতীয় বাহুর চেয়ে বড়।

### Q1. The angles of a triangle are in the ratio 2:3:4. Find the largest. (বৃহত্তম কোণ কত?)

A) 60°  B) 70°  C) 80°  D) 90°

**Written**
```
9x = 180
x = 20
Largest = 80°
Answer: C) 80°
```
**MCQ Shortcut**
```
180 × 4/9 = 80
```

### Q2. Two sides of a triangle are 5 and 9. Which can be the third side? (তৃতীয় বাহু কোনটি হতে পারে?)

A) 3  B) 4  C) 10  D) 14

**Written**
```
9 - 5 < x < 9 + 5
4 < x < 14
Answer: C) 10
```
**MCQ Shortcut**
```
Between difference and sum, not equal
```

## 16.3 Pythagoras (পিথাগোরাস)

### ব্যাখ্যা
- `c² = a² + b²`
- Triplet: (3,4,5), (5,12,13), (8,15,17), (7,24,25)
- বর্গের কর্ণ = `a√2`

### Q1. A man walks 8 km north and then 15 km east. How far is he from the start? (শুরু থেকে দূরত্ব কত?)

A) 17  B) 19  C) 21  D) 23

**Written**
```
d² = 64 + 225 = 289
d = 17 km
Answer: A) 17
```
**MCQ Shortcut**
```
Triplet (8, 15, 17)
```

### Q2. The diagonal of a square is 10√2. Find its area. (বর্গের ক্ষেত্রফল কত?)

A) 50  B) 100  C) 150  D) 200

**Written**
```
a√2 = 10√2
a = 10
Area = 100
Answer: B) 100
```
**MCQ Shortcut**
```
Area = d²/2 = 200/2
```

## 16.4 Polygons (বহুভুজ)

### ব্যাখ্যা
- অন্তঃকোণের যোগফল `(n−2) × 180°`
- বহিঃকোণের যোগফল 360°
- কর্ণের সংখ্যা `n(n−3)/2`

### Q1. Find the sum of the interior angles of a hexagon. (ষড়ভুজের অন্তঃকোণের যোগফল কত?)

A) 540°  B) 720°  C) 900°  D) 1080°

**Written**
```
(6 - 2) × 180 = 720°
Answer: B) 720°
```
**MCQ Shortcut**
```
4 triangles × 180
```

### Q2. How many diagonals does an octagon have? (অষ্টভুজের কর্ণ কয়টি?)

A) 16  B) 20  C) 24  D) 28

**Written**
```
8 × (8 - 3)/2 = 20
Answer: B) 20
```
**MCQ Shortcut**
```
8C2 - 8 = 28 - 8 = 20
```

## 16.5 Circles (বৃত্ত)

### ব্যাখ্যা
- কেন্দ্রস্থ কোণ = 2 × পরিধিস্থ কোণ
- অর্ধবৃত্তস্থ কোণ = 90°
- কেন্দ্র থেকে জ্যা এর উপর লম্ব জ্যাকে সমদ্বিখণ্ডিত করে।

### Q1. An arc makes an angle of 100° at the centre. What angle does it make at the circumference? (পরিধিতে কোণ কত?)

A) 25°  B) 50°  C) 100°  D) 200°

**Written**
```
Angle = 100/2 = 50°
Answer: B) 50°
```
**MCQ Shortcut**
```
Half of the central angle
```

### Q2. A circle of radius 13 has a chord 5 units from the centre. Find the chord length. (জ্যা এর দৈর্ঘ্য কত?)

A) 12  B) 18  C) 24  D) 26

**Written**
```
Half chord² = 13² - 5² = 144
Half chord = 12
Chord = 24
Answer: C) 24
```
**MCQ Shortcut**
```
(5, 12, 13) → 12 × 2
```

---

# Chapter 17: Mensuration

## 17.1 Rectangle and Triangle (আয়তক্ষেত্র ও ত্রিভুজ)

### ব্যাখ্যা
- আয়তক্ষেত্র: `lw`, পরিসীমা `2(l+w)`
- ত্রিভুজ: `½bh`
- সমবাহু ত্রিভুজ: `(√3/4)a²`

### Q1. The perimeter of a rectangle is 40 and its length is 12. Find the area. (ক্ষেত্রফল কত?)

A) 80  B) 96  C) 120  D) 336

**Written**
```
12 + w = 20
w = 8
Area = 96
Answer: B) 96
```
**MCQ Shortcut**
```
Half perimeter 20 → 12 × 8
```

### Q2. Find the area of an equilateral triangle with side 8. (ক্ষেত্রফল কত?)

A) 8√3  B) 16√3  C) 32√3  D) 64√3

**Written**
```
Area = (√3/4) × 64
= 16√3
Answer: B) 16√3
```
**MCQ Shortcut**
```
64/4 = 16
```

## 17.2 Circle Area (বৃত্তের ক্ষেত্রফল)

### ব্যাখ্যা
- ক্ষেত্রফল `πr²`, পরিধি `2πr`
- বৃত্তকলা: `(θ/360) × πr²`

### Q1. The circumference of a circle is 44 cm. Find its area. Use π = 22/7. (ক্ষেত্রফল কত?)

A) 144  B) 154  C) 164  D) 616

**Written**
```
2 × 22/7 × r = 44
r = 7
Area = 22/7 × 49 = 154 cm²
Answer: B) 154
```
**MCQ Shortcut**
```
Circumference 44 → r = 7 → area 154
```

### Q2. Find the area of a sector of radius 6 and angle 60°. (বৃত্তকলার ক্ষেত্রফল কত?)

A) 6π  B) 12π  C) 18π  D) 36π

**Written**
```
Area = 60/360 × π × 36
= 6π
Answer: A) 6π
```
**MCQ Shortcut**
```
60° is 1/6 of the circle
```

## 17.3 Solids (ঘনবস্তু)

### ব্যাখ্যা
- আয়তাকার ঘনবস্তু: `lwh`
- সিলিন্ডার: `πr²h`
- কোণক: `⅓πr²h`
- গোলক: `(4/3)πr³`

### Q1. How many cubes of side 2 cm fit in a box 10 cm × 8 cm × 6 cm? (কতটি ঘনক রাখা যাবে?)

A) 40  B) 60  C) 80  D) 240

**Written**
```
(10/2) × (8/2) × (6/2)
= 5 × 4 × 3
= 60
Answer: B) 60
```
**MCQ Shortcut**
```
480/8 = 60
```

### Q2. If the radius of a cylinder is doubled and its height is halved, its volume becomes? (আয়তন কত গুণ হয়?)

A) Same  B) 2 times  C) 4 times  D) Half

**Written**
```
New volume = π(2r)² × h/2
= 2πr²h
Answer: B) 2 times
```
**MCQ Shortcut**
```
2² × 1/2 = 2
```

---

**পরের অংশ (Part 5):** Coordinate Geometry, Permutation and Combination, Probability, Data Interpretation, Clock and Calendar
