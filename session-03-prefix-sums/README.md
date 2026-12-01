[Home](../README.md) | [Previous session](../session-02-complete-search/README.md) | [Next session](../session-04-graphs/README.md)

# Session 3: Prefix Sums

| # | Topic | Question | Level |
|---|---|---|---|
| 1 | 1D prefix sums | [Mountain Peaks in a Window](#q1-mountain-peaks-in-a-window) | Easy |
| 2 | 1D prefix sums | [The Fair Inheritance Cut](#q2-the-fair-inheritance-cut) | Moderate |
| 3 | 1D prefix sums | [The Circular Fuel Run](#q3-the-circular-fuel-run) | Deep |
| 4 | 2D prefix sums | [The Uneven Chessboard](#q4-the-uneven-chessboard) | Easy |
| 5 | 2D prefix sums | [The Largest Quiet Park](#q5-the-largest-quiet-park) | Moderate |
| 6 | 2D prefix sums | [Rectangles With an Exact Balance](#q6-rectangles-with-an-exact-balance) | Deep |
| 7 | Difference arrays and prefix maps | [The Lantern Festival](#q7-the-lantern-festival) | Easy |
| 8 | Difference arrays and prefix maps | [Even Teams, Divisible Score](#q8-even-teams-divisible-score) | Moderate |
| 9 | Difference arrays and prefix maps | [The Growing Staircase Rain](#q9-the-growing-staircase-rain) | Deep |

## 1D prefix sums

### Q1. Mountain Peaks in a Window

**Level:** Easy

Heights are recorded along a road. A **peak inside the window** `[l, r]` is a position strictly between `l` and `r` that is higher than both neighbours. Answer many window queries.

**Input:** Line 1: `n q`. Line 2: heights. Next `q` lines: `l r`.

**Output:** The peak count for each query.

**Constraints:** `1 <= n, q <= 200000`, `1 <= height <= 10^9`

**Sample input**

```
8 3
1 5 2 2 7 3 9 4
1 8
2 5
4 7
```

**Sample output**

```
3
0
1
```

**Note:** The peaks are at positions 2, 5 and 7. For `[4, 7]`, position 7 is an end of the window, so only position 5 counts.

[Back to question list](#session-3-prefix-sums)

### Q2. The Fair Inheritance Cut

**Level:** Moderate

Land plots in a row have positive values. For each query, decide whether plots `[l, r]` can be cut into a left part and a right part, both non-empty, with equal total value.

**Input:** Line 1: `n q`. Line 2: values. Next `q` lines: `l r`.

**Output:** For each query, the index of the last plot of the left part, or `-1`.

**Constraints:** `1 <= n, q <= 200000`, `1 <= value <= 10^9`

**Sample input**

```
6 3
2 3 5 4 4 2
1 3
4 6
1 6
```

**Sample output**

```
2
-1
3
```

**Note:** In `[1, 3]`, plots 1 and 2 total 5, equal to plot 3.

[Back to question list](#session-3-prefix-sums)

### Q3. The Circular Fuel Run

**Level:** Deep

A circular route has `n` stations. Passing station `i` changes your fuel by `a[i]` (positive or negative). You start with an empty tank at some station and drive one full lap clockwise. A start is **safe** if the fuel never drops below zero. Count the safe starts and find the smallest one.

Aim for `O(n)` using prefix sums and their minimums.

**Input:** Line 1: `n`. Line 2: `a`.

**Output:** The number of safe starts and the smallest safe index (`-1` if none).

**Constraints:** `1 <= n <= 200000`, `|a[i]| <= 10^9`

**Sample input**

```
5
-2 3 -1 -2 4
```

**Sample output**

```
2 2
```

**Note:** Starting at station 2 or station 5 keeps the tank non-negative for the whole lap.

[Back to question list](#session-3-prefix-sums)

## 2D prefix sums

### Q4. The Uneven Chessboard

**Level:** Easy

Each cell of a board holds some coins. Cell `(i, j)` is black if `i + j` is even and white otherwise. For each query rectangle, print (coins on black cells) minus (coins on white cells).

**Input:** Line 1: `n m q`. Next `n` lines: the board. Next `q` lines: `r1 c1 r2 c2`.

**Output:** One difference per query.

**Constraints:** `1 <= n, m <= 1000`, `1 <= q <= 200000`, `0 <= coins <= 10^9`

**Sample input**

```
3 3 3
5 1 4
2 8 3
6 7 9
1 1 3 3
1 2 2 3
2 2 2 2
```

**Sample output**

```
19
8
8
```

**Note:** For the whole board: black cells total 32, white cells total 13.

[Back to question list](#session-3-prefix-sums)

### Q5. The Largest Quiet Park

**Level:** Moderate

A map has trees `T` and empty cells `.`. Find the side length of the largest square containing **at most** `K` trees, and how many squares of that side length qualify.

**Input:** Line 1: `n m K`. Next `n` lines: the map.

**Output:** The side length and the count, or `0 0` if no square qualifies.

**Constraints:** `1 <= n, m <= 1000`, `0 <= K <= 10^6`

**Sample input**

```
4 5 1
..T..
.....
T...T
..T..
```

**Sample output**

```
3 2
```

**Note:** The best side is 3 with at most one tree, and two such squares exist.

[Back to question list](#session-3-prefix-sums)

### Q6. Rectangles With an Exact Balance

**Level:** Deep

Count the sub-rectangles of an integer grid whose sum is exactly `X`. Checking all four borders is too slow. Fix two borders and turn the rest into a one-dimensional problem with a map.

**Input:** Line 1: `R C X`. Next `R` lines: the grid.

**Output:** The number of sub-rectangles.

**Constraints:** `1 <= R <= 60`, `1 <= C <= 1000`, `|value|, |X| <= 10^9`

**Sample input**

```
2 3 3
1 2 1
2 -2 3
```

**Sample output**

```
6
```

**Note:** Six different rectangles in this grid have sum 3.

[Back to question list](#session-3-prefix-sums)

## Difference arrays and prefix maps

### Q7. The Lantern Festival

**Level:** Easy

A street has `n` posts without lanterns. Each of `q` groups hangs `x` lanterns on **every** post from `l` to `r`. Use a difference array.

**Input:** Line 1: `n q`. Next `q` lines: `l r x`.

**Output:** The largest number of lanterns on a post, how many posts have it, and the first such post.

**Constraints:** `1 <= n <= 10^6`, `1 <= q <= 200000`, `1 <= x <= 10^9`

**Sample input**

```
8 3
1 5 4
4 8 3
2 6 2
```

**Sample output**

```
9 2 4
```

**Note:** The final counts are `4 6 6 9 9 5 3 3`.

[Back to question list](#session-3-prefix-sums)

### Q8. Even Teams, Divisible Score

**Level:** Moderate

Count the contiguous segments that have **even length** and a sum divisible by `K`. Values may be negative.

**Input:** Line 1: `n K`. Line 2: the values.

**Output:** The number of segments.

**Constraints:** `1 <= n <= 200000`, `1 <= K <= 10^9`, `|value| <= 10^9`

**Sample input**

```
6 5
2 3 4 1 -5 5
```

**Sample output**

```
6
```

**Note:** Two prefixes form a valid segment only if their remainders match and their lengths have the same parity.

[Back to question list](#session-3-prefix-sums)

### Q9. The Growing Staircase Rain

**Level:** Deep

All `n` fields start dry. A cloud covering `[l, r]` gives 1 unit of water to field `l`, 2 units to field `l+1`, and so on up to `r - l + 1` units to field `r`. Print the final water in every field after `q` clouds.

An ordinary difference array is not enough. What happens if you take differences twice?

**Input:** Line 1: `n q`. Next `q` lines: `l r`.

**Output:** `n` numbers.

**Constraints:** `1 <= n, q <= 200000`

**Sample input**

```
6 2
2 5
4 6
```

**Sample output**

```
0 1 2 4 6 3
```

**Note:** Cloud `[2, 5]` adds `0 1 2 3 4 0` and cloud `[4, 6]` adds `0 0 0 1 2 3`.

[Back to question list](#session-3-prefix-sums)

---

[Home](../README.md) | [Previous session](../session-02-complete-search/README.md) | [Next session](../session-04-graphs/README.md)
