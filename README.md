# fs-lib-calendar-systems

**Moved to [fs-module-observance](https://github.com/FreeSynergy-Net/fs-module-observance)** (crate `fs-module-observance-calendar-systems`, 25.12.2026). This repository is outdated and is not developed further.

Calendar conversion and movable dates for FreeSynergy programs. Built with help from Claude (AI, by Anthropic); a person reviews what is published.

## Deutsch

Eine kleine Bibliothek: einen Tag zwischen Kalendersystemen umrechnen (gregorianisch, hebräisch, islamisch, julianisch, chinesisch, koptisch, äthiopisch, persisch und weitere) und das bewegliche Datum von Ostern berechnen (westlich und orthodox). Sie kennt keine Feiertage, Regionen oder Personen. Noch nicht veröffentlicht.

## English

A small library: convert a day between calendar systems (Gregorian, Hebrew, Islamic, Julian, Chinese, Coptic, Ethiopic, Persian and more) and compute the movable date of Easter (Western and Orthodox). It knows nothing about holidays, regions or people. Not released yet.

## For developers

- Crate `fs-calendar-systems`. `CalendarSystem` is a checked BCP 47 `-u-ca-` keyword, resolved by one registry to an object behind the trait `System`; `SystemDate` is a day that exists in its system and converts to and from `fs_kernel_types::Date`; `Computus` has the objects `Western` and `Orthodox`.
- It stands on `icu_calendar` (ICU4X) and `computus`, both pinned exactly; none of their types is in the interface. The conformance rows are in `fs_calendar_systems::kit`.
- Licence: MIT OR Apache-2.0 (the ICU4X data is under the Unicode-3.0 licence).

## Part of FreeSynergy

FreeSynergy is a family of programs that are free for everyone and keep your data yours. The documentation, the manifesto and the overall plan live in [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation).

## AI participation

This repo was written with the help of an AI assistant (Claude, by Anthropic). Texts and code written by it are marked as such, and a person reviews what is published.
