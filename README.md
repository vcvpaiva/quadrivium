# Index of entries

Each row is one entry of the atlas, with its four facets and the status of the map between the logic and its algebras. The entries are listed from the smallest systems upwards, intuitionistic first and linear second.

| Entry | Logic | Type theory | Algebra | Category | Logic–algebra |
|---|---|---|---|---|---|
| [IPL(→)](ipl-imp.md) | implicational IPL | λ-calculus with → | Hilbert algebras | Jacobs' models | algebraizable |
| [IPL(→,∧)](ipl-imp-conj.md) | →, ∧, ⊤ fragment of IPL | λ-calculus with →, × | Brouwerian semilattices | cartesian closed categories | algebraizable |
| [IPL(→,∧,∨)](ipl.md) | intuitionistic propositional logic | λ-calculus with →, ×, + | Heyting algebras | bicartesian closed categories | algebraizable |
| [IMLL(⊸)](imll-imp.md) | BCI logic | linear λ-calculus with ⊸ | BCI-algebras | models of linear explicit substitutions | partial |
| [IMLL(⊸,⊗)](imll.md) | ⊸, ⊗, I fragment of ILL (LP: without I) | linear λ-calculus with ⊸, ⊗, I | lineales | symmetric monoidal closed categories | open |
| [FILL(⊸,⊗,⅋)](fill-mult.md) | multiplicative FILL | multiple-conclusion linear terms | lineales with ⅋ | linearly distributive closed categories | open |

## Relations between entries

- IPL(→) is a fragment of IPL(→,∧), which is a fragment of IPL(→,∧,∨).
- IMLL(⊸) is a fragment of IMLL(⊸,⊗), which is a fragment of FILL(⊸,⊗,⅋).
- Each linear entry corresponds to an intuitionistic one: IMLL(⊸) to IPL(→), IMLL(⊸,⊗) to IPL(→,∧) and FILL(⊸,⊗,⅋) to IPL(→,∧,∨), with ⊸ in place of →, ⊗ of ∧ and ⅋ of ∨.
- Adding weakening and contraction to IMLL(⊸,⊗) gives IPL(→,∧), with ⊗ becoming ∧ and ⊸ becoming →.
- The Lambek calculus with permutation, LP, is IMLL(⊸,⊗) without the unit I, and is described in that entry.
