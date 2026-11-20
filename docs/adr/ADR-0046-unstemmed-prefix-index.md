# ADR-0046: Unstemmed prefix index for ESCO search

- Status: Accepted
- Date: 2026-11-18
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017)

## Context

The ESCO search is used as an autocomplete field. The existing FTS5 index
uses the porter tokenizer, which stems both the labels and the query. A
prefix query on that index finds a complete stem (`soft*` finds `software`)
but not a word in the middle of a stem (`testin*` finds nothing until the
user types `testing`).

The owner decided on 2026-11-18 that the field should find partial words as
the user types, and that a query with several words must match all of them.

## Options

| Option | Issues | Impacts |
|---|---|---|
| A: prefix on the porter index | Fixes `soft`, leaves `testin` and other partial stems empty | No storage change |
| B: second, unstemmed prefix index | One more FTS5 table; search does two queries and merges them | Existing derived databases are migrated in place |

## Recommendation

B, because the UI searches on every keystroke.

## Decision

Use a second FTS5 table, `label_prefix`, tokenized with
`unicode61 remove_diacritics 2` and without porter. The existing porter index
stays for complete words and ranks first; the prefix index adds concepts the
porter index cannot match. The last word of the query is a prefix; earlier
words are whole; all words must match.

## Reason

The owner chose partial words as the user types, and only items containing all
words.

## Next steps

- Add the table to existing derived databases with `tabellion reference migrate`; no page fetch is needed.
- Keep one search code path with a kind list, so skills and occupations rank
  the same.
- Record the data-format change in the reference fetch documentation.
