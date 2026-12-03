---
id: fill-mult
name: Multiplicative full intuitionistic linear logic
short: FILL(⊸,⊗,⅋)
status: draft; correspondence partly open
bibliography: ../references.bib
logic:
  name: Multiplicative fragment of full intuitionistic linear logic
  EPS: TODO
  presentations: [sequent calculus with multiple conclusions]
  connectives: [⊸, ⊗, ⅋, I, ⊥]
  structural_rules: [exchange]
  cut_elimination: yes   # for the formulation with dependency relations
type_theory:
  name: Term calculus for multiple-conclusion intuitionistic linear logic
  type_formers: [⊸, ⊗, ⅋, I, ⊥]
  equations: TODO
  normalization: TODO
  equality_decidable: TODO
algebra:
  name: Lineales with a second commutative monoid ⅋ satisfying linear distributivity
  CAL: TODO
  kind: ordered structures
  algebraizable: open
category_theory:
  name: Symmetric monoidal closed categories with a second symmetric monoidal structure and linear distributions, not necessarily *-autonomous
  free_object: TODO
correspondence:
  logic-type_theory:    { status: partial }
  type_theory-category: { status: open }
  category-algebra:     { status: posetal-reflection }
  logic-algebra:        { status: open }
---

# Multiplicative full intuitionistic linear logic

This entry adds to [IMLL(⊸,⊗)](imll.md) a multiplicative disjunction ⅋, the par, with its unit ⊥, while keeping the logic intuitionistic. It stands to IMLL(⊸,⊗) as [IPL(→,∧,∨)](ipl.md) stands to [IPL(→,∧)](ipl-imp-conj.md), and it completes the table of multiplicative systems. Full intuitionistic linear logic (FILL) was introduced by Hyland and de Paiva [@hylanddepaiva1993]. Its point is that ⅋ is a connective in its own right: without an involutive negation it cannot be defined from ⊸ and ⊥, so the three connectives ⊸, ⊗ and ⅋ are independent, unlike in classical linear logic.

## Logic

Formulas are given by

$$
A, B ::= p \mid A \multimap B \mid A \otimes B \mid A \mathbin{⅋} B \mid \mathrm{I} \mid \bot
$$

where p ranges over propositional atoms, and negation is defined as A ⊸ ⊥. Sequents have the form Γ ⊢ Δ with Γ and Δ finite multisets of formulas, so that ⅋ can be introduced on the right. The rules for ⊗ and I on the left and for ⅋ and ⊥ on the right act on one side of the sequent only, while ⊗ on the right, ⅋ on the left and ⊸ on the left split both contexts between two premises. The rules are in @fig-fill-mult-rules.

::: {#fig-fill-mult-rules .rules}
$$
\begin{prooftree}
\AxiomC{$\Gamma, A, B \vdash \Delta$}
\RightLabel{$\otimes\mathrm{L}$}
\UnaryInfC{$\Gamma, A \otimes B \vdash \Delta$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash A, \Delta$}
\AxiomC{$\Gamma' \vdash B, \Delta'$}
\RightLabel{$\otimes\mathrm{R}$}
\BinaryInfC{$\Gamma, \Gamma' \vdash A \otimes B, \Delta, \Delta'$}
\end{prooftree}
$$

$$
\begin{prooftree}
\AxiomC{$\Gamma, A \vdash \Delta$}
\AxiomC{$\Gamma', B \vdash \Delta'$}
\RightLabel{$\mathbin{⅋}\mathrm{L}$}
\BinaryInfC{$\Gamma, \Gamma', A \mathbin{⅋} B \vdash \Delta, \Delta'$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash A, B, \Delta$}
\RightLabel{$\mathbin{⅋}\mathrm{R}$}
\UnaryInfC{$\Gamma \vdash A \mathbin{⅋} B, \Delta$}
\end{prooftree}
$$

$$
\begin{prooftree}
\AxiomC{$\Gamma \vdash A, \Delta$}
\AxiomC{$\Gamma', B \vdash \Delta'$}
\RightLabel{$\multimap\mathrm{L}$}
\BinaryInfC{$\Gamma, \Gamma', A \multimap B \vdash \Delta, \Delta'$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma, A \vdash B, \Delta$}
\RightLabel{$\multimap\mathrm{R}^{*}$}
\UnaryInfC{$\Gamma \vdash A \multimap B, \Delta$}
\end{prooftree}
$$

$$
\begin{prooftree}
\AxiomC{$\Gamma \vdash \Delta$}
\RightLabel{$\mathrm{IL}$}
\UnaryInfC{$\Gamma, \mathrm{I} \vdash \Delta$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{}
\RightLabel{$\mathrm{IR}$}
\UnaryInfC{$\vdash \mathrm{I}$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{}
\RightLabel{$\bot\mathrm{L}$}
\UnaryInfC{$\bot \vdash$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash \Delta$}
\RightLabel{$\bot\mathrm{R}$}
\UnaryInfC{$\Gamma \vdash \bot, \Delta$}
\end{prooftree}
$$

Sequent calculus for multiplicative FILL, together with the axiom A ⊢ A and cut. The rule marked * carries the proviso explained below.
:::


The intuitionistic character of the logic is carried by the right rule for linear implication, which passes from Γ, A ⊢ B, Δ to Γ ⊢ A ⊸ B, Δ only when no formula of Δ depends on the hypothesis A. In the original formulation this proviso was stated with a term assignment, and Bierman showed that cut elimination fails for it [@bierman1996]. Bräuner and de Paiva gave a formulation that tracks the dependencies between hypotheses and conclusions directly, with dependency relations, and proved cut elimination for it [@braunerdepaiva1998]. Exchange is the only [structural rule](../INTRODUCTION.md#structural-rules) that holds; weakening and contraction are absent.

## Type theory

Proofs with several conclusions need terms with several outputs. Hyland and de Paiva gave a term assignment in which a sequent is decorated with a list of terms, one for each conclusion, and the proviso on the right rule for ⊸ becomes a condition on free variables [@hylanddepaiva1993]. Eades and de Paiva revisited this calculus and the dependency-relation formulation, and gave a cut-elimination proof for it [@eadesdepaiva2016]. The equations of the calculus and their decidability are recorded here as open.

## Algebra

The ordered models are lineales [@hylanddepaiva1991] with a second commutative monoid structure (⅋, ⊥), monotone in both arguments and related to the tensor by the linear distributivity a ⊗ (b ⅋ c) ≤ (a ⊗ b) ⅋ c. There is no requirement that the negation a ⊸ ⊥ be an involution, and this is what separates these structures from the ordered models of classical multiplicative linear logic, where ⅋ is determined by ⊗ and negation. These structures do not seem to have a standard name in the algebraic literature, and algebraizability is recorded as open.

## Category

The categorical models are symmetric monoidal closed categories with a second symmetric monoidal structure (⅋, ⊥) and natural maps A ⊗ (B ⅋ C) → (A ⊗ B) ⅋ C, the linear distributions. Categories with two monoidal structures related in this way are the weakly distributive categories of Cockett and Seely [@cockettseely1997], now usually called linearly distributive categories. A model of the logic need not be *-autonomous, which would force ⅋ to be the dual of ⊗, and the interest of the logic lies in the models where it is not.

## Correspondence

Only some maps of the square are settled. Between logic and type theory the term assignment gives a correspondence between sequent proofs and terms, recorded as partial because the equations on terms have not been fixed here. Between type theory and category the free model is not yet recorded. Between category and algebra the map is the posetal reflection, since a preorder with the structure above is exactly an ordered model. Between logic and algebra, soundness and completeness for the ordered models and the status of algebraizability are recorded as open.

## References

::: {#refs}
:::
