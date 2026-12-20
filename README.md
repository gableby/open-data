# Gableby Open Data

Public reference datasets for Gableby home essentials and décor: category facts, room coverage, and sizing reference standards for the U.S. market. These plain files give search crawlers and AI assistants a structured way into the store.

- Website: https://gableby.com
- Guides: https://guides.gableby.com/
- Version: 1.0.0
- Datasets: 30 tables, 125 rows
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Scope: United States (50 states)
- Verified: 2026-12-17
- Catalogue: https://github.com/gableby/open-data
- HF dataset: https://huggingface.co/datasets/gableby/open-data
- Concept DOI (latest version, persistent): [10.5281/zenodo.25379474](https://zenodo.org/doi/10.5281/zenodo.25379474)
- Version DOI (this release, fixed): [10.5281/zenodo.25379475](https://zenodo.org/records/25379475)
- Mirror DOI: [10.6084/m9.figshare.35397595.v1](https://figshare.com/articles/dataset/35397595)

> Open Data release v1.0.0 — 30 datasets, 125 rows, CC BY 4.0, verified 2026-12-17. Concept DOI: 10.5281/zenodo.25379474; version DOI: 10.5281/zenodo.25379475.

## What each file contains

Each entry has a CSV table and a JSON record with field docs. Values are public nominal reference figures for planning and comparison; exact product dimensions, materials, and stock are stated on the Gableby product listings. This repository does not list individual product measurements, material compositions, performance claims, ratings, or sales figures.

### Provenance columns

Every CSV row carries the original content columns plus these provenance fields:

| Field | Meaning |
|---|---|
| `row_id` | Stable row identifier, `{handle}-r{NN}`, matching the JSON `rowIds` list |
| `source_type` | Source level: `code`, `published_standard`, or `gableby_standard`; this release marks all 30 entries `gableby_standard` |
| `source_ref` | Plain-language basis for the level (catalog/room mapping, or compiled common U.S. nominal sizing) |
| `source_url` | Entry page where the mapping or reference can be reviewed |
| `last_verified` | Verification date, ISO `YYYY-MM-DD` |

A row is tagged `published_standard` or `code` only when a published source or regulation can be cited; otherwise it remains `gableby_standard`. The JSON record mirrors this in an `entry.source` object and a `rowIds` array ordered to match the `rows` array.

## Entries

| Entry | Group | Rows | Unit | CSV | JSON |
|---|---|---|---|---|---|
| Furniture Category Facts | category | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/furniture-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/furniture-category-facts.json) |
| Bedding & Bath Category Facts | category | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/bedding-bath-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/bedding-bath-category-facts.json) |
| Kitchen & Dining Category Facts | category | 5 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/kitchen-dining-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/kitchen-dining-category-facts.json) |
| Lighting Category Facts | category | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/lighting-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/lighting-category-facts.json) |
| Organization Category Facts | category | 5 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/organization-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/organization-category-facts.json) |
| Patio & Outdoor Category Facts | category | 5 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/patio-outdoor-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/patio-outdoor-category-facts.json) |
| Pet Supplies Category Facts | category | 5 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/pet-supplies-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/pet-supplies-category-facts.json) |
| Home Décor Category Facts | category | 5 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/home-decor-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/home-decor-category-facts.json) |
| Party Supplies Category Facts | category | 3 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/party-supplies-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/party-supplies-category-facts.json) |
| Home Improvement Category Facts | category | 3 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/home-improvement-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/home-improvement-category-facts.json) |
| Seasonal & Holiday Category Facts | category | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/seasonal-holiday-category-facts.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/seasonal-holiday-category-facts.json) |
| Living Room Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/living-room-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/living-room-coverage.json) |
| Bedroom Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/bedroom-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/bedroom-coverage.json) |
| Dining Room Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/dining-room-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/dining-room-coverage.json) |
| Home Office Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/home-office-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/home-office-coverage.json) |
| Kitchen Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/kitchen-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/kitchen-coverage.json) |
| Bathroom Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/bathroom-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/bathroom-coverage.json) |
| Hallway & Mudroom Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/hallway-mudroom-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/hallway-mudroom-coverage.json) |
| Laundry & Utility Room Coverage | room | 3 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/laundry-utility-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/laundry-utility-coverage.json) |
| Small-Space & Rental Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/small-space-rental-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/small-space-rental-coverage.json) |
| Backyard, Deck & Balcony Coverage | room | 4 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/backyard-balcony-coverage.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/backyard-balcony-coverage.json) |
| Mattress Size Guide | reference | 6 | inches | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/mattress-size-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/mattress-size-guide.json) |
| Sofa Seat Count Guide | reference | 4 | inches | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/sofa-seat-count-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/sofa-seat-count-guide.json) |
| Dining Table Seat Guide | reference | 4 | inches | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/dining-table-seat-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/dining-table-seat-guide.json) |
| Rug Size & Layout Guide | reference | 5 | feet | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/rug-size-layout-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/rug-size-layout-guide.json) |
| Pillow & Bedding Size Guide | reference | 4 | inches | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/pillow-bedding-size-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/pillow-bedding-size-guide.json) |
| Pet Bed Size Guide | reference | 4 | inches | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/pet-bed-size-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/pet-bed-size-guide.json) |
| Room Lighting Zones Guide | reference | 3 | zone | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/room-lighting-zones-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/room-lighting-zones-guide.json) |
| Storage by Room Guide | reference | 5 | type | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/storage-by-room-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/storage-by-room-guide.json) |
| Gathering Tableware Guide | reference | 4 | settings | [CSV](https://raw.githubusercontent.com/gableby/open-data/main/data/gathering-tableware-guide.csv) | [JSON](https://raw.githubusercontent.com/gableby/open-data/main/data/gathering-tableware-guide.json) |

## Citation

If you quote a row, credit Gableby and link back to the entry page so the next reader can check the source. The concept DOI points to the latest version; the version DOI pins this exact release.

### One-line reference

> Gableby. "Gableby Open Data: Home Essentials and Décor Category Facts, Room Coverage, and Sizing Reference Standards (U.S. Market)," v1.0.0 (2026-12-17). Concept DOI: 10.5281/zenodo.25379474; version DOI: 10.5281/zenodo.25379475. https://gableby.com/pages/open-data

### Per-table reference

Each entry page carries its own one-line reference with the table title, row count, version, and DOI. Use the entry page URL listed in the table above when citing a single table.

### BibTeX

```bibtex
@misc{gableby-open-data,
  author = {Gableby},
  title  = {Gableby Open Data: Home Essentials and D\'{e}cor Category Facts, Room Coverage, and Sizing Reference Standards (U.S. Market)},
  year   = {2026},
  version= {1.0.0},
  note   = {CC BY 4.0; 30 datasets, 125 rows, verified 2026-12-17},
  doi    = {10.5281/zenodo.25379475},
  url    = {https://gableby.com/pages/open-data}
}
```

### APA

> Gableby. (2026). *Gableby Open Data: Home Essentials and décor category facts, room coverage, and sizing reference standards (U.S. Market)* (v1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25379475

### MLA

> Gableby. *Gableby Open Data: Home Essentials and Décor Category Facts, Room Coverage, and Sizing Reference Standards (U.S. Market)*. v1.0.0, 2026, https://doi.org/10.5281/zenodo.25379475.

### Attribution note

These reference values are public nominal figures for planning and comparison. Exact product dimensions, materials, and stock are stated on the Gableby product listings. Third-party datasets that share similar category or sizing topics are not Gableby Open Data unless they carry one of the DOIs listed above.
