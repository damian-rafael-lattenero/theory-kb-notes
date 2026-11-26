# Kan extension — `kan-extension`

> **Denotes.** The best way to extend a functor along another: a universal functor on the larger domain that agrees with the original where it was defined, left and right versions being the two adjoints of precomposition.

**Tier:** 2 · **Book ficha:** `H13` · **Canon note:** `free-monad-tagless-final`

## The shape

- Data: functors `K : I → A` and `D : I → C`.
- Left Kan extension: `Lan_K D : A → C` with a unit `η : D → Lan_K D ∘ K`, universal among such.
- Right Kan extension: `Ran_K D : A → C` with `ε : Ran_K D ∘ K → D`; every `F'` with `ε' : F' ∘ K → D` gets a unique `σ : F' → Ran_K D` with `ε' = ε · (σ ∘ K)`.
- `[A, C](Lan_K D, F') ≅ [I, C](D, F' ∘ K)`
- `Ran_K I_C ⊣ K ⊣ Lan_K I_C`
- Formula: `Lan_K D a = ∫^i A(K i, a) × D i`

```
I ────K────▶ A          D goes from I;  Lan_K D and Ran_K D go from A
│            │          η : D → Lan_K D ∘ K          ε : Ran_K D ∘ K → D
└────D─────▶ C ◀─ Lan_K D ─   (one way each: neither is an equality)
```

"the left Kan extension is the left adjoint, and the right Kan extension is the right adjoint of the
precomposition with `K`." "There is a saying that all concepts are Kan extensions and, indeed, you can
use Kan extensions to derive limits, colimits, adjunctions, monads, the Yoneda lemma, and much more."

## It comes down to Haskell

```haskell
newtype Ran k d a = Ran (forall i. (a -> k i) -> d i)
data Lan k d a = forall i. Lan (k i -> a) (d i)
data FreeF f a = forall i. FMap (i -> a) (f i)       -- "a free functor based on f"
```

"We replace the end with the universal quantifier, and hom-sets with function types." The free
functor "fakes the lifting of a function by recording both the function and its argument". The
encoding only approximates the mathematics: "in Haskell, we cannot express monoidal laws, but the
following is a decent approximation of the resulting free functor"; the mirrored manuals have no
text on Kan extensions, and nothing ties them to the free monad the Canon names.

## The trap

Expecting `Lan_K D ∘ K = D`. The definition gives one arrow, the unit `η : D → Lan_K D ∘ K`, and its
universality; the composite is not `D`, and for `Ran_K D` the arrow points the other way,
`ε : Ran_K D ∘ K → D`.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: Kan extension, `Ran` or `Lan` in the Arrow pages read). | Arrow, Typed errors |
| TypeScript | no documented instance found (query: Kan extension in the Effect and fp-ts pages read). fp-ts documents emulated higher-kinded types, "which TypeScript doesn't support natively". | fp-ts |
| Nushell | no documented instance found (query: `grep -rli "kan extension" book lang-guide commands/docs` — 0 files). The nearest documented command is `merge`: "Merge the input with a record or table, overwriting values in matching columns." | `merge` |
| Scala | cats: `Kleisli[F[_], A, B]` is "a wrapper around the function `A => F[B]`"; the page documents no construction named as an extension along a functor. | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Agent memory across a schema change | "Discovery is instead a verified regime transition `u: S_b -> S_b'`: old artifacts are preserved, transported by the left Kan extension `Lan_u I_t`, and compared with the post-transition state to identify residual content beyond functorial transport." | Buehler, abstract |
| Schema migration | "morphisms of schemas induce three 'data migration functors', which translate instances from one schema to the other in canonical ways. These functors parameterize projections, unions, and joins over all tables simultaneously". The abstract does not say whether the three are Kan extensions — an open thread. | Spivak, abstract |

## Sources

- Milewski, *Category Theory for Programmers*, «Kan Extensions», «Monads, Monoids, and Categories» — `../../official/milewski-ctfp/english/part3/ch11.md`, `../../official/milewski-ctfp/english/part3/ch15.md`
- What I Wish I Knew When Learning Haskell, `10-advanced-monads` (the free monad the Canon names; no Kan extension in the mirror) — `haskell-kb/official/wiwinwlh/src/10-advanced-monads/free_impl.hs`
- Buehler, *Self-Revising Discovery Systems for Science* — https://arxiv.org/abs/2606.01444 (read 2026-11-26)
- Spivak, *Functorial Data Migration* — https://arxiv.org/abs/1009.1166 (read 2026-11-26)
- Arrow, Typed errors — https://arrow-kt.io/learn/typed-errors/ (read 2026-11-26)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Nushell, `merge` — `nushell-kb/official/commands/docs/merge.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
