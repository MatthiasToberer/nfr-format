# NFR – Negative Film Roll Format, Specification 1.3 (draft)

A file format for the record of one roll of film: the camera, lens and film it was shot with, every
frame with its exposure settings, metering, place and a reference picture, and how it was developed.

The format is meant to be written by light-meter and film-logging apps and read by anything that
works with negatives afterwards: scanning and inversion tools, archives, photo libraries, other
logging apps. It is open: anyone may read and write it without asking or paying.

Maintained by the Negativicer project (https://negativicer.com). Feedback and proposals:
https://www.reddit.com/r/Negativicer/ or support@negativicer.com.

The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 1. Files

| | |
|---|---|
| Extension | `.nfr` (N-F-R; not to be confused with `.nrf`) |
| Media type | `application/vnd.nfr+zip` |
| Apple UTI | `com.negativicer.nfr`, conforming to `public.zip-archive` and `public.data` |
| Plain variant | `roll.json` on its own, without pictures (see 1.2) |

### 1.1 Package

An `.nfr` file is a ZIP archive (deflate or stored, no encryption) with this layout:

```
roll.json            required – the record, UTF-8 JSON
frames/01.jpg        optional – one reference picture per frame
frames/02.jpg
…
negatives/01.jpg     optional – the developed negative of a frame (since 1.2)
…
```

- `roll.json` MUST be at the root of the archive.
- Picture paths are given in the JSON (`frames[].image`) and are relative to the archive root, using
  `/` as separator. Writers SHOULD use `frames/NN.jpg`, and `negatives/NN.jpg` for
  `frames[].negative.image`, with the frame number padded to two digits.
- Pictures MUST be JPEG (`.jpg`), so every reader can decode them. Other formats may be allowed in a later version. Readers MUST NOT fail when a picture is
  missing or cannot be decoded.
- Writers MAY add further files (e.g. a PDF of the roll as `roll.pdf`). Readers MUST ignore files
  they do not know.

### 1.2 Plain JSON

An app that has no pictures MAY write `roll.json` alone with the extension `.nfr.json`. It is
the same document; `image` fields are then absent.

## 2. Conventions

| Topic | Rule |
|---|---|
| Encoding | UTF-8, no byte-order mark |
| Dates | ISO 8601 with time-zone offset, e.g. `2026-12-14T15:42:07+01:00`. Readers MUST also accept `Z`. |
| Identifiers | UUID strings (RFC 4122). Stable across exports of the same object, so a reader can recognise a roll it has imported before. |
| Numbers | JSON numbers; `.` as decimal point. Never strings with units. |
| Units | Seconds, millimetres, degrees Celsius, minutes, EV (exposure value), decimal degrees (WGS 84). The unit is part of the field name where it is not obvious. |
| Text | Free text is shown as written; no markup. |
| Unknown fields | Readers MUST ignore fields they do not know. Writers MUST NOT give a defined field a different meaning. |
| Absent vs. null | An absent field and `null` mean the same: not known. Writers SHOULD leave unknown fields out. |

## 3. Document

```json
{
  "format": "nfr",
  "specVersion": "1.3",
  "generator": { … },
  "exportedAt": "…",
  "roll": { … },
  "camera": { … },
  "lenses": [ … ],
  "filters": [ … ],
  "film": { … },
  "development": { … },
  "frames": [ … ],
  "extensions": { … }
}
```

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `format` | string | yes | Always `"nfr"`. |
| `specVersion` | string | yes | Version of this specification, `"MAJOR.MINOR"`. See 9. |
| `generator` | object | yes | The app that wrote the file. |
| `exportedAt` | date | yes | When the file was written. |
| `roll` | object | yes | The roll itself. |
| `camera` | object | no | The camera the roll was shot in. |
| `lenses` | array | no | Every lens used on the roll; frames refer to them by `id`. |
| `filters` | array | no | Every filter used on the roll; frames refer to them by `id`. |
| `film` | object | no | The film stock. |
| `development` | object | no | How the roll was developed. |
| `frames` | array | yes | The exposed frames, in shooting order. May be empty. |
| `extensions` | object | no | App-specific data, see 8. |

### 3.1 generator

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `name` | string | yes | App name, e.g. `"Negativicer"`. |
| `version` | string | yes | App version, e.g. `"1.1.1"`. |
| `url` | string | no | Web page of the app. |

### 3.2 roll

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `id` | UUID | yes | Stable identifier of the roll. |
| `number` | integer | no | The user's roll number, as written on the canister or sleeve. |
| `title` | string | no | Short name given by the user. |
| `keywords` | array of string | no | Search words, e.g. `["München", "Street", "Rain"]`. |
| `notes` | string | no | Free text. |
| `capacity` | integer | no | Number of frames the roll holds (e.g. 36, 12). |
| `status` | string | no | `loaded`, `exposed`, `inDevelopment`, `developed`. |
| `loadedAt` | date | no | When the film went into the camera. |
| `finishedAt` | date | no | When the last frame was taken or the roll was taken out. |
| `ratedISO` | number | no | ISO the whole roll was exposed at, if different from the box speed (push/pull). |
| `photographer` | object | no | Who took the pictures: `name` (string) and `contact` (string, e.g. a web page), both optional. Since 1.2. |

### 3.3 camera

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `id` | UUID | no | Stable identifier in the writing app. |
| `name` | string | yes | As the user calls it, e.g. `"Yashica FX-3"`. |
| `make` | string | no | Manufacturer, e.g. `"Yashica"`. |
| `model` | string | no | Model, e.g. `"FX-3"`. |
| `serialNumber` | string | no | |
| `format` | string | no | Film format, see 5.1. |
| `shutterSpeeds` | array of number | no | Marked speeds in seconds, e.g. `[1, 0.5, 0.25, …, 0.001]`. |
| `bulb` | boolean | no | Has a B setting. |
| `shutterMeasurements` | array | no | Measured speeds, see 3.3.1. |

#### 3.3.1 shutterMeasurements

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `nominalSeconds` | number | yes | The marked speed. |
| `measuredSeconds` | array of number | yes | Each measurement in seconds. |
| `measuredAt` | date | no | When it was measured. |
| `method` | string | no | Free text, e.g. `"photodiode on microphone input"`. |

A leaf shutter belongs to the lens: such measurements go into `lenses[].shutterMeasurements`.

### 3.4 lenses[]

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `id` | UUID | yes | Referenced by `frames[].lensId`. |
| `name` | string | yes | e.g. `"Yashica ML 50mm f/1.9"`. |
| `make` | string | no | |
| `focalLengthMM` | number | no | For a zoom the shortest focal length. |
| `focalLengthMaxMM` | number | no | For a zoom the longest focal length. |
| `maxAperture` | number | no | Widest f-number, e.g. `1.9`. |
| `minAperture` | number | no | Smallest f-number, e.g. `16`. |
| `filterMount` | string | no | `"52mm"`, `"40.5mm"`, `"Bay I"`, `"B50"`, `"Series VI"`, `"bayonet"`. |
| `shutterMeasurements` | array | no | For lenses with their own (leaf) shutter, as in 3.3.1. |

### 3.5 filters[]

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `id` | UUID | yes | Referenced by `frames[].filterIds`. |
| `name` | string | yes | e.g. `"Yellow #8"`. |
| `factorEV` | number | no | Exposure the filter needs, in EV (stops). |
| `mount` | string | no | As `lenses[].filterMount`. |

### 3.6 film

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `id` | UUID | no | |
| `brand` | string | no | e.g. `"Kodak"`. |
| `name` | string | yes | e.g. `"Tri-X 400"`. |
| `type` | string | no | `bwNegative`, `colorNegative`, `colorSlide`, `bwSlide`, `instant`, `other`. |
| `boxISO` | number | no | Box speed. |
| `edgePrint` | string | no | The film's name as printed on its edge, e.g. `"AGFAPHOTO APX 400"`. It may differ from `name` where a film is sold under several names. Since 1.2. |
| `expiresAt` | date | no | Expiry date printed on the box. |
| `reciprocity` | object | no | See 3.6.1. |

#### 3.6.1 reciprocity

Corrected time for metered times above `thresholdSeconds`:
`corrected = metered ^ exponent`. Writers that use a different model put it in `extensions`.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `thresholdSeconds` | number | no | Default 1. |
| `exponent` | number | yes | Schwarzschild exponent as `p` in `t_c = t_m^p`, e.g. `1.31`. |

### 3.7 development

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `process` | string | no | `bw`, `c41`, `e6`, `ecn2`, `other`. |
| `developer` | string | no | e.g. `"Rodinal"`. |
| `dilution` | string | no | e.g. `"1+50"`. |
| `pushPullStops` | number | no | `+1` push one stop, `-1` pull one stop. |
| `zoneDevelopment` | integer | no | Zone System development: `1` for N+1, `-1` for N−1. |
| `timeMinutes` | number | no | Developer time. |
| `temperatureC` | number | no | Developer temperature. |
| `agitation` | string | no | Free text. |
| `developedAt` | date | no | |
| `lab` | string | no | Name of the lab, if not developed at home. |
| `notes` | string | no | |

## 4. frames[]

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `id` | UUID | no | Stable identifier of the frame. |
| `number` | integer | yes | Frame number on the film, starting at 1. |
| `takenAt` | date | no | When the frame was taken. |
| `blank` | boolean | no | `true` for a frame that was skipped or wasted; it carries no exposure data. |
| `lensId` | UUID | no | The lens, from `lenses`. |
| `focalLengthMM` | number | no | For a zoom: the focal length used. |
| `aperture` | number | no | f-number set, e.g. `8`. |
| `shutterSeconds` | number | no | Speed set, in seconds; `0.004` for 1/250. For bulb the time held open. |
| `shutterLabel` | string | no | As shown to the user, e.g. `"1/250"`, `"B 12s"`. |
| `iso` | number | no | ISO the meter was set to. |
| `exposureCompensationEV` | number | no | Compensation the user applied on purpose, in stops: positive gives the film **more** light (like `+1` on a camera's dial), negative less. Since 1.1; see 4.4. |
| `filterIds` | array of UUID | no | Filters on the lens, from `filters`. |
| `bellows` | object | no | The lens was racked out for a near subject, and the exposure allowed for it, see 4.6. Since 1.3. |
| `holder` | string | no | Sheet film: the holder and its side, as written on it, e.g. `"3A"`. See 6. Since 1.3. |
| `development` | object | no | How this frame was developed, where that differs from the roll, see 4.7. Since 1.3. |
| `metering` | object | no | What the meter saw, see 4.1. |
| `location` | object | no | Where, see 4.2. |
| `image` | string | no | Path of the reference picture in the package. |
| `imageFrame` | object | no | Part of the picture the film frame covers, see 4.3. |
| `negative` | object | no | The developed negative of this frame, see 4.5. Since 1.2. |
| `print` | object | no | The print made of it: `description` (string, e.g. `"Fibre-based 30 × 40 cm"`) and `edition` (string, e.g. `"3 of 10"`), both optional. Since 1.2. |
| `place` | string | no | Where, in words, for a frame without coordinates; with coordinates `location.name` says it. Since 1.2. |
| `title` | string | no | |
| `notes` | string | no | |

### 4.1 metering

All EV values are **at ISO 100** (EV100), so they can be compared across films. A reader that needs
the value at the frame's ISO adds `log2(iso / 100)`.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `mode` | string | no | `average`, `centerWeighted`, `spot`, `multiSpot`, `incident`. |
| `ev100` | number | yes | The value the exposure was based on. |
| `points` | array | no | Single readings, see below. |

`points[]`:

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `ev100` | number | yes | Reading at this point. |
| `zone` | integer | no | Zone System placement, 0–10: the zone the user **wanted** this point in. The zone it got on the film follows from the readings, see 4.4. |
| `x`, `y` | number | no | Position in the reference picture, 0…1, origin top left. |
| `size` | number | no | Spot diameter as a fraction of the picture's short side. |

### 4.2 location

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `latitude` | number | yes | Decimal degrees, WGS 84. |
| `longitude` | number | yes | Decimal degrees, WGS 84. |
| `altitudeM` | number | no | Metres above sea level. |
| `accuracyM` | number | no | Horizontal accuracy in metres. |
| `name` | string | no | Place name, e.g. `"Viktualienmarkt, München"`. |

Location is personal data. Writers MUST let the user turn it off.

### 4.3 imageFrame

The rectangle of the reference picture that the film frame covers, in 0…1 with origin top left.
Values outside 0…1 mean the film frame reaches beyond the picture.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `x`, `y`, `width`, `height` | number | yes | |
| `landscape` | boolean | no | The camera was held horizontally. |

### 4.4 Exposure against the meter (informative)

With `metering.ev100`, `aperture`, `shutterSeconds` and `iso` a reader can tell how a frame was exposed
against what the meter read, without trusting a stored compensation:

```
set     = log2(aperture² / t) + Σ filters[].factorEV + bellows.factorEV      (EV at the frame's ISO)
reading = ev100 + log2(iso / 100)
over    = reading − set                                      (stops over (+) or under (−) the meter)
```

`t` is the time the film saw: for a long exposure given extra time for reciprocity failure,
`t = thresholdSeconds · (shutterSeconds / thresholdSeconds)^(1 / exponent)` when `shutterSeconds`
exceeds `thresholdSeconds` (see 3.6). A point of `metering.points` got zone `5 + (point reading − set)`
on the film; its `zone` field is where the user wanted it. Several points placed in zones that one
exposure cannot all reach are a matter for the print: a reader may place them with the print's
exposure and contrast.

**Compensation sign.** Version 1.0 did not define the sign of `exposureCompensationEV`. Negativicer
up to 1.1.3 wrote it with the opposite sign (positive meant less light). A reader of a file with
`specVersion` `"1.0"` SHOULD NOT rely on its sign and SHOULD use the readings above instead.

### 4.5 negative

A photo of the frame's negative, taken after development, for example on a light table. It shows
which piece of film a frame is, and lets a reader set the finished picture beside its negative.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `image` | string | yes | Path of the picture in the package. It SHOULD show the film's edges, the film lying across. It is a photo of the film as it is: not inverted, not mirrored, not turned upright. |
| `turnsLeft` | integer | no | Quarter turns counter-clockwise (0–3) that put the picture upright. Default 0. |
| `edgeNumber` | string | no | The number printed on the film's edge at this frame, e.g. `"14"`, `"00"`. It need not equal `number`. |

A reader that inverts the picture gets a small preview, not a scan.

### 4.6 bellows

Far from the film a lens spreads its light over a wider circle, so a near subject needs more exposure
than a meter beside the camera says: with a view camera's bellows, a macro lens or extension tubes.

| Field | Type | Req. | Meaning |
|---|---|---|---|
| `factorEV` | number | yes | The exposure it needs, in EV (stops), 0 or more. Counted like a filter's `factorEV`, see 4.4. |
| `extensionMM` | number | no | Distance from the lens to the film, if that was measured. |
| `scale` | number | no | Size on the film divided by the size of the subject, if that was given: `0.25` for 1:4, `1` for life size. |

`factorEV` is `2 · log2(extensionMM / focal length)` or `2 · log2(1 + scale)`. Readers use `factorEV` and
SHOULD NOT work it out again: for a telephoto lens the first formula is only an approximation.

A writer whose meter reads through the lens already has the loss in its reading and leaves `bellows` out.
It is not part of `exposureCompensationEV`.

### 4.7 development

Sheets are often developed one by one, a contrasty subject to N−1 and a flat one to N+1. A frame's
`development` has the fields of 3.7 and holds only what differs: a field it has replaces the roll's, also
with `0`, and every other field is the roll's. Without it the frame was developed like the roll.

## 5. Values

### 5.1 camera.format

| Value | Format |
|---|---|
| `135` | 35 mm, 24×36 |
| `135-half` | 35 mm half frame, 18×24 |
| `120-6x4.5`, `120-6x6`, `120-6x7`, `120-6x8`, `120-6x9`, `120-6x12`, `120-6x17` | 120 roll film |
| `220-6x4.5`, `220-6x6`, `220-6x7`, `220-6x9` | 220 roll film |
| `127`, `110`, `126`, `aps` | |
| `sheet-4x5`, `sheet-5x7`, `sheet-8x10` | sheet film |
| `instax-mini`, `instax-square`, `instax-wide`, `polaroid` | instant |
| `other` | anything else; describe it in `camera.name` |

New values may be added in minor versions. A reader that meets an unknown value treats it as `other`.

## 6. Sheet film and single exposures

A box of sheet film or a set of holders is one `roll` with `capacity` set to the number of sheets.
Each sheet is a frame, numbered in the order the sheets were exposed. `frames[].holder` says which holder
and side it was in, which is how a sheet is found again in the darkroom. A holder that was reloaded
appears twice. `film` belongs to the roll, so sheets of two films are two rolls.

[`example/sheets.json`](example/sheets.json) shows one.

## 7. Privacy

The file contains what the user wrote and where they were. Writers SHOULD show the user what will be
exported, and MUST let them leave out location data, pictures and the photographer's name.

## 8. Extensions

App-specific data goes into `extensions`, keyed by a reverse-DNS name the writer owns:

```json
"extensions": {
  "com.negativicer": { "rigName": "FX-3 Street" }
}
```

Readers MUST ignore extensions they do not know and SHOULD keep them when they rewrite a file. If an
extension turns out to be useful to others, propose it for the next minor version.

## 9. Versions

- `specVersion` is `MAJOR.MINOR`.
- A **minor** version only adds optional fields or enum values, or defines what an earlier minor version
  left open. A 1.0 reader reads every 1.x file.
- 1.3 adds `frames[].bellows` and counts it in 4.4, and `frames[].holder` and `frames[].development` for sheet film.
- 1.2 adds `frames[].negative`, `frames[].print`, `frames[].place`, `film.edgePrint` and `roll.photographer`.
- 1.1 defines the sign of `frames[].exposureCompensationEV` and the meaning of `points[].zone` (4.4).
- A **major** version changes or removes something. Readers MUST refuse a major version they do not
  know, with a message that names it.
- Writers write the lowest version that holds their data.

## 10. Checklist for writers

1. Use the `.nfr` extension and the ZIP layout of 1.1.
2. Fill `format`, `specVersion`, `generator`, `exportedAt`, `roll.id` and `frames[].number`.
3. Give dates with a time-zone offset and numbers without units.
4. Give EV at ISO 100.
5. Validate with `schema.json` in this folder.

## 11. Checklist for readers

1. Accept an `.nfr` package and a plain `.nfr.json`.
2. Check `format` and the major version.
3. Ignore unknown fields, files, enum values and extensions.
4. Recognise a roll imported before by `roll.id`.

## Files in this repository

- `SPEC.md` – this document
- `schema.json` – JSON Schema (draft 2020-12) for `roll.json`
- `example/roll.json` – a complete example
