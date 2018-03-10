## Birthday Paradox

The main idea of this 'paradox' is that, if you are one of N people in the room, then the chance of finding someone else who has the same birthday as you is pretty low. However, chance of finding **ANY TWO** people with the same birthday is not as low. 

Suppose you are in a room with n people. Let's pick a random person. What's the chance of that person having the same birthday as you? 1/365 (something like 0.27%). However, what is the chance that this person has a different birthday? It's 364/365 (something like 99.73%). 

Now, what are the chance of picking two people, and then they both having different birthday to yours? It would be (364/365)^2 ~= 99.45%. Three people? (364/365)^3 ~= 99.18%. How about four people? 98.91%. 253 people? Around 49.95% chance.

If you pick 253 people, then there is around 49.95% chance that all 253 of them have different birthdays to you, which means there is around 50.05% chance that at least one of them has the same birthday as you! So you need 253 people to accomplish this. Wait, isn't the number supposed to be 23?

This is where you need to understand the difference between the questions:

1. Find someone with the same birthday as you
2. Find two people with the same birthday

Let's consider the second scenario. Let's start by picking one person. What are the probability that you have different birthdays? (364/365) ~= 99.73% chance. Let's pick another person, so now we have three. What are the chances that everyone have DIFFERENT birthdays? 

Here is when it gets different. Right now we have three people, say A, B, and C. In the previous scenario, the chance is simply (364/365)^2 = 99.45%. However, now we have to check:

- A and B have different birthdays
- A and C have different birthdays
- B and C have different birthdays

The chance of two people having different birthdays is 364/365. So the chance of 3 pairs of people having different birthdays are (364/365)^3 ~= 99.18%. 

What about if you have 4 people? How many ways can you pair up 4 people? 

- A and B have different birthdays
- A and C have different birthdays
- A and D have different birthdays
- B and C have different birthdays
- B and D have different birthdays
- C and D have different birthdays

So the chance that everyone have different birthdays is (364/365)^6 ~= 98.37%. 

What about if you have 10 people? How many ways can you pair up 10 people? 10 choose 2 is 45, so (364/365)^45 = 88.39%. How about 23 people? 23 choose 2 is 253 (hey, remember that number from above?). 

The chance of all 23 people having different birthdays is (364/365)^253 ~= 49.95%. So once you have 23 people, there is around 50.05% chance that there are two people with the same birthday.

**Note:** my approach is slightly different to what you found in the lecture notes. It is much simpler to understand the birthday paradox using the above formulation, but this is not strictly correct because birthdays are not independent (see Appendix A of https://betterexplained.com/articles/understanding-the-birthday-paradox/ if you really want to know). 

In the lecture notes, you have the probability that 2 or more people share the same birthday as

> 1 - Probability(no one shared the same birthday)

and the probability of n people not sharing the same birthday is (365/365)*(364/365)*(363/365)*((365-n+1)/365). Therefore with 23 people, the probability of at least 2 people sharing the same birthday is

> 1 - (365*364...*343)/365^23 = 50.73%

You should use this approach for your quiz question.

If you need more information, you can find a lot of explanations about the Birthday Paradox online, e.g:

- https://www.scientificamerican.com/article/bring-science-home-probability-birthday-paradox/
- (more thorough): https://betterexplained.com/articles/understanding-the-birthday-paradox/


