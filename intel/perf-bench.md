# Perf bench
Auto-written by scripts/bench_ci.py. Machine rows: intel/perf-bench.jsonl.

Bench gate: **PASS**. Gate host: Linux 7.0.0-1020-azure. The gate compares runs on the same host only; a host change re-primes the baseline.

| date | commit | suite | wall_s | mut | mut/sec |
|------|--------|------|------:|----:|--------:|
| 2026-12-13 | 2344f6b | speed |    1.31 | 96 |     73.0 |
| 2026-12-13 | 2344f6b | fixture |    9.03 | 29 |      3.2 |
