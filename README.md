# Kuperberg’s conjecture on modular Hadamard matrices

For every odd prime $p$, there is a threshold $N(p)$ such that, for every $n\ge N(p)$,

$$
\left(\exists H\in\{-1,1\}^{n\times n}\quad HH^{\mathsf T}\equiv nI_n\pmod p\right)
\quad\Longleftrightarrow\quad
\left(2\mid n\ \text{ or }\ n\equiv a^2\pmod p\ \text{for some }a\in\mathbb N\right).
$$

The congruence on the left holds entry by entry over the integers. Zero counts as a square. In fact, whenever $p\mid n$, the all-ones matrix works, including at odd orders. The Lean statement exposes the sign of every entry, the integer divisibility condition and the square witness. [`audited_integer_spectrum`](Statements/KuperbergStatement.lean#L5-L20) · [`HadamardMod.kuperberg_integer`](Quantum/Hadamard/Kuperberg.lean#L32-L38)

## Other proofs and earlier results

Vivian Kuperberg formulated this criterion as Conjecture 5.1. Her paper records the cases $p=3,5$ and proves the eventual classification for $p=7,11$. [Theorem 4.8 and Conjecture 5.1](https://arxiv.org/pdf/1409.0148#page=6) · [Corollary 5.5](https://arxiv.org/pdf/1409.0148#page=10) · [Journal article](https://doi.org/10.1002/jcd.21522)

Jeffery Kline proved existence at all sufficiently large multiples of four for every odd prime in Theorem C. His Theorem D proves the full equivalence for $p\equiv3,5,7\pmod8$. For $p\equiv1\pmod8$ he also obtained some odd orders and some orders congruent to two modulo four. The Lean theorem covers every admissible residue class for those primes. For example, it gives every sufficiently large odd $n\equiv2\pmod{17}$, one of the classes Kline identified as unresolved by his construction. [Kline’s Theorems C and D](https://github.com/jeff-kline/modular-hadamard-large-orders/blob/6cc836f93f338324024024f6de0a8858395ea8cc/paper/main.tex#L55-L63) · [Classes for $p=17$](https://github.com/jeff-kline/modular-hadamard-large-orders/blob/6cc836f93f338324024024f6de0a8858395ea8cc/paper/main.tex#L518-L520) · [Archived release](https://doi.org/10.5281/zenodo.24421216)

Mark Marosi’s `Mapika/math` project contains a separate Lean proof of the same all-prime integer-matrix theorem, including zero as a square. Both projects’ proof commits are dated 27 November 2026. Marosi’s proof also uses a projective incidence matrix and a conference matrix for the class $p\equiv1\pmod8$. It selects a primitive field element with a multiplicative-character sieve. [Marosi’s `kuperberg_conjecture`](https://github.com/Mapika/math/blob/a4a8f72e21f670f255353adeef3afabecc28c4e7/Unsolved/Papers/HadamardPrimeAsymptotic.lean#L36-L46) · [Primitive-element argument](https://github.com/Mapika/math/blob/ab40ad3adc04047e680afda80320d90af370d2f3/Unsolved/Papers/HadamardPrimitiveRoot.lean#L10-L23) · [This proof’s dated source commit](https://github.com/4ndrxxs/formal-combinatorics/commit/b5b7d5fe03ebaebdd9df5d3b033b410d863d54a8)

GitHub recorded a public push of the 29 mathematical Lean sources in this edition at 06:03:02 UTC on 27 November 2026. All 29 match byte for byte. The standalone package adds a `Result.lean` entry point. GitHub records the creation of the compared `Mapika/math` repository later that day, at 12:34:42 UTC. These times establish the order of publication in the two GitHub repositories. [Public push history](https://api.github.com/repos/4ndrxxs/formal-combinatorics/events) · [The theorem in the pushed tree](https://github.com/4ndrxxs/formal-combinatorics/blob/228ee6d0b51a7a6a9eadbe1c17143aae5b9fd5ed/Statements/KuperbergStatement.lean) · [Mapika repository record](https://api.github.com/repos/Mapika/math)

## Proof

Taking determinants gives $(\det H)^2\equiv n^n\pmod p$. If $n=2t+1$ and $p\nmid n$, division by $n^{2t}$ shows that $n$ is a square modulo $p$. This proves necessity at every order. [Determinant obstruction](Quantum/Hadamard/ArithmeticNecessity.lean#L10)

For sufficiency, it is enough to construct one matrix in each admissible class modulo $4p$. Two block extensions increase its order by amounts with greatest common divisor $4p$. Nonnegative combinations of those increments reach every sufficiently large order in the class. Taking the maximum of the finitely many thresholds gives $N(p)$. [Block extension](Quantum/Hadamard/Extension.lean#L65) · [`seed_class_large` and `eventual_of_seeds`](Quantum/Hadamard/ArithmeticSeed.lean#L40)

An affine-plane construction supplies initial orders in the nonzero square classes. Tensoring these matrices with one of nonsquare order $h\equiv2\pmod4$ then reaches every nonsquare class of that parity. For $p\equiv1\pmod8$, the proof finds a nonsquare $x\in\mathbb F_p$ and a positive even $d$ such that $x^d(2-x)=1$. Combining a projective incidence matrix with a Paley conference matrix gives an order congruent to $2$ modulo $4$ and to $4x^{d-1}$ modulo $p$. Since $d-1$ is odd, this supplies the required nonsquare order. [Affine matrices](Quantum/Hadamard/AffineSeeds.lean#L10) · [Tensor reduction](Quantum/Hadamard/ArithmeticReduction.lean#L78) · [`linear_twist`](Quantum/Hadamard/ArithmeticLinear.lean#L114) · [`conference_nonsquare_seed`](Quantum/Hadamard/ConferenceSeed.lean#L12)

For $p\equiv3\pmod4$ the proof uses projective-space extensions to reach the required parities. For $p\equiv5\pmod8$, the ordinary order-two Hadamard matrix already has nonsquare order modulo $p$. [Prime cases in `HadamardMod.kuperberg`](Quantum/Hadamard/Kuperberg.lean#L18-L28)

## English manuscript

The manuscript proves the eventual order criterion for odd primes in Theorem 1.1 and studies related questions for composite moduli. Marosi independently published a Lean proof of the odd-prime criterion. [Independent formalization](https://github.com/Mapika/math/blob/a4a8f72e21f670f255353adeef3afabecc28c4e7/Unsolved/Papers/HadamardPrimeAsymptotic.lean)

[Read the manuscript (PDF)](paper/main.pdf) · [LaTeX source](paper/modular-orders.tex)

## Check the proof

From the repository root, use the pinned Lean toolchain and run

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Statements.KuperbergStatement
~~~

The default build imports the integer statement and prints its axiom dependencies. The same statement and proof appeared in the earlier public project. [Build entry point](Result.lean) · [Archived proof source](https://github.com/4ndrxxs/formal-combinatorics/blob/1024b8d59eca29300691c87cb92c1c1fa51940c6/Quantum/Hadamard/Kuperberg.lean)
