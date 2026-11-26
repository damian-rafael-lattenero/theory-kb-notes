# Comonad — `comonad`

> **Denotes.** The dual of a monad: a type constructor that comes pre-filled with context, with a way to read the value in focus and a way to duplicate the whole context around every value.

**Tier:** 2 · **Book ficha:** `H16` · **Canon note:** `streaming-backpressure`

## The shape

- Data: an endofunctor `W : C → C`.
- `ε : W → I` — extract
- `δ : W → W²` — duplicate
- "Comonad laws are the mirror image of monad laws."
- Co-Kleisli arrows `w a → b`; identity is `extract`; composition `=>=`.
- "The comonad is a comonoid in the category of endofunctors."

```
a b c d e ...      a stream: extract reads a;  duplicate gives
│ │ │ └──────────▶ (c d e ...)
│ │ └────────────▶ (b c d e ...)
│ └──────────────▶ (a b c d e ...)   "a stream of streams, each focused on a different element"
```

"A co-Kleisli arrow performs some computation that is focused on the current value, but it has access
to all the surrounding values." For a stream "a co-Kleisli arrow for a stream is just a digital filter,
and `extend` produces a filtered stream."

## It comes down to Haskell

```haskell
class Functor w => Comonad w where
  extract :: w a -> a
  duplicate :: w a -> w (w a)
  duplicate = extend id
  extend :: (w a -> b) -> w a -> w b
  extend f = fmap f . duplicate
```

"`extract` is the dual of `return`, `duplicate` is the dual of `join`, and `extend` is the dual of
`(=<<)`." For streams the manual's comment reads: "'extend' computes a new Stream from an old, where
the element at position n is computed as a function of everything from position n onwards in the old
Stream". The encoding only approximates the mathematics: the class "is not actually in the standard
Haskell libraries", and the Canon's streaming chapter does not mention comonads (no hit in the mirror).

## The trap

Asking a comonad for `return`. "A comonad, on the other hand, provides the means of extracting a single
value from it. It does not give the means to insert values." A monad has no `extract`; a comonad has no
way in.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: comonad in the Kotlin and Arrow pages read). Flow is documented as "a sequential stream of values that can be produced asynchronously". | Kotlin, Flows |
| TypeScript | no documented instance found (query: comonad in the Effect and fp-ts pages read). Effect documents an input channel: the third type parameter "Represents required dependencies". | Effect, Expected errors |
| Nushell | no documented instance found (query: `grep -rli "comonad" book lang-guide commands/docs` — 0 files). A filter can take the whole stream as one value: "The `$in` variable will collect the pipeline into a value for you, allowing you to access the whole stream as a parameter". | Pipelines |
| Scala | cats gives `Kleisli` an environment motive: "several functions which depend on some environment and want a nice way to compose these functions to ensure they all receive the same environment". | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Stream processing | "a co-Kleisli arrow for a stream is just a digital filter, and `extend` produces a filtered stream"; the moving average gives "the stream of running averages". | Milewski, part 3 ch. 7 |
| Pointers, not opened | The Typeclassopedia's further reading names "what cellular automata have to do with comonads", "a comonadic formulation of functional reactive programming", and Uustalu and Vene's "The Essence of Dataflow Programming" and "Comonadic Notions of Computation". | Typeclassopedia, § Comonad |
| Polynomial systems | "Comonoids in a functor category with respect to the composition product are generally known as *comonads*." | Spivak & Niu, part 2 |

## Sources

- Milewski, *Category Theory for Programmers*, «Comonads» — `../../official/milewski-ctfp/english/part3/ch07.md`
- Spivak & Niu, *Polynomial Functors*, part 2 («The composition product») — `../../official/poly-book/P2-Comonoids.tex`
- Typeclassopedia, § Comonad (Definition, Further reading) — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- What I Wish I Knew When Learning Haskell, `25-streaming` (the Canon chapter; no comonad in the mirror) — `haskell-kb/official/wiwinwlh/src/25-streaming/pipes.hs`
- Not covered by the mirrored manuals — bibliography: Uustalu & Vene, *Comonadic Notions of Computation*, DOI 10.1016/j.entcs.2008.05.029 as printed in the Typeclassopedia (not opened this pass)
- Kotlin, Flows — https://kotlinlang.org/docs/coroutines-flow.html (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- Nushell book, Pipelines — `nushell-kb/official/book/pipelines.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
