## Question 1


## Question 2

In case the RSAmoduli.txt is not on iLearn, I have put it on my repository. Unfortunately, it is written in PARI syntax (nested list), so it might be a bit of a pain if you want to use Java. 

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


For part (b), you 