<p align="center"><img src="docs/logo.svg" alt="Hangitt logo" width="220"></p>

# Hangitt

A small offline tool for documenting vapour-diffusion crystallisation
experiments — hanging drop and sitting drop, 24-, 48- and 96-well
plates — for protein crystallography screens, from setting up the
plate to scoring drops as crystals appear, optimising around hits,
and writing up the condition.

**Version 1.2.1** — phone-first update: readable 48/96-well plates
on a phone (swipe sideways, no squeezed text), tap-a-well scoring,
long-press well options, grouping from the phone, double-tap
detailed editor, crystallisation autocomplete while typing buffers,
more reliable drop photos (Take photo / Choose photo), and a calmer
default text size. Plate types (hanging drop 24/96, sitting drop
24/48/96), several drops per well each scored separately,
**Optimize from my hits** with a pipetting sheet, a plain-language
**What next?** advisor, a live protein budget, Methods / PDB text
from a hit well, and a **Cite Hangitt** button. Ungrouped wells show
buffer components stacked with no plus signs; grouped lanes keep the
one-line `A + B + C` form.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25753807.svg)](https://doi.org/10.5281/zenodo.25753807)

## Use it

- **In a browser:** open `index.html` — or use it live at
  https://hangitt-app.github.io/hangitt/ Nothing to install, no
  account; works offline after the first load.
- **Windows:** download `Hangitt-Windows.zip` from Releases, unzip,
  and double-click `Hangitt.exe`. It opens in its own window. First
  launch may show "Windows protected your PC": click
  **More info → Run anyway** (once).
- **macOS:** download `Hangitt-macOS.zip` from Releases, unzip, and
  open `Hangitt.app` (first time: right-click → Open), or simply
  open `Hangitt.html`.

### Install on your phone

Hangitt installs on Android and iPhone like a normal app — own
icon, full-screen, works offline after installing. No app store,
no account.

- **Android (Chrome):** open https://hangitt-app.github.io/hangitt/
  and press **Install app** in the footer (or Chrome menu →
  **Install app / Add to Home screen**).
- **iPhone / iPad (Safari):** open the same link in Safari, tap
  **Share → Add to Home Screen → Add**. The **Install app** button
  in the footer shows these steps.

Your plates stay on your device. One thing to know: the installed
app keeps its own autosave, separate from the browser tab, so a
plate autosaved in the browser will not automatically appear in
the installed app (or the other way round). Use **Save** to
download the plate JSON and **Open** it in the other copy to move
a plate between them.

Your entries autosave on your own device and are never uploaded.
Save each plate as a JSON file from within the tool — that is your
permanent record. Plates saved with earlier versions open normally,
and your autosaved plate carries over when you update.

## What it does

- Records protein, concentration, protein buffer, setup date,
  additives, temperature, reservoir volume and notes.
- **Plate dropdown:** hanging drop 24, sitting drop 24 / 48 / 96,
  hanging drop 96. Grouping, scoring and exports work at every size.
- Wells sharing a buffer condition can be grouped: the buffer is
  written once for the group while each well keeps its own drop
  ratio. A group can optionally keep the same drop ratio for all
  its wells. Drop ratios can be copied from one row to another.
- **Drops per well (1–3):** several drops on one coverslip or in one
  sitting-drop well, each with its own protein:reservoir volumes
  and each scored separately.
- Text formatting for chemical formulae: bold, subscript,
  superscript, black/red colour and font size.
- **Drop scoring:** click **Score drops**, then tap/click a well
  and choose what you see (clear, precipitate, phase separation,
  microcrystals, crystals, salt, skin/other) — recorded and
  autosaved instantly, no Save button. The scoring grid keeps the
  plate shape (24-well = 6 columns) and swipes sideways on a phone.
  Add a note and a photo to any observation (**Take photo** or
  **Choose photo**); photos are stored on the device and embedded
  in the saved JSON.
- **On your phone:** 48/96-well plates keep readable cells and
  swipe sideways; long buffers scroll inside the well box;
  **long-press** a well for copy buffer, copy row drop ratios,
  score, group and more; **double-tap** opens the detailed editor;
  grouping works via **Select multiple** with a bottom Group bar.
  Typing a buffer offers crystallisation autocomplete suggestions
  (ammonium sulfate, PEG 3350, HEPES…).
- **Photo timeline and heatmap:** every well keeps its dated
  observations (Day 0, Day 3, Day 7…), and the whole plate can be
  coloured by drop score as of any date, with counts per score.
- **Optimize from my hits:** finds wells scored Crystals or
  Microcrystals and builds a new plate with buffer-concentration
  gradients around them (with pH rows for a single hit), plus a
  **pipetting sheet** you can copy as CSV, download or print.
- **What next?** summarises the latest scores and explains, in
  plain language, what precipitate / clear / phase separation /
  microcrystals / crystals / salt / skin usually suggest for
  protein concentration, ratio, temperature, additives and seeding.
- **Protein budget:** a live line above the plate totals protein
  µL (and mg, when the concentration is in mg/mL), reservoir µL
  and drops.
- **Methods / PDB text:** writes a manuscript Methods paragraph and
  PDB deposition fields from your best crystal well, ready to copy
  or download.
- Exports the plate chart as a 600 DPI widescreen JPEG/PDF for
  print, A4 600 DPI, or a lossless PNG sized for Google Slides.
  Tick **Save with drop scores** in the export popup to include
  each well's latest score, a legend and the scoring date.
- Entries autosave locally; each plate can be saved and reopened
  as a readable JSON file. All data stays on your computer.

See the [user guide](docs/USER-GUIDE.md) for details.

## Cite Hangitt

If Hangitt helped your work, please cite it:

> Chowdhury, B. (2026). *Hangitt: an offline tool for documenting,
> scoring and optimising vapour-diffusion crystallisation plates*
> (Version 1.2.1) [Software]. https://doi.org/10.5281/zenodo.25753807

```bibtex
@software{chowdhury_hangitt_2026,
  author  = {Chowdhury, Bonodip},
  title   = {Hangitt: an offline tool for documenting, scoring and
             optimising vapour-diffusion crystallisation plates},
  year    = {2026},
  version = {1.2.1},
  url     = {https://github.com/hangitt-app/hangitt},
  orcid   = {0009-0002-2475-5873},
  doi     = {10.5281/zenodo.25753807}
}
```

Author ORCID: [0009-0002-2475-5873](https://orcid.org/0009-0002-2475-5873).
Please cite the version you used (DOI: [10.5281/zenodo.25753807](https://doi.org/10.5281/zenodo.25753807);
all versions: [10.5281/zenodo.25753807](https://doi.org/10.5281/zenodo.25753807)).
The same citation is available
inside the app from the **Cite Hangitt** button in the footer.

## License

MIT — see [LICENSE](LICENSE).

Hangitt

Made with ♥ and a little curiosity.
© 2026 · Bonodip Chowdhury
