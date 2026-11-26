# Category — `category`

> **Denotes.** Objects and arrows in which every composable pair has one composite, composition is associative, and every object carries an identity arrow.

**Tier:** 1 · **Book ficha:** `H01` · **Canon note:** `composition`

## The shape

- Data: objects `A`, `B`, `C`; arrows `f : A → B`; a composition operation.
- `f : A → B` and `g : B → C` give `g ∘ f : A → C`
- `h ∘ (g ∘ f) = (h ∘ g) ∘ f`
- `id_A : A → A`, one per object
- `f ∘ id_A = f`
- `id_B ∘ f = f`

```
A ──f──▶ B ──g──▶ C
└── g∘f ─────────▶C     (one identity loop per object, omitted)
```

Read `g ∘ f` as "g after f". The diagram is the whole definition: what an object is plays no
part — "All you can ever know about it is how it relates to other objects". Milewski's preface puts
it first: "Composition is at the very root of category theory — it's part of the definition of the
category itself." A preorder is also a category ("A preorder is a thin category"), so categories
are not only sets and functions.

## It comes down to Haskell

```haskell
(.) :: (b -> c) -> (a -> b) -> a -> c
f . g = \x -> f (g x)                    -- LYAH
id :: a -> a                             -- Milewski
class Category cat where                 -- Control.Category, via the Typeclassopedia
  id  :: cat a a
  (.) :: cat b c -> cat a b -> cat a c
```

Objects are types, arrows are functions; the laws are the same two: "`id` should be the identity of
`(.)`, and `(.)` should be associative". The encoding only approximates the mathematics in three
places: the `Category` class "cannot represent arbitrary categories, but only categories whose
objects are objects of `Hask`"; "Functions that may return bottom are called partial", and a partial
function is not an arrow; and the laws are unchecked — Milewski marks `h . (g . f) == (h . g) . f` as
pseudo-Haskell, "because equality is not defined for functions".

## The trap

`f . g` runs `g` first. LYAH's `map (negate . abs) [5,-3,-6,7,-3,2,-19,24]` yields only negative
numbers, so `(negate . abs) (-3)` is `-3` while `(abs . negate) (-3)` is `3`.
Reading left to right silently swaps the program.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Composition by chaining: the scope functions `let`, `run`, `with`, `apply`, `also`; "`let`, `run`, and `with` return the lambda result. So you can use them when ... chaining operations on the result". The docs warn to "be careful when chaining them". | Kotlin, Scope functions |
| TypeScript | Effect documents "a `.pipe()` method on each data type, making it more convenient to work with pipelines without the need to explicitly import the `pipe` function". fp-ts documents "a few general functions to support you with composition". | Effect vs fp-ts; fp-ts |
| Nushell | "A pipeline is composed of three parts: the input, the filter, and the output." A custom command declares its arrow: `def "str stats" []: string -> record { {} }`. | Pipelines; Custom Commands |
| Scala | cats: plain functions compose (`countCats compose twice`); `Kleisli[F[_], A, B]` is "a wrapper around the function `A => F[B]`". | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Program design | Decomposition only pays when the pieces compose: "we compose those pieces of code to create solutions to larger problems. Decomposition wouldn't make sense if we weren't able to put the pieces back together." A chunk is right when "surface area has to increase slower than their volume". | Milewski, part 1 ch. 1 |
| HTTP services | "At its most basic, middleware is a function that takes one service and returns another." | http4s, Middleware |
| Databases | "A database schema is a small category and an instance is a set-valued functor on it." | Spivak, abstract |
| Applied category theory | Seven Sketches pairs "databases, electric circuits, or dynamical systems" with structures "such as adjoint functors, enriched categories, or toposes". | Fong & Spivak, abstract |

## Sources

- Milewski, *Category Theory for Programmers*, «Category: The Essence of Composition», «Types and Functions», «Categories Great and Small» — `../../official/milewski-ctfp/english/part1/ch01.md`, `../../official/milewski-ctfp/english/part1/ch02.md`, `../../official/milewski-ctfp/english/part1/ch03.md` (Markdown conversion of https://github.com/ktgw0316/milewski-ctfp-markdown)
- Milewski, *Category Theory for Programmers: The Preface* — https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/ (read 2026-11-26)
- LYAH, «Higher order functions» (Function composition) — `haskell-kb/official/lyah/source_md/higher-order-functions.md`
- Typeclassopedia, § Category — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- Kotlin, Scope functions — https://kotlinlang.org/docs/scope-functions.html (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Nushell book, Pipelines; Custom Commands — `nushell-kb/official/book/pipelines.md`, `nushell-kb/official/book/custom_commands.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
- http4s, Middleware — https://http4s.org/v1/docs/middleware.html (read 2026-11-26)
- Spivak, *Functorial Data Migration* — https://arxiv.org/abs/1009.1166 (read 2026-11-26)
- Fong & Spivak, *Seven Sketches in Compositionality* — https://arxiv.org/abs/1803.05316 (read 2026-11-26)
