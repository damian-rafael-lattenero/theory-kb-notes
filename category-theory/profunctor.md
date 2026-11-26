# Profunctor — `profunctor`

> **Denotes.** A functor from the opposite of one category times another into `Set`: a proof-relevant relation between objects, contravariant in what it receives and covariant in what it produces.

**Tier:** 2 · **Book ficha:** `H15` · **Canon note:** `composition`

## The shape

- Data: categories `C`, `D`; a functor `p : C^op × D → Set`.
- For `f : c → a` in `C` and `g : b → d` in `D`: `p a b → p c d`.
- "if we have a proof that `a` is related to `b`, then we get the proof that `c` is related to `d`, as long as there is a morphism from `c` to `a` and another from `b` to `d`."
- Composition: `(q ∘ p) a b = ∫^c p c a × q b c` — through an intermediary object.
- Unit: "The unit of so defined composition is the hom-functor".
- Both laws "hold only up to natural isomorphism".

```
c ──p──▶ a ──q──▶ b        p c a : the proofs that c is related to a
└───── q ∘ p ─────▶ b      one summand per intermediary a
```

"if the target category is `Set`, such a beast is called a *profunctor*". In the bicategory `Prof`
"0-cells are categories, 1-cells are profunctors, and 2-cells are natural transformations".

## It comes down to Haskell

```haskell
class Profunctor p where
  dimap :: (a -> b) -> (c -> d) -> p b c -> p a d
  dimap f g = lmap f . rmap g
  lmap :: (a -> b) -> p b c -> p a c
  lmap f = dimap f id
  rmap :: (b -> c) -> p a b -> p a c
  rmap = dimap id
instance Profunctor (->) where
  dimap ab cd bc = cd . bc . ab
```

`dimap` "lifts a pair of functions", the first against the arrow. The encoding only approximates the
mathematics — "to first approximation, Haskell types are sets" — and the Typeclassopedia has no
`Profunctor` section. "Profunctors play an important role in the Haskell `lens` library and in the
`arrow` library."

## The trap

Reading `p a b` as a function `a → b`. For `(->)`, `dimap ab cd bc = cd . bc . ab`: the first argument
is pre-composed, so `p b c -> p a c` needs an `a -> b`, not a `b -> a`.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: profunctor or `dimap` in the Kotlin and Arrow pages read). Arrow documents wrapper types: `A?`, `Option<A>`, `Result<A>`, `Either<E, A>`, `Ior<E, A>`. | Arrow, Wrapper types |
| TypeScript | monocle-ts documents composition of accessors: "`compose` takes two `Lenses`, one from `A` to `B` and another one from `B` to `C` and creates a third `Lens` from `A` to `C`." The page names no underlying abstraction. | monocle-ts |
| Nushell | no documented instance found (query: `grep -rli "profunctor" book lang-guide commands/docs` — 0 files). The nearest documented shape is a filter that takes a condition: `where`, "Filter values of an input list based on a condition." | `where` |
| Scala | cats: `Kleisli[F[_], A, B]` is "a wrapper around the function `A => F[B]`"; its instances "often fix the input type (and the `F[_]`) and leave the output type free". | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Databases | Schemas, instances, change-of-schema functors and queries "fit into a single double categorical structure called a proarrow equipment (a.k.a. framed bicategory)". | Schultz, Spivak, Vasilakopoulou & Wisnesky, abstract |
| Data access | "The framework is based around the notion of profunctors, a flexible generalization of functions." The features it needs are "higher-order functions", "parametrized types" and "some mechanism for separating interfaces from implementations"; "languages such as Java, C#, or Scala that provide the necessary features should work just as well". | Pickering, Gibbons & Wu, abstract |
| Interaction | A morphism of polynomial functors is "a *dependent lens*, or a *lens* for short"; the book's next section models an interaction with one. | Spivak & Niu, part 1 |

## Sources

- Milewski, *Category Theory for Programmers*, «Functoriality» (Profunctors), «Ends and Coends» (Profunctor Composition), «Monads, Monoids, and Categories» — `../../official/milewski-ctfp/english/part1/ch08.md`, `../../official/milewski-ctfp/english/part3/ch10.md`, `../../official/milewski-ctfp/english/part3/ch15.md`
- Spivak & Niu, *Polynomial Functors*, part 1 («The category of polynomial functors») — `../../official/poly-book/P1-Polynomials.tex`
- Typeclassopedia (no `Profunctor` section; checked by a search of the mirror) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- Schultz, Spivak, Vasilakopoulou & Wisnesky, *Algebraic Databases* — https://arxiv.org/abs/1602.03501 (read 2026-11-26)
- Pickering, Gibbons & Wu, *Profunctor Optics: Modular Data Accessors* — https://arxiv.org/abs/1703.10857 (read 2026-11-26)
- Arrow, Wrapper types — https://arrow-kt.io/learn/typed-errors/wrappers/ (read 2026-11-26)
- monocle-ts — https://gcanti.github.io/monocle-ts/ (read 2026-11-26)
- Nushell, `where` — `nushell-kb/official/commands/docs/where.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
