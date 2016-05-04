Currently all data is written to table: _RawTwitterData_.

**Table: RawTwitterData**

| Row | Column Family | Column Qualifier | Value |
| --- | --- | --- | --- |
| 12 byte: 8 byte timestamp (seconds since 1970) and 4 byte murmur2_32 hash of tweet | 1 byte "t" | - | raw json |

In addition we maintain a term index:

**Table: TermIndex**

| Row | Column Family | Column Qualifier | Value |
| --- | --- | --- | --- |
| term | field | row | frequency of term as string if > 1 |

**Example:**

Row from RawTwitterData:

```rowkeyX t:[] {text:"A tweet about #ApacheAccumulo and #ApacheFlink and", user:{name:"user1", screen_name:"u1scr",...},...}```

leads to: 

Rows in TermIndex:
```
#apacheaccumulo text:rowkeyX
#apacheflink text:rowkeyX
about text:rowkeyX
and text:rowkeyX 2
apacheaccumulo text:rowkeyX
apacheflink text:rowkeyX
tweet text:rowkeyX
user1 name:rowkeyX
u1scr screen_name:rowkeyX
```

So a search for "apacheflink" with columnfamily "text" would return all rows (rowkeyX) with tweets containing "apacheflink".
