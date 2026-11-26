# Contravariant functor — `contravariant-functor`

> **Denotes.** A functor that reverses arrows: it maps an arrow of the source to an arrow between the images in the opposite direction, which is what a consumer of inputs does.

**Tier:** 2 · **Book ficha:** `H14` · **Canon note:** `functor`

## The shape

- Data: categories `C`, `D`; a mapping `G` on objects and arrows.
- `f : b → a` in `C` gives `G f : G a → G b` in `D` — "(b → a) → (G a → G b)"
- Laws: those of `functor`, read in the opposite category, since "a contravariant functor is just a regular functor from the opposite category": `F : C^op → D`.
- `G id_a = id_{G a}`
- `G (g ∘ f) = G f ∘ G g`

```
C:     b ──f──▶ a                 the arrow between the images runs the other way
D:   G a ──G f─▶ G b
```

The regular ones "are called *covariant* functors". Two consequences in the mirror: "There is a name
for contravariant functors from any category `C` to `Set`: they are called 'presheaves'"; and a
functor contravariant in one argument and covariant in the other, with target `Set`, "is called a
*profunctor*" — `C^op × D → Set`.

## It comes down to Haskell

```haskell
class Contravariant f where
    contramap :: (b -> a) -> (f a -> f b)
newtype Op r a = Op (a -> r)
instance Contravariant (Op r) where
    contramap f g = g . f                -- contramap = flip (.)
newtype Op a b = Op (b -> a)             -- the opposite category, as a Category instance
```

"The function `f` inserts itself *before* ... the contents of `Op`": a consumer of `a` is mapped by
precomposition. The encoding only approximates the mathematics: the Typeclassopedia has no
`Contravariant` section and LYAH none; and a polymorphic function between two contravariant functors
"is not a natural transformation in `Hask`", though "they satisfy the 'opposite' naturality
condition" — namely `contramap f . predToStr = predToStr . contramap f`.

## The trap

Trying to make the function type a functor in its argument. "With just two functions taking `a` and
returning, respectively, `b` and `r`, there is simply no way to build a function taking `b` and
returning `r`!" Fix the argument instead — "we can't write `instance Functor Either where`, but we can
write `instance Functor (Either a)` where".

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow documents `mapLeft`, "which applies a function when the value represents an error" — a map on the error side, with no variance statement. no documented instance found (query: contravariance in the Arrow and Kotlin pages read). | Arrow, Either & Ior |
| TypeScript | Effect states the variance of the environment parameter for both libraries: "In fp-ts, the `R` type parameter is contravariant"; "in Effect, the `R` type parameter is covariant and all APIs have the ability to merge dependencies at the type level". | Effect vs fp-ts |
| Nushell | Predicates take the input as it comes: `where` "Filter values of an input list based on a condition."; `any` "Tests if any element of the input fulfills a predicate expression." no documented instance found (query: `grep -rli "contravariant" book lang-guide commands/docs` — 0 files). | `where`; `any` |
| Scala | cats: for `Kleisli[F, A, B]` the instances "often fix the input type (and the `F[_]`) and leave the output type free". | Kleisli (cats) |

## Where it emerges in architecture

— (source pending: a consumer, a predicate or a dependency whose input mapping is reversed, in a
system-design source). The one variance statement read this pass is a library's own, in the table
above. Presheaves continue in `sheaf`.

## Sources

- Milewski, *Category Theory for Programmers*, «Functoriality» (Covariant and Contravariant Functors; Profunctors), «Natural Transformations» (Beyond Naturality), «Limits and Colimits» — `../../official/milewski-ctfp/english/part1/ch08.md`, `../../official/milewski-ctfp/english/part1/ch10.md`, `../../official/milewski-ctfp/english/part2/ch02.md`
- What I Wish I Knew When Learning Haskell, `33-categories` — `haskell-kb/official/wiwinwlh/src/33-categories/dual.hs`
- LYAH, «Functors, applicative functors and monoids» (Functors redux) — `haskell-kb/official/lyah/source_md/functors-applicative-functors-and-monoids.md`
- Not covered by the mirrored manuals — bibliography: Leinster, *Basic Category Theory* (abstract only this pass) — https://arxiv.org/abs/1612.09375 (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
- Nushell, `where`; `any` — `nushell-kb/official/commands/docs/where.md`, `nushell-kb/official/commands/docs/any.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
