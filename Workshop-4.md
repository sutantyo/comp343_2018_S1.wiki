## Question 1

Question 1 is just a check to ensure that you know how to use RSA parameters properly. Some relevant questions 
that you can read from the lecture notes:

- What is the relation between RSA public key and RSA private key?
- How does RSA encryption work? 
- If Alice wants to send a message to Bob, whose key should she use?

## Question 2

In case the RSAmoduli.txt is not on iLearn, I have put it on my repository. Unfortunately, it is written in PARI syntax (nested list), so it might be a bit of a pain if you want to use Java. Note that the text is in the format `[ [N1,e1], [N2,e2], ..., [N50,e50] ]`, so the moduli is the first element of the pair.

Note also that in PARI, arrays start at index 1. 
<!---
```
{question2() =

local(g,p,q);

  for(i = 1, length(RSAModuli),
    for(j = i+1, length(RSAModuli),
      n1 = RSAModuli[i][1];
      n2 = RSAModuli[j][1];
      g = gcd(n1,n2);
      if (g != 1 && g > 100,
        print();
        print();
        print("Found factorisation of ",i," and ",j);
        print("n1: ",n1);
        print("n2: ",n2);
        print("common factor: ",g);
      );
    );
  );
}
```
-->

For part (b), you need to know why knowing p+q can lead you to factor N. Here are the product
and sum again, so that you can copy and paste easily:
```
N = p * q = 22184755147764929369753942707194362688260236964629060042145846844426588908832874706162433689300390547530268530679889433099391572341125168851529097965980849417765872258948052691800906428154403689828357882967564310833183207366188050615354861762195679305702181751407331548942926347024558843948363736508219291970351772637016667479157503558355326955300689142301103769948687079192092825581892585908746364372100047196570816930428264490756500965021442563276976309098543152111354091638800801117336907604029546756879567321867113971274411093269224771550167287880579651055607654409074380717272180835264288234658752806052536327969

p + q = 299587365696185106460501798919090149276573703023906314409291778712396900125249948788193012589755520735862752858982223775988943288608372695546550096571897133010014593645040775852110637095162386805358919337956724759190310012540467387966379206010094455373398609475194990563444199099488883935640986940341862162210

C = 12882687878556216052342709061629577531909920211280829720070713864985579693588986974583015417815350353197886726984248491459390675695950718153725363524864627808827429948384138077130636162805447039763357524194207303440025583057904980320811536741837149430146316414952460889659046308633017514884294201639329707131551712859767101886259748537825689088934821348316337637555438023313913604199236336499056814715682168224295547405105874424215336754262270437790540941591586002594902589737665502695641603304784218745987143478648796912860185708373851419080188676586612746948805480863098030168614208021359561673310927575969245449213

e = 
12481625178779455994380560068114405246500302687963505894434575209954290909787686668040122115748495765964922260284902922745317682341174344971427837139250602804766891593676865969509532869572384098662055482673525436526695454118534277463774462292378374027853062426851544642129597068366745672624692941232744143375368262793047385927564770536612563362322625088019704440819255284852259883549468696867312588539613236837081299987361363369289662376204199057985799359731750768328615267433073156241781920555950677149416321473207872918014116568860090
```

To solve this, you need to notice that 
```
(x-p1)(x-p2) = x^2 - (p1+p2)x + p1 * p2
```
and then use the formula to find the quadratic root. **Note: in PARI, use \p 1000 to increase the precision of the square root.** 

The two roots should be
```
r1 = 165711982802233629780025288216889569379993218196564487362269846380010524060652145896133030809451815686472772576831066111770369744928950222884922979808234438582133142798344751681303017617603450045917806803807325073490488167296106044582805850695980318325174119613245318900211836641489041959789983541942036191521

r2 = 133875382893951476680476510702200579896580484827341827047021932332386376064597802892059981780303705049389980282151157664218573543679422472661627116763662694427881450846696024170807619477558936759441112534149399685699821845244361343383573355314114137048224489861949671663232362457999841975851003398399825970689
```

Once you have the two roots, i.e. you know p and q such that N = p*q, we can compute Euler(N) = (p-1)*(q-1). Now work out the private key from the public key (remember e * d = 1 mod Euler(N)). If using PARI, you can use
```
d = lift(Mod(e,N)^-1)
```
to extract the first integer.

To check, the value of d should be
```
d = 16672133919238973966289993565689953185387047994519225287968113480819762226526679245232802164316445796731377025417441691607583111824857299410444761031369900335788439404166710914291741393918983602230847674380979762779390105808500768545829020949163524727421501489334334518268579303970796689282453185042459389279260277369905493553308093990515195806296929840163368772091237892607291904826614376043701936500952462047376070294732359062822013941060801618079850011108931458846645983053375795143942914636706740903430141629810032398891785479291899432419359914080666219073239471687891003285764541714052302185537853578980016051541
```
so M is
```
M = lift(Mod(C,N)^d) = 450696310875366076571326558882406565616208713964217967563221265882892622
```

For the answer, you need to pad the binary string with 1 character at the start. It should give you a nice message.

## Question 3

Question 3 is about the correct implementation of Pollard's rho method for integer factorisation. If you need more information than what is given at the lecture notes, then you can check out the explanation here: https://www.cs.colorado.edu/~srirams/courses/csci2824-spr14/pollardsRho.html (you can skip a lot of the mathematics). 

As noted on those pages, this algorithm is based on Floyd's cycle finding algorithm (the hare and the tortoise): https://en.wikipedia.org/wiki/Cycle_detection#Floyd's_Tortoise_and_Hare

I went through a run down of the Pollard's rho algorithm in the tutorial in 4 main steps. Hopefully you get the idea from the lecture/tutorial, and here are some notes to help you remind yourself:

Remember, our goal is to factorise N = p*q, where p and q are primes.

### 1. Trial division

The naive way of finding the prime factors is trial division, i.e. dividing by every number from 2 to N^(1/2). Note however that only two numbers in this range actually divides N, namely p and q. So if you were to draw an integer x randomly, and compute
```
N/x
```
the chance of choosing either x = p or x = q is 2 / N^(1/2). So this is an O(N^(1/2)) algorithm.

### 2. Enter the birthday paradox

**note: in the tutorial I swapped the (2) and (3), but I realise now that it probably makes more sense to do this part first. In the end, it doesn't really matter because both steps are enhancements that makes the Pollard rho algorithm**

Remember the birthday paradox? If we were only to pick one number p or q that can divide N, then the chance is just 2 / N^(1/2) as outlined above. However, how about if we pick two numbers at random and find the difference instead? Instead of picking p, how many numbers have difference of p? 

For example, 71 x 101 = 7171. Only 71 and 101 divides 7171, 2 out of N numbers. However, (89-18) divides 7171, so does (5041-4070), and many many other combinations. 

So let's do that. Instead of picking x, let's pick two numbers x1 and x2, and try their difference (x1-x2).

This is exactly birthday paradox: if I take n people, then the chance of someone having same birthday with me is pretty low. However, out of those n people, what is the probability that two people have the same birthday? Should be significantly higher.

Unfortunately in this case, you are taking pairs out of N numbers (N^2 total pairs) at random, whereas before you are taking one from N^(1/2) numbers. So ultimately it's NOT using birthday paradox, and it is actually worse than trial division (this is why I swapped (2) and (3) in the tutorial). I don't want to delve too much into this because this is not a course on probability, and besides, we are going to make the algorithm better soon. If the first two sentences of this paragraph makes sense, good on you, if not, don't worry about it. 

By the way, with birthday paradox, if you have a total N items, you expect to find a match after picking N^(1/2) of them.

### 3. Adding GCD into the mix

We can try to do better by using the GCD operation. If we perform
```
GCD(N,x1-x2)
```
then what are the chances that we will choose (x1-x2) that is divisible by either p or q (so that GCD(N,x1-x2) = p or q)? The integers between 2 and N-1 divisible by q are
```
q, 2q, 3q, ..., (p-1)q
```
and similarly the integers between 2 and N-1 divisible by p are
```
p, 2p, 3p, ..., (q-1)p 
```
So in total there are (p+q-2) possibilities out of N numbers. If p and q are roughly N^(1/2), then your probability of choosing one of these numbers if 2 * N^(1/2) / N = 2 / N^(1/2) ... which is not an improvement over trial division. It is still an O(N^(1/2)) algorithm, maybe with a slightly better constant, but not much.

### 4. The tortoise and the hare

So we learnt that picking two numbers randomly, even while using GCD, is not really an improvement over the trial division.
In fact this is the major difference between `rho.gp` and `rho2.gp` from your tutorial question. If you just pick numbers randomly, then it is actually the same order of complexity as trial division. 

The secret sauce of Pollard's rho algorithm is to have a structured method to generate pairs of numbers, namely the sequence
```
f(x) = x^2 + 1 modulo N      # the tortoise
f(y) = (y^2+1)^2+1 modulo N  # the hare
```
Now, if you fire off these two sequences, starting from x = y = 2, and at one stage you have GCD(N,x-y) > 1, what does this mean?

I think the best way to understand how this algorithm works is to use an actual example. Suppose we want to factorise N = 7171 = 71 * 101. Consider these two sequences:
```
f(x) = x^2 + 1 mod 7171
  5 ->   26 ->  677 -> 6557 -> 4105 -> 6347 -> 4903 -> 2218 ->  219 
g(x) = f(f(x)) = (x^2+1)^2+1 mod N 
 26 -> 6557 -> 6347 -> 2218 -> 4936 -> 4560 ->  375 -> 4389 -> 5471
```
Since GCD(5471-219,7171) = 101, we just found that 101 is a divisor of 7171!  

Now, from birthday paradox, if you have N values, the number of iterations you need before you find a repetition is O(N^(1/2)), i.e. you expect to find a collision after N^(1/2) iterations. However, do you actually have N values in the sequence?

What happens if you reduce it modulo 101?

```
f(x) = x^2 + 1 mod 101
  5 -> 26 -> 71 -> 93 -> 65 -> 85 -> 55 -> 97 -> 17 
g(x) = f(f(x)) = (x^2+1)^2+1 mod 101 
 26 -> 93 -> 85 -> 97 -> 88 -> 15 -> 72 -> 46 -> 17
```
So in fact the complexity of Pollard's rho algorithm is not O(N^(1/2)) because it depends on a much shorter cycle, namely the sequence of integers modulo p, where p is the smaller of the prime divisors. It is actually O(N^(1/4))

By the way, here are the PARI code that you need to compare:
```
{rho(N)=
local(x,y,nb,g);
x = y = 2;
nb = 0;
while(1,
        nb++;
        x = (x^2+1)%N;
        y = (y^2+1)%N;
        y = (y^2+1)%N;
        g = gcd(x - y, N);
        if(g > 1, print("Number of iterations: ", nb);break);
     );
if(g == N,print("Fail"), return(g))}
```

```
{rho2(N)=
local(x,y,nb,g);
x = y = 2;
nb = 0;
while(1,
        nb++;
        x = random(N);
        y = random(N);
        g = gcd(x - y, N);
        if(g > 1, print("Number of iterations: ", nb);break);
     );
if(g == N,print("Fail"), return(g))}
```

## Question 4

ElGamal is an encryption algorithm based on DLP (Discrete Log Problem). Here is a refresher of El Gamal from the lecture notes:

1. Setup: choose g modulo p, such that g is a generator of Z_p (will discuss what this is later, you can use `znprimroot` in PARI)
2. Key Generation: 
    1. Alice chooses secret exponent n1, compute h1 = g^n1, and make h1 public
    2. Bob chooses secret exponent n2, compute h2 = g^n2, and make h2 public
3. Encryption: Alice sending to Bob: C = M x h2^n1 
4. Decryption: Bob computes D = h1^n2 = g^(n1*n2) = h2^n1, so all you need now is to invert D, and you should be able to recover M

Note that this is essentially the method used in Diffie-Hellman key exchange. 

For part (d), for Bob to send a message to Alice in a randomised way, he can do the following:

1. Compute r = g^k and C = M x h1^k
2. Send (r,C) to Alice, but **not** k

Can you work out how Alice can decrypt the message? Hint: Alice knows n1.

<!--- 
The cipher is C = M * h1^k = M * g^(n1*k) = M * r^n1, so Alice need to divide by r^n1 = (g^k)^n1.
--> 

## Question 5

From the notes, Silver-Pohlig-Hellman reduction shows that the difficulty of DLP depends on the size of the largest prime factor of p-1, not p. 

Here is a refresher:

```
we want to break h = g^n mod p, where p = s*t

let
g_s = g^{(p-1)/s} (of order s)
h_s = h^{(p-1)/s} = g^{n(p-1)/s} = g_s^n

g_t = g^{(p-1)/t} (of order t)
h_t = h^{(p-1)/t} = g^{n(p-1)/t} = g_t^n
```
You can solve for `h_s = g_s^n` and `h_t = g_t^n` and then use Chinese remainder theorem to find the answer modulo p. 

So for Q5 you are faced with two scenarios:
```
p1 such that p1 - 1 = 2 * r * s^2 (1024 bits * 1024 bits * 1024 bits ~ 3000 bits)
p2 such that p2 - 1 = 2 * t * u   (100 bits * 1000 bits ~ 1100 bits)
```
and the question is asking which one is more secure. From the lecture notes, you can see that the security of ElGamal depends on the largest prime divisor of (p-1). 

What I'm about to do now is to show you exactly why, using Silver-Pohlig-Hellman algorithm. Don't be concerned about the mathematics, because I don't think you will be required to know this for the exam. 

I think it is best to use an example for this. Say p1 = 6359 = 2 * 11 * 17^2 + 1, and we want to break
```
13^n = 5360 mod 6359
```
(the answer is n = 1200 by the way). 
One option is to just brute force this with all 6359 numbers. What Silver-Pohlig-Hellman noticed is that, you can instead perform three smaller operations:

(All operations are done modulo 6359)
```
g_s = 13^((6359-1)/17) = 13^374 = 1855 
h_s = 5360^((6359-1)/17) = 5360^374 = 3417

i.e. we need to solve 1855^n = 3417 mod 6359
and there are only 17 possibilities for n!

answer n = 10
```
and similarly
```
g_t = 13^((6359-1)/11) = 13^578 = 1435
h_t = 5360^((6359-1)/11) = 5360^578 = 1435

solve 1435^n = 1435 
answer n = 1
```
Finally, we need to do this modulo 2:
```
g_u = 13^((6359-1)/2) = 13^3179 = 6358 
h_u = 13^((6359-1)/2) = 5360^3179 = 1

solve 13^6358 = 1
answer n = 0
```

So now we know that the exponent is
```
10 mod 17
 1 mod 11
 0 mod 2
```
Actually, I need to cheat a bit, because to use Chinese Remainder Theorem properly, we need modulo 289:
```
44 mod 289
 1 mod  11
 0 mod   2
```
and using Chinese remainder theorem in PARI:
```
chinese(Mod(0,2),chinese(Mod(44,289),Mod(1,11)))
```
you should get 1200 as the answer.

Again, as far as I know, you don't need to memorise how Silver-Pohlig-Hellman works, but I don't think the concept is that hard (although I admit I don't have it memorised, and it took me some time to write these notes). 

The understanding you need to have here is that making it 3000 bits is not really making it much more secure because in the end, you only need to find discrete log of a 1000 bit number, because the security of ElGamal depends on the largest divisor of (p-1).