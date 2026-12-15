# Checklist: fs-lib-calendar-systems

Idea: calendar systems = an adapter over the ICU4X calendar crate plus an Easter computus crate, behind our own small interface.

These are the open items for this repo.

- [x] Confirmed (15.12.2026): `icu_calendar` 2.4.0 (Unicode-3.0 licence) offers Hebrew, Julian, Coptic, Ethiopian, Persian, Chinese, Dangi and Japanese; the Islamic calendar is `Hijri` (its variants are deprecated aliases). The `computus` crate 2.0.0 (MIT) has Gregorian and Julian Easter only: the Orthodox date is our mapping of the Julian result to Gregorian.
- [ ] OB-1 (LC-1 built on branch unreviewed/lc1-init, 15.12.2026; open: review, CI green on Windows, then `main`): adapter over `icu_calendar` and a computus crate: a calendar system is a name from data mapping to an ICU4X calendar; a system date converts to and from the shared date type; Western and Orthodox Easter (Orthodox = Julian computus mapped to Gregorian); conformance kit run; no own calendar arithmetic.
- [x] Confirm in OB-0 which calendar systems the ICU4X crate really offers: 15.12.2026, 15 systems built and tested (islamic-civil, islamic-tbla and islamic-umalqura are `Hijri` variants).
- [ ] Name check: if three or more libs of this family exist, name them with the family word (settled in OB-0).
- [x] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml` (15.12.2026).
- [ ] Review: the month number of a `SystemMonth` is the ICU4X month number (Hebrew Tishri = 1, leap Adar I = leap 5, Chinese leap months repeat the number they follow); decide whether programs need named months instead.
- [ ] `System` rows live in one table in `registry.rs` (shipped default); decide whether the list becomes a catalog entry (data) instead of a code table.
- [ ] A day outside the years 0000 to 9999 of `fs_kernel_types::Date`, or outside -9999..9999 of a system, is refused (`OutOfRange`); ask whether ancient dates need a wider date type in fs-kernel-types.
- [ ] Rust floor: `rust-version` is 1.89, the project floor; `icu_calendar` 2.4.0 needs 1.88, `computus` 2.0.0 needs 1.81, so no reason above the floor. Follow the floor when it moves to 1.95.
- [ ] LC-2: helpers for anniversaries (next_after, age_on, missing-day rule as data) once OB-2 needs them.
- [ ] The cited Easter tables (Wikipedia "List of dates for Easter", after van Gent) come from the same algorithm family; add a second, independent source (church calendars) when one is at hand.

- [ ] N1: the Easter tables in `tests/data` come from one non-independent source (Wikipedia / van Gent); add a second source before release.
- [ ] Cited values for the minor systems (tabular Hijri, Persian, Coptic, Ethiopic, Indian, ROC, Buddhist, Japanese): months and days are only covered by round trips and the kit.

Prepared with the help of an AI assistant (Claude).
