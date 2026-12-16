Add import of NFR roll files (Negative Film Roll format 1.0) to NegPy, alongside the existing
Negativicer import.

## Background

Negativicer (iPhone light meter and film log) now exports a roll as an `.nfr` file instead of the old
`.negativicer` package. NFR is an open, app-neutral format so other metering apps can write it too.
The full specification, JSON Schema and an example are attached (SPEC.md, schema.json,
example/roll.json); treat them as the reference. The essentials are summarised below.

## The NFR file

- A ZIP archive. `roll.json` sits at the archive root (no enclosing folder). Frame previews are
  JPEG files, normally `frames/01.jpg`, `frames/02.jpg`, …; the path of each is given in
  `frames[].image`.
- A plain `roll.json` without pictures may also come as `*.nfr.json`.
- `roll.json` top level: `format` (always `"nfr"`), `specVersion` (`"1.0"`), `generator`,
  `exportedAt`, `roll`, `camera`, `lenses[]`, `filters[]`, `film`, `development`, `frames[]`,
  `extensions`.
- Units: seconds, millimetres, °C, minutes, f-numbers as numbers. Dates are ISO 8601 with offset.
- **All EV values are at ISO 100** (`metering.ev100`, `metering.points[].ev100`). To get EV at the
  frame's ISO add `log2(iso / 100)`.
- `frames[]`: `number`, `takenAt`, `blank` (true = skipped frame, no exposure data), `lensId`
  (→ `lenses[].id`), `aperture` (f-number), `shutterSeconds`, `shutterLabel`, `iso`,
  `exposureCompensationEV`, `metering { mode, ev100, points[] }`, `location { latitude, longitude }`,
  `image`, `imageFrame` (part of the preview the film frame covers, 0…1, origin top left).
- `film`: `brand`, `name`, `type` (`bwNegative`, `colorNegative`, `colorSlide`, …), `boxISO`.
- `development`: `process`, `developer`, `dilution`, `pushPullStops`, `zoneDevelopment`,
  `timeMinutes`, `temperatureC`.
- `roll`: `id` (UUID, stable – use it to recognise a roll imported before), `number`, `keywords[]`,
  `capacity`, `status`, `loadedAt`, `finishedAt`, `ratedISO`.

## Requirements

1. Accept `.nfr` and `.nfr.json` wherever a Negativicer file is accepted today (file dialog filter,
   drag and drop, command line).
2. Detect the format from the content, not only the extension: a ZIP whose root `roll.json` has
   `"format": "nfr"`.
3. Check the version: accept every `1.x`; refuse other major versions with a clear message naming
   the version found.
4. Ignore unknown fields, unknown enum values, unknown files in the archive and everything under
   `extensions`. Missing optional fields must not raise.
5. Match frames to scans by `frames[].number` (the frame number on the film). Skip frames with
   `"blank": true` when assigning exposure data, but keep the numbering.
6. Map the data onto NegPy's existing per-frame metadata the same way the current Negativicer import
   does (camera, lens, aperture, shutter, ISO, date, GPS, film, development, keywords). Where the old
   import used EV at the set ISO, convert from `ev100`.
7. A missing or undecodable preview JPEG must not stop the import.
8. Keep the old `.negativicer` import working (legacy format: `roll.json` with
   `"format": "negativicer-roll"`, `version` 2, inside a ZIP that may wrap everything in one
   top-level folder). Do not change its behaviour.
9. Tests: import `example/roll.json` (plain) and a `.nfr` ZIP built from it with one preview;
   a file with `specVersion` `"2.0"` must be refused; a file with extra unknown fields must import.
10. Update the user documentation: NegPy reads NFR files from Negativicer and any other app that
    writes NFR 1.x.

Keep the change small and in the style of the surrounding code. Do not add new dependencies;
the standard library's ZIP and JSON support is enough.
