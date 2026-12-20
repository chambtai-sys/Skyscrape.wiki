# Layout Format

A `.sky` layout is a plain-text file: a few `# key: value` header lines,
then one row of space-separated keys per keyboard row.

```text
# name: Colemak
# author: Shai Coleman
# description: Ergonomic alternative to QWERTY.
q w f p g j l u y ;
a r s t d h n e i o
z x c v b k m , . /
```

- Headers: `name` (required-ish; defaults to the file name), `author`,
  `description`, `version`. Unknown headers are kept as metadata.
- Blank lines are ignored; `#` lines that are not `key: value` are comments.
- Keys may be multi-character tokens (e.g. `Esc`, `Tab`, `Bksp`).
- Rows may have different lengths.
- The same format is read by both the Python and PowerShell editions.

## Canonical JSON

`python -m skyscrape export examples/colemak.sky --out colemak.json`
writes the canonical form:

```json
{"name": "Colemak", "rows": [["q", "w"], ["a", "r"]],
 "metadata": {"author": "Shai Coleman"}}
```

## Compiling

`compile --to ahk|json|text` emits an AutoHotkey v2 remap script, the
canonical JSON, or an aligned plain-text board.

See [[Getting Started]] and [[FAQ]].