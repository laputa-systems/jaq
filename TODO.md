Prefix: JAQ
Next: 6
### JAQ-4 · P3 · Add representative performance outcomes and attribution

- **Area:** performance · benchmarks
- **Where:** bench.sh, examples/benches.json, examples/bench_driver.py, Makefile (bench targets)
- **Problem:** The upstream harness (bench.sh) times synthetic filters and startup but does not assert completed outputs or cover representative file and format journeys, memory, or attribution; it also depends on GNU time and its shell loops can mask failures. examples/bench_driver.py now adds a single `upto` workload with an output oracle (expects 8193) and validates upstream result records, but it still reports `performance_verdict: not measured`, with no memory or attribution evidence and no file/format or library workloads.
- **Recommendation:** Design representative CLI and library workloads with output oracles and CPU, memory, and attribution evidence; preserve the existing public behavior.
- **Fix with:** bench-pyramid
- **Effort:** M

### JAQ-5 · P3 · Terminal version output omits the maintainer footer

- **Area:** Owned-tool CLI
- **Where:** `jaq/src/help.txt`; `jaq/tests/help.rs`; https://github.com/joshuarli/usr/blob/728d4a2b/dotfiles/base/.agents/standards/design-cli.md#owned-tools
- **Problem:** `jaq --version` prints its version without the maintainer footer that the owned-tool contract asks for on a terminal.
- **Recommendation:** On a terminal, end the version output with the maintainer footer once. Keep the redirected output as it is, because scripts read it. Test both on a PTY and redirected.
- **Acceptance:** A PTY test and a redirected test cover the version output, and the next release prints it.
- **Fix with:** none
- **Effort:** S

