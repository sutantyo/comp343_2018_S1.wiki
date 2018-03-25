## From last week:

Randomised encryption and Silver-Pohlig Helman

## Question 1

DSA Parameters:
```
   p prime of size 2048 bits 
   q prime of size 224 bits, q | (p-1)

   g = gamma^((p-1)/q) mod p such that g != 1 mod p
   that is, g an integer mod p with order q, i.e. g^q = 1 mod p
```
I think the lecture notes is a bit cryptic here: it says you should choose gamma such that gamma^((p-1)/q) != 1 mod p and then set g = gamma^((p-1)/q, but I said above that g should be of order q. Sounds schizophrenic. 

In fact, what happens is, you try random values of gamma, until you don't get a 1 (because g = 1 would be useless). If you pick a random gamma, and then gamma^((p-1)/q) is some integer, then you know this has order q. 

Each user then computes the private and public keys (just like ElGamal):
```
   a - secret key, 0 < a < q
   h_a = g^a - public key
```
Signing:
```
  Generate random k, 0 < k < q
  Compute r = [g^k mod p] mod q
  Compute s = [k^-1 (H(m) + ar)] mod q    where H(m) is a hash function
  Sends (r,s) as signature of M
```
Verification:
```
  Compute w = s^-1 mod q
          u1 = (H(m)w) mod q
          u2 = rw mod q
          v = [(g^u1 h_a^u2) mod p] mod q
  Accept if v = r
```
To see how this works is actually pretty simple. Just expand `v` and see that it matches `r`. Namely
```
v = g^( (H(m)+ar)/s ) mod q
  = g^( (H(m)+ar)/H(m)+ar * k ) mod q
  = g^k mod q
```

## Question 2

Here we are introducing a new cryptosystem based on elliptic curves, which you may have heard before (ECC = Elliptic Curve Cryptography). The nice thing about ECC? It works EXACTLY like El Gamal. You don't need to know how Elliptic Curves work. The only thing you need to know is that, it is a SET, with a BINARY OPERATOR, and it happens to be a GROUP.

ElGamal works on the group of (integers modulo p) under the (integer multiplication) binary operator
ECC works on the group of (points on a curve) under the (point addition) binary operator

What are these points? Well, a curve is defined on an (x,y)-plane, so the elements of this group are points like (3,12), (27,7), (24,17), which are all elements on 

> y^2 = x^3 + x + 1

Not all points are on this curve, for example (4,4), (4,5), etc. are not on this curve, because it doesn't satisfy the equation. 

What about the binary operator? Is (3,12) + (27,7) = (30,19)? Nope. The **point addition** operation is special but you don't have to worry about it. What you need to care is just that this operator makes a group, so that if you add any point on the curve to any other point on the curve, you will get another point on the curve - remember that a group is closed (the sum is (75,3) by the way ... how? PARI tells me so).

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

## Question 5