In this week workshop, every question has a quiz component, so I cannot discuss too much of them. I will give pointers to the individual questions however. 

Some refreshers:

###DES

DES is a symmetric-key block cipher. It is a product cipher, i.e. a combination of two or more transformations to obtain a stronger cipher than it is possible from using the individual transformation. In this case, the two transformations are the P-box (permutation) and the S-box (substitution). 

It is also a Feistel cipher, shown below (from https://en.wikipedia.org/wiki/Feistel_cipher)

![Feistel cipher](https://upload.wikimedia.org/wikipedia/commons/f/fa/Feistel_cipher_diagram_en.svg)

A more complete information can be found in: http://cacr.uwaterloo.ca/hac/about/chap7.pdf (including the answer to one of the quiz questions). I understand it can be intimidating, but actually it is quite simple. However, please check with the lecturer about how much you need to know for the exam (I certainly don't want to memorise all the steps).   

### Question 1

You can do this easily by process of elimination. The codes are 5231, 1523, 2543, and represents three of GRIN, IRON, LONG, RING:

1. Obviously only one of LONG and RING can be represented by the numbers, because none of the last 2 digits of the numbers are the same
2. Notice the 23 sequence in both codes, this corresponds to IN, so you know 1523 is GRIN and 5231 is RING. Or more generally, notice that one word is just a permutation of the other.
3. We know 1 = G, 2 = I, 3 = N, 5 = R, so it is easy to see that 2543 = IR?N, so it must be IRON.

### Question 8

The question is trying to illustrate the known-plaintext attack. Please remember that there are four types of attacks on a cryptosystem (i.e. cryptanalysis):
1. Ciphertext only (self-explanatory)
2. Known plaintext (attacker has plaintext-ciphertext pairs)
3. Chosen plaintext (attacker can choose and encrypt any plaintext)
4. Chosen ciphertext (attacker can choose and decrypt any ciphertext)

Oracle, as the name suggest, is a party that can answer any question. An oracle attack is an attack that exploits a vulnerability in the system to guide an attacker along by answering questions. 