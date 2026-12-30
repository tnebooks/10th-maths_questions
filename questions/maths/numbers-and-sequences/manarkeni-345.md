---
choices:
  - "81"
  - "162"
  - "324"
answers:
  - "164"
tags:
  - "manarkeni"
---
In a school talent show, there are 328 participants. The organizers want to arrange them into groups for different performances. If each group must have the same number of participants, what is the maximum number of participants in each group they can create without any individuals left out?

---
To find the maximum number of participants in each groups that can be created without any individuals left out, we can use Euclid's division algorithm.

The algorithm helps us find the greatest common divisor (GCD) of two numbers, which in this case is the number of participants (328) and the desired number of participants in a group which is unknown.

We have to test for different divisors of 328, till we arrive at the greatest common divisor.

328 = bq + r, where r is the remainder and b is the divisor.
By iterating through possible divisors, we arrive the GCD as:

328 = (164 × 2) + 0

Therefore, in the school talent show, the organizers can create 2 groups with a maximum of 164 participants in each group without any individuals left out.
