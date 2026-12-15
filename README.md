# Trie-Interned Paths, Sparse Segment Emit — JSON to Dotted CSV

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![rank](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/Samot72/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![reward](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/Samot72/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)

A speed-ranked entry for the make.fun bounty "Fastest Nested JSON Flattener
to Dotted CSV": read a JSON array of objects, flatten nested plain objects
into dotted column names (`user.name`, `a.b.c`), keep arrays as compact
JSON, emit null/missing as empty, sort columns in JavaScript's default
string order, and write deterministic CSV with LF line ends and quoting
only where a field holds a comma, a double quote, LF or CR.

## How it runs

`main.ts` (plain JavaScript, Node 22, standard library only) reads the only
`.in` file in `$MAKEFUN_INPUT_DIR` (default `/input`) and writes the
matching `.out` in `$MAKEFUN_OUTPUT_DIR` (default `/output`):

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output node main.ts
```

Example input:

```json
[{"id":1,"user":{"name":"Ada","age":30}},{"id":2,"user":{"name":"Bob, Jr."},"active":true}]
```

Output:

```csv
active,id,user.age,user.name
,1,30,Ada
true,2,,"Bob, Jr."
```

## Why it is fast

Variants were benchmarked against each other on the public practice input
(~0.8 MB, ~900 columns) and synthetic inputs shaped like the hidden tests
(log, wide-sparse, arrays, deep nesting, text, numbers):

- **Native parse, no hand scanner.** `JSON.parse` decodes in native code;
  text/byte scanners measured slower end to end.
- **Path trie.** Every dotted path is interned once, so repeated nested
  shapes cost one short-key lookup per level instead of building and
  hashing the full dotted string per field per row. A dotted key and the
  same nested path still share one column via the path registry.
- **Escape once.** Cells are CSV-escaped at flatten time and stored as flat
  `[columnIndex, cell, ...]` pairs; arrays are stringified once and quoted
  only when they hold a quote or comma.
- **Adaptive emission.** Only wide, mostly-full rows fill an array and
  join; other rows sort column positions in a reused `Int32Array` (native
  numeric sort) and emit comma runs from a cache, so sparse wide tables
  never materialise hundreds of empty slots per row.
- **Chunked writes.** Output accumulates as a rope and flushes to the file
  in ~64 KB chunks.

## Verification

- All 5 public examples (brief, edges, empty, no-columns, practice)
  reproduce byte for byte (`cmp` clean).
- 60 randomised fuzz cases (dotted/`__proto__`/`constructor` keys, emoji
  and U+E000 keys, escapes, arrays, nulls, empty objects, mixed shapes)
  match an independent Python reference implementation.

## License

MIT — see [LICENSE](LICENSE).
