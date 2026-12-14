# Checklist: fs-lib-calendar-systems

Idea: calendar systems = an adapter over the ICU4X calendar crate plus an Easter computus crate, behind our own small interface.

These are the open items for this repo.

- [ ] Confirmed: `icu_calendar` 2.4.0 (Unicode-3.0 licence) offers Hebrew, Julian, Coptic, Ethiopian, Persian, Chinese, Dangi and Japanese; the Islamic calendar is `Hijri` (its variants are deprecated aliases). The `computus` crate 2.0.0 (MIT) has Gregorian and Julian Easter only: the Orthodox date is our mapping of the Julian result to Gregorian.
- [ ] OB-1: adapter over `icu_calendar` and a computus crate: a calendar system is a name from data mapping to an ICU4X calendar; a system date converts to and from the shared date type; Western and Orthodox Easter (Orthodox = Julian computus mapped to Gregorian); conformance kit run; no own calendar arithmetic.
- [ ] Confirm in OB-0 which calendar systems the ICU4X crate really offers (Hebrew, Islamic variants, Julian, Coptic, Ethiopian, Chinese, Persian).
- [ ] Name check: if three or more libs of this family exist, name them with the family word (settled in OB-0).
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.

Prepared with the help of an AI assistant (Claude).
