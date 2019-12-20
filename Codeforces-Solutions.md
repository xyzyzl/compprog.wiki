## 1280B / 1281D - Beingawesomeism
https://codeforces.com/contest/1280/problem/B

Trivial problem lmao, note that you can fill the graph with A's in at most 4 ways if you have an A to start. Otherwise you are a MORTAL GOD.

There's only one way if an edge is fully awesome, two if an inner edge is fully awesome or a corner is awesome, three if an edge piece that isn't the corner is awesome, and four if a central piece is awesome.

Got WA because I didn't put in some of the aforementioned cases in my code, realized how stupid I was and :('d.

AC third try.

### Actual Difficulty: 1800
### Personal Difficulty: 1500
Very straightforward. Not very fun though, as it was only casework. :frowning: 

## 427C - Checkposts

https://codeforces.com/problemset/problem/427/C

Trivial. Find SCC's and just find the minimum / number of ways to achieve minimum for each head. Make sure to reset the number of ways when you are at a new minimum.

AC first go (barring stupid CE + not removing debugger output)
This can be avoided by just using cerr instead of cout for debugger output

### Actual Difficulty: 1700
### Personal Difficulty: 1600
Did this to test my Tarjan's implementation / keep it.