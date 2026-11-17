# Work card reference styles

The line under the title on a work card. Two of them, one per surface: the public
line reads as a citation, the backoffice line as scannable metadata fields.

What the lines do today: `../analysis/WORK-CARD-CURRENT-STATE.md`.

---

## The public line

Composed per work type, keyed to raven's 23 types (`raven/docs/metadata-work-types.md`);
fields are raven's (`raven/docs/metadata-work-fields.md`).

The line opens with the year: authors, title and access are the card's other regions.
Dates render at the precision they carry — year-only stays the year. A work with no
date renders no year; the public line never marks a field as missing.

### One order

Every type's line is the same sequence, rendering only the slots its fields fill:

    (year) genre container event imprint (series) position pages

The layout separates the slots: the line is a flex row with a gap, and no separator
character stands between slots.

- **year** — the year part of `date`.
- **genre** — the word that explains what follows: "PhD thesis", "Report RPT-42"
- **container** — the type's own: journal, host book, proceedings, magazine,
  newspaper, venue.
- **event** — conference name and location, on the conference types and `other`.
- **imprint** — `place_of_publication: publisher`. Journal articles, book reviews and
  conference abstracts have none: their journal or proceedings identifies them.
- **series** — `series_title`, in parentheses.
- **position** — `volume(issue)`, and `day month` on dated types.
- **pages** — `pp. start–end`; `article_number` where an e-only article has none.

Three exceptions, the whole list:

- `book` and `edited_book` carry `edition edn.` before the imprint.
- `doctoral_thesis` fills the imprint slot with the awarding institution, never a
  publisher.
- `preprint` renders `Preprint` after the imprint, not as a leading genre word.

A type with nothing but a year — `other`, or any future type before its fields are
mapped — renders `(year)`. There is no separate fallback rule: the order is the rule.
How raven produces the line belongs to the implementation; the punctuation follows
the rules below.

### Punctuation

The examples below were rendered with a Harvard style (Cite Them Right) as a starting
point, not as an authority; the gap between slots replaces that style's separators.
These rules are the line's, on the public surface:

- the year comes first, in parentheses, inside its link where raven has a
  works-overview target: `(2024)`;
- a genre word has no closing full stop: `PhD thesis`, `Report RPT-42` —
  `2nd edn.` keeps the abbreviation's own dot; `Preprint` closes the line instead
  of opening it;
- the container is italic and has no label;
- no full stop after the container, no comma between slots: the gap does the
  separating;
- inside one slot, punctuation stays: place and publisher join with a colon
  (`Ghent: Academia Press`); a conference reads `name, location`; volume and issue
  read `32(1)`, no space before the parenthesis;
- pages read `pp. 58–79`, or `p. 7` for a single page, with an en dash; they join a
  position in front of them with a comma (`32(1), pp. 58–79` — `2 March, p. 7`) and
  otherwise stand alone;
- a series closes its slot in parentheses: `(FEB Working Paper Series)`;
- the line ends without a full stop.

A slot with no value renders nothing, and its gap goes with it: no dangling words, no
`32()`, no empty slot.

### Per-type lines (derived examples)

What the order produces, type by type — for reading and review; the order and
exceptions above are the intent. Examples are rendered output, not invented (see
Sources); ⚑ marks a value raven does not expose yet: the slot is omitted until it
does, and #184 does not wait for it.

Containers are italic in the examples, as on the card; the gap between slots is the
layout's.

| Work type | Line composition | Example |
|---|---|---|
| `journal_article` | `(year) journal_title volume(issue), pp. start–end` — `article_number` in place of pages for e-only articles | `(2024) *European Journal of Crime, Criminal Law and Criminal Justice* 32(1), pp. 58–79` |
| `book` | `(year) edition edn. place_of_publication: publisher (series_title)` | `(2024) 2nd edn. Ghent: Academia Press` |
| `edited_book` | as `book`; editors appear on the contributor line ("has editors, no authors") | `(2024) London: Routledge` |
| `book_part` | `(year) book_title place_of_publication: publisher pp. start–end` — no host-book editors on the card | `(2024) *Handbook of Urban Ecology* London: Routledge pp. 100–120` |
| `book_review` | as `journal_article` — raven gives it the same venue and position fields | `(2025) *Journal of Ecology Reviews* 12(2), pp. 301–303` |
| `reference_entry` | `(year) container place: publisher pp. start–end` — intended shape; **raven fields missing** ⚑ | `(2023) *Encyclopedia of Plant Science* Amsterdam: Elsevier pp. 455–460` |
| `journal_issue` | `(year) journal_title volume(issue)` — editors on the contributor line | `(2024) *European Journal of Crime, Criminal Law and Criminal Justice* 32(1)` |
| `conference_paper` | `(year) [journal_title or proceedings_title] conference.name, conference.location publisher volume(issue), pp. start–end`. The `journal_title` comes first when the paper has one, as in Raven | `(2024) *Proceedings of the 12th IFToMM World Congress* IFToMM World Congress, Tokyo pp. 1–8` |
| `conference_abstract` | `(year) [journal_title or proceedings_title] conference.name, conference.location volume(issue), pp. start–end`. The `journal_title` comes first when the abstract has one, as in Raven. Web of Science files a meeting abstract under the journal that printed it, and citation styles cite it as a journal contribution. Without a journal, the `proceedings_title` is the container | `(2024) IFToMM World Congress, Tokyo` · `(2025) *Gait & Posture* 121(Supplement), pp. 24–25` |
| `conference_poster` | `(year) [journal_title or proceedings_title] conference.name, conference.location`. The `journal_title` comes first, as in Raven | `(2024) IFToMM World Congress, Tokyo` |
| `conference_presentation` | `(year) conference.name, conference.location` | `(2024) IFToMM World Congress, Tokyo` |
| `preprint` | `(year) publisher Preprint` — `publisher` holds the preprint server (bioRxiv, arXiv, SSRN) | `(2026) *bioRxiv* Preprint` |
| `working_paper` | `(year) place_of_publication: publisher (series_title)` | `(2025) Ghent: Ghent University Faculty of Economics` |
| `report` | `(year) Report report_number place_of_publication: publisher (series_title)` | `(2025) Report RPT-42 Brussels: Agentschap Natuur en Bos` |
| `doctoral_thesis` | `(year) PhD thesis awarding_institution` — awarding institution, never the publisher field | `(2024) PhD thesis Ghent University` |
| `magazine_article` | `(year) magazine_title volume(issue), day month, pp. start–end` — each part only when the article has it; old biblio showed volume, issue and pages; **raven fields missing** ⚑ | `(2026) *Poëziekrant* 50(1), pp. 34–36` · `(2025) *Eos Wetenschap* 14 June, pp. 22–27` |
| `newspaper_article` | as `magazine_article` ⚑ | `(2025) *De Standaard* 2 March, p. 7` |
| `online_post` | `(year) publisher day month` — publisher holds the issuing publication (Substack, group blog) per raven's field note | `(2025) *Open Access Belgium* 1 September` |
| `media_appearance` | `(year) venue day month` | `(2025) *Universiteit van Vlaanderen* 5 November` |
| `lecture` | `(year) venue day month` — location sits inside `venue` per its field definition | `(2025) *UGent Data Stewards seminar* Ghent, 20 October` |
| `dataset` | `(year) publisher` — publisher holds the repository, as on `preprint`; raven's two docs disagree on whether a dataset carries it ⚑ | `(2026) *Zenodo*` |
| `software` | as `dataset`, publisher included ⚑ — raven defers a software *version* field to after v1, and no records land in the type in v1 | `(2026) *Zenodo*` |
| `other` | the order, with whatever fields it has | `(2024)` |

### Decisions

The per-type rules live in the order, exceptions and table above. What earns a
place here is the reasoning that would otherwise be lost:

- **Where raven lacks a value old biblio showed, the slot is omitted.** The prototype
  shows the intended shape with placeholder data; the cases are listed under ⚑ below.
- **The publisher is the container on `dataset`, `software` and `preprint`** — all
  three compose `(year) publisher`, because the repository or server is where the
  work appeared. The field stays `publisher`, the name the old backoffice already
  uses; only its place in the line is new. Old biblio's bare dataset line came from a
  shared template with no slot for it, not from a decision to hide it.
- **Genre words stay** — "PhD thesis", "Report RPT-42", "Preprint" render even
  though the type badge names the type: each explains the field that follows it, and
  the line stays readable out of context. Year-only lines were considered and
  rejected.
- **Container and work titles render italic.** Review in the prototype.
- **`<cite>` on container titles** — kept, with the caveat on
  record: WHATWG reserves the element for a work's own title, and a container is
  arguably not that, so this is accepted practice rather than spec-endorsed. The
  publisher on `preprint`, `dataset` and `software` is the container, so it takes
  `<cite>`, and a link where raven has a works-overview target, like any other
  container name (#182).

Card-level rules — links on line parts, the contributor line, no classification
badge — live with the card grammar, not here.

### ⚑ Values raven does not expose — omitted until it does

The prototype shows the intended shape with placeholder data; raven's registry does
not expose these values, so the card omits the slot. Modelling one is a new raven
issue when the value becomes required, not a blocker for #184:

- `reference_entry`: no container title (the encyclopedia), no publisher, no pages.
  Old biblio showed all three (as `misc`).
- `magazine_article` / `newspaper_article`: no volume, issue or pages field. Old
  biblio showed all three (as `misc`). Raven issue #461 proposes adding them.
- `dataset` and `software`: two raven docs disagree on the publisher.
  - the migration map (`metadata-work-types.md`) has biblio's dataset publisher
    into `publisher`
  - the per-type applicability list (`metadata-work-fields.md`) leaves datasets out

  Both types compose the same line, so one answer settles the pair. Where the value
  is stored, the line reads `(2026) Zenodo` and the backoffice scan shows the same
  field.

---

## The backoffice line — metadata scan

Named "metadata scan". Deliberately **not** a citation: curators
scan fields, readers cite. It is the current production format (`SummaryParts()`,
see `../analysis/WORK-CARD-CURRENT-STATE.md`), rekeyed to raven fields.

Separated meta items, each part only when present:

```
year · container · publisher · volume · (issue) · start–end
```

- **year** — the year part of `date`. Where a work has none, the scan says so.
- **container** — per type: `journal_abbreviations[0]` falling back to
  `journal_title` (journal_article, book_review, journal_issue); `book_title`
  (book_part); `journal_title`, else `proceedings_title` (conference types, as in Raven); `magazine_title` /
  `newspaper_title` / `venue` for the public-engagement types. Abbreviation-first is
  the scan's signature.
- **publisher, volume, (issue), pages** — where the type has them.

Type-agnostic by construction: any of the 23 types renders whatever it has, so a new
type needs no new rule. Dates follow the backoffice format
(`../DOMAIN-VOCABULARY.md` → "Dates in the UI"); exact rendering of the parts belongs
to the implementation, as on the public line.

---

## Sources

- `harvard-cite-them-right.csl`, CSL styles repository, rendered 2026-07-30 via
  citeproc-js (en-US locale; the examples use en-GB's `edn`, not `ed.`). The
  examples are that output, trimmed to the card.
- `raven/docs/metadata-work-types.md` — the 23-type catalog and migration map.
- `raven/docs/metadata-work-fields.md` — field names, shapes, per-type applicability.
- `../analysis/WORK-CARD-CURRENT-STATE.md` — the production behaviour these lines
  replace or preserve.
