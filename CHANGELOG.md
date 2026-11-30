# Changelog

Newest first.

## 2026-11-29 · SEIHouse Noto — Promoted to current release, SemiBold (600), CFF autohinting & 13–15 px screen check

- **Promoted `Balanced · Redraw 02` (`0.014`, `status: "current"`)** as the active SEIHouse Noto Latin release across `noto/DESIGN.md`, `index.html`, `noto/studies/redraw/`, and `site/versions.json`, while keeping historical Warmth studies (`A`, `B`, `C`, and `Refinement 01`) preserved byte-for-byte.
- **SemiBold (`600`) across upright, italic, and Night grade**: Added `SEIHouseNoto-SemiBold`, `SEIHouseNoto-SemiBoldItalic`, `SEIHouseNoto-SemiBoldNight`, and `SEIHouseNoto-SemiBoldItalicNight` (`weight = 1.32`, matching Google Noto Sans 600's geometric step between Medium and Bold) for buttons, cards, and subheadings, expanding SEIHouse Noto to 18 faces across Font Lab, Version Compare, Elemental Title Lab, and the SEA/SEN App Stress Test.
- **PostScript winding & CFF screen autohinting**: Normalized all contour winding directions to PostScript convention (fixing 36 round/oval glyphs including `o`, `O`, `0` and accented forms so CFF stem hinting sees true inner counters), added family `StemSnapV` / `StemSnapH` arrays alongside `BlueValues` / `OtherBlues` and `StdVW` / `StdHW`, and autohinted all 18 faces with Adobe `otfautohint`.
- **13–15 px rendering verification**: Verified at 13, 14, and 15 px in FreeType, native Windows WPF, and Windows Chrome & Edge DirectWrite (1× 96 DPI and 2× 192 DPI, Day and Night) for even stem density, suppressed `o/e` overshoots flush with `n/x`, open counters down to 13 px Bold, and zero Day/Night reflow ([13–15 px proof](noto/studies/redraw/proofs/redraw-hinting-small.png)).

## 2026-11-27 · SEIHouse Noto Redraw 02 — Word spacing

- Version 0.012 tightens four lowercase pairs across the family. In Regular, `re` and `ow` each close by 16 font units, `ll` by 8, and `ry` by 6.
- [Compare the 16 px paragraphs and enlarged words](noto/studies/redraw/proofs/redraw-word-spacing.png).

## 2026-11-23 · SEIHouse Noto Redraw 02 — Refine lowercase g, e, and a
- **Lowercase `e`**: Extended and calmed the bottom stroke so its lower-right terminal reaches cleanly under the right side of the eye (`ew - 15` instead of stopping 62 units short), and moved `ę`'s ogonek attachment along the lengthened tail.
- **Lowercase `a`**: Removed the upward hump and mid-span pinch on the lower bowl's top curve so the waist flows smoothly downward from the stem into a baseline-overshooting belly (`-11` units at every weight), paired with a cleaner angled upper-left arch terminal.
- **Lowercase `g`**: Redrew the two-storey `g` with a fuller upper bowl, calm level ear, tucked left neck, baseline-aligned bridge, and open descender loop below the baseline so it no longer reads as a stacked figure-8.
- **Rebuild & verification**: Rebuilt all 14 SEIHouse Noto faces (four weights, true italics, and zero-reflow Night optical grades), refreshed Redraw 02 proofs and `site/versions.json`, and added anatomy regression gates in `tests/test_noto_redraw.py`.

## 2026-11-23 · SEIHouse Noto Redraw 02 — Rhythm pass for letter spacing
- **Why**: the spacing between letters felt less consistent than Google Noto Sans. Every letter pair at every weight was measured as the area of white between the letters (the way the eye reads a gap), against Noto Sans at the same weight.
- **Cause**: letters with one protruding part (t's crossbar, l's hook, the points of v w y and A V X Y Z) had been spaced from that tip, so their bodies floated loose (*twenty*, *villas*, *with*). Open-sided capitals E L P R Q sat slightly tight.
- **Fix**: a `RHYTHM` sidebearing table in `letters.py` (t, v, w, y, l, z, c, A, V, X, Y, Z, G, K, F, E, L, P, R, Q). t and y fade toward Bold, whose heavier stroke already fills their open side.
- **Result**: average prose gap difference from Noto Sans 7.1% → 4.7% (Regular); Light 7.0 → 5.1, Medium 6.0 → 4.1, Bold 5.5 → 4.8. All 14 fonts rebuilt; Night keeps Day widths and kerning (zero reflow). Proof: `noto/studies/redraw/proofs/redraw-rhythm.png`. Next measured candidates: `ry`/`re`, `ow`, `ll`, Bold capitals `N S W Z`.

## 2026-11-16 · SEIHouse Noto Redraw 02 — Skim pass for l and a
- **Why**: skimming felt snaggy on "random little letters". A skim test (7,500 characters of chapter prose at 16 px, blurred like peripheral vision, measured letter by letter against Google Noto Sans and SEIHouse Sans) showed the overall grey was already even; two frequent letters were the catches.
- **l**: the hooked foot is kept, tucked closer to the stem (it reaches 124 units from the stem instead of 162 at Regular). The old hook left a light hole after every l (+1.0% vs line; now +2.6%, the same as Google Noto Sans).
- **a**: the bowl's top stroke now meets the stem at 70% weight. It was a dark knot that also clotted every join with a (+6.9%, now +3.5%; Noto Sans +2.5%).
- **Night grade**: the hook is measured from the Day stem, and Night glyphs are now centred in their Day width by whole units, so a slanted Night stem rounds exactly like its Day stem (widths unchanged; Day/Night still never reflows).
- **Result**: texture unevenness 0.112 → 0.110, equal to Google Noto Sans. All 14 fonts rebuilt; italics reuse the new l. Before/after proof: `noto/studies/redraw/proofs/redraw-skim.png`. Next measured candidates: the `g` and slightly wide `o e c`.

## 2026-11-16 · SEIHouse Noto Redraw 02 — Complete combining-mark support & OpenType polish
- **Combining-mark repertoire & OpenType layout (`0.011`, `363` characters / `367` glyphs)**: Added all 19 zero-advance Latin combining marks (`U+0300–U+0304`, `U+0306–U+030C`, `U+0312` turned comma above, `U+031B` horn, `U+0323` dot below, `U+0326–U+0328`, `U+0331` macron below), dotted circle (`◌` `U+25CC`), and unencoded `u012F.dotless` across all 14 faces (`noto/studies/redraw/`).
- **`ccmp`, `locl`, `mark`, `mkmk`, `GDEF` & zero-reflow Night parity**: Compiled canonical precomposition (including `g` + `U+0312` → `ģ`), `Dotless` substitution (`i`, `j`, `į`), Romanian/Moldovan `locl` for both precomposed and decomposed `Ş ş Ţ ț`, ghost-centered sheared `mark` anchors, independent above/below `mkmk` stacking, and `IgnoreMarks` pair kerning. Night faces reuse their Day `GDEF`/`GSUB`/`GPOS` tables byte-for-byte.
- **Minor outline & metadata fixes**: Separated fused caron/apostrophe contours on `Š` (`Medium`/`Bold`), `Č` (`Bold`), and `ť` (all styles); lifted `breve` by `+10` units for Bold capital clearance; and added `STAT` (`wght`, `GRAD`, `ital`), `CFF` `StdVW`/`StdHW`, `fsType=0`, `OS/2` `REGULAR` flag alignment, recalculated Unicode/code-page bits, and `usWinAscent=1180`/`usWinDescent=420` stack headroom while keeping line spacing untouched. Added `noto/studies/redraw/proofs/redraw-marks.png` and `CombiningMarkTests` in `tests/test_noto_redraw.py`.

## 2026-11-15 · App stress test: SEA and SEN screens
- **New page `site/app-stress/`** (linked from the SEIHouse Noto card on the homepage): real app screens set with all four SEIHouse type roles at once. The Title Engine (Living Titles on the Display cuts) sets album, novel and world titles; Elemental Title sets artist, author, reader and character names; SEIHouse Noto sets everything else; SEIHouse Sans sets chapters, lyrics and synopses; a clearly labelled stand-in marks the future editorial serif.
- **Two views**: SEA (album, now playing with lyrics, artist page, search and library) and SEN (novel page, a chapter with comments, the novel's world guide, profile and settings).
- **SEIHouse Noto close-up** under each view: size ladder (10–18 px), labels and buttons, numbers in their real jobs, names in many scripts with live highlighting of characters Noto does not draw yet, line-sharing between the faces, and truncation.
- **Controls**: Day/Night (Night grades for Noto and Sans), text size, phone width, title cut and motion, name element, rarity and base face, an *Everywhere face* comparison against Google Noto Sans and the system UI font, and *Font labels*: coloured tags such as `Noto · Night`, `Sans`, `Title · Soft` or `Elemental · frost on Noto` on each run of text (optionally with outlines), plus a hover/tap inspector naming the exact face, weight and size. The homepage's SEIHouse Noto card has an **Open App Stress Test** button. Built by `site/build_app_stress.mjs`; the site build and production test now cover it.

## 2026-11-15 · SEIHouse Noto Redraw 02 — Reading-size polish for a, e, g, s
- **Lowercase `g` neck & loop**: Replaced the wide, flat-topped open lower loop in `noto/studies/redraw/letters.py` with a compact curved neck and a smooth rounded closed lower loop seated under the upper bowl (`rsb = 18` in Regular), removing the horizontal shelf and ceiling ridge and centering `g` diacritics (`mid - 20`).
- **Paragraph texture across `a, e, g, s` (14–18 px)**: Tuned `e` width and Bold eye height, lightened `a`'s upper bowl arch, and calmed `s`'s diagonal mid-spine across Regular, Bold, Light, Medium, Italics, and Night grades; rebuilt all 14 fonts (with optical kerning active), proofs, and `site/versions.json` with new regression checks in `tests/test_noto_redraw.py`.

## 2026-11-15 · SEIHouse Noto Redraw 02 — Optical spacing pass
- **Eye-reviewed polish on top of the automatic kerning** (`noto/studies/redraw/optical.py`): real words (`To`, `Te`, `Wa`, `Yo`, italic `ff`, `fi`, `gj`) were read in sentences across all four weights, upright and italic. Three rules came out of it: W with lowercase follows at least ¾ of V's kern (italic `Wa` −14 → −25); the f terminal gets about one stem of air above the x-height before a dot, accent, ascender or quote (italic `fi` 0 → +14, Bold `fi` 0 → +21, `ff` unchanged); and tucked descenders between letters only need a 12-unit clearance and never loosen the rhythm (`gj` +37 → +23).
- **Scope**: `T` and `Y` pairs were reviewed and left as they were; punctuation is untouched; about 70–190 pairs change per weight, and every pair still keeps clear ink. Outlines and advance widths are unchanged, and Night fonts still reuse their Day `GPOS`, so Day/Night switching still never reflows. Before/after proof: `noto/studies/redraw/proofs/redraw-optical.png`. `tests/test_noto_redraw.py` adds optical-pass gates.

## 2026-11-15 · SEIHouse Noto Redraw 02 — Zero-reflow Night optical grade
- **Light, Regular, and Medium Night fonts (`Light Night`, `Regular Night`, `Medium Night`, `Light Italic Night`, `Italic Night`, `Medium Italic Night`)**: Added `NIGHT_GRADE = -4` in `noto/studies/redraw/letters.py`, thinning upright stems by 4.00 units (and italic stems proportionately) so white text on dark backgrounds resists halation without altering character widths or `GPOS` kerning.
- **Zero-reflow comparison & archive**: Switching between Day and Night in `noto/studies/redraw/index.html` and the `SEIHouse Noto` track of `site/versions/` swaps `NotoRedraw` for `NotoRedrawNight` across all three reading weights without reflowing a single line, while leaving all eight existing Day and Italic font files byte-for-byte unchanged.

- **SEIHouse Noto Redraw 02: true italics at all four weights (2026-11-14)**
  Added Light Italic, Italic, Medium Italic and Bold Italic to the Redraw 02 candidate, so
  novel dialogue, inner thoughts and UI emphasis no longer fall back to the browser's faked
  slant. The italic lowercase is drawn, not tilted: single-storey a; exit strokes on n, m, h,
  u, i, a and d; lower-branching arches; and a descending f, while the two-storey g, hooked l
  and curved y keep the SEIHouse voice. Outlines lean 10°, are 4% narrower and drawn with
  heavier stems so colour matches the upright. Spacing rhythm ignores exit strokes ("ghost"
  shapes) while collision clearance still uses real ink. Fonts carry correct italic flags,
  angle, caret slope and RIBBI/typographic names. The comparison page gains an Italic toggle
  and a dialogue specimen beside the browser's faux slant; the version archive can now
  compare Noto in italic. All 343 characters are present in every italic; the upright fonts
  are byte-for-byte unchanged. `tests/test_noto_redraw.py` adds five italic gates. See
  [the study notes](noto/studies/redraw/README.md#true-italics).

- **SEIHouse Noto Redraw 02, a candidate reimagining (2026-11-12)**
  Added `noto/studies/redraw/`: a new drawing engine (`pen.py`) with direction-based stroke
  modulation, tapered joins and one family-wide corner softness; every letter redrawn on it
  (`letters.py`); outline-based automatic kerning (`spacing.py`); and Light, Regular, Medium and
  Bold fonts with 314 characters (keyboard symbols, Latin-1 and Latin Extended-A). Balanced's
  softness, full curves, two-storey a/g, hooked l and distinct I/l/1 are kept. The new
  [comparison page](noto/studies/redraw/index.html) shows it beside the unchanged Refinement 01
  and is now the homepage's Noto workspace; the version archive lists it with all four weights.
  It is a candidate for owner review, not a release: Balanced stays the approved direction and
  all earlier study fonts are byte-for-byte unchanged. `tests/test_noto_redraw.py` gates
  outlines, counters, heights, weights, shaping, kerning clearance and delivery; the test job
  now installs `numpy`. See [the study notes](noto/studies/redraw/README.md).

- **Monochrome studio symbol refinement, Sans 0.43 & Living Titles 0.1.4 (2026-11-12)**
  Redrew and tuned all 44 monochrome brand, cultivation, web-novel, player, and music
  symbols (`★ ☯ ⚡ ☀ ☾ ☽ ⚔ ✦ ☆ ◆ ◇ ▲ ▼ ▶ ◀ ♥ ♡ ♪ © ® ™ Ⓢ ♩ ♫ ♬ ♭ ♮ ♯ ⏸ ⏹ ⏺ ⏭ ⏮ 🎧 💻 📖 🔖 🔍 🔔 ⚙ ⌂ 🎤 💿 🔊`,
  together with their `U+E000–U+E00F` in-app PUA mirrors) in `engine.js` and added cubic
  Bezier contour support (`'C'`) for `data-fill="1"` shapes in `font_builder.py` so every
  symbol renders cleanly at both 16px reading sizes (Day & Night, Light through Bold) and
  400px Display hero sizes (`Soft`, `Edge`, `Ink`, `Wide`, plus `Nib`). Replaced `Ⓢ` with
  a true non-squished circle (`iconSpace` aspect compensation across wide/narrow cuts)
  housing the smooth `0.40` `S` curve, and rebuilt `☯`, `⚡`, `⚔`, `☆`, `♡`, `🎧`, `🎤`,
  `💿`, `🔊`, `🔔`, `⚙`, and the remaining 32 symbols with clean cubic geometry, optical
  counter clearance, and zero self-intersections. Archived `old/0.42/` and
  `old/display/0.1-pre-symbols/`, rebuilt all 16 Reader faces + 112 subsets, 4 Display
  cuts + 24 subsets, Labs, motion certificates, and `@seihouse/living-titles` `0.1.4`.
  Preserved 100% of letter, digit, punctuation, and alternate outlines, advance widths
  (`hmtx[0]`), kerning (`GPOS`), and layout tables (`GSUB`, `GDEF`). See
  [symbol proofs and scope notes](docs/SYMBOLS-0.43.md).

- **Elemental Title (`@seihouse/elemental-title` 0.1.0) & Elemental Title Lab moved into Font Lab (2026-11-12)**
  Brought the animated `ElementalTitle` lettering engine into `seihouse-font-lab` as its dedicated
  home alongside `@seihouse/living-titles`, separating it from `SENSEIDUKES/UI`. Added the standalone,
  zero-dependency private package `packages/elemental-title/` (`@seihouse/elemental-title` `0.1.0`,
  React 18/19 peer-compatible, preserving `"use client"` for Next.js App Router, shipping
  `packages/elemental-title/releases/seihouse-elemental-title-0.1.0.tgz` + `release.json`),
  including the SVG choreography engine (Lightning, Water, provisional Poison, plus Fire, Frost,
  Celestial, and Void CSS accents), the page-wide motion budget coordinator, and official Familiar
  Signatures (`quill/stormwrit` and `quill/true-north`, documented in `docs/FAMILIAR-SIGNATURES.md`).
  Built the standalone 6-tab **Elemental Title Lab** (`display/elemental/index.html`) with live
  SEIHouse typeface switching (`Display Edge`, `Soft`, `Ink`, `Wide`, `SEIHouse Sans 0.42`, and
  `SEIHouse Noto`), wired it into **Section 02: The Title Engine** on `index.html`, and added
  automated engine/package unit tests (`tests/elemental-title.test.mjs`, `tests/elemental-package.test.mjs`),
  Playwright consumer verification (`display/verify_elemental_package.mjs`), and CI gating (`elemental-package`
  in `.github/workflows/distribution.yml`). `@seihouse/seireader` and `@seihouse/living-titles` remain unchanged.

- **Two-studio homepage redesign & complete interactive version archive (2026-11-12)**
  Reimagined `index.html` into two clear studio sections—**01 / Regular & Reading Fonts**
  (**SEIHouse Sans 0.42** with live weight/italic/size/Night-grade specimen, inline Quick Compare,
  and Reader workspaces, plus **SEIHouse Noto `Balanced · Refinement 01`** companion card) and
  **02 / The Title Engine** (**SEIHouse Display 0.1** & **Living Titles 0.1.3** with interactive
  Soft/Edge/Ink/Wide cut switcher and Display workspaces). Recovered all missing historical web
  font releases from git history into `old/` (`0.25`, `0.26`, `0.35`, `0.36`, `0.39`, `0.40`, `0.41`
  with `SHA256.json` manifests, plus six Display `0.1` milestones under `old/display/`), leaving
  existing `0.27`–`0.34` verification baselines and runtime app packages (`@seihouse/seireader`,
  `@seihouse/living-titles`) untouched. Added `site/versions/index.html` for side-by-side, stacked,
  and quick-flip comparison across all 17 Sans versions (`0.6` → `0.42`), 7 Display passes, and
  4 Noto studies, plus `archive_version.py` and build-time `site/version_inventory.mjs` gates so
  homepage version badges never drift behind `phase4.json`.

- **Light and Medium Night-mode grades, Sans 0.42 (2026-11-12)** Added Night-mode
  optical grades for Light (300) and Medium (500), upright and real italic
  (`SEIReader-LightNight`, `-LightItalicNight`, `-MediumNight`, `-MediumItalicNight`),
  beside the existing Regular pair. Each uses the same `NIGHT_GRADE = -4`: reading
  strokes go from `74` to `70` in Light and `97` to `93` in Medium, as Regular goes
  from `85` to `81`. Every Night face keeps its Day face's exact advance widths
  (`hmtx`) and kerning, so line breaks never reflow when a reader toggles Day and
  Night at any of the three weights. The `"SEIHouse Sans Night"` / `"SEIReader Night"` CSS family
  now holds weights 300, 400 and 500, so `--seihouse-sans-regular-family` /
  `--seireader-regular-family` grades all three body weights in dark themes; SemiBold
  and Bold keep the Day family. Added full `.otf`/`.woff2` faces and 28 Unicode-range
  subsets (16 full faces and 112 subsets in total) and wired the grades into the
  comparison preview, three-chapter reading test and homepage specimen. All 108
  existing `0.41` deliveries keep identical outlines, hints, metrics and layout; only
  their version stamp changes. Shipped Sans `0.42.0`.

- **CLDR 48 rare Latin accents, African/Celtic/European letters, and Sans 0.41 (2026-11-11)**
  Added 54 encoded characters (`Ə/ə, Ɑ/ɑ, ẞ, Ɛ/ɛ, Ɔ/ɔ, Ɲ/ɲ, Ɖ/ɖ, Ƒ/ƒ, Ɣ/ɣ, Ʋ/ʋ` with
  real italic `ɑ`/`ɲ`, zero-width combining macron below `U+0331`, and 34 Welsh,
  Irish/Scottish Gaelic, Asturian, Yoruba, Walloon, and Lingala precomposed accents),
  contextual Lithuanian `dotlessiogonek` under above marks (`UseMarkFilteringSet @TOP`),
  and Makhuwa (`MAK` / `vmw`) local `TT` capital kerning. Certified 34 newly unlocked
  CLDR 48 Latin locales (`lt, ga, gd, cy, gl, ast, nds, wa, az, yo, ak, ee, bm, ln, vmw,
  kaj` plus 18 additional African and Americas locales), expanding `languages.json` to
  148 pinned CLDR 48 locales and 161 verified languages total. Preserved 100% of `0.40`
  glyph outlines, advances, vertical metrics, `PROSE` shaping, and Day/Night parity;
  rebuilt all 12 Reader styles, 4 Display cuts, Labs, and shipped Sans `0.41.0` /
  Living Titles `0.1.3`.

- **Expanded CLDR 48 Latin language certification (2026-11-11)** Added 93 ready
  Unicode CLDR 48 Latin-script locale inventories (with pinned source URLs,
  SHA-256 hashes, verbatim `main`/`auxiliary`/`index` exemplars, and native
  samples) to `languages.json`, bringing verified coverage to 114 pinned CLDR
  locales and 127 languages total alongside the 13 established Western/Northern
  European languages. Newly certified markets include Indonesian (`id`), Malay
  (`ms`), Filipino (`fil`), Swahili (`sw`), Nigerian Pidgin (`pcm`), Afrikaans
  (`af`), Zulu (`zu`), Xhosa (`xh`), Somali (`so`), Oromo (`om`), Fula (`ff`),
  Malagasy (`mg`), Estonian (`et`), Latvian (`lv`), Albanian (`sq`), Bosnian
  (`bs`), Maltese (`mt`), Luxembourgish (`lb`), Basque (`eu`), Faroese (`fo`),
  Romansh (`rm`), Kalaallisut (`kl`), and 71 additional ready European and
  African Latin inventories. Updated `verify_phase4.py` to test Latin locales
  using `U+1EA0–1EF9` letters (`pcm`, `mg`, `kl`) against the `vietnamese` web
  subset and other Latin locales against both `latin-ext-2` and `vietnamese`
  subsets matching CSS `unicode-range` order, and regenerated `lab/index.html`
  and `lab/comparison.html`. All font binaries remain byte-identical to `0.40`.

- **Reader curve refinement 0.40 (2026-11-11)** Reuse the smooth `b/d/p/q` bowl
  for `g`, and soften capital `S` and `?` with continuous curves. Preserve all
  Reader advances, positioning tables, line metrics, and unrelated outlines in
  every weight, italic and Night face. Rebuild the shared Display cuts and ship
  Sans 0.40.0 / Living Titles 0.1.2. See [proofs and preservation](docs/READING-CURVES-0.40.md).

- **Reader Night-mode optical grade (2026-10-25)** Added a Night-mode optical
  grade at `81` source stroke units (`NIGHT_GRADE = -4` from Regular `85`) for
  upright (`SEIReader-RegularNight`) and real italic (`SEIReader-ItalicNight`)
  to counter light-on-dark irradiation at 15–20px while preserving 100% identical
  nominal `85` advance widths (`hmtx`), tracking, and kerning (`GPOS`) so line
  breaks never reflow when toggling Day and Night. Added full `.otf`/`.woff2`
  faces, all 14 Unicode-range `.woff2` subsets, `GRAD = -4` in `STAT`, and CSS
  custom properties (`--seihouse-sans-regular-family`, `--seireader-regular-family`,
  `--seihouse-sans-grade`, `--seireader-grade`) in `fonts.css`, `fonts-full.css`,
  and `fonts-sans.css`. Wired the Night grade across the Reader Lab, comparison
  preview, three-chapter reading test, and workshop homepage specimen. All ten
  standard Day styles remain byte-identical to `0.39`.

- **Size density check (2026-10-24)** Added `verify_size_density.py` and the
  report-only **Size density** workflow, which measure whether the app's reading
  sizes (15/17.2/18.5/20/22px) look evenly weighted on Windows (Chromium and Edge,
  ClearType and grayscale, 100–200%), macOS WebKit and Linux Chromium. The 0.35
  proof's 17 → 20px Regular jump does not reproduce with the 0.39 fonts in any
  of them (largest step 7.8%); see `docs/SIZE-DENSITY-0.39.md`. The reading test
  gains an **App size steps** check for phones. Font files are unchanged.

- **Display Lab: layout, flat nib, local builds and per-cut motion approval
  (2026-10-10)** The Lab is reorganized around picking a cut and moving Shape,
  Pen and Spacing; letter designs, artist/tracks, export, the full character
  chart and the Living title fold away, and phones keep a pinned title preview.
  Every section is tagged as the static font file, a live drawing or the animated
  player, and a new **Built font file** panel shows the real font file. New cut
  settings: **Flat nib** (`pen`), an exact broad-nib sweep in the Lab, builder and
  motion engine; **True italic** (`italicForms`) using the Reader's italic d, f, h,
  i, m, n and u; **u with foot** (`uFoot`), **ascender** and **overshoot** in the
  Lab. `display/lab_server.py` adds local-only **Build font** (about 30 s per draft),
  **Make these the shipped …** (rebuilds just that cut) and **Review/Approve motion**.
  Motion certification is now per cut, so changing one cut no longer un-approves
  the others; any draft can preview motion with exports locked. Shipped cut
  settings, fonts and spacing are unchanged; the four cuts' motion was re-verified
  under the new engine. `@seihouse/living-titles` is 0.1.1 (same artwork for the
  four cuts; Development can stay on 0.1.0).

- **App install guide: Development's Reader (2026-10-10)** Replaced the
  2026-10-02 handoff plan in `docs/APP-INSTALL.md` with what Development
  shipped: both private tarballs vendored, the faces loaded from the shared host
  theme, the Library's font list, and Reader Settings → Text. Added
  what a release must keep stable and the steps for updating the fonts in
  Development after a release. Font files are unchanged; the guide ships in
  the Sans web ZIP and npm package, so their next build carries it.

- **Living Titles app package (2026-10-07)** Added private
  `@seihouse/living-titles@0.1.0` as an installable archive with provenance,
  zero mandatory runtime dependencies, shared certified vectors and compiled
  spacing, four Regular WOFF2 faces, TypeScript interfaces, a DOM player and
  optional React integration. The NovelExpanded mock consumes the packaged
  core/player. Added cancellation, fixed bounds, unique per-instance clips,
  safe signal handling, reduced-motion/lifecycle cleanup and packed-consumer
  tests/CI. Menu and Reader Chamber audio remain separate and unconnected.
  Existing Reader package scope, license grants and font bytes are preserved.

- **NovelExpanded title study (2026-10-07)** Added a responsive homepage mock
  in FONT-LAB with the four certified living cuts, editable wordmark/featured
  title, serif comparison, color/spacing/motion controls and SVG/study downloads.
  Uses cached shared-engine vectors and compiled spacing. Runs silently, with
  a separate caller-owned motion signal seam for future menu music; Reader
  Chamber audio is not connected. Included the mock in website delivery.

- **Display Engine Step 6 — Living Titles (2026-10-07)** Added local audio/BPM
  title authoring, restrained cut-specific motion, anchored compiled spacing,
  yielding/cancellable preparation and audio-clock playback. Preview and
  transparent, self-contained animated SVG/video downloads share one vector
  frame sequence. Added codec-probed MP4/H.264/AAC and WebM/VP9/VP8/Opus through
  a separate, locally bundled Mediabunny 1.61.3/esbuild 0.28.2 adapter with locked
  development dependencies and the MPL notice. Added source/fixture-bound
  motion certification, construction/counter/topology and real browser export
  gates, reduced-motion fallback, phone checks and per-cut animated proofs.
  Added exact-output terminal bounds rejection and a shared subpixel retry for
  failed fractional-weight Display Booleans, plus cleanup for debris introduced
  by final CFF control rounding. Ink uses a tighter reviewed
  motion envelope for its small ordinal counter. Saved cut JSON, font package
  contracts, Reader defaults and Regular-only builds stay preserved. See the
  [Step 6 scope, profiles and validation](docs/DISPLAY-LIVING-TITLES-STEP6.md).

- **Display Engine Step 5 — production pipeline (2026-10-06)** Added a batch
  builder that discovers every cut JSON and emits a hashed delivery manifest,
  full fonts, six subsets per face, web CSS, license files and native-font
  specimens. Added per-cut opt-in extra weights and Oblique from the same
  drawing settings, with separate spacing exports and complete style metadata;
  shipped defaults remain Regular-only. Generated album-cover, track-list,
  poster and alphabet pages for each cut in `site/display/`, with stylistic-set
  and capital-spacing controls. The website packages the declared inventory
  and rejects stale cut settings. CI now builds the collection and gates each
  finished face with shapes/topology, inherited features, spacing, subset and
  Reader license parity, then FontBakery OpenType/offline Universal. Successful
  runs upload `seihouse-display-fonts`; extra styles stay opt-in per cut.
  See the [pipeline, specimens and validation](docs/DISPLAY-PRODUCTION-STEP5.md).

- **Display fixes before Step 5 (2026-10-06)** Made plain W/w the default in
  every preset; crossed uppercase W stays optional in `ss04`. Rebuilt all cuts,
  spacing exports, Lab controls and native title proofs. Display now embeds
  exactly the Reader's ecosystem license, owner and URL records, with matching
  `fsType=0` and `SEIH` vendor metadata. Fixed phone overflow through bounded
  grid controls and proportional SVG word fitting, with an automated 360–430px
  gate. Added six web subsets per cut and `display/fonts.css`, reusing Reader
  subsetting and layout policy; Latin-basic is 17,264–22,416 bytes and must stay
  below 25,000. Added license, CSS, outline/metric and native shaping gates for
  all deliveries. All Reader files remain unchanged. See the [current proofs
  and verification](docs/DISPLAY-PRE-STEP5.md).

- **Display Engine Step 4 — letter alternates (2026-10-06)** Added opt-in
  alternate a/g, R, K/k, M/W, y, G, Q and open/closed 4/6/9 designs in the shared
  engine. Each cut JSON chooses its own defaults; eight named `ss01`–`ss08`
  features include the other designs, with accented, shared script and numeric
  derivatives. Added eleven persistent Lab controls and measured alternate pair
  classes using each cut's title/body policy. Final-font spacing exports cover
  every alternate and `cpsp` classification. Reader defaults, original cut
  advances and vertical metrics are preserved. Added native [letter/title
  proofs](docs/DISPLAY-ALTERNATES-STEP4.md), immutable preservation/topology
  fixtures and checked-in/fresh-build feature, shape and Lab width gates.

- **Display Engine Step 3 — title spacing (2026-10-06)** Added a separate
  capital-height title pass and geometry-based optical policies for Soft, Edge,
  Ink and Wide. Added additive `cpsp` capital spacing. The Lab now reads compiled
  GPOS classes and rounded advances from each finished OTF, including zero
  exceptions, extension lookups and canonical composition before fi/fl joins.
  Draft geometry/spacing edits visibly invalidate compiled spacing. Rebuilt all
  four cuts with only GPOS changed; outlines, hints, advances, cut settings and
  Reader delivery bytes remain preserved. Added eight before/after all-caps and
  mixed-case [title proof sheets](docs/DISPLAY-TITLE-SPACING-STEP3.md), regressions
  and Actions gates for checked-in and rebuilt Lab/font width parity. All 888
  width measurements pass; maximum difference is 0.0647% against the 0.5% limit.

- **Display counter repair (2026-10-06)** Fixed the nearly closed Soft `a`
  opening and related crowded counters through shared heavy-pen compensation.
  Vertical stems retain their selected weight; horizontal strokes reserve
  counter room based on x-height and terminal construction. Live Display SVG
  and OTF/WOFF2 exports share the calculation. Rebuilt all four cuts; Soft and
  Edge gain clearer counters, while Ink/Wide rebuild with identical normalized
  tables. Cut JSON, letter skeletons, advances and line metrics are preserved;
  all ninety Reader assets remain byte-identical. Expanded the all-glyph shape
  gate with raster counter/aperture checks, immutable pre-fix fixtures and an
  approved topology baseline that rejects completely filled or sealed interiors.
  Added [native 400px and homepage proofs](docs/DISPLAY-COUNTER-REPAIR.md).

- **Display Engine Step 2** Consolidated Reader and Display into the root
  `engine.js` and one `FontBuilderCore` used by both Python entry points.
  Removed the forked Display engine and rebuilt its Lab from the shared source.
  Display options are explicit settings for soft/cut corners, round/flat ends,
  round/sharp joins, rotated pens and oblique slant without italic form swaps;
  default Reader construction remains unchanged. Display inherits current
  overlap repair, Latin, Vietnamese, Cyrillic and Greek letters and combining marks, `mark`/`mkmk`/`ccmp`,
  `locl`, decimal spacing and `frac`/`tnum`/`sups`/`subs`. Cut settings and
  version 0.1 are retained; twenty old advances per cut adopt Reader 0.28's
  existing `a`/`e` width and `i` bearing refinements, with each delta documented
  and all current advances gated. Edge's Windows clipping ascent gains twenty
  font units to fit newly inherited Vietnamese tone stacks; typographic line
  spacing remains unchanged. Added frozen ten-style drawing exports and
  current Reader delivery fingerprints, with a gate that normalizes only build-time
  `head` timestamps and checksum bookkeeping. See the shared-engine notes for
  rebuild validation, expanded Display proofs and the Reader identity reason.
  The preservation gate covers Reader 0.39's ninety deliveries and the requested
  original 0.35 glyphs. Preserved the initial 0.36 consolidation's identity
  reports as historical evidence; current shape, shaping and health reports
  cover the full shared repertoire. Added complete 400px proofs and inherited
  script/language/numeric/mark behavior checks.
  All ninety shipped Reader files remain byte-identical to 0.39; all ninety
  regenerated files match normalized current tables and CFF outlines/hints,
  and the ten styles retain the original 0.35 glyph outlines/metrics. Each
  Display cut has 732 glyphs, passing with 0 flags across 2,928 outlines and
  5,856 OTF/WOFF2 renders. All four cuts pass FontBakery OpenType/offline
  Universal with 0 FAIL / 0 WARN; forty-eight final 400px sheets cover every
  glyph. All local regressions and current Reader distribution checks pass.

- **Display Engine Step 1** Repaired flat-cap construction for rotated/slanted
  oval pens, terminal attachments and coincident joins. Bounded sharp miters
  with clean bevel fallback; removed global cuts through angled terminals.
  Added curve-preserving outline cleanup after stroking and before CFF export,
  including fitting/rounding debris and self-overlap winding. Updated the live
  Lab's cap/join construction and rebuilt Soft, Edge, Ink and Wide OTF/WOFF2.
  Preserved all cut settings, letter skeletons, inventories, advances and line
  metrics; recalculated automatic pairs from the repaired ink profiles.
  Added the 400px all-glyph shape/delivery gate, construction regressions,
  Actions gate and complete before/after proof sheets. All 964 glyph outlines
  pass with 0 flags; each cut passes FontBakery OpenType/offline Universal with
  0 FAIL / 0 WARN. The Display cut version remains 0.1.

- **0.39 — Phase 4, step 3** Completed Vietnamese with 88 missing encoded
  letters, including Ơ/ơ/Ư/ư, all tones and circumflex/breve tone stacks.
  Composites reuse the existing vowel and mark drawings with lighter tones and
  fixed-gap attachment. Added stacked canonical composition and measured horn/
  tone clearance confined to new glyph pairs. Added the pinned Vietnamese
  alphabet/sample, Every character additions and a seventh web delivery
  (seventy subsets). Rebuilt all ten styles, with all Step 2 glyphs, settings,
  weights, advances and spacing preserved. Runtime packages retain their
  dependency-free allowlist; language and font health results are documented.

- **0.38 — Phase 4, step 2** Added 169 Cyrillic and monotonic Greek characters,
  including common Slavic alphabets, Russian cursive italic forms, stress marks,
  tonos/diaeresis stacks and canonical Greek punctuation. Identical skeletons
  reuse existing Latin drawings. New shapes receive automatic pair measurements
  and literal clearance exceptions, including zero overrides that cancel inherited
  tightening, without changing old pairs. Added seven
  pinned language inventories/samples, Every character additions and two new
  script deliveries (sixty subsets). All Step 1 glyphs and metrics are preserved;
  design settings remain unchanged. Polytonic Greek and historical Bulgarian
  yat/yus are outside the modern alphabet scope.

- **0.37 — Phase 4, step 1** Complete Latin Extended-A through additive ACC/MARK
  recipes and special barred, joined and tailed letters. Added Slovak, Croatian,
  Slovenian samples and a fourth `latin-ext-2` web delivery across ten styles.
  Existing carons and Turkish/Romanian forms are retained; new ogoneks receive
  separate punctuation clearance. Release metadata is separate from unchanged
  design settings. Added an independent Git-baseline preservation, canonical
  shaping, collision and subset audit. Existing glyphs, weights and spacing
  are preserved.

- **0.36** Renamed the current family to SEIHouse Sans and added the SEIHouse
  Sans Ecosystem License 1.0: broad ecosystem creative use and customization,
  authorized SEIHouse app/web distribution, and document embedding without fees
  or user-count limits. Unrelated app/product embedding and standalone font
  redistribution require permission. Added all requested name-table legal/owner
  fields and retained installable document embedding with vendor ID SEIH.
  Kept SEIReader filenames, npm identity, and legacy CSS working; added canonical
  Sans CSS and shipped the operative license in ZIP/npm/site deliveries.
  Rebuilt ten full styles and thirty subsets without changing drawings or spacing.

- **0.35 paragraph inspection** Inspected sentence endings, straight/curly
  apostrophes and narrow-letter runs in full paragraphs across all ten styles.
  Added the exact samples to the existing comparison and recorded measured
  geometry, shaping checks and Day/Night browser proofs. No demonstrated spacing
  defect was found; font bytes, spacing settings and the version remain unchanged.

- **0.35** Fixed missing ink at sharp joins in v/V/w/W and figures by resolving
  self-overlapping stroke outlines before CFF export and hinting. Applied the
  same repair to numeric alternates, accents and symbols through the shared
  builder. Drawing rules, weight controls, advances, kerning and OpenType layout
  remain unchanged. Preserved the ten 0.34 full web fonts for comparison and
  added an audit for rasterizer fill-rule agreement and design preservation.

- **Font Lab website** Added a real homepage with an actual-font specimen,
  Day/Night mode, Reader/Display workspaces, comparison/chapter links, and resource
  downloads. Added a dependency-free static build and Vercel configuration with an
  explicit public-file allowlist. Both Labs now save browser-local drafts and
  download portable JSON while retaining the original host database integration.
  Added Home links and website deployment/use documentation. Font drawings,
  settings, kerning and binaries are unchanged; the Reader npm package stays separate.

- **Display 0.1 import** Added the supplied SEIHouse Display Engine under `display/`:
  Soft, Edge, Ink, and Wide cut settings, source/build tools, live Lab, kerning maps,
  and each design's OTF/WOFF2 fonts. The 24 supplied files retain their design rules,
  settings, and font bytes; normalized one extra export-tail blank line and added
  explicit UTF-8 file I/O to both Python builders for Windows portability. Documented
  all engine/builder functions without changing executable drawing/build logic and
  rebuilt the Lab to include the engine comments.
  Added repository links and Windows UTF-8 build instructions; documented the original
  local Copy workflow and prototype limitations. SEIReader source/fonts/settings and
  its app distribution scope are unchanged. Corrected the app-install guide's
  Regular-plus-italic font-size count to 86,932 bytes.

- **0.34** Multilingual Phase 2: the first ten Latin language inventories. Added 94
  encoded letters for Polish, Czech, Hungarian, Romanian, Turkish, Hausa, Kurdish
  (Kurmanji, Latin), Māori, Igbo, and Uzbek (Latin), including CLDR main/auxiliary/index
  exemplars and both cases. Dedicated side carons, barred letters, and hooked Hausa
  forms; Igbo dot removal under tones above dot-below i; Turkish dotted-i and Romanian
  comma forms through `locl`, and Hungarian-only uppercase digraph spacing. New ogonek
  punctuation clearance preserves every old nonnumeric pair value. All 323 old outlines/metrics
  and design settings match 0.33. Preserved
  its ten full fonts/thirty subsets; rebuilt the family and web delivery. Added a
  pinned alphabet inventory, independent coverage/shaping/collision audit, native
  Windows proofs, and a language selector in the same comparison; Lab language and
  Every character rows include the additions. All ten styles pass 18,290 language
  strings, and OpenType/offline universal FontBakery remain at 0 FAIL / 0 WARN.
  Native-reader/device certification and the remaining alphabet/script batches are
  separate follow-up work.
  Added a runtime-only distribution: ten full WOFF2 files, relative app CSS, installation
  guidance, integrity manifest, and a private npm tarball with zero dependencies/scripts.
  Full-family font data is 31.3% smaller than all thirty overlapping subsets. Optional
  explicit weight/subset ZIPs, shipped-payload audits, and an Actions artifact build
  keep engineering files out of application installs. Documented the actual NovelExpanded
  HARNESS reader and a scoped host integration without altering its source or font bytes.
  Corrected user-reported crowded decimal points: explicit 24-unit separation on both
  sides of numeric periods and commas replaces automatic tightening, in all ten styles
  and both figure modes. Tabular adjustments are uniform to retain column alignment.
  Added price/percentage/decimal-comma Lab samples and an independent numeric-clearance,
  alignment, unchanged-outline/metric, and full/subset shaping regression check.
- **0.33** Multilingual Phase 1: an additive Latin foundation. Seventeen zero-width combining
  marks, canonical composition, above/below and ligature attachment, mark stacking, and
  unencoded dotless `i/j` forms. Added low/reversed quotes `‚ „ ‛ ‟`, lexical apostrophes
  `ʻ ʼ`, dotted circle `◌`, thin space, and narrow nonbreaking space. Every existing contour,
  metric, design setting, and per-style pair value matches 0.32. Latin extended now includes
  basic Latin and prose punctuation and is preferred in `fonts.css` so accent sequences
  stay in one face. Preserved the ten 0.32 full fonts/thirty subsets; rebuilt all ten styles
  and thirty subsets. Updated the same comparison/Lab with NFC/NFD, stacks, and quotation
  samples; added preservation, shaping, collision, and delivery audits plus Windows proofs.
  Corrected the proof renderer's vertical offset direction and row sizing for combining marks.
  OpenType and offline universal FontBakery profiles remain at 0 FAIL / 0 WARN. Complete
  additional language alphabets and physical browser/device checks remain future work.
- **0.32** Punctuation, figure texture, and reading-weight balance together: lighter dots,
  quotes, commas, and dashes; curved comma/quote tails; continuous `2/3/5/6/8/9` curves
  and slightly lighter figure strokes. Tabular, small figures, and fractions follow their
  source digits. Light's letter stroke increases from 70 to 74 source units and Medium's
  decreases from 100 to 97, with nominal controls and all character advances unchanged.
  Regular/SemiBold/Bold letter drawings, symbols/icons, vertical metrics, word space, and
  approved letter-pair rhythm remain unchanged. Static weight adjustments apply at all
  sizes. Preserved all ten 0.31 styles and thirty subsets; rebuilt the full family and
  delivery. Updated the same preview and Lab with dialogue, decimals, proportional/tabular
  figures, and small-size comparisons; added scope, weight, counter, and collision audits.
- **0.31** Broader spacing rhythm: inspected `minimum`, `murmur`, `river`, `climate`,
  `parallel`, and `everywhere`, with supporting `r/v/w/y` and narrow-letter words, upright
  and italic at all five weights. Balance `ll` and protect `yw/tw` and italic `ur/um`
  separation. Small residuals keep their existing spacing unless ink separation needs
  correction. All 295 contours, bearings, advances, design settings, earlier focused
  pairs, and ligature construction match 0.30. Preserved the ten merged 0.30 styles and
  all per-style pair maps; rebuilt ten full styles and thirty subsets. Updated the same
  reference preview and Lab, plus fixed small-size and all-weight Windows proofs.
- **0.30** Optical spacing pass: measured, limited corrections for `Lian`, `Iñés`, `blade`,
  `Entry`, `Mei’s`, `acquittal`, and `ri/rn/cl/li`, separately for upright and real italic
  at every weight. Joined `fi/fl` now receive pair spacing beside neighboring letters;
  crowded `tt/ry` pairs keep more room at small sizes. Every glyph contour, bearing,
  advance, weight, height, contrast, and word space matches 0.29. The Lab uses the finished
  per-style pairs. Preserved all ten 0.29 styles, rebuilt ten full styles and 30 subsets,
  and added contour/shaping/collision audits. Updated the same comparison preview with
  a fixed 13/15/17px Light/Regular/Medium matrix and native Windows Day/Night proofs.
  Physical phone/browser checks are deferred at the user's request.
- **0.29** Lowercase consistency pass: continuous shoulders for `h/n/m`, a smoother
  `u` lower curve, and shared `b/d/p/q` bowls with smooth stem joins and softly squared
  sides. Italics retain lower branches and pen-like exits; `ñ/ù/ú/û/ü` follow their bases.
  All advances and all settings except the version number match 0.28. Preserved all ten
  0.28 styles and updated the reference preview with focused letters and word samples.
  Rebuilt all ten styles and 30 subsets; added an audit that checks every unchanged
  outline, advance, counter count, and vertical alignment against 0.28.
- **0.28** Literata/Rubik reference refinement: individual continuous curves for the upright
  `a` and shared `e`/`c`/`s`, modestly narrower `a`/`e`, slightly more side space for `i`, and
  word space raised from 0.205 to 0.220 em. Accent and joined-letter derivatives follow the
  updated source rules, and pair spacing is recalculated for every style. Preserved all ten
  0.27 styles and added the same reference preview layout with 0.28, 0.27, Literata, and Rubik;
  Day/Night, 13/15/17/20px, weights, 1.4/1.5/1.6 line height, and 0.205/0.220/0.230 word-space
  trials. The default chapter line height remains 1.4 for comparison.
- **0.27** Phase 3 reading feedback pass: rounder, slightly wider upright forms; conservative
  lowercase pair spacing to smooth long words; straight and curly quotes raised, with
  apostrophes tucked closer to adjacent lowercase letters. Rebuilt the full family and web
  subsets, with the reported snag words in the original Lab Reader Chamber. Also added a
  six-browser device checklist and three-chapter reading page with locally saved feedback.
- **0.26** Phase 2: optional tabular figures (`tnum`), superscript/subscript digits (`sups`,
  `subs`), fractions (`frac`, ½ ¼ ¾, U+2044), and three pyftsubset WOFF2 deliveries per style
  with generated `fonts.css`. Added numeric demos in the Lab.
- **0.25** Phase 1: Light raised to 70; automatic pair spacing (about 1,800 pairs per style);
  joined fi / fl with cursor positions; screen tuning (alignment zones + Adobe otfautohint).
- **0.24** Tall lowercase letters (l b d h k f) set to exactly capital height.
- **0.23** Western European languages: 70 accented and special letters, marks placed a fixed gap
  above each letter at every weight and lighter in heavier weights. Languages section in the Lab.
- **0.22** Thick and thin (horizontals 12% thinner). Carved joins tried and switched off.
- **0.21** SEIHouse `Ⓢ` brand mark, music marks, player controls, icons, private in-app codes.
- **0.20** ☯ ⚡ ☀ ☾ ☽ and 26 more symbols; shapes now merged one at a time.
- **0.19** Common, novel, and money symbols; first FontBakery run, all findings fixed.
- **0.18** Capital C redrawn as one continuous curve with angled ends.
- **0.17** Upright letters a little straighter; italic curves locked.
- **0.16** Handwriting-style italic (exit strokes, lower arches, rounder curves).
- **0.15** Italic for all 5 weights; saved settings applied.
- **0.14** Wide letters keep more width; spacing grows with weight; softer g, y, f, t.
- **0.13** Default weights Light 55 / Regular 85 / Medium 100 / SemiBold 115 / Bold 140; tidy Lab layout.
- **0.12** Five weights.
- **0.11** Built from settings saved in the Lab.
- **0.10** More space between letters and words.
- **0.9** / **0.8** Back to the 0.6 look with the smaller lowercase.
- **0.7** "SEIReader" reading font (research-based pass; most of it later reverted by preference).
- **0.6 and earlier** SEIHouse Soft: the original soft, squared-curve design.
