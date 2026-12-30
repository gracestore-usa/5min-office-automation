---
name: office-automation
description: Automate Excel and Google Sheets tasks including status counts, conditional totals and filters, distinct lists, code lookups, duplicate highlighting, and weekly quality reports with photos. Preserve source data and verify spreadsheet results.
---

# Five-Minute Office Automation

Respond in the user's language. Confirm the actual spreadsheet app, version, header row, ranges, and data types before proposing or applying formulas. Preserve existing rows, formulas, merged cells, filters, hidden tabs, images and formatting unless the user requests a change. If the available editor cannot preserve these features, make a separate edited copy rather than overwriting the original.

## Spreadsheet recipes

Adapt the example ranges and labels to the real data.

| Task | Recipe | Check |
|---|---|---|
| Count completed tasks | `=COUNTIF(B2:B6,"Done")` | Change one Pending row to Done; count increases by one |
| Total for a department | `=SUMIF(A2:A6,E2,C2:C6)` | Compare against a manual sum |
| Extract matching rows | Sheets: `=IFNA(FILTER(A2:C6,B2:B6="Done"),"None")`; Excel: `=FILTER(A2:C6,B2:B6="Done","None")` | Exclude other statuses; test no matches |
| Distinct list | `=UNIQUE(A2:A6)` | Check repeat and blank values |
| Code lookup | `=IFNA(VLOOKUP(E2,$A$2:$C$6,2,FALSE),"Not found")` | Test a known and unknown code; key column must be leftmost |
| Duplicate formatting | Apply to A2:A6 with custom formula `=AND(A2<>"",COUNTIF($A$2:$A$6,A2)>1)` | Duplicates highlighted; blanks excluded |

FILTER and UNIQUE require a dynamic-array-compatible Excel version or Google Sheets. For older Excel, use filters, advanced filtering or pivot tables as appropriate. Some locales use semicolons rather than commas. Do not assume text dates and numbers are properly typed. Keep spill ranges clear.

## Weekly photo quality reports

- Create Monday–Friday tabs or follow the user's reporting period. Keep past weeks unchanged.
- Example columns: ID, Occurred at, Completed at, Part, Item, Defect, Quantity, Action, Status, Photo. Preserve genuine date/time values, not text where a date is appropriate.
- Match records and photos by confirmed identifiers; mark uncertain matches. Maintain aspect ratio and avoid covering adjacent cells or timestamps. Use row heights and column widths appropriate to the actual file.
- Keep existing filters and comparison sheets. Hide a comparison sheet only when requested; do not delete it. Check the header filter in the exported workbook as well as the source.
- When adding new records, match existing IDs to prevent duplicates. Only update fields the user requested.

## Acceptance checks

1. Compare input and output row counts, unique IDs, totals, and a representative sample against the source.
2. Test normal and edge cases (unknown code, empty results, duplicated values).
3. If supported, recalculate formulas and reopen the exported file to check images and filters. Report what could not be verified.
4. Give copy-ready formulas, exact placement, expected output and any limitations. Never claim to have edited a file if no authorized tool can do so.
5. Do not disclose private work records, share files externally, or purchase services without authorization.

For practice, see [EXAMPLES.md](EXAMPLES.md). Korean instructions: [SKILL-KO.md](SKILL-KO.md).
