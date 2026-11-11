# ADR-0040: Labels of Wikidata items

- Status: Accepted
- Date: 2026-11-11
- Drafted by: agent (Claude Code, claude-sonnet-5-5); decision and reason by owner

## Context

A practice references Wikidata items: its concept and its context (RFC 4.4). A client shows a name, not an address.

Today the server asks the Wikidata API on demand and keeps the answers in memory, up to 10,000 of them. A restart empties the memory. The server then asks again for every item in view.

Factors:

- Variety. Labels exist in many languages. The owner's `languages` preference is an ordered list of language tags (RFC 4.9). A server MUST return labels in those languages first, in that order. It SHOULD then return the language the client asks for (RFC 8).
- Volume. One person per server. The record of Anne uses 14 distinct Wikidata items.
- Volatility. The preference can change at any time. A reader's client may ask for another language. A label of an item changes rarely (not verified).
- Privacy. The set of Wikidata items a record uses shows what the person practises. Fetching a label by its identifier sends no text of the record (RFC 10). The reference database is not encrypted: it holds public ESCO data only. The person's store is encrypted (ADR-0022).

## Options

Where to keep the names:

| Option | Issues | Impacts |
|---|---|---|
| A. Memory cache (today) | A call per item after each restart; no name offline | No storage change |
| B. A table filled on first sight, in the person's store | The server writes when it reads | One call per item ever; names stay offline; a storage migration |
| C. A table filled by a command for the items of the record | A new item has no name until the next run | Calls happen when the owner starts them |
| D. A copy of Wikidata | Too large | Not viable |

Which languages:

| Option | Issues | Impacts |
|---|---|---|
| L1. Every language Wikidata holds for the item, in one call | A larger table | No call when the preference changes |
| L2. The owner's languages and English | A new language costs a call per item, once | Smaller table |

When to refresh a stored label:

| Option | Issues | Impacts |
|---|---|---|
| R1. Never until the owner asks | A renamed item keeps its old name | Nothing to build |
| R2. A rule | A rule to design | Later |

## Recommendation

B in the person's store, with L1 and R1. (Agent draft. The decision differs on languages.)

## Decision

B. A table filled on first sight, saved in the user database. Languages: L2, the owner's languages and English.

## Reason

"I don't want to call all of them all the time." L2 is sufficient for a single user. It does not need much storage. It can evolve. Storing in the encrypted database ensures privacy.

## Next steps

- Add the table by a store migration behind the Store port, in the person's encrypted store. Do not put it in the reference database.
- Read the table before the API. Write to it after an answer.
- Fetch the owner's languages and English. When the preference gains a language, the rows missing for it are filled the next time each item is seen.
- A stored label is not refreshed until the owner asks (R1).
- Name the labels of `concept.is`, `concept.with` and `context`.
