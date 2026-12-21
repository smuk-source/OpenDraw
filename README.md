# OpenDraw

OpenDraw is a chemical structure editor for analytical chemists. It runs in a web browser. It is one HTML file with no build step and no server.

![OpenDraw demo](OpenDraw_demo.gif)

## Run it

* Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
* Or publish the repository with GitHub Pages: **Settings › Pages › Deploy from a branch › `main` / root**.

The app needs no installation and is fully self-contained: it loads nothing from the network, and it works offline. Drawings stay in the browser (local storage). The app sends no data to a server.

## Features

* **Drawing:** bonds, rings, chains, atom labels, abbreviations (Ph, Boc, OMe …), charges, wedges, arrows, brackets, polymer SRU brackets, text.
* **Building:** drag a fragment onto an atom to join them (the target glows green first), Alt+drag to drag a copy, `Ctrl+D` duplicate, `Ctrl+J` join two selected atoms, `Ctrl+E` contract a selection to an abbreviation (Ph, Boc, CO₂H, CF₃ and about 40 more), right-click to expand one, or expand them all at once.
* **Document name:** editable in the Modern top bar, or File › Rename Document. It is used for the export file name.
* **Name lookup:** 117 common compounds, solvents and agrochemicals by name, with aliases (water, DMSO, salt, vitamin C). An unknown name suggests the nearest matches instead of failing as a SMILES error.
* **Button labels:** every icon button carries its name underneath, in both interfaces, so nothing has to be guessed. Turn them off in View › Show Button Labels.
* **Two interfaces:** Classic UI (full tool palette and menus) and Modern UI (simplified).
* **Import:** CDXML, CDX, MOL (V2000/V3000), SDF, RXN, CML, SMILES.
* **Export:** CDXML, MOL V2000/V3000, SDF, RXN, CML, SMILES, SVG, PNG, PDF and the native JSON. Chemistry formats download inside a .zip file.
* **PDF export:** written into the app, with no library.
* **Export with data:** toggles add properties, LC–MS ions, isotope pattern, EI-MS, ¹H and ¹³C NMR spectra and peak lists to SVG, PNG, PDF and SD file exports.
* **Properties:** formula, MW, exact mass, DBE, elemental analysis, descriptors, valence checks.
* **Mass spectrometry (predicted):** ESI adducts for each mobile-phase additive (including ammonium adducts), exact isotope patterns, EI fragmentation (rule-based), ESI neutral losses and diagnostic ions, notes for complex matrices.
* **Degradation (predicted):** likely hydrolysis, thermal, oxidation and photolysis routes, each with the product, its formula, exact mass, mass shift from the parent and the \[M+H]⁺ and \[M−H]⁻ m/z, so the products can be searched for in existing data.
* **NMR (predicted):** ¹H with first-order multiplets at 400 MHz, ¹³C with DEPT-style types. Point at a peak to highlight its atoms in the structure. This also works in the expanded view.
* **Large documents:** structures list, overview map and navigation for crowded files.
* **Copy for agent:** one button copies the whole session as structured Markdown — every structure, every prediction with its confidence label, the session settings and the limits — ready to paste into an AI chat. `Ctrl+Shift+C`.
* **Keyboard shortcuts:** press `?` in the app for the full list. Press `Ctrl+K` for the command palette.

## How sure is each value?

Nothing is measured. Every number comes from the structure. Each card carries one of three labels, and the labels follow the value into copied text and exported files.

|Label|Meaning|Examples|
|-|-|-|
|**calculated**|Exact arithmetic. Right if the structure is right.|Formula, MW, exact mass, adduct m/z, isotope pattern, TPSA, atom and stereocentre counts|
|**estimated**|A model with a known typical error, measured against real data.|logP (±0.7), pKa (±1), ¹H shifts (±0.3 ppm), ¹³C shifts (±5 ppm)|
|**rule of thumb**|A rule read from the structure. It can be wrong for your compound.|Water solubility, EI fragments, ESI losses, stability notes, class guesses, suggestions|

A feature marked **beta** is still being tried out.

## Repository contents

|File|Description|
|-|-|
|`index.html`|The complete application|
|`README.md`|This file|
|`OpenDraw_demo.gif`|Demo animation shown at the top of this file|
|`THIRD-PARTY-NOTICES.txt`|SIL Open Font Licence 1.1 for the embedded Inter font|

## Licence

The embedded Inter font is used under the SIL Open Font Licence 1.1; see `THIRD-PARTY-NOTICES.txt`.

No licence is granted for the OpenDraw code.

