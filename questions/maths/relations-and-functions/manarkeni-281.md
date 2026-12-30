---
choices:
  - "{(0,1), (1, 2), (2, 3 ), (3, 4), (4, 5), (5, 6)}"
  - "{(1,1), (2, 3), (3, 3 ), (3, 4), (4, 5), (5, 6)}"
  - "{(a,1), (b, 2), (c, 3 ), (d, 4),, (4 ,5), (7, 6)}"
answers:
  - "{(0,a), (1, b), (2, c), (3, d), (4, e), (5, f)}"
tags:
  - "manarkeni"
---
f = {(0,1), (1, 2), (2, 3 ), (3, 4), (4, 5), (5, 6)}
g = {(1, a), (2, b), (3, c ), (4, d), (5, e), (6, f)}
Which of the following represents the composition gof?

---
gof(x) means g(f(x))
So, g(f(0)) = g(1) = a
g(f(1)) = g(2) = b
g(f(2)) = g(3) = c
g(f(3)) = g(4) = d
g(f(4)) = g(5) = e
g(f(5)) = g(6) = f
Therefore, gof = {(0,a), (1, b), (2, c), (3, d), (4, e), (5, f)}
