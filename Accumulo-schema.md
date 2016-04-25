Currently all data is written to table: _RawTwitterData_.
Table: RawTwitterData

| Row           | Column Family | Column Qualifier | Value |
| --- | --- | --- | ---|
| 12 byte: 8 byte timestamp (seconds since 1970) and 4 byte murmur2_32 hash of tweet | 1 byte "t" | - | raw json |
