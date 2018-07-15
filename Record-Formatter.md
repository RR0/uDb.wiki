A [`RecordFormatter`](https://github.com/RR0/uDb/blob/master/output/db/RecordFormatter.ts) converts [[input record|Input Record]]s into [[output record||Output Record]]s. This includes:

- data formatting
- properties ("columns names") sorting

For instance a byte value will be converted as a country by looking up in a [[database|Database]]-specific reference table.

## Examples

* [UdbRecordFormatter](https://github.com/RR0/uDb/blob/master/output/db/udb/UdbRecordFormatter.ts) that converts [[input records|Input record]] into [UdbOutputRecord]()s  