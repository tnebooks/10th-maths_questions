---
choices:
  - "288"
  - "2018"
  - "4324"
answers:
  - "3748"
tags:
  - "manarkeni"
---
Let X be the set consisting of the first 2018 terms of the arithmetic progression 1, 6, 11, ... and Y be the set consisting of the first 2018 terms of the arithmetic 9, 16, 23, ... .Then, the number of elements in the set X ∪ Y is _____.

---
X = {1, 6, 11, 16, ....} with 2018 terms
nth term of an AP = a + (n - 1)d
Here, a = 1, n = 2018, d = 5
X₂₀₁₈ = 1 + (2017)5 = 10086
So, X = {1, 6, 11, ..., 10086}
Y = {9, 16, 23, 30, ...} with 2018 terms
Here, a = 9, n = 2018, d = 7
Y₂₀₁₈ = 9 + (2017)7 = 14128
So, Y = {9, 16, 23, ..., 14128}
To find X ∩ Y,
As the next term is increasing by 5 in X and it is increasing by 7 in Y, the next term in the intersection of X and Y will increase by 35.
As observed, the first term of X ∩ Y is 16 and the next term will be (16 + 35 = 51).
X ∩ Y = {16, 51, ...}
To find the number of terms in X ∩ Y,
we know that the last term will be less than or equal to 10086
a + (n - 1)d ≤ 10086
16 + (n - 1)35 ≤ 10086
35n - 35 ≤ 10070
35n ≤ 10105
n ≤ 288.71
Hence, n = 288
n(X ∪ Y) = n(X) + n(Y) - n(X ∩ Y)
= 2018 + 2018 - 288
= 3748
