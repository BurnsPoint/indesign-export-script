# InDesign Multi-Format Export Script

## Files
- `export-open-doc-formats.jsx` - ExtendScript for Adobe InDesign.

## What It Exports
For each page in the active document, the script creates:
- PDF (Print) using preset `PRINT` -> format `NOBLEED`
- PDF (Print) using preset `PRINT_BLEED` -> format `BLEED`
- PDF (Interactive) -> format `WEB`
- PNG (High quality, 150 dpi, non-transparent) -> format `PNG@150`
- PNG (High quality, 300 dpi, non-transparent) -> format `PNG@300`

## Output Structure
Exports are written next to the INDD file (or Desktop if the document is unsaved), inside:
- `_exports/{Document Name}/NOBLEED/`
- `_exports/{Document Name}/BLEED/`
- `_exports/{Document Name}/WEB/`
- `_exports/{Document Name}/BINDERS/` (when binder rows are present)
- `_exports/{Document Name}/PNG/` (contains both `PNG@150` and `PNG@300`)

Only the folders for enabled export formats are created. The `PNG` folder is created if either `PNG150` or `PNG300` is enabled.

For a full export, if `_exports/{Document Name}` already exists when you click `Continue`, it is archived at:
- `_exports/_ss/moved_{Datetime}/{Document Name}`
before the new export starts.

Filename format:
`{Document Name}-{Format}-{Page number}.{extension}`

Example:
`MyBrochure-PNG@300-12.png`

## Optional CSV Page Settings
If a settings CSV exists next to the INDD file, each row controls one page (row 1 = page 1, row 2 = page 2, etc.).

When several INDD files are in the same folder, use document-specific CSV files. The script checks for settings in this order:
- `{Document Name}_indd_export_settings.csv`
- `indd_export_settings_{Document Name}.csv`
- `{Document Name}.csv`
- `indd_export_settings.csv`

The shared `indd_export_settings.csv` remains the fallback if no document-specific CSV exists.

Column 1 rules:
- `0` -> do not export that page
- leading `/` -> do not export that page
- leading `#` -> do not export that page (the row still corresponds to its page)
- non-empty text -> use that text instead of page number in filename suffix
- empty -> use the actual page number (default behavior)

Column 2 rules:
- `p` -> append the page dimensions in millimeters as `-WIDTHxHEIGHT`
- empty -> do not append dimensions

The included `indd_export_settings.csv` is an example for a six-page document. Adjust the rows for your document before using it: each page row keeps its position even when that page is skipped. For example:
- `Cover,p` exports the page with `Cover` as its filename suffix and appends its dimensions.
- `,p` exports the page with its page number as the suffix and appends its dimensions.
- `#Draft,p` skips that page, keeping its settings in the CSV for later.

Other example rows:
- `PageOneName,p`
- `0,`
- `/PageOneName,p`
- `#PageOneName,p`
- `,p`
- `FORMATS,NOBLEED|WEB|PNG300`

When any page is skipped with `#` or `/`, existing export folders and other files are kept in place. Only files that the new export will overwrite are copied to the archive. If no files will be overwritten, no archive is created.

Example output:
- `{Document Name}-{Format}-PageOneName-430x452.pdf`

If the CSV file is missing, all pages export with default page-number suffixes.

## Optional Global Format Row
A `FORMATS` CSV row can be used to set formats for the whole export. Place it after the page settings and before any binder rows:
- `FORMATS,NOBLEED|WEB|PNG300`

Accepted format tokens:
- `NOBLEED`
- `BLEED`
- `WEB`
- `PNG150`
- `PNG300`

If the `FORMATS,...` row is missing, the default is all formats.

## Multi-page Binder PDFs

Add one row per binder beneath the `FORMATS` row. Column 1 is the binder name, column 2 contains space-separated document page positions in the desired order, and optional column 3 can be `no_prefix`:

```csv
FORMATS,NOBLEED
northwest-staging,2 1 3,no_prefix
interim_plan,1 9 16 24
```

These produce `BINDERS/northwest-staging.pdf` and `BINDERS/{Document Name}-interim_plan.pdf`. Binder PDFs use the `PRINT` preset (the same as NOBLEED), regardless of the enabled per-page formats. Page positions start at 1 and refer to the document physical page order, even when page labels differ. Binder pages can include pages skipped from individual exports. Empty rows and rows whose names start with `#` or `/` are ignored. Column 4 is reserved and does not change the filename; the binder name has no automatic suffix.

## Confirmation Dialogs
- Before export starts, a confirmation dialog shows:
  - export location
  - pages to export
  - formats and binder count to export
- Choose `Continue` to proceed or `Cancel` to stop.
- Choose `Create Dummy CSV` to create `{Document Name}_indd_export_settings.csv` beside the saved INDD file. It contains one `,` row per page (default page suffix, no dimensions) and a final `FORMATS,NOBLEED|BLEED|WEB|PNG150|PNG300` row. Existing files are preserved. After creation, the dialog closes; edit the CSV and rerun the script to load it. Unsaved documents must be saved first.
- At completion, a dialog includes an `Open Export Folder` button.

## Install
1. Copy `export-open-doc-formats.jsx` to your InDesign Scripts folder:
   - In InDesign: `Window > Utilities > Scripts`
   - Right-click `User` and choose `Reveal in Finder` (macOS) or `Reveal in Explorer` (Windows)
   - Put the `.jsx` file in that folder

## Use
1. Open your InDesign document.
2. In the Scripts panel, double-click `export-open-doc-formats.jsx`.
3. Wait for the completion alert, then check the output folders.

## Notes
- Required PDF export presets must exist in InDesign: `PRINT` and `PRINT_BLEED`.
