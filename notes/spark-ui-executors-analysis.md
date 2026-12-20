# Spark UI – Executors Tab Analysis

**Cluster/run:** `job-659651198109749-run-718034928825333-single_node` (Databricks job cluster, single-node mode)
**Driver added:** 2026-12-21 00:23:20
**Source:** Spark UI → Executors tab screenshot

---

## Summary

The run is healthy: no failed tasks, very little time in garbage collection, and no sign of memory pressure. The main cost is a shuffle of about 1.4 GiB. Wall-clock time is limited by the 4 cores.

---

## Raw metrics

### Summary table

| Row | RDD Blocks | Storage Memory | Disk Used | Cores | Active Tasks | Failed Tasks | Complete Tasks | Total Tasks | Task Time (GC Time) | Input | Shuffle Read | Shuffle Write | Excluded |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Active(1) | 0 | 0.0 B / 4.2 GiB | 0.0 B | 4 | 0 | 0 | 157 | 157 | 17 min (7 s) | 2.8 GiB | 1.4 GiB | 1.4 GiB | 0 |
| Dead(0) | 0 | 0.0 B / 0.0 B | 0.0 B | 0 | 0 | 0 | 0 | 0 | 0.0 ms (0.0 ms) | 0.0 B | 0.0 B | 0.0 B | 0 |
| Total(1) | 0 | 0.0 B / 4.2 GiB | 0.0 B | 4 | 0 | 0 | 157 | 157 | 17 min (7 s) | 2.8 GiB | 1.4 GiB | 1.4 GiB | 0 |

### Executors table

| Executor ID | Address | Status | RDD Blocks | Storage Memory | Disk Used | Cores | Active | Failed | Complete | Total | Task Time (GC) | Input | Shuffle Read | Shuffle Write | Logs | Add Time | Remove Time |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| driver | 10.139.64.4:37411 | Active | 0 | 0.0 B / 4.2 GiB | 0.0 B | 4 | 0 | 0 | 157 | 157 | 17 min (7 s) | 2.8 GiB | 1.4 GiB | 1.4 GiB | Unavailable via Spark UI | 2026-12-21 00:23:20 | – |

---

## What the numbers mean

| Metric | Value | Reading |
|---|---|---|
| Executors | 1 (driver only), 0 dead | Single-node mode. Nothing was lost or decommissioned. |
| Cores | 4 | At most 4 tasks run at once. |
| Tasks | 157 complete, 0 failed | No retries and no failures. |
| Task time (GC) | 17 min (7 s GC) | GC is about 0.7% of task time, so there's no memory pressure. Anything under ~10% is fine. |
| Input | 2.8 GiB | Data read from the source, such as Delta, Parquet or files. |
| Shuffle read / write | 1.4 GiB / 1.4 GiB | Half the input gets shuffled, so there's a wide operation: a join, groupBy, distinct, window or repartition. |
| RDD blocks / storage memory | 0 / 0.0 B of 4.2 GiB | Nothing is cached. None of the memory set aside for caching is used. |
| Disk used | 0.0 B | Nothing is cached on disk. Shuffle spill isn't shown on this page. |

---

## Takeaways

### 1. Total task time is not how long the job took
17 minutes is task time added up across all cores. With 4 cores, the job can't finish in less than about **4–5 minutes**, even if the work splits perfectly.

Compare this to the job run's actual duration (**Go to job run**). If the run took much longer than ~5 minutes, the time went somewhere else, such as:
- work on the driver alone (`collect()`, `toPandas()`, plain Python loops)
- skewed tasks that hold up a stage
- cluster startup or library install time

### 2. The shuffle is the main cost
1.4 GiB of shuffle on a single node is all local disk I/O. Ways to cut it:
- Use a **broadcast join** if one side is small: `broadcast(df)`, or raise `spark.sql.autoBroadcastJoinThreshold`.
- **Filter and select only the columns you need before** the join or aggregation.
- Make sure **AQE** is on (`spark.sql.adaptive.enabled`, on by default in Databricks) so it can merge small shuffle partitions.

### 3. Not caching is fine
That's correct unless the code reuses the same DataFrame several times. If it does, `cache()` / `persist()` would help, and there's plenty of free memory for it (4.2 GiB unused).

### 4. The cluster is small
- If **wall-clock time** matters, 4 cores is the bottleneck. A bigger node, or a multi-node cluster, would speed it up roughly in proportion.
- If **cost** matters more, the run is already efficient: low GC, no failures, no wasted memory.

---

## Where to look next

| Where | What to check |
|---|---|
| **Stages tab** | Compare max and median task duration to spot skew. Check the **Spill (Memory/Disk)** columns. |
| **SQL / DataFrame tab** | Whether joins ran as `SortMergeJoin` or `BroadcastHashJoin`. |
| **Driver logs tab** | Executor logs ("Unavailable via Spark UI" on this page). |
| **Job run page** | Actual run duration, to compare with the ~4–5 min minimum. |

---

## Note on the UI
The `â¯²` characters in the column headers are broken sort-arrow icons from a character-encoding glitch in the UI. They don't mean anything is wrong.
