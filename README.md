# my-flight-sim

Flight simulation and motion simulator research, builds and notes. Personal project repo.

## Start here

| If you want | Go to |
|---|---|
| The decision on which motion platform to buy or build | [comparisons/motion-platform-modularity.md](comparisons/motion-platform-modularity.md) |
| DIY build plans (cheapest routes) | [sources/diy/2026-12-08-diy-motion-platforms.md](sources/diy/2026-12-08-diy-motion-platforms.md) |
| The YAW3 / Yaw U vendor facts and prices | [sources/products/2026-12-08-yaw3-shallxr-yaw-u.md](sources/products/2026-12-08-yaw3-shallxr-yaw-u.md) |
| The reference build video (frame plus Qubic motion) | [sources/videos/2026-12-08-dcs-full-motion-flight-sim-rig.md](sources/videos/2026-12-08-dcs-full-motion-flight-sim-rig.md) |
| Where the wider reading list lives (Raindrop) | [bookmarks/raindrop-aviation-and-flight-sim.md](bookmarks/raindrop-aviation-and-flight-sim.md) |
| Everything in one list | [INDEX.md](INDEX.md) |

## Everything in the repo

### Comparisons and decisions

- [comparisons/motion-platform-modularity.md](comparisons/motion-platform-modularity.md) - the main decision note: Yaw U vs Qubic vs DOF Reality vs DIY, what "modular" should mean, and the four questions to settle before buying

### Sources

- [sources/diy/2026-12-08-diy-motion-platforms.md](sources/diy/2026-12-08-diy-motion-platforms.md) - Roman Design 2DOF (free, under $500 build) and 6DOF (CAD $279, under $1,000 build), MichaelRechtin MotionSim (open source, 2DOF chair), Departed Reality (hexapod parts, about $4,500 all in)
- [sources/products/2026-12-08-yaw3-shallxr-yaw-u.md](sources/products/2026-12-08-yaw3-shallxr-yaw-u.md) - YAW3 and Yaw U: company status, specs, prices, and why it is not modular
- [sources/videos/2026-12-08-dcs-full-motion-flight-sim-rig.md](sources/videos/2026-12-08-dcs-full-motion-flight-sim-rig.md) - the TheFlightDoc DCS build: P1X Pro frame plus Qubic QS-210 3 DoF, with UK prices

### Bookmarks

- [bookmarks/raindrop-aviation-and-flight-sim.md](bookmarks/raindrop-aviation-and-flight-sim.md) - structure of the Raindrop "Aviation & Flight Sim" collection (58 bookmarks) and the motion sim links already saved in it

## Directory purposes

| Directory | Purpose |
|---|---|
| `sources/` | Raw captured material: videos, vendor pages, build plans. One dated note per source |
| `comparisons/` | Analysis across several sources, and the decisions that come out of it |
| `bookmarks/` | Pointers to collections held outside this repo (Raindrop) |

## Conventions

- One file per source, named `YYYY-MM-DD-slug.md`, with YAML front matter carrying
  `id`, `type`, `title`, `url`, `captured_at`, `status`, `version`.
- `status: captured` when the note lands, `status: distilled` once its content has been
  applied somewhere else. Say where.
- **Version from the first draft.** Front matter carries `version: v1` and every file ends
  with a version history table. Later edits become v2 with a row, never a silent overwrite.
- **Price and spec checks are dated.** Vendor claims go in one section, my own verified
  figures in another, each with the check date. Net manufacturer prices and VAT-inclusive
  retail prices are never mixed in one column.
- **Never state a price I did not check.** Write "not price-checked" instead of guessing.
- No em dashes anywhere in this repo.

## Related

- [`my-ai-toolkit`](https://github.com/jerryagenyi/my-ai-toolkit) holds the AI and software
  build side. This repo holds the flight and motion hardware side.
