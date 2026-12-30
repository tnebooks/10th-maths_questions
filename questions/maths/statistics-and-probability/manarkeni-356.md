---
choices:
  - "0.5"
  - "0.7"
  - "0.9"
answers:
  - "0.6"
tags:
  - "manarkeni"
---
If X and Y are two events such that P(X ∪ Y) = 0.8, P(X ∩ Y) = 0.2 and P(Y′) = 0.4, then what is the probability of exactly one of two events occurring.

---
P(X ∪ Y) = P(X) + P(Y) - P(X ∩ Y)
=> P(X ∪ Y) = P(X) + 1 - P(Y′) - P(X ∩ Y) [since P(Y) = 1 - P(Y′)]
=> 0.8 = P(X) + 1 - 0.4 - 0.2
=> 0.8 = P(X) + 0.4
=> P(X) = 0.8 - 0.4
=> P(X) = 0.4
Exactly one of X and Y is given by (X ∩ Y′) ∪ (X′ ∩ Y)
=> P(X ∩ Y′) ∪ (X′ ∩ Y) = P(X ∩ Y′) + P(X′ ∩ Y)
=> P(X ∩ Y′) ∪ (X′ ∩ Y) = P(X) - P(X ∩ Y) + P(Y) - P(X ∩ Y)
=> P(X ∩ Y′) ∪ (X′ ∩ Y) = 0.4 - 0.2 + 0.6 - 0.2
=> P(X ∩ Y′) ∪ (X′ ∩ Y) = 0.6
