In this week workshop, every question has a quiz component, so I cannot discuss too much of them. I will give pointers to the individual questions however. 

Some refreshers:

### DES

DES is a symmetric-key block cipher. It is a product cipher, i.e. a combination of two or more transformations to obtain a stronger cipher than it is possible from using the individual transformation. In this case, the two transformations are the P-box (permutation) and the S-box (substitution). 

It is also a Feistel cipher, shown below (from https://en.wikipedia.org/wiki/Feistel_cipher)

![Feistel cipher](https://upload.wikimedia.org/wikipedia/commons/f/fa/Feistel_cipher_diagram_en.svg)

A more complete information can be found in: http://cacr.uwaterloo.ca/hac/about/chap7.pdf (including the answer to one of the quiz questions). I understand it can be intimidating, but actually it is quite simple. However, please check with the lecturer about how much you need to know for the exam (I certainly don't want to memorise all the steps).   

### Question 2

You can do this easily by process of elimination. The codes are 5231, 1523, 2543, and represents three of GRIN, IRON, LONG, RING:

1. Obviously only one of LONG and RING can be represented by the numbers, because none of the last 2 digits of the numbers are the same
2. Notice the 23 sequence in both codes, this corresponds to IN, so you know 1523 is GRIN and 5231 is RING. Or more generally, notice that one word is just a permutation of the other.
3. We know 1 = G, 2 = I, 3 = N, 5 = R, so it is easy to see that 2543 = IR?N, so it must be IRON.

### Question 3

It might be interesting to know that the final exam often has a question asking you to solve a caesar cipher. My solution to this is to brute force them. Parts of the question hint on frequency analysis.

### Question 4

Let's say we assign numbers to characters: 
```
a = 0   h = 7    o = 14   v = 21 
b = 1   i = 8    p = 15   w = 22
c = 2   j = 9    q = 16   x = 23
d = 3   k = 10   r = 17   y = 24
e = 4   l = 11   s = 18   z = 25
f = 5   m = 12   t = 19
g = 6   n = 13   u = 20
```
Then one method to encrypt a character is to map it to another character using the function f(x) = ax + b. In our example, we have two functions: 3x + 5 and 5x + 7.
```
e -> 3 * 4  + 5 = 17 (r) -> 5 * 17 + 7 = 14 (o)  
a -> 3 * 0  + 5 = 5  (f) -> 5 * 5  + 7 = 6  (g)
s -> 3 * 18 + 5 = 7  (h) -> 5 * 7  + 7 = 16 (q)
y -> 3 * 24 + 5 = 25 (z) -> 5 * 25 + 7 = 2  (c)
```

### Question 6

I am not sure how much you need to know about groups, but it is not a difficult concept, and you can read about it here: https://www.mathsisfun.com/sets/groups-introduction.html (you can read the formal definition about it after you get a feel about what it is).

Remember that a group has two things: a set and a binary operator, and it must have four things:

1. Associativity
2. Identity
3. Inverse
4. Closure (closed set under the binary operator)

The canonical example is the set of integers with the addition operator: identity is 0, inverse of a is -a, and it is obviously closed. 

The canonical non-example is the set of integers with the multiplication operator: you do not have inverses (e.g. the identity is 1, so what is the inverse of 3? 1/3 is not in the set!)

You can extend this idea further, and in the tutorial we noted that the set of Caesar ciphers form a group under the function composition operator, that is, if you combine two Caesar ciphers together. For example, if you combine the Caesar cipher with k = a, and Caesar cipher with k = b, you end up with a Caesar cipher with k = a+b. 

1. It is certainly associative (doesn't matter if you shift by a first of by b first).
2. It has identity, namely the Caesar cipher where you do not shift at all (k = 0). You can combine any Caesar cipher with the identity Caesar cipher, and you will get the same cipher.
3. It has inverses, i.e the Caesar cipher with key k = a has the inverse Cipher with key k = 26 - a mod 26.
4. It is closed: there are only 26 Caesar ciphers, and combining any two Caesar ciphers always result into another Caesar cipher in the set.

### Question 7

The idea of the question is to show you why ECB is bad. Please remember that there are four modes of operations in block ciphers:
1. ECB (Electronic Code Book)
2. CBC (Cipher Block Chaining)
3. CFB (Cipher Feedback) -> this is very similar to CBC
4. OFB (Output Feedback) -> also very similar to CBC
5. CTR (Counter)

Check out the pictures in https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation

You need to use https://www.tools4noobs.com/online_tools/encrypt/ for AES-128 encryption, and here you want Rijndael (the original name). 

### Question 8

The question is trying to illustrate the known-plaintext attack. Please remember that there are four types of attacks on a cryptosystem (i.e. cryptanalysis):
1. Ciphertext only (self-explanatory)
2. Known plaintext (attacker has plaintext-ciphertext pairs)
3. Chosen plaintext (attacker can choose and encrypt any plaintext)
4. Chosen ciphertext (attacker can choose and decrypt any ciphertext)

Oracle, as the name suggest, is a party that can answer any question. An oracle attack is an attack that exploits a vulnerability in the system to guide an attacker along by answering questions.

For the question itself, it is another ECB mode question. It would probably be easier if you write it in blocks of 8:

```
    TRAN     SFER     1017     9328     1036     6247     1000     0000
93354add 58278b64 7981f7b0 8d503845 fd9d1d16 4ca2c563 d3e1e17b 816abf9b

    TRAN     SFER     1036     6247     1017     9328     0750     0000
93354add 58278b64 fd9d1d164 ca2c563 7981f7b0 8d503845 34d96355 e74789f6

    TRAN     SFER     1017     9328     1003     6244     0000     0237
93354add 58278b64 7981f7b0 8d503845 a57d69a4 1d36d8b4 753e0786 c753d884


Checking balance:

    BALA     NCE_     1017     9328     0000     0000     4317     8201
de822fd0 c71ade5e 7981f7b0 8d503845 692d3a01 441acbc9 e657e366 c2a7f078

Paying Telstra bill:

    TRAN     SFER     1722     3968     1003     6244     0000     0143
93354add 58278b64 5e1fe0d8 31ba8287 a57d69a4 1d36d8b4 c519e07b f4a15c01
```

