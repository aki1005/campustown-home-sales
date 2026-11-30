# College-Town Home Sales Explorer

Explore home sales across 18 cities and 11 university campus areas. The site answers ten
questions about sale prices, price trends, days on market, property taxes, bedroom counts,
monthly sales, and distance to campus. Its interactive dashboard also supports filters,
location comparisons, a map, and sortable results.

**Live site:** https://aki1005.github.io/campustown-home-sales/

## Data and methods

The site reads `data/college_town_home_sales.csv` and computes its statistics in the browser.
Unless a question explicitly uses all rows, price analyses include sales from $10,000 through
$5,000,000, inclusive. Days on market is `contract_date - list_date`; records missing either
date are excluded. Rows are keyed by `listing_id`, not deduplicated by street address.
See [the data description sheet](docs/data_description_sheet.md) for the source, column
definitions, and data-quality notes.

## Built with

Plain HTML, CSS, JavaScript, and SVG charts, developed with GitHub Copilot as the coding agent.
GitHub Pages publishes the repository root through the workflow in
`.github/workflows/pages.yml`.

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation
Center for Business Emerging Technologies. Data collected March 2026.
