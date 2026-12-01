[Home](../README.md) | [Previous session](../session-01-functions-recursion/README.md) | [Next session](../session-03-prefix-sums/README.md)

# Session 2: Complete Search and Backtracking

| # | Topic | Question | Level |
|---|---|---|---|
| 1 | Bitmask subsets | [The Peaceful Snack Box](#q1-the-peaceful-snack-box) | Easy |
| 2 | Bitmask subsets | [The Stubborn Light Panel](#q2-the-stubborn-light-panel) | Moderate |
| 3 | Bitmask subsets | [Mirror Flips](#q3-mirror-flips) | Deep |
| 4 | Recursive subsets | [Exact Change Receipts](#q4-exact-change-receipts) | Easy |
| 5 | Recursive subsets | [The Two Baskets and the Leftovers](#q5-the-two-baskets-and-the-leftovers) | Moderate |
| 6 | Recursive subsets | [The Overloaded Lift](#q6-the-overloaded-lift) | Deep |
| 7 | Recursive permutations | [Seating the Rivals](#q7-seating-the-rivals) | Easy |
| 8 | Recursive permutations | [Anagrams Without Echoes](#q8-anagrams-without-echoes) | Moderate |
| 9 | Recursive permutations | [The Operation Cards](#q9-the-operation-cards) | Deep |
| 10 | next_permutation | [The Next Lucky Ticket](#q10-the-next-lucky-ticket) | Easy |
| 11 | next_permutation | [The Courier With Promises](#q11-the-courier-with-promises) | Moderate |
| 12 | next_permutation | [How Far Is That Permutation?](#q12-how-far-is-that-permutation) | Deep |
| 13 | Backtracking | [The Restless Knight](#q13-the-restless-knight) | Easy |
| 14 | Backtracking | [The Square Neighbours Chain](#q14-the-square-neighbours-chain) | Moderate |
| 15 | Backtracking | [The Broken Number Trail](#q15-the-broken-number-trail) | Deep |

## Bitmask subsets

### Q1. The Peaceful Snack Box

**Level:** Easy

There are `n` snacks, each with a cost and a joy value. Some pairs clash and cannot be packed together. Consider every **non-empty** box with total cost at most `B` and no clashing pair. Use **bitmask enumeration**.

**Input:** Line 1: `n m B`. Next `n` lines: `cost joy`. Next `m` lines: a clashing pair `a b`.

**Output:** The number of valid boxes and the maximum joy among them (`0 0` if none).

**Constraints:** `1 <= n <= 18`, `0 <= m <= n(n-1)/2`, `1 <= cost, joy, B <= 10^9`

**Sample input**

```
4 1 10
4 7
3 4
5 8
6 9
1 3
```

**Sample output**

```
8 16
```

**Note:** The best box holds snacks 1 and 4: cost 10, joy 16.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q2. The Stubborn Light Panel

**Level:** Moderate

A panel has `m` lamps and `n` switches. Pressing a switch toggles a fixed set of lamps. Pressing the same switch twice is pointless. Find the minimum number of switches needed to turn **all** lamps on, and how many different switch sets achieve it.

**Input:** Line 1: `n m`. Next `n` lines: `k` followed by the `k` lamps toggled by that switch. Last line: a string of `m` characters giving the initial state (`1` = on).

**Output:** The minimum count and the number of such sets, or `-1` if impossible.

**Constraints:** `1 <= n <= 20`, `1 <= m <= 30`

**Sample input**

```
4 3
2 1 2
2 2 3
1 1
1 3
010
```

**Sample output**

```
2 2
```

**Note:** Lamps 1 and 3 must be toggled. Switches {1,2} or switches {3,4} do this.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q3. Mirror Flips

**Level:** Deep

You have an `R x C` grid of integers. You may negate any whole rows and any whole columns, each as you like. Maximise the sum of all cells.

Trying every row and column choice together is too slow. Decide what to enumerate and what can be decided greedily.

**Input:** Line 1: `R C`. Next `R` lines: the grid.

**Output:** The maximum sum.

**Constraints:** `1 <= R <= 16`, `1 <= C <= 200`, `|value| <= 10^9`

**Sample input**

```
3 3
-1 -2 3
-4 5 -6
7 -8 -9
```

**Sample output**

```
29
```

**Note:** Once the rows are fixed, each column contributes the absolute value of its sum.

[Back to question list](#session-2-complete-search-and-backtracking)

## Recursive subsets

### Q4. Exact Change Receipts

**Level:** Easy

A shop has `n` coupons. List every set of coupons whose values add up to exactly `T`, using **recursion**.

**Input:** Line 1: `n T`. Line 2: `n` values.

**Output:** The number of sets, then each set as increasing 1-based indices, one per line, in lexicographic order of the index lists.

**Constraints:** `1 <= n <= 15`, `1 <= value, T <= 10^9`

**Sample input**

```
5 10
3 7 2 5 5
```

**Sample output**

```
4
1 2
1 3 4
1 3 5
4 5
```

**Note:** Coupons with equal values but different positions give different sets.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q5. The Two Baskets and the Leftovers

**Level:** Moderate

Each of `n` fruits goes into the left basket, the right basket, or stays on the table. A division is **balanced** if both baskets have the same non-zero total weight. Left and right are different, so swapping the baskets counts as another way.

**Input:** Line 1: `n`. Line 2: `n` weights.

**Output:** The number of balanced divisions and the largest basket total among them (`0 0` if none).

**Constraints:** `1 <= n <= 13`, `1 <= weight <= 10^9`

**Sample input**

```
4
1 2 3 4
```

**Sample output**

```
6 5
```

**Note:** Examples: {3} and {1,2} with total 3, and {1,4} and {2,3} with total 5. Counting both sides gives 6 ways.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q6. The Overloaded Lift

**Level:** Deep

A lift can carry at most `L` kilograms. From `n` parcels, choose some to make the total as large as possible without exceeding `L`.

`2^36` subsets are too many. Split the parcels into two halves, generate each half recursively, and combine them.

**Input:** Line 1: `n L`. Line 2: `n` weights.

**Output:** The best total.

**Constraints:** `1 <= n <= 36`, `0 <= L <= 10^18`, `1 <= weight <= 10^12`

**Sample input**

```
5 100
45 34 4 12 70
```

**Sample output**

```
95
```

**Note:** 45 + 34 + 4 + 12 = 95 is the best total not above 100.

[Back to question list](#session-2-complete-search-and-backtracking)

## Recursive permutations

### Q7. Seating the Rivals

**Level:** Easy

Seat students `1..n` in a row. Some pairs are rivals and must not sit next to each other. Count the valid rows and print the lexicographically smallest one. Generate permutations **recursively** and reject bad choices early.

**Input:** Line 1: `n m`. Next `m` lines: a rival pair.

**Output:** The count. If it is not zero, also print the smallest valid row.

**Constraints:** `1 <= n <= 9`

**Sample input**

```
4 2
1 2
3 4
```

**Sample output**

```
8
1 3 2 4
```

**Note:** Students 1 and 2 are rivals, as are 3 and 4. The smallest valid row is `1 3 2 4`.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q8. Anagrams Without Echoes

**Level:** Moderate

Given a word, consider all **distinct** rearrangements in which no two equal letters are adjacent. Count them and print the `k`-th one in dictionary order. Do not generate duplicates and filter them afterwards.

**Input:** One line with the word and `k`.

**Output:** The count, then the `k`-th word or `NONE`.

**Constraints:** Word length at most `10`, lowercase letters, `1 <= k <= 10^7`

**Sample input**

```
aabbc 3
```

**Sample output**

```
12
abcab
```

**Note:** The first three in dictionary order are `ababc`, `abacb`, `abcab`.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q9. The Operation Cards

**Level:** Deep

You start with value `v` and hold `n` cards such as `+ 5`, `- 3`, `* 2` or `/ 4`. Every card must be used exactly once, in an order you choose. Division rounds down. The running value must **never become negative**.

Find the largest final value and the number of card orders that reach it. Cards are distinct even if they look the same.

**Input:** Line 1: `n v`. Next `n` lines: an operator and a number.

**Output:** The best value and the number of orders, or `IMPOSSIBLE`.

**Constraints:** `1 <= n <= 9`, `0 <= v <= 100`, `1 <= card number <= 50`

**Sample input**

```
4 2
- 5
* 3
+ 4
/ 2
```

**Sample output**

```
10 1
```

**Note:** Only one order of the four cards ends at 10, and no order ends higher.

[Back to question list](#session-2-complete-search-and-backtracking)

## next_permutation

### Q10. The Next Lucky Ticket

**Level:** Easy

A ticket number is a string of digits. Rearranging its digits gives other tickets. Find the `k`-th **distinct** ticket that is greater than the current one in dictionary order. Use `next_permutation`.

**Input:** One line with the ticket and `k`.

**Output:** The ticket, or `NONE` if there are fewer than `k`.

**Constraints:** Ticket length at most `100`, `1 <= k <= 10000`

**Sample input**

```
1232 3
```

**Sample output**

```
2132
```

**Note:** After `1232` come `1322`, `2123`, `2132`.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q11. The Courier With Promises

**Level:** Moderate

A courier starts at the depot `0`, visits each of the places `1..n-1` exactly once and returns to the depot. Some promises have the form "visit `a` before `b`". Travel costs may differ by direction. Find the cheapest valid route with `next_permutation`.

**Input:** Line 1: `n m`. Next `n` lines: the cost matrix. Next `m` lines: `a b`.

**Output:** The minimum cost, or `-1` if the promises cannot all be kept.

**Constraints:** `2 <= n <= 9`, `0 <= m <= 20`, `1 <= a, b < n`, `a != b`, `0 <= cost <= 10^9`

**Sample input**

```
4 1
0 2 9 4
3 0 4 8
5 6 0 1
7 3 2 0
3 1
```

**Sample output**

```
15
```

**Note:** Place 3 must be visited before place 1.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q12. How Far Is That Permutation?

**Level:** Deep

You are given two permutations `A` and `B` of `1..n`. How many times must `next_permutation` be applied to `A` to obtain `B`? If `B` comes earlier than `A`, print the negative of the number of steps from `B` to `A`.

Simulating the steps is impossible for `n = 20`. Think about the position of each permutation in sorted order.

**Input:** Line 1: `n`. Line 2: `A`. Line 3: `B`.

**Output:** The signed number of steps.

**Constraints:** `1 <= n <= 20`

**Sample input**

```
4
2 1 4 3
3 2 1 4
```

**Sample output**

```
7
```

**Note:** Counting from 0 in sorted order, `2143` is at position 7 and `3214` is at position 14.

[Back to question list](#session-2-complete-search-and-backtracking)

## Backtracking

### Q13. The Restless Knight

**Level:** Easy

A knight starts at `S` on a small board. Count the different paths of **exactly** `k` moves that never visit a square twice and never land on a blocked square `#`. Use backtracking and remember to undo each move.

**Input:** Line 1: `R C k`. Next `R` lines: the board.

**Output:** The number of paths.

**Constraints:** `1 <= R, C <= 5`, `0 <= k <= 12`

**Sample input**

```
3 4 3
S...
..#.
....
```

**Sample output**

```
3
```

**Note:** There are 3 such paths of 3 moves on this board.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q14. The Square Neighbours Chain

**Level:** Moderate

Arrange the numbers `1..n` in a line so that every two neighbours add up to a perfect square. Print the lexicographically smallest arrangement.

**Input:** One line with `n`.

**Output:** The arrangement, or `NONE`.

**Constraints:** `1 <= n <= 25`

**Sample input**

```
15
```

**Sample output**

```
8 1 15 10 6 3 13 12 4 5 11 14 2 7 9
```

**Note:** For example, 8 + 1 = 9, 1 + 15 = 16 and 15 + 10 = 25.

[Back to question list](#session-2-complete-search-and-backtracking)

### Q15. The Broken Number Trail

**Level:** Deep

A grid has some blocked cells `#`. All `K` open cells must be filled with `1..K` so that consecutive numbers are in cells sharing a side. Some numbers are already written. Count the number of valid completions.

Good pruning matters: think about what a pre-written number forbids.

**Input:** Line 1: `R C`. Next `R` lines: `C` tokens, each `#`, `.` or a number.

**Output:** The number of completions.

**Constraints:** `1 <= R, C <= 5`, at least one open cell, given numbers are distinct and within `1..K`

**Sample input**

```
3 3
1 . .
. . .
. . 9
```

**Sample output**

```
2
```

**Note:** With 1 and 9 in opposite corners, only the two snake-shaped trails work.

[Back to question list](#session-2-complete-search-and-backtracking)

---

[Home](../README.md) | [Previous session](../session-01-functions-recursion/README.md) | [Next session](../session-03-prefix-sums/README.md)
