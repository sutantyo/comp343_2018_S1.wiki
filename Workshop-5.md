## From last week:

Randomised encryption and Silver-Pohlig Helman

## Question 1

DSA Parameters:
```
   p prime of size 2048 bits 
   q prime of size 224 bits, q | (p-1)

   y = g^((p-1)/q) mod p such that g^((p-1)/2) != 1 mod p
   that is, y is an integer mod p with order q, i.e. y^q = 1 mod p
```
I think the lecture notes is a bit cryptic here: it says you should choose g such that g^((p-1)/q) != 1 mod p and then set y = g^((p-1)/q. It sounds like you don't want g to be of order q, but at the same time I said above that y is of order q. 

In fact, what happens is, you try random values of g, until you don't get a 1 (because y = 1 would be useless). If you pick a random y, and y^((p-1)/q) is some integer != 1, then you know y has order q, and you can use it.

Each user then computes the private and public keys (just like ElGamal):
```
   a, 0 < a < q,  secret key
   h_a = y^a,     public key
```
Signing:
```
  Generate random k, 0 < k < q
  Compute r = [y^k mod p] mod q
  Compute s = [k^-1 (H(m) + ar)] mod q    where H(m) is a hash function
  Sends (r,s) as signature of M
```
Verification:
```
  Compute w = s^-1 mod q
          u1 = (H(m)w) mod q
          u2 = rw mod q
          v = [(y^u1 h_a^u2) mod p] mod q
  Accept if v = r
```
To see how this works is actually pretty simple. Just expand `v` and see that it matches `r`. Namely
```
v = y^( (H(m)+ar)/s ) mod q
  = y^( (H(m)+ar)/H(m)+ar * k ) mod q
  = y^k mod q
```

## Question 2

Here we are introducing a new cryptosystem based on elliptic curves, which you may have heard before (ECC = Elliptic Curve Cryptography). The nice thing about ECC? It works EXACTLY like El Gamal. You don't need to know how Elliptic Curves work. The only thing you need to know is that, it is a SET, with a BINARY OPERATOR, and it happens to be a GROUP.

ElGamal works on the group of (integers modulo p) under the (integer multiplication) binary operator
ECC works on the group of (points on a curve) under the (point addition) binary operator

What are these points? Well, a curve is defined on an (x,y)-plane, so the elements of this group are points like (12,23), (21,30), (10,1), which are all elements on 

> y^2 = x^3 + x + 1  mod 101

Not all points are on this curve, for example (4,4), (4,5), etc. are not on this curve, because it doesn't satisfy the equation. 

What about the binary operator? Is (12,23) + (21,30) = (33,53)? Nope. The **point addition** operation is special but you don't have to worry about it. What you need to care is just that this operator makes a group, so that if you add any point on the curve to any other point on the curve, you will get another point on the curve - remember that a group is closed (the sum is (10,1) by the way ... how? PARI tells me so).

The main operation in ElGamal is multiplication, but of course you do multiplication many many times. So if you have an element g modulo p, and can write 
```
g^n = g * g * g * ... * g
```
then the analogue for element P on the elliptic curve is
```
[n]P = P + P + P + ... + P
```
(we are going to use the + symbol to denote point addition).  

So the equivalent of ElGamal's g^(n1n2) is something like [n1+n2]*P

What about the randomisation encryption scheme from last week?

<!---
To send to Bob, Alice, picks random scalar k, and compute [k]P, and then send the message
M + [k][n_B]P, and send this along with [k]P. Bob needs to work out [k][n_B]P from [k]P, and this is easy
because he knows n_B
-->

## Question 3

An undeniable signature is a signature that requires the cooperation of the signer in order for it to be verified.

Here is one scheme using ElGamal:

```
Parameters:
    q - prime
    p - prime, p = 2q + 1
    g - generator of subgroup of order q mod p
    a - Alice's secret key
    h - g^a mod p, Alice's public key
    M - message, M = g^k for some k (what k is is not important, but this means M is in the subgroup)

    Signing: 
        s = M^a mod p

    Verifying:
        Bob selects random integers x1, x2 in [1,q-1]
        Bob computes z = s^x1 h^x2 and sends to Alice
        Alice computes a^-1 mod q and computes w = z^(a^-1) mod p and sends w to Bob
        ???
```
This question is actually not very hard. You just need to substitute in everything and see if you get M^x1 g^x2. I will do this in class, because it is easier to do on the whiteboard, but again, just workout what `w` is
and the rest should be obvious.

## Question 4

A blind signature is a digital signature in which the message is hidden before it is signed (i.e. the signer has no idea what the contents are). Why would you ever want to do something like this?

If the signer and the message author are not the same, then the message author might not want the signer to see the message, e.g. certifying a vote, or verifying a cash transaction (you don't want the bank to know the details of transaction, but you want the bank's approval).

Here is an RSA-based blind signature:
```
Parameters: Alice random value k 
            Bank  (N,e) public key, d private key

Alice sends C = M * k^e to the Bank
Bank signs C^d and sends it back to Alice

Alice extracts the signature: since C^d = (M * k^e)^d = M^d * k,
we can get M^d simply by dividing C^d by k

i.e. M^d = C/k
```

Try it out with the exercises. The answers are
a) 795572137
b) 1000000001 

By the way, the Bank's private key d is 591054473 (see if you can work out how to find it using PARI)

I'll let you work out what happens if Alice an encrypted message FOR the bank TO the bank, i.e. Alice sends M^e.

## Question 5 (still a mess, will update later this week)

Reference: https://en.wikipedia.org/wiki/Shamir%27s_Secret_Sharing

Shamir's Secret Sharing scheme is based on Lagrange polynomial interpolation. Basically, if you have 3 points on a plane, then you can define a quadratic equation. If you have 4 points, you can define a cubic equation, and so on.

In the exercise, you are given a (3,10)-Shamir's secret sharing scheme, so any 3 points will be able to reconstruct the polynomial (which is going to be a quadratic). The formula is actually not that bad. I'm going to use a much smaller example in the lecture notes:

Say our secret polynomial is 
```
P(x) = 2x^2 + 3x + 5 mod 7
```
And the shares are (1,3), (3,4), (5,0), (2,5), (4,0), (6,4). 

Let's use (1,3), (3,4), and (6,4), that is
```
x1 = 1, y1 = 3
x2 = 3, y2 = 4
x3 = 6, y3 = 4
```

The equation to construct is
```
( x-x2)( x-x3)       ( x-x1)( x-x3)      ( x-x1)( x-x2)
-------------- y1 +  -------------- y2 + -------------- y3
(x1-x2)(x1-x3)       (x2-x1)(x2-x3)      (x3-x1)(x3-x2)
```
which is, after substituting and some work
```
(5x^2 + 4x + 6) 
```
```
(x^2 + 5x + 4) + (4x^2 + 3) + (4x^2 + 5x + 5) = 2x^2 + 3x + 5
```
Similarly for the tutorial question, you can use (x3,s3), (x6,s6), (x9,s9). The first equation is going to be
```
(x -x6)(x -x9)
-------------- 
(x3-x6)(x3-x9)
```
and this is (x^2 - (x6+x9)x + x6*x9) / ((x3-x6)(x3-x9)) = 





