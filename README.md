# ZMAI 🐉

**SQL, ABAP and AI tools for SAP GUI.**

**Practical tools. No BS whatsoever.**

## ZMAJ – The SQL Workbench for SAP

An interactive SQL and ABAP workbench running directly within SAP. Designed for developers, consultants and technical power users. No AI service or language model required.

- Classic Open SQL, modern ABAP SQL and Native SQL
- Execute multiple SQL statements with separate ALV result grids
- Statement history, Field Chooser and WHERE Condition Builder
- Authorized data maintenance and INSERT script generation
- Interactive ABAP execution, including background processing
- Generate standard ABAP reports directly from SQL queries

[![ZMAJ SQL editor with ALV results, statement history and the Data Dictionary field chooser](zmaj/workbench.jpg)](zmaj/)

[**Explore ZMAJ**](zmaj/) · [Product overview (PDF)](docs/ZMAJ.pdf)

## AI tools

### [ZALVY – AI assistant for ALV](zalvy/)

Analyze existing ALV data using natural language. Sort, filter, group, calculate totals and change the grid layout interactively.

[![ZALVY assistant alongside an ALV grid with subtotals by flight date](zalvy/subtotals.jpg)](zalvy/)

### [ZRINKO – SAP technical consultant](zrinko/)

Investigate SAP data, ABAP source code, configuration and technical problems using an AI agent with SAP tools.

[![ZRINKO investigating the ZALVY application with ABAP source and Data Dictionary lookups](zrinko/investigation.png)](zrinko/)

### [ZRINKA – Proactive assistant](zrinka/)

Define recurring AI tasks in natural language and execute them automatically within SAP using ZRINKO's tools. Schedule business analyses, operational checks and SAP Basis monitoring, retain task-specific memory and notify users according to configured rules. ZRINKA can even review its own task plan and propose new tasks for human approval.

[![ZRINKA monitoring cockpit with scheduled tasks, approval queue, task instructions and background job analysis](zrinka/cockpit.webp)](zrinka/)

## Technical overview

ZMAJ and ZALVY can run independently. ZRINKO uses both; ZRINKA ships in the ZRINKO package.

For AI-enabled tools, configure OpenAI, OpenRouter or a compatible model on your own Ollama server.

[![ZMAI architecture: Zrinka schedules Zrinko investigations; Zrinko uses Zmaj for SQL; Zrinko and Zalvy share an AI framework with Tralala monitoring and connect to a configured LLM through HTTP / SM59](docs/ZMAI-architecture.png)](docs/)

[Architecture, data flow and access controls](docs/) · [AI integration slides (PDF)](docs/SAP-AI.pdf)

## Access and demos

This public catalogue contains product guides, screenshots and presentations. The ABAP source repositories are private. For a walkthrough or evaluation, [contact me](https://vjekoslav.info/).
