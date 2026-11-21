Each [[uDb input]] record has a reference (byte 109, a source number 0-255 described in `usources.txt`) and an
11-bits reference index ("pinpoint") made of the 3 high bits of byte 4 (bits 8-10) and byte 110 (bits 0-7).
The *U* manual gives a 0-999 range for page numbers.

The record itself does **not** tell whether the index is a page, an issue, a volume and issue, etc.:
the original software chooses the display from the reference number only (presumably hardcoded in `U.EXE`).
The table below was reconstructed from Isaac Koi's ASCII export, and matches all its 17 597 records (references 93-98 apart)
whose reference is fully printed (12 more records are truncated in the export).

| References | Display | Decoding of index `v` |
|---|---|---|
| 60, 146, 157, 159, 160, 186, 191, 193, 194, 205, 209, 226, 236, 239, 244 | `Issue No. v` | |
| 8, 187, 190 | `Case No. v` | |
| 24, 95, 118, 195, 196, 200, 210, 220, 230 (monthly periodicals) | `Volume x Issue y`, or `Year x Month y` if x ≥ 50 | `x = (v - 1) div 12`, `y = (v - 1) mod 12 + 1` |
| 240 (UFO Roundup, weekly) | `Volume x Issue # y` | `x = (v - 1) div 52`, `y = (v - 1) mod 52 + 1` |
| 170 (Filer's Files) | `Volume x Issue # y` | `x = (v - 1) div 100`, `y = (v - 1) mod 100 + 1` |
| 229 (UFO Research Australia Newsletter) | `YEAR =x No.y` | `x = (v - 1) div 10`, `y = (v - 1) mod 10 + 1` |
| 147, 231, 232 (yearbooks) | `YEAR =v` | |
| 156 (FSR Case Histories) | `Supplement # v` | |
| 131 to 143 (Loren Gross' *UFOs a history*) | `Book # x Page y`, `Page 99++` for page 99 and beyond; `Page No. v` if v ≤ 100 (`Book #10 Page v` for 140 and 141) | `x = v div 100`, `y = v mod 100` |
| 93, 96, 97, 98 | the referenced line of `usources.txt` (newspapers/footnotes, websites, other periodicals, other books) | index in the corresponding section |
| all others (books) | `Page No. v` | |

With v = 0 the volume formulas display `Volume 0 Issue 0`.

Examples:

- record #2: reference 160 (MUFON UFO Journal), v = 320 → `Issue No. 320`;
- record #98: reference 210 (APRO Bulletin), v = 346 → `Volume 28 Issue 10` (28 × 12 + 10 = 346);
- reference 24 (NICAP UFO Investigator), v = 939 → `Year 78 Month 3`.

See `Sources.getPinpoint()` in the code.
