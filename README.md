# Julian Date Converter

A small single-file tool for converting between Gregorian dates and the `YDDD` Julian date format used in brewing, food production, aviation, and other date-stamping contexts.

`YDDD` = last digit of the year + day of year (`001`–`366`).

Today, May 6, 2026 → `6126`.

## Why

Brewers (and many food/beverage producers) stamp packaging with a 4-digit Julian code rather than a calendar date — it fits in tight legal print, sorts cleanly, and can be read by anyone regardless of date format conventions. This tool is a quick way to read or generate one.

## Features

- Live readout of today's `YDDD`
- Pick any date with a custom calendar → see its `YDDD`
- Enter a `YDDD` → resolves to the closest matching year in the current decade and shows the full date
- DST-safe day-of-year math (uses `Date.UTC` so a date like May 8 always returns `128`, not `127` after the spring DST jump)
- Year-rollover-safe input validation (e.g., `6366` → "invalid day" because 2026 is not a leap year)
- Mobile-friendly responsive layout
- Keyboard: `Esc` closes the calendar

## Use

Open `index.html` in any modern browser. No build step, no dependencies — just two Google Fonts (Poppins and JetBrains Mono).

## License

[MIT](./LICENSE) · Built by [Lolev Beer](https://lolev.beer)
