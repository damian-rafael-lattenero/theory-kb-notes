# Natural transformation — `natural-transformation`

> **Denotes.** A family of arrows between two functors, one per object, that turns every arrow of the source category into a commuting square.

**Tier:** 1 · **Book ficha:** `H03` · **Canon note:** `parametricity`

## The shape

- Data: two functors `F, G : C → D`.
- Components: one arrow `α_a : F a → G a` for every object `a` of `C`.
- For every `f : a → b` in `C`: `G f ∘ α_a = α_b ∘ F f`

```
F a ──F f──▶ F b
 │            │
α_a          α_b          one commuting square per arrow f of C
 ▼            ▼
G a ──G f──▶ G b
```

A natural transformation "maps morphisms to commuting squares". A *natural isomorphism* is one whose
components are all isomorphisms. Functors and natural transformations themselves form a category:
"objects are functors `Set → Set` and whose morphisms are the natural transformations between them".

## It comes down to Haskell

```haskell
alpha :: forall a . F a -> G a
fmap f . alpha = alpha . fmap f          -- two different fmaps
eta :: forall a f g. (Applicative f, Applicative g) => f a -> g a
eta . traverse f = traverse (eta . f)    -- "by parametricity", for a law-abiding eta
```

No type class carries it: a natural transformation is written as a parametrically polymorphic
function. "any polymorphic function of the type `alpha :: F a -> G a` … automatically satisfies the
naturality condition" — the free theorem of parametricity. The encoding only approximates the
mathematics there: the theorem rests on "One formula must work across all types", while a function
constrained by a type class is given per instance, and the mirrored manuals state nothing for that case.

## The trap

Taking any `F a -> G a` for a natural one. The square is a condition, and in Haskell it is paid for
by a restriction: "We are not touching the items themselves: we don't modify them, and we don't create
new ones." `Show a => [a] -> String` has the right shape and none of the guarantee: it is one function
per instance, not one formula for all `a`.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow "provides a uniform API, and simple ways to move from one style to the other": functions with a `Raise<E>` receiver "can be transformed into a variety of types; not only `Either` and `Ior`, but also `Result`, `Option`, or a nullable type." The pages read state no uniformity law. | Arrow, Typed errors; Either & Ior |
| TypeScript | Effect documents `Effect.either`: "transforms an `Effect<A, E, R>` into an effect that encapsulates both potential failure and success within an `Either` data type" — `Effect<A, E, R> -> Effect<Either<A, E>, never, R>`. fp-ts emulates "Higher Kinded Types, which TypeScript doesn't support natively". | Effect, Expected errors; fp-ts |
| Nushell | Reshaping is one command per concrete shape: `flatten` "Flatten a table by extracting nested values."; `zip` "Combine a stream with the input."; `collect` "Collect a stream into a value." no documented instance found (query: generic parameter or uniform conversion family in `lang-guide/chapters/types` — none listed). | `flatten`; `zip`; `collect`; Type signatures |
| Scala | cats: instances for `Kleisli[F, A, B]` "depend on what instances the `F[_]` has" (for example "`Kleisli[F, A, B]` has a `Functor` instance as long as the chosen `F[_]` does"). | Kleisli (cats) |

## Where it emerges in architecture

No source read this pass places a natural transformation in a running system.
— (source pending: a natural transformation as an adapter between two representations, or as a
schema-to-schema migration). The two database sources read say *functors*: "morphisms of schemas
induce three 'data migration functors'" (Spivak, abstract) — see `functor` and `kan-extension`.

## Sources

- Milewski, *Category Theory for Programmers*, «Natural Transformations» — `../../official/milewski-ctfp/english/part1/ch10.md`
- Spivak & Niu, *Polynomial Functors*, part 1 (natural transformations between representables) — `../../official/poly-book/P1-Polynomials.tex` (LaTeX source of https://github.com/ToposInstitute/poly)
- Typeclassopedia, § Traversable (Laws) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- What I Wish I Knew When Learning Haskell, `11-quantification` (the `forall` syntax; no text on naturality in the mirror) — `haskell-kb/official/wiwinwlh/src/11-quantification/universal.hs`
- Arrow, Typed errors — https://arrow-kt.io/learn/typed-errors/ (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Nushell, `flatten`; `zip`; `collect` — `nushell-kb/official/commands/docs/flatten.md`, `nushell-kb/official/commands/docs/zip.md`, `nushell-kb/official/commands/docs/collect.md`
- Nushell language guide, Type signatures — `nushell-kb/official/lang-guide/chapters/types/type_signatures.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
- Spivak, *Functorial Data Migration* — https://arxiv.org/abs/1009.1166 (read 2026-11-26)
