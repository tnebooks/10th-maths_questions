---
choices:
  - "10"
  - "12"
  - "24"
answers:
  - "36"
tags:
  - "manarkeni"
---
A textile shopkeeper has to pack his new set of orders in a bag. His orders are classified as 3 different sets based on the type, size and colour. Below are the 3 sets,
A = {Shirt, Kurta, Pant}
B = {Blue, Pink, Red, Green}
C = {S, M, L}

If he has to pack each dress in one bag, how many bags does he need?

---
As his order comprises of different types, colours and sizes, we need to find cartesian product of all the 3.
First B × C will have all the ordered pairs of different colours and sizes.
n(B × C) = n(B) × n(C) = 4 × 3 = 12
Then A × B × C will have the combination of all types, colours and sizes.
n(A × B × C) = n(A) × n(B × C) = 3 × 12 = 36
He needs 36 bags to pack all the dresses.
