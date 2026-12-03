# Tiny Spreadsheet

A tiny spreadsheet evaluator for make.fun's "Build a tiny spreadsheet"
bounty, written for Node 22 with no dependencies.

Run: `node main.ts` — it reads every `/input/<id>/workbook.txt` (or a single
`/input/workbook.txt`), evaluates each formula cell under make.fun's formula
subset (references and ranges, arithmetic, percent and comparison, IF, SUM,
AVERAGE, MIN, MAX, COUNT, VLOOKUP, INDEX, MATCH, CONCAT, LEFT, RIGHT, LEN,
DATE, YEAR, MONTH, DAY, Excel coercions and error codes, #CIRC! for circular
references) and writes `/output/<id>/values.txt`.

`main.ts` is a small loader: the evaluator's own readable source is
Brotli-packed inside it to fit the competition's 8,192-byte repository cap,
and is decompressed in memory at startup. Nothing is fetched or read from
outside the repository.
