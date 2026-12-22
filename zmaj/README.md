[ZMAI](../) / ZMAJ

# ZMAJ · The SQL Workbench for SAP

**It's a tool. It helps. It works. No BS whatsoever.**

An interactive SQL and ABAP workbench running directly within SAP. Start transaction `ZMAJ` in SAP GUI. No language model is required.

[Product overview (PDF)](../docs/ZMAJ.pdf) · [Request a demo](https://vjekoslav.info/)

![Zmaj SQL editor with two ALV result grids, statement history and the SBOOK field chooser](workbench.jpg)

## Interactive SQL execution

On a development system with SAP flight demo data, run both statements. Then highlight the second one to try a different booking filter.

```sql
SELECT * FROM scarr;

SELECT carrid, connid, fldate, bookid, customid
  FROM sbook
 WHERE carrid = 'LH';
```

Execute up to 10 statements in one run, or select just the SQL you want to execute. The statement history preserves original formatting and comments in a local file.

The Field Chooser shows Data Dictionary names and descriptions; insert one field or several at the cursor position. Use the WHERE Condition Builder to define ranges with familiar SAP selection options.

## JOIN GROUP WHERE HAVING ORDER

*Bad English but good SQL.*

Join multiple tables, group and aggregate results, and filter and sort aggregated data.

![Three-table Open SQL join with WHERE, GROUP BY, HAVING and ORDER BY, and its ALV result](joins.png)

## Modern ABAP SQL

ZMAJ supports both classic Open SQL and modern ABAP SQL, including calculated columns, SQL functions, CASE expressions and advanced analytical queries. Result structures and types are determined automatically. Available SQL features, including window functions, depend on the underlying ABAP release.

```sql
SELECT carrid,
       connid,
       fldate,
       seatsmax,
       seatsocc,
       seatsmax - seatsocc AS available,
       CASE
         WHEN seatsocc = seatsmax THEN 'FULL'
         WHEN seatsocc = 0 THEN 'EMPTY'
         ELSE 'AVAILABLE'
       END AS status,
       CAST( seatsocc AS FLTP ) /
       CAST( seatsmax AS FLTP ) * CAST( 100 AS FLTP ) AS occupancy
  FROM sflight
 WHERE seatsmax > 0
 ORDER BY occupancy DESCENDING;
```

![Modern ABAP SQL in Zmaj with calculated columns, CASE expressions and type conversions, displayed in an ALV grid](modern-abap-sql.jpg)

## Native SQL

*Utere, sed ne abutere.*

Execute database-specific SELECT statements through `EXEC`, including queries against database-specific functions and system views. Secondary database connections can be configured in transaction DBCO.

![Native SQL in Zmaj on Microsoft SQL Server using CAST, RANK, SUM OVER and LAG](native-sql.png)

Native SQL is SELECT-only and has a dedicated authorization object. There are no SAP table-level authorization checks or automatic client handling in this mode.

## Interactive ABAP

*Not every task deserves a Z-program. Just start computing.*

Test code snippets, function modules and classes immediately without creating a permanent ABAP report, assigning a package or opening a transport request.

![Zmaj ABAP editor invoking the standard SPELL_AMOUNT function module](inline.png)

![Classical ABAP list output showing the amount in words](abap-output.png)

Build handy ad hoc utilities with standard ABAP classes such as `CL_DEMO_INPUT` and `CL_DEMO_OUTPUT`.

![Interactive ABAP utility requesting an airline and displaying its routes](ad-hoc.png)

ABAP mode also supports ALV output and background execution.

## From query to report

*'Cause sometimes a query deserves a Z-program.*

Open **Report Wizard** from the results grid. Start with the query, columns, sort order and filters you already chose. Pick the fields to expose on the selection screen, then preview the source or generate a report in DEV.

| Pick the fields | Give users a selection screen |
| --- | --- |
| ![CARRID and FLDATE selected in Report Wizard](wizard.png) | ![Generated report with Airline, Flight Date and Cancelation flag ranges](report.png) |

![ALV result of the generated Bookings ABAP report](grid.png)

Standard ABAP source code, standard selection screens, standard SAP transports. **No SQVI-like BS.**

## Data maintenance and portability

ZMAJ also supports authorized ALV grid editing, INSERT, UPDATE and DELETE statements, and INSERT script generation to transfer selected data between systems and clients. Review permissions for data changes, Native SQL and ABAP execution separately.

---

**Your data. Your code. Your tools.**

*Less bureaucracy. More computing.*

[ZMAJ – The SQL Workbench for SAP · Product overview (PDF)](../docs/ZMAJ.pdf) · [Explore ZRINKO](../zrinko/) · [Request a demo](https://vjekoslav.info/)
