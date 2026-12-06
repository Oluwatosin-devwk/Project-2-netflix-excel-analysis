# Project-2-netflix-excel-analysis
# Netflix Content Analysis (Excel)

## Objective
Explore Netflix's catalogue to understand the mix of content, when titles were added, and which ratings dominate.

## Dataset
Kaggle, *Netflix Movies and TV Shows*: 7,787 titles with type, cast, country, date added, release year and rating.

## Tools
Excel: Tables, formulas, PivotTables, PivotCharts

## Data Cleaning
- Kept an untouched `raw data` sheet and worked on `clean data`.
- Filled blanks with "Unknown": director (2,391), cast (719), country (509).
- Checked `show_id` for duplicates: none found. Repeated titles were kept, as they can be different releases.
- Fixed two shifted rows that put wrong values in `type`.
- Converted `date_added` to real dates and built a `Year added` column.

## Key Findings
- **Content mix:** 5,377 movies (69.1%) and 2,410 TV shows (30.9%).
- **Peak year added:** 2019 (2,153 titles), then 2020 (2,009) and 2018 (1,685).
- **Top ratings:** TV-MA (2,863), TV-14 (1,931) and TV-PG (805). Mature and teen content dominates.
- **Release years:** most titles were released from 2013 onwards.

## Limitations
- 11 titles have no date added, so they are excluded from the yearly trend.
- 2021 is a partial year.
- Country analysis was not completed, because many titles list several countries in one cell.

## Skills
Data cleaning, COUNTBLANK, IF/IFERROR, date handling, PivotTables, charts

## Files
- `netflix_analysis.xlsx`: workbook with raw data, clean data and pivots
