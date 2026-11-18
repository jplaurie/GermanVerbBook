# Six everyday themes: verb additions, November 2026

Added **47 full tables** and **27 compact separable entries**, following the
existing table schema and case-colour rules. The catalogue now contains
**746 full tables**, **438 compact entries**, and **1184 indexed headwords**.
Existing headwords were checked before insertion; the new separable entries
appear only beneath their base tables.

| Theme | New full tables |
| --- | --- |
| Health and symptoms | heilen, schmerzen, schwellen, verstauchen, sich verschlucken |
| Feelings and reactions | seufzen, staunen, zittern, beneiden, bedauern, bereuen, fürchten, langweilen, sich beruhigen, sich versöhnen |
| Cooking and preparation | kneten, reiben, schmelzen, hacken, dünsten, garen, erhitzen, kühlen, tauen |
| Repairs and household problems | schrauben, hämmern, klemmen, tropfen, nageln, sägen, befestigen, montieren, zerlegen |
| Banking and bills | schulden, tilgen, sich verschulden, überziehen |
| Digital tasks | scrollen, verlinken, entsperren, kopieren, aktualisieren, deinstallieren, loggen, trennen, verschlüsseln, entschlüsseln |

| Base table | New compact entries |
| --- | --- |
| schwellen | anschwellen, abschwellen |
| frieren | einfrieren |
| tauen | auftauen |
| schmecken | abschmecken |
| gießen | abgießen |
| rühren | umrühren |
| kühlen | abkühlen |
| kochen | aufkochen, einkochen |
| schrauben | anschrauben, abschrauben, zuschrauben, aufschrauben |
| bauen | zusammenbauen |
| ziehen | festziehen |
| wechseln | auswechseln |
| klemmen | einklemmen |
| kleben | ankleben |
| buchen | abbuchen |
| lösen | einlösen |
| bezahlen | abbezahlen |
| loggen | sich einloggen, sich ausloggen |
| leiten | weiterleiten |
| hängen | anhängen |
| zeichnen | aufzeichnen |

The B1 coverage note and Related verbs to compare boxes, including their
descriptions, were removed at the reader's request. Chapter 15 now starts
directly with the alphabetical tables. Its introduction field is null and
the unused `verbs/introductions/coverage-note.tex` file has been removed.

## Selected linguistic checks

- `Heilen` and `schmelzen` distinguish transitive `haben` from intransitive
  `sein` through construction rows. Modern strong forms for `schmelzen` are
  `schmilzt / schmolz / geschmolzen`, with imperative `schmilz!`.
- `Schmerzen` shows both accusative and dative alternatives for the person
  experiencing pain, with a purple background. `Schulden` is also purple
  for the dative creditor and accusative thing owed.
- For the selected senses, `schmerzen`, `schwellen`, `tauen` and `tropfen`
  display the usual third-person uses and no imperative. `Schulden` retains
  all finite persons but no ordinary command. Commands for `sich verschlucken`
  and `sich verschulden` are negative.
- `Schwellen` selects body-part swelling with `sein`; `tauen` selects ice or
  snow thawing with `sein`; `tropfen` selects a dripping tap with `haben`.
  Other senses and auxiliaries are outside those compact selections.
- Banking `überziehen` is inseparable: `überziehst / überzog / überzogen`.
  `Reiben` is strong: `rieb / gerieben`.
- Computing `loggen` supplies the base table for compact reflexive login and
  logout entries. It has regular `loggte / geloggt` forms.

English glosses and the selection are editorial. Regular forms follow the
established patterns; targeted dictionary checks used these references:

- [Duden: heilen](https://www.duden.de/rechtschreibung/heilen),
  [schmerzen](https://www.duden.de/rechtschreibung/schmerzen),
  [schwellen](https://www.duden.de/rechtschreibung/schwellen_wachsen),
  [verschlucken](https://www.duden.de/rechtschreibung/verschlucken)
- [Duden: schmelzen](https://www.duden.de/rechtschreibung/schmelzen),
  [reiben conjugation](https://www.duden.de/konjugation/reiben),
  [tauen](https://www.duden.de/rechtschreibung/tauen_erwaermen),
  [dünsten](https://www.duden.de/rechtschreibung/duensten)
- [Duden: klemmen](https://www.duden.de/rechtschreibung/klemmen),
  [tropfen](https://www.duden.de/rechtschreibung/tropfen),
  [beneiden](https://www.duden.de/rechtschreibung/beneiden)
- [Duden: schulden](https://www.duden.de/rechtschreibung/schulden),
  [verschulden](https://www.duden.de/rechtschreibung/verschulden),
  [PONS: überziehen](https://de.pons.com/übersetzung/deutsche-rechtschreibung/überziehen)
- [Wiktionary: loggen](https://de.wiktionary.org/wiki/loggen),
  [Duden: einloggen](https://www.duden.de/rechtschreibung/einloggen)

## Validation

All 13 existing catalogue tests pass. The 298-page PDF builds without LaTeX
warnings or overfull/underfull boxes, and both indexes accept all 1184
headwords with no rejections. Normalized duplicate checks and base-table
placement checks pass for the additions; comparison with the previous YAML
confirms all earlier verb data is retained. Page bounds were checked across
the PDF, and representative alphabetical, login and melting tables were
visually inspected. Text extraction confirms both removed introductory boxes
and their usage-description heading are absent.

## Subsequent separable-verb grouping

The remaining standalone prefix-separable tables were moved to compact
entries under their bases:

| Base table | Moved entries |
| --- | --- |
| treiben | antreiben |
| spannen | anspannen, sich anspannen |
| strengen | sich anstrengen |
| schreiben | aufschreiben, vorschreiben |
| händigen | aushändigen |
| halten | festhalten |
| nehmen | festnehmen |
| lassen | freilassen |
| geben | weitergeben |

All moved meanings and construction rows were retained. New base tables
`strengen` and `händigen` bring the totals after regrouping to **737 full
tables**, **449 compact entries** and **1186 indexed headwords**. The existing
grouping regression now checks that each moved entry occurs once, beneath its
specified base, and no longer has a standalone table.

At the reader's explicit request, `strengen` has no obsolete label in the
printed table. Its principal parts follow
[Duden: strengen](https://www.duden.de/rechtschreibung/strengen).
`Händigen` is an editorial stem template, explicitly marked as not used alone,
for conjugating compact `aus|händigen`; no independent command is shown.
The dative/accusative construction remains explicitly attached to
`aushändigen`, as in [Duden: aushändigen](https://www.duden.de/rechtschreibung/aushaendigen).

After regrouping, all 13 catalogue tests pass. The 296-page PDF builds without
layout warnings; both indexes accept all 1186 entries without rejection.
The moved entries were checked for unique placement and retained meanings and
construction rows. No standalone prefix-separable tables remain. Text bounds
were checked throughout the PDF, and the new `händigen` and `strengen` tables
were visually inspected.
