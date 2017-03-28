When required in CSV or XML format, uDb will output the following record fields per record:

1. year
1. month
1. day
1. hour As `HH:MM` 
1. location 
1. stateOrProvince, as an explicit name resolved from the 3 chars code.
1. country, as an explicit name resolved from the read country code.
1. continent, as an explicit name resolved from the read country code.
1. title
1. description
1. locale, as an explicit text resolved from the read country code.
1. duration
1. other fields in the order [[they were read|uDb input]].