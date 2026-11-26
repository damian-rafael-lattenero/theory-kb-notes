# Adjunction — `adjunction`

> **Denotes.** A pair of functors going opposite ways, tied by a unit and a counit whose round trips are identity: the most general form of "a unique factorizing morphism", held for all objects at once.

**Tier:** 1 · **Book ficha:** `H05` · **Canon note:** `currying`

## The shape

- Data: functors `L : D → C` and `R : C → D`; notation `L ⊣ R`.
- Unit: `η : I_D → R ∘ L`
- Counit: `ε : L ∘ R → I_C`
- `ε_{L d} ∘ L η_d = id_{L d}`
- `R ε_c ∘ η_{R c} = id_{R c}`
- Hom-set form: `C(L d, c) ≅ D(d, R c)`, "natural both in `d` and `c`"

```
z × a ──g──▶ b   ⟷   z ──h──▶ (a ⇒ b)          (−×a) ⊣ (−)^a     eval = counit
Mon(F x, m) ≅ Set(x, U m)                       free ⊣ forgetful
```

"For any other object `z` with a morphism `g : z × a → b` there is a unique morphism `h : z → (a ⇒ b)`":
one adjunction, every object at once. "Adjunction is even weaker than equivalence": the two reversed
maps, `R ∘ L → I_D` and `I_C → L ∘ R`, exist "not necessarily". "if a functor has an adjoint, this
adjoint is unique up to isomorphism." Every pair of adjoint functors defines a monad and a comonad.

## It comes down to Haskell

```haskell
class (Functor f, Representable u) => Adjunction f u | f -> u, u -> f where
  unit :: a -> u (f a)
  counit :: f (u a) -> a
curry :: ((a, b) -> c) -> (a -> b -> c)
curry f a b = f (a, b)
```

"Unit is known as `return` (or `pure`...)" and "counit as `extract`". The encoding only approximates
the mathematics: monads "only rarely" get factorized into adjoint functors, "because those functors
would normally take us out of `Hask`"; the class above is for endofunctors. The Typeclassopedia has no
`Adjunction` section, so the mirrored manuals document neither the class nor its laws.

## The trap

Expecting a round trip. From a monoid `m`, the free monoid on its elements is bigger: "In a free
monoid, `2 * 3` is not `6` — it's a new element `[2, 3]`". The unit sends `m` into that and the counit
folds it back; nothing says the first leg loses nothing. One direction each, and only the two
triangles are identity.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: adjunction, free/forgetful or curry in the Arrow pages read — typed-errors, wrappers, either-and-ior). Arrow documents two routes to the same result type: the `Raise` DSL and wrapper types, "simple ways to move from one style to the other". | Arrow, Typed errors |
| TypeScript | no documented instance found (query: adjunction in the Effect and fp-ts pages read). Effect documents tools "to simplify the management of dependencies, including `Tag`, `Context`, and `Layer`". | Effect vs fp-ts |
| Nushell | no documented instance found (query: `grep -ri "adjunction\|curry"` in `book`, `lang-guide`, `commands/docs` — no hit). The closure page documents capture: a closure "closes over (i.e., uses) variables from outside its scope". | Closure |
| Scala | cats gives `Kleisli` a reader-style motive: "several functions which depend on some environment and want a nice way to compose these functions to ensure they all receive the same environment". | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Applied category theory | Seven Sketches pairs applications "such as databases, electric circuits, or dynamical systems" with "a categorical structure, such as adjoint functors, enriched categories, or toposes". | Fong & Spivak, abstract |
| Reading a design | "Every time you hear the statement that there is some unique morphism, which factorizes some construction, you should think of it as a mapping of some set to a hom-set." A universal construction is local; adjunctions "are defined globally — for all hom-sets". | Milewski, part 3 ch. 2 |
| Deferred evaluation | A free object does not operate: it accumulates arguments, "and only at the end apply an operator". Milewski's example: "accumulate whole expression trees before evaluating them", as in matrix calculus, "where eager evaluation would lead to lots of allocations of temporary arrays". | Milewski, part 3 ch. 3 |

## Sources

- Milewski, *Category Theory for Programmers*, «Adjunctions», «Free/Forgetful Adjunctions», «Function Types» — `../../official/milewski-ctfp/english/part3/ch02.md`, `../../official/milewski-ctfp/english/part3/ch03.md`, `../../official/milewski-ctfp/english/part1/ch09.md`
- Typeclassopedia (no `Adjunction` section; checked by a search of the mirror) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- LYAH, «Higher order functions» (Curried functions) — `haskell-kb/official/lyah/source_md/higher-order-functions.md`
- Not covered by the mirrored manuals — bibliography: Leinster, *Basic Category Theory* (abstract only this pass) — https://arxiv.org/abs/1612.09375 (read 2026-11-26)
- Arrow, Typed errors — https://arrow-kt.io/learn/typed-errors/ (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
- Nushell language guide, Closure — `nushell-kb/official/lang-guide/chapters/types/basic_types/closure.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
- Fong & Spivak, *Seven Sketches in Compositionality* — https://arxiv.org/abs/1803.05316 (read 2026-11-26)
