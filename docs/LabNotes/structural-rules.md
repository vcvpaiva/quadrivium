---
title: "Structural Rules Categorically"
author: "Valeria de Paiva"
bibliography: ../../references.bib
---

The entries of the atlas record which structural rules a logic has, and the linear entries are the ones where this choice changes the connectives themselves. This note explains what exchange, weakening and contraction are on the categorical facet, and why removing weakening and contraction gives linear logic two versions of the rules for conjunction and for truth, an additive one and a multiplicative one. The facts are standard, going back to Girard's paper on linear logic [@girard1987], and a freely available account of the proof theory is in Girard, Lafont and Taylor's *Proofs and Types* [@girardlafonttaylor1989]; what the note adds is to put the proof-theoretic and the categorical sides next to each other.

Sequents have the form Γ ⊢ A, with Γ a finite list of formulas and A a single formula, so everything below is intuitionistic. The three structural rules are exchange, weakening and contraction, and exchange is kept throughout the note, so that contexts can be read as multisets:

$$
\begin{prooftree}
\AxiomC{$\Gamma, A, B, \Delta \vdash C$}
\RightLabel{$\mathrm{Ex}$}
\UnaryInfC{$\Gamma, B, A, \Delta \vdash C$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash C$}
\RightLabel{$\mathrm{W}$}
\UnaryInfC{$\Gamma, A \vdash C$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma, A, A \vdash C$}
\RightLabel{$\mathrm{C}$}
\UnaryInfC{$\Gamma, A \vdash C$}
\end{prooftree}
$$

## Sharing and splitting contexts

A rule with two premises has to say what happens to the hypotheses of each premise, and there are two choices. The premises may share one context, which then appears once in the conclusion, or they may have separate contexts, which are put together in the conclusion. For the right rule of conjunction this gives

$$
\begin{prooftree}
\AxiomC{$\Gamma \vdash A$}
\AxiomC{$\Gamma \vdash B$}
\RightLabel{additive}
\BinaryInfC{$\Gamma \vdash A \land B$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash A$}
\AxiomC{$\Delta \vdash B$}
\RightLabel{multiplicative}
\BinaryInfC{$\Gamma, \Delta \vdash A \land B$}
\end{prooftree}
$$

and the left rules come in the same two versions. The additive left rules use one of the two conjuncts, and the multiplicative left rule uses both at once:

$$
\begin{prooftree}
\AxiomC{$\Gamma, A \vdash C$}
\RightLabel{additive}
\UnaryInfC{$\Gamma, A \land B \vdash C$}
\end{prooftree}
\qquad
\begin{prooftree}
\AxiomC{$\Gamma, B \vdash C$}
\RightLabel{additive}
\UnaryInfC{$\Gamma, A \land B \vdash C$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$\Gamma, A, B \vdash C$}
\RightLabel{multiplicative}
\UnaryInfC{$\Gamma, A \land B \vdash C$}
\end{prooftree}
$$

The units follow the same pattern. The additive truth ⊤ has the right rule Γ ⊢ ⊤ for every context Γ and no left rule, while the multiplicative truth I has the right rule ⊢ I, with empty context, and the left rule passing from Γ ⊢ C to Γ, I ⊢ C.

In intuitionistic logic the two versions are interderivable, and each direction uses exactly one structural rule. For the right rules, the additive rule follows from the multiplicative one by contraction, and the multiplicative rule follows from the additive one by weakening, where W\* and C\* stand for weakening or contraction applied once for each formula of the context:

$$
\begin{prooftree}
\AxiomC{$\Gamma \vdash A$}
\AxiomC{$\Gamma \vdash B$}
\RightLabel{$\land_m\mathrm{R}$}
\BinaryInfC{$\Gamma, \Gamma \vdash A \land B$}
\RightLabel{$\mathrm{C}$}
\UnaryInfC{$\Gamma \vdash A \land B$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash A$}
\RightLabel{$\mathrm{W}$}
\UnaryInfC{$\Gamma, \Delta \vdash A$}
\AxiomC{$\Delta \vdash B$}
\RightLabel{$\mathrm{W}^{*}$}
\UnaryInfC{$\Gamma, \Delta \vdash B$}
\RightLabel{$\land_a\mathrm{R}$}
\BinaryInfC{$\Gamma, \Delta \vdash A \land B$}
\end{prooftree}
$$

On the left the roles of the two structural rules are the same. Weakening gives the additive left rules from the multiplicative one, and two additive steps followed by contraction give the multiplicative left rule:

$$
\begin{prooftree}
\AxiomC{$\Gamma, A \vdash C$}
\RightLabel{$\mathrm{W}$}
\UnaryInfC{$\Gamma, A, B \vdash C$}
\RightLabel{$\land_m\mathrm{L}$}
\UnaryInfC{$\Gamma, A \land B \vdash C$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$\Gamma, A, B \vdash C$}
\RightLabel{$\land_a\mathrm{L}_1$}
\UnaryInfC{$\Gamma, A \land B, B \vdash C$}
\RightLabel{$\land_a\mathrm{L}_2$}
\UnaryInfC{$\Gamma, A \land B, A \land B \vdash C$}
\RightLabel{$\mathrm{C}$}
\UnaryInfC{$\Gamma, A \land B \vdash C$}
\end{prooftree}
$$

For the units only weakening is needed. Weakening applied to the axiom for I gives the rule for ⊤ in every context, and it also gives the left rule for I when I is read as ⊤, while the right rule for I is the instance of the rule for ⊤ with empty context:

$$
\begin{prooftree}
\AxiomC{}
\RightLabel{$\mathrm{I}\mathrm{R}$}
\UnaryInfC{$\vdash \mathrm{I}$}
\RightLabel{$\mathrm{W}^{*}$}
\UnaryInfC{$\Gamma \vdash \mathrm{I}$}
\end{prooftree}
\qquad\qquad
\begin{prooftree}
\AxiomC{$\Gamma \vdash C$}
\RightLabel{$\mathrm{W}$}
\UnaryInfC{$\Gamma, \top \vdash C$}
\end{prooftree}
$$

Without weakening and contraction none of these derivations goes through, and the two versions of the rules define two different connectives. Linear logic keeps both and gives them different names: the additive conjunction (called 'with') A & B with unit ⊤, and the multiplicative conjunction, or tensor, A ⊗ B with unit I [@girard1987]. The [IMLL entry](../../entries/imll.md) has only the multiplicative ones, and the IMLL(⊸) entry has neither.

## The categorical reading

In a categorical model a proof of A₁, …, Aₙ ⊢ B is a morphism A₁ ⊗ ⋯ ⊗ Aₙ → B, where ⊗ is the tensor of a symmetric monoidal category and the empty context is the unit I. The structural rules then become families of morphisms. Exchange is the symmetry A ⊗ B → B ⊗ A, weakening is a map A → I for each object A, and contraction is a map A → A ⊗ A. Cut is composition, so the requirement that the structural rules commute with cut and with the logical rules, which is what cut elimination needs, becomes the requirement that these families be natural.

The two versions of the rules for conjunction are then two different kinds of categorical structure. The additive conjunction is a product. Its right rule is the pairing that the universal property of the product provides, taking f : Γ → A and g : Γ → B to ⟨f, g⟩ : Γ → A & B, and its left rules are composition with the two projections. The additive truth ⊤ is the terminal object, whose universal property is exactly the rule Γ ⊢ ⊤ for every Γ. The multiplicative conjunction is instead the tensor itself. Its right rule is functoriality, taking f : Γ → A and g : Δ → B to f ⊗ g : Γ ⊗ Δ → A ⊗ B, and its left rule says that a proof from two hypotheses A and B is the same as a proof from the single hypothesis A ⊗ B, which holds by the definition of the interpretation of contexts.

The derivations of the previous section have categorical counterparts. When every object A carries maps e : A → I and d : A → A ⊗ A, the map (f ⊗ g) ∘ d : Γ → A ⊗ B pairs f and g, which is contraction used as on the proof-theoretic side. Conversely the maps e give projections Γ ⊗ Δ → Γ and Γ ⊗ Δ → Δ, discarding one factor and removing the unit, and composing f and g with these projections before pairing recovers the tensor of f and g, which is weakening used as before. Fox's theorem makes this precise [@fox1976]: a symmetric monoidal category in which every object carries a commutative comonoid structure (e, d), natural in the object and compatible with the tensor, is cartesian, with the tensor as product and the unit I as terminal object. Weakening and contraction for all formulas are therefore exactly what makes the two conjunctions the same.

Without that structure products and tensors are unrelated, and a model of linear logic may have both. The category of vector spaces over a field is a symmetric monoidal closed category with the usual tensor product, and it also has products, the direct sums. The two are different: if A and B have dimensions m and n, then A ⊗ B has dimension mn and A & B has dimension m + n, so for instance the tensor of a space with the field is the space itself, while their product has one more dimension. The multiplicative unit is the field, of dimension one, and the terminal object is the zero space.

## Implication and disjunction

Implication does not split in the same way, and the categorical reading explains why. The right rule for implication has a single premise, passing from Γ, A ⊢ B to Γ ⊢ A ⊸ B, and it moves A across the comma, which is interpreted by the tensor. Categorically the linear implication A ⊸ B is a right adjoint to the functor − ⊗ A, so there is one implication for each kind of conjunction that has a right adjoint. An additive implication would be a right adjoint to − & A, and the existence of that adjoint is cartesian closure, which a model of linear logic need not have. In vector spaces the functor − × A does not preserve the initial object, since the product of the zero space with A is A itself, so it is not a left adjoint. Linear logic accordingly has only the multiplicative implication, and the elimination rule for ⊸ splits its context between the two premises, as the tensor does.

The left rule for disjunction, passing from Γ, A ⊢ C and Γ, B ⊢ C to Γ, A ⊕ B ⊢ C, shares its context between the premises and is nevertheless valid in intuitionistic linear logic without contraction. Categorically A ⊕ B is a coproduct, and the shared context is justified by closure rather than by any structural rule: the functor Γ ⊗ − is a left adjoint, so it preserves coproducts, and Γ ⊗ (A ⊕ B) is the coproduct of Γ ⊗ A and Γ ⊗ B. A multiplicative disjunction, the par of classical linear logic, needs sequents with several conclusions, and so it lies outside the intuitionistic systems of the atlas.

## The modalities

Linear logic does not give up weakening and contraction altogether; it confines them to formulas marked by the modality !. The rules of dereliction and promotion make ! a comonad, and weakening and contraction for !A make each !A a commutative comonoid. By the argument of the previous sections the two versions of the conjunction rules agree on such formulas, and this agreement is expressed by Girard's isomorphisms, between !(A & B) and !A ⊗ !B and between !⊤ and I, which say that the modality takes the additive conjunction to the multiplicative one and the additive truth to the multiplicative unit [@girard1987]. Categorically, ! takes products to tensors. The conditions on a symmetric monoidal closed category with a comonad that make this work for proofs, and not only for provability, were worked out after Girard by Bierman in his thesis [@bierman1994], building on joint work with Benton, Hyland and de Paiva [@bentonetal1993].

These isomorphisms are what lets intuitionistic logic be recovered inside linear logic. Under Girard's translation an intuitionistic implication A → B becomes !A ⊸ B, and conjunction becomes the additive conjunction, so a context of intuitionistic hypotheses becomes a context of !-formulas, where weakening and contraction are available again. Linear logic keeps both versions of the rules because the distinction between them carries information, and the modality records exactly where the distinction can be forgotten.

## Conclusions

The note has shown that each passage between the additive and the multiplicative version of the conjunction rules uses exactly one of weakening and contraction, so that linear logic, which has neither, has two conjunctions and two truths. On the categorical facet the additive rules are the universal property of a product and of a terminal object, the multiplicative rules are the tensor and its unit, and Fox's theorem identifies the two exactly when every object is a natural commutative comonoid. The same reading explains why there is only one implication, since only the tensor is required to have a right adjoint, and why the additive disjunction shares its context without contraction, since the tensor preserves coproducts.

For the atlas this means that the `structural_rules` field of an entry also decides which conjunctions the entry can have. An entry with all three structural rules has one conjunction, which is a product, while an entry with exchange alone has to say separately whether it has the tensor, the additive conjunction or both, and the IMLL entry and a future entry for its additive extension differ exactly in this.

## References

::: {#refs}
:::
