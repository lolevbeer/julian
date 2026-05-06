# Julian Date Converter

A small single-file tool for converting between Gregorian dates and the `YDDD` Julian date format used in brewing, aviation, food production, and other date-stamping contexts.

`YDDD` = last digit of the year + day of year (001–366).

Today, May 6, 2026 → `6126`.

## Features

- Live readout of today's `YDDD`
- Pick any date → see its `YDDD`
- Enter a `YDDD` → see the resolved date (single-digit year resolves to the closest year in the current decade)
- DST-safe day-of-year calculation (uses `Date.UTC` to avoid hour-loss across DST transitions)
- Custom calendar popup, no native date picker

## Use

Open `index.html` in a browser. No build step, no dependencies.

## License

[MIT](./LICENSE) · Built by [Lolev Beer](https://lolev.beer)
