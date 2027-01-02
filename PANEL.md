# NFR – Showing a roll in an app

A guide for apps that read `.nfr` files and show what is in them. It gives the roll notes the same
place names, the same order and the same wording everywhere, so that people who use more than one
app know where to look.

It is a recommendation, not part of the format: a reader that shows nothing, or shows it differently,
still conforms to [`SPEC.md`](SPEC.md). Colors, fonts, spacing and controls are the app's own.
"3.7" and the like are sections of the specification.

## In short

1. One panel named **Roll Notes**, shown only for a frame that has notes.
2. From top to bottom: header, picture, rows, negative, buttons.
3. The rows have a fixed order and fixed labels. A row without a value is left out.
4. The panel is read-only. The original file stays the source.

```
┌──────────────────────────────────────┐
│ Roll Notes             Roll 7 · #9 ⌄ │
│ [      Color      |  Monochrome     ]│
│          ┌──────────────┐            │
│          │   ①          │            │
│          │      picture │            │
│          │         ②    │            │
│          └──────────────┘            │
│ Taken     2026-11-15 13:49           │
│ Exposure  1/250s f/16 ISO 400        │
│ Metered   +0.4 stops from the meter  │
│ Spots     1: Zone 3, 6.2 on the film │
│           2: Zone 7, 4.5 on the film │
│ Camera    Yashica FX-3               │
│ Lens      Yashica ML                 │
│ Place     Bamberg Cathedral          │
│ Film      AgfaPhoto APX400           │
└──────────────────────────────────────┘
```

## Header

- The name is **Roll Notes**, not the name of the app that wrote the file.
- On the right, muted: the roll's title, or `Roll` and its number, then the frame: `Roll 7 · #9`.
- The panel folds, and stays as the user left it.
- Put it where the app has its film or negative tools, below them.

## Picture

- `frames[].image`, whole, centered, no wider or taller than the panel is wide.
- A switch **Color | Monochrome** above it. It starts at Monochrome for black and white film
  (`film.type` `bwNegative` or `bwSlide`), else at Color. The user's choice then holds for every frame.
- Each entry of `metering.points` with `x` and `y` is a numbered mark on the picture, counted from 1
  in the order of the file. The number is the one in the row **Spots**.
- No picture: leave out the picture and the switch. The rows stay.

## Rows

| Label | From | Written as |
|---|---|---|
| Title | `title` | above the rows, without a label |
| Taken | `takenAt` | `2026-11-15 13:49`, the time where it was taken, not converted |
| Exposure | `shutterSeconds`, `aperture`, `iso`, `exposureCompensationEV` | `1/250s f/8 ISO 400 +1 EV`; no compensation when it is 0 |
| Shutter | `shutterMeasurements` (3.3.1) | `measured 1/210s` |
| Filters | `filterIds` | names, separated by commas |
| Bellows | `bellows` (4.6) | `300 mm, +2 EV` or `1:4, +0.6 EV`; one decimal at most, no row for 0 EV |
| Metered | 4.4, *over* | `+0.4 stops from the meter`; + is more light on the film |
| Spots | `metering.points` | one line each: `1: Zone 3, 6.2 on the film` |
| Camera | `camera.name` | |
| Lens | `lensId`, `focalLengthMM` | `Yashica ML 50mm f/1.9` |
| Place | `location.name`, else `place`, else the coordinates | `Bamberg Cathedral` or `49.890700, 10.882600` |
| Film | `film.brand`, `film.name` | `Kodak Tri-X 400`; the brand once |
| Holder | `holder` | `3A` |
| Process | `development.process` | `B&W`, `C-41`, `E-6`, `ECN-2` |
| Development | `development` | `Rodinal 1+50, 16 min, 20 °C, push 1`, and `N+1` for Zone System development; what the frame's own `development` has goes first (4.7) |
| Developed | `development.developedAt` | `2026-12-15` |
| Lab | `development.lab` | |
| Development notes | `development.notes` | |
| Edge | `film.edgePrint`, `negative.edgeNumber` | `KODAK 400TX, No. 14`; only when one of them is there |
| Print | `print` | `Fibre-based 30 × 40 cm, 3 of 10` |
| Photographer | `roll.photographer.name` | |
| Notes | `notes` | |

Zones in **Spots**: the first is the one the photographer wanted (`zone`), the second the one the
exposure gave it, `5 + (point reading − set)` as in 4.4. Leave out the one that is not known.

For *set*, use the measured time of the shutter where there is one (3.3.1; a lens's shutter before the
camera's). Leave out corrections of your own, for a filter's color or the development, so that the same
file shows the same zones in every app.

For `"1.0"` files, take the compensation from the readings and not from the stored value (4.4).

A frame marked `blank` shows one row, **Frame**, with `blank`.

Labels are translated like the rest of the app. Numbers, units and names are not.

## Negative

`negative.image` below the rows, turned upright by `turnsLeft` and otherwise as it is: not inverted.
It is a small photo of the film, not a scan; label it so that nobody takes it for one.

## Buttons

Last in the panel, and only for what the app can do with the notes, for example **Meter This Frame**.
What changes the user's picture runs on a click, never by itself when a frame is opened.

## Importing

- The command is **Import Roll Notes…** and takes the scans the user chose, or the open roll.
- **Match by**: *Automatic*, *File number* (the number at the end of the file name), or *Order of
  names*. *Automatic* takes the number where it fits, else the order. For the order, a **First frame**.
- Show which scan gets which frame before anything is written, and let the user leave scans out.
- Keep what the user typed. Replace it only when asked to.
- The import can be undone.
- The film type may set up the conversion of a negative, but not over a frame that is converted already.
- Keep the link to the frame, or a copy of the file, so that the panel can show all of it later.

## Privacy

Place and picture are personal data (section 7). Show them in the panel; do not write them into
exported files unless the user can turn that off.

## Checklist

- [ ] Named *Roll Notes*, with roll and frame number on the right
- [ ] Hidden for frames without notes
- [ ] Picture with numbered spots, Color and Monochrome
- [ ] Rows in the order above, empty ones left out
- [ ] Wanted zone and zone on the film
- [ ] Development shown when the file has it
- [ ] Tried with [`Negativicer-Rolle-2.nfr`](example/Negativicer-Rolle-2.nfr): frame 1 shows
      `+0.4 stops from the meter`, zones 3 and 7 wanted, 6.2 and 4.5 on the film
