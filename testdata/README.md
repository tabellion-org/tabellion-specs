# Test data

Test records, each with the document it comes from. The facts are written first; the document is written from them.

| Directory | Person | Stories |
|---|---|---|
| [anne/](anne/) | Anne, backend developer ([personas](../docs/design/personas.md)) | US-01 import from a CV, US-08 new CV, US-09 review |

## Files

- `facts.yaml`: the record after import and review. Each fact quotes the excerpt of the document that states it, and says how it reached that state (accepted, edited, split, expanded, resolved, completed).
- `cv.txt`: the CV as plain text, as saved from a word processor.
- `wikidata-labels.json`: the labels of the Wikidata items that `facts.yaml` references, in English (`en`), French (`fr`) and `mul` (Wikidata's label for every language): items as keys, language tags as members, an empty string where Wikidata has no label in that language. A server loads it into its table of Wikidata labels with the demo profile, so the demo is named in both languages without calling Wikidata.

## Rules

- Every excerpt in `facts.yaml` appears verbatim in the document.
- Every line of the document is a fact or a term not recorded.
- ESCO and Wikidata identifiers are real, checked against their APIs; the date is in `facts.yaml`.
- People, companies and products are fictional; emails use `example.org`.

## Wikidata labels

`anne/wikidata-labels.json` was fetched from the Wikidata API on 2026-11-12, in one call, for the 14 items of `facts.yaml` (identifiers and the languages `en|fr|mul` only), and written as it came. Wikidata data is CC0. Regenerate it when `facts.yaml` uses another item:

```sh
curl -G 'https://www.wikidata.org/w/api.php' --data-urlencode 'action=wbgetentities' --data-urlencode 'ids=Q1192422|Q16235208|Q575650|Q37227|Q1071360|Q192490|Q22909895|Q15777|Q2088106|Q104851|Q131476|Q10322548|Q150|Q1860' --data-urlencode 'props=labels' --data-urlencode 'languages=en|fr|mul' --data-urlencode 'format=json'
```

## Uses

- Extraction: the import of `cv.txt` is compared with the facts and their excerpts.
- End-to-end: the MVP session ([mvp-session.md](../docs/history/design/mvp-session.md)) replayed on Anne's data; the view gives the expected facts.
