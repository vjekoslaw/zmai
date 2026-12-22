[ZMAI](../) / Technical overview

# How ZMAI works in SAP

The tools run in classic ABAP and SAP GUI. The model endpoint is configured separately. An SAP team can start with one report, choose which users can access it and decide where the model runs.

| Component | What runs in SAP | Dependencies |
| --- | --- | --- |
| [ZMAJ](../zmaj/) | Classic Open SQL, modern ABAP SQL, Native SQL, ALV results, inline ABAP and report generation | Standalone |
| [ZALVY](../zalvy/) | Report context, grid operations, model adapters and usage monitoring | Configured model endpoint |
| [ZRINKO](../zrinko/) | Interactive investigation using SAP tools | ZMAJ and ZALVY |
| [ZRINKA](../zrinka/) | Task scheduling, execution history and notifications | Included in ZRINKO |

## Shared execution architecture

Application logic and tool execution reside in SAP. SAP initiates communication with the configured model endpoint; no inbound access to SAP is required.

![ZMAI architecture: Zrinka schedules Zrinko investigations; Zrinko uses Zmaj for SQL; Zrinko and Zalvy share an AI framework with Tralala monitoring and connect to a configured LLM through HTTP / SM59](ZMAI-architecture.png)

[Vector diagram (SVG)](ZMAI-architecture.svg)

## What happens when you ask a question?

1. SAP prepares the question, relevant context and available tool descriptions.
2. The model can ask for a tool call, such as grouping report rows by currency.
3. ABAP checks the request, runs the permitted operation and returns the result to the model.
4. The model can request another step or provide an answer. Configured limits bound the number of model steps and tool calls.

## What leaves SAP?

Prompts, selected data, source excerpts and tool results can reach the configured endpoint. With OpenAI or OpenRouter, that can take data outside the customer environment. A compatible model hosted on internal infrastructure through Ollama can keep the exchange in-house.

Review the data each tool can return before enabling it. Technical table permissions do not cover every business authorization. Do not assume automatic masking of sensitive fields.

## What can administrators review?

**TRALALA**, the usage cockpit in ZALVY, tracks requests, failures, response times and reported token counts by user, profile and model. A useful first check is to compare model calls per request across profiles. Token counts alone do not establish the amount billed by a provider.

## Selected presentation slides

- [ZMAJ – The SQL Workbench for SAP · 28 slides (PDF)](ZMAJ.pdf) covers the current SQL and ABAP workbench, modern ABAP SQL, data maintenance, query assistance, Native SQL, interactive ABAP execution and the Report Generator.
- [AI Tools for SAP · 21 slides (PDF)](SAP-AI.pdf) covers ZMAJ, ZALVY, ZRINKO, recurring AI tasks with ZRINKA, TRALALA, shared execution architecture, deployment and operational controls.

For a demo or to discuss compatibility with your SAP release, [contact me](https://vjekoslav.info/).
