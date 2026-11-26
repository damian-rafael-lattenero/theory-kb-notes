# theory-kb — the layer above the Canon

Category theory is where the owner's concepts are born. Haskell is where each one gets a type
(`haskell-kb`, the Canon). Each industry language receives it through a map (phase P2). This repo
holds, one note per concept, its shape, where it comes down to Haskell, what other languages make of
it, and where a cited source finds the same shape in system design — code, microservices,
distributed state.

The plan it belongs to: `zcode-bot-kotlin/docs/plan-denotational-engine.md` (phase P1, the Theory).

## Layout

| Path | What it is |
|---|---|
| `category-theory/<id>.md` | One note per concept, written from `category-theory/_TEMPLATE.md` |
| `category-theory/INDEX.md` | The map: the concepts in learning order, and where each one lands |
| `SOURCES.md` | The mirrors under `../official/`, and every cited work with its identifier |

## Maintenance law

1. A note states only what a cited source supports. Category theory cites a path under
   `../official/`. Haskell cites `haskell-kb/official/...` or the library's own documentation.
   Another language cites its library's documentation. Architecture cites the paper, book or
   article that draws the connection. Where the sources are silent, the note says so — never a guess.
2. Never an equivalence claim across languages. What another language makes of a concept is a seed
   for that language's `canon-map.md`, where a probe decides. Write what the library documents.
3. A connection nobody has published is a question, not a claim: it goes to `INDEX.md` under "Open
   threads", with the search that failed to settle it.
4. English always. One concept per file, at most 120 lines, the denotation in one sentence on top.
5. Every web source carries the date it was read. Re-read `category-theory-and-ai.md` before relying
   on it: that field moves faster than the rest.
6. Commit and push after each batch of notes, then `agent-brain index`.
