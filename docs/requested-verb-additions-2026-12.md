# Requested verbs and related additions, December 2026

The requested spellings were normalized to `wecken` (confirmed by the reader),
`kriegen`, `bemerken` and `sich merken`. Both full tables and compact separable
entries were searched before adding anything. This batch adds **17 full tables**
and **60 compact entries**, giving **754 full tables**, **509 compact entries**
and **1263 indexed headwords**. The related selection covers practical prefixed
and reflexive members of the requested verb families, plus `vergeuden` alongside
`verschwenden`; it is not an exhaustive list of every possible compound,
regional variant or synonym.

## Original request: presence check

| Requested verb | Before this batch | Action |
| --- | --- | --- |
| wecken | Full table, W | Retained; added aufwecken. |
| begegnen | Full table, B | Retained; already dative with sein. |
| kriegen | Full table, K | Retained; added colloquial compounds. |
| bemerken | Full table, B | Retained; expanded the related merken family. |
| erfahren | Full table, E | Added the find-out / learn meaning and von / über patterns. |
| erleben | Full table, E | Retained; added miterleben and nacherleben. |
| lehren | Missing | Added a full table with the double-accusative construction. |
| verschwenden | Full table, V | Retained; added related vergeuden. |
| verpassen | Full table, V | Retained; expanded the passen family. |
| vermissen | Full table, V | Retained; added related missen. |
| sich merken | Full reflexive table | Retained dative pronouns; made Dat + Akk explicit. |
| sich etwas vorstellen | Only sich vorstellen, “introduce oneself”, under sich stellen | Added the imagine construction and an indexed compact entry. |
| verlassen | Only sich verlassen, “rely on” | Added the separate non-reflexive full table. |
| beibringen | Compact bei\|bringen under bringen | Retained; added the Dat + Akk construction and sich beibringen. |

## New full tables

`befahren`, `belassen`, `beleben`, `belehren`, `erbringen`, `erwachen`,
`erwecken`, `lehren`, `missen`, `überlassen`, `überleben`, `vergeuden`,
`verlassen`, `verleben`, `vermerken`, `sich beleben`, `sich verfahren`.

Reflexives go in the reflexive chapter. Other full entries go in the appropriate
alphabetical group. Each new table follows `templates/new-verb.yaml`, including
all six present and preterite persons, commands where appropriate, auxiliary
selection, compound tenses, government and object-case colour. The three new
lassen derivatives also retain the base table's Konjunktiv II pattern.

## New compact entries by base table

| Base table | New compact entries |
| --- | --- |
| bringen | abbringen, anbringen, durchbringen, herausbringen, hervorbringen, vorbringen, weiterbringen, zusammenbringen, sich beibringen |
| erleben | miterleben, nacherleben |
| erwecken | auferwecken |
| kriegen | abkriegen, ankriegen, aufkriegen, auskriegen, durchkriegen, herauskriegen, herkriegen, hinkriegen, loskriegen, mitkriegen, unterkriegen, wegkriegen, zukriegen, zurückkriegen, zusammenkriegen, sich einkriegen |
| lassen | ablassen, anlassen, auflassen, durchlassen, einlassen, nachlassen, weglassen, zurücklassen, sich einlassen, sich niederlassen, sich auslassen |
| leben | aufleben, ausleben, fortleben, vorleben, weiterleben, zusammenleben, sich einleben, sich ausleben |
| merken | anmerken, aufmerken, vormerken |
| passen | abpassen, einpassen, sich anpassen |
| sich merken | sich vormerken |
| sich stellen | sich etwas vorstellen, sich anstellen, sich aufstellen, sich einstellen, sich umstellen |
| wecken | aufwecken |

These are indexed entries beneath their conjugation bases. The split marker
is stored as plain `|` in YAML and rendered by the generator. `Miterleben` and
`nacherleben` belong beneath `erleben`, preserving its inseparable `er-` and
participle `erlebt`: `hat miterlebt`, `hat nacherlebt`.

## Grammar decisions

- `Lehren` uses the standard active construction `jdn. etw. lehren`: both
  objects are accusative, so the background is blue. `Beibringen` instead
  uses `jdm. etw. beibringen`; the construction is shown under `bringen`.
- Introducing oneself uses accusative `mich/dich`: `ich stelle mich vor`.
  Imagining something uses dative `mir/dir` plus an accusative thing:
  `ich stelle mir etwas vor`, `stell dir etwas vor!`. Both constructions are
  explicit under `sich stellen`; the imagine sense has its own compact
  headword `sich etwas vorstellen`. It follows the existing rule that
  separable compounds share a base table rather than receive full tables.
- `Sich merken` and `sich vormerken` use Dat + Akk. `Sich beibringen` also
  uses a dative reflexive, as in `ich bringe mir Deutsch bei`. Other new
  compact reflexives explicitly mark their accusative pronoun in the gloss.
- `Verlassen`, `belassen` and the selected `überlassen` are inseparable:
  `verlässt / verließ / verlassen`, `belässt / beließ / belassen`,
  `überlässt / überließ / überlassen`. `Überlassen` is purple for Dat + Akk.
  Existing `sich verlassen auf + Akk` continues to mean “rely on”.
- Transitive `befahren` and reflexive `sich verfahren` take `haben`:
  `hat die Straße befahren`, `hat sich verfahren`. `Erwachen` takes `sein`.
  Compact `aufleben` explicitly says `ist aufgelebt`; it does not inherit
  `haben` from `leben`. `Sich niederlassen` explicitly records `haben`.
- `Erbringen` follows mixed `bringen`: `erbrachte / erbracht`.
  Inseparable `überleben` has `hat überlebt`. Regular `missen` has
  `misste / gemisst` and is illustrated through `nicht missen wollen`.
- `Kriegen` compounds are marked colloquial. No imperative is shown for
  the selected senses of `missen` and `sich beleben`. Commands for
  `sich verfahren` are negative, following the book's existing convention.

## References

Meanings, case distinctions and selected principal parts were checked against
the following sources. English glosses and the practical selection are
editorial; regular person forms follow the recorded conjugation pattern.

- [Duden: the cases with lehren](https://www.duden.de/sprachwissen/sprachratgeber/Das-Verb-%E2%80%9Elehren%E2%80%9C)
- [IDS: sich vorstellen, dative readings](https://grammis.ids-mannheim.de/verbs/view/401123)
- [Duden: merken](https://www.duden.de/rechtschreibung/merken),
  [vermerken](https://www.duden.de/rechtschreibung/vermerken)
- [Duden: belassen conjugation](https://www.duden.de/konjugation/belassen),
  [überlassen](https://www.duden.de/rechtschreibung/ueberlassen_ueberlassen),
  [sich verfahren](https://www.duden.de/rechtschreibung/verfahren_verirren_verbrauchen_handeln)
- [Duden: erbringen](https://www.duden.de/konjugation/erbringen),
  [erwecken](https://www.duden.de/konjugation/erwecken),
  [erwachen](https://www.duden.de/konjugation/erwachen),
  [missen](https://www.duden.de/konjugation/missen)
- [Duden: beleben](https://www.duden.de/rechtschreibung/beleben),
  [aufleben](https://www.duden.de/rechtschreibung/aufleben),
  [Wissen: verleben](https://wissen.de/rechtschreibung/verleben)
- [Wiktionary: kriegen word family](https://de.wiktionary.org/wiki/kriegen),
  [bringen word family](https://de.wiktionary.org/wiki/bringen)

## Validation

All 15 catalogue tests pass, including the added case, auxiliary, prefix and
reflexive regressions. The generated LaTeX is current. A comparison against the
previous YAML confirms that all 1186 existing headwords, conjugations, case
styles, auxiliaries, compact entries and constructions remain present.
All 14 requested verbs or constructions are now present, and a normalized
headword check found no duplicates.

`Make` rebuilds the 306-page PDF without LaTeX warnings or overfull/underfull
boxes. Both indexes accept all 1263 entries with no rejections or warnings.
Text bounding boxes stay within the page on all 306 pages. Rendered pages for
`sich stellen`, `bringen`, `kriegen` and `lehren` were visually checked; the
expanded construction and compound blocks fit within their tables.

## Follow-up linguistic review

Reviewed all 17 new full tables and 60 compact additions for the recorded
meanings, conjugations, auxiliaries, prefix splits, reflexive cases and object
colours. No errors were found in the full tables' present, preterite, recorded
Konjunktiv II, imperative or compound-tense forms. Optional Konjunktiv II
columns and omitted commands follow the existing template conventions.

The review made these wording and teaching clarifications:

- `Auskriegen` now selects the dictionary-attested clothing sense, “manage to
  take off”, instead of the earlier switch-off gloss. This is a more useful
  reference sense for this compact entry; it does not claim that every
  colloquial use involving switching something off is ungrammatical.
- `Es bei etwas belassen` is glossed as “leave it at that”, with the example
  `es dabei belassen`, replacing the vague “keep to a limit”. The table's
  selected leave-unchanged meaning remains accusative; Duden also records a
  separate Dat + Akk sense of leaving something to someone, outside this
  compact selection.
- `Missen` explicitly marks the “miss” sense as rare, to distinguish it from
  ordinary `vermissen`. Its usual `nicht missen wollen` construction and
  `misste / gemisst` forms are retained.
- `Auflassen` is marked colloquial for the selected “leave open” sense.
  `Fortleben` specifies living on in memory or a legacy, distinguishing its
  main modern use from ordinary `weiterleben`.
- The compact glosses explicitly show `hat auferweckt`, `hat miterlebt` and
  `hat nacherlebt`. Their inseparable inner prefixes prevent an extra `ge-`.
  `Auf|erwecken` remains a valid separable split: `erweckt auf`.

Targeted references for these clarifications:

- [Duden: auskriegen](https://www.duden.de/rechtschreibung/auskriegen),
  [ausbekommen, its referenced definition](https://www.duden.de/rechtschreibung/ausbekommen)
- [Duden: belassen](https://www.duden.de/rechtschreibung/belassen),
  [missen](https://www.duden.de/rechtschreibung/missen),
  [auflassen](https://www.duden.de/rechtschreibung/auflassen),
  [fortleben](https://www.duden.de/rechtschreibung/fortleben)
- [Duden: auferwecken conjugation](https://www.duden.de/konjugation/auferwecken),
  [miterleben](https://www.duden.de/rechtschreibung/miterleben),
  [nacherleben](https://www.duden.de/rechtschreibung/nacherleben)

Further dictionary checks confirmed the main distinctions:
[`befahren`](https://www.duden.de/rechtschreibung/befahren_einfahren) and
[`sich verfahren`](https://www.duden.de/rechtschreibung/verfahren_verirren_verbrauchen_handeln)
use `haben`;
[`verlassen`](https://www.duden.de/rechtschreibung/verlassen_vertrauen_weggehen_trennen)
retains `verlässt / verließ / verlassen`;
[`sich etwas vorstellen`](https://grammis.ids-mannheim.de/verbs/view/401123/1)
uses a dative reflexive and an accusative imagined thing or person.
The chosen reflexive adjustment sense of
[`sich umstellen`](https://www.duden.de/rechtschreibung/umstellen_umgestellt)
is separable, unlike the distinct “surround” sense of non-reflexive `umstellen`.

After these clarifications, all 15 tests pass and the 306-page PDF rebuilds
without warnings or overfull/underfull boxes. Both indexes still accept all
1263 entries. All-page text bounds and rendered pages for the newly annotated
`erleben` and `erwecken` entries were checked. Comparison with the pre-review
YAML confirms that this follow-up changes wording only: no headwords,
conjugations, auxiliaries, reflexive flags or case colours were changed.
