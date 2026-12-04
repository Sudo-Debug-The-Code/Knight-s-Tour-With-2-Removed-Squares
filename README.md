# Closed Knight’s Tours on Rectangular Boards After Two-Square Deletions

This repository accompanies *Closed Knight’s Tours on Rectangular Boards After Two-Square Deletions* and a second paper, currently in preparation, on the cost and locality of repairing a fixed tour. It contains the certificates and Python verifier for the characterization theorem, together with the C++ source code and experimental data for the repair study.

## Main result

On a rectangular board of even area with both dimensions at least six, deleting two squares leaves a closed knight’s tour if and only if the squares have opposite colors and neither is a knight-neighbor of a surviving corner. A knight changes color at every move, so a closed tour uses equal numbers of squares of each color. A surviving corner needs both of its knight-neighbors for the tour to enter and leave it.

## Repository contents

| Directory | Contents |
| --- | --- |
| [Certificates/](Certificates/) | Base-case tours for both board parity types and the locality counterexample |
| [verifiers/](verifiers/) | Python scripts for checking the theorem certificates, experimental records, and counterexample |
| [src/](src/) | C++ implementation of tour generation and repair optimization |
| [data/](data/) | Generated tours, deletion-pair classifications, summary tables, and configuration of the original run |

## Verify the characterization

From the repository root, run the following command with Python 3. The verifier uses only the standard library.

```bash
python verifiers/verify_knight_certificates.py
```

The proof reduces the problem to finitely many boards. For each symmetry class of admissible deletion pairs in that range, the verifier reads a stored tour or constructs one by joining tours on smaller boards. It checks that the tour visits every surviving square exactly once, that every step is a knight move, and that the last square is a knight move from the first.

| Certificate | Stored tours | Finite range checked |
| --- | --- | --- |
| [Even_by_Even.txt](Certificates/Even_by_Even.txt) | 9 intact-board tours and 4,526 damaged-board tours | 119,709 symmetry classes covering 547,236 admissible pairs on 45 board shapes |
| [Even_by_Odd.txt](Certificates/Even_by_Odd.txt) | 18 intact-board tours, 18 strip cycles, and 17,485 damaged-board tours | 553,962 symmetry classes covering 2,180,082 admissible pairs on 108 board shapes |

To see one tour, pass the height, width, and two deleted square IDs. For example, this prints a closed tour on an 8 × 8 board after deleting squares 0 and 1.

```bash
python verifiers/verify_knight_certificates.py --tour 8 8 0 1
```

Squares are numbered from zero using `row * width + column`, starting at the top left. A damaged-board record has the form `height width deleted1 deleted2 | tour`. The tour closes from its last entry to its first. In the mixed-parity file, damaged-board records list the even dimension first. Transposing the board gives the other orientation.

## Computational methods

We tested every pair of square deletions on 100 distinct closed knight’s tours for each even board size from 6 × 6 to 14 × 14, giving 3,700,200 tour–deletion cases. For each repairable case, we first found the minimum repair cost and then determined the smallest locality radius among repairs of that cost.

### Tour generation

We generated closed tours using a randomized version of Warnsdorff’s rule with backtracking. We chose the starting square randomly. At each step, with probability 0.8, we tried the available knight moves in order of increasing onward degree, breaking ties randomly. The onward degree is the number of unvisited squares reachable from the candidate square in one more knight move. With probability 0.2, we tried the moves in a completely random order.

When a branch reached a dead end, we backtracked. We accepted a tour only if it visited every square exactly once and its last square was a knight move from its starting square.

### Removing symmetric tours

A closed tour can be written from any starting square and traversed in either direction. We rotated each sequence so that square `0` came first, then kept the lexicographically smaller of the two traversal directions. We applied this procedure to each of the eight rotations and reflections of the square board. The smallest sequence among the eight was the tour’s canonical representation. We kept a tour only if its canonical representation had not appeared before.

### Preliminary checks

For each deletion pair $D$, we checked five necessary conditions for the remaining knight graph to contain a Hamiltonian cycle.

1. The two deleted squares have opposite colors.
2. Every surviving square has at least two surviving knight-neighbors.
3. The remaining graph is connected.
4. The remaining graph has no articulation vertex. Removing any single vertex from a Hamiltonian cycle leaves a path through all other vertices.
5. The remaining graph has a perfect matching. Taking every second edge of an even Hamiltonian cycle gives such a matching. We checked this condition using a bipartite matching algorithm.

If any check failed, we classified the pair as nonrepairable. Pairs that passed all five checks proceeded to the solver.

### Finding a minimum-cost repair

We used Gurobi to solve an integer linear program. For each edge $e$ of the remaining graph, we introduced a binary variable $x_e$ equal to 1 when the repaired tour uses that edge. We required exactly two selected edges at each surviving square.

The degree constraints can produce several disjoint cycles. Whenever the solver found such a solution, we added a subtour elimination constraint for each cycle and continued the search. This ensures that a feasible tour forms one cycle through all surviving squares.

Let $E_T(D)$ denote the edges of the original tour $T$ that survive the deletion of $D$. We minimized

$$
\sum_{e\in E_T(D)}(1-x_e).
$$

Each surviving edge omitted from the repaired tour contributes one to the objective. Edges incident to a deleted square have already been removed and contribute nothing. The optimum is the minimum repair cost.

### Finding the minimum locality radius

After finding the minimum cost, we fixed the cost at that value and solved a second optimization problem. We ran breadth-first search in the **original knight graph**, starting simultaneously from both deleted squares. For each surviving square $v$, this gave the number of knight moves $d(v)$ to the nearer deletion.

For every surviving edge removed by the repair and every new edge added, we marked both endpoints. We minimized the greatest $d(v)$ among the marked squares. The result is the smallest locality radius attainable at the minimum repair cost.

### Experimental configuration

We used C++17 with GCC 16.1.0 and Gurobi 13.0.2. The generator used `std::mt19937` with seed `3862263958`, continuing the same random sequence across board sizes. Each generation attempt was limited to 200,000 backtracking nodes, with at most one million attempts per board size.

Gurobi used one thread, seed `0`, zero relative and absolute MIP gaps, feasibility and optimality tolerances of $10^{-6}$, and an integrality tolerance of $10^{-5}$. Lazy constraints were enabled, dual reductions were disabled, and no time limit was imposed.

## Experimental data

The repository includes the original tours, deletion-pair classifications, summary statistics, and solver settings. The complete dataset, including individual repair records, is archived on Zenodo. [Experimental files](data/) · [Zenodo dataset](https://doi.org/10.5281/zenodo.24621048)

To check the archived run, extract `experimental_data.zip` into the repository root and run the following command.

```bash
python verifiers/verify_experiments.py data/run_1795778531166_seed_3862263958
```

This script checks the recorded cycles, costs, locality radii, and summary counts. Optimality and infeasibility statuses in the experimental dataset are reported by Gurobi.

A separate 10 × 10 example has a unique minimum-cost repair with cost 2 and locality radius 6. Its verifier enumerates all candidate repairs of cost at most 2. [Counterexample](Certificates/counterexample.json) · [Verification script](verifiers/verify_5_2.py)

## Reproduce the experiments

To generate the tours, compile the C++17 program with a GNU-compatible compiler and run it with the original seed.

```bash
g++ -std=c++17 -O2 -DGENERATION_ONLY src/research.cpp -o research_generate
./research_generate 3862263958 100 6 14 1 generate
```

To reproduce the repair optimization, use Gurobi 13.0.2 with a valid license. On Linux, with `GUROBI_HOME` set to the installation directory, build and run the solver as follows.

```bash
g++ -std=c++17 -O2 src/research.cpp -I"$GUROBI_HOME/include" -L"$GUROBI_HOME/lib" -lgurobi_c++ -lgurobi130 -o research
./research 3862263958 100 6 14 1 repair
```

The arguments are the random seed, target number of distinct tours per board, smallest and largest board sizes, solver thread count, and mode. Each run creates a new directory under `data/`. [Run configuration](data/run_info.txt) · [Solver parameters](data/gurobi.prm)

## Citation and license

Use the repository citation metadata to cite the software. Cite the archived experimental data separately by DOI. [CITATION.cff](CITATION.cff) · [10.5281/zenodo.24621048](https://doi.org/10.5281/zenodo.24621048)

The source code and verifiers use the MIT License. The experimental data use CC BY 4.0. [MIT License](LICENSE) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
