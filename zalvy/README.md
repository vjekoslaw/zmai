[ZMAI](../) / ZALVY

# ZALVY · Ask the report you already have open

**What changed on flight AA 0017?** In this SAP flight demo, the fare and seat capacity stay the same while recorded occupancy falls from 96.2% to 20.3%. ZALVY identifies the date of the change and shows the counts behind the percentages alongside the report.

![ZALVY compares occupied seats and capacity before and after the change in the flight report](analysis.jpg)

The report shows a change in recorded bookings. To find out whether demand changed or the data is incomplete, the next step is to check the source records.

## Ask for a different view

> Group by flight date and sum booking total. Update grid.

![ALV grid grouped by date with a subtotal after each group and the request visible on the right](subtotals.jpg)

ZALVY can filter, sort, select rows, change visible columns and add subtotals. These actions change the view while preserving the underlying business records. You can undo the view change.

| Try asking | What to check in the report |
| --- | --- |
| Which five customers have the highest revenue in EUR? | The currency filter and totals per customer |
| Select overdue items above EUR 10,000. | The highlighted rows and due dates |
| How many distinct customers remain after filtering? | The count for the current view |

## Bring it to an existing report

Use `ZCL_ZALVY_GRID` in selected reports or assess a shared enhancement for existing `CL_GUI_ALV_GRID` instances. ZALVY runs independently of ZMAJ. Administrators select model profiles and monitor usage in **TRALALA**, the ZALVY usage cockpit.

[How data reaches the model](../docs/) · [AI integration slides (PDF)](../docs/SAP-AI.pdf) · [Request a demo](https://vjekoslav.info/)
