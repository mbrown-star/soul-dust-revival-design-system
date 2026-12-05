repo: mbrown-star/study-platform-scaffold
branch: main
## Sync from Claude design system: Genesis Parts One and Two rebuilt as 6x9 Book Studies
date: 2026-12-05
- Covers (Drive → design system + repo): two new copy files appeared in Claude Code Covers on 2026-12-04, `genesis-part-1.json` (Dust, Breath, Fall, Promise) and `genesis-part-2.json` (Promise, Struggle, Exile, Providence). Both titles were rebuilt as 6x9 Book Studies after a 2026-12-04 team decision; each keeps its earlier ground (Peat `#2e2a18`, Basalt `#2a2530`).
- `assets/applied-covers/titles/genesis-part-1.json` and `genesis-part-2.json` added, byte-for-byte from Drive.
- `assets/applied-covers/README.md`: the two Genesis register rows now describe the 6x9 rebuilds (Book Study, 6x9, 185pp / 0.4625in and 234pp / 0.585in) and record the 8.5x11 Topical Study covers they replace, the same way the Benedictions row does.
- `CHANGELOG.md`: new 2026-12-05 entry (same text as the Claude system's).
- Checked: `gen_covers.py` → `render.py` → `verify_covers.py` on both new keys: exit 0, 39 pass / 0 fail; back-panel lowest text 3.39in above the trim on both, matching the Drive build notes. Not compared with a shipped PDF: the 6x9 cover PDFs aren't in Drive yet (each folder still holds only the older 8.5x11 PDF).
- Not changed: the README's classification example still uses "Genesis 1–17" as a bounded-range Topical Study; the build notes say it needs updating for the team decision, which is left for Matt.
- Design system → repo: nothing else to port (`CHANGELOG.md`, `tokens.json` and the applied-covers scripts already match).
- Web app: no color or font change, so study-platform-scaffold needed no update.

## Sync from Claude design system: cover pipeline restored, grounds 39–43
date: 2026-11-18
- `CHANGELOG.md` copied verbatim (two 2026-11-17 entries: cover pipeline brought back in line with the shipped covers; grounds 39–43 added).
- `assets/applied-covers/`: `README.md`, `calibration.json`, `gen_covers.py`, `verify_covers.py` and `titles/1-peter.json` copied from the Claude system. Back-panel footer removed, `content_pad_bottom` 0.085 → 0.12, 6x9 back spacing now read from `calibration.json` (`back_panel_6x9`), new ISBN-clearance check and whole-line keyline check in `verify_covers.py`, 1 Peter's condensed copy, merged register and background note. `render.py`, `to_pdf.py`, fonts, the other title files and the reference PDF were already identical.
- `assets/cover-mottles/` and `assets/cover-blends/`: new 39 Gunmetal, 40 Coal, 41 Sapphire, 42 Ochre, 43 Verdigris (480px, as in the Claude system); both READMEs copied. `01`–`15` originals untouched.
- `components/covers/CoverBlendMottlePairings.README.md` copied (39–43 in the table, recipe text corrected). `CoverBlendMottlePairings.html` takes the Claude page's new lede and the five new pairs, embedded as 220px JPEGs like the existing ones (the Claude page links its own blobs, which don't resolve here); the card subtitle in the file and in `_ds_manifest.json` now says 36, the number of pairs the page shows.
- `readme.md`: the repo's own Covers line now says `16`–`43` exist only at 480px. Otherwise unchanged (the Claude README had no edits).
- No token or font change: `tokens.json` is unchanged, so `tokens/*.css`, `_ds_manifest.json` tokens and `_ds_bundle.js` stay as they are. The Claude `WraparoundCover` bundle block didn't change either.
- Checked: `gen_covers.py` → `render.py` → `verify_covers.py` on all nine title files. Every per-title check passes (including the new barcode clearance). The cross-title spine check flags James's spine title (28px against 39–40px for the rest), and the previous scripts flag it the same way, so the port didn't cause it.
- Covers: no new titles in Drive (all 31 folders are in the register; every Drive copy file is dated 2026-10-19 or earlier).
- Web app: no color or font change, so study-platform-scaffold needed no update.

## Sync from Claude design system: sign-in code, NKJV quote, Sign in / Sign out wording
date: 2026-11-14
- `CHANGELOG.md` copied verbatim (new 2026-11-13 entry: content wording matches the site's sign-in code and NKJV quote).
- `readme.md`: ported the wording changes only: the opening Psalm 119:25 quote is now the NKJV ("My soul clings to the dust; Revive me according to Your word"); Content fundamentals examples now read "Send code" and "We sent a code to you@example.com."; Spacing says "logo to Sign out"; the Navigation paragraph says "Sign in" / "Sign out", "signed-in-only", and lists Leader Resources in the Profile menu for leaders and admins. The repo's own master-copy and web-app bullets, Components, Pages, Covers and Index sections kept.
- No token, font, component or cover changes: `tokens.json` is unchanged, so `tokens/*.css`, `_ds_manifest.json` and `_ds_bundle.js` stay as they are. `assets/applied-covers/README.md` is identical to the Claude system.
- Covers: no new titles in Drive (every folder is in the register; the Drive copy files for the older titles all date from 2026-10-12 or earlier and were already reviewed in previous syncs).
- Web app: no color or font change, so study-platform-scaffold needed no update.

## Sync from Claude design system: site work from 2026-11-07 to 2026-11-12
date: 2026-11-13
- `CHANGELOG.md` copied verbatim (2026-11-13 entry: Storefront, Account, StudyApp and AdminConsole brought current; new StudyReader, DevotionalReader, Journey and SiteNav; PurchaseOptions copy corrected).
- `readme.md`: ported the updated "Web app — current state" section (status date, Navigation paragraph, the 2026-11-07 to 2026-11-13 summary and "Still not in this system"); noted `SiteNav` under Components and the new compositions under Pages. The repo's own master-copy and web-app bullets, Components, Pages, Covers and Index sections kept otherwise.
- No token, font or cover changes: the site's `tailwind.config.js`, `app/globals.css` and `app/layout.tsx` are unchanged since 2026-11-07, so `tokens/*.css`, `_ds_manifest.json` and `_ds_bundle.js` stay as they are.
- Not ported: the compositions themselves (preview-only in the Claude system, no `.prompt.md` target), as in the 2026-11-06 and 2026-11-07 syncs. `ui_kits/` still holds the original scaffold versions.
- Web app: no color or font change, so study-platform-scaffold needed no update.

## Sync from Claude design system: Save/Delete Button port, Account/Blog, admin forms full-width
date: 2026-11-07
- `CHANGELOG.md` copied verbatim (2026-11-06 and 2026-11-07 entries: admin token fix, Storefront/AdminConsole/StudyApp rebuilt from live source, Account and Blog added, admin forms widened, shared Button on the live site).
- `readme.md`: ported the Visual foundations updates (`success` Tailwind token, admin forms full-width), the expanded "Web app — current state" section and the trimmed Open items; the repo's own master-copy and web-app bullets, Components, Pages, Covers and Index sections kept, with a note on the Claude-only compositions.
- No token, font or cover changes: `tokens.json` only had a usage-note edit (`content-md`, `state-success`), no value changed, so `tokens/*.css` and `_ds_manifest.json` stay as they are. `assets/applied-covers/*` is identical to the Claude system.
- Not ported: new `Account`/`Blog` components and the rebuilt `Storefront`/`AdminConsole`/`StudyApp` compositions (rebuilt in the Claude system from the live site's source, no `.prompt.md` target; the repo's `ui_kits` and `_ds_bundle.js` blocks stay the original scaffold versions, as on 2026-11-06).
- Covers: no new titles in Drive (all folders are in the register).
- Web app: no color or font change, so study-platform-scaffold needed no update.

## Sync from Claude design system: web-app currency audit, parchment lightened, gold-700
date: 2026-11-06
- `CHANGELOG.md` copied verbatim (2026-11-05 entries: gold-700 token, parchment lightened, web-app currency audit).
- `tokens/colors.css` and `_ds_manifest.json` tokens: `parchment` `#f7ecd8` → `#fefdfa`, `surface-sunken` `#e8dcc9` → `#eeebe8`, new `gold-700` `#8d6407`, contrast figures recomputed.
- `readme.md`: content fundamentals, visual foundations, iconography, brand marks, open items and the new "Web app — current state" section ported from the Claude README; the repo's own master-copy bullet, Components, Pages, Covers and Index sections kept.
- Not ported: new `PurchaseOptions`, `AdminFormActions` and `PaletteOptions` components (preview-only in the Claude system, absent from its bundle, so no `_ds_bundle.js` change and no `.prompt.md` target) and the stale-notes in the Storefront/StudyApp/AdminConsole READMEs (no `.prompt.md` counterpart; the `ui_kits` READMEs describe the repo's own kits). Top-level HTML pages (palette, homepage, `guidelines/colors-neutral.card.html`) still show the old parchment value.
- Web app: `app/globals.css`, `tailwind.config.js` and README updated to match (study-platform-scaffold PR).
- Covers: no new titles in Drive.

## Sync from Claude design system: Benedictions study cover
date: 2026-10-20
- Added `assets/applied-covers/titles/benedictions-study.json` (converted from the Drive copy file's schema to the repo's), a register row (Sapphire `#15264A`, 176pp, 0.44in; supersedes the 14-page Catalog row) and a changelog entry. Rebuilds and passes `verify_covers.py` (16/16). The Drive PDF was too large to compare, so no pixel comparison was made.
- No token, font or component changes; the web app needed no update.

## Sync from Claude design system: John covers, Revive Me page count
date: 2026-10-12
- Added `titles/john-part-1.json` to `john-part-4.json`, register rows (Blue-grey `#385569`, approximate) and a changelog entry. All four rebuild and pass `verify_covers.py` (69/69).
- Revive Me page count corrected 232 → 234 (spine/wrap still need a KDP recheck for 234pp).
- `CHANGELOG.md` and `assets/applied-covers/README.md` copied verbatim from the design system.

## Sync from Claude design system: 1 Timothy, James and Revive Me covers
date: 2026-10-12
source: "Soul Dust Revival" design system in Claude (daily sync from Claude Code)
- `CHANGELOG.md`: copied verbatim (2026-10-06 and 2026-10-10 entries).
- `assets/applied-covers/README.md`: register rows for 1 Timothy, James and Revive Me (hardcover, no copy file).
- `assets/applied-covers/titles/1-timothy.json` and `james.json` added. Both rebuild with `gen_covers.py` + `render.py` and pass `verify_covers.py` (16/16). Drive PDFs were not in the folders' file listings, so no pixel comparison was made.
- No token, font or component changes; the web app needed no update.

## Sync from Claude design system: cover-request rule
date: 2026-10-01
- Cover requests confirm the study's manuscript PDF and `SDR-cover-pipeline.zip` before starting (readme "How we work", applied-covers README step 0, changelog).

## Sync from Claude design system: cover pipeline
date: 2026-10-01
- Rebuilt `gen_covers.py`, `render.py`, `to_pdf.py`; generalized `verify_covers.py`; copy files in `assets/applied-covers/titles/`. Proven against the shipped Ten Commandments and 1 Peter PDFs.
- `calibration.json`: new `fixed_px_at_300dpi` section; spine sizes corrected (DejaVu Serif Condensed; series 56, title 54, imprint 54). `WraparoundCover` updated to match.
- Readme: article text colors; article headings in normal case.

## Sync from Claude design system: focus ring
date: 2026-10-01
- `focus-ring` is now ink; added `focus-ring-on-dark` (gold) for ink/dusk sections.

## Sync from Claude design system: error color
date: 2026-10-01
- `state-error` is now `#a8301c` (5.78:1 on parchment), replacing ember, which fails as text.
- New "keep the web app in step" rule: study-platform-scaffold now reads these tokens from its `app/globals.css`.

## Sync from Claude design system: reorganization
date: 2026-10-01
source: "Soul Dust Revival" design system in Claude (the master copy). This repo is the backup, synced at the end of each session.
- Finished cover PDFs removed. They now live in the shared drive under *Claude Code Covers*, one folder per title with its build notes. Only the Ephesians reference stays, in `assets/applied-covers/`.
- READMEs rewritten as current rules, with history in `CHANGELOG.md`.
- Ground renames: 28 Soot, 30 Garnet, 32 Smolder, 33 Peat, 36 Tannin (files renamed).
- Inferred tokens approved; `ember-700` `#b8501f` added.
- `WraparoundCover` spine series/imprint 19/22px → 56px.
- Brand marks regenerated in real Anton: SVG with outlined text, plus 2x and 4x PNGs.
- Bundle components listed in group order (Forms, Feedback, Navigation, Data display, Covers). The Claude README got a by-group table, since its Components tab shows no group headings. Divider rows (Forms, Feedback, Navigation, DataDisplay, Covers) head each group there; they're stubbed in `_ds_bundle.js` and render nothing.

## Sync from Claude design system
date: 2026-10-01
source: "Soul Dust Revival" design system in Claude (built from this repo at `828149b`, then extended there)
### Updated in this repo to match
- **Palette switched to "sunset"** in `tokens/colors.css`: ink `#1a120c`, dusk `#3a281c`, parchment `#f7ecd8`, ember `#e2762c`, gold `#f6c453`, moss `#6b5344`. `surface-sunken` and `border-default` are now literal values (were `color-mix()`). Added `surface-fill`, `text-tertiary`, `state-success`, `state-warning` (inferred, not from source; confirm) and `state-error-strong`. The previous palette is recorded at the bottom of `colors.css` and `readme.md`.
- **Display font Fraunces → Anton** (`tokens/typography.css`, `tokens/fonts.css`).
- **New assets**: `assets/brand-marks/` (3 PNGs), cover blends and mottles `16`–`38` (480px), `assets/applied-covers/` (Ephesians example, `calibration.json`, `verify_covers.py`) and `assets/wraparound-covers/` (23 finished cover PDFs + build log). The full-resolution `01`–`15` originals were kept, not replaced by Claude's 480px copies.
- **New components**: `components/covers/WraparoundCover` (promoted from code hand-written into Claude's bundle into a real source file, and added to `_ds_bundle.js`) and `components/covers/CoverBlendMottlePairings.html`.
- **Guidelines cards** retokenized. They previously referenced `--neutral-*`/`--amber-*` variables that no longer existed. Added `brand-cover` and `brand-marks` cards.
- **`readme.md` and `SKILL.md` rewritten.** They still described the system as having no brand.
- `_ds_manifest.json` tokens, cards and components updated to match.

## Earlier sync (from study-platform-scaffold)
date: 2026-07-29T14:50:37Z
### Updated in this project
- Discovered the source repo now carries a real, live brand: **Soul Dust Revival** (Psalm 119:25 theme) — tailwind tokens `ink #17231f`, `dusk #2a4038`, `parchment #f7f2e6`, `ember #de3a2e`, `gold #f0b93e`, `moss #4b6358`, fonts Fraunces/Source Serif 4/Archivo.
- Replaced the placeholder neutral/amber palette in `tokens/colors.css` and system-font stack in `tokens/typography.css` with these real values; added `tokens/fonts.css` (`@font-face` for Fraunces, Source Serif 4, Archivo).
- Rebuilt `Soul Dust Revival Homepage.html` to match the real `DustHero`/`SiteHeader`/`SiteFooter` components (gold→ember→ink gradient hero with rising dust motes, "Start where you are" product grid, "How a study works" 3-step section, "From the blog" section) instead of the earlier invented sunset-photo hero.
- Confirmed public pages `/`, `/books`, `/books/[slug]`, `/blog`, `/blog/[slug]` are real dynamic pages reading `products`/`posts`, and roles (`admin`/`leader`/`user`), leader resources, and social scheduling exist in source but aren't yet reflected in the UI kits here.

## Screen map
| Screen | Repo source |
|---|---|
| Homepage hero | `components/marketing/DustHero.tsx`, `app/globals.css` (`.dust-mote`/`@keyframes dust-rise`) |
| Site header/footer | `components/marketing/SiteHeader.tsx`, `components/marketing/SiteFooter.tsx`, `components/marketing/CartLink.tsx` |
| Homepage sections | `app/(marketing)/page.tsx` |
| Books catalog | `app/(marketing)/books/page.tsx` |
| Blog index | `app/(marketing)/blog/page.tsx` |
| Login/signup | `components/auth/AuthForm.tsx` |
| Storefront/checkout UI kit | `app/(marketing)/checkout/*`, `components/commerce/AddToCartButton.tsx` (not yet re-styled to real brand — next sync) |
| Admin UI kit | `components/admin/*` (not yet re-styled to real brand — next sync) |
