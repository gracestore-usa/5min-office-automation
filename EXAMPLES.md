# Practice with fictional spreadsheets

Paste [tasks.tsv](tasks.tsv) into cell A1 of a blank spreadsheet.

1. In E2, `=COUNTIF(B2:B6,"Done")` returns **3**. Change B3 to Done: **4**. Restore Pending.
2. Put Logistics in F2. In G2, `=SUMIF(A2:A6,F2,C2:C6)` returns **350**.
3. In a clear output range, use `=IFNA(FILTER(A2:C6,B2:B6="Done"),"None")` in Google Sheets or `=FILTER(A2:C6,B2:B6="Done","None")` in Excel. Expected: Logistics/Done/100, Quality/Done/200, Logistics/Done/250.
4. `=UNIQUE(A2:A6)` returns Logistics, Production, Quality in first-occurrence order.
5. Paste [products.tsv](products.tsv) into a separate sheet. Enter P002 in E2. `=IFNA(VLOOKUP(E2,$A$2:$C$4,2,FALSE),"Not found")` returns Sample B; P999 returns Not found.
6. Select A2:A6 and create a conditional formatting rule with `=AND(A2<>"",COUNTIF($A$2:$A$6,A2)>1)`. Logistics and Production rows are highlighted; Quality is not.
7. [quality.tsv](quality.tsv) is a sample weekly report with photo placeholders. Add authorized sample photos, preserve date/time visibility, and verify filters in the exported file.

[한국어 실습](EXAMPLES-KO.md)
