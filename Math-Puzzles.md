### You have two bottles of water, a 5L one and 3L one, near to a water-spring. They have no volume mark. How do you get exactly 4 liters? 

Fill the 5L bottle completely. Pour it into the 3L one. Throw the content of the former one. You have now 2L into the 5L bottle. Pour it into the 3L again. The 3L bottle contains 2L from now on. Fill the 5L bottle again. Fill the 3L bottle using the 5L one until it is full, aka 1L. Thus, the 5L bottle contains 4L from now on.

***

### You have a bridge in the darkness with 4 people. To cross it, you must use a torch. Those people take different time (1, 2, 7 and 10 mins) for crossing the gap. The bridge can only support 2 people max. If 2 people cross in the same time, the duration of the journey is the one of the lowest person. Compute the needed minimum time these people need for crossing this bridge.

Let `D` the current duration. People are represented using their respective duration.

1. -> 1 + 2 / D = 2
2. <- 1 / D = 3
3. -> 7 + 10 / D = 13
4. <- 2 / D = 15
5. -> 1 + 2 / D = 17

**So, the minimum time is 17 mins.**

The trick is here to send the fastest people first instead of sending the slowest ones.

Matthieu: Your answer is correct if you have only one torch, which is not said. Then, I say I have two torches, and I cross it in 12 minutes (10 + 7 with one torch, then 1 + 2 with the other one). I win.

***

### You have 2 torches. Burning them completely takes one hour. They do not burn at a continuous pace: burning half of a torch does not take 30 mins. How do you measure 45mins using them?

Light the two edges of T1. In the meantime, light T2. When T1 is consumed, you know it has taken 30mins. Light the other edge of T2. When T2 is consumed, it has taken an extra 15 mins, then 45mins.

Matthieu: I think you do not really get what torches are. From https://en.wikipedia.org/wiki/Torch Wikipedia, "A torch is a stick with combustible material at one end". You DO NOT light them at both ends, first because you would hurt yourself, and also because you won't succeed in burning the other end. Also, you do not rely on torches to measure time, it's a really bad idea.

***

### You have 12 balls. They all look like the same and have the same weight, expect one. You have no idea if this lame ball is lighter or heavier. You have a 2-plate scale.  How many minimum weighing do you need to find the former ball?

Split the balls into two 6-ball groups and weight them (**1**). Pick a random group and, split it equally (3/3) weight it again (**2**). If you have the same weight you can figure out if the lame ball was in the other group and if it is heavier or lighter (thanks to **1**). If you take the other group, follow the same method (3vs3).

To go further, you must know if our guy is heavier or lighter. According to the group you chose at **2**, do the other weighing (**3**). 

Now, split the 3-ball group in 2 (1vs2) and take a normal ball from the another group. Weigh 2vs2 (**4**). If you are lucky, you matched the lame ball and the one you just opted for, from another group (and you know which one it is). Then you guess which ball is the lame one. Otherwise, you need to another weighing.

**So the minimum weighing is 4.** It is 3 if you start the problem knowing if the lame ball is heavier or lighter.
