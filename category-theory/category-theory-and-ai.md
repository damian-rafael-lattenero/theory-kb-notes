# Category theory and AI — `category-theory-and-ai`

> **Denotes.** Where the shapes of this map are showing up in machine-learning engineering: learning as a functor, meaning as a diagrammatic calculus, an agent's memory as a functor between schema categories.

**Tier:** 3 · **Book ficha:** `H20` · **Canon note:** `denotational-design`

**Read on 2026-11-26.** Most rows were read as an abstract page only, as the last column says; this field
moves fastest of all, so re-read every row before relying on it.

## The shape

Each shape below is defined in its own note; here is only where a source read this pass puts it in AI.

| Shape | What the source says | Source, and what was read |
|---|---|---|
| Functor | "We propose a new theoretical foundation for artificial intelligence (AI) and machine learning (ML), building on ideas in pure mathematics relating to categories and functors." | Mahadevan, AAAI 2026 — abstract page |
| Monoidal functor | "gradient descent—with respect to a fixed step size and an error function satisfying a certain property—defines a monoidal functor from a category of parametrised functions to this category of update rules." | Fong, Spivak & Tuyéras — abstract page |
| Monoidal calculus | "The mathematical structure we employ admits a purely diagrammatic calculus which exposes how the information flows between the words in a sentence in order to make up the meaning of the whole sentence." | Coecke, Sadrzadeh & Clark — abstract page |
| Left Kan extension | "Discovery is instead a verified regime transition `u: S_b -> S_b'`: old artifacts are preserved, transported by the left Kan extension `Lan_u I_t`, and compared with the post-transition state to identify residual content beyond functorial transport." | Buehler, 2026 — abstract page |
| Sheaf, adjunction | "Three negative results on consistency-style categorical priors (sheaf smoothing, adjunction round-trip, curvature regularization)" | Kari et al., 2026 — abstract page |
| Formal proofs | "a challenging benchmark comprising 100 fully formalized category-theory tasks in Lean" | Xu et al., 2025 (v2, 2026) — abstract page |

## It comes down to Haskell

No Haskell type came out of these papers this pass: each shape lands where its own note says
(`functor`, `monoidal-functor`, `monoidal-category`, `kan-extension`, `sheaf`). The mirrored manuals
have no text on learning — no hit for backprop, gradient descent or language model in LYAH, the
Typeclassopedia or wiwinwlh. The formalization the sources name is Lean, not Haskell. The encoding
only approximates the mathematics in the usual way: the papers describe structures, a library would
have to pick instances, and none read here ships one.

## The trap

Taking a categorical title for a working system. Three of the sources say what did not work: the
"consistency-style categorical priors" above, and a benchmark where "the best state-of-the-art model
solves only 12.0% of tasks at pass@4, with performance collapsing from 55.0% on Easy tasks to 0.0% on
High-difficulty tasks, highlighting a failure in compositional generalization". The shape being right
does not make the loss term, or the model, work.

## What other languages make of it

| Language | What its library documents | Source |
|---|---|---|
| Kotlin | no documented instance found (query: category theory, functor or lens in an AI context in the Kotlin and Arrow pages read). | Arrow, Typed errors |
| TypeScript | no documented instance found (query: category theory, functor or lens in an AI context in the Effect, fp-ts and monocle-ts pages read). | Effect vs fp-ts |
| Nushell | The documented touchpoint with AI has no category theory in it: "The Model Context Protocol (MCP) is a standard way for AI agents and other LLM-based tools to call tools that run on your machine. Nushell has a built-in MCP server." no documented instance found (query: `grep -rli "functor\|category theory" book lang-guide commands/docs` — 0 files). | MCP Server |

## Where it emerges in architecture

| Place | What the source says | Source |
|---|---|---|
| Training | The update rules of gradient descent "may be composed"; the result "provides a structural perspective on backpropagation, as well as a broad generalisation of neural networks". | Fong, Spivak & Tuyéras, abstract |
| Language and LLMs | DisCoCat lifts the type reductions of a grammar "to morphisms in a category". A 2025 paper by Floridi, Jia and Tohmé presents a categorical analysis of how humans and LLMs transform content; its title and its Scholar snippet were read, its abstract page returned navigation only. | Coecke et al.; Floridi et al. |
| Agents | An agent's state "is a copresheaf `I_t: S_b -> Set`"; the authors conclude that "category theory can be both a mathematical language for discovery and an engineering specification for self-revising AI discovery systems". | Buehler, abstract |
| Evaluation | LeanCat measures "library-grounded abstraction"; "the best state-of-the-art model solves only 12.0% of tasks at pass@4". | Xu et al., abstract |
| A negative result | A 306M-parameter model "augments a pretrained GPT-2 Small backbone with cognitively grounded components derived from category theory"; three consistency-style priors did not help. | Kari et al., abstract |
| An open direction | The Poly book is read by "everyone from algebraic geometers to neuroscientists and AI developers". | Spivak & Niu, preface |

Searched on 2026-11-26 and not found: an official page for an `ACT for AI` workshop; work 2024–2026 on
`categorical cybernetics`. Both are open threads in the index.

## Sources

- Mahadevan, *Rethinking AI: From Functions to Functors*, AAAI 2026, DOI 10.1609/aaai.v40i46.41329 — https://ojs.aaai.org/index.php/AAAI/article/view/41329 (read 2026-11-26)
- Fong, Spivak & Tuyéras, *Backprop as Functor* — https://arxiv.org/abs/1711.10455 (read 2026-11-26)
- Coecke, Sadrzadeh & Clark, *Mathematical Foundations for a Compositional Distributional Model of Meaning* — https://arxiv.org/abs/1003.4394 (read 2026-11-26)
- Floridi, Jia & Tohmé, *A Categorical Analysis of Large Language Models and Why LLMs Circumvent the Symbol Grounding Problem* — https://arxiv.org/abs/2512.09117 (read 2026-11-26)
- Xu et al., *LeanCat: A Benchmark Suite for Formal Category Theory in Lean (Part I: 1-Categories)* — https://arxiv.org/abs/2512.24796 (read 2026-11-26)
- Buehler, *Self-Revising Discovery Systems for Science* — https://arxiv.org/abs/2606.01444 (read 2026-11-26)
- Kari et al., *The Cognitive Categorical Transformer* — https://arxiv.org/abs/2605.28864 (read 2026-11-26)
- Spivak & Niu, *Polynomial Functors*, preface — `../../official/poly-book/P0-Preface.tex`
- The shapes: Milewski, *Category Theory for Programmers*, «Functors», «Kan Extensions» — `../../official/milewski-ctfp/english/part1/ch07.md`, `../../official/milewski-ctfp/english/part3/ch11.md`
- Nushell book, MCP Server — `nushell-kb/official/book/mcp.md`
- Arrow, Typed errors — https://arrow-kt.io/learn/typed-errors/ (read 2026-11-26)
- Effect vs fp-ts — https://effect.website/docs/v3/additional-resources/effect-vs-fp-ts (read 2026-11-26)
