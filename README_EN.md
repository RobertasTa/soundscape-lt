# Soundscape in Lithuanian

[Soundscape](https://github.com/Scottish-Tech-Army/Soundscape-Android) is a free, open-source app that uses spatial
audio to help blind and partially sighted people know what is around them. It is built by volunteers at the Scottish
Tech Army, continuing the work Microsoft Research opened up. It had no Lithuanian.

This repository holds:

1. **A complete Lithuanian translation** – all 1,697 units of `strings.xml`, plus the per-language guidance file the
   project keeps for every language.
2. **A step-by-step install guide in Lithuanian** with screenshots ([README.md](README.md)), because there was none.

**Status (27 November 2026):** the translation is finished and has been offered to the Soundscape maintainers as
[pull request #1324](https://github.com/Scottish-Tech-Army/Soundscape-Android/pull/1324). Until they enable the
language, the app does not speak Lithuanian.

## Thank you

To the Scottish Tech Army volunteers, and to Microsoft Research before them, for building this and giving it away.
This translation is our way of saying thanks.

## What is here

| Path | What |
|---|---|
| `shared/src/commonMain/composeResources/values-lt/strings.xml` | The translation, at the same path as in Soundscape-Android |
| `translations/guidance/lt.md` | Glossary, rules, unconfirmed word choices, open questions |
| `perziura/Soundscape_LT_perziuros_lentele.docx` | Review table (number, Lithuanian, English) for native speakers who prefer Word |
| `docs/ekranai/` | Screenshots used by the install guide |

## How it was made

- With the project's own `strings_sync.py` (fetch → validate → apply), following `translations/guidance/_common.md`
  and the terminology page. `validate` passes, `truncation_check.py` flags nothing, and after committing,
  `fetch --lang lt` reports `untranslated=0 stale=0 translated=1697` against `main` at `02302d3`.
- Plurals use the four Lithuanian CLDR categories: one, few, many, other.
- Lithuanian declines nouns and map names arrive in the nominative, so every template that takes a name uses a label
  (rule C17): «%1$s, veda į: %2$s», «Autobusų stotelė: %1$s».
- Clock positions are genitive ordinals: «trečios valandos kryptimi».
- Street vocabulary follows the public audio guides of the Lithuanian Union of the Blind and Visually Impaired (LASS).
- Drafted by Claude (Anthropic's AI assistant) together with Robertas, a native speaker, who approved the glossary
  before translation and reviewed the result.

No blind Lithuanian user has heard it in the app yet. Corrections are welcome in
[Issues](https://github.com/RobertasTa/soundscape-lt/issues), in Lithuanian or English.

## Why there is no APK here

Soundscape's maps and search come from servers paid for by its funders and reserved for the official app
([the maintainers' explanation](https://github.com/Scottish-Tech-Army/Soundscape-Android/issues/735)). A rebuilt app
would have no map. The right way for Lithuanian to reach users is through the official releases.

## A Lithuanian voice

Lithuanian speech on Android has been weak. A free neural voice, **Ingutė**, is available as an ordinary Android TTS
engine: https://github.com/RobertasTa/android-lt . Tested with Soundscape 2.0.95: it appears under Settings → Audio →
Text-to-Speech Engine and speaks the callouts.

## Licence

MIT – see [LICENSE](LICENSE). The English source strings belong to Microsoft, Soundscape Community contributors and
the Scottish Tech Army and are distributed under the same licence.

---

Made with AI: translated and documented by Claude (Anthropic) together with Robertas. More of our gifts:
https://github.com/RobertasTa
