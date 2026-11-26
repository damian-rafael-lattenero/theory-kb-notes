# Exponential and cartesian closed category — `exponential-ccc`

> **Denotes.** An exponential is an object that stands for the arrows between two objects; a cartesian closed category is one that has a terminal object, all products and all exponentials, so that a function is a value.

**Tier:** 2 · **Book ficha:** `H11` · **Canon note:** `first-class-functions`

## The shape

- Pattern: objects `z`, `a`, `b` and one arrow `g : z × a → b` (evaluation).
- Universal property: for every such `g` there is a unique `h : z → (a ⇒ b)`.
- The correspondence `g ↔ h` is currying; `h` is "the curried version of `g`".
- Exponential: `b^a`, "the function object, or the internal hom-object between two objects".
- Adjunction: `−×a ⊣ (−)^a`; evaluation is the counit `(a ⇒ b) × a → b`.
- Cartesian closed category: "1. The terminal object, 2. A product of any pair of objects, and 3. An exponential for any pair of objects."

```
z × a ──g──▶ b   ⟷   z ──h──▶ (a ⇒ b)        unique h for every g
(a ⇒ b) × a ─────eval──────▶ b               the counit
```

In Haskell terms, from the mirror's own class: `apply`, `curry` and `uncurry` are the three arrows of
a `CCC`. Such categories "provide models for the simply typed lambda calculus".

## It comes down to Haskell

```haskell
curry :: ((a, b) -> c) -> (a -> b -> c)
curry f a b = f (a, b)
class Cartesian k p i => CCC k p i e | k -> p i e where
  apply   :: k (p (e a b) a) b
  curry   :: k (p a b) c -> k a (e b c)
  uncurry :: k a (e b c) -> k (p a b) c
```

"Currying is essentially built into the syntax of Haskell": a function returning a function *is* the
curried form, and "Haskell functions can take functions as parameters and return functions as return
values". The encoding only approximates the mathematics: a function is code, not a table — "Eager
memoization of functions from those types would require infinite storage" — and the mirrored
Typeclassopedia and LYAH have no text on exponentials; the class above is the manual's own sketch.

## The trap

Reading `a -> b -> c` as a function of two arguments. "actually it takes an `a` and returns a function
`b -> c`. That's why we can call a function as `f x y` or as `(f x) y`." Every "second argument" is
another visit to the exponential.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | No curried functions in the pages read. Functions are values with a receiver: `run`, `with` and `apply` "reference the context object as a lambda receiver - by keyword `this`". "Scope functions don't introduce any new technical capabilities". | Kotlin, Scope functions |
| TypeScript | Effect documents "Dual APIs, allowing you to use the same API in different ways (e.g., 'data-last' and 'data-first' variants)" — the function passed as a value. | Effect vs fp-ts |
| Nushell | "An anonymous function, often called a lambda function, which accepts parameters and *closes over* (i.e., uses) variables from outside its scope"; literal syntax `{\|args\| expressions }`. "Closures are used in Nu extensively as parameters to iteration style commands like `each`, `where`, and `reduce`". | Closure |
| Scala | cats: `Kleisli[F[_], A, B]` is "a wrapper around the function `A => F[B]`", given its own methods and instances. | Kleisli (cats) |

## Where it emerges in architecture

— (source pending: a cartesian closed category named as the model of a dependency, configuration or
callback scheme in a system-design source). None of the sources read this pass draws that connection;
the nearest one with a source is currying under `adjunction`.

## Sources

- Milewski, *Category Theory for Programmers*, «Function Types», «Adjunctions» (Exponential from Adjunction) — `../../official/milewski-ctfp/english/part1/ch09.md`, `../../official/milewski-ctfp/english/part3/ch02.md`
- What I Wish I Knew When Learning Haskell, `33-categories` — `haskell-kb/official/wiwinwlh/src/33-categories/monoidal.hs`
- LYAH, «Higher order functions»; «Functors, applicative functors and monoids» (Applicative functors) — `haskell-kb/official/lyah/source_md/higher-order-functions.md`, `haskell-kb/official/lyah/source_md/functors-applicative-functors-and-monoids.md`
- Not covered by the mirrored manuals — bibliography: Leinster, *Basic Category Theory* (abstract only this pass) — https://arxiv.org/abs/1612.09375 (read 2026-11-26)
- Kotlin, Scope functions — https://kotlinlang.org/docs/scope-functions.html (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
- Nushell language guide, Closure — `nushell-kb/official/lang-guide/chapters/types/basic_types/closure.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
