# Pass a query result as a file without writing to disk

Use this when you need the serialized text of a result. When you only need the rows again, use a temp table.

## Install

```sql
INSTALL scalarfs FROM community;
LOAD scalarfs;
```

## Make the input

No files. The query creates its own data.

## Query

```sql
CREATE TABLE scores AS
SELECT * FROM (VALUES ('ana', 95), ('ben', 87)) t(name, score);

-- Rows only: a temp table is enough. It keeps the types and needs no extension.
CREATE TEMP TABLE passed AS SELECT * FROM scores WHERE score > 90;
SELECT * FROM passed;

-- The text of a file: COPY into a variable.
COPY scores TO 'variable:report' (FORMAT csv, HEADER true);
.mode list
.headers off
SELECT getvariable('report');
.mode box
.headers on
SELECT length(getvariable('report')) AS bytes;

-- Read it back with the same reader that you use for files.
SELECT * FROM read_csv('variable:report');
```

## Output

```text
┌──────┬───────┐
│ name │ score │
├──────┼───────┤
│ ana  │ 95    │
└──────┴───────┘
name,score
ana,95
ben,87

┌───────┐
│ bytes │
├───────┤
│ 25    │
└───────┘
┌──────┬───────┐
│ name │ score │
├──────┼───────┤
│ ana  │ 95    │
│ ben  │ 87    │
└──────┴───────┘
```

## Notes and limits

- A temp table is the better choice when the next step is another query.
- A variable helps when the next step needs one string: an API body, a column value, or a test expectation.
- A variable lasts as long as the DuckDB connection. Nothing is written to disk.

Combines with: None.

Tested on DuckDB 2.0.1, scalarfs 1.7.1 (community build).
