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

---

# Stages tab: Completed Stages (44)

**Source:** Spark UI → Stages tab screenshot, sorted by **Duration (descending)**. The two rows shown are the two longest stages. Every other stage took less than 51 s.

## Raw metrics

| Stage | Description | Submitted | Duration | Tasks | Input | Output | Shuffle Read | Shuffle Write |
|---|---|---|---|---|---|---|---|---|
| 8 | `def save_day(df, table): if spark.catalog.t…` (`$anonfun$withThreadLocalCaptured$8 at LexicalThreadLocal.scala:63`) | 2026/12/20 18:55:26 | 1.2 min | 3/3 | 195.6 MiB | – | – | 492.9 MiB |
| 0 | `from pyspark.sql import functions as F # Fixed…` (`write at WriteIntoDeltaCommand.scala:103`) | 2026/12/20 18:54:06 | 51 s | 14/14 | 972.6 MiB | 196.6 MiB | – | – |

## What the numbers say

| Stage | Observation | Reading |
|---|---|---|
| 8 | Only **3 tasks** on a **4-core** node | At least one core sits idle the whole 1.2 min. The stage can't run faster than its slowest of 3 tasks (~65 MiB input each). |
| 8 | Shuffle write is **2.5× the input** (492.9 MiB from 195.6 MiB) | Some growth is normal: Parquet/Delta input is columnar and dictionary-encoded, while shuffle data is row-based. A 2.5× jump can also mean rows multiplied (`explode`, a many-to-many join, or a cross join), so check the plan. This stage writes about a third of the job's total 1.4 GiB shuffle. |
| 8 | Code: `save_day(df, table)` with `if spark.catalog.t…` (probably `tableExists`) | Looks like a write helper that does a MERGE / `replaceWhere` / overwrite when the table exists and a create when it doesn't. MERGE adds a join against the target, which would explain the shuffle. |
| 0 | **14 tasks** on 4 cores, ~70 MiB each | Runs in 4 waves (4+4+4+2). In the last wave 2 cores are idle. |
| 0 | 972.6 MiB in → 196.6 MiB out, Delta write | Reads ~1 GiB and writes ~200 MiB. That 5× reduction comes from filtering/aggregation plus Delta's compression. It's an efficient stage. |

## Timeline

- Stage 0: 18:54:06 → ~18:54:57
- Stages 1–7: run in the ~29 s gap, all short
- Stage 8: 18:55:26 → ~18:56:38
- Remaining 35 stages (9–43): each < 51 s. Together with stages 1–7, they account for the other ~140 tasks (157 − 14 − 3).

**Timezone note:** the Executors tab shows the driver added at **2026-12-21 00:23:20**, while these stages show **2026-12-20 18:54**. The two pages most likely use different timezones: 00:23:20 IST = 18:53:20 UTC. That would mean the driver came up about 46 s before stage 0, so cluster startup isn't a big part of the run time.

## Takeaways

1. **No single stage dominates.** The longest is 1.2 min, and the two longest together are about 2 min. The rest of the run time is spread across 42 smaller stages. Many of these are probably Delta housekeeping: log replay, snapshot state, stats collection, and the `tableExists` check.
2. **Stage 8 is limited by parallelism.** 3 tasks can't use 4 cores. Options:
   - Lower `spark.sql.files.maxPartitionBytes` (e.g. `32m`) so the ~196 MiB read splits into ≥ 4–8 tasks.
   - Or `repartition(8)` / `repartition(n, key)` before the wide operation.
   - Expected gain: up to ~25–50% off this stage.
3. **Check what stage 8 is shuffling.** Open the stage → **DAG Visualization**, and in the SQL tab look for:
   - `SortMergeJoin`: if the other side is small, broadcast it to drop the shuffle.
   - `Expand` / `Generate (explode)`: rows multiplying.
   - MERGE: use a narrower match condition, add a partition filter on the target (e.g. `target.date = '<day>'`), or replace it with `replaceWhere`. Overwriting one day's data with `replaceWhere` avoids the join completely.
4. **If `save_day` is called in a loop (one call per day),** each call repeats the table-exists check, Delta log reads and commit overhead. That would explain the 44 stages. A single write covering all days, partitioned by date (dynamic partition overwrite or one `replaceWhere` for the date range), usually beats a per-day loop.
5. **Stage 0 is fine.** If you want, lower `maxPartitionBytes` so the 14 tasks become 16, which removes the half-empty last wave. The gain is small.

## Next checks

| Where | What |
|---|---|
| Stage 8 → details | Task Summary Metrics: compare min / median / max duration (skew), **Spill (memory/disk)**, GC |
| Stage 8 → details | Which stage reads its 492.9 MiB of shuffle, and how long that stage took |
| SQL / DataFrame tab | Physical plan of the `save_day` query: join type, `explode`, MERGE |
| Notebook code | Full body of `save_day` and how it's called (loop over days?) |
