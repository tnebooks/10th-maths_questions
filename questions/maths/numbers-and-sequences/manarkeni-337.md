---
choices:
  - "90"
  - "286"
  - "570"
answers:
  - "1062"
tags:
  - "manarkeni"
---
Find the greatest number that divides 2160 and 3240, leaving remainders of 36 and 54, respectively.

---
Let's apply Euclid's division algorithm to find the largest number that divides 2160 and 3240 with remainders of 36 and 54, respectively.

Since the remainders are 36, 54 respectively the required number is the HCF of the number 2160 - 36 = 2124,
3240 - 54 = 3186.

Applying Euclid's division algorithm to find the HCF of the new numbers 2124 and 3186:
3186 = 2124 × 1 + 1062 (quotient: 1, remainder: 1062)
2124 = 1062 × 2 + 0 (quotient: 2, remainder: 0)

Therefore, HCF of 3186, 2124 = 1062 and so the required number is 63.
