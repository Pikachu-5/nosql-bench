# ![BenchForge — 236,366 measured operations across 60 verified runs, 20 configurations and 5 databases](docs/images/benchforge.svg)

<p align="center">
  <a href="#measured-results"><strong>Results</strong></a> ·
  <a href="#what-i-built"><strong>Engineering</strong></a> ·
  <a href="#quick-start"><strong>Quick start</strong></a> ·
  <a href="docs/BENCHMARK_RESULTS_2026-10-06.md"><strong>Report</strong></a>
</p>

**What happens to a social feed when everyone follows the same account?** I built BenchForge to measure that shift across five databases. I wrote [FeedKV](src/feedkv_server.cpp), an in-memory C++ database, and benchmarked it alongside Redis, MongoDB, Cassandra and Neo4j using the same six feed operations.

The [October 2026 experiment](evidence/benchmarks/bf_20261006_v2/) recorded **236,366 operations with zero measured errors, timeouts or dropped samples**. You can [verify every run with Python](#verify-the-saved-results) without starting a database.

![BenchForge dashboard showing six operation weights and a completed local FeedKV demo with zero errors and timeouts](docs/screenshots/configure.jpg)

## Measured results

With 64 users and 128 follows, the **normal** scenario starts each user with two followers. In the **celebrity** scenario, all 63 other users follow one account, and the generator directs more new posts to it. In FeedKV and Redis, a single post from that account can now update 63 timelines.

**FeedKV and Redis traded places.** FeedKV had the higher median in the normal workload, at **2,549.6 ops/s**. Redis had the higher median in the celebrity workload, at **2,232.2 ops/s**. Their ranges overlapped in both scenarios.

![Closed-loop throughput for five databases. Circles mark normal medians and diamonds mark celebrity medians. Lines span the lowest to highest run. Exact figures follow.](docs/images/throughput.svg)

<details>
<summary><strong>Exact throughput, server versions and test conditions</strong></summary>

Each cell shows median operations per second and the full range of three closed-loop runs. Each worker waits for a response before sending its next request.

| Database | Normal | Celebrity |
| :--- | ---: | ---: |
| FeedKV 0.2 | 2,549.6 (2,419.8–2,635.3) | 2,132.4 (1,956.4–2,327.1) |
| Redis 7.4.11 | 2,473.0 (2,436.2–2,559.6) | 2,232.2 (1,959.6–2,322.2) |
| MongoDB 8.0.32 | 2,085.6 (1,897.6–2,181.6) | 2,005.4 (1,744.8–2,127.8) |
| Cassandra 4.1.12 | 207.5 (167.3–208.7) | 321.8 (275.7–321.9) |
| Neo4j 5.26.31 | 325.3 (252.6–386.1) | 603.5 (471.7–678.3) |

- **Host** — One Linux container at a time on Docker Desktop, capped at 2 CPUs and 2 GiB. Two client threads ran in a Windows Release build.
- **Dataset** — Seed 42, 64 users, 256 initial posts, 128 follows and 8 hashtags. The celebrity profile sets `celebrity_post_percent = 10`.
- **Timing** — A one-second read-only warm-up precedes each five-second measurement window. Throughput includes the time to finish outstanding requests.
- **Scope** — FeedKV and Redis ran without persistence. The other databases used their native durability settings. Protocols, storage models, fixed run order and warm server state all affect these single-host results.

[Experiment manifest](evidence/benchmarks/bf_20261006_v2/experiment.json) · [All 20 groups](evidence/benchmarks/bf_20261006_v2/aggregate.json) · [Per-operation latency](docs/BENCHMARK_RESULTS_2026-10-06.md#per-operation-latency)

</details>

In **open loop**, the scheduler offered 100 operations per second across both workers. Each of the 30 runs completed all 500 scheduled requests. The test left maximum capacity unmeasured.

> These short, single-host runs compare specific implementations. Only FeedKV and Redis share both a protocol and a volatile storage model. Three repetitions give a useful range, but they cannot establish a general database ranking.

## What I built

When a user opens their timeline, they want the newest 20 posts from people they follow. I implemented that read five ways and built the [benchmark architecture](ARCHITECTURE.md) around the tradeoff between preparing a feed on write and assembling it on read.

| Database | How the feed is served | Client | Port |
| :--- | :--- | :--- | ---: |
| [FeedKV](src/feedkv_server.cpp) | Update follower timelines on write and read the stored top 20 | [RESP2 subset](src/resp_client.cpp) | 6380 |
| [Redis](src/database_adapter.cpp) | Use sets for relationships and sorted sets for timelines | [Shared RESP2 client](src/resp_client.cpp) | 6379 |
| [MongoDB](src/mongo_adapter.cpp) | Aggregate indexed post documents at read time | [OP_MSG / BSON](src/mongo_client.cpp) | 27017 |
| [Cassandra](src/cassandra_adapter.cpp) | Read author partitions and merge their newest posts | [CQL v4](src/cql_client.cpp) | 9042 |
| [Neo4j](src/neo4j_adapter.cpp) | Traverse follow relationships and order the resulting posts | [HTTP Query API v2](src/neo4j_client.cpp) | 7474 |

### From workload to evidence

1. **Generate the feed.** The [seeded generator](src/workload.cpp) selects timeline reads (40%), profile reads (25%), likes (15%), new posts (10%), hashtag searches (5%) and follows (5%). Change the weights in the [smoke profile](config/feedkv-smoke.conf) or dashboard.
2. **Isolate the measurement.** The [control API](src/control_api.cpp) launches a separate [C++ worker](src/runner.cpp) for each run. The API and browser stay outside the timed request path. The worker measures service latency and scheduling delay separately.
3. **Verify the run.** The [verifier](scripts/verify_evidence.py) checks file hashes, reconciles CSV counts with JSON, recalculates throughput and rebuilds the aggregates. Failed runs retain their diagnostics.
4. **Compare like workloads.** The [Blazor dashboard](ui/Pages/Analysis.razor) checks host and workload settings before showing percentage changes. It reports medians and ranges across at least three eligible runs, keeping each run’s p50, p95, p99 and p99.9 separate.

<details>
<summary><strong>See the comparison dashboard and repeated measurements</strong></summary>

The first pair of FeedKV and Redis runs shows a 6.2% throughput difference. Scroll down in Analysis to see how much that difference varies across the other runs.

![Analysis showing matching host and workload settings for the first normal closed-loop FeedKV and Redis runs](docs/screenshots/analysis.jpg)

![Three accepted repetitions per database with median throughput and latency ranges by operation](docs/screenshots/repetitions.jpg)

The configuration screenshot shows a separate local demo. Both Analysis views use the archived experiment.

</details>

### A bug that changed the experiment

I stopped the [first experiment](evidence/benchmarks/bf_20261006/experiment.json) after small requests stalled on the RESP connection. Nagle’s algorithm was batching small writes while the receiver delayed acknowledgments. I enabled `TCP_NODELAY` on the [client](src/resp_client.cpp) and [FeedKV server](src/feedkv_server.cpp), kept the failed attempt for diagnosis and reran the suite. Only the [completed experiment](evidence/benchmarks/bf_20261006_v2/verification.json) contributes to the numbers above.

## Quick start

Use Windows PowerShell from the repository root after cloning.

```powershell
git clone https://github.com/Pikachu-5/nosql-bench.git
cd nosql-bench
```

### Verify the saved results

With Python 3, run the standard-library verifier. Expect **60 valid runs across 20 groups**.

```powershell
python scripts/verify_evidence.py evidence/benchmarks/bf_20261006_v2
```

### Run your first benchmark

Build the engine and FeedKV together with CMake 3.22+ and a C++20 compiler. These commands use MinGW.

```powershell
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
.\build\benchforge.exe feedkv
```

Leave FeedKV running on port `6380`. Open a second terminal in the repository root.

```powershell
.\build\benchforge.exe validate --config config\feedkv-smoke.conf
.\build\benchforge.exe run --config config\feedkv-smoke.conf
```

Look for `valid=true` and `cleanup=run namespace removed`. Open `runs/<run-id>/summary.json` for the run conditions and `operations.csv` for latency by operation. The [default profile](config/default.conf) uses `noop` to measure harness overhead alone.

### Explore the dashboard

Use the **.NET 9 SDK** and the Release build above. Saved results work with all database servers stopped. The importer verifies the archive, skips identical files and refuses conflicting copies.

**Terminal 1** · Import the results and start the control API on `127.0.0.1:8080`.

```powershell
python scripts/import_experiment.py evidence/benchmarks/bf_20261006_v2
.\build\benchforge.exe serve
```

**Terminal 2** · Start the Blazor WebAssembly dashboard.

```powershell
dotnet restore ui\BenchForge.UI.csproj
dotnet run --project ui\BenchForge.UI.csproj --launch-profile http
```

**[Open FeedKV vs. Redis in Analysis](http://localhost:5180/analysis?baseline=experiments~bf_20261006_v2_feedkv_normal_closed_loop_1&candidate=experiments~bf_20261006_v2_redis_normal_closed_loop_1)** and look for **3 accepted repetitions** on each side. To start a new run, keep FeedKV running, open [Configure](http://localhost:5180/), select **FeedKV** and click **Start run**.

## Reproduce the experiment

With Docker Desktop running Linux containers, use a fresh experiment ID. The suite needs loopback ports `16380`, `16379`, `27018`, `9042` and `7474` free.

```powershell
docker build -f Dockerfile.benchmark -t benchforge-feedkv:local .
python scripts/benchmark_suite.py --experiment benchmark_local_001 --repetitions 3 --duration-ms 5000 --rate 100
python scripts/verify_evidence.py evidence/benchmarks/benchmark_local_001
```

The [suite](scripts/benchmark_suite.py) checks each server before measuring **5 databases × 2 scenarios × 2 load modes × 3 repetitions**. It pins the four external images by digest, runs one database at a time and removes its containers and anonymous volumes on exit.

| Where to look | What you’ll find |
| :--- | :--- |
| `evidence/benchmarks/<experiment>/` | Configurations, build and image details, raw results, logs and aggregates |
| `runs/experiments/` | Local copies for Analysis, including imported results |
| `runs/api/<run-id>/` | Dashboard run files and recovery journal |

<details>
<summary><strong>Run the tests or recover an interrupted run</strong></summary>

```powershell
ctest --test-dir build --output-on-failure
dotnet run --project tests\ComparisonChecks
```

With Python available at CMake configuration time, the nine CTest checks cover parsing, archive boundaries, HTTP framing, cancellation, recovery and measurement accuracy. The .NET checks cover eligibility and repetition summaries. See the [adapter guide](docs/ADAPTERS.md) for live integration checks. Use local test servers only. The adapters assume loopback access and unauthenticated endpoints.

Cancellation gives the worker 30 seconds to finish its current operation, clean up its namespace and save diagnostics. After a crash, inspect the journal and replace `<run-id>` with the affected dashboard run.

```powershell
.\build\benchforge.exe recover --manifest "runs/api/<run-id>/recovery.json"
```

Recovery checks the recorded worker, endpoint and run identity before cleanup. Repeating a successful recovery is safe. A crash before the first journal write can require manual inspection.

</details>

---

[Architecture](ARCHITECTURE.md) · [Adapter guide](docs/ADAPTERS.md) · [Verification history](docs/VERIFICATION_2026-10-06.md) · [Raw evidence](evidence/benchmarks/bf_20261006_v2/)

<sub>BenchForge includes [nlohmann/json 3.12.0](include/nlohmann/) under its [MIT license](include/nlohmann/LICENSE.MIT).</sub>
