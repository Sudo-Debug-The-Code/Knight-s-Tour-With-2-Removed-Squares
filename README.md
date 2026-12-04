# Computational Methods

We tested every pair of square deletions on 100 distinct closed knight’s tours for each even board size from 6 × 6 to 14 × 14. For each repairable case, we first found the minimum repair cost and then determined the smallest locality radius among repairs of that cost.

## Tour generation

We generated closed tours using a randomized version of Warnsdorff’s rule with backtracking. We chose the starting square randomly. At each step, with probability 0.8, we tried the available knight moves in order of increasing onward degree, breaking ties randomly. The onward degree is the number of unvisited squares reachable from the candidate square in one more knight move. With probability 0.2, we tried the moves in a completely random order.

When a branch reached a dead end, we backtracked. We accepted a tour only if it visited every square exactly once and its last square was a knight move from its starting square.

## Removing symmetric tours

A closed tour can be written from any starting square and traversed in either direction. We rotated each sequence so that square `0` came first, then kept the lexicographically smaller of the two traversal directions. We applied this procedure to each of the eight rotations and reflections of the square board. The smallest sequence among the eight was the tour’s canonical representation. We kept a tour only if its canonical representation had not appeared before.

## Preliminary checks

For each deletion pair $D$, we checked five necessary conditions for the remaining knight graph to contain a Hamiltonian cycle.

1. The two deleted squares have opposite colors.
2. Every surviving square has at least two surviving knight-neighbors.
3. The remaining graph is connected.
4. The remaining graph has no articulation vertex. Removing any single vertex from a Hamiltonian cycle leaves a path through all other vertices.
5. The remaining graph has a perfect matching. Taking every second edge of an even Hamiltonian cycle gives such a matching. We checked this condition using a bipartite matching algorithm.

If any check failed, we classified the pair as nonrepairable. Pairs that passed all five checks proceeded to the solver.

## Finding a minimum-cost repair

We used Gurobi to solve an integer linear program. For each edge $e$ of the remaining graph, we introduced a binary variable $x_e$ equal to 1 when the repaired tour uses that edge. We required exactly two selected edges at each surviving square.

The degree constraints can produce several disjoint cycles. Whenever the solver found such a solution, we added a subtour elimination constraint for each cycle and continued the search. This ensures that a feasible tour forms one cycle through all surviving squares.

Let $E_T(D)$ denote the edges of the original tour $T$ that survive the deletion of $D$. We minimized

$$
\sum_{e\in E_T(D)}(1-x_e).
$$

Each surviving edge omitted from the repaired tour contributes one to the objective. Edges incident to a deleted square have already been removed and contribute nothing. The optimum is the minimum repair cost.

## Finding the minimum locality radius

After finding the minimum cost, we fixed the cost at that value and solved a second optimization problem. We ran breadth-first search in the **original knight graph**, starting simultaneously from both deleted squares. For each surviving square $v$, this gave the number of knight moves $d(v)$ to the nearer deletion.

For every surviving edge removed by the repair and every new edge added, we marked both endpoints. We minimized the greatest $d(v)$ among the marked squares. The result is the smallest locality radius attainable at the minimum repair cost.

## Experimental configuration

We used C++17 with GCC 16.1.0 and Gurobi 13.0.2. The generator used `std::mt19937` with seed `3862263958`, continuing the same random sequence across board sizes. Each generation attempt was limited to 200,000 backtracking nodes, with at most one million attempts per board size.

Gurobi used one thread, seed `0`, zero relative and absolute MIP gaps, feasibility and optimality tolerances of $10^{-6}$, and an integrality tolerance of $10^{-5}$. Lazy constraints were enabled, dual reductions were disabled, and no time limit was imposed.
