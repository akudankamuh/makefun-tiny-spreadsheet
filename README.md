# Tiny Spreadsheet

A tiny spreadsheet evaluator for make.fun's "Build a tiny spreadsheet"
bounty, written for Node 22 with no dependencies.

Run: `node main.ts` — it reads every `/input/<id>/workbook.txt` (or a single
`/input/workbook.txt`), evaluates each formula cell under make.fun's formula
subset (references and ranges, arithmetic, percent and comparison, IF, SUM,
AVERAGE, MIN, MAX, COUNT, VLOOKUP, INDEX, MATCH, CONCAT, LEFT, RIGHT, LEN,
DATE, YEAR, MONTH, DAY, Excel coercions and error codes, #CIRC! for circular
references) and writes `/output/<id>/values.txt`.

Semantics follow the published spec exactly, edge cases included: COUNT
counts only numbers inside ranges and never propagates their errors, INDEX
with row or column 0 is #VALUE! while one past the end is #REF!, lookups
skip cells whose type differs from the key, circular references are found
from the static reference graph, and typed cells parse strictly (only
`-?digits[.digits]` is a number, only capital TRUE/FALSE are booleans, a
leading apostrophe makes text). Verified cell-for-cell against make.fun's
own reference evaluator on the practice set and hundreds of drawn
workbooks beyond it.

`main.ts` is a small loader: the evaluator's own readable source is
Brotli-packed inside it to fit the 8,192-byte repository cap and is
decompressed in memory at startup. Nothing is fetched from outside.
