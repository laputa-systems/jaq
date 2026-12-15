Prefix: JAQ
Next: 5
### JAQ-4 · P3 · Add representative performance outcomes and attribution

- **Area:** performance · benchmarks
- **Where:** bench.sh, examples/benches.json, examples/bench_driver.py, Makefile (bench targets)
- **Problem:** The upstream harness (bench.sh) times synthetic filters and startup but does not assert completed outputs or cover representative file and format journeys, memory, or attribution; it also depends on GNU time and its shell loops can mask failures. examples/bench_driver.py now adds a single `upto` workload with an output oracle (expects 8193) and validates upstream result records, but it still reports `performance_verdict: not measured`, with no memory or attribution evidence and no file/format or library workloads.
- **Recommendation:** Design representative CLI and library workloads with output oracles and CPU, memory, and attribution evidence; preserve the existing public behavior.
- **Fix with:** bench-pyramid
- **Effort:** M
