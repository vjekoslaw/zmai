[ZMAI](../) / ZMAJ

# ZMAJ · SQL and ABAP workbench

**Run several queries in one editor, keep their results on screen and turn a useful query into an ABAP report.** Start transaction `ZMAJ` in SAP GUI. No language model is required.

![SQL editor, two ALV result grids, query history and the SBOOK field chooser](workbench.jpg)

## Compare two result sets

On a development system with SAP flight demo data, run both statements. Then highlight the second one to try a different booking filter.

```sql
SELECT * FROM scarr WHERE carrid = 'AA' OR carrid = 'AB';
SELECT * FROM sbook WHERE carrid = 'AA';
```

The field chooser shows Dictionary names, keys and descriptions as you type. Use the condition builder for ranges, and recall a statement from history when the same question comes up again.

## Modern ABAP SQL

ZMAJ supports both classic Open SQL and modern ABAP SQL, including calculated columns, SQL functions, CASE expressions and advanced analytical queries. Result structures and types are determined automatically. Available SQL features, including window functions, depend on the underlying ABAP release.

Execute up to 10 statements in one run, or select just the SQL you want to execute. The statement history preserves original formatting and comments in a local file.

## Try a few lines of ABAP

In ABAP mode, `alv it.` displays an internal table. The example below finds bookings for carriers whose currency is not EUR.

![ABAP editor with a NOT EXISTS query and the ZMAJ ALV macro](inline.png)

![Booking records displayed in the resulting ALV grid](grid.png)

## “Can we run this ourselves every month?”

Open **Report Wizard** from the results grid. Start with the query, columns, sort order and filters you already chose. Pick the fields to expose on the selection screen, then preview the source or generate a report in DEV.

| Pick the fields | Give users a selection screen |
| --- | --- |
| ![CARRID and FLDATE selected in Report Wizard](wizard.png) | ![Generated report with Airline and Flight Date ranges](report.png) |

ZMAJ also supports background execution, INSERT script generation and authorized grid editing. Native SQL through `EXEC` supports database-specific SELECT statements and secondary database connections configured in DBCO. Native SQL has separate authorization checks, no SAP table-level authorization checks and no automatic client handling. Review permissions for data changes, Native SQL and ABAP execution separately.

*Zmaj means dragon in Croatian. The classic screenshots show the original name, Dragon for SAP.*

[ZMAJ – The SQL Workbench for SAP · Product overview (PDF)](../docs/ZMAJ.pdf) · [Explore ZRINKO](../zrinko/) · [Request a demo](https://vjekoslav.info/)
