<p align="center"><img src="docs/logo.svg" alt="Hangitt logo" width="220"></p>

# Hangitt

A small offline tool for documenting hanging-drop vapour-diffusion
crystallization experiments in a 24-well plate (4 rows × 6 columns) —
for protein crystallography screens, from setting up the plate to
scoring drops as crystals appear.

**Version 1.1.0** — new: drop scoring with a photo timeline, a plate
heatmap view, and exporting the chart with drop scores.

## Use it

- **In a browser:** open `index.html` — or use it live at
  https://hangitt-app.github.io/hangitt/ Nothing to install, no account, works offline after
  download.
- **Windows:** download `Hangitt-Windows.zip` from
  Releases, unzip, and double-click the `.exe`. It opens in its own
  window. First launch may show "Windows protected your PC":
  click **More info → Run anyway**.
- **macOS:** download `Hangitt-macOS.zip` from Releases, unzip, and open the
  app (first time: right-click → Open), or simply open `index.html`.

## What it does

- Records protein, concentration, protein buffer, setup date,
  additives, temperature, reservoir volume and notes.
- Wells sharing a buffer condition can be grouped: the buffer is
  written once for the group while each well keeps its own drop ratio.
- A group can optionally keep the same drop ratio for all its wells.
- Drop ratios can be copied from one row to another.
- Text formatting for chemical formulae: bold, subscript, superscript,
  black/red colour and font size.
- **Drop scoring:** click **Score drops**, pick a score (clear,
  precipitate, phase separation, microcrystals, crystals, salt,
  skin/other) and click wells — each click is recorded and autosaved
  instantly, no Save button. Add a note and a photo to any observation;
  photos are compressed automatically.
- **Photo timeline:** every well keeps its dated observations
  (Day 0, Day 3, Day 7…) with notes and photos, so you can watch a
  drop change over time.
- **Heatmap view:** see the whole plate coloured by drop score as of
  any date, with counts per score.
- Exports the plate chart as a 600 DPI widescreen JPEG/PDF for print,
  A4 600 DPI, or a lossless PNG sized for Google Slides. Tick
  **Save with drop scores** in the export popup to include each well's
  latest score, a legend and the scoring date on the chart.
- Entries autosave locally; each plate can be saved and reopened as a
  readable JSON file. All data stays on your computer — the app makes
  no network requests.

See the [user guide](docs/USER-GUIDE.md) for details.

## License

MIT — see [LICENSE](LICENSE).

Hangitt

Made with ♥ and a little curiosity.
© 2026 · Bonodip Chowdhury
