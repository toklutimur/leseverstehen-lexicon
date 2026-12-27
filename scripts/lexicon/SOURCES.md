# German-Turkish lexicon sources (vendored)

These files feed `scripts/build-lexicon.mjs` (`node scripts/build-lexicon.mjs`), which generates
the shards under `assets/data/lexicon/`, `assets/data/lexiconMeta.json` and
`src/data/lexiconShards.ts`. Do not edit the generated files by hand.

Two sources are merged because neither is sufficient alone — FreeDict carries Turkish but stops
around B2, Wiktionary carries the grammar and German definitions for nearly every word but its
Turkish translations are sparse and skewed to A1/A2 vocabulary.

## freedict-deu-tur.tsv

FreeDict German→Turkish dictionary, upstream source format
(`German<TAB>Turkish<TAB>tags`, where tags carry gender `m`/`f`/`n`, `pl`, and domain hints
like `{maden}`):

- https://raw.githubusercontent.com/freedict/fd-dictionaries/master/deu-tur/german-turkish.txt
  (fetched 2026-08-22, upstream version dated 2004-11-23)
- Author: Erdal Ronahi u.a. — http://www.linux-ku.com/ferheng
- **Licence: GNU General Public License**. The header of this text file says "GNU Public
  License" and names no version; FreeDict's TEI edition of the same dictionary
  (`deu-tur.tei` in the same upstream folder) says "GNU General Public License ver. 2.0 and
  any later version". This repository uses version 3

36,219 translation pairs over 20,201 distinct German headwords.

**Licence consequence:** the GPL is a software licence, and applying it to data means the
generated lexicon shards inherit it — they must stay distributable under the GPL with their
source available. This repository is that source; the GPL text is in `COPYING`.

## wiktionary-de.jsonl

Distilled from the machine-readable extraction of the **German** Wiktionary edition, kept in
this repository so that the build is reproducible without re-downloading 288 MB:

- https://kaikki.org/dewiktionary/rawdata.html → `raw-wiktextract-data.jsonl.gz`
  (288 MB compressed / 2.8 GB raw JSONL)
- Extracted with wiktextract by Tatu Ylonen — https://github.com/tatuylonen/wiktextract
- **Licence: CC BY-SA 4.0 and GFDL**, inherited from Wiktionary

The distilled file keeps only `lang_code: de` entries whose headword is in the selected set
(below), one compact object per line with IPA, article, inflected forms, German sense glosses and
any `Türkisch` translations. The script that distils it is not included here: it also reads the
app's reading texts, which are not part of this repository.

## de_50k.txt

German word frequency list (top 50k, `word count` per line) derived from the
OpenSubtitles 2018 corpus:

- https://github.com/hermitdave/FrequencyWords (fetched 2026-08-17)
  `content/2018/de/de_50k.txt`, CC-BY-SA-4.0

## Headword selection

`wiktionary-de.jsonl` was filtered to the union of:

- the top 50,000 entries of `de_50k.txt` beside this file (used for this selection only, the
  build script does not read it),
- the single word forms occurring in the app's German reading texts (not part of this repository),
- every FreeDict headword.

## turkish-overrides.json

Hand-written entries, applied above both sources. A plain list supplies only the Turkish; an
object may also replace the headword, part of speech, gender, plural and definition. That
second form exists for the closed class of function words, where no ranking heuristic will
do: without it "sind" resolves to a province in Pakistan, "Seine" to a river in France and
"Ist" to a noun meaning "actual value".

## Attribution in the app

The app names both dictionary sources under "LİSANSLAR" on its About screen.
