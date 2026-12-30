---
choices:
  - "6 & 16807"
  - "19608 & 5"
  - "16807 & 5"
answers:
  - "6 & 19608"
tags:
  - "manarkeni"
---
Find the least positive integer n such that 1 + 7 + 7² + ... + 7ⁿ > 10000. Also determine the sum of n terms.

---
To find the least positive integer 'n' such that the sum of the geometric series 1 + 7 + 7² + ... + 7ⁿ exceeds 10,000, we can use the formula for the sum of a geometric series:

Sₙ = a(rⁿ - 1) / (r - 1) ---> (1)
Here a = 1 and r = 7.

1 + 7 + 7² + ... + 7ⁿ > 10000
⇒ 1(7ⁿ - 1) / (7 - 1) > 10000
⇒ (7ⁿ - 1) / 6 > 10000
⇒ 7ⁿ - 1 > 60000
⇒ 7ⁿ > 60001
We have, 7⁵ = 16807 and 7⁶ = 117649.

Hence, the smallest 'n' that satisfies the inequality is n = 6.

Let's calculate the sum up to the 6th term:

By substituting the values of a = 1, r = 7 and n = 6 in (1), we arrive the result 19608 which is the sum of 6 terms.
