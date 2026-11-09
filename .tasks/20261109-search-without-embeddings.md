# Task: Search without embeddings

- Date: 2026-11-09
- Model: Claude Sonnet 5.5 (claude-sonnet-5-5)
- Tool: Claude Code
- Status: Open, later (roadmap)
- Asked by: owner
- Touches: ADR-0038 (search paragraph), ADR-0022 (vector search lines), US-02 (acceptance)

## Why

ADR-0038 keeps one AI step in the core: a local embeddings model for search. The embeddings spike (`~/code/tabellion-spikes/embeddings`, measured 2026-11-01 and 2026-11-02) recommends bge-m3 on a llama.cpp server: a 1.16 GB model, a separate runtime process, an index build of about 8 minutes.

Owner, 2026-11-09:

- Too heavy for a local instance.
- Inference is better done by the user, with their own tools and a prompt or specification.
- Use case: Anne wants to know which parts of the recent commits she must be wary about. A skill or an MCP server of hers turns the commits into searchable terms, runs the queries through indexed search and handles the results.

## What the spike showed

- Embeddings find related concepts and work across languages.
- Embeddings alone do not avoid false friends (Rust, Kafka): a single word has no context. Ranking within the concepts of the record helps.
- Full-text search on labels (FTS5) builds in 0.3 s into a 5.5 MiB file; it misses cross-language and related matches.

## Options

| Option | Impacts |
|---|---|
| A. Keep ADR-0038: a local embeddings model | A 1+ GB model and a runtime process on every instance; index rebuild when the model changes; a model dependency to decide by ADR. Related and cross-language matches in the core |
| B. Indexed full-text search only; the user's agent turns text into terms, queries, and filters (owner's direction) | Light instance, no model. ESCO labels in all languages, preferred and alternative, and the record's concept labels are indexed. The search call takes several terms and returns label, URI and language. "Related", "any language" and "no false friends" depend on the agent, not the server. US-02 acceptance becomes an agent and API scenario |
| C. Full-text by default, embeddings as an optional adapter, off by default | B, plus an adapter port kept for instances that want it. A second search path to specify and test |

Leaning: B.

## Impacts if B

- ADR-0038: the embeddings sentence and the open question "whether the embeddings adapter runs in the binary or next to it" go; the owner writes the new decision and reason.
- ADR-0022: the vector search lines (sqlite-vec, vec1, pgvector) lose their purpose.
- US-02: acceptance cases rewritten for an agent that expands terms.
- Contract: `GET /reference/skills{?q,language}` and `GET /reference/concepts{?q,language}` exist; a multi-term parameter may be needed. The prototype server's implementation is not checked.
- Embeddings spike: closed; measurements kept as evidence. Its models (5.6 GB) are no longer needed.

## Steps

- [ ] Owner chooses an option.
- [ ] ADR-0038 amended (owner dictates).
- [ ] ADR-0022 and US-02 updated.
- [ ] Contract and server: multi-term search, if needed.
