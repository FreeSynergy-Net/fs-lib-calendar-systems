# Changelog

## 0.0.1 (not released)

- Changed (breaking; AI-written, Claude Sonnet 5.5, c8; C10 MSRV order): `rust-version` is 1.95, the minimum of the 0.8.6 kernel crates this crate depends on (it said 1.89, which a build on 1.89 could not meet anyway).
- `fs-calendar-systems`: `CalendarSystem` (15 systems by BCP 47 keyword, one registry over ICU4X), `SystemDate`
  (checked day, converts to and from the shared `Date`), `Computus` with `Western` and `Orthodox` Easter over the
  `computus` crate; conformance rows in `kit`; failures are `Coded<CalendarCode>`.
