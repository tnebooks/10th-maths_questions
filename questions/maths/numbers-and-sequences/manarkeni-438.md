---
choices:
  - "Sₙ = 2n/3 - [1/27](1 - 1/10ⁿ) & 3"
  - "Sₙ = 2n/3 - [2/27](1 - 1/10ⁿ) & 3.93"
  - "Sₙ = 3n/2 - [27/2](1 - 1/10ⁿ) & 4"
answers:
  - "Sₙ = 2n/3 - [2/27](1 - 1/10ⁿ) & 3.923"
tags:
  - "manarkeni"
---
Find the sum to n terms of the series 0.6 + 0.66 + 0.666 +...... along with the sum of first 6 terms.

---
The given series is neither Arithmetic nor Geometric series. So it can be split into two series.

0.6 + 0.66 + 0.666 + .... + n terms = 6(1/10 + 11/100 + 111/1000 + .... + n terms)
= [6/9](9/10 + 99/100 + 999/1000 + ... + n terms)
= [6/9][(1 - 1/10) + (1 - 1/100) + (1 - 1/1000) + ... + n terms]
= [6/9][1 + 1 + ... + n terms - (1/10 + 1/100 + 1/1000 + ... + n terms)]
= 6n/9 - 6/9(Sₙ), since (1/10 + 1/100 + 1/1000 + ... + n terms) is a geometric series.

We have, Sₙ = [a(rⁿ - 1)] / (r - 1)
Here a = 1/10 and r = 1/100
Therefore, by substituting the values we get,
Sₙ = 2n/3 - [2/27](1 - 1/10ⁿ)

Now if we substitute, n = 6 in the above equation we get the result as 3.923.
