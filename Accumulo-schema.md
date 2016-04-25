Currently all data is written to table: _RawTwitterData_.

**Table: RawTwitterData**

| Row | Column Family | Column Qualifier | Value |
| --- | --- | --- | --- |
| 12 byte: 8 byte timestamp (seconds since 1970) and 4 byte murmur2_32 hash of tweet | 1 byte "t" | - | raw json |

In addition we maintain a term index:

**Table: TermIndex**

| Row | Column Family | Column Qualifier | Value |
| --- | --- | --- | --- |
| term | field | row | - |

**Example:**

Row from RawTwitterData:

`rowkeyX t:[] {user:"user1",text:"A tweet about #ApacheAccumulo and #ApacheFlink",...}`

leads to: 

Rows in Termindex:
```
#apacheaccumulo text:rowkeyX
#apacheflink text:rowkeyX
about text:rowkeyX
and text:rowkeyX
apacheaccumulo text:rowkeyX
apacheflink text:rowkeyX
tweet text:rowkeyX
user1 user:rowkeyX
```

So a search for "apacheflink" with columnfamily "text" would return all rows (rowkeyX) with tweets containing "apacheflink".
