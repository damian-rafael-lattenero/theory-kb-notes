# Monoidal category and string diagrams — `monoidal-category`

> **Denotes.** A category with a tensor that is a bifunctor and a unit, associative and unital only up to natural isomorphism, which lets a diagram of boxes and wires stand for composite morphisms.

**Tier:** 2 · **Book ficha:** `H17` · **Canon note:** `applicative`

## The shape

- Data: a category `C`, a bifunctor `⊗ : C × C → C`, a unit object `i`.
- Associator: `α_{a,b,c} : (a ⊗ b) ⊗ c → a ⊗ (b ⊗ c)`, a natural isomorphism
- Unitors: `λ_a : i ⊗ a → a`, `ρ_a : a ⊗ i → a`, natural isomorphisms
- "The associator and the unitors must satisfy coherence conditions"
- Symmetric: a natural isomorphism `γ_{a,b} : a ⊗ b → b ⊗ a`

```
   ┌─────┐            ┌─────┐      composition is wiring boxes in series;
──▶│  f  │──▶────────▶│  g  │──▶   tensor is placing them side by side
   └─────┘            └─────┘      one wire per object; the unit is no wire
```

A monoidal category is "a category `C` equipped with a bifunctor called the tensor product"; "it's
enough to satisfy associativity up to natural isomorphism"; the unit is "again, up to natural
isomorphism". String diagrams are read "as a syntax with its semantics".

## It comes down to Haskell

```haskell
class Category k => Bifunctor k p where
  bimap :: k a b -> k a' b' -> k (p a a') (p b b')
class Bifunctor k p => Associative k p where
  associate :: k (p (p a b) c) (p a (p b c))
class Associative k p => Monoidal k p i | k p -> i where
  idl :: k (p i a) a
  idr :: k (p a i) a
class Braided k p where
  braid :: k (p a b) (p b a)
```

The Canon lands on `Applicative`, whose alternative formulation the Typeclassopedia calls that of a
"*lax* monoidal functor" (see `monoidal-functor`). The encoding only approximates the mathematics:
"the Cartesian product is not strictly associative --- `(x, (y, z))` is not the same as `((x, y), z)`",
so the isomorphisms above are data, not equalities; and no mirrored manual draws a string diagram.

## The trap

Writing `⊗` as if it were strictly associative and so forgetting the associator. Milewski: "we can't
just write point-free: `mu . bimap id mu = mu . bimap mu id`". `((1,2),3)` and `(1,(2,3))` are
different values; the reassociation is a real arrow.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow combines independent computations: of `zipOrAccumulate` and `mapOrAccumulate`, "the former takes the different computations as arguments, and they can return different types". | Arrow, Either & Ior |
| TypeScript | Effect: "all APIs have the ability to merge dependencies at the type level when multiple effects are involved"; errors "are automatically tracked as a union of those error types". | Effect vs fp-ts; Expected errors |
| Nushell | `zip`: "Combine a stream with the input." `tee`: "Copy a stream to another command in parallel." `par-each` runs a closure per item in parallel, with `--threads, -t {int}`. No law is documented. | `zip`; `tee`; `par-each` |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Wiring | "A *wiring diagram* is a graphical depiction of interactions between systems." They "depict systems as boxes, showing how they send signals to each other through the wires between them, as well as how multiple systems can combine to form a larger system whenever smaller boxes are nested within a larger box." | Spivak & Niu, part 1 |
| Control, concurrency, learning | "Notable examples of these formalisms include electrical and digital circuits, quantum circuits, signal flow graphs (used in control theory), Petri nets (used in concurrency theory), probabilistic graphical models like Bayesian networks and factor graphs, and neural networks." | Piedeleu & Zanasi, §1 |
| Language models | "The mathematical structure we employ admits a purely diagrammatic calculus which exposes how the information flows between the words in a sentence in order to make up the meaning of the whole sentence." | Coecke, Sadrzadeh & Clark, abstract |
| Resources | "Monoidal structures are the key ingredient to many applications of categories to real-world settings". | Spivak & Niu, part 1 |

## Sources

- Milewski, *Category Theory for Programmers*, «Monads Categorically» (Monoidal Categories), «Enriched Categories» — `../../official/milewski-ctfp/english/part3/ch06.md`, `../../official/milewski-ctfp/english/part3/ch12.md`
- Spivak & Niu, *Polynomial Functors*, part 1 («Symmetric monoidal products of polynomial functors»; «Wiring diagrams as interaction patterns») — `../../official/poly-book/P1-Polynomials.tex`
- What I Wish I Knew When Learning Haskell, `33-categories` — `haskell-kb/official/wiwinwlh/src/33-categories/monoidal.hs`
- Typeclassopedia, § Applicative (Alternative formulation) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- Piedeleu & Zanasi, *An Introduction to String Diagrams for Computer Scientists* — https://arxiv.org/abs/2305.08768, §1 read at https://arxiv.org/html/2305.08768v3 (read 2026-11-26)
- Coecke, Sadrzadeh & Clark, *Mathematical Foundations for a Compositional Distributional Model of Meaning* — https://arxiv.org/abs/1003.4394 (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- Nushell, `zip`; `tee`; `par-each` — `nushell-kb/official/commands/docs/zip.md`, `nushell-kb/official/commands/docs/tee.md`, `nushell-kb/official/commands/docs/par-each.md`
