# Checklist: fs-lib-calendar-systems

Idea: calendar systems = an adapter over the ICU4X calendar crate plus an Easter computus crate, behind our own small interface.

These are the open items for this repo.

- [x] Confirmed (15.12.2026): `icu_calendar` 2.4.0 (Unicode-3.0 licence) offers Hebrew, Julian, Coptic, Ethiopian, Persian, Chinese, Dangi and Japanese; the Islamic calendar is `Hijri` (its variants are deprecated aliases). The `computus` crate 2.0.0 (MIT) has Gregorian and Julian Easter only: the Orthodox date is our mapping of the Julian result to Gregorian.
- [x] Confirm in OB-0 which calendar systems the ICU4X crate really offers: 15.12.2026, 15 systems built and tested (islamic-civil, islamic-tbla and islamic-umalqura are `Hijri` variants).
- [x] Name check: if three or more libs of this family exist, name them with the family word (settled in OB-0). (settled 25.12.2026: the family prefix fs-module-observance-*; the crate lives in fs-module-observance)
- [x] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml` (15.12.2026).


- [x] Folded into fs-module-observance as `fs-module-observance-calendar-systems` (2026-12-25); the open cards moved there. This repo is outdated and goes to the user's delete script.

Prepared with the help of an AI assistant (Claude).
