# Test report: PetClinic lab

What was run and what came out. Method, criteria and terms (Lmax, L0, VU) are in [methodology.md](methodology.md). All numbers come from a 6 GB single-machine lab and are not absolute performance figures. Test dates: 14-20 November 2026.

## Chapters

- [1. Summary](#1-summary)
- [2. Capacity test (step load)](#2-capacity-test-step-load)
  - [2.1 Scenario](#21-scenario)
  - [2.2 Results](#22-results)
  - [2.3 Confirmation at Lmax](#23-confirmation-at-lmax)
  - [2.4 Observations](#24-observations)
- [3. Soak test](#3-soak-test)
  - [3.1 Scenario](#31-scenario)
  - [3.2 Results by criterion](#32-results-by-criterion)
  - [3.3 Notes](#33-notes)
- [4. Soak with index (search by last name)](#4-soak-with-index-search-by-last-name)
- [5. CI smoke test](#5-ci-smoke-test)

## 1. Summary

| Test | Result |
|---|---|
| Capacity (10 to 100 VU) | Lmax = 70 VU, L0 = 80 VU; peak 157 req/s around 60 VU |
| Confirmation (70 VU, 10 min) | 167 req/s, p95 851 ms, 0% errors; criteria met |
| Soak, baseline without index (56 VU, 2 h) | 0 errors; heap stable; HikariCP `pending` grew (criterion 4 not met); throughput fell from 167 to 123 req/s |
| Soak with index (56 VU, 2 h) | 0 errors; heap stable; `pending` on a plateau; throughput about 207 req/s throughout |
| Comparison of the two soak runs | count query of the owner search: mean 66.44 ms to 0.14 ms; total database time for it 14,217 s to 42.9 s |
| CI smoke (30 VU, 3 min) | p95 14 ms and 66 ms in two runs; used as a pass/fail check, not a measurement |

## 2. Capacity test (step load)

### 2.1 Scenario

`jmeter/petclinic_capacity.jmx`, run with `-Jthink=100`. Closed model, 10 steps, each step adds 10 VU: ramp-up 30 s, hold 180 s (step length 210 s). Each step is evaluated without its first 30 s (`jmeter/summarize_windows.sh results/capacity.jtl 210 30`). The `text_pattern_ops` index was not present; the plain btree `idx_owners_last_name` was.

Requests in one iteration, one of each, with think time between them:

| # | Request | Data |
|---|---|---|
| 1 | `GET /owners?lastName=...` | `search_terms.csv` |
| 2 | `GET /owners/${ownerId}` | `owner_ids.csv` |
| 3 | `GET /vets.html` | none |
| 4 | `POST /owners/new` | last name `LT` + random letters |
| 5 | `POST /owners/${visitOwnerId}/pets/${petId}/visits/new` | `owner_pets.csv`, description `Test Visit` |

### 2.2 Results

| VU | req/s | avg, ms | p95, ms | p99, ms | errors |
|---:|------:|--------:|--------:|--------:|-------:|
| 10  | 63.5  | 50  | 141  | 241  | 0% |
| 20  | 114.4 | 68  | 175  | 261  | 0% |
| 30  | 140.4 | 106 | 240  | 347  | 0% |
| 40  | 153.1 | 154 | 391  | 568  | 0% |
| 50  | 155.7 | 213 | 534  | 780  | 0% |
| 60  | 157.3 | 274 | 720  | 1049 | 0% |
| 70  | 154.6 | 345 | 952  | 1449 | 0% |
| 80  | 146.3 | 440 | 1216 | 1879 | 0% |
| 90  | 135.6 | 555 | 1459 | 2077 | 0% |
| 100 | 132.1 | 650 | 1696 | 2517 | 0% |

**L0 = 80 VU** (first step with p95 above 1000 ms). **Lmax = 70 VU** (previous step, p95 952 ms, 0% errors). Throughput peaks at 157 req/s around 60 VU and then falls while response times keep growing. There are no errors at any step; the system degrades through queueing.

### 2.3 Confirmation at Lmax

10 minutes at 70 VU, 60 s ramp-up: 167 req/s, avg 310 ms, p95 851 ms, p99 1304 ms, 0% errors (`docs/baseline-70users-summary.txt`).

The search request `GET /owners` is the slowest: p95 1176 ms, which exceeds 1 s on its own, while the overall p95 stays below 1 s because the other requests are faster (`docs/baseline-70users-per-request.txt`).

### 2.4 Observations

- From about 40 VU, the application and the database together use about 180% of the 2 CPU cores available to Docker. This is a combined figure seen in Grafana, not a JMeter metric. It points to CPU saturation of the whole host.
- JMeter reports about 157 req/s while the server-side request rate is roughly 1.4 times higher. This was attributed to redirects after POST and was not re-verified.

<details>
<summary>📊 Grafana screenshots: capacity test and confirmation run</summary>

![Capacity test: requests per second and average response time](capacity/capacity_rps_avg.PNG)
![Capacity test: p95 and 5xx](capacity/capacity_p95_5xx.PNG)
![Capacity test: application](capacity/capacity_app.PNG)
![Capacity test: database](capacity/capacity_db.PNG)
![Confirmation run at 70 VU](confirm/confirm_rps_avg_time.PNG)

</details>

## 3. Soak test

### 3.1 Scenario

`jmeter/petclinic.jmx` (same five requests; visit description `Load test visit`), 56 VU (80% of Lmax), 60 s ramp-up, 7200 s hold (7259 s in the JTL), think time 100 ms. Data cleaned and the application warmed up before each run; data not cleaned during the run, so owners grew from 100k to 316k in the first run. Two runs: without the index and with the index from `db/indexes.sql`.

### 3.2 Results by criterion

| # | Criterion | Without index | With index |
|---|---|---|---|
| 1 | Errors < 1% | 0 of 1,079,842; met | 0 of 1,513,703; met |
| 2 | No restarts or OOM | none: app `resets` = 0, container logs checked; met | none, same checks; met |
| 3 | `/vets.html` p95, first to last 30 min, within 15% | 252 to 124 ms; met | 169 to 165 ms; met |
| 4 | Heap minimum per 30-min window, windows 2-4 | 116 / 107 / 108 MiB; met | 134 / 130 / 126 MiB; met |
| 4 | HikariCP `pending`, mean per 30-min window | 11.7 / 13.9 / 20.3 / 26.3; **not met** | 11.0 / 14.6 / 14.8 / 14.9; plateau |
| 5 | `GET /owners` p95, first to last 30 min | 786 to 794 ms | 518 to 523 ms |
| 5 | `GET /owners/{id}` p95 | 301 to 526 ms | 216 to 221 ms |
| 5 | `POST` add visit p95 | 553 to 935 ms | 442 to 463 ms |

### 3.3 Notes

- Criterion 4: the criterion did not say how to aggregate `pending`. The per-window maximum sits at the pool limit (43 to 46 with a pool of 10), so the mean per 30-minute window was chosen **after** the first run. Mean connection acquire time grew from 25 ms to 94 ms without the index and stayed at 17 to 20 ms with it. Window 1 of the heap is JVM start-up and is not compared.
- PostgreSQL has no restart metric in Prometheus; its restarts were checked through container logs (keyword search).
- Without the index the system degraded steadily; the analysis is in section 4.
- Without the index, throughput also stepped down at about 52 minutes, from roughly 235 to 205 req/s. CPU stayed near 180% of 2 cores, but the database's share grew and the number of PostgreSQL connections started to fluctuate (11 to 18, previously constant at 11). This matches the count query switching to a parallel sequential scan (the plan before the index in section 4 is a `Parallel Seq Scan`). The switch itself was not confirmed.
- Each run had one short stall (about 97 minutes into the first run, about 12 minutes into the second, approximate): roughly 50 to 130 requests took over 3 s, maximum 6 to 7 s, about one request per VU. GC pauses were at most 0.25 s, there was no restart, and checkpoints ran about every 5 minutes with `sync` of about 1 s or less, so none of these explains it. The cause was not identified.

<details>
<summary>📊 Grafana screenshots: soak without index</summary>

![Soak without index: RPS and average response time](soak/withoutIndexes/soak_woi_rps_avg.PNG)
![Soak without index: p95 and 5xx](soak/withoutIndexes/soak_woi_p95_5xx.PNG)
![Soak without index: application](soak/withoutIndexes/soak_woi_app.PNG)
![Soak without index: database](soak/withoutIndexes/soak_woi_db.PNG)
</details>

## 4. Soak with index (search by last name)

The same soak scenario as in section 3, repeated after adding one index. The index was added on this lab setup to see how the system behaves under long load with it; this is not a defect report on PetClinic.

**Why.** In the first soak, throughput fell by about 27% (167 to 123 req/s) at constant load. `pg_stat_statements` showed that one query, the count query of the owner search (`last_name LIKE 'prefix%'`), took about 90 to 95% of the database time, and its cost grew with the table: mean 66 ms over the run, about 2,100 buffer reads per call against about 1,000 at the start. Cache hit ratio was about 100%, checkpoints were regular and autovacuum kept up, so memory and disk were ruled out.

**Plan before.** `Parallel Seq Scan on owners` with `Rows Removed by Filter: 105290`, `Buffers: shared hit=3252`, **Execution Time 22.921 ms**.

**Plan after.** `Index Scan using idx_owners_last_name_pattern` with `Index Cond: ((last_name ~>=~ 'Lanris') AND (last_name ~<~ 'Lanrit'))`, `Buffers: shared hit=103 read=3`, **Execution Time 0.363 ms**. Raw plans: `docs/explain-before-after.txt`.

**Change** (`db/indexes.sql`):

```sql
CREATE INDEX idx_owners_last_name_pattern ON owners (last_name text_pattern_ops);
```

A plain btree index `idx_owners_last_name` already existed, but the planner still chose a sequential scan: `LIKE 'prefix%'` needs `text_pattern_ops` unless the collation is "C".

**Comparison.** Two 2-hour soak runs at 56 VU on the same starting data (about 100k owners and 200k visits after `db/cleanup.sh`), cleaned and warmed up before each, `pg_stat_statements` reset before each, browser closed (as recorded in `docs/index-experiment.txt`). The "after" run ended with a larger table (403k owners against 316k) and still did better.

| Parameter | Without index | With index |
|---|---:|---:|
| req/s, first 10-min window | 167.4 | 206.5 |
| req/s, last 10-min window | 122.8 | 206.8 |
| avg, first to last, ms | 230 to 352 | 167 to 166 |
| p95, first to last, ms | 606 to 789 | 427 to 433 |
| p99, first to last, ms | 879 to 1154 | 747 to 607 |
| `GET /owners` p95, first to last, ms | 783 to 792 | 520 to 523 |
| count query, mean ms | 66.44 | 0.14 |
| count query, total DB time | 14,217 s | 42.9 s |
| count query, buffers per call | about 2,138 | about 108 |

**Caveats.** `GET /owners` is still the slowest request (avg 247 ms in the indexed soak) although the database now spends about 0.14 ms on it. The rest is most likely application time and waiting for CPU on the shared machine (hypothesis, not verified). Both runs lasted 120 minutes, but the table grew differently during them. A shorter pair of 10-minute runs at 70 VU is in `docs/index-experiment_10min.txt`.

<details>
<summary>📊 Grafana screenshots: soak with index</summary>

![Soak with index: RPS and average response time](soak/withIndexes/soak_wi_rps_avg.PNG)
![Soak with index: p95 and 5xx](soak/withIndexes/soak_wi_p95_5xx.PNG)
![Soak with index: application](soak/withIndexes/soak_wi_app.PNG)
![Soak with index: database](soak/withIndexes/soak_wi_db.PNG)

</details>

## 5. CI smoke test

Workflow `.github/workflows/loadtest.yml`. It runs on every push to `main` (changes to `*.md` files are ignored), on every pull request and on manual trigger:

1. starts only the app and PostgreSQL with Docker Compose;
2. loads `db/generate_data.sql` and `db/indexes.sql`, so the CI database **has** the index;
3. installs JMeter 5.6.3 and warms up the application;
4. runs `jmeter/petclinic.jmx`: 30 VU, 30 s ramp-up, 180 s total, think time 100 ms;
5. checks the criteria with `jmeter/check_results.sh` (p95 <= 1000 ms, errors < 1%, first 30 s dropped);
6. writes a per-request summary (`jmeter/summarize_norm.sh`) to the job summary and uploads `results/` as the `ci-results` artifact.

Two runs gave p95 of 14 ms and 66 ms, so the spread between runs is large (shared runner, JMeter on the same machine). The load is limited by the think time to about 240 to 280 req/s. The test therefore catches breakages and gross slowdowns, not small regressions, and its numbers must not be compared with the local capacity results.

There is no JMeter HTML report in CI: generating it ended with an `OutOfMemoryError` and the cause was not investigated. Prometheus and Grafana are not started in CI.
