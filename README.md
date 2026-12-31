# black-box-search-complexity
Lower Bounds for Search in Black-Box Models and Structured SAT Problems
 
Research Status

This work investigates the computational asymmetry between finding a solution and verifying a candidate in black-box models, as well as the limitations of applying these results to structured SAT problems.

Established results:

- Theorem 1: A deterministic lower bound for searching for a single hidden element.
- Theorem 2: A randomized lower bound for the same model.
- Theorem 3: An exact deterministic lower bound for searching an unknown set of known cardinality.
- Theorem 4: A randomized lower bound for distinguishing an empty set from a set of prescribed cardinality.
- Chvátal–Szemerédi result: An exponential lower bound on the size of resolution proofs for certain distributions of random CNF formulas.

Not proven:

- An exponential lower bound for arbitrary SAT-solving algorithms.
- An exponential lower bound for all problems in NP.
- The inequality P ≠ NP.

Results 1–4 are classical consequences of standard arguments in query complexity theory and are not claimed as original discoveries.

---

1. Single Hidden-Element Model

Let:

[
n\in\mathbb N,\qquad N=2^n.
]

For each hidden element (s\in{0,1}^n), define an oracle:

[
f_s:{0,1}^n\rightarrow{0,1},
]

[
f_s(x)=
\begin{cases}
1,&x=s,\
0,&x\neq s.
\end{cases}
]

Model Assumptions

1. The hidden value (s) is fixed and unknown to the algorithm.
2. The only access to (s) is through queries (x\mapsto f_s(x)).
3. Queries may be adaptive.
4. Repeated queries provide no new information.
5. No prior information about (s) is available.
6. The algorithm must terminate and output the correct value of (s).
7. Complexity is measured by the number of oracle queries, not processor running time.

For randomized algorithms, we additionally require a success probability of at least (2/3) for every possible value of (s).

The adversary does not need to know the actual value of (s). It maintains a sequence of responses compatible with multiple possible values.

2. Theorem 1. Deterministic Lower Bound

Statement.

Any deterministic algorithm that finds the hidden element for every possible (s) requires, in the worst case:

[
\boxed{Q(n)\geq 2^n-1}
]

Proof.

Consider an adversarial strategy that responds with 0 to every query.

After (m) distinct queries, there remain (N-m) possible values of the hidden element.

If (m<N-1), at least two candidates remain.

Having received a sequence of zero responses, the algorithm outputs some value (y).

We can choose a hidden element (s), different from (y), among the remaining candidates.

For this value of (s), all observed oracle responses are indeed zero, yet the algorithm outputs an incorrect result.

Consequently, a correct algorithm must make at least (N-1) queries.

This bound is achievable: it is sufficient to query any (N-1) points and determine the final point without an additional query.

[
Q_{\mathrm{det}}(n)=2^n-1.
]

(\square)

3. Theorem 2. Randomized Lower Bound

Statement.

Any randomized algorithm that finds the hidden element with probability at least (2/3) for every (s) requires, in the worst case:

[
\boxed{Q_{\mathrm{rand}}(n)\geq \frac{2}{3}2^n-1}
]

Proof.

Let:

[
N=2^n.
]

Fix the random bits of the algorithm, denoted by (r). The resulting algorithm (A_r) is deterministic.

Consider its execution on a sequence of oracle responses consisting entirely of zeros.

Let:

- (Q_r) be the set of queried points;
- (|Q_r|\leq q);
- (y_r) be the algorithm's output on this sequence.

For every (s\notin Q_r), all oracle responses are zero. Consequently, the algorithm outputs (y_r).

Thus, the algorithm can be correct for at most:

[
|Q_r|+1\leq q+1
]

possible values of the hidden element.

Under a uniform distribution of (s):

[
P(\text{success}\mid r)\leq\frac{q+1}{N}.
]

Averaging over the random bits preserves this bound:

[
P(\text{success})\leq\frac{q+1}{N}.
]

Since the algorithm must guarantee a success probability of at least (2/3) for every (s):

[
\frac{q+1}{N}\geq\frac23.
]

Therefore:

[
\boxed{q\geq\frac23,2^n-1}.
]

(\square)

This bound concerns the maximum number of queries over all inputs and all random sequences of the algorithm. A separate formulation is required for expected query complexity.

4. Search and Verification

In this model, verifying a specific candidate requires one oracle query:

[
Q_{\mathrm{verify}}=1.
]

Finding the hidden element requires an exponential number of queries:

[
Q_{\mathrm{search}}=\Omega(2^n).
]

Therefore, the following asymmetry is rigorously established in this model:

[
Q_{\mathrm{search}}\gg Q_{\mathrm{verify}}.
]

However, this result arises from the absence of structural information about the hidden element.

It does not automatically extend to SAT or arbitrary NP problems.

---

5. Direction B. Sets with Multiple Solutions

Consider a generalization of the model.

Let:

[
U={0,1}^n,\qquad |U|=N.
]

Let the hidden set be:

[
S\subseteq U,\qquad |S|=M.
]

Define the membership oracle:

[
f_S(x)=
\begin{cases}
1,&x\in S,\
0,&x\notin S.
\end{cases}
]

The algorithm knows (M), but does not know the positions of the elements of the set.

Theorem 3. Deterministic Search

If (S) contains exactly (M) elements, any deterministic algorithm that finds at least one element of (S) requires, in the worst case:

[
\boxed{Q_{\mathrm{det}}(N,M)=N-M}
]

Proof.

Consider an adversarial strategy that responds with zero to every query.

After (N-M-1) negative responses, (M+1) possible points remain.

Since the hidden set may consist of any (M) of these remaining points, the algorithm cannot guarantee that a selected point belongs to every possible hidden set.

Consequently, at least (N-M) queries are necessary.

This bound is achievable: after (N-M) negative responses, all remaining (M) points must belong to (S).

(\square)

Theorem 4. Distinguishing an Empty Set from a Nonempty Set

Consider the problem of distinguishing two cases:

[
H_0:S=\varnothing,
]

[
H_1:|S|=M.
]

Under (H_1), let (S) be selected uniformly from all subsets of cardinality (M).

For a randomized algorithm with an error probability of at most (1/3):

[
\boxed{Q_{\mathrm{rand}}(N,M)\geq\frac{N}{3M}}
]

Proof.

Fix the random bits of the algorithm.

When the set is empty, all oracle responses are zero.

Since the algorithm must correctly identify the empty set with probability of at least (2/3), the probability of outputting "nonempty" on the all-zero response sequence cannot exceed (1/3).

Now select (S) uniformly from all sets of cardinality (M).

If the algorithm makes at most (q) queries, the probability that at least one query hits an element of (S) is bounded by:

[
P(\text{hit})\leq\frac{qM}{N}.
]

If no hit occurs, the algorithm observes exactly the same sequence of responses as in the empty-set case.

Therefore, the probability of correctly detecting a nonempty set is bounded by:

[
\frac13+\frac{qM}{N}.
]

For the algorithm to operate correctly with probability of at least (2/3):

[
\frac13+\frac{qM}{N}\geq\frac23.
]

It follows that:

[
\boxed{q\geq\frac{N}{3M}}.
]

(\square)

Consequences

1. When the number of solutions is small, search remains difficult.
2. When the number of solutions is large, randomized search can be efficient.
3. In the black-box model, search difficulty depends substantially on the density of the solution set.

In particular, when:

[
M\geq\frac{N}{\operatorname{poly}(n)},
]

randomized search has polynomial query complexity.

This can be achieved simply by selecting distinct points at random and stopping after the first positive response.

Thus, solution sparsity is an important factor in the complexity of search within the considered model.

---

6. Direction A. Partial Information Disclosure

Suppose the algorithm is additionally provided with:

[
g(s)\in{0,1}^k.
]

The possible values of (s) are then partitioned into at most (2^k) groups.

By the pigeonhole principle, at least one group has size:

[
\frac{2^n}{2^k}=2^{n-k}.
]

Consequently, within the largest group, the following lower bound remains:

[
\boxed{Q(n,k)\geq 2^{n-k}-1}.
]

This follows directly from Theorem 1.

The bound remains exponential in (n) if:

[
k\leq(1-\varepsilon)n
]

for some constant (\varepsilon>0).

If:

[
n-k=\omega(\log n),
]

the bound remains superpolynomial.

This result is a basic estimate, not an independent original discovery.

The substantive research interest lies not simply in the number of disclosed bits, but in the nature of structural information that enables an algorithm to eliminate entire groups of candidates without individually querying them.

---

7. Connection to Structured SAT Problems

Unlike the black-box model, a SAT formula contains explicit logical structure.

Algorithms exploit:

- Constraint propagation;
- Unit literals;
- Variable selection;
- Branching;
- Conflict analysis;
- Clause learning.

Therefore, black-box lower bounds cannot be directly transferred to SAT.

To investigate structured computational complexity, it is necessary to consider specific classes of algorithms and their corresponding proof systems.

7.1. Resolution Lower Bounds

An important result was established by Václav Chvátal and Endre Szemerédi in their paper:

Many Hard Examples for Resolution (1988).

They proved that for random families of (k)-clauses under the conditions:

[
k\geq3,\qquad c,2^{-k}\geq0.7,
]

there exists a constant (\varepsilon>0) such that, when the number of clauses is (m=cn), with probability tending to one as (n\to\infty):

1. The formula is unsatisfiable.
2. Every resolution refutation of the formula contains at least:

[
\boxed{(1+\varepsilon)^n}
]

clauses.

For random 3-CNF formulas, it is sufficient to take:

[
c\geq5.6.
]

For integer values of (c), one can use:

[
c=6.
]

This is a fundamentally important result: an exponential lower bound has been established for an entire class of proof procedures, rather than merely for one particular algorithm.

7.2. Connection to DPLL

Ordinary DPLL without clause learning corresponds to tree-like resolution.

Tree-like resolution is a special case of general resolution.

Therefore, an exponential lower bound for general resolution implies an exponential lower bound for the corresponding tree-like proofs.

This provides a theoretical justification for the exponential complexity of DPLL on the corresponding random UNSAT instances.

However:

- The result does not automatically extend to CDCL.
- It does not establish exponential complexity for all SAT solvers.
- It does not prove (P\ne NP).

It is important to distinguish the size of a resolution proof from the specific metric of the number of recursive calls made by a program. To compare them precisely, a standard DPLL model and the correspondence between the search tree and the resolution proof must be specified.

---

8. Experimental Part

8.1. Adversary Simulation

The simulation is intended to illustrate Theorem 1.

import random

def adversary_game(n, strategy):
    N = 2 ** n
    asked = set()
    queries = 0

    while len(asked) < N - 1:
        x = strategy(asked, N)
        assert x not in asked
        asked.add(x)
        queries += 1

    return queries

def sequential(asked, N):
    return len(asked)

def random_order(seed):
    rng = random.Random(seed)
    order = []

    def strategy(asked, N):
        if not order:
            order.extend(rng.sample(range(N), N))
        return order[len(asked)]

    return strategy

for n in range(1, 13):
    q1 = adversary_game(n, sequential)
    q2 = adversary_game(n, random_order(n))

    assert q1 == q2 == 2**n - 1

    print(f"n={n:2d} queries={q1}")

The script demonstrates the operation of the adversary for two query-selection strategies.

The universality of the result is established by the mathematical proof, not by experimentally enumerating all possible strategies.

8.2. DPLL Experiment on Random 3-SAT

The experiment investigates the number of recursive calls made by a simple DPLL algorithm on random formulas.

import random
import statistics
import sys

sys.setrecursionlimit(10000)

def gen(n, m, rng):
    clauses = []

    for _ in range(m):
        vs = rng.sample(range(1, n + 1), 3)

        clause = tuple(
            v if rng.random() < 0.5 else -v
            for v in vs
        )

        clauses.append(clause)

    return clauses


def dpll(clauses, assign, counter):
    counter[0] += 1

    while True:
        unit = None
        new = []

        for c in clauses:
            sat = False
            rest = []

            for lit in c:
                v = abs(lit)

                if v in assign:
                    if assign[v] == (lit > 0):
                        sat = True
                        break
                else:
                    rest.append(lit)

            if sat:
                continue

            if not rest:
                return False

            if len(rest) == 1 and unit is None:
                unit = rest[0]

            new.append(tuple(rest))

        clauses = new

        if unit is None:
            break

        assign[abs(unit)] = unit > 0

    if not clauses:
        return True

    lit = min(clauses, key=len)[0]
    v = abs(lit)

    for val in (lit > 0, lit < 0):
        a = dict(assign)
        a[v] = val

        if dpll(clauses, a, counter):
            return True

    return False


def run(n, alpha, trials, seed=0):
    rng = random.Random(seed)
    nodes = []

    for _ in range(trials):
        counter = [0]

        dpll(
            gen(n, round(alpha * n), rng),
            {},
            counter
        )

        nodes.append(counter[0])

    return statistics.median(nodes)


for alpha in (3.0, 4.27, 6.0):
    print(f"\nalpha={alpha}")

    for n in (20, 30, 40, 50, 60):
        print(
            f"n={n:3d} "
            f"median_nodes={run(n, alpha, 50):.0f}"
        )

8.3. Experimental Limitations

- The experiment measures recursive calls, not total processor running time.
- The implementation is not a CDCL solver.
- It does not include VSIDS, clause learning, restarts, or Two-Watched Literals.
- A sample of 50 instances is insufficient for rigorous asymptotic conclusions.
- The median does not replace an analysis of the complexity distribution.
- The numerical estimate of the random 3-SAT threshold around 4.27 is not a rigorously established exact value.

For a serious investigation, SAT/UNSAT statistics, mean, median, confidence intervals, execution time, and the number of conflicts should additionally be recorded.

8.4. Theoretical Interpretation

For (\alpha=6) and (k=3), the Chvátal–Szemerédi theorem applies.

Consequently, an exponential lower bound for resolution proofs has a theoretical foundation for the corresponding distribution of random formulas.

For (\alpha=3.0) and (\alpha=4.27), the stated condition of the theorem is not satisfied.

Results obtained experimentally at these densities should therefore be regarded as empirical observations rather than consequences of the aforementioned lower bound.

---

9. Known Barriers in Complexity Theory

9.1. Relativization

Baker, Gill, and Solovay (1975) established the existence of oracles (A) and (B) for which:

[
P^A=NP^A,
]

[
P^B\ne NP^B.
]

Consequently, proof techniques that fully relativize cannot resolve the question of (P) versus (NP).

Theorems 1–4 in this work are statements about specific query-complexity models. They do not, by themselves, establish the relativizability or non-relativizability of the (P) versus (NP) question.

9.2. Natural Proofs

Razborov and Rudich (1997) demonstrated limitations on a certain class of methods for proving circuit-complexity lower bounds, under an appropriate cryptographic assumption concerning the existence of strong pseudorandom functions.

This does not prohibit all possible proofs of lower bounds.

9.3. Algebrization

Aaronson and Wigderson (2009) investigated broader limitations of methods that remain valid under certain algebraic extensions of oracle techniques.

This barrier also does not prove that resolving (P) versus (NP) is impossible.

General Conclusion

Known barriers characterize the limitations of certain classes of mathematical techniques, rather than the impossibility of the existence of a proof altogether.

---

10. Scope and Limitations of the Results

The results obtained allow us to rigorously establish the following:

1. In the single-hidden-element model, search requires an exponential number of queries.
2. When multiple solutions exist, complexity depends on their number.
3. Partial information disclosure reduces the size of the search space.
4. Problem structure can substantially change search complexity.
5. For certain distributions of random 3-CNF formulas, proven exponential lower bounds exist in the resolution proof system.
6. These results do not establish an exponential lower bound for all SAT-solving algorithms.

In particular, the following has not been proven:

[
P\ne NP.
]

The present work is not a solution to a Millennium Prize Problem.

---

11. Future Research Directions

Direction A. Structural Information

Investigate the influence of logical structure on search lower bounds.

The central question:

Which structural properties enable an algorithm to eliminate groups of candidates without individually checking them?

Direction B. Solution Density

Investigate the relationship between search complexity and:

[
\rho=\frac{|S|}{2^n}.
]

Deterministic, randomized, and expected complexity must be considered separately.

Direction C. Structured Constraints

Investigate the influence of:

- Local constraints;
- Unit propagation;
- Variable dependencies;
- Constraint graphs;
- Treewidth;
- Resolution complexity.

A particular area of interest is establishing conditions under which structural information enables an algorithm to overcome the lower bounds of the black-box model.

Direction D. Connection to TPR

Within the framework of Topological Polynomial Rings (TPR), it may be possible to investigate the formalization of structural information through topological and algebraic characteristics of the solution space.

However, specific invariants, their properties, and their relationship to computational complexity must be defined and proven separately.

A potential research problem:

Find a structural parameter (\mathcal I(\varphi)) for which rigorous relationships can be established between its value and the complexity lower bound of a specific class of SAT algorithms.

This is a research hypothesis, not an established result.

---

12. References

1. Baker, T., Gill, J., Solovay, R. (1975). Relativizations of the P =? NP Question. SIAM Journal on Computing, 4(4), 431–442. DOI: https://doi.org/10.1137/0204037

2. Razborov, A. A., Rudich, S. (1997). Natural Proofs. Journal of Computer and System Sciences, 55(1), 24–35. DOI: https://doi.org/10.1006/jcss.1997.1494

3. Aaronson, S., Wigderson, A. (2009). Algebrization: A New Barrier in Complexity Theory. ACM Transactions on Computation Theory, 1(1). DOI: https://doi.org/10.1145/1490270.1490272

4. Chvátal, V., Szemerédi, E. (1988). Many Hard Examples for Resolution. Journal of the ACM, 35(4), 759–768. DOI: https://doi.org/10.1145/48014.48016

5. Hajiaghayi, M. T., Sorkin, G. B. (2003). The Satisfiability Threshold of Random 3-SAT Is at Least 3.52.

6. Diaz, J., Kirousis, L., Mitsche, D., Perez-Gimenez, X. (2008). A New Upper Bound for 3-SAT.

7. Arora, S., Barak, B. Computational Complexity: A Modern Approach. Cambridge University Press.

---

13. Final Research Status

This work establishes and systematizes search-complexity lower bounds across several black-box models, examines their limitations, and connects the investigation to established results on the resolution complexity of random SAT formulas.

Primary research focus: The transition from a completely hidden search space to a structured space of logical constraints.

P vs NP status: An open problem. The present work makes no claim to solve it.
