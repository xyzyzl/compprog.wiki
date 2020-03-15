## 1280B / 1281D - Beingawesomeism
https://codeforces.com/contest/1280/problem/B

Trivial problem lmao, note that you can fill the graph with A's in at most 4 ways if you have an A to start. Otherwise you are a MORTAL GOD.

There's only one way if an edge is fully awesome, two if an inner edge is fully awesome or a corner is awesome, three if an edge piece that isn't the corner is awesome, and four if a central piece is awesome.

Got WA because I didn't put in some of the aforementioned cases in my code, realized how stupid I was and :('d.

AC third try.

### Actual Difficulty: 1800
### Personal Difficulty: 1500
Very straightforward. Not very fun though, as it was only casework. :frowning: 

## 1257E - The Contest
https://codeforces.com/problemset/problem/1257/E

Pretty difficult in my opinion, we try to maximize the number of numbers that we don't move. The key is to concatenate all of the indices. Do not touch any sorted indices because those could form a correct problemset already. Then we just add the other numbers in in appropriate positions. To *minimize* this number we just take the LIS

AC fourth go \
1) out of bounds (MAXN = 100k instead of 200k) \
2) TLE because infinite bin search loop \
3) TLE because infinite bin search loop \
4) Changed bin search into set instead of manual impl, AC

### Actual Difficulty - 2000
### Personal Difficulty - 2200

## 427C - Checkposts

https://codeforces.com/problemset/problem/427/C

Trivial. Find SCC's and just find the minimum / number of ways to achieve minimum for each head. Make sure to reset the number of ways when you are at a new minimum.

AC first go (barring stupid CE + not removing debugger output)
This can be avoided by just using cerr instead of cout for debugger output

### Actual Difficulty: 1700
### Personal Difficulty: 1600
Did this to test my Tarjan's implementation / keep it.

## 1278D - Segment Tree

https://codeforces.com/contest/1278/problem/D

First nontrivial question! This is sweepline and DFS. I originally thought this was a 2D coordinate system (which would make the problem MUCH more complicated than it actually is). However, when I saw that it was actually just a line I just went "sweepline time"! We run sweepline to see if there are any overlaps. If there are nested lines we can discount those. We test this by seeing if the right end of the line we are comparing is to the right of the right end of our current line. As this is processed in the order of leftmost lines first, we do not need to consider other scenarios.

At the end we still need to check connectivity. This is literally a 3-line DFS

Mistake I made: I made MAXN 100005 instead of 500005, which caused array to out-of-bounds for larger n. I should probably read the constraints before moving on

### Actual Difficulty: 2100
### Estimated Difficulty: 1800

Comments: This one was pretty fun and really touched on sweepline (which I haven't done in a hot minute).

## 1282A - Temporarily unavailable

Honestly the hardest part about the problem was the WiFi. Just do complementary counting - take the amount covered and subtract from the interval. Make sure that left/right bounds are not overflowed.

### Actual Difficulty: 900
### Estimated Difficulty: 0 lol

Comments: Only did this to check if Chinese WiFi worked since I kind of want to do a Codeforces round later here

## 1294F - Three Paths on a Tree

Generate a diameter of the tree, and for all nodes in the diameter use BFS to find the farthest from any point on the diameter. This point is the third vertex in question (the first two vertices are the edges of the diameter). The number of edges is the number of edges from the closest point (dist) plus the length of the diameter (diam.size - 1).

### Actual Difficulty: 2100
### Estimated Difficulty: 1900

Comments: Got MLE like 5 times because I traversed the wrong way while generating the diameter; this worked for some reason on the first case but failed on all later cases.

## 1265E - Beautiful Mirrors

https://codeforces.com/problemset/problem/1265/E

Typical AIME expected value problem

E_n = 0
E_i = P(i) E_{i+1} + (1-P(i)) E_0
find E_0 given values of P(i)

implementing was quite a bad though

### Actual Difficulty: 2100
### Estimated Difficulty: 2200 because impl

## 1227F2 - WA on Test 233

https://codeforces.com/problemset/problem/1227/F2

This is basic combo!

Note that if h(i) = h(i+1) then it doesn't matter what value a(i) takes because it won't affect the balance. 

Thus we only care about values in which h(i) != h(i+1).

We find that indices where a(i) = h(i+1) increase the number of questions answered correctly after frameshift by 1, and indices where a(i) = h(i) increase the number of questions answered correctly before frameshift by 1.

Then just think about it and the AC arrives.
## Expected difficulty: 2000
## Actual difficulty: 2400