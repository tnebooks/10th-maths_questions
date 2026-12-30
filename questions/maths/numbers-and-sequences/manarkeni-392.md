---
choices:
  - "f(n) = 1/(n - 3)\nf(100) = 1/97"
  - "f(n) = 1/(n - 2)\nf(100) = 1/98"
  - "f(n) = 1/(n² - 5n + 6)\nf(100) = 1/9900"
answers:
  - "f(n) = 1/(n² - 5n + 6)\nf(100) = 1/9506"
tags:
  - "manarkeni"
---
A function f(x) of the form 1/g(x) is defined for all the real numbers except at x = 2 and 3. If f(4) = 1/2, f(5) = 1/6 and f(6) = 1/12, then find f(n) and f(100).

---
As the function is not defined for the real numbers x = 2 and 3, it means the denominator has to be (x - 2) and (x - 3).
So, f(x) = 1/[(x - 2).(x - 3)]
f(n) = 1/(n - 2).(n - 3) = 1/(n² - 5n + 6)
f(100) = 1/(98).(97) = 1/9506
