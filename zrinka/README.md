[ZMAI](../) / ZRINKA

# ZRINKA · Schedule an SAP investigation

**Which overnight jobs still need attention this morning?** A failed job may already have completed on a retry. ZRINKA can run the same investigation on a schedule, keep a history of the findings and notify the responsible team.

## A task you could give ZRINKA

> Every weekday morning, review failed jobs since the previous successful check. Read the job logs and look for a later successful run of the same job. Compare the program and variant before treating a retry as a match. List unresolved failures first. If the evidence is incomplete, say what is missing.

The administrator sets the schedule, model profile and notification policy in SAP. The task prompt describes what to investigate.

### Example of a morning summary

*Illustrative data*

| Job | Finding | Follow-up |
| --- | --- | --- |
| Invoice export | The log reports a missing input file. No successful retry was found. | Check file delivery with the interface team. |
| Stock reconciliation | The same program and variant completed on a later run. | Confirm the expected output was produced. |

## Keep the evidence with the task

Each run records its technical status separately from the finding. A check can finish successfully and still report **Issue**. **Unknown** means the available evidence was insufficient.

The cockpit keeps run history, summaries and model usage. Administrators can enable task memory, review proposed tasks before activation and choose whether scheduled runs should send email. A task can also run on demand.

ZRINKA ships with ZRINKO. A periodic SAP background job picks up due, active and approved tasks. The job user's authorizations determine which evidence is available.

[Explore ZRINKO](../zrinko/) · [Deployment and controls](../docs/) · [Request a demo](https://vjekoslav.info/)
