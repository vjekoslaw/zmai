# ZMAI 🐉

**From Open SQL to agentic AI in SAP GUI**

ZMAI brings together four ABAP tools by [Vjekoslav Begović](https://vjekoslav.info/). Write a query, explore an ALV report, investigate a custom program or schedule a check to run before the working day starts.

| What do you want to do? | Start here |
| --- | --- |
| “I need this query as a report that Finance can run every month.” | [**ZMAJ** · SQL and ABAP workbench](zmaj/) |
| “Group the rows by flight date and subtotal the bookings.” | [**ZALVY** · AI assistant for ALV](zalvy/) |
| “Which custom programs populate this field?” | [**ZRINKO** · SAP investigation](zrinko/) |
| “Check last night’s jobs and tell me which failures need attention.” | [**ZRINKA** · Scheduled monitoring](zrinka/) |

## See the result in the grid

> Group by flight date and sum booking total. Update grid.

ZALVY sorts the flights and inserts a subtotal for each date. The yellow rows are part of the SAP grid. You can inspect the individual flights or undo the layout change.

[![ZALVY shows the request alongside an ALV grid with yellow subtotal rows for each flight date](zalvy/subtotals.jpg)](zalvy/)

## From a one-off query to a daily check

Suppose a support team wants to know why bookings dropped. **ZMAJ** lets a developer join flight and booking data. **ZALVY** helps a report user compare occupancy by date. **ZRINKO** can inspect the ABAP that supplies the figures. Once the team knows what to watch, **ZRINKA** can repeat the check on a schedule.

Each tool has its own entry point. ZMAJ runs without an LLM. ZALVY can run independently. ZRINKO uses both, and ZRINKA ships in the ZRINKO package.

## Technical overview

ABAP runs the tools in SAP. The configured model receives the question, selected context and tool results. Choose OpenAI, OpenRouter or a compatible model on your own Ollama server.

[Architecture, data flow and access controls](docs/) · [AI integration slides (PDF)](docs/SAP-AI.pdf) · [Classic ZMAJ walkthrough (PDF)](docs/ZMAJ.pdf)

## Access and demos

This public catalogue contains product guides, screenshots and presentations. The ABAP source repositories are private. For a walkthrough or evaluation, [contact Vjekoslav Begović](https://vjekoslav.info/) with the product you want to try and the SAP task you have in mind.
