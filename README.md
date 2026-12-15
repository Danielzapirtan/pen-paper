# Paper & Type — Code Form

A one-way code editor in a single HTML file: a digital version of a paper programmer's form. Each sheet is a fixed grid of 60 lines × 80 columns, and typing only moves forward — Backspace, Delete, and the cursor keys are disabled, so there are no corrections and no take-backs. Enter starts a new line and Tab indents to the next multiple of 4 columns.

Sheets can be titled and kept in a shelf on the left. **Save sheet** stores them in the browser's `localStorage` (key `paper-and-type-sheets-v1`), so saved sheets survive reloads; unsaved work exists only in the current session. Sheets can also be discarded, after a confirmation prompt. When a sheet fills all 60 lines, start a new one to continue.

## Running it

There are no dependencies and no build step. Open `index.html` directly in a browser, or serve the repository:

```sh
python3 -m http.server 8000
```

Then use `http://localhost:8000/`.

## Structure

Everything — markup, CSS, and JavaScript — lives in `index.html`. The script renders the 60 × 80 cell grid, captures typing through a hidden textarea (so on-screen keyboards work), and validates saved sheets when loading them from `localStorage`.
