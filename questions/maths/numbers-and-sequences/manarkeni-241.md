---
choices:
  - "12"
  - "18"
  - "32"
answers:
  - "24"
tags:
  - "manarkeni"
---
A bank generates the first 4-digits of the credit card using modular arithmetic. The second, third and fourth digits are formed using the possible remainders that can be obtained when we divide any positive integer by the first digit. For example, if the first digit is 2, then the remaining 3 digits have been formed based on the possible remainders 0 and 1. If the first digit is 4, find the number of ways in which the first four digits of the credit card can be created if all the digits have to be unique?

---
If the first digit is 4, then the possible remainders are 0, 1, 2 and 3.
To find the possible digits, we can start with 4 _ _ _.
012, 021, 013, 031, 023, 032 -----> 6 combinations
Similarly with 1, 2 and 3 as the second digit, we will get 6 combinations each -----> 18 combinations

So totally 24 possible ways are possible to create the first 4 digit of the credit card.
