# Hangitt — User Guide

A local tool for documenting hanging-drop vapor-diffusion setups on a 24-well
plate (rows A–D, columns 1–6). It runs entirely on your Mac: no internet, no
account, and your experimental data is never uploaded anywhere.

## Starting the app

Unzip **Hangitt-macOS.zip**, then double-click **Hangitt.app**. You can drag it into your Applications folder to keep it there.

The first time, macOS may warn that the app is from an unidentified developer
(it is a personal tool, not App Store software). Right-click (Control-click)
the app and choose **Open**, then confirm. After that it opens normally.

If the .app ever refuses to open, double-click **Hangitt.html**
instead — it is the same application as a single self-contained file. On
Windows or Linux, use the .html file: it runs in any modern browser, offline.

The app opens in your default browser window. Everything works offline.

## First run

The app starts with a clearly labelled **example experiment** so you can see
grouping and export immediately: wells A1 and A2 are grouped under one shared
buffer (0.2 M Li2SO4 / 0.1 M HEPES pH 7.5 / 25% PEG 3350) with drop ratios
1:1 and 2:1. Press **New** for a blank plate when you start real work.

## Recording an experiment

1. Fill in the **Experiment** panel: protein name, protein concentration,
   protein buffer, setup date, additives, temperature, reservoir volume,
   experiment ID and notes. The metadata appears on the exported chart.
2. Click any well to select it. The **Well editor** on the right edits that
   well: buffer/reservoir condition (one component per line, with
   concentrations and pH), protein volume (µL), reservoir volume (µL), and
   optional well notes. The drop ratio is calculated automatically.
3. Double-click a well (or press Enter) for the larger detailed editor.
4. Long buffer conditions show a shortened preview on the plate; click the
   well to read or edit the full text.

## Grouping wells (shared buffer, individual ratios)

Use grouping when adjacent wells share one reservoir condition but differ in
drop ratio — for example A1 at 1 µL + 1 µL and A2 at 2 µL + 1 µL.

1. Select the wells: click the first, then **⌘-click** (or Ctrl-click) the
   others. **⇧-click** selects a range. Grouped wells must be adjacent
   (touching horizontally or vertically, forming one connected block).
2. Click **Group selected wells**.
3. Grouped wells get a sage tint, a left bar and a "Group N" badge. They
   remain separate wells with their own identifiers and drop ratios.
4. Editing the buffer of any well in the group updates the whole group.
   Editing a well's protein/reservoir volumes changes only that well.
5. **Ungroup** dissolves the group; each well keeps its own copy of the
   buffer and can then be edited independently.

## Other well operations

- **Right-click** a well for a context menu: edit, copy buffer, paste buffer,
  copy buffer to…, duplicate well to…, clear, group/ungroup.
- **Copy buffer to… / Duplicate well to…**: click the button, then click the
  target well. Press Esc to cancel. Duplicate copies buffer, volumes and
  notes; the target stays ungrouped unless you group it yourself.
- **Clear selected** empties the selected wells (undoable).
- **Undo / Redo**: ⌘Z and ⇧⌘Z cover every change, including grouping.
- **Keyboard**: arrow keys move between wells, Enter opens the detailed
  editor, ⌘S saves, Esc cancels/deselects.

## Saving and reopening

- The app **autosaves** to this browser's local storage after every change,
  so closing and reopening restores your last experiment.
- **Save / Save As…** downloads a readable **JSON** file containing the whole
  experiment (header, all 24 wells, groups, ratios). Keep these with your lab
  records — one file per plate.
- **Open…** loads a previously saved JSON experiment.
- **New** starts a blank plate (it asks before discarding unsaved work).

Note: autosave lives in the browser you opened the app with. The JSON file is
your durable record — save one for every plate you set up.

## Text formatting

Select text in a buffer condition, notes field or metadata value, then use
the Format buttons: **Bold**, **Subscript**, **Superscript**, **Black**, **Red** and a
**Size** menu (75%, 100%, 125%, 150%). For example, write Na2SO4, select the 2 and the 4, and apply
Subscript. Formatting shows on the plate and in the export, and is saved in
the JSON file. Notes are blank by default; the exported setup date is shown
as DD/MM/YYYY.

## Scoring drops and the photo timeline

Hangitt follows the plate after setup day. Click **Score drops** to open
the scoring popup — everything scoring-related lives there, so the side
panel stays short.

1. Check the **date** at the top of the popup (today by default; it is
   remembered while you work).
2. Pick a **score** from the palette: Clear, Precipitate, Phase
   separation, Microcrystals, Crystals, Salt crystals, or Skin/other.
3. **Click wells** in the popup's plate grid. Each click records that
   score for that well on that date and **autosaves instantly** — there
   is no Save button. Score the whole plate by clicking well after well;
   switch the palette score whenever the next drop looks different.
   The counter shows how many of the 24 wells are scored.
4. Clicking a well again with a different score updates that day's
   observation (no duplicates). Clicking with the same score again, or
   using **Erase**, removes it.
5. Keyboard: keys **1–7** choose a score, arrow keys move between
   wells, **Enter** applies the score.

### Notes and photos

Click a scored well's chip (or its entry in the timeline) to open that
observation: type a **note** (it autosaves as you type), **add a photo**
— on a phone this opens the camera; photos are compressed automatically
so files stay small — or change the date/score. Everything autosaves;
close the popup when done.

### Timeline and heatmap

The popup shows the selected well's **timeline**: dated observations
with Day N counted from the setup date, score, note and photo. Turn on
the **heatmap** to colour the whole plate by each well's latest score
as of a chosen date, with counts per score; turn it off to return to
the normal plate. The latest score also appears as a small chip in each
well on the main plate, and the side panel shows the selected well's
latest score with an **Observations** button that opens the popup.

Observations and photos are saved inside the experiment JSON file and
in autosave, and scoring is undoable like every other change. Older
JSON files without observations open normally.

## Exporting the setup chart

For Google Slides, choose **PNG for Google Slides (2048 × 1152)** in the
export menu. Slides downsizes inserted images larger than 2048 px and
re-encodes JPEGs, which softens text; the lossless PNG goes in untouched.
The 600 DPI JPEG/PDF exports are for print.

To reuse a row's drop ratios, right-click a well in that row and choose
**Copy drop ratios of row X**, then right-click a well in the target row
and choose **Paste drop ratios to row Y**. Only the six drop volumes
change; buffers and groups are untouched, and it is undoable.


- The default export is **Widescreen 16:9 at 600 DPI** (10 × 5.63 in,
  6000 × 3375 px) — sized for a PowerPoint slide and sharp when zoomed.
  **A4 600 DPI** landscape (7016 × 4961 px) and portrait (4961 × 7016 px)
  are also available in the size menu. The 600 × 600 dpi density is written
  into the JPEG's JFIF metadata.
- **Export PDF** produces the same chart as a PDF at the chosen page size.
- Tick **Save with drop scores** in the export popup to include each
  well's latest score on the chart, with a legend and "Scores as of"
  date. It is ticked automatically when the plate has scores; untick
  it for the clean setup chart. Scored exports get a `_with-scores`
  filename suffix so they do not overwrite the clean chart.
- Each lane shows well IDs on top, the shared buffer once in the middle, and
  the drop pair (protein : reservoir, µL) at the bottom, with barriers
  between wells.

The exported file is named from the experiment ID / protein name and setup
date, and downloads to your usual Downloads folder (or wherever your browser
saves files).

## Good practice

- One JSON file per physical plate, named with the experiment ID.
- Export the JPEG when you set the plate up and keep it with the JSON; the
  chart is what you read at the microscope, the JSON is what you reopen to
  edit or repeat the screen.
