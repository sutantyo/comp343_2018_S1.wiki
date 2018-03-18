## Question 1

Question 1 is just a check to ensure that you know how to use RSA parameters properly. Some relevant questions 
that you can read from the lecture notes:

- What is the relation between RSA public key and RSA private key?
- How does RSA encryption work? 
- If Alice wants to send a message to Bob, whose key should she use?

## Question 2

In case the RSAmoduli.txt is not on iLearn, I have put it on my repository. Unfortunately, it is written in PARI syntax (nested list), so it might be a bit of a pain if you want to use Java. Note that the text is in the format [ [N1,e1], [N2,e2], ..., [N50,e50] ], 

Note that in PARI, arrays start at index 1. 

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

For part (b), you need to know why knowing p+q can lead you to factor N. For ease of use, here are the product
and sum again:
```
p * q = 

p + q = 