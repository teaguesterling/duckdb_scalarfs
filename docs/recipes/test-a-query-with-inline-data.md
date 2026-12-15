# Test a query on inline data, with no files

Use this for a bug report, a unit test or a quick check of a `read_csv` or `read_json` option.

## Install

```sql
INSTALL scalarfs FROM community;
LOAD scalarfs;
```

## Make the input

No files. The query creates its own data.

## Query

```sql
SELECT * FROM read_csv('data+varchar:id;name;joined
007;ana;02/03/2026
012;ben;15/04/2026',
  delim = ';', header = true, dateformat = '%d/%m/%Y',
  types = {'id': 'VARCHAR'});

SELECT * FROM read_json('data+varchar:[{"a":1,"tags":["x"]},{"a":2}]');

SELECT * FROM read_csv('data:text/csv;base64,a2V5LHZhbHVlCnJldHJpZXMsMwo=');

SELECT to_data_uri('key,value' || chr(10) || 'retries,3' || chr(10)) AS uri;
```

## Output

```text
┌─────┬──────┬────────────┐
│ id  │ name │   joined   │
├─────┼──────┼────────────┤
│ 007 │ ana  │ 2026-03-02 │
│ 012 │ ben  │ 2026-04-15 │
└─────┴──────┴────────────┘
┌───┬──────┐
│ a │ tags │
├───┼──────┤
│ 1 │ [x]  │
│ 2 │ NULL │
└───┴──────┘
┌─────────┬───────┐
│   key   │ value │
├─────────┼───────┤
│ retries │ 3     │
└─────────┴───────┘
┌───────────────────────────────────────────┐
│                    uri                    │
├───────────────────────────────────────────┤
│ data:;base64,a2V5LHZhbHVlCnJldHJpZXMsMwo= │
└───────────────────────────────────────────┘
```

## Notes and limits

- `data+varchar:` takes the text as it is. You do not need to encode it.
- `data:` takes a standard data URI, with `base64` or percent encoding.
- Write a single quote inside the inline text twice, as in any SQL string.
- `to_data_uri` makes a `data:` URI from a string, so you can paste it into another query.

Combines with: None.

Tested on DuckDB 2.0.1, scalarfs 1.7.1 (community build).
