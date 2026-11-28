# Kuperberg’s Conjecture 5.1 on modular Hadamard matrices

For a fixed odd prime modulus p, which sufficiently large orders admit an integer sign matrix H with HHᵀ congruent to nI modulo p?

## Theorem

For each odd prime p there is a threshold above which order n is supported exactly when n is even or a square modulo p. The square condition includes zero. This covers primes congruent to 1 modulo 8 as well as the other odd prime classes.

## Proof

The main Lean files are listed in reading order.

- [Statements.KuperbergStatement](Statements/KuperbergStatement.lean)
- [Quantum.Hadamard.Kuperberg](Quantum/Hadamard/Kuperberg.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://doi.org/10.1002/jcd.21522)
- [Reference 2](https://arxiv.org/pdf/1409.0148#page=6)
- [Reference 3](https://doi.org/10.5281/zenodo.24421216)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
