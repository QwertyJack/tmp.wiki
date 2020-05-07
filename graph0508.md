# test3

## P1

### a

See the manuscript.

### b

Proof: Consider a longest path P in T.
Since T is finite, the path begins at some vertex v and ends at
some vertex w.
We will prove that both endpoints of P (i.e. v & w) are leaves.
Suppose v is not a leaf; then v has at least two neighbors, x and
y, and one of them (say x) is is not in P. (Otherwise we have a
cycle.)
Let P' be the path that begins at x followed by P. This is a longer
path than P, contradicting our assumption.

## P2

### a

K2,4

Obviously, each node has a even degree, so that there is a Euler circle.
It's not a Hamilton ciruit.

Consider the subgraph G' = G - {a, b}, G' has 4 connected components,
but |{a, b}| = 2, contradicting the necessary condition of Hamilton ciruit.

### b

K4

Obviously, loop P=(a, b, c, d, a) in K4 is a Hamilton ciruit,
while K4 has no Euler cycle, because each vertex is odd (degree = 3).

## P3

Proof: Let's denote G1 be the graph on the left-hand side, and G2 the other.
Suppose G1 =~ G2, so that for any subgraph G1' of G1, there exists a subgraph
G2' of G2 satifying G1' =~ G2'. Note that G1 has a subgraph K3,3, thus G2 has a subgraph G2' =~ K3,3, which is a nonplanar graph. That is contradictary with
the fact that G2 is planar.

## P4

No.

Proof: In class, we have e <= 3v - 6 by Euler formula.
Now we compute the lower bound of e:
1. one degree 5 vertex: at least 5 edges,
2. (v - 1) vertices, each has at least 6 edges: at least 6(v - 1) edges in total.

Every edges have two vertices, so totally there is at least (5 + 6(v - 1))/2 edges.
That is e >= 3v - .5.
Then we have: 3v -6 >= e >= 3v - .5, which means .5 > 6, contradictary.

## P5

1. Obviously it's planar.
2. Each vertex has an even degree, so it admits an Euler cycle.
3. It contains a subgraph K4, so its chromatic number must greater than 4;
   on the other hand it is 4-colorable, so the chromatic number is 4.
