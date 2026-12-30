---
choices:
  - "yes, it is a good ISBN because 133 modulo 11 is equal to 3"
  - "no, it not a good ISBN because 133 modulo 11 is equal to 1"
  - "no, it not a good ISBN because 133 modulo 11 is equal to 3"
answers:
  - "yes, it is a good ISBN because 133 modulo 11 is equal to 1"
tags:
  - "manarkeni"
---
A bookseller has got a book and wants to verify if the 13 digit ISBN is a valid one or not. After performing some operations with the first 12 digits of the code, he has got the value as 133. The last digit is 'check digit' which is given as 3. He has to perform modulo 11 on the value that he got from the first 12 digits and verify if that is equal to the 'check digit'. If they are equal, its the correct ISBN code otherwise it a bad ISBN code. Can you help the bookseller to verify if its a good or a bad ISBN code?

---
133 (mod 11) ≡ 1 (mod 11)
It is given that check digit is 1. As 133 (mod 11) is equal to 1, it is a good ISBN.
