---
choices:
  - "3.6"
  - "4.2"
  - "5.9"
answers:
  - "2.5"
tags:
  - "manarkeni"
---
Let X represent the sum of all odd natural numbers starting from the largest single-digit prime number up to the two-digit prime number immediately succeeding 39. Y represents the difference between the sum of the cubes of the first 7 natural numbers and the sum of the first 7 natural numbers. Calculate (X + Y)/(Y - X).

---
The largest single-digit prime number is 7, and the two-digit prime number following 39 is 41.

The series: 7 + 9 + 11 + ... + 41 = X
To find n: we have n = (41 - 7)/2 + 1 = 18
X = n² = 18² = 324.

The difference between the sum of the cubes of the first 7 natural numbers and the sum of the first 7 natural numbers:

⇒ Y = (1³ + 2³ + 3³ + ... + 7³) - (1 + 2 + 3 + ... + 7)
⇒ Y = [n(n+1)/2]² - [n(n+1)/2]
⇒ Y = [7(8)/2]² - [7(8)/2]
⇒ Y = [49×16] - 28
⇒ Y = 756

X + Y = 1080; Y - X = 432
(X + Y)/(Y - X) = 2.5, which is the required answer.
