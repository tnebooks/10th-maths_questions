---
choices:
  - "1"
  - "41"
  - "49"
answers:
  - "9"
tags:
  - "manarkeni"
---
Find the remainder when (9)¹⁰¹ is divided by 50.

---
We know that 9² = 81
9⁴ = (9²)² = 81 × 81 = 6561
6561 (mod 50)
≡ 11 (mod 50)

9¹⁰¹ (mod 50) = 9¹⁰⁰ (mod 50) × 9 (mod 50)
≡ (9⁴)²⁵ (mod 50) × 9 (mod 50)
≡ (11)²⁵ (mod 50) × 9 (mod 50)
Now,
11⁵ (mod 50) ≡ 11² (mod 50) × 11² (mod 50) × 11 (mod 50) ≡ 21 (mod 50) × 21 (mod 50) × 11 (mod 50) ≡ 4851 (mod 50) ≡ 1 (mod 50)
So,
(11)²⁵ (mod 50) × 9 (mod 50)
≡ (11)⁵ (mod 50) × 9 (mod 50)
≡ 1 (mod 50) × 9 (mod 50)
≡ 9 (mod 50)
