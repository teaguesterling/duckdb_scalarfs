# Read strings from a table column with a file reader

Use this when a column holds CSV or JSON text and you want the full reader, with its type detection.

## Install

```sql
INSTALL scalarfs FROM community;
LOAD scalarfs;
```

## Make the input

No files. The query creates its own data.

## Query

```sql
CREATE TABLE messages (id INTEGER, payload VARCHAR);
INSERT INTO messages VALUES
  (1, '{"user":"ana","ms":120}'),
  (2, '{"user":"ben","ms":95,"retry":true}');

SET VARIABLE uris = (SELECT list(to_scalarfs_uri(payload) ORDER BY id) FROM messages);
SELECT * FROM read_json(getvariable('uris'), union_by_name = true) ORDER BY ms;

-- Keep the link to the source row.
WITH parsed AS (
  SELECT * FROM read_json(getvariable('uris'), union_by_name = true, filename = true)
)
SELECT m.id, p.user, p.ms
FROM parsed p JOIN messages m ON p.filename = to_scalarfs_uri(m.payload)
ORDER BY m.id;
```

## Output

```text
┌──────┬─────┬───────┐
│ user │ ms  │ retry │
├──────┼─────┼───────┤
│ ben  │ 95  │ true  │
│ ana  │ 120 │ NULL  │
└──────┴─────┴───────┘
┌────┬──────┬─────┐
│ id │ user │ ms  │
├────┼──────┼─────┤
│ 1  │ ana  │ 120 │
│ 2  │ ben  │ 95  │
└────┴──────┴─────┘
```

## Notes and limits

- A table function cannot take a column of the same query as its path. Collect the strings into a list variable first.
- `to_scalarfs_uri` chooses the encoding for each string.
- `filename = true` returns the URI, which you can join back to the source row. Two equal strings join to the same rows twice.
- For a single JSON value in each row, the `json` functions are simpler than a file reader.

Combines with: `json`, which DuckDB loads by itself.

Tested on DuckDB 2.0.1, scalarfs 1.7.1 (community build).
