---
choices:
  - "1.58"
  - "1.122"
  - "3.16"
answers:
  - "2.244"
tags:
  - "manarkeni"
---
In a survey of the ages of students in a school, the age intervals are split equally from 8 years to 18 years as 5 groups and the number of students in each group(frequencies) are 5, 15, 20, 25, 10 respectively. Find the standard deviation of the ages of the students.

---
The age intervals are 8-10, 10-12, 12-14, 14-16 and 16-18. Their corresponding frequencies are 5, 15, 20, 25 and 10 respectively.

We use assumed mean method to find standard deviation:
σ = c × √[(∑fᵢdᵢ² / N) - (∑fᵢdᵢ / N)²],
where,
dᵢ = (xᵢ - A) / c (xᵢ - mid values, A - assumed mean, c - width of the interval)
N = ∑fᵢ

Now, the mid values xᵢ for the given intervals are 9, 11, 13, 15, 17.
The assumed mean, A = 13 and c = 2.
N = 5 + 15 + 20 + 25 + 10 = 75.

Now, dᵢ = (xᵢ - A) / c, i = 1, 2, 3, 4, 5
dᵢ : -2, -1, 0, 1, 2
dᵢ² : 4, 1, 0, 1, 4
fᵢdᵢ : -10, -15, 0, 25, 20 ⇒ ∑fᵢdᵢ = 20
fᵢdᵢ² : 20, 15, 0, 25, 40 ⇒ ∑fᵢdᵢ² = 100

σ = c × √[(∑fᵢdᵢ² / N) - (∑fᵢdᵢ / N)²]
σ = 2 × √[(100 / 75) - (20 / 75)²]
σ ≈ 2 × √[1.33 - 400/5625]
σ ≈ 2 × √[1.33 - 0.071]
σ ≈ 2 × √1.259
σ ≈ 2 × 1.122
σ ≈ 2.244
