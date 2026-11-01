# ADR-0038: Core pivot: generative AI at the user level, search through embeddings

- Status: Accepted
- Date: 2026-11-01
- Drafted by: agent (Claude Code, claude-opus-5-5); decision and reason by owner

## Context

People already use generative AI in their daily tools and workflows: agents that read a document, call an API and write text. An agent given the specification and the API contract can turn a CV into facts and feed an instance, without a plugin.

Building generative AI functions into the system brings model providers, tokens, or local inference that is slower than what people already use. Plugins, kinds of tasks and plugin contracts were designed to host those functions.

Search is the exception: finding the concepts related to a text, such as "designing APIs for data-intensive applications", is semantic, and an index on labels does not find it.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A. Generative AI functions in the system, behind ports, through plugins (ADR-0036) | Providers, tokens or local inference to run; plugin contracts, tasks and their states to keep | Large specification; AI dependent on what the project ships |
| B. Generative AI at the user level, by clients and agents; the core keeps records, views and search | Clients and agents do the work of reading and writing text | Smaller specification; people use the AI they already have |

## Recommendation

B.

## Decision

Text to facts, facts to text, and any other generative AI need are handled at the user level, by a client or an agent.

A local embeddings model is the single step in the AI direction: the best search is through embeddings. Search also has an adapter that is not embeddings enabled.

Embeddings cover the concepts in records, not all of Wikidata.

## Reason

Building complex generative AI features is fragile: the leading quality of language model inference is to be part of people's daily life and workflow.

## Consequences

- ADR-0036 and ADR-0037 are superseded.
- The specification and the API are trimmed to what remains: records, views, grants, preferences, consents and search.

## Next steps

- User stories reviewed against this decision.
- Specification and API trimmed.
- ADRs reviewed: rejected or amended.
- Design documents rewritten from the specification.
- To decide: whether the embeddings adapter runs in the binary or next to it.

## References

- [APR-0007: AI as a helper](../apr/APR-0007-ai-as-a-helper.md)
- [ADR-0036: Architecture of AI functionalities](reversed/ADR-0036-architecture-of-ai-functionalities.md)
- [ADR-0037: Default AI services](reversed/ADR-0037-default-ai-services.md)
