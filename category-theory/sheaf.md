# Sheaf — `sheaf`

> **Denotes.** Data attached to the regions of a space, consistent on overlaps, such that local pieces that agree glue into one global piece.

**Tier:** 2 · **Book ficha:** `H18` · **Canon note:** `denotational-design`

## The shape

- Background: regions with inclusions form a category (a preorder; "A preorder is a thin category").
- A presheaf assigns to each region a set of local data: "contravariant functors from any category `C` to `Set`".
- The sheaf condition: local data that agree on overlaps have one global section.
- Not stated in any source read this pass: the formal gluing axioms (pending below).
- Limits of such functors are cheap: the functor category "has all small limits and colimits, and they are computed pointwise".

```
U       V          two overlapping views with data that agree on U ∩ V
  ╲   ╱
   U∩V      ───▶   one section over U ∪ V        (when the condition holds)
```

What the sources say of the condition, in words: cellular sheaves are "a natural mathematical
framework for analyzing the global consistency requirements of local computations".

## It comes down to Haskell

No type of the language or of the mirrored manuals names a sheaf or a presheaf (no hit in LYAH,
the Typeclassopedia or wiwinwlh). The nearest thing the manuals carry is the presheaf on `Hask`
itself, the contravariant functor (see `contravariant-functor`): `newtype Op r a = Op (a -> r)`.
The encoding only approximates the mathematics: a presheaf is not yet a sheaf, and no manual states
the gluing condition.

## The trap

Assuming that views which are right on their own are consistent together. "Models of specific
phenomena fail when multiple sensor types are combined into a complex network, because they cannot
assemble a global picture consistently." Robinson's measure of that failure is the consistency radius,
and "The consistency radius of the original data places a lower bound on the amount of distortion
incurred by the fusion process."

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: sheaf, or overlapping views, in the Kotlin and Arrow pages read). | Arrow, Wrapper types |
| TypeScript | no documented instance found (query: sheaf in the Effect, fp-ts and monocle-ts pages read). | fp-ts |
| Nushell | Overlap is resolved by overwrite, not by agreement: `merge`, "Merge the input with a record or table, overwriting values in matching columns." no documented instance found (query: `grep -rli "sheaf" book lang-guide commands/docs` — 0 files). | `merge` |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Sensor fusion | Sheaves provide tools "to allow representations of locally valid datasets in which the datatypes and contexts vary". The analysis "avoid[s] both of these extremes by specifying information where it occurs – locally at each data source – and then uses global relationships to constrain how these data are interpreted". | Robinson, §1 |
| Distributed tasks | "We establish cellular sheaves as a natural mathematical framework for analyzing the global consistency requirements of local computations"; a task sheaf relates "both the distributed system and task, in which terminating solutions are precisely its global sections". | Felber et al., abstract |
| Agent memory | "the system state is a copresheaf `I_t: S_b -> Set`, and provenance is the category of elements". | Buehler, abstract |
| A negative result | "Three negative results on consistency-style categorical priors (sheaf smoothing, adjunction round-trip, curvature regularization)". | Kari et al., abstract |

## Sources

- Milewski, *Category Theory for Programmers*, «Limits and Colimits» (presheaves), «Categories Great and Small» — `../../official/milewski-ctfp/english/part2/ch02.md`, `../../official/milewski-ctfp/english/part1/ch03.md`
- Spivak & Niu, *Polynomial Functors*, part 1 (limits of functors computed pointwise; its `refs.bib` cites Mac Lane & Moerdijk, *Sheaves in Geometry and Logic*, Springer 1992) — `../../official/poly-book/P1-Polynomials.tex`, `../../official/poly-book/refs.bib`
- Robinson, *Sheaves are the canonical datastructure for sensor integration* — https://arxiv.org/abs/1603.01446, §1–2 read at https://arxiv.org/html/1603.01446v3 (read 2026-11-26)
- Felber et al., *A Sheaf-Theoretic Characterization of Tasks in Distributed Systems* — https://arxiv.org/abs/2503.02556 (read 2026-11-26)
- Buehler, *Self-Revising Discovery Systems for Science* — https://arxiv.org/abs/2606.01444 (read 2026-11-26)
- Kari et al., *The Cognitive Categorical Transformer* — https://arxiv.org/abs/2605.28864 (read 2026-11-26)
- Not covered by the mirrored manuals — bibliography: Mac Lane & Moerdijk, *Sheaves in Geometry and Logic* (not opened this pass); the gluing axioms are pending
- Arrow, Wrapper types — https://arrow-kt.io/learn/typed-errors/wrappers/ (read 2026-11-26)
- fp-ts, introduction — https://gcanti.github.io/fp-ts/ (read 2026-11-26)
- Nushell, `merge` — `nushell-kb/official/commands/docs/merge.md`
