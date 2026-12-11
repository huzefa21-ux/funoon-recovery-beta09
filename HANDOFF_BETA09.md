# FununulQuranNaskh ("Funoon") Recovery — Beta 09 Handoff

**Date:** 2026-12-09
**Current Baseline:** `Funoon Recovery Beta 09` (`FunoonRecoveryBeta09-Regular.otf` & `.ttf`)
**Status:** Default shaping / Beta 07 regression fixes / multi-component `GPOS` ligature anchors verified and complete for this pass. **Next pending phase:** user-reported **Stylistic Set 2 (`ss02` / `swsh`) swash issues** (not yet submitted by user). Font remains **incomplete** per project rules (`29` wide empty `hmtx` slots have no outlines in any scanned workspace PDF).

---

## 1. Current Locations & Authoritative Files

### Workspace (`C:\Users\USERNAME\Desktop\Funun font working\`)
- **Latest Beta 09 deliverables:** `FunoonRecoveryBeta09\`
  - `FunoonRecoveryBeta09-Regular.otf` (`844,112` bytes, `1,823` glyphs, CFF outlines + updated `CFF ` metadata)
  - `FunoonRecoveryBeta09-Regular.ttf` (`447,556` bytes, `1,823` glyphs, TrueType `glyf` outlines)
  - `features.fea` (`522,189` bytes, `11,085` lines — authoritative OpenType source compiled into both Beta 09 fonts)
  - `build-report.json` (`1,323` bytes) & `REPORT.md` (`4,926` bytes)
  - `proof-sheets\proof_1_recovery_and_fixes.png` (Beta 07 OTF vs Beta 09 OTF vs Beta 09 TTF across 34 recovery/regression/harakat cases)
  - `proof-sheets\proof_2_ss02_swashes.png` (`ss02` OFF vs ON comparison across 24 categories)
- **Prior intermediate build (superseded):** `FunoonRecoveryBeta08\` (initial Dec 2 pass before Beta 09 renaming, regression cleanup, and `ligComponent` GPOS anchor fixes). Do **not** build on top of Beta 08; modify `gemini_scan\build_beta09_clean.py` instead, which builds cleanly from Beta 06 base sources.

### Codex Project (`C:\Users\USERNAME\Documents\Codex\2026-11-09\read-fununulqurannaskh-codex-handoff-md-and\outputs\Funoon_Codex_Project\`)
- **Word Beta 09 mirror:** `build\word-beta-09\` (identical copy of `FunoonRecoveryBeta09\`)
- **Authoritative build script:** `gemini_scan\build_beta09_clean.py` (rebuilds both `.otf` and `.ttf`, `features.fea`, `REPORT.md`, `build-report.json`, and `proof_1_recovery_and_fixes.png` from Beta 06 + Beta 07 + CFF PDFs)
- **Audit / scan scripts (`gemini_scan\`):**
  - `scan_ff_isolated.py`, `match_ff_hollow_bodies.py` (audit of `Funoon font.pdf`)
  - `audit_coverage.py`, `audit_all_ligatures_and_b07.py` (CFF/CID scan + Beta 07 lookup audit)
  - `render_proof_sheets_b08.py`, `generate_handoff_deliverables.py`, `finalize_reports_and_crops.py`, `package_beta09.py`
- **Scan evidence archive:** `build\gemini-scan-v1\` (`REPORT.md` and `proof-sheets\proof_1_recovery_and_fixes.png` reflect Beta 09; `crops\`, `leads.jsonl`, `coverage.json`, `kashida-report.json`, `alternates-report.json`, `candidates.jsonl`, and `proposed.fea` were generated in the Beta 08 scan step prior to the Beta 09 cleanup).

### Original Inputs (READ-ONLY — NEVER MODIFY)
- `sources\`, `build\word-beta-01..06\`, `build\corpus-mine-v1\`, `build\corpus-learn-v1\`
- `C:\Users\USERNAME\Desktop\Funun font working\` original folders (`All available PDFs\`, `Some more PDFs\`, `creating manual glyphs\`, `testing\`, `Recovery\`, `Funoon font.pdf`/`.cdr`/`.svg`)
- Reference Beta 07 input (by Gemini Neon): `C:\Users\USERNAME\Downloads\FunoonRecoveryBeta07-Regular.otf` (`845,860` bytes)
- Reference rules in Codex root: `AGENTS.md`, `PROJECT_DECISIONS.md`, `AUDIT.md`, `HANDOFF_GEMINI_SCAN.md`

---

## 2. Environment & Exact Python Command

Do **not** call bare `python` (hits Microsoft Store alias) or Python 3.14 (`py`, lacks `fontTools`), or `work\venv\Scripts\python.exe` directly (its WindowsApps base Python path is stale). Use the Codex runtime Python 3.12.14 paired with `work\venv\Lib\site-packages`:

```powershell
$env:PYTHONPATH = "C:\Users\USERNAME\Documents\Codex\2026-11-09\read-fununulqurannaskh-codex-handoff-md-and\work\venv\Lib\site-packages"
& "C:\Users\USERNAME\.cache\codex-runtimes\codex-primary-runtime\dependencies\python\python.exe" <script.py>
```

- Verified installed packages under that environment: `fontTools 4.68.0`, `uharfbuzz`, `freetype`, `pymupdf` (`fitz`), `Pillow`, `numpy`.
- Always set `sys.stdout.reconfigure(encoding='utf-8')` for Arabic output on Windows PowerShell.
- Scratch scripts, diagnostic renders, and intermediate build dirs used by `build_beta09_clean.py` live under:
  `C:\Users\USERNAME\.gemini\antigravity\brain\WORKSPACE_ID\scratch\`
  (`codex_ref\`, `FunoonRecoveryBeta06-Regular.ttf`, `FunoonRecoveryBeta07-Regular.otf`, `beta09_build\`, `scan_out\`, `scan_scripts\`).

---

## 3. Hard Rules & Project Constraints (Preserved in Beta 09)

1. **Preserve GIDs `0..1822`** strictly; do not renumber any glyph slot.
2. **Respect all `PROJECT_DECISIONS.md` rules:**
   - Exclude `U+0671` alif-wasla.
   - Alternate `ھ` (`U+06BE`) has **no generic medial form** (appears only in specific ligatures).
   - **Short kaf is default**; long kaf (`glyph01365`, `glyph01440`) is an optional swash (`ss02` / `swsh`) only.
   - Keep provenance distinct: `recovered_outline`, `recovered_pdf_ligature` / `recovered_swash` vs `reconstructed_contextual_alternate`. State visual readings (`370` = `ـشئ (ينشئ)`, `1455` = `ـغما (الغمام)`) as unconfirmed visual readings.
   - Do **not** describe the font as complete (`29` wide empty `hmtx` slots remain empty).
3. **OTF + TTF metadata parity:** When saving `.otf` and `.ttf`, update `head.fontRevision` (`0.900` or next beta), `name` IDs `1, 2, 3, 4, 5, 6, 16, 17`, **and** `.otf` `CFF ` topDict (`cff.fontNames`, `FullName`, `FamilyName`) so PostScript/Word viewers don't display stale `Beta 07` strings.

---

## 4. Work Completed Up Through Beta 09

### A. PDF, Vector & CFF/CID Recovery
- Audited `72` indexed PDFs, `120` TTF programs, `3` previously skipped CFF/CID streams (`Silsilat-23.pdf`, `Silsilat-24.pdf`, `Silsilat-25.pdf`, 20 pages, 342 unique CFF GIDs), `22` rotated spans (`Silsilat--22.pdf` p.38, `Silsilat-26.pdf` p.59), `Silsilat-27.pdf` (44 raster-only pages), `Iqtebasaat 1432_Majlis 02-outlines.pdf` (3x pixel-matched to `Majlis 02.pdf`), `Funoon font.pdf` (`1,000` isolated vector clusters audited: `669` exact match, `64/70` hollow ligature bodies matched `>=0.85`, remainder verified as multi-glyph overlaps/notes/combos), `creating manual glyphs/` PDFs (`1780..1784` and `1801..1816`), and `testing/test 1,2,4.pdf`.
- **Recovered 2 missing CFF outlines** (scaled `×2.048` from `1000` UPEM to `2048` UPEM into both TTF `glyf` and OTF `CFF `) and mapped PUA codepoints:
  - `glyph00370` (`cid00370`, `Silsilat-24.pdf` p.28, `adv=2009`, `bounds=[39, -610, 2019, 963]`, PUA `U+E172`, visual reading `ـشئ (ينشئ)`).
  - `glyph01455` (`cid01455`, `Silsilat-23.pdf` p.37, `adv=1008`, `bounds=[84, -243, 1018, 1333]`, PUA `U+E5AF`, visual reading `ـغما (الغمام)`).

### B. Audit of Gemini Neon Beta 07 (`Lookups 1467–1473`)
Beta 07 had dropped corpus word agreement to `77.3647%` (`146,907 / 189,889`) vs Beta 06 `78.3215%` (`148,724 / 189,889`) due to:
- `L1467`/`L1468`: unconditional `226 -> 1630` prepended before `B04Manual`/`B06Corpus` (broke `2,785` valid `glyph00226` contexts, multi-tatweel runs, and `محــمد`).
- `L1470`: `1075 -> 1053` (chopped final `ي` on `49` `كھي` words such as `اكھي`, `راكھي`).
- `L1469` unconditional `170 + 129 -> 1435` (`17/267 = 6.4%` precision; `B06Corpus` already handles `فرما -> 1435`).
All three regressions were excluded; safe verified rules from Beta 07 (`1680`, `901`, `1527`, `1721`, `1511`, `687`, `763`, `1611`, `469`, `1727`, `1733`, `621`, `318`, `1209`, contextual `790`) were kept alongside recovered skipped-bucket ligatures/alternates.

### C. Beta 09 Bug Fixes & Regression Repairs (from User Visual Feedback)
After the initial Beta 08/09 package, user visual review identified three broken ligatures plus partial fixes / regressions:
1. **`سبحان` (`G1710`, User Issue #1):** `138 + 70 + 108 -> 1710` injected **kashida step 1 (`ســـبح`)** on default `سبحان`. Removed from default `rlig`; `1710` now fires **only** on explicit tatweel (`138 + 226 + 70 + 108 -> 1710`), restoring Beta 07 `[103, 1, 108, 70, 138]`.
2. **`كه` (`G536`, User Issue #2):** `178 + 197 -> 536` forced medial `كـهـ` (`536`) onto final `كه` (`197`). Removed; reverted cleanly to Beta 07 `[197, 178]` (also fixing `مملوكه`, `تركه`).
3. **`بچ` (`G760`, User Issue #3):** `33 + beta.tcheh.fina -> 760` forced medial `بـچـ` (`760` from `بچھ`) onto final `بچ`. Removed; final `بچ` reverted to Beta 07 `[1778, 33]` while `بچھ` retains `[201, 760]`.
4. **Twin regressions & partial fixes resolved:**
   - Removed `111 + 197 -> 523` (medial `جـهـ` breaking `وجه`, `جه`, `تاجه`, `بوجه`) and `190 + 197 -> 539` (medial `مـهـ` breaking `47` tokens across `30` words: `مقامه`, `سلامه`, `وكرمه`, `وتمامه`, `مه`).
   - Removed unconditional `187 + 651 -> 945` from default `rlig` (`945` contains a double-stem `للـهم` / swash form that turned `اللهم` into 3 stems `الللهم` and `فلهم`/`كلهم` into `فللهم`/`كللهم`); `944 -> 945` remains only under `ss02` / `swsh` (flagged for swash review below).
   - Removed `601 + 1 -> 1446` (broke `116` tokens of `ايمان`/`ايمانية`/`الإيمان`), `39 + 129 -> 413` (broke `56` tokens across `45` words: `سائر`/`شعائر`/`جائر`/`بشائر`), `190 + 201 -> 1434` (forced cramped medial `مھـ` onto final `ذمھ`), and guarded `40 + 98 -> 441` after `د/ذ` (`122`/`124`) inside `B08RecoveredCtxLigs` (preserving compact `دين` `[122, 40, 98]` while keeping standalone `ين -> 441`).
   - **Fixed `صحيفه` partial fix:** `B06Corpus01` (`sub glyph00146' lookup B06n167 glyph00108' glyph00077;`) was still firing `790` (final `صـح`) before `B08RecoveredCtxLigs`. Inserted `ignore sub glyph00146' glyph00108' glyph00077 glyph00171;` immediately above that rule in `B06Corpus01` so `صحيفه` now shapes continuously (`[197, 171, 77, 108, 146]`) while `صح`, `صحة`, `أصحاب`, and `صحيح` retain `790`.
   - **Multi-component `GDEF` & `GPOS` ligature anchors:** Existing `B06MarkLig` ligatures (`318, 403, 414, 441, 469, 472, 485, 541, 544, 549, 610, 616, 618, 625, 760, 790, 835, 1527`) plus newly recovered/swash ligatures (`370, 450, 508, 621, 687, 763, 817, 901, 909, 915, 944, 945, 953..985, 967, 994, 1025, 1053, 1054, 1081, 1209, 1223..1227, 1363, 1454, 1455, 1511, 1571, 1611, 1644..1666, 1680, 1717..1722, 1727, 1733, 1736..1764`) are assigned **`GDEF` class 2 (`ligature`)** with RTL `ligComponent` `@MC_*` / `@MK_*` anchors (including custom anchors for `508` 4c `لحمد`, `994` 3c `محم`, `1363` 4c `محــمد`, `1454/1455` `عما/غما`, `370` `شئ`, `1611` `حكم`, `1727` `عظم`, `541` `له`, `544` `لة`, `485` `ته`, `469/472` `صر`, `1571` `فلله`). Verified clean vowel separation on `الْحَمْدُ` (`508`) and `مُحَمَّدٍ` (`994`).

### D. Current OpenType Counts & Verified Benchmarks (`Beta 09`)
- **Rule counts (`build-report.json`):** `2` `recovered_outline`, `41` `recovered_pdf_ligature` (`B08RecoveredLigs`), `2` contextual ligature guards (`B08RecoveredCtxLigs`), `12` `reconstructed_contextual_alternate` (`B08RecoveredCtxAlts`), `20` `recovered_swash_ligature` (`B08SS02Ligs`), `51` `recovered_swash` (`B08SS02`).
- **Corpus Agreement (`189,889` words):**
  - Beta 06 TTF: `148,724 / 189,889` (`78.3215%`, `notdef_words=29`)
  - Beta 07 OTF: `146,907 / 189,889` (`77.3647%`, `notdef_words=29`)
  - **Beta 09 OTF & TTF:** **`159,122 / 189,889` (`83.7974%`, `notdef_words=29`)**
  - Remaining exact diffs vs Beta 06 `T`: `66` types (`178` tokens) — all remaining top diffs are intentional ligature upgrades (`اے->1680`, `پنجتن->1721`, `ين->441`, `ير->414`, `بيجا->1722`, `عظمة->1727`, `پچاسما->763`).
- **`test04-cases.json`:** `0` regressions on the `16` `changed=true` cases (`[]`), plus `26` additional ligature upgrades (`subhan` preserved without kashida).
- **FreeType / Metadata:** Both `.otf` and `.ttf` report `('Funoon Recovery Beta 09', 'Regular')`, `head.fontRevision = 0.900`, `48pt` bitmaps `370: 23x38`, `1455: 23x38`.

---

## 5. Pending Next Phase & Known Leads to Check Next

1. **Swash (`ss02` / `swsh`) Issues (Top Immediate Priority):**
   The user noted *"There are more issues with the swashes, just not correct these first"* (i.e., fix the three default-shaping items before moving on to swashes). Once the user provides swash screenshots/feedback, audit `B08SS02Ligs` (`20` rules) and `B08SS02` (`51` rules) in `gemini_scan\build_beta09_clean.py` (lines 343–427):
   - **Watch `glyph00944 -> glyph00945`:** Visual zoom (`scan_out\zoom_944_945.png`) showed `glyph00945` (`adv=1559`) has **two stems (`للهم` / extra stem)** compared to `glyph00944` (`adv=1108`, `لهم`). Verify whether `945` should be `للهم` (`ss02` ligature) or removed from `944 -> 945`.
   - **Check extended stems (`70->1396`, `71->1399`, `77->1393`, `78->1402`) under `ss02`:** In `proof_2_ss02_swashes.png`, words where `70/71/77/78` already formed earlier `B06Corpus` ligatures (`منر بيت` -> `[91, 87, 33, 1787, 420, 190]`) bypass `B08SS02`'s single-glyph rule (`77->1393`), whereas unligated medial teeth trigger it; also check joining behavior and `GPOS` anchors across `B08SS02`.
   - **Check `B08SS02Ligs` ordering & feature precedence:** `B08SS02Ligs` runs *after* `rlig` / `B06Corpus`, so sequences already ligated in `rlig` (e.g., `618` `عم`, `370`, `549`, etc.) or `170+204->1571` (`فلله`, look if `ف` + `لله` is already `170+204` or `170+187+541`) should be tested against real Arabic words with harakat under `ss02=1` and `swsh=1`.
2. **Remaining Unrecovered Slots & External Leads (`leads.jsonl`):**
   - `29` empty wide `hmtx` slots (`1638, 1645, 1649, 1651, 1652, 1654..1663, 1696, 1745, 1755..1757, 1765..1773`) had no outlines in any workspace PDF.
   - Three PDFs in `C:\Users\USERNAME\Downloads` (`1437 missing pages.pdf`, `1438_Fuyuzaat Yamaniyah Taiyyeba.pdf`, `1437 Jameah Samarat al Ulum.pdf`) were outside the workspace scope and were not scanned.
   - `build\gemini-scan-v1\proposed.fea` / `candidates.jsonl` / `coverage.json` still reflect the pre-cleanup Beta 08 scan snapshot and should be regenerated if a final archive sync is requested after the `ss02` fixes land.
