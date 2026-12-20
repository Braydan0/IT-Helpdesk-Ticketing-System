# Final validation notes

**Project:** IT Helpdesk Ticketing System  
**Final check date:** 20 December 2026  
**Workbook:** [IT Helpdesk Ticketing System - Corrected.xlsx](../01%20-%20Excel%20Workbook/IT%20Helpdesk%20Ticketing%20System%20-%20Corrected.xlsx)

## Original testing

The [original test evidence report](04%20-%20Test%20Evidence.docx) records seven manual functional checks on 16 December 2026 with seven reported passes and no reported failures. The [original captures](Original%20Screenshots) show that earlier workbook version. They have been retained unchanged; the earlier chart ranges included breakdown totals and were subsequently corrected.

## Corrected workbook checks

| Check | Observed result |
| --- | --- |
| Package integrity | ZIP integrity and XML parsing passed; internal relationships resolved. |
| Workbook layout | All four worksheets, both tables and three charts were retained. |
| Ticket ID coverage | Formula verified in every prepared row (rows 2–101); test entries in rows 6, 15 and 101 produced HD-1005, HD-1014 and HD-1100. |
| Dropdown and date rules | Five dropdown rules and two date-validation rules cover all 100 prepared input rows. |
| Original sample calculations | Three tickets: one Open, one In Progress, one Pending; priority and issue category totals each equal three. |
| Recalculation | Three temporary records (Open, High, Hardware) increased total tickets to six, Open to four, High to three and Hardware to four. Temporary records were not saved. |
| Chart ranges | All three charts exclude the summary totals; category and value caches match the corrected ranges. |
| Excel 2016 opening | Project owner confirmed the corrected workbook opened successfully. |
| Excel 2016 user checks | After being asked to test ID generation, dropdowns, dashboard updates and charts, the project owner reported that all were working. |

The technical and recalculation checks were performed on the corrected file using a spreadsheet checker; the Excel 2016 checks were confirmed separately by the project owner. Current images in the Screenshots folder are rendered previews of the corrected workbook, not new application screenshots.

**Scope:** The workbook is a portfolio demonstration with 100 prepared ticket rows and row-position-based Ticket IDs; it is not a production-grade ticketing database.
