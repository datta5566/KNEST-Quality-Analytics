# KNEST Quality Analytics

A standalone browser-based quality analytics dashboard for manufacturing data.

## Features
- Separate Rejection, Rework, Groove and Overall views
- Unit-wise quantity comparison and Top 10 units
- Monthly, daily and defect-wise charts
- Filters for year, month, unit and date range
- Excel/CSV import (.xlsx, .xls, .csv)
- Downloadable Excel input template
- Export filtered rows to Excel
- Responsive dark black/red management dashboard

## Data columns
Recommended columns: `Date`, `Type`, `Unit`, `Defect`, `Qty`, `Production Qty`.
The importer also recognizes common alternatives such as Unit No, Reason, Rejection Qty, Rework Qty and Groove Qty. If your workbook uses different headings or sheet layouts, upload it so the importer can be adapted to the real files.

## Run
Open `index.html` in a modern browser, or publish the repository using GitHub Pages (Settings → Pages → Deploy from a branch → main → / (root)).

## Notes
- Data is processed locally in the browser; it is not uploaded to a server.
- Imported records are held in the current browser session and are cleared on refresh.
- Chart.js and SheetJS are loaded from public CDNs, so an internet connection is required.
- PPM and rejection-rate calculations are not enabled until the source files provide a consistent production/inspection denominator.

This is a separate project and does not modify the existing PDI dashboard.
