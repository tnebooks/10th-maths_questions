---
choices:
  - "26 boxes with 10 bolts left"
  - "28 boxes with 20 bolts left"
  - "30 boxes with 20 bolts left"
answers:
  - "27 boxes with 10 bolts left"
tags:
  - "manarkeni"
---
In a factory, 820 bolts need to be packed in boxes. Each box can hold 30 bolts. What is the minimum number of boxes required to pack all the bolts, and how many bolts will be left unpacked?

---
To find the minimum number of boxes required to pack all the bolts and the number of bolts left unpacked, we can use Euclid's division lemma.

According to Euclid's division lemma, for any positive integers 'a' and 'b', there exist unique integers 'q' (quotient) and 'r' (remainder) such that:

a = bq + r, where 0 ≤ r < b

Total number of bolts: a = 820
Number of bolts per box: b = 30

Using Euclid's division lemma:

820 = (30 × 27) + 10, since 820/30 = 27 and the remainder is 10.

So, we will need 27 boxes to pack 810 bolts (27 × 30 = 810).

Therefore, the minimum number of boxes required to pack all the bolts is 27, and there will be 10 bolts left unpacked.
