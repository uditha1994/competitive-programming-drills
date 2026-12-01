[Home](../README.md) | [Next session](../session-02-complete-search/README.md)

# Session 1: Functions, Recursion, Lambdas and Templates

| # | Topic | Question | Level |
|---|---|---|---|
| 1 | Functions and references | [The Honest Swap Machine](#q1-the-honest-swap-machine) | Easy |
| 2 | Functions and references | [The Alchemy Tube](#q2-the-alchemy-tube) | Moderate |
| 3 | Functions and references | [The Ledger With a Time Machine](#q3-the-ledger-with-a-time-machine) | Deep |
| 4 | Recursion | [The Temple Drum Pattern](#q4-the-temple-drum-pattern) | Easy |
| 5 | Recursion | [The Endless Chocolate Split](#q5-the-endless-chocolate-split) | Moderate |
| 6 | Recursion | [Reading the Compressed Mural](#q6-reading-the-compressed-mural) | Deep |
| 7 | Lambda and recursive lambda | [The Locker Parade](#q7-the-locker-parade) | Easy |
| 8 | Lambda and recursive lambda | [The Nested Signal](#q8-the-nested-signal) | Moderate |
| 9 | Lambda and recursive lambda | [Amal and Nimal: Digit Duel](#q9-amal-and-nimal-digit-duel) | Deep |
| 10 | Templates | [One Champion, Many Types](#q10-one-champion-many-types) | Easy |
| 11 | Templates | [The Patient Trader](#q11-the-patient-trader) | Moderate |
| 12 | Templates | [One Power Function, Two Worlds](#q12-one-power-function-two-worlds) | Deep |

## Functions and references

### Q1. The Honest Swap Machine

**Level:** Easy

A machine has three registers `A`, `B` and `C`. One operation takes two register names `x` and `y` and runs these two steps **in order**:

1. `x = (x + y) mod 1000000007`
2. `y = (x - y) mod 1000000007` (keep the result non-negative)

Implement the operation as a single function that receives both registers **by reference**. The two names may refer to the same register. Print the registers after all operations.

**Input:** The first line has `A B C`. The second line has `q`. Each of the next `q` lines has two letters `x y`.

**Output:** The final values of `A B C`.

**Constraints:** `0 <= A, B, C < 1000000007`, `1 <= q <= 100000`

**Sample input**

```
3 5 7
3
A B
C C
B A
```

**Sample output**

```
3 11 0
```

**Note:** `A B` gives A=8, B=3. `C C` uses one variable twice: it becomes 14, then 14 - 14 = 0. `B A` gives B=11, A=3.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q2. The Alchemy Tube

**Level:** Moderate

Potions are dropped into a narrow tube one at a time. Each potion has a level. Whenever the top two potions have the **same** level `L`, they fuse into one potion of level `L + 1`. This may trigger further fusions (a chain reaction).

Write a function that receives the tube by reference, drops one potion into it, and **returns** the number of fusions that drop caused.

**Input:** The first line has `n`. The second line has `n` potion levels in drop order.

**Output:** Line 1: number of potions left. Line 2: their levels from bottom to top. Line 3: the longest chain (number of fusions) and the 1-based index of the first drop that caused it. If no fusion ever happens, print `0 0`.

**Constraints:** `1 <= n <= 200000`, `1 <= level <= 10^9`

**Sample input**

```
7
3 2 1 1 5 4 4
```

**Sample output**

```
2
4 6
3 4
```

**Note:** The 4th drop (level 1) fuses three times and leaves a single potion of level 4. Later drops cause only a chain of length 2.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q3. The Ledger With a Time Machine

**Level:** Deep

An array of `n` accounts starts with all zeros. Process `q` commands:

- `ADD i x`: add `x` to account `i`
- `SWAP i j`: exchange accounts `i` and `j`
- `COPY i j`: set account `i` to the value of account `j`
- `UNDO k`: cancel the latest `k` commands that are still active. If fewer exist, cancel all of them. `UNDO` itself can never be undone.

After **every** command, print the total of all accounts. Recomputing the total from scratch is too slow.

**Input:** The first line has `n q`. Then `q` commands.

**Output:** `q` lines, the total after each command.

**Constraints:** `1 <= n, q <= 200000`, `-10^6 <= x <= 10^6`. The values always fit in a signed 64-bit integer.

**Sample input**

```
3 6
ADD 1 5
ADD 2 3
COPY 3 1
SWAP 2 3
UNDO 2
UNDO 5
```

**Sample output**

```
5
8
13
13
8
0
```

**Note:** `UNDO 2` cancels the `SWAP` and the `COPY`. `UNDO 5` then cancels everything that remains.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

## Recursion

### Q4. The Temple Drum Pattern

**Level:** Easy

A drum pattern grows by a fixed rule. `S(0) = "D"` and `S(k) = S(k-1) + "T" + flip(S(k-1))`, where `flip` changes every `D` to `K` and every `K` to `D`, and leaves `T` unchanged.

Find the `p`-th character (1-based) of `S(k)` **without building the string**.

**Input:** The first line has `q`. Each of the next `q` lines has `k p`.

**Output:** One character per query.

**Constraints:** `1 <= q <= 10000`, `0 <= k <= 60`, `1 <= p <= length of S(k)`

**Sample input**

```
4
0 1
2 3
2 5
3 13
```

**Sample output**

```
D
K
K
D
```

**Note:** `S(1) = DTK` and `S(2) = DTKTKTD`.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q5. The Endless Chocolate Split

**Level:** Moderate

A chocolate bar has `n` squares. Any bar with more than `k` squares is broken into two bars of sizes `floor(s/2)` and `ceil(s/2)`. This repeats until every bar has at most `k` squares. How many bars are there at the end?

Plain recursion is too slow for large `n`. Study which sizes actually appear at each depth.

**Input:** One line with `n k`.

**Output:** The number of final bars.

**Constraints:** `1 <= k <= n <= 10^18`

**Sample input**

```
10 3
```

**Sample output**

```
4
```

**Note:** 10 splits into 5 and 5. Each 5 splits into 2 and 3, giving 4 bars.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q6. Reading the Compressed Mural

**Level:** Deep

A square mural of side `2^k` is black (`1`) and white (`0`). It is stored as a string:

- `0` or `1`: the whole current square has that colour
- `*`: the square is cut into four quadrants, described next in the order top-left, top-right, bottom-left, bottom-right

First print the total number of black cells. Then answer `q` queries for the colour of cell `(r, c)`. The mural is far too large to draw.

**Input:** Line 1: `k`. Line 2: the string. Line 3: `q`. Then `q` lines with `r c`.

**Output:** The black cell count, then one colour per query.

**Constraints:** `0 <= k <= 30`, string length at most `100000`, `1 <= q <= 100000`. The string is valid and never splits a 1x1 square.

**Sample input**

```
2
*10*01100
3
1 1
3 2
4 4
```

**Sample output**

```
6
1
1
0
```

**Note:** The top-left quadrant is black (4 cells). The bottom-left quadrant is split and has 2 black cells. Total: 6.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

## Lambda and recursive lambda

### Q7. The Locker Parade

**Level:** Easy

Students stand in a line, each holding a distinct number. Rearrange them using `sort` with a **lambda** comparator:

1. smaller sum of digits first
2. on a tie, smaller reversed number first (the reverse of `120` is `21`)
3. on a further tie, smaller number first

Then count how many students are standing in the same position as before.

**Input:** Line 1: `n`. Line 2: `n` numbers.

**Output:** Line 1: the new order. Line 2: the count of unmoved students.

**Constraints:** `1 <= n <= 100000`, `1 <= value <= 10^12`, all values distinct

**Sample input**

```
6
21 3 30 12 100 45
```

**Sample output**

```
100 3 30 21 12 45
3
```

**Note:** 100 has digit sum 1. The numbers 3, 30, 21, 12 all have digit sum 3 and are ordered by their reversed values 3, 3, 12, 21.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q8. The Nested Signal

**Level:** Moderate

A signal is either a single digit or an operator applied to one or more signals, written `X(e1,e2,...)`:

- `S`: sum of the values
- `M`: maximum of the values
- `A`: alternating sum `e1 - e2 + e3 - ...`

Evaluate the signal using a **recursive lambda** declared inside `main` (no separate named function). Also report the deepest operator nesting level.

**Input:** One line with the expression, without spaces.

**Output:** The value and the maximum depth. A single digit has depth 0.

**Constraints:** Length at most `100000`, nesting depth at most `5000`.

**Sample input**

```
S(4,M(2,A(9,3,1),5),A(1,8))
```

**Sample output**

```
4 3
```

**Note:** The inner `A(9,3,1)` is 7, so `M` gives 7. `A(1,8)` is -7. The sum is 4 + 7 - 7 = 4.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q9. Amal and Nimal: Digit Duel

**Level:** Deep

A pile has `n` stones. Amal moves first, then players alternate. In one move, a player may either:

- remove `d` stones, where `d` is a **non-zero digit** of the current pile size, or
- halve the pile, if its size is even and greater than 0.

The player who cannot move loses. Both play perfectly. Use a recursive lambda with memoisation.

**Input:** Line 1: `q`. Each of the next `q` lines has `n`.

**Output:** For each query, `Nimal` if Nimal wins. Otherwise `Amal x`, where `x` is the **smallest** pile Amal can leave after a winning first move.

**Constraints:** `1 <= q <= 100000`, `1 <= n <= 100000`

**Sample input**

```
4
2
10
11
21
```

**Sample output**

```
Amal 0
Nimal
Amal 10
Nimal
```

**Note:** From 10, Amal can only reach 9 or 5, and Nimal can empty either one. From 11, leaving 10 is the winning move.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

## Templates

### Q10. One Champion, Many Types

**Level:** Easy

Write **one** template function that returns the second largest **distinct** value in a vector. Use it for integers, words and pairs (pairs are compared by first value, then second).

**Input:** Line 1: `t`. Each test starts with a type letter and `n`, followed by `n` items: `I` integers, `S` lowercase words, `P` pairs of integers.

**Output:** For each test, the second largest distinct item, or `NONE`.

**Constraints:** `1 <= t <= 100`, `1 <= n <= 1000`

**Sample input**

```
4
I 5
4 9 9 2 4
S 4
kandy galle kandy jaffna
P 3
2 5
2 7
1 9
I 3
6 6 6
```

**Sample output**

```
4
jaffna
2 5
NONE
```

**Note:** Duplicates count once, so `4 9 9 2 4` has second largest 4. For words, dictionary order is used.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q11. The Patient Trader

**Level:** Moderate

Gem prices are given for `n` days. You buy on day `i` and sell on day `j`, but must hold for at least `d` days (`j - i >= d`). Find the maximum value of `price[j] - price[i]`. It may be negative.

Write your own `ckmin` and `ckmax` template helpers and solve it in one pass.

**Input:** Line 1: `n d`. Line 2: `n` prices.

**Output:** Line 1: the maximum profit. Line 2: `i j`. If several pairs are optimal, choose the smallest `j`, then the smallest `i`.

**Constraints:** `1 <= d < n <= 200000`, `0 <= price <= 10^12`

**Sample input**

```
7 3
8 2 9 3 7 1 6
```

**Sample output**

```
5
2 5
```

**Note:** Buying at price 2 (day 2) and selling at price 7 (day 5) gives 5.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

### Q12. One Power Function, Two Worlds

**Level:** Deep

Fast exponentiation works for anything that can be combined associatively. Write **one** template `power` function and use it to solve both parts:

1. Compute `x^k mod m`.
2. A shuffle moves the card at position `i` to position `p[i]`. The deck starts as `1 2 ... n` from position 1. Find the deck after `s` shuffles.

**Input:** Line 1: `x k m`. Line 2: `n s`. Line 3: `p[1] ... p[n]`.

**Output:** Line 1: the result of part 1. Line 2: the deck from position 1 to `n`.

**Constraints:** `0 <= x <= 10^18`, `0 <= k, s <= 10^18`, `1 <= m <= 10^9+7`, `1 <= n <= 100000`

**Sample input**

```
3 13 1000
5 8
2 3 1 5 4
```

**Sample output**

```
323
2 3 1 4 5
```

**Note:** `3^13 mod 1000 = 323`. Positions 1, 2, 3 form a cycle of length 3 and positions 4, 5 a cycle of length 2.

[Back to question list](#session-1-functions-recursion-lambdas-and-templates)

---

[Home](../README.md) | [Next session](../session-02-complete-search/README.md)
