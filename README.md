# docx.blood

Read and write `.docx` (Office Open XML) files in pure
[Blood](https://blood-lang.org/), the pre-alpha systems language from
Anomaly (the OpenCode team). Built on 2026-12-30 against **Blood
0.0.28**, on the official first-party `pkg/zip` and `pkg/xml`
packages — no FFI, no shelling out. Blood is early pre-alpha with no
backward compatibility, so expect this code to need changes as the
language moves.

## Usage

```
docx docx2md FILE.docx [OUT.md]   convert to Markdown (stdout if no OUT)
docx md2docx IN.md OUT.docx       convert Markdown to .docx
docx info FILE.docx               counts, title, creator
docx --help / --version
```

```sh
cat > notes.md <<'EOF'
# Laporan

Hello **bold**, *italic*, <u>underline</u>, [Blood](https://blood-lang.org/).

- apel
- jeruk

1. pertama
2. kedua

| Nama | Nilai |
| --- | --- |
| alpha | 1 |
EOF
docx md2docx notes.md notes.docx
docx info notes.docx
docx docx2md notes.docx
```

Build it with the Blood toolchain:

```sh
blood check && blood test && blood build -o docx
```

## What is implemented

- **Reading**: unzips the package (`pkg/zip`, CRC-verified), scans
  `word/document.xml` (`pkg/xml`), and understands paragraphs, runs
  with bold/italic/underline, Heading 1-3 (resolved through
  `word/styles.xml`, so localized style ids work), bullet and
  numbered lists (through `word/numbering.xml`, including list
  styles that carry `numPr` in the style definition, as python-docx
  emits), tables, hyperlinks (through
  `word/_rels/document.xml.rels`), tabs and line breaks, and the
  core-properties title/creator.
- **Writing**: emits a complete minimal OOXML package —
  `[Content_Types].xml`, package and document relationships,
  `word/document.xml`, `word/styles.xml` (Normal, Heading 1-3,
  Hyperlink, Table Grid), `word/numbering.xml` (bullet + decimal),
  and core/app properties. The first `#` heading becomes the
  document title.
- **Markdown subset** both ways: `#`/`##`/`###` headings, `**bold**`,
  `*italic*`, `<u>underline</u>`, `[text](url)` links, `-` bullets,
  `1.` numbered lists, and `| pipe |` tables with a `---` separator
  row. Table cells keep inline formatting.

## Verification

Cross-checked against **python-docx 1.1.0** on 2026-12-30, both
directions, with a document exercising headings 1-3, bold/italic/
underline runs, a hyperlink, bullet and numbered lists, and a table:

- python-docx read our output back with the exact styles
  (`Heading 1/2/3`), run flags (`bold=True`, `italic=True`,
  `underline=True`), paragraph text, and table cells
  (`[['Nama', 'Nilai'], ['alpha', '1'], ['beta', '2']]`).
- We read a python-docx-written file (its default template, `List
  Bullet` / `List Number` styles, `Table Grid`, a low-level
  hyperlink) back to equivalent Markdown, including list markers,
  `[contoh](https://example.com/)`, title and creator.
- `unzip -t` reports no errors on our output; `blood check`,
  `blood test` (3 tests: Markdown→docx→Markdown round trip,
  headings/inline parsing, rejecting non-docx bytes) and
  `blood build` all pass.

## Limits, honestly

- No images, headers/footers, footnotes, comments, text boxes,
  sections beyond one default A4 section, or tracked changes.
  Reading a document that has them ignores those parts; writing
  never produces them.
- Styling is deliberately small: three heading levels, bold /
  italic / underline, one table style, single-level lists. Fonts,
  sizes, colors, alignment and spacing from a read document are
  dropped, so `docx2md` → `md2docx` is a content round trip, not a
  layout-preserving one.
- Nested tables are flattened into the outer cell text; merged
  cells are not understood. Multi-paragraph table cells join with
  a space.
- The Markdown parser is a subset: no code blocks, blockquotes,
  nested lists, images, or reference links. Backtick code spans
  lose their backticks and become plain text.
- Only `word/document.xml` is read as the body; documents whose
  main part lives elsewhere (rare) are rejected.

## License

MIT — see [LICENSE](LICENSE).
