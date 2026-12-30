---
choices:
  - "114"
  - "116"
  - "117"
answers:
  - "115"
tags:
  - "manarkeni"
---
In a sound processing application, an audio signal passes through two filters sequentially. The first filter, represented by the function F(x) = 0.8x + 10, reduces background noise. The output of the first filter then undergoes the second filter G(x) = 1.5x - 20, which enhances certain frequencies. If the original audio signal is x = 100, what will be the final transformed signal after passing through both filters?

---
To find the final transformed signal after passing through both filters, we simply need to apply the second filter (G) to the output of the first filter (F).

G(F(x)) = G(0.8x + 10)
G(F(x)) = 1.5(0.8x + 10) - 20
G(F(x)) = 1.2x + 15 - 20
G(F(x)) = 1.2x - 5

Now we have to find G(F(100)):
G(F(100)) = (1.2)(100) - 5 = 115

So, the final transformed signal after passing through both filters will be 115.
