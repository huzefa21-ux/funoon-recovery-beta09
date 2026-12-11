# FununulQuranNaskh Gemini PDF Scan & Beta 09 Build Report

## 1. Executive Summary
- Audited all **72 indexed PDFs**, **120 TTF streams**, **3 previously skipped CFF/CID font streams** (`Silsilat-23.pdf`, `Silsilat-24.pdf`, `Silsilat-25.pdf`), **22 rotated text spans** (`Silsilat--22.pdf` p.38, `Silsilat-26.pdf` p.59), `Silsilat-27.pdf` (44 raster-only pages), `Iqtebasaat 1432_Majlis 02-outlines.pdf` (12 pages matching `Majlis 02.pdf` at 3x), `creating manual glyphs/` PDFs, `testing/` PDFs, and all **1,000 isolated vector clusters** in `Funoon font.pdf`.
- **Recovered 2 missing original glyph outlines** from the skipped CFF/CID streams (1000 UPEM scaled `×2.048` to `2048` UPEM):
  - **`glyph00370` (`cid00370`)** from `Silsilat-24.pdf` p.28 (`adv=2009`, `bounds=[39, -610, 2019, 963]`, PUA `U+E172`) — context `ينشئ`.
  - **`glyph01455` (`cid01455`)** from `Silsilat-23.pdf` p.37 (`adv=1008`, `bounds=[84, -243, 1018, 1333]`, PUA `U+E5AF`) — context `الغمام`.
- **Audited Beta 07 (`FunoonRecoveryBeta07-Regular.otf`)** and its 28 added rules (`Lookups 1467–1473`): identified and repaired two regressions (`L1468: 226->1630` prepended before `B04Manual`/`B06Corpus` which broke 2,785 valid `glyph00226` contexts, and `L1470: 1075->1053` which stripped final `ي` on 49 `كھي` words) plus unconditional `170+129->1435` (`17/267` = 6.4% precision).
- **Recovered missed ligatures & contextual alternates**: added **41 verified ligatures**, **2 contextual ligature guards** (`صحيفه` + `دين` / `441`), and **12 contextual alternates** (`B08Recovered*`) after removing regressing/kashida/medial-only forms (`1710` default, `536`, `760` fina, `523`, `539`, `945` default, `1446`, `413`, `1434`).
- **Built complete Stylistic Set 2 (`ss02`) and cleaned `swsh`**: replaced Beta 06/07's noisy `B06SS02`/`B06Swash` (which shifted positional forms and mapped non-swashes like `ف -> فلله`, `ج -> جه`, `ـ -> ك`) with **51 verified `SingleSubst` swashes** and **20 `LigatureSubst` swashes**, covering giant terminal bowls (`1639..1648, 1664`), giant `-ي/-ى` ligatures (`1644..1666, 1736..1764`), long Kaf / `محــمد` / `لا` / `manual02` swashes (`1363, 1365, 1440, 1367, 1813..1816`), wide `هـ+ي/ى` swashes (`953..985`), `فلله` (`1571`), `لهم` (`945`), `كھي/گھي` (`1223, 1227`), `كھ/گھ` (`1225, 1226`), `لمھ` (`1750`), `-ے` wide ligatures (`1015..1025`), `مصم/مضم/مستم/مشتم` (`1717..1720`), and extended horizontal stems (`1393..1402`). Added missing `GPOS` `@MC_*`/`@MK_*` anchors and `GDEF` classes (including 4-component ligature anchors for `glyph01363` `محــمد`).

## 2. Corpus Agreement & Verification (`189,889` words)
| Build | Exact Words | Total | Agreement | `.notdef` Words |
|---|---:|---:|---:|---:|
| Beta 06 TTF | 148,724 | 189,889 | **78.3215%** | 29 |
| Beta 07 OTF | 146,907 | 189,889 | **77.3647%** | 29 |
| **Beta 09 TTF** | **159,122** | 189,889 | **83.7974%** | 29 |
| **Beta 09 OTF** | **159,122** | 189,889 | **83.7974%** | 29 |

- `test04-cases.json` regressions on `changed=true` (16 approved fixes): **0** (`[]`).
- Additional `test04` words upgraded cleanly to target PDF ligatures in Beta 09: **26** (`نعمة`, `محل`, `منهم`, `طمة`, `عما`, `حكمة`, `سبحان` clean default, `بصر`, `ميں`, `فخر`, `عمد`, `صح`, `صحة`, `عمر`, `نهيں`, `فاطمة`, `سگلا`, `اسبغتها`, `قمت`, `خمسة`, etc.).

## 3. Provenance & Known Unrecovered Leads (`leads.jsonl`)
- **`recovered_outline` (2)**: `glyph00370` & `glyph01455` extracted directly from embedded CFF subsets (`Silsilat-24.pdf` / `Silsilat-23.pdf`).
- **`recovered_pdf_ligature` / `recovered_swash`** vs **`reconstructed_contextual_alternate`**: kept strictly distinct in `candidates.jsonl`.
- **Empty wide `hmtx` slots (29)**: `1638, 1645, 1649, 1651, 1652, 1654..1663, 1696, 1745, 1755..1757, 1765..1773` remain empty because no outline exists in any scanned workspace PDF, CFF stream, or `Funoon font.pdf`.
- **Out-of-scope note**: Three PDFs present only in `C:\Users\USERNAME\Downloads` (`1437 missing pages.pdf`, `1438_Fuyuzaat Yamaniyah Taiyyeba.pdf`, `1437 Jameah Samarat al Ulum.pdf`) were outside the workspace scan folder.
- **Incomplete font**: Per project rules, the font still excludes `U+0671` alif-wasla, keeps alternate `ھ` without a generic medial form, and preserves all original glyph IDs `0..1822`.

## 4. Visual Evidence & Proof Sheets
- Crops (`crops/`): crop_cid1455_Silsilat-23_p37_368.png, crop_cid370_Silsilat-24_p28_158.png, ff_green_swashes_zoom.png, ff_green_yeh_bariyeh_zoom.png, ff_hollow_vs_b07.png, ff_zone_hollow_block.png, glyph_cid1455.png, glyph_cid370.png
- Proof sheets (`proof-sheets/`): b07_rules_visual.png, ctx_alts_visual.png, missed_ligs_visual.png, proof_1_recovery_and_fixes.png, proof_2_ss02_swashes.png, swash_join_tests.png
