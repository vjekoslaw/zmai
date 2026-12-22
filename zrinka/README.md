[ZMAI](../) / ZRINKA

# ZRINKA · Proactive SAP monitoring

*Your SAP system doesn't sleep. Neither does Zrinka.*

Schedule recurring SAP investigations and business analyses in plain language. Review findings, retain useful knowledge and notify the responsible team when attention is needed.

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

ZRINKA is not limited to system administration. Schedule business-oriented checks on SAP data: sales volumes, order intake, interface traffic, booking statistics or other operational indicators.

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

[Explore ZRINKO](../zrinko/) · [Deployment and controls](../docs/) · [Request a demo](https://vjekoslav.info/)
