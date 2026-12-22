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
