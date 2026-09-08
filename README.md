# Mongolia Administrative Divisions / Монгол



## Overview

| Item | Details |
|------|---------|
| Aimag | 22 |
| Soum | 339 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/mn](https://openadmindata.org/mn/) |
| API | [openadmindata.org/api/mn](https://openadmindata.org/api/mn/) |
| Flag | [PNG](https://onlygames.me/flags-png/mn/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Mongolia National Anthem MP3](https://onlygames.me/national-anthems/mn/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/mng) · [Population](https://nationdata.org/population/country/mng) — via [NationData.org](https://nationdata.org) |

## Browse by Aimag

| # | Aimag | Soums | Link |
|---|----|----|------|
| 1 | Дархан-Уул (Darkhan-Uul) | 4 | [Browse](divisions/darkhan-uul-mn45/) |
| 2 | Дорноговь (Dornogovi) | 14 | [Browse](divisions/dornogovi-mn44/) |
| 3 | Дундговь (Dundgovi) | 15 | [Browse](divisions/dundgovi-mn48/) |
| 4 | Говьсүмбэр (Govisumber) | 3 | [Browse](divisions/govisumber-mn42/) |
| 5 | Өмнөговь (Omnogovi) | 15 | [Browse](divisions/omnogovi-mn46/) |
| 6 | Сэлэнгэ (Selenge) | 17 | [Browse](divisions/selenge-mn43/) |
| 7 | Төв (To&#39;v) | 27 | [Browse](divisions/tov-mn41/) |
| 8 | Дорнод (Dornod) | 14 | [Browse](divisions/dornod-mn21/) |
| 9 | Хэнтий (Hentii) | 18 | [Browse](divisions/hentii-mn23/) |
| 10 | Сүхбаатар (Sukhbaatar) | 13 | [Browse](divisions/sukhbaatar-mn22/) |
| 11 | Улаанбаатар (Ulaanbaatar) | 9 | [Browse](divisions/ulaanbaatar-mn11/) |
| 12 | Архангай (Arxangai) | 19 | [Browse](divisions/arxangai-mn65/) |
| 13 | Баянхонгор (Bayankhongor) | 20 | [Browse](divisions/bayankhongor-mn64/) |
| 14 | Булган (Bulgan) | 16 | [Browse](divisions/bulgan-mn63/) |
| 15 | Хөвсгөл (Khovsgol) | 23 | [Browse](divisions/khovsgol-mn67/) |
| 16 | Орхон (Orkhon) | 2 | [Browse](divisions/orkhon-mn61/) |
| 17 | Өвөрхангай (Ovorkhangai) | 19 | [Browse](divisions/ovorkhangai-mn62/) |
| 18 | Баян-Өлгий (Bayan-Olgii) | 13 | [Browse](divisions/bayan-olgii-mn83/) |
| 19 | Говь-Алтай (Govi-Altai) | 18 | [Browse](divisions/govi-altai-mn82/) |
| 20 | Ховд (Khovd) | 17 | [Browse](divisions/khovd-mn84/) |
| 21 | Увс (Uvs) | 19 | [Browse](divisions/uvs-mn85/) |
| 22 | Завхан (Zavkhan) | 24 | [Browse](divisions/zavkhan-mn81/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-aimag.json](data/all-aimag.json) | JSON | All 22 aimag records |
| [all-soum.json](data/all-soum.json) | JSON | All 339 soum records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-aimag.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['soum']} soums")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-aimag.json", "utf-8"));
console.log(`Total: ${data.length} aimags`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=aimag, 2=soum |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{aimag-slug}/
```

Soums are listed inline in each aimag's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-aimag links
- [Per-aimag data](docs/llms-full/) — Full data by aimag

## Citation

```
Mongolia Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/mongolia-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
