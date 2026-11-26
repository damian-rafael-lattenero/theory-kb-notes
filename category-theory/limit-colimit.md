# Limit and colimit — `limit-colimit`

> **Denotes.** The universal cone over a diagram: the object that carries exactly the information of the diagram, such that any other cone factors through it uniquely; a colimit is the same with every arrow reversed.

**Tier:** 1 · **Book ficha:** `H04` · **Canon note:** `sum-product-types`

## The shape

- Data: a pattern `I`, a diagram `D : I → C`, an apex `c`, a constant functor `Δ_c : I → C`.
- A cone: "a natural transformation from `Δ_c` to `D`"; naturality makes every triangle commute.
- The limit `Lim[D]`: "the universal cone as the terminal object in the category of cones".
- For every other cone with apex `c'`: a unique `m : c' → Lim[D]` that factorizes its legs.
- Colimit: invert all arrows; the factorizing morphism "now flows from the universal co-cone to any other co-cone".

```
        c                 product  = limit   of the two-object diagram
      p/ \q               terminal = limit   of the empty diagram
      /   \               coproduct = colimit of the two-object diagram
     a     b              initial  = colimit of the empty diagram
```

"A product of two objects `a` and `b` is the object `c` equipped with two projections such that for any
other object `c'` equipped with two projections there is a unique morphism `m` from `c'` to `c` that
factorizes those projections." Leinster's abstract names the theme: universal properties "via adjoint
functors, representable functors, and limits".

## It comes down to Haskell

```haskell
factorizer :: (c -> a) -> (c -> b) -> (c -> (a, b))
factorizer p q = \x -> (p x, q x)
```

The product lands as the pair; for the coproduct "it's easier to understand ... in terms of types: it's a
tagged union of two types" — `Either e a`, "either a `Right` value ... or ... a `Left` value, signifying
failure". The encoding only approximates the mathematics: a limit "doesn't always exist, but when it
does, it is unique up to a unique isomorphism", so `(a, b)` is one representative and a record with two
fields is another; and the language has no limit of a general diagram — the mirrored manuals do not
cover colimits, pullbacks or pushouts (no hit for those words).

## The trap

*A type with two projections* is not yet a product; the factorizer must be unique. Milewski's second
candidate ignores the second component of a triple, so `m' (x, b) = (x, x, b)` and
`m' (x, b) = (x, 42, b)` both factorize `fst` and `snd`: too much junk, no product.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow's wrapper table: "`Either<E, A>` \| `Left` contains value of type `E` \| No \| (core)"; "`Either<E, A>` only admits these two possibilities: a `Left` holding a value of type `E` or a `Right` holding a value of type `A`." The language adds null by type: "declare a variable with a `?` sign right after the variable type". | Arrow, Wrapper types; Either & Ior; Kotlin, Null safety |
| TypeScript | Effect: "Expected errors are tracked at the type level by the Effect data type"; `Effect.either` gives `Effect<A, E, R> -> Effect<Either<A, E>, never, R>`, where "the potential failure is now represented within the `Either`'s `Left` type". | Effect, Expected errors |
| Nushell | The type-signature chapter documents both directions in types: compound "`record<type: int, bar: string>`, `table<name: string, size: filesize>`", and union "`oneof<int, string>` matches a value of any of the listed types". | Type signatures |

## Where it emerges in architecture

— (source pending: a limit or a colimit read as a pattern of system design). None of the sources read
this pass draws that connection; the nearest neighbour with a source is the join-semilattice merge of
state-based CRDTs, in `monoid-object`.

## Sources

- Milewski, *Category Theory for Programmers*, «Products and Coproducts», «Limits and Colimits» — `../../official/milewski-ctfp/english/part1/ch05.md`, `../../official/milewski-ctfp/english/part2/ch02.md`
- Leinster, *Basic Category Theory* — https://arxiv.org/abs/1612.09375 (read 2026-11-26)
- LYAH, «Starting out» (Tuples); «For a few monads more» (`Either`) — `haskell-kb/official/lyah/source_md/starting-out.md`, `haskell-kb/official/lyah/source_md/for-a-few-monads-more.md`
- Not covered by the mirrored manuals — bibliography: Leinster, *Basic Category Theory* (abstract only this pass)
- Arrow, Wrapper types — https://arrow-kt.io/learn/typed-errors/wrappers/ (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Kotlin, Null safety — https://kotlinlang.org/docs/null-safety.html (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- Nushell language guide, Type signatures — `nushell-kb/official/lang-guide/chapters/types/type_signatures.md`
