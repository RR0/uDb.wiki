The *U* binary format was reverse-engineered in March-April 2017 in the
[Huge UFO Database in DOS - Someone's labour of love, can it be saved?](https://web.archive.org/web/2019/http://www.abovetopsecret.com/forum/thread585935/pg1)
thread of the Above Top Secret forum (11 pages, archived on the Wayback Machine since the forum is not always reachable;
original URL: http://www.abovetopsecret.com/forum/thread585935/pg1).

Contributors include IsaacKoi (who ran the original software, exported its data and got the permission to share it),
nablator and harpsounds (first record structure, coordinates bytes), EvillerBob (record structure of the full version,
elevation/altitude, 3 high bits of the reference index, continent/country nibbles) and javarome (uDb).

At the end of the thread, the following remained unknown (as of April 2017):

| Mystery | Status (2026) |
|---|---|
| How the software knows if the reference index is a page, an issue, a volume and issue, etc. | **Solved**: it depends on the reference number only, see [[Reference index]]. |
| Volume/issue values that don't fit (e.g. `Volume 28 Issue 10` stored as 346) | **Solved**: `volume × 12 + issue`, or other bases for some references. |
| Coordinates off by up to ±20 seconds after applying a 1.11111 factor | **Solved**: the value is a signed count of 20 seconds of arc, no flag bit. |
| "Unknown" byte 8 (non-zero for 7 records) | **Solved**: high byte of the duration. |
| Terrain byte (considered as 2 nibbles in uDb) | **Fixed**: one byte, codes 16-20 (In-flight, Space, Military base, Unknown, Road + rails) were mis-decoded. |
| Characters `0x18`/`0x19` breaking XML | **Solved**: they are code page 437 arrows `↑` / `↓`. |
| Byte 17 and the 4th byte of the state/province | Always 0 (padding / string terminator). |
| 4 high bits of the month byte | Unconfirmed: probably the "tagged" status, see [[uDb input]]. |
