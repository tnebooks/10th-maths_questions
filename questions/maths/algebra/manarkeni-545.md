---
choices:
  - "The degree of G(x) is at most min(m, n), and the degree of L(x) is at most m * n."
  - "The degree of G(x) is at most max(m, n), and the degree of L(x) is at most m + n."
  - "The degree of G(x) is at most max(m, n), and the degree of L(x) is at most m * n."
answers:
  - "The degree of G(x) is at most min(m, n), and the degree of L(x) is at most m + n."
tags:
  - "manarkeni"
---
Consider two polynomials in variable x, P(x) and Q(x), with non-zero coefficients. Let their GCD be G(x) and their LCM be L(x). If the degree of P(x) is m and the degree of Q(x) is n, what can be said about the degrees of G(x) and L(x)?

---
When finding the GCD of two polynomials, the degree of the resulting GCD polynomial is at most the minimum of the degrees of the two input polynomials.

On the other hand, when finding the LCM of two polynomials, the degree of the resulting LCM polynomial is at most the sum of the degrees of the two input polynomials.

Hence, the degree of G(x) is at most min(m, n), and the degree of L(x) is at most m + n.
