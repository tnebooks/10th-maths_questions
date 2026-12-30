---
choices:
  - "x = 0 & x ≠ -1"
  - "x > 0 & x = -1"
  - "x ≠ -1"
answers:
  - "x = -1"
tags:
  - "manarkeni"
---
Consider f(x) = √(x + 1) / (x + 1), g(x) = (1/√x) - 1, and h(x) = ∣x∣. Find all values of x for which [h ∘ (g ∘ f))](x) is undefined.

---
To find the values of x for which the composition (h∘g∘f)(x) is undefined, we need to examine each function in the composition and identify where they might become undefined.

Function f(x) = √(x + 1) / (x + 1):
The denominator, (x + 1), cannot be equal to 0, as division by zero is undefined. So, we have:
x + 1 ≠ 0 ⇒ x ≠ -1

Function g(x) = (1/√x) - 1:
The function g(x) is undefined when the square root of x is in the denominator and becomes zero, as division by zero is undefined:
√x ≠ 0 ⇒ x ≠ 0

Function h(x) = ∣x∣:
The absolute value function is defined for all real values of x.

Now, [h ∘ (g ∘ f))](x) = h(g(f(x)))
⇒ g(f(x)) = (1/√(√(x + 1) / (x + 1))) - 1
From the above analysis of g(x), we know that x ≠ 0.
⇒ h(g(f(x))) = ∣(1/[√(√(x + 1) / (x + 1)]) - 1∣

Now, let's find where this composition is undefined:

The expression within the absolute value function must be defined. So, the denominator of the expression inside the square root cannot be zero, and the denominator of the expression inside the square root of that cannot be zero.

⇒ √(x + 1) / (x + 1) ≠ 0
⇒ x + 1 ≠ 0
⇒ x ≠ -1

Therefore, the values of x for which (h∘g∘f)(x) is undefined is x = -1.
