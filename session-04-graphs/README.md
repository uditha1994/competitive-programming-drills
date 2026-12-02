[Home](../README.md) | [Previous session](../session-03-prefix-sums/README.md) | [Next session](../session-05-rectangles-bitwise-challenges/README.md)

# Session 4: Graphs and Flood Fill

| # | Topic | Question | Level |
|---|---|---|---|
| 1 | Graph basics | [The Shy Student Paradox](#q1-the-shy-student-paradox) | Easy |
| 2 | Graph basics | [People You May Know](#q2-people-you-may-know) | Moderate |
| 3 | Graph basics | [Peeling the Loners](#q3-peeling-the-loners) | Deep |
| 4 | DFS traversal | [Islands of Friendship](#q4-islands-of-friendship) | Easy |
| 5 | DFS traversal | [The Rival Houses](#q5-the-rival-houses) | Moderate |
| 6 | DFS traversal | [The Fairest Border](#q6-the-fairest-border) | Deep |
| 7 | BFS | [The Fairest Cafe](#q7-the-fairest-cafe) | Easy |
| 8 | BFS | [The Moody Elevator](#q8-the-moody-elevator) | Moderate |
| 9 | BFS | [Red, Blue, Red, Blue](#q9-red-blue-red-blue) | Deep |
| 10 | Flood fill | [The Wildlife Reserves](#q10-the-wildlife-reserves) | Easy |
| 11 | Flood fill | [Break One Wall](#q11-break-one-wall) | Moderate |
| 12 | Flood fill | [The Year the Island Splits](#q12-the-year-the-island-splits) | Deep |

## Graph basics

### Q1. The Shy Student Paradox

**Level:** Easy

A student is **shy** if they have at least one friend and their number of friends is strictly less than the average number of friends of their friends. Count the shy students. Do not use floating point.

**Input:** Line 1: `n m`. Next `m` lines: a friendship `u v`.

**Output:** The number of shy students.

**Constraints:** `1 <= n, m <= 200000`, no duplicate edges or self-loops

**Sample input**

```
6 5
1 2
1 3
1 4
4 5
2 3
```

**Sample output**

```
3
```

**Note:** Students 2, 3 and 5 are shy. Student 6 has no friends.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q2. People You May Know

**Level:** Moderate

For student `x`, suggest people who are not `x`, not already friends with `x`, and share at least one mutual friend. Rank them by number of mutual friends (more first), then by smaller number.

**Input:** Line 1: `n m`. Next `m` lines: friendships. Last line: `x`.

**Output:** Up to 3 lines with the person and the mutual friend count, or `NONE`.

**Constraints:** `1 <= n, m <= 200000`, no duplicate edges or self-loops

**Sample input**

```
7 8
1 2
1 3
1 4
2 5
3 5
4 6
3 6
6 7
1
```

**Sample output**

```
5 2
6 2
```

**Note:** Persons 5 and 6 each share two friends with person 1.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q3. Peeling the Loners

**Level:** Deep

In a club, any member with fewer than `k` friends **still in the club** leaves. This may cause others to leave. After it stops, how many members remain, how many friend groups do they form, and how big is each group?

**Input:** Line 1: `n m k`. Next `m` lines: friendships.

**Output:** Line 1: remaining members and number of groups. Line 2: group sizes from largest to smallest (omit if no one remains).

**Constraints:** `1 <= n <= 200000`, `0 <= m <= 200000`, `1 <= k <= n`, no duplicate edges or self-loops

**Sample input**

```
9 10 2
1 2
2 3
3 1
3 4
4 5
6 7
7 8
8 9
9 6
6 8
```

**Sample output**

```
7 2
4 3
```

**Note:** With k = 2, member 5 leaves first, then member 4. Groups {6,7,8,9} and {1,2,3} remain.

[Back to question list](#session-4-graphs-and-flood-fill)

## DFS traversal

### Q4. Islands of Friendship

**Level:** Easy

Villages are joined by two-way roads. Using **DFS**, find the connected groups. Also find the fewest new roads needed to connect everything, and the number of village pairs that currently cannot reach each other.

**Input:** Line 1: `n m`. Next `m` lines: roads.

**Output:** Line 1: number of groups. Line 2: sizes from largest to smallest. Line 3: roads needed and unreachable pairs.

**Constraints:** `1 <= n <= 100000`, `0 <= m <= 200000`

**Sample input**

```
8 4
1 2
2 3
4 5
6 7
```

**Sample output**

```
4
3 2 2 1
3 23
```

**Note:** With sizes 3, 2, 2, 1 there are 23 unreachable pairs.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q5. The Rival Houses

**Level:** Moderate

Split all students into house A and house B so that no two **rivals** share a house. Among valid splits, make house A as large as possible. Each separate rivalry group can be oriented independently.

**Input:** Line 1: `n m`. Next `m` lines: rival pairs.

**Output:** The largest size of house A, or `IMPOSSIBLE`.

**Constraints:** `1 <= n <= 100000`, `0 <= m <= 200000`

**Sample input**

```
7 5
1 2
1 3
1 4
5 6
6 7
```

**Sample output**

```
5
```

**Note:** Take the 3 leaves from the first group and 2 students from the second.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q6. The Fairest Border

**Level:** Deep

A kingdom has `n` towns joined by `n - 1` roads as a tree. Each town has a population. Remove exactly one road so the populations of the two resulting parts are as close as possible. Use one DFS with a `parent` argument.

**Input:** Line 1: `n`. Line 2: populations. Next `n - 1` lines: roads, numbered from 1 in input order.

**Output:** The minimum difference and the road number (smallest if tied).

**Constraints:** `2 <= n <= 100000`, `1 <= population <= 10^9`

**Sample input**

```
6
4 2 7 3 5 1
1 2
1 3
2 4
3 5
3 6
```

**Sample output**

```
4 2
```

**Note:** Removing road 2 leaves populations 13 and 9.

[Back to question list](#session-4-graphs-and-flood-fill)

## BFS

### Q7. The Fairest Cafe

**Level:** Easy

Two friends live at nodes `a` and `b`. Choose a meeting node reachable by both that minimises the **longer** of their two shortest distances. Use BFS.

**Input:** Line 1: `n m`. Next `m` lines: roads. Last line: `a b`.

**Output:** The node (smallest number if tied) and the longer distance, or `-1`.

**Constraints:** `1 <= n <= 100000`, `0 <= m <= 200000`

**Sample input**

```
7 7
1 2
2 3
3 4
4 5
5 6
2 7
7 5
1 6
```

**Sample output**

```
7 2
```

**Note:** Node 7 is two steps from both friends.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q8. The Moody Elevator

**Level:** Moderate

A building has floors `1..N`. From floor `x`, the buttons take you to `x + u`, `x - d` or `2x`. You cannot leave the building or stop at a broken floor. Find the fewest presses from `s` to `t`.

**Input:** Line 1: `N s t u d k`. Line 2: the `k` broken floors.

**Output:** The fewest presses, or `-1`.

**Constraints:** `1 <= N <= 10^6`, `1 <= u, d <= N`, `0 <= k < N`, floors `s` and `t` are not broken

**Sample input**

```
20 2 17 3 2 2
10 7
```

**Sample output**

```
5
```

**Note:** The graph is not given. Each floor is a node and each button is an edge.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q9. Red, Blue, Red, Blue

**Level:** Deep

Every road is painted red `R` or blue `B`. Starting at node 1, consecutive roads on your walk must have **different** colours. The first road may be either colour, and nodes may be revisited. Find the shortest such walk to every node.

Think about what a BFS state must remember.

**Input:** Line 1: `n m`. Next `m` lines: `u v colour`.

**Output:** `n` distances, with `-1` for unreachable nodes.

**Constraints:** `1 <= n <= 100000`, `0 <= m <= 200000`

**Sample input**

```
5 6
1 2 R
2 3 R
1 4 B
4 2 R
2 5 B
3 5 R
```

**Sample output**

```
0 1 3 1 2
```

**Note:** Node 5 is reached by a red road to 2 and then a blue road to 5.

[Back to question list](#session-4-graphs-and-flood-fill)

## Flood fill

### Q10. The Wildlife Reserves

**Level:** Easy

On a map, `#` cells are forest. A reserve is a set of forest cells connected by sides. Its fence length is the number of cell sides that touch a non-forest cell or the map edge. Report the largest reserve. If several have the same area, report the one with the shortest fence.

**Input:** Line 1: `R C`. Next `R` lines: the map.

**Output:** The area and fence length (`0 0` if there is no forest).

**Constraints:** `1 <= R, C <= 500`

**Sample input**

```
5 7
##..###
##..#.#
....###
.##....
.##....
```

**Sample output**

```
8 16
```

**Note:** The ring-shaped reserve on the right has area 8. Its fence length of 16 includes the 4 sides around the inner hole.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q11. Break One Wall

**Level:** Moderate

A floor plan has rooms `.` and walls `#`. You may remove **at most one** wall cell. What is the largest room you can obtain?

Running a new flood fill for every wall is too slow.

**Input:** Line 1: `R C`. Next `R` lines: the plan.

**Output:** The largest room size.

**Constraints:** `1 <= R, C <= 1000`

**Sample input**

```
4 5
..#..
..#..
###.#
...#.
```

**Sample output**

```
10
```

**Note:** Label each room once, then check which different rooms surround each wall. Prefer an explicit stack or BFS here, as deep recursion may overflow.

[Back to question list](#session-4-graphs-and-flood-fill)

### Q12. The Year the Island Splits

**Level:** Deep

A grid gives the height of each cell. In year `t`, the sea has level `t`. Water enters from the border: a cell floods if its height is at most `t` and it is on the border or beside a flooded cell. Low cells cut off from the sea stay dry.

Find the first year `t >= 1` in which the dry land forms **two or more** separate pieces.

**Input:** Line 1: `R C`. Next `R` lines: heights.

**Output:** The year, or `-1` if it never happens.

**Constraints:** `1 <= R, C <= 100`, `1 <= height <= 1000`

**Sample input**

```
5 5
3 3 3 3 3
3 6 4 7 3
3 6 2 7 3
3 6 5 7 3
3 3 3 3 3
```

**Sample output**

```
5
```

**Note:** By year 5, the middle column of the inner island is flooded and two separate pieces remain.

[Back to question list](#session-4-graphs-and-flood-fill)

---

[Home](../README.md) | [Previous session](../session-03-prefix-sums/README.md) | [Next session](../session-05-rectangles-bitwise-challenges/README.md)
