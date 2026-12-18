
# Day 17 - Permutation and Combination
## Practice Questions with Detailed Solutions

---

### Q1. In how many ways can 4 different books be arranged?

**Solution:**

Number of books = 4

Since order matters, use permutation.

Number of arrangements = 4!

= 4 × 3 × 2 × 1

= 24

**Answer = 24**

---

### Q2. Find the value of 5C2.

**Solution:**

Formula:

nCr = n! / [r! × (n-r)!]

Given:
n = 5, r = 2

5C2 = 5! / [2! × 3!]

= (5 × 4 × 3!) / (2 × 1 × 3!)

= 20 / 2

= 10

**Answer = 10**

---

### Q3. In how many ways can 2 students be selected from 6 students?

**Solution:**

Total students = 6

Students to be selected = 2

Since selection is involved, use combination.

6C2 = 6! / [2! × 4!]

= (6 × 5) / (2 × 1)

= 30 / 2

= 15

**Answer = 15**

---

### Q4. How many 3-digit numbers can be formed using 1, 2, 3, 4 without repetition?

**Solution:**

Available digits = 4

First position = 4 choices

Second position = 3 choices

Third position = 2 choices

Using multiplication principle:

Total numbers = 4 × 3 × 2

= 24

**Answer = 24**

---

### Q5. Find the value of 6P2.

**Solution:**

Formula:

nPr = n! / (n-r)!

Given:
n = 6, r = 2

6P2 = 6! / (6-2)!

= 6! / 4!

= (6 × 5 × 4!) / 4!

= 6 × 5

= 30

**Answer = 30**

---

### Q6. In how many ways can 5 people sit in a row?

**Solution:**

Number of people = 5

Since arrangement matters, use factorial.

Total arrangements = 5!

= 5 × 4 × 3 × 2 × 1

= 120

**Answer = 120**

---

### Q7. From 8 students, a team of 3 is selected. How many selections are possible?

**Solution:**

Total students = 8

Students selected = 3

Since order does not matter, use combination.

8C3 = 8! / (3! × 5!)

= (8 × 7 × 6) / (3 × 2 × 1)

= 336 / 6

= 56

**Answer = 56**

---

### Q8. How many different arrangements can be made using the letters of CAT?

**Solution:**

Total letters = 3

Letters = C, A, T

All letters are different.

Number of arrangements = 3!

= 3 × 2 × 1

= 6

**Answer = 6**

---

### Q9. In how many ways can 3 boys and 2 girls be arranged in a row?

**Solution:**

Total people = 3 + 2 = 5

Assuming all 5 people are different:

Number of arrangements = 5!

= 5 × 4 × 3 × 2 × 1

= 120

**Answer = 120**

---

### Q10. A committee of 4 people is selected from 7 men and 3 women. How many committees contain exactly 2 women?

**Solution:**

Total men = 7

Total women = 3

Total committee members = 4

Exactly 2 women are required.

Step 1: Select 2 women from 3.

3C2 = 3! / (2! × 1!)

= 3

Step 2: Select remaining 2 men from 7.

7C2 = 7! / (2! × 5!)

= (7 × 6) / 2

= 21

Step 3: Multiply both selections.

Total committees = 3C2 × 7C2

= 3 × 21

= 63

**Answer = 63**

---

# Important Formulas

### 1. Factorial

n! = n × (n-1) × ... × 1

0! = 1

### 2. Permutation

nPr = n! / (n-r)!

Used when order matters.

### 3. Combination

nCr = n! / [r! × (n-r)!]

Used when order does not matter.

### 4. Relationship

nPr = nCr × r!

---

# Quick Revision

| Question | Final Answer |
|---|---:|
| Q1 | 24 |
| Q2 | 10 |
| Q3 | 15 |
| Q4 | 24 |
| Q5 | 30 |
| Q6 | 120 |
| Q7 | 56 |
| Q8 | 6 |
| Q9 | 120 |
| Q10 | 63 |

---

## Learning Outcomes

- Understand permutation and combination.
- Calculate factorials.
- Solve arrangement problems.
- Solve selection problems.
- Apply multiplication principle.
- Solve committee-based questions.

**Companies:** TCS | Infosys | Accenture

**Difficulty:** Moderate to Hard
