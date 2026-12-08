# my-flight-sim

Flight simulation and motion simulator research, builds and notes. Personal project repo.

## What lives here

| Directory | Purpose |
|---|---|
| `sources/` | Raw captured material: videos, product and vendor pages, each one a dated, sourced note |
| `comparisons/` | Side-by-side analysis and the decision notes that come out of the sources |
| `bookmarks/` | Pointers to external collections that hold the wider reading list (Raindrop) |

## Conventions

- One file per source, named `YYYY-MM-DD-slug.md`, with YAML front matter carrying
  `id`, `type`, `title`, `url`, `captured_at`, `status`, `version`.
- `status: captured` when the note lands, `status: distilled` once its content has been
  applied somewhere else (a comparison, a build plan). Say where in the front matter.
- **Version from the first draft.** Front matter carries `version: v1` and every file ends
  with a version history table. Later edits become v2 with a row, never a silent overwrite.
- **Price and spec checks are dated.** Vendor claims go in one section, my own verified
  figures in another, each with the check date. Manufacturer net prices and VAT-inclusive
  retail prices are never mixed in one column.
- **Never state a price I did not check.** Write "not price-checked" instead of guessing.
- No em dashes anywhere in this repo.

## Related

- [`my-ai-toolkit`](https://github.com/jerryagenyi/my-ai-toolkit) holds the AI and software
  build side. This repo holds the flight and motion hardware side.