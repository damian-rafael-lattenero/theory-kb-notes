# F-algebra and catamorphism — `f-algebra`

> **Denotes.** An algebra for an endofunctor is a carrier with an evaluator that folds one layer; the initial one receives exactly one homomorphism from every other, and that unique map is the catamorphism.

**Tier:** 1 · **Book ficha:** `H09` · **Canon note:** `recursion-folds`

## The shape

- Data: an endofunctor `F : C → C`.
- An F-algebra: a pair `(a, f)` — a carrier `a` and an evaluator `f : F a → a`.
- A homomorphism `m : (a, f) → (b, g)`: `g ∘ F m = m ∘ f`
- Initial algebra `(i, j)`: exactly one homomorphism from it to every algebra.
- Lambek's theorem: `j : F i → i` is an isomorphism.
- Catamorphism: for each algebra `(a, alg)`, the unique `m` with `m = alg . fmap m . unFix`

```
F i ────j────▶ i          F a ──alg──▶ a
  │           │            │           │
F m           m          F m           m        m = alg . fmap m . unFix
  ▼           ▼            ▼           ▼
F a ───alg───▶ a          F a ──alg──▶ a
```

"Whenever you come up with a way of constructing some new objects, see if they form a category": the
initiality condition *is* the fold. "the value of the current element in terms of the previous
element. A catamorphism then evaluates the n-th element of that sequence."

## It comes down to Haskell

```haskell
newtype Fix f = Fix (f (Fix f))
unFix :: Fix f -> f (Fix f)
cata :: Functor f => (f a -> a) -> Fix f -> a
cata alg = alg . fmap (cata alg) . unFix
```

"`foldr` is just a convenient specialization of a catamorphism to lists": `sum = foldr (\e s -> e + s) 0.0`
pairs with `sumAlg :: ListF Double Double -> Double`. "The two arguments to `foldr` are exactly the
two components of the algebra." The encoding only approximates the mathematics: the `Foldable` class
is weaker than a catamorphism, because it forgets the shape — "consider trying to compute the depth of
a `Tree`: try as we might, there is no way to implement it using `Foldable`".

## The trap

*A fold is a loop, and the accumulator is an argument.* The algebra fixes the pattern:
`foldr f acc (x:xs) = f x (foldr f acc xs)` passes the recursive call *as an argument to `f`*, so it
terminates on an infinite list "provided `f` is lazy in its right argument"; `foldl` cannot.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow's `mapOrAccumulate` "applies the same computation uniformly to elements of an `Iterable`" — an aggregation with accumulated errors. Flow: "Intermediate operators ... consume values from a flow, apply an operation to them, and return another flow"; a collector "consumes the transformed values". | Arrow, Either & Ior; Kotlin, Flows |
| TypeScript | fp-ts: "[D]ata types are not stack safe and there is no trampolining implementation. But for traversing and sequencing lists there is a stack safe and optimized version in each data types." | fp-ts |
| Nushell | `reduce`: "Aggregate a list (starting from the left) to a single value using an accumulator closure." Flag `--fold, -f {any}`: "Reduce with initial value" — function and starting value, the two components of the algebra. | `reduce` |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Event-sourced read models | "a projection is nothing else than a **left-fold over the sequence of events**, which is a functional way of expressing the definition": a fold "takes an **initial state B** and a function **op** that **updates current state B with event A**". The source says "left-fold"; the step to *catamorphism* is Milewski's sentence above, put here, not in the source. | domaincentric.net, Event Sourcing: Projections |

## Sources

- Milewski, *Category Theory for Programmers*, «F-Algebras» — `../../official/milewski-ctfp/english/part3/ch08.md`
- What I Wish I Knew When Learning Haskell, `14-interpreters` — `haskell-kb/official/wiwinwlh/src/14-interpreters/catamorphism.hs`, `haskell-kb/official/wiwinwlh/src/14-interpreters/initial.hs`
- LYAH, «Higher order functions» (Only folds and horses) — `haskell-kb/official/lyah/source_md/higher-order-functions.md`
- Typeclassopedia, § Foldable ("Foldable actually isn't") — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- domaincentric.net, Event Sourcing: Projections — https://domaincentric.net/blog/event-sourcing-projections (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Kotlin, Flows — https://kotlinlang.org/docs/coroutines-flow.html (read 2026-11-26)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Nushell, `reduce` — `nushell-kb/official/commands/docs/reduce.md`
