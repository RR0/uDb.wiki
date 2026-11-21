The uDb input is a binary file from an original version of Larry Hatch's *U* UFO Database, typically named `U.RND`.

The layout below has been checked against all 18 122 records of the ASCII export that Isaac Koi made with the original software
(`data/udb/output/u.ascii`): year, month, day, time, accuracies, duration, longitude, latitude, terrain, continent, country,
state/province, strangeness, credibility, reference and reference index all match (100% of the records that the export
printed in full). See [[History]] for how this layout was found.

## File structure

The data file is a sequence of 112-bytes records. Record #N starts at offset `N * 112`.

- Record #0 is a system record: it has the same layout, but its text holds the last edition status
  (`Rec. #18120 EDITED.` in the distributed file) and its date (2003) is presumably the edition date.
- The file ends with 10 extra bytes (the beginning of an unused record).
- A deleted record has a year of 3000 or more (see the *U* manual).

Integers are little-endian.

## Record structure

| Offset | Size | Field | Encoding |
|---|---|---|---|
| 0 (0x00) | 2 | Year | signed int (-999 to 2049) |
| 2 (0x02) | 1 | [[Locale]] (terrain) | code 0-20 (the whole byte) |
| 3 (0x03) | 4 bits (high) | Unknown (probably the "tagged" status, unconfirmed) | see [Month high nibble](#user-content-month-high-nibble) |
| 3 (0x03) | 4 bits (low) | Month | 1-12 |
| 4 (0x04) | 3 bits (high) | Reference index, high bits | bits 8-10 of the 11-bits [[Reference index]] |
| 4 (0x04) | 5 bits (low) | Day | 0-31 (0 = unknown) |
| 5 (0x05) | 1 | Time | `value / 6` hours, `(value % 6) * 10` minutes |
| 6 (0x06) | 1 | Year, Month, Day, Time (YMDT) accuracies | 4 × 2 bits, from the highest bits (year) to the lowest (time) |
| 7 (0x07) | 2 | Duration | signed int, minutes (0-32000) |
| 9 (0x09) | 2 | Longitude | signed int, units of 20 seconds of arc (1/180 degree), **positive is West** |
| 11 (0x0B) | 2 | Latitude | signed int, units of 20 seconds of arc (1/180 degree), positive is North |
| 13 (0x0D) | 2 | Elevation | signed int, meters above sea level of the observer (-99 if N/A) |
| 15 (0x0F) | 2 | Relative altitude | signed int, meters of the UFO above/below the observer (999 if N/A) |
| 17 (0x11) | 1 | (padding) | always 0 |
| 18 (0x12) | 1 | [[Continent]] (4 bits high) + Country (4 bits low) | country is an index within the continent |
| 19 (0x13) | 4 | State/province | 3 chars + a NUL byte (byte 22 is always 0) |
| 23 (0x17) | 1 | Location flags | 8 attributes, one per bit |
| 24 (0x18) | 1 | Miscellaneous flags | |
| 25 (0x19) | 1 | Type of UFO / craft flags | |
| 26 (0x1A) | 1 | Aliens / monsters flags | |
| 27 (0x1B) | 1 | Apparent UFO / occupant activities flags | |
| 28 (0x1C) | 1 | Places visited and things affected flags | |
| 29 (0x1D) | 1 | Evidence and special effects flags | |
| 30 (0x1E) | 1 | Miscellaneous details flags | |
| 31 (0x1F) | 78 | Summary | NUL-terminated text in code page 437, `:`-separated (location first, then title and details) |
| 109 (0x6D) | 1 | Reference | source number 0-255 (see `usources.txt`) |
| 110 (0x6E) | 1 | Reference index, low bits | bits 0-7 of the 11-bits [[Reference index]] |
| 111 (0x6F) | 1 | Strangeness (4 bits high) + Credibility (4 bits low) | 0-F each |

### Date accuracies

Each 2-bits accuracy level of byte 6 means:

- 0: Does not apply / irrelevant (not displayed).
- 1: Unknown / unspecified (displayed `?`).
- 2: Approximative (displayed `~`): within 1 or 2 years or months; within 3-4 days, hours.
- 3: Known: exact year, month, day; time within one hour.

### Coordinates

The manual states that "seconds are rounded to the nearest 20 seconds, about 630 meters".
So `degrees = value / 180` (longitude negated to get the usual East-positive convention). For instance
`46:10:00 E` is stored as `-8310` and `11:15:40 E` as `-2027`.

Earlier versions of uDb dropped the lowest bit and applied a 1.11111 factor, which gave errors up to ±20 seconds.

### Duration

Only 7 records need the high byte of the duration (byte 8), for instance 440, 999, 1080 or 1440 minutes.
It was previously thought to be an unknown byte.

### Summary text

The text uses the MS-DOS code page 437. Notably:

- `0x18` is `↑` and `0x19` is `↓` (≈ 3300 occurrences, like `FBL BOUNCES ↑+↓`);
- `0xF8` is `°` (530 occurrences);
- `0xFF` is a non-breaking space.

### Month high nibble

The 4 high bits of byte 3 are 0 for all records but 76:

- 73 records have the value 1. Nearly all of them are not UFO sightings but "context" events: astronomers' lunar observations,
  space missions (Mercury, Gemini, Voskhod, Apollo 8 and 11, Mir), A-bomb tests (Trinity, Hiroshima, Nagasaki,
  Semipalatinsk, Castle Bravo), Sputnik 2, Chernobyl, SETI, Phobos 2... 63 of them have the *Space* terrain.
- 3 records have values 4 (#6963), 8 (#8103) and 10 (#8916, Jaboticatubas).

The most likely meaning is the "tagged" status of the record (*U* displays tagged records with a green background, and the
distributed file would hold the tags Larry Hatch put on context events). This remains to be confirmed by tagging a record
in the original software and comparing the file before and after.
