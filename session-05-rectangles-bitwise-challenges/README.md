[Home](../README.md) | [Previous session](../session-04-graphs/README.md) | [Next session](../session-06-simulation-casework-adhoc/README.md)

# Session 5: Rectangles, Bitwise Operations and Mixed Challenges

This session has two sets. Set A has ten questions on rectangles and bitwise operations. Set B has five challenges that mix greedy choices, binary search and sorting.

| # | Set | Question | Level |
|---|---|---|---|
| Q1 | Set A: Rectangles | [Three Tarps](#q1-three-tarps) | Easy |
| Q2 | Set A: Rectangles | [Fence Corners](#q2-fence-corners) | Easy |
| Q3 | Set A: Rectangles | [One Post Less](#q3-one-post-less) | Moderate |
| Q4 | Set A: Rectangles | [The Busiest Patch](#q4-the-busiest-patch) | Deep |
| Q5 | Set A: Rectangles | [The Largest Empty Field](#q5-the-largest-empty-field) | Deep |
| Q6 | Set A: Bitwise operations | [Two Lone Guests](#q6-two-lone-guests) | Easy |
| Q7 | Set A: Bitwise operations | [Balanced Signals](#q7-balanced-signals) | Moderate |
| Q8 | Set A: Bitwise operations | [The Strongest Handshake](#q8-the-strongest-handshake) | Moderate |
| Q9 | Set A: Bitwise operations | [Distant Codes](#q9-distant-codes) | Moderate |
| Q10 | Set A: Bitwise operations | [Reachable Switch Patterns](#q10-reachable-switch-patterns) | Deep |
| C1 | Set B: Mixed challenges | [Lamps on the Road](#c1-lamps-on-the-road) | Moderate |
| C2 | Set B: Mixed challenges | [The Impatient Customers](#c2-the-impatient-customers) | Moderate |
| C3 | Set B: Mixed challenges | [The Round Fence](#c3-the-round-fence) | Deep |
| C4 | Set B: Mixed challenges | [Potions for the Contest](#c4-potions-for-the-contest) | Deep |
| C5 | Set B: Mixed challenges | [Capacity-Limited Drones](#c5-capacity-limited-drones) | Deep |

## Set A: Rectangles

### Q1. Three Tarps

**Level:** Easy

Three rectangular tarps lie flat on a field. Every tarp is axis-parallel and is given by its lower-left corner `(x1, y1)` and its upper-right corner `(x2, y2)`. Find the area covered by **at least one** tarp, the area covered by **at least two** tarps, and the area covered by **all three**.

Write a function that returns the intersection of two rectangles. Make sure it handles the empty intersection correctly.

**Input:** Three lines, each with `x1 y1 x2 y2`.

**Output:** Three integers: the three areas in the order described.

**Constraints:** `0 <= x1 < x2 <= 10^9`, `0 <= y1 < y2 <= 10^9`. All answers fit in a signed 64-bit integer.

**Sample input**

```
0 0 4 4
2 2 6 6
3 1 5 5
```

**Sample output**

```
29 9 2
```

**Note:** The tarps have areas 16, 16 and 8. The pairwise overlaps are 4, 3 and 6, and the triple overlap is 2. The union is 40 - 13 + 2 = 29. The area covered at least twice is 13 - 2 x 2 = 9.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q2. Fence Corners

**Level:** Easy

A farmer has `n` fence posts at distinct integer points. A pen is a rectangle with sides parallel to the axes, positive area, and a fence post at **each of its four corners**. Count the pens that can be formed and report the area of the largest one.

**Input:** The first line has `n`. Each of the next `n` lines has `x y`.

**Output:** The number of pens and the largest area (`0 0` if there is no pen).

**Constraints:** `1 <= n <= 2000`, `0 <= x, y <= 10^9`, all points distinct

**Sample input**

```
8
0 0
0 2
3 0
3 2
5 0
5 2
0 4
3 4
```

**Sample output**

```
5 12
```

**Note:** The posts at x = 0, 3, 5 with y = 0, 2 form three pens. Two more pens use the posts at y = 4. The largest pen has corners (0,0), (3,0), (0,4) and (3,4), with area 12.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q3. One Post Less

**Level:** Moderate

A fence must enclose all `n` posts using the smallest axis-parallel rectangle. Before building it, the farmer removes **exactly one** post. Find the smallest possible rectangle area and the smallest index of a post whose removal achieves it. The area may be zero.

Trying every removal with a fresh scan is too slow. Think about what you need to know about the posts on each side of the removed one.

**Input:** The first line has `n`. Each of the next `n` lines has `x y`.

**Output:** The minimum area and the smallest 1-based index that achieves it.

**Constraints:** `2 <= n <= 200000`, `0 <= x, y <= 10^9`. Posts may share a location.

**Sample input**

```
6
2 3
9 9
4 5
5 4
3 3
1 8
```

**Sample output**

```
20 2
```

**Note:** Removing post 2 at (9, 9) leaves a bounding box from x = 1 to 5 and y = 3 to 8, so the area is 4 x 5 = 20.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q4. The Busiest Patch

**Level:** Deep

`n` rectangular lawns are watered by sprinklers. Find the largest number of lawns that cover one common point, and the total area of the region covered by **exactly** that many lawns.

Coordinates are large, so you cannot draw the plane. Compress the coordinates and work with a difference array on the compressed grid.

**Input:** The first line has `n`. Each of the next `n` lines has `x1 y1 x2 y2`.

**Output:** The maximum coverage and the area where it occurs.

**Constraints:** `1 <= n <= 1500`, `0 <= x1 < x2 <= 10^9`, `0 <= y1 < y2 <= 10^9`

**Sample input**

```
5
0 0 10 10
5 5 15 15
8 2 20 9
6 6 9 12
1 8 7 20
```

**Sample output**

```
4 5
```

**Note:** Coverage 4 occurs in two places: x from 6 to 7 with y from 8 to 10 (area 2), and x from 8 to 9 with y from 6 to 9 (area 3). The total is 5.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q5. The Largest Empty Field

**Level:** Deep

A field is the rectangle from `(0, 0)` to `(W, H)`. It contains `n` trees at distinct points strictly inside. Find the largest area of an axis-parallel rectangle inside the field that has **no tree in its interior**. Trees may lie on its boundary.

A solution in `O(n^2)` is expected. Consider rectangles by the kind of object that touches each side.

**Input:** The first line has `W H n`. Each of the next `n` lines has `x y`.

**Output:** The largest area.

**Constraints:** `1 <= n <= 1000`, `2 <= W, H <= 10^9`, `0 < x < W`, `0 < y < H`

**Sample input**

```
10 8 4
3 2
5 6
7 3
8 7
```

**Sample output**

```
30
```

**Note:** The strip across the full width between y = 3 and y = 6 has no tree inside it. Its area is 10 x 3 = 30.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

## Set A: Bitwise operations

### Q6. Two Lone Guests

**Level:** Easy

At a ceremony, guests arrive in pairs and both guests of a pair carry the same badge number. Exactly **two** guests arrived alone, and their badge numbers are different. Everyone else is part of a pair. Find the two lone badge numbers in increasing order.

Use `O(n)` time and `O(1)` extra memory, with the XOR operation.

**Input:** The first line has `n`. The second line has `n` badge numbers.

**Output:** The two lone numbers in increasing order.

**Constraints:** `2 <= n <= 200000` and `n` is even, `1 <= badge < 2^60`

**Sample input**

```
8
12 7 12 40 9 7 5 9
```

**Sample output**

```
5 40
```

**Note:** The XOR of all numbers is 5 xor 40 = 45. Its lowest set bit separates 5 from 40, so XOR-ing each group gives the two answers.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q7. Balanced Signals

**Level:** Moderate

A sensor records `n` readings. Count the subarrays whose XOR equals `K`, and find the length of the longest such subarray.

**Input:** The first line has `n K`. The second line has `n` readings.

**Output:** The number of subarrays and the longest length (`0` if there is none).

**Constraints:** `1 <= n <= 200000`, `0 <= a[i], K < 2^30`

**Sample input**

```
7 6
4 2 2 6 0 6 3
```

**Sample output**

```
7 4
```

**Note:** For example, 4 xor 2 = 6 and 2 xor 2 xor 6 = 6. The longest valid subarray has length 4.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q8. The Strongest Handshake

**Level:** Moderate

When two engineers shake hands, the strength is the bitwise AND of their ID numbers. Find the **maximum** strength over all pairs and the number of pairs that reach it.

Checking all pairs is too slow. Decide the answer one bit at a time, from the highest bit.

**Input:** The first line has `n`. The second line has `n` IDs.

**Output:** The maximum strength and the number of pairs that reach it.

**Constraints:** `2 <= n <= 200000`, `0 <= ID <= 10^9`

**Sample input**

```
6
53 39 61 11 45 29
```

**Sample output**

```
53 1
```

**Note:** Only 53 and 61 give 53. Each bit is kept only if at least two numbers still contain every bit kept so far.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q9. Distant Codes

**Level:** Moderate

Count the pairs `i < j` such that `a[i] xor a[j] >= K`.

A binary trie that stores how many numbers pass through each node lets you count, for one number, all earlier numbers that satisfy the condition in `O(30)` time.

**Input:** The first line has `n K`. The second line has `n` numbers.

**Output:** The number of pairs.

**Constraints:** `1 <= n <= 200000`, `0 <= a[i], K < 2^30`

**Sample input**

```
6 5
1 4 7 2 8 3
```

**Sample output**

```
10
```

**Note:** For example, 1 xor 4 = 5 and 7 xor 8 = 15 qualify, while 1 xor 2 = 3 does not.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### Q10. Reachable Switch Patterns

**Level:** Deep

A panel has `n` control words. You may choose **any subset** of them (including the empty subset) and XOR the chosen words together to produce a pattern.

Print the number `r` of independent words and the number of **distinct** patterns that can be produced. Then answer `q` queries: the `k`-th smallest distinct pattern (counting from 1), or `-1` if fewer than `k` patterns exist.

**Input:** The first line has `n q`. The second line has `n` words. Each of the next `q` lines has `k`.

**Output:** The first line has `r` and the pattern count. Then one answer per query.

**Constraints:** `1 <= n, q <= 200000`, `0 <= word < 2^60`, `1 <= k <= 10^18`

**Sample input**

```
4 5
3 5 6 12
1
2
5
8
9
```

**Sample output**

```
3 8
0
3
9
15
-1
```

**Note:** The reachable patterns, in order, are 0, 3, 5, 6, 9, 10, 12 and 15. The word 6 is the XOR of 3 and 5, so it adds nothing new.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

## Set B: Mixed challenges

### C1. Lamps on the Road

**Level:** Moderate

`n` houses stand along a straight road at the given positions. The positions are not sorted and may repeat. You may install at most `k` lamps at integer positions. All lamps have the same radius `r`, and a lamp lights every point within distance `r`.

Find the smallest integer `r` that lights every house, using **binary search on the answer**. Then print the layout produced by this rule: scan the houses from left to right, and for the first unlit house at position `x`, place a lamp at `x + r`.

**Input:** The first line has `n k`. The second line has `n` positions.

**Output:** The smallest `r`, the number of lamps used, and the lamp positions in increasing order.

**Constraints:** `1 <= k <= n <= 200000`, `0 <= position <= 10^9`

**Sample input**

```
9 3
40 5 17 8 23 2 31 12 45
```

**Sample output**

```
7
3
9 24 47
```

**Note:** After sorting, the houses are 2 5 8 12 17 23 31 40 45. With r = 7, a lamp at 9 lights 2 to 12, a lamp at 24 lights 17 to 31, and a lamp at 47 lights 40 and 45.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### C2. The Impatient Customers

**Level:** Moderate

A repair shop has `n` jobs. Job `i` takes `t[i]` minutes and its customer has impatience `w[i]`. The cost of a job is `w[i]` multiplied by the minute at which the job **finishes**. Jobs are done one at a time from minute 0, with no gaps.

Find the order that minimises the total cost. If several orders are optimal, print the lexicographically smallest one. Then answer `q` queries: how many jobs are finished by minute `T` in that order.

**Input:** The first line has `n q`. The next `n` lines have `t w`. The next `q` lines have `T`.

**Output:** The minimum cost, the order of jobs (1-based), then one answer per query.

**Constraints:** `1 <= n, q <= 100000`, `1 <= t, w <= 10^4`, `0 <= T <= 10^9`

**Sample input**

```
5 3
4 2
3 6
8 1
2 2
6 3
5
9
30
```

**Sample output**

```
114
2 4 1 5 3
2
3
5
```

**Note:** Sort by `t / w`, comparing with cross multiplication to avoid fractions. The order 2 4 1 5 3 finishes at minutes 3, 5, 9, 15 and 23, for a cost of 114.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### C3. The Round Fence

**Level:** Deep

A circular fence has `n` boards with lengths `a[i]`. `k` painters each paint one contiguous arc of the circle, and every board must be painted. A painter may stay idle. Minimise the **largest** total length given to a single painter.

Binary search the answer. For a fixed limit, a greedy cut works for one starting point, but the circle has `n` possible starting points. Use precomputed jump positions so that each start costs `O(k)`.

**Input:** The first line has `n k`. The second line has `n` lengths.

**Output:** The smallest possible maximum.

**Constraints:** `1 <= k <= n <= 2000`, `1 <= a[i] <= 10^9`

**Sample input**

```
7 3
5 9 2 7 4 8 3
```

**Sample output**

```
14
```

**Note:** One optimal split is 5 9, then 2 7 4, then 8 3. The totals are 14, 13 and 11.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### C4. Potions for the Contest

**Level:** Deep

A school has `n` students with ability `a[i]` and `m` tasks with difficulty `b[j]`. A student can solve a task when ability is at least the difficulty. Each student does at most one task, and each task is done by at most one student.

The teacher also has `q` magic pills. A pill adds `p` to one student's ability, a student may take at most one pill, and pills are not refillable. Maximise the number of solved tasks.

Binary search the number of tasks. Which students and which tasks should be used for a fixed count?

**Input:** The first line has `n m q p`. The second line has `n` abilities. The third line has `m` difficulties.

**Output:** The maximum number of tasks.

**Constraints:** `1 <= n, m <= 200000`, `0 <= q <= n`, `1 <= p, a[i], b[j] <= 10^9`

**Sample input**

```
4 4 2 3
2 4 5 6
3 4 6 7
```

**Sample output**

```
4
```

**Note:** Student 6 solves 6, student 4 solves 4, student 5 takes a pill and solves 7, and student 2 takes a pill and solves 3. That uses exactly two pills.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

### C5. Capacity-Limited Drones

**Level:** Deep

`n` depots stand on a line. Each depot can send out at most `c` drones, and each drone delivers one parcel. `m` parcels lie on the same line. Every parcel must be delivered by exactly one depot. Minimise the **largest distance** between a parcel and the depot that delivers it. If the total capacity `c * n` is smaller than `m`, print `-1`.

Binary search the distance. For a fixed distance, process the depots from left to right and let each one take the earliest unserved parcels it can reach.

**Input:** The first line has `n m c`. The second line has the depot positions. The third line has the parcel positions.

**Output:** The smallest possible maximum distance, or `-1`.

**Constraints:** `1 <= n, m <= 200000`, `1 <= c <= 10^9`, `0 <= position <= 10^9`

**Sample input**

```
3 7 3
10 40 55
3 8 12 14 38 47 60
```

**Sample output**

```
26
```

**Note:** With distance 26, depot 10 takes parcels 3, 8 and 12, depot 40 takes 14, 38 and 47, and depot 55 takes 60. With distance 25, parcel 14 cannot be reached by depot 40.

[Back to question list](#session-5-rectangles-bitwise-operations-and-mixed-challenges)

---

[Home](../README.md) | [Previous session](../session-04-graphs/README.md) | [Next session](../session-06-simulation-casework-adhoc/README.md)
