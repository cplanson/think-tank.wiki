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

Matthieu: Wrong ! It is 3 in both case, but it is a little bit tricky without knowing if it is heavier or kighter.
Here is how to do it: suppose balls have number 1,2,3,4,5,6,7,8,9,A,B,C (12 balls). Now, I will note groups like words, and use < and > to describe if a group is heavier or lighter than another one (for example 12 > 34 if balls 1 and 2 are down on the scale with 3 and 4 on the other side (thus up on the scale)).

```
Weigh 1234 and 5678:  
  If 1234 > 5678:  
    weigh 295 and 463: (we know 9 is not the lame ball)  
      if 295 > 463, then the lame ball is 2 or 6 (the other balls would be heavier and lighter at the same time considering that 1234 > 5678)  
        weigh 2 and 1: (1 is not the lame ball)  
          if 2 = 1: the lame ball is 6  
          if 2 != 1: the lame ball is 2  
      if 295 < 463, then the lame ball is 3, 4 or 5:  
        weigh 3 and 4: (because they are on the same side of the scale)  
          if 3 < 4: the lame ball is 4 (the lame ball is either 3 or 4, and since 1234 > 5678, the lame ball must be heavier than the other ones)  
          if 3 >  4: the lame ball is 3 (same reason)  
          if 3 = 4: the lame ball is 5 (only other possibility).  
      if 295 = 463, the lame ball is 1, 7 or 8:  
        weigh 7 and 8: (they are on the same side)  
          if 7 < 8: the lame ball is 7 (the lame ball is lighter)  
          if 7 > 8: the lame ball is 8  
          if 7 = 8: the lame ball is 1  
  if 1234 = 5678:  
    weigh 9A and B1: (1 is not the lame ball)  
       if 9A > B1: weigh 9 and A  
         if 9 > A: the lame ball is 9  
         if 9 < A: the lame ball is A  
         if 9 = A: the lame ball is B  
       if 9A < B1: weigh 9 and A again, just permute the order above (lame ball is A in the first case, 9 in the second)  
       if 9A = B1: the lame ball is C  
```
Here we are, only 3 weighings without knowing if the ball is lighter or heavier.