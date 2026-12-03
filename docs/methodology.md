# Load testing methodology: PetClinic lab

Version 1.0. Results of tests are in [report.md](report.md).

## Chapters

- [1. Terms](#1-terms)
- [2. Goals](#2-goals)
- [3. System under test](#3-system-under-test)
- [4. Test strategy](#4-test-strategy)
  - [4.1 Test types](#41-test-types)
  - [4.2 Acceptance criteria](#42-acceptance-criteria-set-before-the-runs)
  - [4.3 Test-specific success criteria](#43-test-specific-success-criteria)
- [5. Test bench](#5-test-bench)
- [6. Load model](#6-load-model)
  - [6.1 Model](#61-model)
  - [6.2 Scenario](#62-scenario)
  - [6.3 Preparation before every test](#63-preparation-before-every-test)
- [7. Test data](#7-test-data)
- [8. Monitoring](#8-monitoring)
- [9. Limitations and risks](#9-limitations-and-risks)

## 1. Terms

| Term | Meaning |
|---|---|
| UC | use case, the sequence of requests one virtual user repeats |
| Virtual user (VU) | one JMeter thread running the scenario in a loop |
| Think time | pause between requests of one VU (100 ms in all results here) |
| Step | one constant-load stage of the capacity test: 30 s ramp-up + 180 s hold |
| Window | a time slice of a JTL used for statistics, with the first 30 s dropped |
| L0 | first load level that violates the acceptance criteria |
| Lmax | highest load level that still meets them (the step before L0) |
| p95 | 95th percentile of response time, measured by JMeter on the client side |
| Control request | a request whose cost does not depend on data growth (`GET /vets.html`) |

## 2. Goals

**Business-style goal:** find the largest number of simultaneously active users the stand serves within the criteria, and check that the system stays healthy under a long constant load.

**Technical goals:**
- find Lmax and L0 with a step-load test and confirm Lmax with a separate run;
- find the resource that limits the system at that point;
- check stability for 2 hours at 80% of Lmax;
- investigate the main source of degradation found, add an index for it and repeat the soak to compare the two runs.

**Goal of the project itself:** to practise JMeter, Grafana, Prometheus and PostgreSQL, and to get hands-on experience with Docker and CI in GitHub Actions, using a documented test method. The numbers describe this stand only.

## 3. System under test

Spring PetClinic (Java 21, profile `postgres`) with PostgreSQL 16. The application serves server-rendered pages; no authentication. Main operations used in the tests: search owners by last name, view an owner, list vets, create an owner, add a visit.

PetClinic is built from the default branch (`git clone --depth 1`) and is not pinned. The local image behind the results was built on 2026-11-12.

## 4. Test strategy

### 4.1 Test types

| Test | Purpose | Load |
|---|---|---|
| Capacity (step load) | find the peak throughput, Lmax and L0 | 10 steps, 10 to 100 VU, +10 per step, 30 s ramp-up + 180 s hold each |
| Confirmation | confirm Lmax | 10 minutes at Lmax, 60 s ramp-up |
| Soak (baseline, without index) | stability and resource leaks | 56 VU (80% of Lmax), 2 hours, 60 s ramp-up |
| Soak with index | the same soak after adding one index; shows how the system behaves under long load with it | identical load, `db/indexes.sql` applied, same starting data |
| CI smoke | catch breakages and gross slowdowns on every push | 30 VU, 180 s total |

The capacity test is run through all ten steps, also past L0, to see how the system behaves under overload.

### 4.2 Acceptance criteria (set before the runs)

- p95 response time <= 1000 ms, evaluated over all requests of a step with the first 30 s of the step dropped.
- Errors < 1%. An error is a failed JMeter sample (non-200 code or failed assertion).

### 4.3 Test-specific success criteria

**Capacity:** Lmax and L0 are found; monitoring data is collected.

**Confirmation:** the criteria are met on a separate run at Lmax.

**Soak and soak with index:**
1. No container restarts or OOM kills.
2. Control request (`GET /vets.html`): p95 of the last 30 minutes within 15% of the first 30 minutes.
3. JVM heap minimums and the HikariCP `pending` metric do not grow over time.

**CI smoke:** meets the acceptance criteria from 4.2.

## 5. Test bench

```
JMeter (on the host) --HTTP--> app :8080 --JDBC--> postgres
                                 |                    |
                      /actuator/prometheus     postgres-exporter
                                 \                    /
                                  Prometheus :9090 --> Grafana :3000
```

| Service | Image / source | Limits |
|---|---|---|
| app | Spring PetClinic, `app/Dockerfile` (Micrometer Prometheus registry) | `cpus: 2`, 768 MB, `-Xmx400m` |
| postgres | `postgres:16`, `pg_stat_statements` preloaded | 384 MB |
| postgres-exporter | `prometheuscommunity/postgres-exporter` | 128 MB |
| prometheus | `prom/prometheus` | 256 MB |
| grafana | `grafana/grafana`, alerting disabled | 512 MB (override file) |

**Host:** Windows laptop with 6 GB RAM, Docker Desktop on WSL2 with `memory=3GB`, `processors=2`, `swap=6GB` (`.wslconfig`). The two CPUs are shared by all containers. JMeter 5.6.3 runs on the host with `HEAP="-Xms256m -Xmx512m"`.

## 6. Load model

### 6.1 Model

Closed model: a fixed number of VUs, each running the scenario in a loop with 100 ms think time between requests. Load is changed by the number of VUs. There is no pacing and no target intensity in operations per hour.

### 6.2 Scenario

One iteration is five requests in this order:

| # | Request | Data |
|---|---|---|
| 1 | `GET /owners?lastName=...` | last name from `search_terms.csv` |
| 2 | `GET /owners/${ownerId}` | owner id from `owner_ids.csv` |
| 3 | `GET /vets.html` | none (control request) |
| 4 | `POST /owners/new` | new owner, last name `LT` + random letters |
| 5 | `POST /owners/${visitOwnerId}/pets/${petId}/visits/new` | owner and pet ids from `owner_pets.csv`, visit description `Test Visit` (capacity scenario) or `Load test visit` (base scenario) |

All requests are equally frequent (one of each per iteration). The capacity scenario (`jmeter/petclinic_capacity.jmx`) has a Response Assertion for HTTP 200 on every request and a Constant Timer read from `-Jthink`; its default is 500 ms, all results were obtained with `-Jthink=100`.

Scenarios:
- `jmeter/petclinic.jmx`: base scenario, parameters `-Jthreads -Jrampup -Jduration -Jthink -Jhost -Jport`. Used for confirmation, soak and CI.
- `jmeter/petclinic_capacity.jmx`: Ultimate Thread Group with ten rows, +10 VU each, step length 210 s, ramp-up 30 s. Needs the Custom Thread Groups plugin.

### 6.3 Preparation before every test

1. `docker compose start`
2. `db/cleanup.sh`: removes owners with last names starting with `LT` and visits with the descriptions `Test Visit` and `Load test visit`, then runs `ANALYZE`, and prints row counts.
3. `jmeter/warmup.sh` followed by a one-minute pause. A cold application takes 13-14 s on the first requests; warm-up is not part of the analysis.

## 7. Test data

`db/generate_data.sql` creates about 100,000 owners, 100,000 pets and 200,000 visits, with 909 distinct last names. `db/indexes.sql` is not applied by default; see section 4 of the report.

After `db/cleanup.sh` the dataset is back to the starting size, so runs start from comparable data.

## 8. Monitoring

| What | How |
|---|---|
| Response time, throughput, errors | JMeter JTL, processed with `jmeter/summarize_windows.sh`, `summarize_labels.sh`, `summarize_norm.sh` |
| Application: JVM heap, GC, HikariCP, request rate and latency | Micrometer metrics scraped by Prometheus (job `petclinic`), Grafana dashboard `PetClinic.json` (sections: load and response time, application, database; actuator requests excluded) |
| Database | `postgres-exporter` (job `postgres`), `pg_stat_statements`, `jmeter/pg_diagnostics.sh` (counters and top statements), `jmeter/db_snapshot.sh` (row counts and table sizes every 10 minutes in soak) |
| Containers | `jmeter/record_stats.sh`: `docker stats` every 30 s into a CSV |
| Restarts | Prometheus `resets(process_uptime_seconds[...])` for the application; container logs (keyword search) for PostgreSQL, which has no restart metric here |

JMeter percentiles are client-side; Grafana percentiles come from server-side histograms and will not match them exactly.

## 9. Limitations and risks

| Limitation or risk | Effect | Handling |
|---|---|---|
| Everything runs on one 6 GB machine, including JMeter | CPU is shared between the load generator, the application, the database and monitoring; numbers are not absolute | state it in every report; use the results to compare variants, not as capacity claims |
| Resource limits are small and chosen on purpose | the bottleneck appears at low load | do not extrapolate to other hardware |
| One run per scenario and variant | no confidence intervals; the JMeter side of the soak comparison is a rough guide | rely on database-side numbers when comparing the two soak runs |
| PetClinic and monitoring images not pinned | a rebuild may behave differently | the build date of the images behind the results is recorded |
| Grafana alerting disabled | no alerts during long runs | metrics and logs are reviewed after the run |
| Index state differs between tests | capacity and confirmation runs had no `text_pattern_ops` index; the CI database has it | stated in the report |
| CI runner is shared and JMeter runs next to the application | CI numbers vary and are not comparable with local ones | CI is a smoke test only |
| Not functional testing | functional defects are not looked for | out of scope |
