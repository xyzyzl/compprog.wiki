## USACO 2013 February Gold - Route design
11/20/2019 \
Estimated CF Rating: 2000

DP

Easier than paintbarn by a large margin. Also DP

We have a bipartite graph and a bunch of edges and we want to find the maximum value. Thus we can traverse up the graph and find the maximum values for each edge. As we go from one lower edge to one upper edge we simply see if we prefer keeping the current value or going from below and taking the edge up. We'd then find the best sum for all edges. 

At the end we simply loop through every vertex (on each side) and find the max.

## USACO 2013 November Gold - Line of Sight
1/16/2020 \
Estimated CF Rating: 2400

Geo

Imagine doing sweepline on a circle. In such a sweepline, we would use start and end central angle to determine which arcs (which can be turned into line segments after flattening the circle). We first draw a haphazard diagram to conclude that the central angle of a point P must be in the interval \ 
[(angle between x-axis and P) - arccos(R/OP), (angle between x-axis and P) + arccos(R/OP)].

We run the sweepline twice. The first time, we're only setting things up such that we can account for arcs straddling the x-axis (angle value 2pi). The second time, all of the segments will be included, so we can start finding the number of segments at each value of x. 

## USACO 2013 December Gold - Vacation Planning (Gold)
1/18/2020 \
Estimated CF Rating: 2000

Shortest paths, Being a >=0 IQ human

Silver Vacation can be solved with Floyd Warshall, but unfortunately we can't do that now.

One important change is that each edge must go through some hub. Although we can't use an APSP algorithm anymore, we can still use multiple sources. Just use Dijkstra to find all the shortest paths from and to each hub. For the paths heading toward the hub, we can simply reverse the edge directions.

The minimum for each hub would be sp(src --> hub i) + sp(hub i --> dest). Take the minimum over all hubs.

Be careful for impossible cases, which will have a minimum cost of INF. Don't include it into the final answer.

## USACO 2014 March Gold - Sabotage
12/2/2019 \
Estimated CF Rating: 2400

We are minimizing the average. Thus, it suffices to binary search over the average until we find a working one.

At each mid, we check if mid can be put into a contiguous subarray. As we are taking away an average of mid from each index, we can simply loop through while subtracting mid. If the overall is feasible then mid works, else it does not.

## USACO 2014 December Gold - Guard Mark
12/1/2019 \
Estimated CF Rating: 2100

Greedy (:flag_us:)

Take all the subset sums of the weights.

We see that we simply add each cow from another already visited subset to get the current subset, so we can set up a recursion. I'm too lazy to describe so just look at my code.

Mistakes included refusing to calculate values that didn't stack up to Mark's height, so the whole thing turned into 0. :cry:

## USACO 2014 December Gold - Marathon
12/1/2019 \
Estimated CF Rating: 2000

Segment Tree (:rage: :deciduous_tree:)

Let dist(a,b) be the manhattan distance between two checkpoints a,b.

Realize that skipping from a to a+2 is equal to dist(a, a+1) + dist(a+1, a+2) - dist(a, a+2) off of the total distance. With this we can store a segtree with the original lengths (dist(a, a+1) foreach a), and one with the skip length. Then just perform normal queries.

But be sure to update *each* node. I forgot to do this so it took v long for me to realize :sob:

> Bessie realizes that the other cows may not have the stamina to run the full route.

just like how i don't have the stamina to do cp

## USACO 2015 January Gold - Cow Rectangles
12.12.2019 \
Estimated CF Difficulty: 1600 \

Standard sweepline. Pick a bound of y-coordinates and for every cow in this bound of y-coordinates simulate through and find the largest area that doesn't have any Guernseys. This can be done by seeing if the current x-value is "pure", or that it has solely Holsteins. If not, then we wait until we stumble upon a "pure" x-coordinate. Then we just repeat the process.

At the end, if there is a suitable cow at this x-coordinate then we check if the number of cows is greater. If so, then we maximize the number of cows and update the area.

The total complexity is around O(n^3), which passes. If it ever hits TLE then there are two options: 1) switch to c++ 2) use faster IO methods

Mistakes I made were: Put an AND sign instead of OR. This should not happen as it took a long time to debug :(

## USACO 2015 January Gold - Moovie Mooving
12.8.2019 \
Estimated CF Difficulty: 2100

Bitmasks, DP

Note: Folder name is free_punjabi_movie_... 

Let dp[S] be the amount of time taken for the subset S of movies. If this is at least L we are done.

We see that because N < 20, we can run an exponential-time solution. Thus, we use bitmasks. We can add a movie i to our existing subset. If we do, we have to find the latest time that is before dp[existing subset]. This can be done with binary search. Given the best time, we simply add the duration of the movie to our total.

Just take the minimum length of __builtin_popcount(mask).

## USACO 2015 January Gold - Grass Cownoisseur
2.21.2020

graphs (namely scc)

notice that the maximum number of visitable vertices in a graph is the longest path over nodes visitable by 1 ending at u and the longest path over nodes that can visit 1 starting at v such that v->u is an edge. calculating this directly is bad because cycles exist.

to get rid of the cycles find the scc's and turn each scc into a vertex with weight (number of nodes initially in the scc). this question then becomes maximum weight path

then this becomes essentially brute force (aka dfs) with memoization

### Comments
well i got tle at first (12/14) because i didn't tell the program to skip vertices that were known to be non-visitable

## USACO 2015 January Silver - Meeting Time
2.21.2020

graphs, dp

the description is extremely verbose but what we have is essentially a directed graph

we want to see if vertex n is reachable in the same amount of time in two different length regimes

so we just use dp to find if it's reachable for some time at some index

this is feasible because n & each length are less than 100

## USACO 2015 December Platinum - Max Flow
1.7.2020 \
Estimated CF difficulty: 2000

graphs

This is simply LCA. We can use any LCA algorithm to find the LCA between two points in O(lg n) time (my code uses sparse table). It takes O(n lg n) to preprocess, and there are then O(q) queries. Thus we have O((n+q) lg n) time for LCAs. We then store all of the prefix sums over a tree, by adding one on each of the leaves, and subtracting one on the LCA and the parent of the LCA.

To propagate the prefix sums we just process the deepest nodes first and back up to the root.

Comments: fsr i switched up the propagating up part to go from child += parent, it should be the other way around oops. no other mistakes, should store the LCA code so i don't have to steal weird code snippets from cowland

## USACO 2016 February Gold - Circular Barn Revisited
12.9.2019 \
Estimated CF Difficulty: 1700

Simple DP. We can assume the start position is O, and wrap around as needed. (Or we could rotate the entire array at each step)

Then at each index i, we loop through all indices j and open the jth door. Then we find the number of cows from i to j. We then find the best j and store that into our current state. We refresh the dp array n times, and each time we take the minimum that gets us to the end with k doors unlocked.

Total time is O(n * n^2 k) = O(n^3 k).

## USACO 2016 February Gold - Fenced in
12.9.2019 \
Estimated CF Difficulty: 2000

Just run an MST algorithm, but don't store the edges. Instead find the edges when you are at some pair of point. Doing Kruskal like this should not be very different from the original variant

Storing the edges = MLE. I did that and got 7/10.

## USACO 2016 December Platinum - Team building
1.7.2020 \
Estimated CF Difficulty: 2100 

dp, prefix sums

When we see this problem we immediately think of brute forcing. This may in itself motivate DP

Assume we only consider about teams of size k <= K for up to the n <= Nth FJ cow and m <= Mth FP cow. Store this in dp[n][m][k]. To get from state k to state k+1, we can use all of the same groups except add a superior cow at the end. Multiplying this out would be painfully slow, so instead we can use prefix sums. 

We originally set the full dp array to 1. We only care about continuing the dp array on indices where a[n] > b[m]. For each state, we set dp[n+1][m+1][k+1] = 1 because we're considering everything after the current (n, m). Clearly this is insufficient. But when we propagate the prefix sums, the values from current (n, m) will end up being accounted for in everything after the current (n, m). This can be done in O(NMK) time, which is more than enough to pass.

Comments: got WA because put 1e9+7 instead of 1e9+9 as the mod.

## USACO 2017 January Gold - Cow Navigation
12.10.2019 \
Estimated CF Difficulty: 1800

BFS

Just BFS regularly, but the states and transitions are slightly modified to fit the problem. For each state, we keep track of Bessie's location if she were facing forwards or to the right, plus the direction of each. Then we just do our BFS. We start with our original state, and either rotate left, rotate right, or go forward. When we reach (N,N) for both movesets we just output the value since it's guaranteed to be the minimum if it reaches first.

Issues (originally): Didn't freeze bessie when she reached (N,N) on only one direction, got 3/10.

Total time is O(n^4), which passed in time for me.

## USACO 2017 Open Gold - Bovine Genomics
12.13.2019 (unlucky omg) \
Estimated CF Difficulty: 2500

Hashing, Strings

At first glance it was pretty obvious that this question was a hashable one. You can do some form of hash to find the substring values efficiently. 

Well my polynomial hash was definitely poorly constructed and I was too lazy to look for a fix since long code so I just changed the hash function.

## USACO 2017 Open Gold - Modern Art 2
12.14.19 \
Estimated CF Difficulty: 1600 (legit)

Falls generally under correct bracket sequences

We only care about the endpoints of each interval. Unless we want to apply more layers it's best to consider only the first and last instance of each color 1..n.

Note that we go in and out of every interval, thus this can be considered a bracket problem. Let the start point be the open bracket and the end point the closing bracket and this is pretty obvious.

For each color, the start index is set as -1 and the end 1 so that start comes before end if the length of the thing is 1. Then the answer is just negative the lowest balance.

I got this wrong originally because I failed to account for the -1 case. Just add a stack and push/pop each color. If some color can't be popped off from the end then there's definitely something wrong.

## USACO 2018 February Gold - Taming the Herd
12.14.19 \
No CF difficulty because I didn't implement it today

DP

Trying to recognize DP state from DP problem.

dp[i][j][k] = dp[current index][index of last breakout][# breakouts]
dp[i][j][k] = (dp[i-1][j][k] + current index) != j-i if j < i
dp[i][j][k] = (dp[i-1][x s.t. x is in [0,i)][k-1]) + current index != 0) for all x if j=i.

Output is dp[n-1][j][k] for all j,k

## USACO 2018 Open Gold - Out of Sorts
12.5.2019 \
Estimated CF Difficulty: 1800

Greedy + BIT (:pig: :deciduous_tree:)

For each operation, we observe that one lower element (which breaks the sorted condition) moves to the top, and one higher element (which breaks the sorted condition) moves down. So we see that the number of moos is the number of swapped elements.

Take an arbitrary index i. If some value appears on one side of i on the unsorted and another side of i on the sorted, then it suffices that that value must be swapped. So we can simply keep track of which elements in the sorted are not present in the unsorted up to i.

This can be done with a BIT. This functions as a faster visited array; it stores 1 if a number exists at or before i, and 0 otherwise. At each i, we find the amount that is i-sum before i, which finds the number of zeroes in the tree. Over all i, we clearly take the max.

Errors I made:
1) the answer starts at 1 because we're guaranteed to go through the loop >=1 times.

## USACO 2018 December Gold - Fine Dining
11/28/2019 \
Estimated CF Rating: 1700

Graph Theory

Dijkstras but with one catch: We must account for the candy.

This is not bad. Simply take the original shortest paths.
Then, we input the haybales. For each haybale, let it lead to a point N+1 with weight (distance to n) - yumminess. Run Dijkstra again on a different distance array, and compare the distances at the end.

## USACO 2018 December Gold - Cowpatibility
11/28/2019 \
Estimated CF Rating: 2300

Math, Combinatorics

We complementary count to find the number that are compatible and subtract from n*(n-1)/2.

As we have at most 31n subsets by including solely numbers mentioned we should be in time.

Use an unordered_map to find all the subsets and the frequencies of each. Then simply run PIE at the end to find the number of pairs.

Implementation details:
unordered_map is better because it processes adds in O(1), while map may take O(lg n). Additionally, ensure to sort the flavors in ascending order or else you will WA. You will count different subsets multiple times due to ordering.

(btw you is in reference to me, because i want to tell my future self about this new geniosity that i have temporarily acquired)

## USACO 2018 December Gold - Teamwork
11/28/2019 \
Estimated CF Rating: 1600

DP

Let a[i] be the skill for cow i.
Base case: dp[0] = a[0]
Transition:
For each cow, loop through previous indices pre which is nonnegative and fits size constraints. If pre is 0 then we have only one team, and we just take the maximum skill value from the team. Otherwise we just add to the total from pre-1 downwards but keep a similar sum.

## 2019 February USACO Gold - Cow Land
Solved earlier \
Estimated CF difficulty: 1900

Graph Theory, Data Structures

Vanilla HLD but with XOR because problem statement blatantly says to do seg tree on a tree. This is the function of HLD so just spend 3 hours re-implementing HLD and crying. Or alternatively I could SAVE the HLD IMPLEMENTATION and REUSE it if it comes up!

Very big thanks to xiaowuc1 for helping me temporarily acquire geniosity after an arml practice and explaining HLD :)

## 2019 February USACO Gold - Painting the Barn.
11/17/19 \
Estimated CF difficulty: 2500

DP

Honestly a really difficult question. In contest I literally thought this to be a comp geo question, but then realized it couldn't be.

This is actually 2D DP.

Obviously this new rectangle must contain rectangles with K-1 layers. Otherwise the added areas would be useless.

However, we have to take into account areas with K layers since adding a layer of paint will ruin these areas.

In general, if the total area at (i,j) sums to K-1 (take prefix sums to avoid TLE) then set arr[i][j] = 1 and if the area sums to K then set arr[i][j] = -1. In all other cases leave arr[i][j] at 0.

To add a certain block we take prefix sums on arr vertically and proceed horizontally. We essentially use 1D Kadane here. By adjusting the subrectangle size, we can find the maximum for subrectangles across each line i. 

In the end we choose the two biggest subrectangles (in terms of largest value) across each line i (horizontal or vertical) to get the answer.

Originally did 2D Kadane's but the solution was flawed. The largest + largest mutually exclusive isn't necessarily the largest total combo. As I'm a moron this took around 8 hours to realize.

## 2019 US Open Gold - I would walk 500 miles
1/18/2020 \
Estimated CF difficulty: 1200

Realize that two cows x,y would walk 2019201997-84x-48y miles to see the other cow. Then we just find the kth pair and put it with n to find the maximal minimal distance.

Or we could realize that this is indeed an adjacency matrix. We find the MST of this matrix with Prim (Kruskal too slow) and find the kth largest edge.

## 2019 December USACO Gold - Milk Pumping
1/11/2020 \
Estimated CF difficulty: 1700

shortest paths

Fix an edge e with minimum weight. We can find all ratios just by considering all edges e' such that flow(e) <= flow(e'). This will ensure that the flow rate of e is used, along with the shortest path from 1 to n. This minimizes the cost.

Also realize that it's not a problem if the shortest path from 1 to N does not go through any edge with flow rate flow(e), as then it will flow through only larger flow rates, and will be covered by a different edge with larger flow rate. This does not impact the answer as we're trying to maximize flow rate / cost.

Finally note that the edges can be looped through in any order, as we're simply comparing different edge weights and do not depend on any of the other edge weights to get the current.

### Comments
Did not solve this in contest (although it doesn't sound like it). I assumed that N <= 100000, which would severely complicate an O(NM lg N) approach like the one illustrated. I actually came to these ideas during the contest, but then dismissed them for being "too slow", in favor of something like Max Flow Min Cost. 

Thinking back that was totally irrational. Network flow is guaranteed to be off the IOI syllabus anyways, so I don't know why I'd consider it as part of a gold solution.

Would probably say this is the easiest of the three December USACO problems.

## 2020 USACO Gold January - Time is Mooney
2/10/2020 \
No cap hardest problem

"theoretically time can only be less than 1000 :eyes:" -lookcook

### In-contest delusion
During the contest I was under the delusion that you had to travel through one cycle only and keep yourself stuck there until MC > MB. This turned out to be just another lie. It was also brought to my attention that "theoretically time can only be less than 1000". That motivated a DP solution!

### Out-of-contest realization
Dynamic programming returned. dp[i][j] = best profit @ i at time j. Transitions are along the edges and updating the max up to 1000. Afterwards we take the best but account for the added cost.

Vague explanation but the code is easier to write than to explain lmao

## 2020 USACO Gold January - Farmer John Solves 3SUM
2/5/2020 \
AMC failure today. never forget

"Glorified prefix sums" - Niyanth Rao

### In-contest progress
Solve 3sum for all subsets. Find working subsets (easy in O(N^2)) and then use prefix sums to find for all N. 

Prefix sum was a nasty, slow recursion and the finding subsets algo used a set. Both of these issues cost me FOURTEEN test cases.

### What I fixed
The prefix sum was downsized to one line.

*Update 2/10:* Beautifying the prefix sum didn't do anything but it did make the code shorter.

The "find working subsets" was replaced with an array that was supposed to represent a "hash table" without constant factor (and due to laziness). I just frameshifted all indices by 1e6 and ran it similarly.

## 2020 USACO Gold January - Springboards
2/7/2020 \
DP, data structures

So there's a pretty easy-to-find recurrence. Let dp[i] be the minimum walking distance to get from the origin to point i. Then obviously, for all j s.t. x_2[j] < x_1[i] and y_2[j] < y_1[i], dp[i] = min(dp[i], dp[j] - x_2[j] - y_2[j] + x_1[i] + y_1[i]). This is pretty easy to find out, and I could find it in contest, giving me a solid 5 test cases.

However, the DP turned out to be far too slow to get full credit. The reason for this was because I complete-searched the optimal j value, leading to O(p^2). But reading the constraints, I realized that it had to be O(p lg p) because sorting was obligatory.

As it turns out, sorted data structures such as a map could help with this. It's clear that all we need to do is minimize dp[j] - x_2[j] - y_2[j], as x_1[i] + y_1[i] is held constant. Thus we throw that value in a map, and bind it to y_2[j] as the key because we want to determine these things by y-coordinates (it's already sorted by x-coordinates). 

At each endpoint, we add dp[j] - x_2[j] - y_2[j] to the map.

At each starting point, we essentially find the minimum given from the map in O(lg p).

In the end we just find 2n + optimal dp[j] - x_2[j] - y_2[j], which suffices since we go from some checkpoint to n.

## 2017 USACO Plat, Jan: Building a Tall Barn
3/20/2020\
Law of diminishing marginal returns applies because of the shape of the curve

To find the optimal (or closest to k) we binary search for k. The number of cows can be found in terms of the marginal return. MRx^2 + MRx - a_i = 0.

Solve that to find a value close to k, so we fix it to only k cows.