# Kleisli category — `kleisli-category`

> **Denotes.** The category built on a monad whose arrows are the embellished arrows of a base category, composed through the monad's multiplication, so that effectful functions compose as if they were plain ones.

**Tier:** 1 · **Book ficha:** `H08` · **Canon note:** `io-effects-edge`

## The shape

- Data: a category `C` and a monad `(m, η, μ)` on it.
- Objects: those of `C`.
- Arrows `a → b`: the Kleisli arrows `a → m b`.
- Identity: `η_a : a → m a`
- Composition: `f : a → m b`, `g : b → m c` give `f >=> g : a → m c`
- `(f >=> g) >=> h = f >=> (g >=> h)`
- `return >=> g = g`
- `f >=> return = f`

```
a ──f──▶ b ──g──▶ c        f : a → m b,  g : b → m c
└── f >=> g ──▶ c          composite : a → m c      identity : return
```

The idea is "embellishing the return types of a bunch of functions in order to piggyback some
additional functionality". With the writer, `(>=>)` runs the first, threads its value into the second
and concatenates the logs; `return x = (x, "")`. It is "an example of a more general mechanism for
embedding effects in pure computations".

## It comes down to Haskell

```haskell
(>=>) :: (a -> Writer b) -> (b -> Writer c) -> (a -> Writer c)      -- Milewski
newtype Kleisli m a b = Kleisli { runKleisli :: a -> m b }          -- Control.Arrow
instance Monad m => Category (Kleisli m) where
  id = Kleisli return
  Kleisli g . Kleisli h = Kleisli (h >=> g)
```

The Typeclassopedia states it inside the monad laws: "these laws say precisely that functions of type
`a -> m b` are the arrows of a category with `(>=>)` as composition! Indeed, this is known as the
*Kleisli category* of the monad `m`." For `IO`, LYAH: "An I/O action is something that, when performed,
will carry out an action with a side-effect". The encoding only approximates the mathematics: the
construction needs a monad — "Not every functor, though, gives rise to a Kleisli category" — and the
laws above are not checked by the compiler.

## The trap

Composing `a -> m b` with plain composition. "we cannot use `Function1.compose` ... The output type of
`parse` is `Option[Int]` whereas the input type of `reciprocal` is `Int`": the composite must thread
the wrapped value, which is what `>=>` does and `.` cannot.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | Arrow's `Raise` DSL "uses an extension receiver which represents a *context* in which errors of a certain type may be raised". Inside an `either` block: "if at some point we `bind()` a `Left` or find a `raise`, we stop and return that value; if we get to the end, we wrap the result in `Right`." | Arrow, Typed errors; Either & Ior |
| TypeScript | Effect: `Effect.gen` sequences effects with `yield*`; "Each operation depends on the successful execution of the previous one. If any error occurs, the execution is short-circuited, and the error is propagated." | Effect, Expected errors |
| Nushell | `try { } catch { }`: "Try to run a block, if it fails optionally run a catch closure." `do --capture-errors, -c`: "Catch errors as the closure runs, and return them." no documented instance found (query: `grep -rli "kleisli\|monad" book lang-guide commands/docs` — 0 files). | `try`; `do` |
| Scala | cats: "`Kleisli[F[_], A, B]` is just a wrapper around the function `A => F[B]`"; `compose` needs `FlatMap[F]`: `Kleisli[F, Z, B](z => k.run(z).flatMap(run))`. | Kleisli (cats) |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| HTTP middleware | http4s: "At its most basic, middleware is a function that takes one service and returns another." "Since middleware returns a `Kleisli`, you can compose it with another middleware." | http4s, Middleware |
| Error pipelines | Wlaschin's recipe: "bind (`>>=`) for integrating monadic functions into the pipeline. Kleisli composition (`>=>`) for composing monadic functions." A template "versatile enough to be used in almost all situations, yet constrained enough to enforce a consistent style". | Railway Oriented Programming |

## Sources

- Milewski, *Category Theory for Programmers*, «Kleisli Categories», «Functoriality» — `../../official/milewski-ctfp/english/part1/ch04.md`, `../../official/milewski-ctfp/english/part1/ch08.md`
- Typeclassopedia, § Monad (Laws), § Category — `haskell-kb/official/typeclassopedia/typeclassopedia.md`
- What I Wish I Knew When Learning Haskell, `33-categories` — `haskell-kb/official/wiwinwlh/src/33-categories/kleisli.hs`
- LYAH, «Input and output» — `haskell-kb/official/lyah/source_md/input-and-output.md`
- cats, Kleisli — https://typelevel.org/cats/datatypes/kleisli.html (read 2026-11-26)
- http4s, Middleware — https://http4s.org/v1/docs/middleware.html (read 2026-11-26)
- Wlaschin, Railway Oriented Programming — https://fsharpforfunandprofit.com/rop/ (read 2026-11-26)
- Arrow, Typed errors — https://arrow-kt.io/learn/typed-errors/ (read 2026-11-26)
- Arrow, Either & Ior (& Result) — https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ (read 2026-11-26)
- Effect, Expected errors — https://effect.website/docs/v3/error-management/expected-errors (read 2026-11-26)
- Nushell, `try`; `do` — `nushell-kb/official/commands/docs/try.md`, `nushell-kb/official/commands/docs/do.md`
