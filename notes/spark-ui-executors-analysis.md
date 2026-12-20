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

---

# Stage 8 deep dive (stage details page + DAG)

**Source:** `dag.pdf`, a printout of *Details for Stage 8 (Attempt 0)* from the historical Spark UI for cluster `1220-184918-uper9n6j`.

## Raw metrics

| Field | Value |
|---|---|
| Submitted | 2026/12/20 18:55:26 |
| Duration | 1.2 min |
| Total time across all tasks | 3.0 min |
| Locality | Node local: 3 |
| Input size / records | 195.6 MiB / 22,298,159 |
| Shuffle write size / records | 492.9 MiB / 22,053,897 |
| **Spill (memory)** | **2.5 GiB** |
| **Spill (disk)** | **175.5 MiB** |
| Associated job | 6 |

### DAG

```
Scan parquet de_interview.practice.bronze_employees   (FileScanRDD [21] -> MapPartitionsRDD [22])
        |
WholeStageCodegen                                     (MapPartitionsRDD [23])
        |
SortAggregate        <- partial aggregation, sort-based (NOT HashAggregate)
        |
Exchange             <- shuffle write to the next stage (final aggregate)
```

### Per-task

| Task | Duration | GC | Input size / records | Shuffle write / records | Spill (mem) | Spill (disk) |
|---|---|---|---|---|---|---|
| 26 (idx 0) | 1.2 min | 3 s | 77.2 MiB / 8,813,836 | 192 MiB / 8,726,145 | ~1.3 GiB | ~87.8 MiB |
| 27 (idx 1) | 1.2 min | 3 s | 77.2 MiB / 8,813,221 | 192.1 MiB / 8,725,334 | ~1.3 GiB | ~87.7 MiB |
| 28 (idx 2) | 43 s | 3 s | 41.1 MiB / 4,671,102 | 108.8 MiB / 4,602,418 | 0 | 0 |

Shuffle read fetch wait time is 0 ms and remote reads are 0 B. That's expected: this stage only reads files and writes shuffle.

## What this shows

### 1. The stage is a near-useless partial aggregation over `bronze_employees`
- **22.30 M rows go in and 22.05 M rows come out**, only about 1.1% fewer. The grouping key is almost unique per row. That pattern looks like **dedup**: `dropDuplicates([...])`, `distinct()`, or a `groupBy(id).agg(...)` on a near-unique key, run while promoting bronze → silver.
- So the partial aggregation does all the work of sorting 22 M rows and barely reduces what gets shuffled. The real dedup happens in the next stage, which reads this stage's 492.9 MiB of shuffle.

### 2. It uses `SortAggregate`, not `HashAggregate`, which is why it spills
- Spark picks **SortAggregate** when the aggregation buffer holds types the hash aggregate can't update in place. The usual case is **string (or other variable-length) columns inside `first()` / `max()` / `min()`**. **`dropDuplicates(subset)` produces exactly this**: Spark rewrites it as `groupBy(subset).agg(first(every other column))`, so any string column among the rest forces SortAggregate.
- SortAggregate must **sort every row in the partition** first. The two 8.8 M-row tasks didn't fit in execution memory, so each spilled ~1.3 GiB (in-memory size) / ~88 MiB (compressed on disk). The 4.7 M-row task fit and didn't spill.
- The spill isn't catastrophic, since the cost per row is about the same (~8.2 µs/row for the big tasks vs ~9.2 µs/row for the small one). But it confirms that roughly 5 M rows per task is the most that fits in memory on this node.

### 3. Parallelism is capped by the Parquet row groups, not by settings
- Records per task: 8,813,836 + 8,813,221 + 4,671,102 = 22,298,159, exactly the input. The source is **3 Parquet row groups** (2 big ~77 MiB ones and 1 smaller ~41 MiB one).
- Spark can't split a row group across tasks. So **lowering `spark.sql.files.maxPartitionBytes` will NOT help here**. The task count stays at 3 and one of the 4 cores stays idle.
- Mild skew: the third task finishes in 43 s, so for the last ~30 s only 2 of 4 cores are working. Stage time 1.2 min vs 3.0 min of total task time = 3.0 / (1.2 × 4) ≈ **62% core utilization**.

### 4. Why the shuffle is 2.5× the input
- Records are about the same in and out (22.3 M → 22.05 M), so **rows aren't multiplying**. The growth is only a format difference: about **9.2 bytes/row** in compressed, columnar Parquet vs **~23.4 bytes/row** as compressed row-based shuffle data. The rows are narrow, with only a few columns.

### 5. Timezone confirmed
- Task launch time shows **2026-12-21 00:25:26**, and the stage was submitted at **2026-12-20 18:55:26**. That's exactly **+5:30**: the task tables and the Executors page use IST, and the stage headers use UTC. The cluster started at 18:53:14 UTC, and the driver was added at 18:53:20 UTC.

## Corrections to the earlier Stages-tab hypotheses

| Earlier guess | Now known |
|---|---|
| Stage 8 might be a MERGE join against the target | **No join.** It's a scan of `bronze_employees` plus a sort-based partial aggregate (dedup / groupBy). |
| 2.5× shuffle might mean rows are multiplying | **No.** Record counts are about the same, and the growth is only columnar vs row format. |
| Lower `maxPartitionBytes` to get more tasks | **Won't work**: there are only 3 row groups. The fix is upstream file layout, or a repartition. |

## Recommendations (in order of value)

1. **Look at the dedup/aggregation code in `save_day`.**
   - If it's `dropDuplicates(["emp_id", ...])` and the duplicates are exact copies, use `dropDuplicates()` / `distinct()` over **all columns**. With no `first()` buffers, Spark can use **HashAggregate**: no full sort, much less spill.
   - If you need "latest record per key", use `groupBy(key).agg(max(struct(ts, *cols)))` or a `row_number()` window. Then compare plans: check which one gives `HashAggregate` / `ObjectHashAggregate` or the cheaper sort.
   - If the data is already unique by key (only ~1% duplicates here), consider deduping only the incremental/new slice, not the whole bronze table on every run.
2. **Turn on Photon** for this job cluster. Photon's aggregation doesn't have the SortAggregate fallback and is usually several times faster on scan + aggregate + shuffle work like this.
3. **Fix the source file layout** so the scan gives ≥ 4 (ideally 8) tasks:
   - Write `bronze_employees` with smaller files/row groups (e.g. `OPTIMIZE` with a smaller target file size, or a smaller `parquet.block.size` when writing).
   - Or `repartition(8, "emp_id")` right after the read. This adds a shuffle, but if the aggregation then partitions on the same key, Spark reuses it and the partial-aggregate shuffle disappears.
   - At about 5 M rows per task or fewer, the spill also goes away (the 4.7 M-row task didn't spill).
4. **Bigger node (more cores and memory)** if wall-clock time matters. Today the most this stage can use is 3 cores.

**Expected impact:** this stage is ~1.2 min of wall-clock. Steps 1 + 3 would plausibly cut it to roughly 30–45 s, and Photon could cut it further. The next stage (final aggregation reading 492.9 MiB of shuffle) would benefit from the same changes.

## Still needed to confirm

| What | Why |
|---|---|
| Body of `save_day` (the aggregation / dedup line) | Confirm what triggers SortAggregate |
| SQL / DataFrame tab → physical plan for job 6 | Aggregate functions, grouping keys, and whether there's a final `SortAggregate` after the Exchange |
| The stage that reads stage 8's 492.9 MiB of shuffle | Its duration, spill, and skew (the final dedup) |
| `DESCRIBE DETAIL de_interview.practice.bronze_employees` | Number of files and their sizes |
