# Yoneda lemma — `yoneda`

> **Denotes.** Natural transformations from a hom-functor `C(a, −)` to a functor `F` are in one-to-one correspondence with the elements of `F a`: an object is fixed by everything that can be done to it.

**Tier:** 2 · **Book ficha:** `H12` · **Canon note:** `parametricity`

## The shape

- Data: a category `C`, an object `a`, a functor `F : C → Set`.
- `Nat(C(a, −), F) ≅ F a`
- One direction: a natural transformation `α` is sent to its component at `a` applied to the identity.
- The other: an element of `F a` is sent along every arrow `f : a → x` by `F f`.

```
C(a, x) ──α_x──▶ F x        every component is forced by α_a(id_a):
C(a, a) ──α_a──▶ F a        α_x(f) = F f (α_a(id_a))
```

"The Yoneda lemma tells us that a natural transformation between a hom-functor and any other functor
`F` is completely determined by specifying the value of its single component at just one point!" The
Yoneda embedding sends `C` into the functor category `[C, Set]` and "is not only a contravariant
functor — it is a *fully faithful* functor": a bijection on hom-sets.

## It comes down to Haskell

```haskell
alpha :: forall x . (a -> x) -> F x
forall x . (a -> x) -> F x ≅ F a          -- alpha id :: F a;  alpha h = fmap h fa
forall x. (a -> x) -> (b -> x) ≅ b -> a   -- the embedding
type (⇒) f g = forall a. f a -> g a       -- a natural transformation, written as a rank-2 type
```

The encoding only approximates the mathematics: the `≅` holds for parametric polymorphism — "As usual,
`forall` is optional, but I like to write it explicitly to emphasize parametric polymorphism of
natural transformations" — and it is not an equation the compiler knows. The mirrored Typeclassopedia
and LYAH have no text on Yoneda; the rank-2 type is the manual's own definition.

## The trap

*A polymorphic function can do anything with its argument.* It can only use what it already holds.
`alpha :: Reader () a -> Maybe a` has just two inhabitants, `dumb` and `obvious`: "(The only thing you
can do with `g` is to apply it to the unit value `()`.)" — "these correspond to the two elements of
the `Maybe ()` type".

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: Yoneda, rank-2 type or continuation in the Arrow and Kotlin pages read). Arrow documents wrapper types only: `A?`, `Option<A>`, `Result<A>`, `Either<E, A>`, `Ior<E, A>`. | Arrow, Wrapper types |
| TypeScript | no documented instance found (query: Yoneda or continuation in the Effect and fp-ts pages read). Effect documents a `.pipe()` method on each data type and "Dual APIs ... 'data-last' and 'data-first' variants". | Effect vs fp-ts |
| Nushell | `collect` hands the whole stream to one closure: "Collect a stream into a value." — `[1 2 3] \| collect { \|x\| $x.1 }` gives `2`. The page documents the shape and no law. | `collect` |
| Scala | cats: for `Kleisli` the instances "often fix the input type (and the `F[_]`) and leave the output type free". | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Callbacks and CPS | "The simplest illustration of this principle is the code transformation that is often used in compiler construction: the continuation passing style or CPS. It's the simplest application of the Yoneda lemma to the identity functor": `forall r . (a -> r) -> r ≅ a`. "This style of programming is very common in UIs, in asynchronous systems, and in concurrent programming. The drawback of CPS is that it involves inversion of control." | Milewski, part 2 ch. 5 |

## Sources

- Milewski, *Category Theory for Programmers*, «The Yoneda Lemma», «Yoneda Embedding», «Natural Transformations» — `../../official/milewski-ctfp/english/part2/ch05.md`, `../../official/milewski-ctfp/english/part2/ch06.md`, `../../official/milewski-ctfp/english/part1/ch10.md`
- Spivak & Niu, *Polynomial Functors*, part 1, «Representable functors and the Yoneda lemma» — `../../official/poly-book/P1-Polynomials.tex`
- What I Wish I Knew When Learning Haskell, `33-categories` — `haskell-kb/official/wiwinwlh/src/33-categories/natural.hs`
- Not covered by the mirrored manuals — bibliography: Leinster, *Basic Category Theory* (abstract only this pass) — https://arxiv.org/abs/1612.09375 (read 2026-11-26)
- Arrow, Wrapper types — https://arrow-kt.io/learn/typed-errors/wrappers/ (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
- Nushell, `collect` — `nushell-kb/official/commands/docs/collect.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
