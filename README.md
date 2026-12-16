# KNEST Quality Analytics

A standalone, browser-based quality analytics dashboard for the KNEST manufacturing quality registers.

## Supported workbook
The importer recognizes `REJECTION`, `REWORK`, `GROOVE`, and `Site rejection` sheets. It detects the header row, including the Site rejection register's lower header row. The `ALL` sheet is used only as a fallback when separate category registers are absent, preventing duplicate counting.

## Analysis filters
Use any filter independently or combine several:
- Year and month
- Unit / manufacturing unit
- Location / plant
- Operation / process
- Reason / defect
- From date and to date
- Item / part
- IPO
- Barcode
- Project code / project name

## Dashboard views and reports
- Overall, Rejection, Rework, Groove and Site Rejection
- Unit-wise quantity, month-wise trend, operation-wise analysis
- Reason / defect-wise analysis, location-wise split and date-wise trend
- Unit performance summary and detailed record explorer
- Export filtered detail records or unit summary to Excel

## Data handling
- Recognizes the source workbook's headings, including `WIDHT` as a source spelling for Width.
- Trims unit/location values and normalizes common Inhouse/Outside case variations.
- Reason and operation labels are displayed in uppercase; differently worded defect descriptions are not automatically merged.
- Unusual years outside 2020–2035 and unreadable dates are flagged. Dates are not silently corrected; original rows remain available when no date filter is applied.
- The dashboard does not modify the source workbook.
- Data is processed in the browser and remains in the current browser session. Refreshing the page clears imported data.

## Run / publish
Open `index.html` in a modern browser, or enable GitHub Pages: Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Technical notes
- Chart.js and SheetJS are loaded from public CDNs; an internet connection is required.
- PPM calculations require a reliable production / inspection quantity denominator. The dashboard does not invent one.
- This is a separate project and does not modify the existing PDI dashboard.

## Complete Excel presentation report

The dashboard now includes separate defect-wise charts for Rejection, Rework, Groove, and Site Rejection. Use **Download Full Excel Report** to export the current filtered view as a multi-sheet workbook containing an executive summary, filtered records, unit/month/operation summaries, separate defect sheets, a copy-ready chart-data sheet, and embedded dashboard graph images. Use **Presentation / Print PDF** to open the browser print dialog and save the current dashboard as PDF.
