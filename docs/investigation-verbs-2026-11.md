# Investigation and crime vocabulary, November 2026

Added for reading German detective fiction, including Enola Holmes. This batch
adds **27 full tables** and **18 compact separable compounds**: the catalogue
now has **662 full tables**, **352 compact compounds**, and **1014 indexed
headwords**. Existing headwords were checked before adding entries.

| Theme | New full tables |
| --- | --- |
| Investigation and questioning | befragen, durchsuchen, ermitteln, verhören |
| Suspicion and confession | beschuldigen, bestreiten, gestehen, leugnen, verdächtigen |
| Crimes and threats | bedrohen, entführen, ermorden, erpressen, rauben, töten |
| Pursuit and escape | flüchten, lauern, schleichen, sperren, verfolgen |
| Deception and concealment | tarnen, täuschen, verbergen |
| Puzzlement and confusion | grübeln, rätseln, verblüffen, verwirren |

All new separable verbs are compact entries beneath their base tables:

| Base table | New compact entries |
| --- | --- |
| brechen | ausbrechen |
| führen | abführen, vorführen |
| halten | zurückhalten |
| klagen | anklagen |
| klären | aufklären |
| laufen | davonlaufen, weglaufen |
| lauern | auflauern |
| legen | hereinlegen |
| sagen | aussagen |
| schießen | anschießen |
| sperren | absperren |
| spüren | aufspüren |
| stellen | nachstellen, sicherstellen |
| suchen | absuchen |
| täuschen | vortäuschen |

## Reader's examples and distinctions

- **Kidnapped:** `entführt`, from the new inseparable `entführen` table.
- **Arrested:** existing `verhaften` and `festnehmen` cover this already.
- **Tied up:** existing `fesseln`, `binden` and compact `festbinden` cover this.
  If the intended meaning was **tidied up**, `aufräumen` is already under
  `räumen`; its gloss now explicitly includes “tidy up”.
- **Constrained:** existing `beschränken`, `einschränken`, `hindern` and
  `zwingen` cover restriction, prevention and compulsion. New compact
  `zurückhalten` adds holding someone back or restraining them.
- **Confused:** new `verwirren` covers bewildering someone; `verwirrt sein`
  describes being confused. The existing `verwechseln` now explicitly means
  mixing things up or mistaking one for another, with `mit + Dat`.
- **Puzzled:** `rätseln über + Akk` means to puzzle over something;
  `verblüfft sein` means being baffled or astonished. `Grübeln` adds pondering
  or brooding rather than causing confusion.

Existing compact glosses for `abhören` and `festsetzen` now explicitly include
wiretapping and detention. At the reader’s request, the additional reading
guide and thematic summaries were removed from the book; the verb-table
additions and updated catalogue totals remain.

## Grammar and verification

`Entführen`, `verhören` and `durchsuchen` are inseparable in the selected
meanings. Their participles are `entführt`, `verhört` and `durchsucht`.
`Durchsuchen` is therefore a full entry; it is not listed as `durch|suchen`.
Strong forms are explicit for `bestreiten` (`bestritt / bestritten`),
`gestehen` (`gestand / gestanden`), `schleichen` (`schlich / geschlichen`)
and `verbergen` (`verbirgt / verbarg / verborgen`; imperative `verbirg!`).
`Leugnen` includes the required connecting e: `leugnest / leugnete`.

Non-reflexive `flüchten` and `schleichen` select `sein` in their motion
meanings; the reflexive constructions with `haben` are outside these entries.
`Gestehen`, `rauben` and `verbergen` show dative-person and accusative-thing
patterns in purple. `Beschuldigen` and `verdächtigen` remain blue for the
accusative person, with the genitive allegation shown in a construction row.
`Lauern auf + Akk` remains grey; compact `auflauern` and `nachstellen` name
their dative-person pattern explicitly. Compounds do not inherit case colour
or auxiliary automatically from the base table.

Selected dictionary meanings, government and irregular forms were checked
against the sources below. Regular person endings follow the established
patterns. Schema/generation validation and the existing catalogue tests check
data consistency; they are not independent linguistic verification.

Validation completed with `make test` (all 13 tests passed) and `make`.
The rebuilt PDF has 269 pages; both indexes accept all 1014 entries with no
rejections. The final LaTeX log has no warnings or overfull/underfull boxes.
The `beschuldigen` (printed page 77) and `entführen` (page 97) tables were
visually inspected after rendering the PDF.

## Dictionary references

- [Duden: entführen](https://www.duden.de/rechtschreibung/entfuehren),
  [ermitteln](https://www.duden.de/rechtschreibung/ermitteln),
  [befragen](https://www.duden.de/rechtschreibung/befragen),
  [verhören](https://www.duden.de/rechtschreibung/verhoeren)
- [PONS: durchsuchen](https://de.pons.com/übersetzung/deutsche-rechtschreibung/durchsuchen)
- [Duden: beschuldigen](https://www.duden.de/rechtschreibung/beschuldigen),
  [verdächtigen](https://www.duden.de/rechtschreibung/verdaechtigen),
  [gestehen](https://www.duden.de/rechtschreibung/gestehen)
- [Duden conjugation: bestreiten](https://www.duden.de/konjugation/bestreiten),
  [gestehen](https://www.duden.de/konjugation/gestehen),
  [schleichen](https://www.duden.de/konjugation/schleichen),
  [verbergen](https://www.duden.de/konjugation/verbergen),
  [leugnen](https://www.duden.de/konjugation/leugnen)
- [Duden: flüchten](https://www.duden.de/rechtschreibung/fluechten),
  [schleichen](https://www.duden.de/rechtschreibung/schleichen),
  [lauern](https://www.duden.de/rechtschreibung/lauern),
  [auflauern](https://www.duden.de/rechtschreibung/auflauern)
- [Duden: rauben](https://www.duden.de/rechtschreibung/rauben),
  [verbergen](https://www.duden.de/rechtschreibung/verbergen),
  [bedrohen](https://www.duden.de/rechtschreibung/bedrohen),
  [erpressen](https://www.duden.de/rechtschreibung/erpressen)
- [Duden: verwirren](https://www.duden.de/rechtschreibung/verwirren),
  [verblüffen](https://www.duden.de/rechtschreibung/verblueffen),
  [rätseln](https://www.duden.de/rechtschreibung/raetseln),
  [grübeln](https://www.duden.de/rechtschreibung/gruebeln)
