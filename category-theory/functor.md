# Functor — `functor`

> **Denotes.** A map between two categories that sends objects to objects and arrows to arrows without tearing: composition and identities are preserved.

**Tier:** 1 · **Book ficha:** `H02` · **Canon note:** `functor`

## The shape

- Data: categories `C`, `D`; a mapping `F : C → D` on objects and on arrows.
- `f : a → b` in `C` gives `F f : F a → F b` in `D`
- `F (g ∘ f) = F g ∘ F f`
- `F id_a = id_{F a}`

```
C:   a ──f──▶ b ──g──▶ c
     │        │        │  F
D:   F a ─Ff─▶ F b ─Fg─▶ F c
```

"a functor is not allowed to introduce any tears into this fabric. It may smash objects together, it
may glue multiple morphisms into one, but it may never break things apart."

## It comes down to Haskell

```haskell
class Functor f where
  fmap :: (a -> b) -> f a -> f b
  (<$) :: a -> f b -> f a
fmap id = id
fmap (g . h) = (fmap g) . (fmap h)
instance Functor ((->) r) where
  fmap f g = f . g
```

`f` "is a sort of type function": "the kind of `f` must be `* -> *`". The encoding only approximates
the mathematics: a `Functor` instance is an endofunctor on `Hask` and nothing wider ("when I speak of
functors in the context of programming, I will almost always mean endofunctors"); and the laws are
unchecked — "the only requirement to be a `Functor` is an implementation of `fmap` with the proper type".

## The trap

Reading `fmap` as *loop over a container*. For the reader functor it is post-composition —
`fmap f g = f . g` — and nothing is iterated. The smallest law breaker also compiles: an `fmap` for
lists that drops the last element makes `fmap id = id` false, and no type error says so.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Flow: "Intermediate operators ... consume values from a flow, apply an operation to them, and return another flow" (`.map { value -> value.toChar() }`). Null-safety lists the `let` function among the ways to handle nullables. The former Arrow type-class page returns 404: no type-class documentation found. | Kotlin, Flows; Null safety; Arrow, Type classes |
| TypeScript | fp-ts: type classes "built on laws rooted in abstract algebra and category theory"; "Higher Kinded Types, which TypeScript doesn't support natively", emulated. Effect documents `Effect.map` and `Effect.flatMap` among the APIs that short-circuit on the first error. | fp-ts; Effect, Expected errors |
| Nushell | `each`: "Run a closure on each row of the input list, creating a new list with the results." Flag `--flatten, -f`: "Combine outputs into a single stream instead of collecting them to separate values." `par-each` does the same in parallel ("the list will become arbitrarily disordered"). The type-signature chapter documents basic, compound and union types and no generic parameter: `each` is written per concrete input. | `each`; `par-each`; Type signatures |
| Scala | cats: "`Kleisli#map`, which only requires that `F[_]` have a `Functor` instance (e.g. is equipped with `map: F[A] => (A => B) => F[B]`)". | Kleisli (cats) |
| Rust | `pub enum Option<T> { None, Some(T) }`; "The `map` method takes the `self` argument by value, consuming the original", so the example reads `text.as_ref().map(\|s\| s.len())`. | Rust, `Option` |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Databases | "A database schema is a small category and an instance is a set-valued functor on it." Schema morphisms "induce three 'data migration functors', which translate instances from one schema to the other in canonical ways." | Spivak, abstract |
| Database ↔ language | The same paper connects "a database and a functional programming language by introducing a functorial connection between the schema and the category of types for that language." | Spivak, abstract |
| Agent state | "the system state is a copresheaf `I_t: S_b -> Set`"; a fixed-regime update is "endofunctorial only when provenance-preserving refinements are specified and preserved." | Buehler, abstract |
| AI | "a new theoretical foundation for artificial intelligence (AI) and machine learning (ML), building on ideas in pure mathematics relating to categories and functors." | Mahadevan, abstract |

## Sources

- Milewski, *Category Theory for Programmers*, «Functors» — `../../official/milewski-ctfp/english/part1/ch07.md`
- Typeclassopedia, § Functor (Definition, Laws) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- LYAH, «Functors, applicative functors and monoids» (Functors redux) — `haskell-kb/official/lyah/source_md/functors-applicative-functors-and-monoids.md`
- Kotlin, Flows — https://kotlinlang.org/docs/coroutines-flow.html (read 2026-11-26)
- Kotlin, Null safety — https://kotlinlang.org/docs/null-safety.html (read 2026-11-26)
- Arrow, Type classes (former page) — https://arrow-kt.io/learn/typeclasses/intro/ (read 2026-11-26, 404)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- Nushell, `each`; `par-each` — `nushell-kb/official/commands/docs/each.md`, `nushell-kb/official/commands/docs/par-each.md`
- Nushell language guide, Type signatures — `nushell-kb/official/lang-guide/chapters/types/type_signatures.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
- Rust, `Option` — https://doc.rust-lang.org/std/option/enum.Option.html (read 2026-11-26)
- Spivak, *Functorial Data Migration* — https://arxiv.org/abs/1009.1166 (read 2026-11-26)
- Buehler, *Self-Revising Discovery Systems for Science* — https://arxiv.org/abs/2606.01444 (read 2026-11-26)
- Mahadevan, *Rethinking AI: From Functions to Functors* — https://ojs.aaai.org/index.php/AAAI/article/view/41329 (read 2026-11-26)
