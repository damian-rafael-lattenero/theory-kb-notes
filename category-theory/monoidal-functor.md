# Monoidal functor — `monoidal-functor`

> **Denotes.** A functor between monoidal categories that combines side by side: a tensor in the source becomes a comparison map in the target and the unit a unit-shaped value, with no promise of a way back.

**Tier:** 1 · **Book ficha:** `H06` · **Canon note:** `applicative`

## The shape

No text under `../../official/` defines "monoidal functor" (no hit for the phrase in `milewski-ctfp`
or `poly-book`). The shape below is the one the Typeclassopedia gives for Haskell, which names it a
"*lax* monoidal functor".

- Background: a monoidal category is "a category `C` equipped with a bifunctor called the tensor
  product" and "a distinct object `i` called the unit object", plus "three natural isomorphisms
  called, respectively, the associator and the left and right unitors".
- Data: monoidal categories `C`, `D`; a functor `F : C → D`.
- Tensor map: `F a ⊗ F b → F (a ⊗ b)` — in Haskell `(f a, f b) -> f (a, b)`
- Unit map: `i → F i` — in Haskell `unit :: f ()`
- `unit ⊗ v ≅ v`
- `u ⊗ unit ≅ u`
- `u ⊗ (v ⊗ w) ≅ (u ⊗ v) ⊗ w`
- `fmap (g *** h) (u ⊗ v) = fmap g u ⊗ fmap h v`

```
f a ──┐                       ()
      ├── (**) ──▶ f (a, b)     └── unit ──▶ f ()
f b ──┘
```

Lax means one way: "there aren't necessarily functions in the other direction, like
`f (a, b) -> (f a, f b)`".

## It comes down to Haskell

```haskell
class Functor f => Applicative f where
  pure  :: a -> f a
  (<*>) :: f (a -> b) -> f a -> f b
class Functor f => Monoidal f where
  unit :: f ()
  (**) :: f a -> f b -> f (a,b)
```

"`pure` and `(<*>)` are equivalent in power to `unit` and `(**)`". Four laws are listed for
`Applicative`; the interchange law says that for an effectful function applied to a pure argument "the
order in which we evaluate the function and its argument doesn't matter". That is the side-by-side
reading: with `(<*>)` both operands are values from the start, while `(>>=) :: m a -> (a -> m b) -> m b`
builds its second from the first's result. The encoding only approximates the mathematics: the laws
hold "up to isomorphism rather than equality" (`(x,())` ≅ `x`), and the naturality law "in the context
of Haskell … is a free theorem", so it is not a law anyone checks.

## The trap

Two independent validations written with `(>>=)`. Its type builds the second computation out of the
first's success value, so the first failure hides the second. With `(<*>)` both are given first.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow names both routes: a fail-fast approach and accumulation, "computations whose failure is *independent* of each other". "By default, an `either` block follows the first approach. If you want to accumulate errors instead, you should use `zipOrAccumulate`, or `mapOrAccumulate`." "Arrow 2.x provides a single `Either` type instead" of the 1.x `Validation`. | Arrow, Either & Ior |
| TypeScript | Effect: `Effect.map`, `Effect.flatMap`, `Effect.andThen` "are designed to **short-circuit the execution** upon encountering the **first error**". The page read documents no accumulating combinator. | Effect, Expected errors |
| Nushell | `zip`: "Combine a stream with the input." `par-each`: "Run a closure on each row of the input list in parallel", with `--keep-order, -k`: "Keep sequence of output same as the order of input". `merge`: "Merge the input with a record or table, overwriting values in matching columns." No law is documented. | `zip`; `par-each`; `merge` |
| Scala | cats states what `Kleisli` needs per method: `map` — `Functor`; `traverse` — `Applicative`; `flatMap`, `andThen`, `compose` — `FlatMap`. | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Machine learning | "gradient descent—with respect to a fixed step size and an error function satisfying a certain property—defines a monoidal functor from a category of parametrised functions to this category of update rules." | Fong, Spivak & Tuyéras, abstract |
| Validation pipelines | Wlaschin's recipe lists "`&&&` for combining monadic functions in parallel (e.g. for validation)". | Railway Oriented Programming |

## Sources

- Typeclassopedia, § Applicative (Definition, Laws, Alternative formulation) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- LYAH, «Functors, applicative functors and monoids» (Applicative functors) — `haskell-kb/official/lyah/source_md/functors-applicative-functors-and-monoids.md`
- Milewski, *Category Theory for Programmers*, «Monads Categorically» (Monoidal Categories) — `../../official/milewski-ctfp/english/part3/ch06.md`
- Not covered by the mirrors as a categorical definition — bibliography: Fong & Spivak, *Seven Sketches* (abstract only this pass) — https://arxiv.org/abs/1803.05316 (read 2026-11-26)
- Fong, Spivak & Tuyéras, *Backprop as Functor* — https://arxiv.org/abs/1711.10455 (read 2026-11-26)
- Wlaschin, Railway Oriented Programming — https://fsharpforfunandprofit.com/rop/ (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- Nushell, `zip`; `par-each`; `merge` — `nushell-kb/official/commands/docs/zip.md`, `nushell-kb/official/commands/docs/par-each.md`, `nushell-kb/official/commands/docs/merge.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
