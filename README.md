# Tétouan Sephardic Circumcision Register (1881–1940)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25467494.svg)](https://doi.org/10.5281/zenodo.25467494)

**[Leer en español (README.es.md)](README.es.md)**

## Overview & Source Attribution

This repository publishes an open, machine-assisted transcription of the two-volume Hebrew / Judeo-Spanish (*Haketía*) circumcision register kept by **Rabbi Yishaq Bar Vidal Ha-Serfaty** (ca. 1866–1941) for the Sephardic Jewish community of **Tétouan, Morocco**, spanning **1881–1940** (Hebrew years 5641–5700):

- **Original Manuscript:** *Registro de circuncisiones de la comunidad sefardí de Tetuán* (1881–1940), Rabbi Yishaq Bar Vidal Ha-Serfaty. Held by the **Museo Sefardí** (Toledo, Spain), Shelfmark `Ed1P1GMV1`, Registry Nos. `R. 15502, 15505`.
- **Digital Host & Rights Holder of Original Scans:** **Biblioteca Virtual del Patrimonio Bibliográfico (BVPB)**, Ministerio de Cultura de España.
  - **Catalog Record:** https://bvpb.mcu.es/es/consulta/registro.do?id=469476
  - **Volume 1** (1880–1889 / early 1900s; 199 scans; 638 body entries + 16 index pages): https://bvpb.mcu.es/es/catalogo_imagenes/grupo.do?path=34936
  - **Volume 2** (recopies Vol. 1 entries 1–638 and continues through August 1940; 429 scans; 2,737 body entries + 42 index pages): https://bvpb.mcu.es/es/catalogo_imagenes/grupo.do?path=34937

Original scan images are **not redistributed** in this repository. Every row includes a direct `bvpb_source_url` link to the exact BVPB scan position so genealogists and historians can verify any entry against the primary manuscript image.

## Files Included

All `.csv` files under `data/` are encoded in **UTF-8** (in Microsoft Excel, open via *Data → From Text/CSV → File Origin: 65001 UTF-8* so Hebrew characters display properly). Matching `.json` files are provided for programmatic use.

| File | Description | Rows | High / Med / Low Conf. |
|---|---|---:|---|
| `data/tetouan_circumcisions_1881_1940_master.csv` / `.json` | **Unified master table** combining Vol. 1 & Vol. 2 body records, joined with index scans and enriched with cropped QA checks | **3,375** | 23 / 897 / 2,455 |
| `data/tetouan_circumcisions_vol1_body.csv` / `.json` | Volume 1 body openings (44 openings, scans `v1_012`–`v1_099`, entries 1–638), joined with Vol. 1 index | **638** | 9 / 165 / 464 |
| `data/tetouan_circumcisions_vol1_index.csv` / `.json` | Volume 1 alphabetical index (16 content pages, scans `v1_166`–`v1_185`) | **644** | 218 / 297 / 129 |
| `data/tetouan_circumcisions_vol2_body.csv` / `.json` | Volume 2 body openings (166 openings, scans `v2_011`–`v2_028` & `v2_111`–`v2_424`, entries 1–2714+), joined with Vol. 2 index | **2,737** | 14 / 732 / 1,991 |
| `data/tetouan_circumcisions_vol2_index.csv` / `.json` | Volume 2 alphabetical index (42 content pages, scans `v2_029`–`v2_090`) | **2,582** | 696 / 1,243 / 643 |

## Data Dictionary (`tetouan_circumcisions_1881_1940_master.csv`)

| Column | Description |
|---|---|
| `volume` | Manuscript volume (`1` or `2`). |
| `entry_number` | Register entry number written in the right-hand margin. |
| `index_scan` | Filename of the matching alphabetical index scan (if joined by entry number). |
| `body_scan` | Facing right-hand and left-hand body scan filenames. |
| `child_hebrew` | Child's given name in Hebrew as written. |
| `child_latin` | Standard Sephardic/Moroccan Latin transliteration of child's given name. |
| `surname_hebrew` | Child's family surname in Hebrew as written. |
| `surname_latin` | Latin transliteration of family surname. |
| `father_hebrew` | Father's name from the facing left-hand page (typically `בר <father> יצ"ו`) or left-page text for non-QA rows. |
| `father_latin` | Father's given name in Latin (populated on QA-checked rows; `[illegible]`/`[unclear]` preserved where faint). |
| `birth_date_hebrew` | Hebrew birth date as written (day + month; year often carried by marginal headings or ditto marks `״`). |
| `birth_date_gregorian` | Gregorian birth date **only if explicitly written** on the manuscript page (not synthetically converted). |
| `circ_date_hebrew` | Hebrew circumcision date as written. |
| `circ_date_gregorian` | Gregorian circumcision date **only if explicitly written** on the manuscript page. |
| `sandek_hebrew` | Godfather (*sandek*) name in Hebrew where legible. |
| `mohel_hebrew` | Circumciser (*mohel*) name if explicitly noted on the row. |
| `confidence` | Transcription confidence (`high`, `medium`, or `low`). |
| `father_qa_checked` | `True` if this row underwent a dedicated native-resolution cropped QA pass (`102` rows). |
| `notes` | Paleographic notes, index-body join flags, and QA notes. |
| `bvpb_source_url` | Direct URL to the corresponding scan on BVPB. |

## Methodology & Known Paleographic Limitations

- **Vision Transcription:** All 268 content pages/openings across both volumes were transcribed from full-resolution BVPB scans using Claude vision models (`claude-sonnet-5-5` for the full pass; `claude-opus-5-5` for 5 abstention-recovery openings and 102 native-resolution cropped row verifications).
- **Faint Solitreo Cursive (Left Pages):** Right-hand pages (entry number + child's given name and surname) are written in clear Hebrew and are generally reliable. Facing left-hand pages (father's name, *sandek*, remarks) are written in faint Moroccan Solitreo cursive with ink bleed-through; always verify left-page details against the linked BVPB scan when `father_qa_checked` is `False`.
- **Hebrew-to-Latin Surname Ambiguity:** Machine transliteration can blur visually similar Moroccan Sephardic surnames (e.g., `וואעקנין` Ouaknin/Boaknin vs. `וואחניש` Wahnish; `ן׳ נאים` Benaim vs. `ן׳ חיים` Benhaim). Treat the Hebrew columns as primary ground truth.
- **Cut-Off Margin Numbers & Index Joins:** Volume 1 achieves **95.8%** exact entry-number join (`611/638`); Volume 2 achieves **87.7%** (`2,400/2,737`), with spelling differences and cut-off margin numbers flagged in `notes`.

## License & Community Corrections

- **Transcription Dataset:** Released under **CC0 1.0 Universal** (`LICENSE`) so genealogists, historians, and community archives (JewishGen, SephardicGen, Zenodo, etc.) can freely index, correct, and reuse the transcriptions.
- **Original Manuscript Scans:** All rights and terms of use for the original digital images remain with the **Biblioteca Virtual del Patrimonio Bibliográfico (BVPB), Ministerio de Cultura de España** and the **Museo Sefardí**.
- **Contributing Corrections:** Pull requests and GitHub Issues are welcome! Please cite `volume`, `entry_number`, `body_scan`, and the verified Hebrew/Latin reading from the linked BVPB scan.
