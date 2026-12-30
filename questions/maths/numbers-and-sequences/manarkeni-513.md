---
choices:
  - "243"
  - "125"
  - "93"
answers:
  - "68"
tags:
  - "manarkeni"
---
Four different coloured pearls, red, blue, green, and yellow, are used to make a string of pearls by alternating between the four colours in the same given order. Starting initially with a single red pearl, the number of each pearl in the subsequent colours doubles. That is, after the single red pearl, 2 blue pearls, 4 green pearls, 8 yellow pearls, 16 red pearls, and so on, are added to the string. How many green pearls does the string contain, if the total number of pearls in the string is 1023?

---
Given that total number of pearls = 1023
The pearls and their respective colours are in G.P, with a = 1 and r = 2. Here, n is unknown. So, a x [(rⁿ - 1)/(r - 1)] = 1023. Substituting, 2ⁿ - 1 = 1023. 2ⁿ = 1024, and hence, n = 10.
Since green pearls start at 4 pearls, it again gets repeated only once at 64 pearls (since n = 10), and hence, the number of green pearls is 4 + 64 = 68.
