# Hangitt — User Guide

Hangitt is a local tool for documenting vapour-diffusion
crystallisation plates — hanging drop and sitting drop, 24-, 48-
and 96-well. It runs entirely on your computer: no account, and
your experimental data is never uploaded anywhere.

Live version: https://hangitt-app.github.io/hangitt/ — it works
offline after its first load. Downloads:
https://github.com/hangitt-app/hangitt/releases

## Starting the app

- **macOS:** unzip **Hangitt-macOS.zip**, then double-click
  **Hangitt.app** (first time: right-click → Open, then confirm).
  Or double-click **Hangitt.html** — the same application as a
  single self-contained file.
- **Windows:** unzip **Hangitt-Windows.zip** and double-click
  **Hangitt.exe** (first launch: **More info → Run anyway**, once).
  It opens in its own window.
- **Any browser:** open `Hangitt.html`, or use the live version
  above. Everything works offline; the live version needs one
  first load with network.

## Install on your phone

Hangitt installs on Android and iPhone like a normal app — own
icon, full-screen, works offline after installing. No app store,
no account.

- **Android (Chrome):** open https://hangitt-app.github.io/hangitt/
  and press **Install app** in the footer (or Chrome menu →
  **Install app / Add to Home screen**), then confirm.
- **iPhone / iPad (Safari):** open the same link in Safari, tap
  the **Share** button, choose **Add to Home Screen**, then
  **Add**. The **Install app** button in the footer shows these
  steps. (Use Safari — other iPhone browsers cannot add it.)

Your plates stay on your device and are never uploaded. Note: the
installed app keeps its own autosave, separate from the browser
tab — a plate autosaved in the browser will not automatically
appear in the installed app, and the other way round. To move a
plate, press **Save** to download its JSON file, then **Open**
that file in the other copy.

The app starts with a clearly labelled **example experiment** so
you can see grouping, scoring and export immediately. Press **New**
for a blank plate when you start real work. Your autosaved plate
from an earlier version carries over when you update.

## Recording a plate

1. Choose the **Plate** type above the plate: hanging drop 24,
   sitting drop 24 / 48 / 96, or hanging drop 96. Switching keeps
   wells with the same ID and asks first if the plate has content;
   your reservoir volume is not changed for you (typical values:
   500 µL for 24-well, 200 µL for 48-well, 80 µL for 96-well).
2. Fill in the experiment header: protein, concentration, protein
   buffer, setup date, additives, temperature, reservoir volume,
   experiment ID and notes. This appears on the exported chart.
3. Click any well and type its buffer condition in the editor —
   one component per line (press Enter between components), with
   concentration and pH. In an **ungrouped** well the components
   stay stacked one per line, with no plus signs, on the plate and
   in every export. In a **grouped** lane the shared buffer is
   written once on one line with **+** signs between components:
   **2 M NaCl + 0.1 M MES, pH 6.5 + 25% PEG 3350**. You do not need
   to type the plus signs yourself.
4. Set protein and reservoir volumes per well; the drop ratio is
   calculated for you and shown unreduced (2:2 stays 2:2).
5. Double-click a well (or press Enter) for the detailed editor;
   right-click for copy, duplicate, group and clear actions. On a
   phone, **double-tap** opens the detailed editor and
   **long-press** opens well options (Score drop, Copy/Paste buffer,
   Copy/Paste row drop ratios, Select for grouping, Group, Ungroup,
   Edit, Clear).
6. While typing a buffer, crystallisation **autocomplete**
   suggestions appear under the field (ammonium sulfate/sulphate,
   phosphate, PEG 3350, HEPES, salts…). Tap one to insert it; the
   cursor stays in the buffer box so you can keep typing.

## Drops per well

**Drops per well** (1–3, above the plate) is for several drops on
one coverslip or in one sitting-drop well. Each drop has its own
protein:reservoir volumes in the editor, shows in the well as e.g.
**2:2 · 1:2 · 2:1**, and is scored separately: in the Score drops
popup, choose **Drop 1 / 2 / 3** before clicking wells.

## Grouping wells that share a buffer

Use grouping when adjacent wells share one reservoir condition but
differ in drop ratio — for example A1 at 1 µL + 1 µL and A2 at
2 µL + 1 µL.

1. Select the wells: click the first, then **⌘-click** (or
   Ctrl-click) the others; **⇧-click** selects a range. On a phone
   or tablet, press **Select multiple** above the plate (or
   long-press a well → **Select for grouping**) and tap the wells;
   a bottom bar shows **Group n wells · Ungroup · Done**. Grouped
   wells must be adjacent (one connected block).
2. Click **Group selected wells** (on a phone, the bottom bar). Grouped wells get a tint, a left
   bar and a "Group N" badge; they remain separate wells with their
   own identifiers and drop ratios.
3. Editing the buffer of any well in the group updates the whole
   group. Editing a well's drop volumes changes only that well —
   unless you tick **Keep same drop ratio for group**, which keeps
   one drop set for the whole group.
4. **Ungroup** dissolves the group; each well keeps its own copy of
   the buffer.
5. To reuse one row's drop ratios in another row, right-click any
   well in the source row and choose **Copy drop ratios of row A**,
   then right-click a well in the target row and choose **Paste
   drop ratios to row C**. Only the drop volumes change.

## Text formatting

Select text in a buffer condition, notes field or metadata value,
then use the Format buttons: **Bold**, **Subscript**,
**Superscript**, **Black**, **Red** and a **Size** menu (75%,
100% normal, 125%, 150%). Since v1.2.1 the normal text size is
calmer on phone and computer, and screen and export match. Ordinary characters are safe: typing **~25%**,
**10^6** or **\*\*** as plain text stays plain text. Formatting
shows on the plate and in the export, and is saved in the JSON
file. Notes are blank by default; the exported setup date is shown
as DD/MM/YYYY.

## Scoring drops, photo timeline, heatmap

Click **Score drops** to open the scoring popup — everything
scoring-related lives there, so the side panel stays short.

1. Check the **date** (today by default) and, with several drops
   per well, the **Drop** selector. The scoring grid keeps the
   plate shape — a 24-well plate always shows 6 columns in a row —
   and swipes sideways on a phone.
2. **Tap/click a well**, then choose what you see in the sheet
   that opens: Clear, Precipitate, Phase separation,
   Microcrystals, Crystals, Salt crystals, or Skin/other. It is
   recorded and **autosaved instantly** — there is no Save button.
   The counter shows progress (e.g. n / 24 scored).
3. Tapping a well again with a different score updates that day's
   observation; tapping the same score again does nothing, so a
   note/photo is never lost accidentally — use **Erase** to remove.
4. Keyboard (computer): **1–7** score the focused well, **0**
   erases, arrow keys move, **Enter** opens the observation sheet.
   Undo (⌘Z) reverses each score.

Add a **note** (autosaves as you type) or a **photo** to any
observation: **Take photo** uses the camera, **Choose photo**
picks from the library. Photos are converted to standard JPEG,
stored in the device photo database (not bloating autosave), and
embedded into the plate JSON when you press **Save**, so they
travel with the file. If a photo ever fails to display, Guide →
**Photo check → Test photo** verifies storage on your device. The
selected well's **timeline** lists dated observations with Day N
from the setup date. Tick **Heatmap as of** to colour the whole
plate by latest score on or before a date, with counts per score.

## On your phone

- 24-well plates fit the screen; 48/96-well plates keep readable
  cells — **swipe sideways** to see all wells. Long buffer text
  scrolls inside the well box instead of stretching it.
- **Tap** selects a well, **double-tap** opens the detailed
  editor, **long-press** opens well options.
- **Grouping:** Select multiple → tap adjacent wells → bottom
  **Group n wells** bar.
- **Scoring:** tap the well first, then the observation.

## Protein budget and pipetting sheet

The **protein budget** line above the plate totals protein µL
(and mg, when the concentration is in mg/mL), reservoir µL and
drops, live as you edit. **Pipetting sheet** lists every well's
buffer, reservoir and drop volumes with totals — copy as CSV,
download, or print. Check it before you pipette.

## Optimize from my hits

Score the plate first. **Optimize from my hits** finds wells whose
latest score is Crystals or Microcrystals and builds a new plate:
one row per hit, buffer concentrations scaled across the columns
(×0.8–×1.3 on a 24-well plate; pH and PEG numbers are not scaled).
With a single hit, the rows also shift pH by −0.5, −0.25, 0 and
+0.25. Well notes record the source hit and factor. It asks before
replacing the current plate — save the scored plate as JSON first.
The pipetting sheet for the new plate is one click away.

## What next?

**What next?** summarises the latest scores and explains, in plain
language, what precipitate / clear / phase separation /
microcrystals / crystals / salt / skin usually suggest for protein
concentration, drop ratio, temperature, additives and seeding —
and why. Treat it as suggestions to think with, not instructions.

## Methods / PDB text

**Methods / PDB text** writes a manuscript Methods paragraph and
PDB deposition fields (method, pH, temperature in kelvin, details)
from your best crystal well (or the selected well), pulling in
buffer, pH, temperature, ratio and concentration. Copy or download
as text. Missing values are shown as [not recorded] — check before
use, and never submit text you have not read.

## Saving and reopening

- Work **autosaves** on this device as you type and is restored
  when you reopen the tool. Nothing is uploaded.
- **Save / Save As** downloads a readable **JSON** file with the
  whole experiment (header, wells, groups, drops, observations,
  photos). Keep one JSON per physical plate, named with the
  experiment ID. **Open** loads one back; older Hangitt files open
  normally. **New** starts a blank plate dated today.
- Undo/redo: ⌘Z and ⇧⌘Z, covering every change, observations
  included.
- If autosave storage fills up with photos, Hangitt warns you and
  keeps the plate data — press **Save** for the full JSON with
  photos. Autosave lives in the browser/app you opened; the JSON
  file is your durable record.

## Exporting the chart

- Default: **Widescreen 16:9 at 600 DPI** (10 × 5.63 in,
  6000 × 3375 px JPEG, or PDF of the same physical size) — sized
  for a slide and sharp when zoomed.
- **A4 600 DPI** landscape (7016 × 4961 px) and portrait
  (4961 × 7016 px) are in the size menu; A4 gives 96-well plates
  more room.
- For **Google Slides**, choose **PNG for Google Slides
  (2048 × 1152)**: Slides downsizes images over 2048 px and
  re-encodes JPEGs, softening text; the lossless PNG stays crisp.
- Tick **Save with drop scores** in the export popup to include
  each well's latest score (per drop) as a coloured pill, with a
  legend and "Scores as of" date. Untick for the clean setup chart.
- Each lane shows well IDs on top, the shared buffer once in the
  middle, and drop pairs at the bottom, with barriers between
  wells. The chart has no title block and no footer.

## Citing Hangitt

If Hangitt helped your work, please cite it. Press **Cite Hangitt**
in the footer for plain-text and BibTeX forms, or use:

> Chowdhury, B. (2026). *Hangitt: an offline tool for documenting,
> scoring and optimising vapour-diffusion crystallisation plates*
> (Version 1.2.1) [Software]. https://doi.org/10.5281/zenodo.25809264

Author ORCID: 0009-0002-2475-5873. Please cite the version you
used (DOI: 10.5281/zenodo.25809264; all versions: 10.5281/zenodo.25753807).

## Good practice

- One JSON file per physical plate, named with the experiment ID.
- Export the chart when you set the plate up and keep it with the
  JSON; the chart is what you read at the microscope, the JSON is
  what you reopen to edit or repeat the screen.
- Score on the day you look, even if the score is Clear — the
  timeline is only useful if the early days are in it.
