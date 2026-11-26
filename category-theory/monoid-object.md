# Monoid object — `monoid-object`

> **Denotes.** An object of a monoidal category with a multiplication from its tensor square and a unit from the tensor unit, obeying associativity and unit laws up to the category's isomorphisms.

**Tier:** 1 · **Book ficha:** `H07` · **Canon note:** `monad`

## The shape

- Background: a monoidal category `(C, ⊗, i)`; it is "essential that the tensor product be a bifunctor because we need to lift pairs of morphisms".
- Data: an object `m`; `μ : m ⊗ m → m`; `η : i → m`.
- Associativity: `μ ∘ (μ ⊗ id)` and `μ ∘ (id ⊗ μ)` are equal through the associator.
- Unit: `μ ∘ (η ⊗ id)` and `μ ∘ (id ⊗ η)` are identity through the left and right unitors.
- Haskell form, where `⊗` is the pair: `mu . bimap id mu . alpha = mu . bimap mu id`; `mu . bimap id eta = lambda`; `mu . bimap eta id = rho`

```
m ⊗ m ⊗ m ── μ⊗id ──▶ m ⊗ m ──μ──▶ m        one object, two arrows, two laws;
   │ id⊗μ                                      swap the tensor and the same
   ▼                                           picture is a monad
m ⊗ m ──────μ──────▶ m
```

Endofunctors "form a strict monoidal category with functor composition as tensor product". A monoid
there is an endofunctor `T`, `μ : T ∘ T → T` and `η : I → T`, and the laws "are exactly the monad laws".
Milewski quotes Mac Lane: "All told, monad is just a monoid in the category of endofunctors."

## It comes down to Haskell

```haskell
class Monoid a where
  mempty  :: a
  mappend :: a -> a -> a
-- mempty `mappend` x = x;  x `mappend` mempty = x
-- (x `mappend` y) `mappend` z = x `mappend` (y `mappend` z)
return >=> g  =  g           -- the Monad laws in (>=>) form
g >=> return  =  g
(g >=> h) >=> k  =  g >=> (h >=> k)
```

What the slogan buys is one reading for two classes: "the laws simply state that `return` is the identity
of `(>=>)`, and that `(>=>)` is associative". "The canonical definition of monads in category theory is
in terms of `return`, `fmap`, and `join` (often called η, T, and μ)". The encoding only approximates
the mathematics: the monoid object of a monad lives in the functor category, not in `Hask`; `Monad` is
written with `(>>=)` and no natural transformation; and a list is "a free monoid (with some caveats)".
This note lands on two Canon ids: `monad` for the second block, `semigroup-monoid` for the first.

## The trap

Reading *monoid* as *append*. "The `Monoid` methods are rather unfortunately named ... this is misleading
since many monoids have little to do with appending": LYAH's own instances include `Product`, `Sum`,
`Any` and `All`.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow's `ior` builder "has an additional parameter that specifies how to combine several errors". The combine function is supplied by the caller; the page states no associativity or unit law. | Arrow, Either & Ior |
| TypeScript | Effect: "if a program can fail with multiple types of errors, they are automatically tracked as a union of those error types". fp-ts: its type classes "are built on laws rooted in abstract algebra and category theory". | Effect, Expected errors; fp-ts |
| Nushell | `reduce`: "Aggregate a list (starting from the left) to a single value using an accumulator closure." Flag `--fold, -f {any}`: "Reduce with initial value." `[ 1 2 3 4 ] \| reduce {\|it, acc\| $it + $acc }` gives `10`. No law documented. | `reduce` |
| Scala | cats: "`Kleisli[F, A, B]` has a `Functor` instance as long as the chosen `F[_]` does. It has a `Monad` instance as long as the chosen `F[_]` does." | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Distributed state | State-based CRDTs converge if "(i) the states of the CRDT are partially ordered according to ≤ forming a join semilattice; (ii) an operation modifies the state `s` of a replica by an inflation ... s ≤ m(s); (iii) the merge function produces the join (least upper bound) of two states". The paper says "semilattice"; the step to *monoid object* is this note's, not the paper's. | Preguiça, Baquero & Shapiro |
| Data pipelines | Word count is a monoid homomorphism, `f(s1 + s2) = f(s1) ⊕ f(s2)`; "The homomorphism property is the 'secret sauce' that ensures a Map-Reduce style computation of word frequencies gives the same result, no matter how we split up the document corpus." | Andrzejewski |
| Programs | "the program constructs `;` and `skip` ... acquire a *monoid* structure, with the binary operation `;` as its multiplication and the constant `skip` as its identity element." | Piedeleu & Zanasi, §1 |

## Sources

- Milewski, *Category Theory for Programmers*, «Monads Categorically», «Free/Forgetful Adjunctions», «Monads, Monoids, and Categories» — `../../official/milewski-ctfp/english/part3/ch06.md`, `../../official/milewski-ctfp/english/part3/ch03.md`, `../../official/milewski-ctfp/english/part3/ch15.md`
- Typeclassopedia, § Monoid (Definition, Laws); § Monad (Intuition, Laws); Further reading — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- LYAH, «Functors, applicative functors and monoids» (Monoids) — `haskell-kb/official/lyah/source_md/functors-applicative-functors-and-monoids.md`
- Wlaschin, Railway Oriented Programming (the monad laws are "just the monoid laws in the specific situation") — https://fsharpforfunandprofit.com/rop/ (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Nushell, `reduce` — `nushell-kb/official/commands/docs/reduce.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
- Preguiça, Baquero & Shapiro, *Conflict-free Replicated Data Types* — https://www.lip6.fr/Marc.Shapiro/papers/2018/CRDTs-Springer2018-authorversion.pdf (read 2026-11-26)
- Andrzejewski, *Word count is a monoid homomorphism and, who cares?* — https://blog.david-andrzejewski.com/mapreduce-monoid.html (read 2026-11-26)
- Piedeleu & Zanasi, *An Introduction to String Diagrams for Computer Scientists* — https://arxiv.org/abs/2305.08768, §1 read at https://arxiv.org/html/2305.08768v3 (read 2026-11-26)
