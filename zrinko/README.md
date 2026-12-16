[ZMAI](../) / ZRINKO

# ZRINKO · Investigate your SAP system

**What does this custom application actually do?** Ask in SAP GUI. ZRINKO can inspect active ABAP source, look up Dictionary definitions and follow where-used references. The activity pane shows which tools it called and what it looked up.

![ZRINKO explaining the ZALVY application, with Dictionary and source lookups in the activity pane](investigation.png)

In this example, ZRINKO investigates ZALVY itself. The answer identifies the configuration and usage transactions. The activity pane shows a lookup of `ZALVY_PROFILE` and a request for the source of `ZCL_ZALVY_ALV_ALLY`.

## Follow a field from symptom to source

> Why does BKPF-XBLNR contain a purchase order number?

1. **Find candidates.** Ask which custom programs reference the field and which statements appear to write it.
2. **Read the surrounding code.** Ask for the assignment, the conditions that lead to it and the name of the program or include.
3. **Check the evidence.** Compare an affected document with a known good one using authorized reads. A reference in source code alone cannot prove which path ran for a particular document.

Other starting points include failed background jobs, system log entries and workload statistics. The answer depends on the records still available and the SAP user's permissions.

ZRINKO uses ZALVY for model access and ZMAJ for SQL. The agent's Open SQL tool accepts SELECT queries. Manual editing and ABAP execution in ZMAJ are separate capabilities.

[Schedule a recurring check with ZRINKA](../zrinka/) · [Architecture](../docs/) · [Request a demo](https://vjekoslav.info/)
