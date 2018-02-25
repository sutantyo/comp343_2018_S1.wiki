### Question 1

(to be submittted)

### Question 2

The lecture notes noted the following security properties:
1. Confidentiality
2. Integrity
3. Authentication of origin
4. Entity Authentication
5. Non-repudiation
6. Anonymity
7. Fairness
8. Availability 

Authentication of origin, as the name suggests ensure the authenticity of the origin of a message, whereas entity authentication involves real-time verification (e.g. active session). 

The four different areas are: a bank, an air force base, a hospital, and the home. 

**The bank**
- confidentiality and integrity via encryption (network traffic, internet banking, ATM network)  
- authentication of origin (digital signature, interbank communication, transfer/withdrawal requests, credit card)
- entity authentication (internet banking)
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
- confidentiality (
- integrity (WiFi encryption to ensure packets are not tampered with)
- authentication of origin 
- entity authentication (login to various devices)

**Are there vulnerabilities which cryptographic controls cannot mitigate?**

We can say right away that we cannot use cryptography to defend against availability attacks (e.g. DDoS). It also cannot protect against natural disaster and other physical threats (e.g. vandalism, military attack, ram raids). 

Cryptography also cannot defend against insiders who can abuse their privilege, e.g. rogue agents.