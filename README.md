# PetClinic Load Testing

[![Load test](https://github.com/denis-melnik-qa/petclinic-load-testing/actions/workflows/loadtest.yml/badge.svg?branch=main)](https://github.com/denis-melnik-qa/petclinic-load-testing/actions/workflows/loadtest.yml)

A single-machine load-testing lab: Spring PetClinic + PostgreSQL in Docker Compose, tested with JMeter and monitored with Prometheus and Grafana. It contains a step-load capacity test, a 2-hour soak test, a repeat of the soak with an added index and a GitHub Actions smoke test.

I built this project to practise tools I have used at work (JMeter, Grafana, Prometheus, PostgreSQL) and to get hands-on experience with tools that were new to me (Docker and CI in GitHub Actions). The tests follow a documented method: acceptance criteria fixed before the runs, warm-up and data cleanup before every test, a control request, and evidence kept in the repository. The numbers come from a 6 GB laptop and are not absolute performance figures.

![Test bench architecture](docs/architecture.png)

*Jmeter on the host drives the app over HTTP. The app talks to PostgreSQL over JDBC. Prometheus scrapes the app and postgres-exporter, Grafana reads from Prometheus.*

## Documents

| Document | What it is |
|---|---|
| [docs/methodology.md](docs/methodology.md) | goals, scope and risks, test types, acceptance criteria, test bench, load model, test data, monitoring |
| [docs/report.md](docs/report.md) | scenarios, requests, tables, screenshots and results of every test run |

## Key results

- **Capacity:** Lmax = 70 virtual users, L0 = 80 (first step that breaks p95 <= 1000 ms). Throughput peaks at about 157 req/s around 60 users. A 10-minute confirmation run at 70 users gave p95 851 ms and 0% errors; criteria met.
- **Bottleneck:** application and database together use about 180% of the 2 CPU cores available to Docker. This points to CPU saturation of the whole host.
- **Soak (2 h, 56 users = 80% of Lmax):** 0 errors in both runs. Without an index on `owners.last_name` the system degraded steadily (throughput 167 to 123 req/s at constant load) and the HikariCP `pending` mean per 30-min window grew from 11.7 to 26.3; criterion was not met.
- **Soak with index:** one `text_pattern_ops` index cut the owner-search count query from 66 ms to 0.14 ms (mean over the run) and kept throughput at about 207 req/s for the whole soak on the larger table (403k owners against 316k); criteria met.
- **CI:** a 3-minute JMeter smoke test triggered on every push to `main`, with a pass/fail check on p95 and errors.

Detailed results for each test are in [docs/report.md](docs/report.md).

## Limitations

- Everything (application, PostgreSQL, monitoring, JMeter) runs on one 6 GB machine; WSL gets 3 GB RAM and 2 CPUs. Resource limits are deliberately small.
- Single runs, no confidence intervals. PetClinic and the monitoring images are not pinned.
- Grafana alerting is disabled to save memory. In CI there is no HTML report and no monitoring stack.

The full list is in [docs/methodology.md - Limitations and risks](docs/methodology.md#9-limitations-and-risks).

<details>
<summary><h2>How to run</h2></summary>

Requirements: Docker Desktop (WSL2), Bash with `awk` and `curl` (Git Bash on Windows), JMeter 5.6.3. `jmeter/petclinic_capacity.jmx` also needs the **Custom Thread Groups** plugin (for Ultimate Thread Group).

```bash
docker compose up -d --build
docker compose exec -T postgres psql -U petclinic -d petclinic -v ON_ERROR_STOP=1 < db/generate_data.sql
docker compose exec postgres psql -U petclinic -d petclinic -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements;"
```

- App: http://localhost:8080, Prometheus: http://localhost:9090, Grafana: http://localhost:3000 (admin / admin).
- The dashboard: Grafana > Dashboards > New > Import > `grafana/dashboards/PetClinic.json`.
- `db/indexes.sql` is **not** applied by default. Apply it only for the "with index" variant:
  `docker compose exec -T postgres psql -U petclinic -d petclinic -v ON_ERROR_STOP=1 < db/indexes.sql`

Before every test:

```bash
docker compose start
db/cleanup.sh
jmeter/warmup.sh && sleep 60
```

Run:

```bash
export HEAP="-Xms256m -Xmx512m"
JMETER=/c/tools/apache-jmeter-5.6.3/bin/jmeter.bat # adjust to your installation
mkdir -p results

# capacity test, about 35 min
$JMETER -n -t jmeter/petclinic_capacity.jmx -Jthink=100 -l results/capacity.jtl
jmeter/summarize_windows.sh results/capacity.jtl 210 30

# soak test, 2 hours
$JMETER -n -t jmeter/petclinic.jmx -l results/soak.jtl \
  -Jthreads=56 -Jrampup=60 -Jduration=7200 -Jthink=100
jmeter/summarize_labels.sh results/soak.jtl 0 1800 # first 30 minutes
```

Stop with `docker compose stop`. Do not use `down` or `-v`: Prometheus has no volume, so `down` erases the metric history, and `-v` deletes the database and Grafana data.

</details>
<details>
<summary><h2>Repository layout</h2></summary>

| Path | Purpose |
|---|---|
| `docker-compose.yml`, `docker-compose.override.yml`, `app/Dockerfile`, `prometheus/prometheus.yml` | the stand |
| `grafana/dashboards/PetClinic.json` | Grafana dashboard (imported manually) |
| `db/generate_data.sql` | generates the dataset (run once) |
| `db/indexes.sql` | index for search by last name |
| `db/cleanup.sh`, `db/cleanup_test_data.sql` | remove data created by the tests |
| `jmeter/petclinic.jmx` | base scenario; parameters `-Jthreads -Jrampup -Jduration -Jthink -Jhost -Jport` |
| `jmeter/petclinic_capacity.jmx` | step-load scenario (Ultimate Thread Group) |
| `jmeter/data/*.csv` | test data for JMeter |
| `jmeter/warmup.sh` | warm-up: 150 rounds of 3 requests |
| `jmeter/check_results.sh` | p95 and error-rate check (used in CI) |
| `jmeter/summarize_windows.sh` | table per load step |
| `jmeter/summarize_labels.sh`, `jmeter/summarize_norm.sh` | per-request statistics |
| `jmeter/record_stats.sh` | `docker stats` to CSV every 30 s |
| `jmeter/db_snapshot.sh`, `jmeter/pg_diagnostics.sh` | table sizes, PostgreSQL counters, top statements |
| `.github/workflows/loadtest.yml` | CI smoke test |
| `docs/` | methodology, report, screenshots, text summaries of the runs |

`results/` and `*.jtl` are git-ignored.

</details>
