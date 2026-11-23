# ADR-0051: What a grantee sees on the entry, and the reference searches

- Status: Accepted
- Date: 2026-11-23
- Drafted by: agent (OpenCode, DeepSeek V4.1 Flash 1017); decision and reason by owner

## Context

A real import spike held a grant that proposes occupations and practices, but
the entry answered `potentialAction: []`. Following actions only, the agent was
stuck: the owner's fifteen entry actions are owner-only, and the reference
searches were owner-only too. The agent needs the searches to name ESCO skills
and occupations and Wikidata concepts, and a way to add the facts its grant
allows. It must not read the record.

The spike's report asks which actions a grantee should see and leaves the set
to the owner: "The owner may refine it."

## Options

| Option | Issues | Impacts |
|---|---|---|
| A: the entry of a grantee that proposes facts lists its `person` link, `author` grant, the three reference searches, the two public documents, and `Add an occupation`/`Add a practice` for the kinds its grant proposes | Search results are reference labels, not record data; the add actions already exist behind the grant's propose rights; the person path is owner-only to read but names where the adds go | The import starts from `GET /`; no record read action; the owner's fifteen actions are unchanged |
| B: only the searches and the add actions; no `person` or `author` member | The add actions carry the person path; the agent can start without a person member | Slightly less to explain; the `author` is only for the actions' condition |
| C: no reference searches for a grantee; the agent searches ESCO and Wikidata outside this server | The agent needs another service and must not invent a URI; the server cannot check the labels | The import depends on an outside copy |
| D: the owner gives the person and add URLs outside the API; the entry stays empty | The documented "follow the actions" flow does not work; a manual step per import | Least server change, most owner work |

## Recommendation

A, with B as the fallback if the owner wants a smaller entry. The reference
searches return only ESCO and Wikidata labels; they do not read the record. The
owner's actions stay owner-only. The two add actions are shown only for the
kinds the grant proposes, so a grant that proposes practices alone does not see
"Add an occupation".

## Decision

A grantee may use the three reference searches. Its entry lists them, and the
agent brief explains their URLs and querying. Option A is accepted: the person
and author members, the searches, the public documents and the add actions of
the kinds the grant proposes stay; the searches return only reference labels,
never record data.

## Reason

The owner's words: "ok. Then yes, a grantee can use that. Or we can explain the
urls and querying in the agent specs."

## Next steps

- A is accepted; the code in `tabellion-core` commit `9c1d6ee` implements it (the
  view-action fix for a grantee is in `0f4b56d`).
- The agent brief in the web UI must stop telling a grantee to follow "My
  record": it follows the entry's person link and add actions, and states the
  three searches with their query:
  `GET /api/reference/skills?q=<words>&language=<tag>`,
  `GET /api/reference/occupations?q=<words>&language=<tag>` and
  `GET /api/reference/concepts?q=<words>&language=<tag>`. `q` is required;
  `language` is optional; each candidate has `id` (URI), `label` and
  `description`.
