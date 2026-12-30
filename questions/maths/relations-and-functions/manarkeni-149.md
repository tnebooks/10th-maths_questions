---
choices:
  - "0.5 & -2"
  - "-0.5-2"
  - "0.5 & 2"
answers:
  - "-0.52"
tags:
  - "manarkeni"
---
Let a(x) = x - 6, b(x) = 4x + 10, and c(x) = x² - 2. Determine the value of x by equating the function f(x) to 0 if [a ∘ (b ∘ c)](x) = f(x) + 6x.

---
Given the functions:
a(x) = x - 6; b(x) = 4x + 10; c(x) = x² - 2

Let's first find the composition of the functions (b ∘ c)(x) and with that result, we proceed further:

Substitute c(x) into b(x):
b(c(x)) = 4(c(x)) + 10
= 4x² + 2

Now, to find [a ∘ (b ∘ c)](x):

Substitute b(c(x)) into a(x):
a(b(c(x))) = a(4x² + 2)
= 4x² - 4
So, the composed function [a ∘ (b ∘ c)](x) is 4x² - 4.

Now, we are given that [a ∘ (b ∘ c)](x) = f(x) + 6x:
4x² - 4 = f(x) + 6x
f(x) = 4x² - 6x - 4

Now we need to find the values of x that make f(x) equal to 0:
4x² - 6x - 4 = 0

This is a quadratic equation in the form of ax² + bx + c = 0, where: a = 4, b = -6, c = -4

We can use the quadratic formula to solve for x:
x = (-b ± √(b² - 4ac)) / 2a
x = (6 ± 10) / 8
x = 2 and x = -0.5

So, the values of x that make f(x) equal to 0 are x = 2 and x = -0.5.
