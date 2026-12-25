# data-notes

Small notes on cleaning and reshaping data. I mostly live in spreadsheets, and I am slowly moving the repetitive parts into scripts.

## Spreadsheet tricks I actually use

| Task | How |
|---|---|
| Look up a value from another sheet | `XLOOKUP` (or `INDEX` + `MATCH` on older versions) |
| Remove duplicates but keep the first | sort, then `COUNTIF` helper column |
| Split "City, Country" | Text to Columns, or `TEXTSPLIT` |

## Rules of thumb

- Keep raw data on its own sheet and never edit it by hand.
- One row = one record. One column = one thing.
- Dates as real dates, not text.

## Next

Trying the same cleanups in pandas and writing down where it is easier and where it is not.
# data-notes
Notes on cleaning and reshaping data, spreadsheets first.

## 2026-12-25

- 整理了一份 CSV 清洗的常用步骤：去重、空值处理、日期格式统一。
- 工具：pandas 的 drop_duplicates 和 to_datetime 很好用。
