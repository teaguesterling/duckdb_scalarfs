# Use a file path that is stored in a variable

Use this when a script builds a path once, and `COPY` or `ATTACH` will not take `getvariable()` there.

## Install

```sql
INSTALL scalarfs FROM community;
LOAD scalarfs;
```

## Make the input

```bash
mkdir -p data
printf 'id,total\n1,10\n2,25\n' > data/orders.csv
```

## Query

```sql
SET VARIABLE src = 'data/orders.csv';
SET VARIABLE dst = 'data/big_orders.csv';
SET VARIABLE dbfile = 'data/shop.db';

COPY (SELECT * FROM read_csv('pathvariable:src') WHERE total > 20)
TO 'pathvariable:dst';
SELECT * FROM read_csv('pathvariable:dst');

ATTACH 'pathvariable:dbfile' AS shop;
CREATE TABLE shop.orders AS FROM read_csv('pathvariable:src');
SELECT count(*) AS orders FROM shop.orders;
SELECT database_name, parse_filename(path) AS file
FROM duckdb_databases() WHERE database_name = 'shop';
```

## Output

```text
┌────┬───────┐
│ id │ total │
├────┼───────┤
│ 2  │ 25    │
└────┴───────┘
┌────────┐
│ orders │
├────────┤
│ 2      │
└────────┘
┌───────────────┬─────────┐
│ database_name │  file   │
├───────────────┼─────────┤
│ shop          │ shop.db │
└───────────────┴─────────┘
```

## Notes and limits

- `pathvariable:name` means: the variable holds a path. `variable:name` means: the variable holds the file content.
- The same form works for a read, a `COPY ... TO` target and `ATTACH`.
- Set the variable before the statement that uses it.

Combines with: None.

Tested on DuckDB 2.0.1, scalarfs 1.7.1 (community build).
