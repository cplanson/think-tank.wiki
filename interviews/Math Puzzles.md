### You have two bottles of water, a 5L one and 3L one, near to a water-spring. They have no volume mark. How do you get exactly 4 liters? 

Fill the 5L bottle completely. Pour it into the 3L one. Throw the content of the former one. You have now 2L into the 5L bottle. Pour it into the 3L again. The 3L bottle contains 2L from now on. Fill the 5L bottle again. Fill the 3L bottle using the 5L one until it is full, aka 1L. Thus, the 5L bottle contains 4L from now on.

### You have a bridge in the darkness with 4 people. To cross it, you must use a torch. Those people take different time (1, 2, 7 and 10 mins) for crossing the gap. The bridge can only support 2 people max. If 2 people cross in the same time, the duration of the journey is the one of the lowest person. Compute the needed minimum time these people need for crossing this bridge.

Let `D` the current duration. People are represented using their respective duration.

1. -> 1 + 2 / D = 2
2. <- 1 / D = 3
3. -> 7 + 10 / D = 13
4. <- 2 / D = 15
5. -> 1 + 2 / D = 17

**So, the minimum time is 17 mins.**

The trick is here to send the fastest people first instead of sending the slowest ones.
