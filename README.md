# a-crouzeixs-conjecture-ai-assisted-proof

Partial Lean 4 (v4.37.1) formalization of Crouzeix’s conjecture, with verified normal-operator and affine cases, numerical range estimates, and cyclic restriction lemmas. The general bound remains unproved.

> [!NOTE]
> **Verification Status: Partial Progress** — `8` declaration(s) verified by Lean `4.37.1`, `1` proof draft(s) included, and `5` open goal(s) documented below.

## Mathematical Goal

please run a proof for the crouzeixs conjecture and then see if it covers with what has been posted online.
Follow-up: go ahead and do it, you have a lean editor, start running the foralization and its lemmas please.

- **Assumptions:** Complex inner product space. M ≥ 0 bounds |p| on the numerical range.
- **Conventions:** Use continuous linear maps, operator norm and polynomial aeval.
- **Reference:** https://arxiv.org/abs/2608.23691
- **Toolchain:** Lean `4.37.1` · Exported `2026-12-24` via Proofdesk

## What Has Been Achieved

Crouzeix’s conjecture asserts that for a linear operator $A$ on a finite-dimensional complex inner product space and a complex polynomial $p$, if $|p(z)| \le M$ throughout the numerical range $W(A)$, with $M \ge 0$, then $\|p(A)\| \le 2M$.

**Machine-checked in Lean 4 (8 declarations)**
- Proved spectral inclusion $\sigma(A) \subseteq W(A)$ in finite dimensions and the general numerical radius estimate $\|T\| \le 2w(T)$.
- Proved the stronger bound $\|p(A)\| \le M$ for finite-dimensional normal operators and the bound $\|aA+bI\| \le 2M$ for affine functions, the latter without a finite-dimensional assumption.
- Constructed cyclic invariant restrictions, proved that they inherit the numerical range bound, and verified compatibility with operator powers and the addition step for polynomial evaluation.

**Uncompiled draft** — `crouzeix_affine_polynomial` reformulates the verified affine operator estimate using polynomial evaluation. This declaration has not been checked by Lean.

**Remaining open goals** — Prove restriction compatibility for monomials and arbitrary polynomials, combine the normal and affine cases, establish the conditional reduction to cyclic nonnormal operators with non-affine polynomials, and prove the general bound `crouzeix_general`. The full conjecture remains unverified in this development, and correspondence with the [referenced preprint](https://arxiv.org/abs/2608.23691) has not been established.

## Exported Declarations (`FormalProof/Proofs.lean`)

| Declaration | Kind | Status | Audited Axioms |
| --- | --- | --- | --- |
| `spectrum_in_numerical_range` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `norm_le_twice_numerical_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_crouzeix_submodule_pow_apply` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `aux_crouzeix_submodule_aeval_add_apply` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `crouzeix_submodule_numerical_bound` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `crouzeix_cyclic_restriction_exists` | Lemma | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `crouzeix_normal_bound` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `crouzeix_affine_bound` | Case | Verified by Lean ✓ | `Classical.choice`, `Quot.sound`, `propext` |
| `crouzeix_affine_polynomial` | Case | Draft included | run `lake build` |

## Remaining Open Goals

### `aux_crouzeix_submodule_aeval_monomial_apply` (Lemma)
```lean
theorem aux_crouzeix_submodule_aeval_monomial_apply {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] (S : Submodule ℂ E) (A : E →L[ℂ] E) (B : S →L[ℂ] S) (hB : ∀ u : S, (↑(B u) : E) = A (↑u : E)) (n : ℕ) (a : ℂ) (u : S) : (↑((Polynomial.aeval B (Polynomial.monomial n a)) u) : E) = (Polynomial.aeval A (Polynomial.monomial n a)) (↑u : E)
```

### `crouzeix_submodule_aeval_apply` (Lemma)
```lean
theorem crouzeix_submodule_aeval_apply {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] (S : Submodule ℂ E) (A : E →L[ℂ] E) (B : S →L[ℂ] S) (hB : ∀ u : S, (↑(B u) : E) = A (↑u : E)) (p : Polynomial ℂ) (u : S) : (↑((Polynomial.aeval B p) u) : E) = (Polynomial.aeval A p) (↑u : E)
```

### `crouzeix_bound_of_normal_or_affine` (Lemma)
```lean
theorem crouzeix_bound_of_normal_or_affine {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [FiniteDimensional ℂ E] [CompleteSpace E] (A : E →L[ℂ] E) (p : Polynomial ℂ) (M : ℝ) (hM : 0 ≤ M) (h : ∀ x : E, ‖x‖ = 1 → ‖p.eval (inner ℂ x (A x))‖ ≤ M) (hcase : IsStarNormal A ∨ (∃ a b : ℂ, p = Polynomial.C a * Polynomial.X + Polynomial.C b)) : ‖Polynomial.aeval A p‖ ≤ 2 * M
```

### `crouzeix_reduce_to_cyclic_nonnormal` (Lemma)
```lean
theorem crouzeix_reduce_to_cyclic_nonnormal {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E] [FiniteDimensional ℂ E] [CompleteSpace E] (A : E →L[ℂ] E) (p : Polynomial ℂ) (M : ℝ) (hM : 0 ≤ M) (h : ∀ x : E, ‖x‖ = 1 → ‖p.eval (inner ℂ x (A x))‖ ≤ M) (hcyclic : ∀ (S : Submodule ℂ E) [CompleteSpace S] (B : S →L[ℂ] S), (∀ u : S, (↑(B u) : E) = A (↑u : E)) → (∃ u : S, Submodule.span ℂ (Set.range (fun n : ℕ => (B ^ n) u)) = ⊤) → (¬ IsStarNormal B) → (¬ ∃ a b : ℂ, p = Polynomial.C a * Polynomial.X + Polynomial.C b) → (∀ u : S, ‖u‖ = 1 → ‖p.eval (inner ℂ u (B u))‖ ≤ M) → ‖Polynomial.aeval B p‖ ≤ 2 * M) : ‖Polynomial.aeval A p‖ ≤ 2 * M
```

### `crouzeix_general` (Target)
```lean
theorem crouzeix_general
    {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℂ E]
    [FiniteDimensional ℂ E] [CompleteSpace E]
    (A : E →L[ℂ] E) (p : Polynomial ℂ)
    (M : ℝ) (hM : 0 ≤ M)
    (h : ∀ x : E, ‖x‖ = 1 → ‖p.eval (inner ℂ x (A x))‖ ≤ M) :
    ‖Polynomial.aeval A p‖ ≤ 2 * M
```

## Reproducing Verification Locally

Install [elan](https://github.com/leanprover/elan), clone this repository, and run:

```bash
lake exe cache get
lake build
```
