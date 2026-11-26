# Optics — `optics`

> **Denotes.** Data accessors that read and write one component of a data structure and are first-class, composable values: lenses, prisms and traversals are its kinds, for fields, variants and elements.

**Tier:** 3 · **Book ficha:** `H19` · **Canon note:** `sum-product-types`

## The shape

- A lens on a whole `a` with focus `s`: `get : a → s` and `set : a → s → a`.
- The same thing as one arrow: a coalgebra `coalg_s : a → Store s a`, with `Store s a = Store (s -> a) s`.
- Law GETPUT: `set a (get a) = a`
- Composition: an accessor for a part composes with one for the whole that contains it.
- One idea behind the kinds: "The framework is based around the notion of profunctors, a flexible generalization of functions."

```
        get : a → s
   a ─────────────────▶ s        a is the whole, s the part
   a ◀───────────────── s        set : a → s → a
```

The problem it answers: "data accessors are traditionally not first-class citizens, combinable in their
own right". "Data accessors allow one to read and write components of a data structure, such as the
fields of a record, the variants of a union, or the elements of a container."

## It comes down to Haskell

```haskell
data Store s a = Store (s -> a) s
instance Comonad (Store s) where
  extract (Store f s) = f s
  duplicate (Store f s) = Store (Store f) s
```

"A lens can be written as a coalgebra", and the first coherence condition "translates to" the law
above. The encoding only approximates the mathematics: the mirror gives the get/set pair on one focus;
prisms and traversals need the profunctor representation, and no mirrored manual has a `Profunctor`
section. What the manuals do say: "`Traversable` forms a core component of Edward Kmett's lens
library", and the Yoneda embedding "provides a very useful representation of lenses from the
`Control.Lens` library".

## The trap

A `set` that rebuilds the whole from the part. It drops every other field, so `set a (get a)` is not
`a` unless the rest was default. "This is the lens law that expresses the fact that if you set a field
of the structure `a` to its previous value, nothing changes."

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: lens or optics in the Kotlin and Arrow pages read). The standard library documents configuration in place: "Object configuration: `apply`". | Kotlin, Scope functions |
| TypeScript | monocle-ts: "`Lenses` require the field they are directed at to be *mandatory*"; an `Optional` is "a sort of partial Lens"; "composing an `Optional` and a `Lens` always produces an `Optional`"; `modify` "lift a function `string => string` to a function `Employee => Employee`". | monocle-ts |
| Nushell | Cell paths address a part: `get`, "Extract data using a cell path."; `update`, "Update an existing column to have a new value." — `open Cargo.toml \| update workspace.dependencies.base64 0.24.2 \| save Cargo_new.toml`. No law is documented (query: `grep -rli "lens" book lang-guide commands/docs` — 0 files). | `get`; `update`; Pipelines |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Interaction protocols | A morphism of polynomial functors is "a *dependent lens*, or a *lens* for short"; the next section is "Dependent lenses as interaction protocols". | Spivak & Niu, part 1 |
| Wiring | "The box itself is not a dynamical system, but it becomes a dynamical system once we equip it with a lens from a state system to the interface the box represents." | Spivak & Niu, part 1 |
| Data access | With the profunctor framework "Data accessors become first-class citizens."; it needs "higher-order functions", "parametrized types" and "some mechanism for separating interfaces from implementations". | Pickering, Gibbons & Wu, abstract |
| Between services | — (source pending: a lens between two services or two layers). The lead of a paper by Meyer, Giarrusso and Eichberg was not found by two searches. | |

## Sources

- Milewski, *Category Theory for Programmers*, «Algebras for Monads» (Lenses), «Yoneda Embedding», «Functoriality» — `../../official/milewski-ctfp/english/part3/ch09.md`, `../../official/milewski-ctfp/english/part2/ch06.md`, `../../official/milewski-ctfp/english/part1/ch08.md`
- Spivak & Niu, *Polynomial Functors*, part 1 («The category of polynomial functors»; «Dynamical systems as dependent lenses») — `../../official/poly-book/P1-Polynomials.tex`
- Typeclassopedia, § Traversable (Further reading) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- Pickering, Gibbons & Wu, *Profunctor Optics: Modular Data Accessors* — https://arxiv.org/abs/1703.10857 (read 2026-11-26)
- Kotlin, Scope functions — https://kotlinlang.org/docs/scope-functions.html (read 2026-11-26)
- monocle-ts — https://gcanti.github.io/monocle-ts/ (read 2026-11-26)
- Nushell, `get`; `update`; Pipelines — `nushell-kb/official/commands/docs/get.md`, `nushell-kb/official/commands/docs/update.md`, `nushell-kb/official/book/pipelines.md`
