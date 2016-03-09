## Sort supports by speed

* Cache
* RAM
* Register
* Network
* Disk

**Solution:**

> 1. Register
> 2. Cache
> 3. RAM
> 4. Disk
> 5. Network

> Matthieu: I would say, it depends on several things. First, "cache" is not really accurate, I suppose, and reading your answer, it is the cache of the processor, but there are many different caches on different places in a system.
The last two answers are not quite clear. Following https://en.wikipedia.org/wiki/Serial_ATA the wikipedia on SATA, the highest speed is 16Gbits/s, and networks can have a transmission speed of about 100Gbits/s, which is even higher. The thing is, networks are not storage devices, they are transmission devices, which allows them to be fast, despite the distance is really higher. On the other hand, considering SSDs, the speed is way more higher than that I guess.
Moreover, "speed" is not clear, are we talking about transfer rates or about latency ? Both are measures to take into account when talking about such devices. Talking about latency, I think your answer is more accurate than talking about data transfer rates (even though I read that SSDs have DRAM to guarantee a low latency, which make some disks having the same latency as RAM).
I guess the answer is not so bad, compared to the question =) .

## Compare TCP and UDP

> Matthieu: They are both 3 letter-acronyms, but the first two letters are not the same. TCP begins with "TC" whereas UDP begins with "UD". They both end with "P", like in "Peter" or "Probably not the expected answer".

## What is a weak reference?

In languages such as Java or Swift.

## Regarding structures

* Explain the differences between an array and a linked list. Oppose some operations which have different complexities.
* How does a hash map work? How would you design a distributed hash map?
* What is a heap? Write algorithms for findMin / popMin and push from a min binary heap.
