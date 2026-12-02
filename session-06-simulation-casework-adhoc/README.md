[Home](../README.md) | [Previous session](../session-05-rectangles-bitwise-challenges/README.md)

# Session 6: Simulation, Case Work and Ad Hoc

| # | Topic | Question | Level |
|---|---|---|---|
| 1 | Simulation | [The Lazy Elevator](#q1-the-lazy-elevator) | Easy |
| 2 | Simulation | [The Ticket Counter Rush](#q2-the-ticket-counter-rush) | Moderate |
| 3 | Simulation | [The Ring of Lanterns](#q3-the-ring-of-lanterns) | Deep |
| 4 | Case work | [The Broken Triangle](#q4-the-broken-triangle) | Easy |
| 5 | Case work | [Neighbouring Plots](#q5-neighbouring-plots) | Moderate |
| 6 | Ad hoc | [The Last Break](#q6-the-last-break) | Easy |
| 7 | Ad hoc | [Distant Swaps](#q7-distant-swaps) | Moderate |
| 8 | Ad hoc | [The Honest Scale](#q8-the-honest-scale) | Deep |

## Simulation

### Q1. The Lazy Elevator

**Level:** Easy

An elevator starts at floor `s` with its doors closed. `n` passengers must be carried **in the given order**. For passenger `i` the elevator:

1. travels to floor `a[i]` (1 second per floor), then the doors open and close (3 seconds)
2. travels to floor `b[i]`, then the doors open and close (3 seconds)

After the `j`-th passenger has been delivered, if `j` is a multiple of `k` **and more passengers remain**, the elevator goes to floor 1 for cleaning. This costs the travel time plus 3 seconds for the doors, even if it is already at floor 1.

Print the total time after the last delivery and the total number of floors travelled.

**Input:** The first line has `n k s`. Each of the next `n` lines has `a b`.

**Output:** Two integers: the total time and the total floors travelled.

**Constraints:** `1 <= k <= n <= 100000`, `1 <= s, a, b <= 10^9`, `a != b`

**Sample input**

```
4 2 3
5 2
1 4
4 1
2 6
```

**Sample output**

```
50 23
```

**Note:** The first passenger takes 11 seconds (5 floors). The second takes 10 seconds (4 floors). The cleaning trip from floor 4 to floor 1 takes 6 seconds (3 floors). The last two passengers take 12 and 11 seconds. The total is 50 seconds and 23 floors.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

### Q2. The Ticket Counter Rush

**Level:** Moderate

A ticket hall has `m` counters. `n` customers arrive in the given order. Customer `i` arrives at time `a[i]`, needs `s[i]` minutes of service, and will wait at most `p[i]` minutes. The arrival times are non-decreasing.

Customers form one queue and are served in arrival order. A customer who reaches the front goes to any free counter. If the customer would have to wait **more than** `p[i]` minutes before service starts, the customer leaves at once and does not use a counter. A counter that finishes at time `t` is free at time `t`.

Print how many customers were served, their total waiting time, and the time when the last served customer finished (`0` if nobody was served).

**Input:** The first line has `n m`. Each of the next `n` lines has `a s p`.

**Output:** Three integers: served count, total waiting time, last finishing time.

**Constraints:** `1 <= m <= n <= 200000`, `0 <= a <= 10^9`, `1 <= s <= 10^4`, `0 <= p <= 10^9`

**Sample input**

```
7 2
0 5 2
1 4 1
2 3 3
3 6 2
4 2 1
8 1 0
8 4 0
```

**Sample output**

```
5 5 11
```

**Note:** Customers 5 and 7 leave, because their waits would be 4 and 1, which is more than their patience of 1 and 0. The other five wait 0, 0, 3, 2 and 0 minutes, and the last service ends at time 11.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

### Q3. The Ring of Lanterns

**Level:** Deep

`n` lanterns stand in a ring, each lit (`1`) or dark (`0`). Every second, all lanterns change at the same moment. A lantern becomes lit if **exactly one** of its two neighbours was lit in the previous second, and dark otherwise.

Print the state after `t` seconds and the number of lit lanterns. Simulating every second is impossible for `t` up to `10^18`.

Think about what one step does when it is repeated `2^j` times.

**Input:** Line 1: `n t`. Line 2: a string of `n` characters.

**Output:** Line 1: the final string. Line 2: the number of lit lanterns.

**Constraints:** `3 <= n <= 100000`, `0 <= t <= 10^18`

**Sample input**

```
9 6 000010000
```

**Sample output**

```
011000110
4
```

**Note:** Six seconds is 2 + 4. After 2 seconds each lantern depends on the lanterns two places away, and after 4 seconds on the lanterns four places away. The two phases are applied one after the other.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

## Case work

### Q4. The Broken Triangle

**Level:** Easy

Three sticks have lengths `a`, `b` and `c`. They must form a **non-degenerate** triangle, which means that each stick is strictly shorter than the sum of the other two. You may change **exactly one** stick to any positive integer length. Minimise the change `|new length - old length|`.

For each test, print the minimum change, the smallest index of a stick that achieves it, and the new length of that stick. If the sticks already form a triangle, print `0 1 a`.

**Input:** The first line has `q`. Each of the next `q` lines has `a b c`.

**Output:** One line per test: the change, the stick index (1 to 3), and the new length.

**Constraints:** `1 <= q <= 100000`, `1 <= a, b, c <= 10^9`

**Sample input**

```
5
3 4 5
1 2 9
10 3 4
7 7 14
2 20 3
```

**Sample output**

```
0 1 3
7 1 8
4 1 6
1 1 8
16 1 18
```

**Note:** The sticks 7, 7, 14 are degenerate. Changing the first stick to 8 costs 1. In the last test every stick costs 16, so the first one is chosen.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

### Q5. Neighbouring Plots

**Level:** Moderate

Two rectangular plots `A` and `B` are axis-parallel and closed, which means that the boundary belongs to the plot. Each is given by `x1 y1 x2 y2` with `x1 < x2` and `y1 < y2`.

Classify each pair with the **first** rule that applies:

1. `EQUAL`: the plots are identical
2. `INSIDE`: `A` lies completely within `B`, and the boundaries may touch
3. `CONTAINS`: `B` lies completely within `A`
4. `DISJOINT`: they have no common point
5. `CORNER`: they have exactly one common point
6. `EDGE`: they share a segment of positive length but no area
7. `OVERLAP`: they share a region of positive area

Also print the area of the common region (`0` when there is none).

**Input:** The first line has `q`. Each of the next `q` lines has the eight numbers `ax1 ay1 ax2 ay2 bx1 by1 bx2 by2`.

**Output:** One line per query: the category and the common area.

**Constraints:** `1 <= q <= 100000`, `0 <= coordinate <= 10^9`

**Sample input**

```
8
0 0 4 4 0 0 4 4
1 1 3 3 0 0 4 4
0 0 6 6 0 0 4 2
0 0 4 4 4 4 8 8
0 0 4 4 4 1 9 3
0 0 4 4 3 3 9 9
0 0 2 2 5 5 7 7
0 0 4 3 4 0 6 3
```

**Sample output**

```
EQUAL 16
INSIDE 4
CONTAINS 8
CORNER 0
EDGE 0
OVERLAP 1
DISJOINT 0
EDGE 0
```

**Note:** The fifth pair shares the segment x = 4, y from 1 to 3, so it is `EDGE`. The sixth pair shares the square from (3,3) to (4,4).

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

## Ad hoc

### Q6. The Last Break

**Level:** Easy

A chocolate bar has `n x m` squares. Two players move alternately. A move chooses **one** piece that is larger than a single square and breaks it along a grid line into two pieces. The player who cannot move loses.

For each query, decide who wins when both play perfectly. The bar is far too large to analyse move by move.

**Input:** The first line has `q`. Each of the next `q` lines has `n m`.

**Output:** For each query, `First` or `Second`.

**Constraints:** `1 <= q <= 100000`, `1 <= n, m <= 10^9`

**Sample input**

```
5
1 1
1 2
3 3
2 5
7 4
```

**Sample output**

```
Second
First
Second
First
First
```

**Note:** Every break increases the number of pieces by one. The game ends when there are `n x m` pieces, so exactly `n x m - 1` breaks are made, whatever the players do. Only the parity of that number matters.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

### Q7. Distant Swaps

**Level:** Moderate

A permutation of `1..n` is given. You may swap the elements at positions `i` and `j` only if `|i - j| >= k`, and you may do this any number of times. Decide whether the permutation can be sorted into increasing order.

Try to find which positions can never move.

**Input:** The first line has `t`. For each test, one line with `n k` and one line with the permutation.

**Output:** For each test, `YES` or `NO`.

**Constraints:** `1 <= t <= 1000`, `1 <= k <= n`, the sum of `n` is at most `200000`

**Sample input**

```
4
5 2
3 2 1 4 5
5 3
2 1 3 4 5
5 3
1 2 4 3 5
6 4
1 2 3 4 6 5
```

**Sample output**

```
YES
YES
NO
YES
```

**Note:** In the third test, `n = 5` and `k = 3`, so position 3 can never be swapped. It holds 4 instead of 3, so the answer is `NO`.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

### Q8. The Honest Scale

**Level:** Deep

A merchant owns one weight of every size `1, 2, 4, 8, ...`. To weigh a gold bar of mass `W` on a balance, the bar goes on the left pan and each weight is put on the left pan, on the right pan, or not used. The scale must balance exactly.

For each query, print the **smallest number of weights** that can balance `W`, and the number of different ways to place weights that reach this minimum. Two ways differ if some weight is on a different pan or is used in one way and not in the other.

**Input:** The first line has `q`. Each of the next `q` lines has `W`.

**Output:** For each query, two integers: the minimum number of weights and the number of ways.

**Constraints:** `1 <= q <= 20000`, `1 <= W <= 10^18`

**Sample input**

```
5
1
7
11
100
255
```

**Sample output**

```
1 1
2 1
3 3
3 2
2 1
```

**Note:** For W = 11 the three best ways are 8 + 2 + 1, 16 - 4 - 1 and 8 + 4 - 1. Each uses three weights, and no way uses two.

[Back to question list](#session-6-simulation-case-work-and-ad-hoc)

---

[Home](../README.md) | [Previous session](../session-05-rectangles-bitwise-challenges/README.md)
