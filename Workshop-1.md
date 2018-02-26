https://github.com/sutantyo/comp343_2018_S1/wiki/Workshop-1

### Question 1

(to be submittted)

### Question 2

The lecture notes noted the following security properties:
1. Confidentiality
2. Integrity
3. Authentication (entity and data origin)
4. Non-repudiation
5. Anonymity
6. Fairness
7. Availability 

The four different areas are: a bank, an air force base, a hospital, and the home. 

**The bank**
- confidentiality and integrity via encryption (network traffic, internet banking, ATM network)  
- authentication (internet banking, interbank communication, transfer/withdrawal requests, credit card)
- non-repudiation (using digital signatures/authentication to confirm transactions)

**The air force base**
- confidentiality (encryption for military orders) 
- integrity (ensure communications are not tampered with)
- authentication of origin (authentication of where the orders came from, access to sensitive areas)
- entity authentication (encrypted real time communication)
- anonymity (hides whoever has sensitive access control, use secret identification methods)

**The hospital**
- confidentiality (access control or safe storage of patient records)
- integrity (ensure patient records are not tampered with, e.g. blockchain)
- authentication of origin (inter hospital communication, transfer of sensitive data)
- entity authentication (access to patient record)
- non-repudiation (???)
- anonymity (hides identity of participants in a study)

**The home**
- confidentiality (???)
- integrity (WiFi encryption to ensure packets are not tampered with)
- authentication (login to various devices, vpn to your home computer)

**Are there vulnerabilities which cryptographic controls cannot mitigate?**

We can say right away that generally we cannot use cryptography to defend against availability attacks (e.g. DDoS). It also cannot protect against natural disaster and other physical threats (e.g. vandalism, military attack, ram raids). 

It is also hard to use cryptography to defend against insiders who can abuse their privilege, e.g. rogue agents. 


### Question 3

Conversion between binary, decimal, and hexadecimal (0-f). The numbers are small enough so that you can do this by hand, but I suggest that you also see how to do this using Java or Python.

### Question 4

Obviously you will not be able to do this question by hand, and again I suggest using either Java or Python. For Java, you will need to use the BigInteger class, and that is what I plan to do in the class.

Please refer to the Javadoc here: https://docs.oracle.com/javase/9/docs/api/java/math/BigInteger.html

While this is not relevant to the question, please be aware that in Java there are two bit shift operators, >> and >>>, with one major difference. I will discuss in class (or alternatively you can google it).

### Question 5

This question is a refresher on modulo arithmetic which you have seen in DMTH137 (and probably many other COMP courses). 

Here is the answer so that you can check it:
1. 2 and 301319653479
2. 3 and 323212734804
3. 15 and 76571132870
4. 1 and 1
5. 1 and 1
6. 2 and 523857108363