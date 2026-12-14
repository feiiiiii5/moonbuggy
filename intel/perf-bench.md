# Perf bench
Auto-written by scripts/bench_ci.py. Machine rows: intel/perf-bench.jsonl.

Bench gate: **PASS**. Gate host: Linux 7.0.0-1020-azure. The gate compares runs on the same host only; a host change re-primes the baseline.

| date | commit | suite | wall_s | mut | mut/sec |
|------|--------|------|------:|----:|--------:|
| 2026-12-14 | 1ca5641 | speed |    1.33 | 96 |     72.2 |
| 2026-12-14 | 1ca5641 | fixture |    9.21 | 29 |      3.1 |
