# leseverstehen-lexicon

Source and build script for the German-Turkish dictionary shipped in the mobile app
**Leseverstehen Übungen** (`com.toklutimur.leseverstehen`), an independent German reading
practice app. This repository holds the dictionary data only, not the app.

## Rebuild and check

Needs Node.js; there are no dependencies to install. From the repository root:

```sh
node scripts/build-lexicon.mjs --check   # verify the generated files match the sources
node scripts/build-lexicon.mjs           # rebuild them
```

The script writes `assets/data/lexicon/`, `assets/data/lexiconMeta.json` and
`src/data/lexiconShards.ts`; do not edit those by hand. It reports "corpus coverage:
skipped", which is expected: the app's reading texts are not part of this repository
and do not affect the output. Where a script message or comment says
`npm run lexicon:build` or `lexicon:check`, use the commands above.

## Sources and licences

| Material | Source | Licence |
| --- | --- | --- |
| `scripts/lexicon/freedict-deu-tur.tsv` | FreeDict German-Turkish, by Erdal Ronahi and others | GNU GPL |
| `scripts/lexicon/wiktionary-de.jsonl` | German Wiktionary, extracted with wiktextract | CC BY-SA 4.0 / GFDL |
| `scripts/lexicon/de_50k.txt` | OpenSubtitles 2018 frequency list, via hermitdave/FrequencyWords | CC-BY-SA-4.0 |

The generated shards combine the FreeDict and Wiktionary material. They, the build
script and `scripts/lexicon/turkish-overrides.json` are distributed under the GNU
General Public License, version 3 (text in `COPYING`). The FreeDict text
file used here names no GPL version, and FreeDict's TEI edition of the same
dictionary says "ver. 2.0 and any later version"; version 3 is the one that
CC BY-SA 4.0 material can be combined under.
Material taken from Wiktionary and from the frequency list also keeps the
attribution and share-alike terms of its own licence.

Details are in `scripts/lexicon/SOURCES.md`.
