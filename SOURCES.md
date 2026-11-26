# Sources

Every web source carries the date it was read. A mirror is listed only when its license allows a
local copy; paid books are cited, never copied. An unofficial conversion inherits the license of the
work it converts — record both.

Last pass: 2026-11-26.

## Mirrors under `../official/`

| Dir | Upstream | Commit | Date | License | Format |
|---|---|---|---|---|---|
| `milewski-ctfp` | https://github.com/ktgw0316/milewski-ctfp-markdown | `0d6dd50` | 2026-10-22 | CC BY-SA 4.0 — see the two notes below | Markdown |
| `poly-book` | https://github.com/ToposInstitute/poly | `f9d60e9` | 2024-07-17 | MIT — see the note below | LaTeX |

Each mirror is a shallow clone of its upstream, pinned at the commit in the table. Update with
`git -C ../official/<name> pull --depth 1`, then re-check that every path cited in `category-theory/`
still exists. The mirrors are NOT part of this git repo.

**`milewski-ctfp` — an unofficial conversion.** It converts Bartosz Milewski's blog series *Category
Theory for Programmers*; its README states that it builds on the LaTeX/PDF conversion by Igal Tabachnik
and the epub conversion by Diogo Felix.

- License of the conversion: CC BY-SA 4.0, read in `english/license.md` and in `LICENSE.md` of the
  mirror.
- License of the original: NOT captured. The preface page of the blog was read on 2026-11-26 and the
  scrape returned no license statement. The LaTeX conversion it builds on declares "with permission" in
  its README and CC BY-SA 4.0 in its own half-title (both read in a scratch clone, not mirrored).
- Citation path: `../official/milewski-ctfp/english/part<1-3>/ch<nn>.md`.

**`poly-book` — Spivak & Niu, *Polynomial Functors: A General Theory of Interaction*.** A work in
progress; the repo README links the built PDF at topos.site.

- License: MIT, read in `LICENSE` at the repo root (copyright 2020 David Spivak). A third-party wiki
  page states "Text licensed under CC BY-NC 4.0" — seen only in a search snippet, not opened. Both
  licenses allow a verbatim local copy; the repo's own `LICENSE` is the one recorded.
- Citation path: `../official/poly-book/P<n>-<Name>.tex`.

**Read-only mirrors consulted, outside this repo.** `haskell-kb/official/` (`lyah` `1e60d10`,
`typeclassopedia` `11a9f62`, `wiwinwlh` `7d125ec`) and `nushell-kb/official/` (`621bc74`, 2026-11-17).
They are cited by path and were not changed.

## Books

| Work | Author | Identifier | Read at | Free to read? |
|---|---|---|---|---|
| Category Theory for Programmers | Milewski | blog series; no ISBN seen | `../official/milewski-ctfp/english/` | Yes: the blog; the conversion is CC BY-SA 4.0 |
| Polynomial Functors: A General Theory of Interaction | Spivak & Niu | work in progress; none seen | `../official/poly-book/` | Yes (repo README) |
| Seven Sketches in Compositionality: An Invitation to Applied Category Theory | Fong & Spivak, 2018 | arXiv 1803.05316 (v3, 2018-10-12) | https://arxiv.org/abs/1803.05316 — abstract page only | Yes on arXiv; PDF only — cited, not copied |
| Basic Category Theory | Leinster, 2016 | arXiv 1612.09375 (v2, 2025-08-26) | https://arxiv.org/abs/1612.09375 — abstract page only | Yes on arXiv; PDF only — cited, not copied |
| An Introduction to String Diagrams for Computer Scientists | Piedeleu & Zanasi, 2023 | arXiv 2305.08768 (v3, 2023-11-22) | https://arxiv.org/abs/2305.08768 (abstract page) and §1 of https://arxiv.org/html/2305.08768v3 | Yes on arXiv; cited, not copied |

Only what the "Read at" column says was read. An abstract supports its own sentences and nothing more.

## Papers

| Work | Authors, year | Identifier | Read at | Used for |
|---|---|---|---|---|
| Sheaves are the canonical datastructure for sensor integration | Robinson, 2016 (v3); *Information Fusion* 36, 208–224, 2017 per the Scholar listing | arXiv 1603.01446 | https://arxiv.org/abs/1603.01446 and §1–2 of https://arxiv.org/html/1603.01446v3 | `sheaf` |
| A Sheaf-Theoretic Characterization of Tasks in Distributed Systems | Felber et al., 2025 (v2) | arXiv 2503.02556 | https://arxiv.org/abs/2503.02556 — abstract page | `sheaf` |
| Functorial Data Migration | Spivak, 2010 (v4, 2013) | arXiv 1009.1166 | https://arxiv.org/abs/1009.1166 — abstract page | `category`, `functor`, `natural-transformation`, `kan-extension` |
| Algebraic Databases | Schultz, Spivak, Vasilakopoulou & Wisnesky, 2016 (v3, 2025-01-16) | arXiv 1602.03501 | https://arxiv.org/abs/1602.03501 — abstract page | `profunctor` |
| Profunctor Optics: Modular Data Accessors | Pickering, Gibbons & Wu, 2017 | arXiv 1703.10857 | https://arxiv.org/abs/1703.10857 — abstract page | `profunctor`, `optics` |
| Backprop as Functor: A compositional perspective on supervised learning | Fong, Spivak & Tuyéras, 2017 (v3, 2019) | arXiv 1711.10455 | https://arxiv.org/abs/1711.10455 — abstract page | `monoidal-functor`, `category-theory-and-ai` |
| Mathematical Foundations for a Compositional Distributional Model of Meaning | Coecke, Sadrzadeh & Clark, 2010 | arXiv 1003.4394 | https://arxiv.org/abs/1003.4394 — abstract page | `monoidal-category`, `category-theory-and-ai` |
| A Categorical Analysis of Large Language Models and Why LLMs Circumvent the Symbol Grounding Problem | Floridi, Jia & Tohmé, 2025 | arXiv 2512.09117 | https://arxiv.org/abs/2512.09117 — title verified twice; the abstract was seen only in the Scholar snippet | `category-theory-and-ai` |
| LeanCat: A Benchmark Suite for Formal Category Theory in Lean (Part I: 1-Categories) | Xu et al., 2025 (v2, 2026-02-25) | arXiv 2512.24796 | https://arxiv.org/abs/2512.24796 — abstract page | `category-theory-and-ai` |
| Self-Revising Discovery Systems for Science: A Categorical Framework for Agentic Artificial Intelligence | Buehler, 2026 (v2) | arXiv 2606.01444 | https://arxiv.org/abs/2606.01444 — abstract page | `functor`, `kan-extension`, `sheaf`, `category-theory-and-ai` |
| The Cognitive Categorical Transformer: Category-Theoretic Inductive Biases for Language Modeling | Kari et al., 2026 | arXiv 2605.28864 | https://arxiv.org/abs/2605.28864 — abstract page | `sheaf`, `category-theory-and-ai` |
| Rethinking AI: From Functions to Functors | Mahadevan, 2026 — *Proceedings of the AAAI Conference on Artificial Intelligence* 40(46), 39737–39744 | DOI 10.1609/aaai.v40i46.41329 | https://ojs.aaai.org/index.php/AAAI/article/view/41329 — abstract page | `functor`, `category-theory-and-ai` |
| Conflict-free Replicated Data Types | Preguiça, Baquero & Shapiro, author version of 2018-02-20 | none captured (the file name says Springer 2018) | https://www.lip6.fr/Marc.Shapiro/papers/2018/CRDTs-Springer2018-authorversion.pdf — first 30000 characters | `monoid-object` |

## Web

The pages of a language's documentation are cited in the language table of the notes listed; the ids
are in learning order.

| Page | Author | URL | Read at | Used for |
|---|---|---|---|---|
| Word count is a monoid homomorphism and, who cares? (2013-04-30) | David M. Andrzejewski | https://blog.david-andrzejewski.com/mapreduce-monoid.html | 2026-11-26, whole page | `monoid-object` |
| Event Sourcing: Projections | domaincentric.net | https://domaincentric.net/blog/event-sourcing-projections | 2026-11-26, first 6000 characters | `f-algebra` |
| Middleware (http4s v1) | http4s | https://http4s.org/v1/docs/middleware.html | 2026-11-26, first 7000 characters | `category`, `kleisli-category` |
| Kleisli (cats) | Typelevel | https://typelevel.org/cats/datatypes/kleisli.html | 2026-11-26, first 6000 characters | `category`, `functor`, `natural-transformation`, `adjunction`, `monoidal-functor`, `monoid-object`, `kleisli-category`, `free-forgetful`, `exponential-ccc`, `yoneda`, `kan-extension`, `contravariant-functor`, `profunctor`, `comonad` |
| Railway Oriented Programming | Scott Wlaschin | https://fsharpforfunandprofit.com/rop/ | 2026-11-26, whole page | `monoidal-functor`, `monoid-object`, `kleisli-category` |
| Typed errors | Arrow | https://arrow-kt.io/learn/typed-errors/ | 2026-11-26, whole page | `natural-transformation`, `limit-colimit`, `adjunction`, `monoidal-functor`, `monoid-object`, `kleisli-category`, `f-algebra`, `free-forgetful`, `yoneda`, `kan-extension`, `contravariant-functor`, `profunctor`, `monoidal-category`, `sheaf`, `category-theory-and-ai` |
| Wrapper types | Arrow | https://arrow-kt.io/learn/typed-errors/wrappers/ | 2026-11-26, whole page | `natural-transformation`, `limit-colimit`, `monoidal-functor`, `monoid-object`, `kleisli-category`, `f-algebra`, `free-forgetful`, `yoneda`, `contravariant-functor`, `profunctor`, `monoidal-category`, `sheaf` |
| Either & Ior (& Result) | Arrow | https://arrow-kt.io/learn/typed-errors/wrappers/either-and-ior/ | 2026-11-26, whole page | `limit-colimit`, `adjunction`, `monoidal-functor`, `monoid-object`, `kleisli-category`, `f-algebra`, `free-forgetful`, `contravariant-functor`, `monoidal-category` |
| Type classes (former page) | Arrow | https://arrow-kt.io/learn/typeclasses/intro/ | 2026-11-26 — returns 404 | `functor` (negative evidence) |
| Effect vs fp-ts | Effect | https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts | 2026-11-26, first 6000 characters | `category`, `natural-transformation`, `adjunction`, `exponential-ccc`, `yoneda`, `contravariant-functor`, `monoidal-category`, `category-theory-and-ai` |
| Expected errors | Effect | https://effect.website/docs/v3/error-management/expected-errors | 2026-11-26, first 9000 characters | `functor`, `natural-transformation`, `limit-colimit`, `monoidal-functor`, `monoid-object`, `kleisli-category`, `free-forgetful`, `comonad`, `monoidal-category` |
| fp-ts — introduction | Giulio Canti | https://gcanti.github.io/fp-ts/ | 2026-11-26, whole page | `category`, `functor`, `natural-transformation`, `f-algebra`, `monoid-object`, `kan-extension`, `sheaf` |
| monocle-ts — home | Giulio Canti | https://gcanti.github.io/monocle-ts/ | 2026-11-26, whole page | `profunctor`, `optics` |
| Scope functions | Kotlin | https://kotlinlang.org/docs/scope-functions.html | 2026-11-26, first 9000 characters | `category`, `exponential-ccc`, `optics` |
| Null safety | Kotlin | https://kotlinlang.org/docs/null-safety.html | 2026-11-26, first 5000 characters | `functor`, `limit-colimit` |
| Flows | Kotlin | https://kotlinlang.org/docs/coroutines-flow.html | 2026-11-26, first 6000 characters | `functor`, `f-algebra`, `comonad` |
| `Option` in `std::option` | Rust | https://doc.rust-lang.org/std/option/enum.Option.html | 2026-11-26, first 9000 characters | `functor` |
| Category Theory for Programmers: The Preface | Bartosz Milewski | https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/ | 2026-11-26, whole page | `category`; the license check above |
