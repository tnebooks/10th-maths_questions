---
choices:
  - "{(Comp A, 8GB, 15-inch), (Comp A, 12GB, 15-inch), (Comp A, 16GB, 15-inch), (Comp B, 8GB, 17-inch), (Comp B, 12GB, 17-inch), (Comp B, 16GB, 17-inch)}"
  - "{(Comp A, 8GB, 15-inch), (Comp B, 12GB, 17-inch)}"
  - "Cannot be determined"
answers:
  - "{(Comp A, 8GB, 15-inch), (Comp A, 12GB, 15-inch), (Comp A, 16GB, 15-inch), (Comp A, 8GB, 17-inch), (Comp A, 12GB, 17-inch), (Comp A, 16GB, 17-inch), (Comp B, 8GB, 15-inch), (Comp B, 12GB, 15-inch), (Comp B, 16GB, 15-inch), (Comp B, 8GB, 17-inch), (Comp B, 12GB, 17-inch), (Comp B, 16GB, 17-inch)}"
tags:
  - "manarkeni"
---
A customer went to a laptop store and shared his preferences with the sales person. He shared that the company has to be either "Comp A" or "Comp B" with RAM configuration of 8GB, 12GB or 16GB and the laptop size has to be 15-inch or 17-inch.
Comp
Can you help the sales person with the list of combinations that he has to showcase to the customer?

---
Let A be the company name = {Comp A, Comp B}
B represents the RAM configuration = {8GB, 12GB, 16GB}
C represents the laptop size = {15-inch, 17-inch}
List of combinations will be the cartesian product of all the 3 sets: (i.e) A × B × C

First (B × C) = {(8GB, 15-inch), (8GB, 17-inch), (12GB, 15-inch), (12GB, 17-inch), (16GB, 15-inch), (16GB, 17-inch)}

A × (B × C) = {(Comp A, 8GB, 15-inch), (Comp A, 12GB, 15-inch), (Comp A, 16GB, 15-inch), (Comp A, 8GB, 17-inch), (Comp A, 12GB, 17-inch), (Comp A, 16GB, 17-inch), (Comp B, 8GB, 15-inch), (Comp B, 12GB, 15-inch), (Comp B, 16GB, 15-inch), (Comp B, 8GB, 17-inch), (Comp B, 12GB, 17-inch), (Comp B, 16GB, 17-inch)}
