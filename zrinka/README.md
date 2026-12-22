[ZMAI](../) / ZRINKA

# ZRINKA · Proactive SAP assistant

*Your SAP system doesn't sleep. Neither does Zrinka.*

ZRINKA is a framework for defining and periodically executing AI tasks within SAP. Define the task in natural language, choose an execution frequency and let ZRINKO's tools perform the investigation. Review findings, retain useful knowledge and notify the responsible team when attention is needed.

![ZRINKA cockpit: monitoring plan, approval queue, task configuration and background job analysis](cockpit.webp)

## A real monitoring run in a demo SAP system

ZRINKA reviewed background jobs that ended during the previous 24 hours:

| Finding | Result |
| --- | ---: |
| Job executions reviewed | 608 |
| Finished successfully | 606 |
| Confirmed technical interruptions | 2 |
| Confirmed intentional cancellations | 0 |
| Failed jobs without subsequent successful execution | 0 |

SM21 showed that both jobs changed from Running to Aborted immediately after instance startup. Both later completed successfully with matching job steps and variants. The reason for the instance restart could not be established.

**Finding: Issue — two confirmed technical interruptions; both jobs recovered.**

Instead of merely counting failed jobs, ZRINKA checks the available evidence and whether the problem persists.

## Review and extend the monitoring plan

ZRINKA can run a recurring task that reviews its own monitoring plan, including active tasks and proposals awaiting approval. It identifies gaps, avoids duplicate checks and proposes new tasks with instructions, a reason and a suggested execution frequency.

The administrator decides whether to approve and activate a proposal. ZRINKA does not automatically activate its own proposed tasks.

## Not just SAP Basis

ZRINKA is not limited to system administration. Anything ZRINKO can investigate can become a recurring ZRINKA task, within the available tools and authorizations.

Examples:

- Send a daily sales summary by company code and product group.
- Identify customers whose monthly purchasing volume has decreased by more than 30%.
- Identify materials with declining stock levels and increasing demand.
- Compare actual production quantities with planned quantities.
- Identify deliveries that have not been invoiced within three days.

### A real business analysis in a demo SAP system

ZRINKA compared the most recent seven calendar days of recorded flight bookings (SBOOK, booking date) (26 November–2 December 2026) with the preceding seven days (19–25 November 2026). It examined bookings, cancellations and non-cancelled booking values per airline and currency.

![ZRINKA sales analysis: task run history and findings by airline](sales-analysis.png)

The demo run found that non-cancelled bookings fell from 14,421 to 8,709 (−39.6%) and their EUR value fell from €4.43 million to €2.72 million (−38.7%). All eight airlines exceeded the configured booking-volume (15%) and EUR-value (20%) decline thresholds. None exceeded the cancellation-rate increase threshold of five percentage points.

**Finding: Issue.** The report also noted that the latest recorded booking date was 2 December 2026, 20 days before the check. The result establishes a decline in recorded bookings, not necessarily a decline in actual demand.

### Example task: Weekly inbound order volume

> Count inbound IDocs of message type ORDERS received during the last completed calendar week and compare the count with the preceding completed calendar week, using the SAP system's time zone.
>
> Report both counts, the absolute difference and the percentage change relative to the preceding week.
>
> Return **Issue** if the volume has increased or decreased by more than 20%. Return **No issue** if the deviation is 20% or less. Return **Unknown** if the necessary data is unavailable or the preceding week's count is zero.
>
> Include the comparison periods and enough information for the responsible team to verify the result.

Run this task weekly. For example, a decline from 1,000 to 750 inbound IDocs would be reported as **Issue** (−25%). These figures illustrate the task logic; they are not actual monitoring results.

## Define the task, not the program

- Write task instructions in natural language and configure the schedule, model profile and notification policy.
- Run SAP Basis checks, interface monitoring or business analyses.
- Keep run history, summaries and model usage.
- Allow task memory to retain useful findings between executions.
- Allow ZRINKA to propose additional monitoring tasks. Administrators review and approve proposals before they can be scheduled.
- Receive email notifications based on the configured policy, or run a task on demand.

Each run records its technical execution status separately from its finding: **Issue**, **No issue** or **Unknown**. A task may execute successfully and still identify an operational issue.

ZRINKA ships with ZRINKO. A periodic SAP background job picks up due, active and approved tasks. The job user's authorizations determine which evidence is available.

[Explore ZRINKO](../zrinko/) · [AI tools for SAP (PDF)](../docs/SAP-AI.pdf) · [Deployment and controls](../docs/) · [Request a demo](https://vjekoslav.info/)
