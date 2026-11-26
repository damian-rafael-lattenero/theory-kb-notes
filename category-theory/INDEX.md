# Category theory — the map

Learning order: each row uses only what the rows above it introduced. **Tier** 1 = met daily in the
owner's repos, 2 = the mathematics underneath, 3 = applied to his own code and systems. **Ficha** is
the book unit (`agent-brain/docs/book/`). **Canon** is the Haskell note that carries the type
(`haskell-kb/notes/concepts/<id>.md`) — the father's first mapping; a note may correct it, with the
reason. The last two columns are filled from the notes, each cell with its citation there.

## Tier 1 — the shapes a programmer meets daily

| Id | Concept | Ficha | Canon | The question it answers | Haskell landing | In architecture |
|---|---|---|---|---|---|---|
| `category` | Category | H01 | `composition` | What does it take for composition to be well-behaved? | | |
| `functor` | Functor | H02 | `functor` | What does "the same operation on another container" mean, exactly? | | |
| `natural-transformation` | Natural transformation | H03 | `parametricity` | When is a translation between two containers uniform? | | |
| `limit-colimit` | Limit and colimit | H04 | `sum-product-types` | What are product and sum types, freed from syntax? | | |
| `adjunction` | Adjunction | H05 | `currying` | Why does currying work in both directions? | | |
| `monoidal-functor` | Monoidal functor | H06 | `applicative` | Why can applicative effects run side by side, and monadic ones not? | | |
| `monoid-object` | Monoid object | H07 | `monad` | What does "a monad is a monoid in the category of endofunctors" buy? | | |
| `kleisli-category` | Kleisli category | H08 | `io-effects-edge` | How do effectful functions compose as if they were plain ones? | | |
| `f-algebra` | F-algebra and catamorphism | H09 | `recursion-folds` | Why is every fold the unique solution of one equation? | | |
| `free-forgetful` | Free and forgetful functors | H10 | `free-monad-tagless-final` | What separates the syntax of a DSL from its interpreters? | | |

## Tier 2 — the mathematics underneath

| Id | Concept | Ficha | Canon | The question it answers | Haskell landing | In architecture |
|---|---|---|---|---|---|---|
| `exponential-ccc` | Exponential and cartesian closed category | H11 | `first-class-functions` | What is a function-as-a-value, as a mathematical object? | | |
| `yoneda` | Yoneda lemma | H12 | `parametricity` | Why can a type be described by everything you can do with it? | | |
| `kan-extension` | Kan extension | H13 | `free-monad-tagless-final` | What is the most general way to move a construction along a mapping? | | |
| `contravariant-functor` | Contravariant functor | H14 | `functor` | Why does a consumer reverse the direction of its input mapping? | | |
| `profunctor` | Profunctor | H15 | `composition` | What is the common shape of processes, transformers and lenses? | | |
| `comonad` | Comonad | H16 | `streaming-backpressure` | What is a computation that depends on its context? | | |
| `monoidal-category` | Monoidal category and string diagrams | H17 | `applicative` | How do resources and wiring become diagrams that compose? | | |
| `sheaf` | Sheaf | H18 | `denotational-design` | When do locally consistent views agree globally? | | |

## Tier 3 — applied to the owner's code and systems

| Id | Concept | Ficha | Canon | The question it answers | Haskell landing | In architecture |
|---|---|---|---|---|---|---|
| `optics` | Optics | H19 | `sum-product-types` | Why are lenses, prisms and traversals one idea? | | |
| `category-theory-and-ai` | Category theory and AI | H20 | `denotational-design` | Where is this showing up in AI engineering right now? | | |

## Open threads

<Questions a search left unsettled — one per line: the question, then the queries tried.>

File names: `<id>.md` in this directory — for example `category-theory/monoid-object.md`. The Canon
keeps `monad.md`; here the id is `monoid-object`, because the note is about the shape, not the class.
