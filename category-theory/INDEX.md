# Category theory — the map

Learning order: each row uses only what the rows above it introduced. **Tier** 1 = met daily in the
owner's repos, 2 = the mathematics underneath, 3 = applied to his own code and systems. **Ficha** is
the book unit (`agent-brain/docs/book/`). **Canon** is the Canon note
(`haskell-kb/notes/concepts/<id>.md`) that carries the type in Haskell; *nearest* marks the closest one
where no Canon note carries it. The last two columns are filled from the notes, each cell with its
citation there.

Pass of 2026-11-26. Of the twenty notes, every cell that reads *pending* is a connection no source
opened in that pass draws; the queries are under "Open threads".

## Tier 1 — the shapes a programmer meets daily

| Id | Concept | Ficha | Canon | The question it answers | Haskell landing | In architecture |
|---|---|---|---|---|---|---|
| `category` | Category | H01 | `composition` | What does it take for composition to be well-behaved? | `(.)` and `id` on `(->)`; the `Category` class, laws unchecked | Decomposition plus composition (Milewski); http4s middleware; a schema as a category (Spivak) |
| `functor` | Functor | H02 | `functor` | What does "the same operation on another container" mean, exactly? | `class Functor f where fmap :: (a -> b) -> f a -> f b`; two laws unchecked | Database instances as set-valued functors (Spivak); agent state (Buehler); an AI foundation (Mahadevan) |
| `natural-transformation` | Natural transformation | H03 | nearest `parametricity` | When is a translation between two containers uniform? | No class: `forall a. F a -> G a`, natural by parametricity | Pending: no source read places it in a running system |
| `limit-colimit` | Limit and colimit | H04 | `sum-product-types` | What are product and sum types, freed from syntax? | `(a, b)` and `Either e a`; no limit of a general diagram | Pending: no system-design source read |
| `adjunction` | Adjunction | H05 | `currying` | Why does currying work in both directions? | `curry` and `uncurry`; `unit` and `counit`; the laws are in no manual | Deferred evaluation of expression trees (Milewski); Seven Sketches applications |
| `monoidal-functor` | Monoidal functor | H06 | `applicative` | Why can applicative effects run side by side, and monadic ones not? | `Applicative`; its `Monoidal` formulation with `unit` and `(**)` | Gradient descent as a monoidal functor (Fong, Spivak & Tuyéras); validation pipelines (Wlaschin) |
| `monoid-object` | Monoid object | H07 | `monad`, `semigroup-monoid` | What does "a monad is a monoid in the category of endofunctors" buy? | The `Monoid` laws and the `Monad` laws in `>=>` | CRDT merge as a join-semilattice (Preguiça et al.); word count as a monoid homomorphism (Andrzejewski); programs under `;` |
| `kleisli-category` | Kleisli category | H08 | `monad`, `io-effects-edge` | How do effectful functions compose as if they were plain ones? | `>=>` as composition, `return` as identity; `Kleisli m` as a `Category` | http4s middleware as Kleisli composition; railway-oriented error pipelines (Wlaschin) |
| `f-algebra` | F-algebra and catamorphism | H09 | `recursion-folds` | Why is every fold the unique solution of one equation? | `cata alg = alg . fmap (cata alg) . unFix`; `foldr` as its list case | Event-sourcing projections as a fold over the log (domaincentric.net) |
| `free-forgetful` | Free and forgetful functors | H10 | `free-monad-tagless-final` | What separates the syntax of a DSL from its interpreters? | `Free f a`; a functor as the syntax, a function as the interpreter | Deferred evaluation (Milewski); a console DSL and its interpreter (wiwinwlh); sagas pending |

## Tier 2 — the mathematics underneath

| Id | Concept | Ficha | Canon | The question it answers | Haskell landing | In architecture |
|---|---|---|---|---|---|---|
| `exponential-ccc` | Exponential and cartesian closed category | H11 | `first-class-functions` | What is a function-as-a-value, as a mathematical object? | `curry` and `uncurry`; the manual's `CCC` class sketch | Pending: no system-design source read |
| `yoneda` | Yoneda lemma | H12 | nearest `parametricity` | Why can a type be described by everything you can do with it? | `forall x. (a -> x) -> F x ≅ F a`; in no manual | Callbacks and CPS in UIs, asynchronous and concurrent programming (Milewski) |
| `kan-extension` | Kan extension | H13 | nearest `free-monad-tagless-final` (Milewski ties Kan extensions to the free functor, which no Canon note names) | What is the most general way to move a construction along a mapping? | `Ran`, `Lan`, `FreeF` as encodings; in no manual | Agent memory carried by `Lan` across a schema change (Buehler); schema migration pending |
| `contravariant-functor` | Contravariant functor | H14 | nearest `functor` (no Canon note on `Contravariant`) | Why does a consumer reverse the direction of its input mapping? | `contramap :: (b -> a) -> (f a -> f b)`; the class is in no manual | Pending: no system-design source read |
| `profunctor` | Profunctor | H15 | nearest `composition` (no Canon note on `Profunctor`) | What is the common shape of processes, transformers and lenses? | `class Profunctor p` with `dimap`; in no manual | Databases as a proarrow equipment (Schultz et al.); modular data access (Pickering et al.); dependent lenses as interaction (Spivak & Niu) |
| `comonad` | Comonad | H16 | — (no Canon note: the Typeclassopedia has § Comonad) | What is a computation that depends on its context? | The `Comonad` class: not in the standard libraries, not in the streaming chapter | A stream as a digital filter (Milewski); dataflow and FRP as pointers not opened |
| `monoidal-category` | Monoidal category and string diagrams | H17 | nearest `applicative` | How do resources and wiring become diagrams that compose? | The manual's `Monoidal` class sketch; no string diagram in any manual | Wiring diagrams as interaction patterns (Spivak & Niu); circuits, Petri nets, neural networks (Piedeleu & Zanasi); meaning as diagrams (Coecke et al.) |
| `sheaf` | Sheaf | H18 | nearest `denotational-design` (no Canon note on presheaves) | When do locally consistent views agree globally? | No type: in no manual | Sensor fusion (Robinson); distributed tasks (Felber et al.); agent state as a copresheaf (Buehler) |

## Tier 3 — applied to the owner's code and systems

| Id | Concept | Ficha | Canon | The question it answers | Haskell landing | In architecture |
|---|---|---|---|---|---|---|
| `optics` | Optics | H19 | `sum-product-types`, `foldable-traversable` | Why are lenses, prisms and traversals one idea? | A lens as a `Store` coalgebra; GETPUT; `Traversable` and the lens library | Dependent lenses as interaction protocols and wiring (Spivak & Niu); first-class data access (Pickering et al.); between services pending |
| `category-theory-and-ai` | Category theory and AI | H20 | nearest `denotational-design` | Where is this showing up in AI engineering right now? | Nothing: the manuals have no text on learning; LeanCat formalizes in Lean | Read 2026-11-26: training, language, agents, evaluation, one negative result |

## Open threads

A lead is a page a search surfaced; none was opened, so none is cited in a note. The scrape budget of
the pass (40) went to the rows above.

- Natural transformation in a running system (an adapter between two representations, a
  schema-to-schema migration). Queries: `natural transformation as adapter between representations
  category theory software design "schema migration"`; the two database abstracts read say *functors*.
  Leads: *Category Theory for Software Diagnostics, Observability, and Debugging*; *On-Demand Schema
  Migrations for Multi-Model Data Integration*.
- Limit and colimit in system design. Query: `category theory colimit pushout software architecture
  design pattern services composition "colimit"`. Leads: Smith, *Composition by Colimit and Formal
  Software Development* (Specware); Fiadeiro, *Theory and Practice of Software Architecture*.
- Cartesian closed category in system design. Query: `"cartesian closed category" software
  architecture dependency injection configuration design`. No lead.
- Contravariant functor in system design. Query: `contravariant functor consumer design pattern
  architecture "contramap" logger renderer decoder`. Leads: Seemann, *Contravariant functors* (2021);
  typeclasses.com, *Understanding contravariance*.
- A saga or a workflow as a free structure. Queries: `saga pattern free monad workflow interpreter DSL
  "free monad" microservices orchestration`; `saga pattern "free monad" workflow interpreter
  distributed transactions`. No source.
- A lens between two services or layers. Queries: `Meyer Giarrusso Eichberg "Distributing Lenses"
  distributed systems`; scholar `Meyer Giarrusso Eichberg lenses compositional reuse distributed
  systems`; scholar `lenses distributed systems "bidirectional transformations" microservices`. The
  lead was not found at all.
- Is the merge of a state-based CRDT a monoid object? The paper read says join-semilattice; a source
  saying that a join-semilattice is a commutative idempotent monoid was not opened. Query: `CRDT
  join-semilattice "commutative idempotent monoid" semilattice monoid merge`. Leads: Meiklejohn (UCLouvain
  repository); the Oxford *Categorical Quantum Mechanics* notes.
- Are Spivak's three data-migration functors Kan extensions? Query: `Spivak "data migration" "Kan
  extension" left Kan extension sigma pi delta schema functor`. Leads: Wisnesky & Spivak, *Fast Left
  Kan Extensions Using The Chase*; Wisnesky's dissertation.
- String diagrams for service composition. Queries: `string diagrams monoidal category software
  architecture service composition wiring microservices paper`; `"string diagrams" microservices
  architecture composition categorical wiring diagram services paper`. No source for services. Lead:
  Arellanes, *Models of high-level computation* (2025).
- An "ACT for AI" workshop. Queries: `"ACT for AI" workshop applied category theory artificial
  intelligence categorical cybernetics`; `"Applied Category Theory" workshop on AI 2026 "ACT for AI"
  OR "category theory and AI" symposium`. No official page found.
- Categorical cybernetics, 2024–2026. Query: `"categorical cybernetics" 2025 2026 paper
  compositional systems feedback`. Leads: Hedges & Sakamoto, *Reinforcement learning in categorical
  cybernetics*; Capucci, *Structural primitives for cybernetics*; the survey *Categorical Frameworks
  for AI* (Transactions of the Japanese Society for Artificial Intelligence 41(4)).
- The gluing axioms of a sheaf, from a text that can be mirrored. Queries: `sheaf theory lecture notes
  github LaTeX "Creative Commons" OR "CC BY" introduction to sheaves computer science`; `sheaf theory
  open textbook "creative commons" github source gluing sections presheaf lecture notes`. Leads: Rosiak,
  *Sheaf Theory through Examples* (CC BY-NC-ND, PDF only — citable, not mirrorable); Sterling, *Sheaf
  semantics of termination-insensitive noninterference*.
- What Arrow 2.x documents about type classes. The former page returns 404 (read 2026-11-26). Query:
  `Arrow Kotlin 2.0 release notes type classes removed Functor Monad Raise migration`. Leads, snippets
  only: *Arrow 2.0 release*; *Migration to Arrow 2.0 / 1.2*.
- The comonad papers the Typeclassopedia names. Query: scholar `Uustalu Vene "Comonadic Notions of
  Computation"` (found the ENTCS page, not opened). Not searched: *The Essence of Dataflow
  Programming*; *Recursion schemes from comonads*.
- Not opened and not searched for want of budget: Hughes, *Generalising monads to arrows*; McBride &
  Paterson, *Applicative programming with effects*; Swierstra, *Data types à la carte*; Boisseau &
  Gibbons, *What You Needa Know about Yoneda* (DOI 10.1145/3236779, seen in Scholar); Milewski,
  *Lenses, Stores, and Yoneda*; Shapiro et al. 2011 (HAL behind an anti-bot challenge; the 2018 author
  version was read instead); Lin, *Monoidify!* (arXiv 1304.7544, named by Andrzejewski's post);
  Kleppmann, *Local-first software*; Riehl, Awodey, Mac Lane, Spivak's *Category Theory for the
  Sciences*, Fong, Spivak & Pistrak.
- *Algebraic data migration*: scholar `... Wisnesky Spivak Schultz Vasilakopoulou Kan extensions` and
  the arXiv title search both returned nothing; its identifier is unknown.
- Floridi, Jia & Tohmé: the abstract page returned navigation only; the abstract was seen as a
  Scholar snippet. The paper says what it says only as far as that snippet goes.
- Esparza-Peidro, Muñoz-Escoí & Bernabéu-Aubán, *Modeling microservice architectures* (2024): abstract
  and introduction read; they describe a MOF syntax with hypergraph-based semantics and no category
  theory in those two sections. Settled: not a source for this map.

File names: `<id>.md` in this directory — for example `category-theory/monoid-object.md`. The Canon
keeps `monad.md`; here the id is `monoid-object`, because the note is about the shape, not the class.
