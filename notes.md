# Perf Improver memory

## Validated commands (last validated 2026-12-06)
- Linux runner: `export XDG_RUNTIME_DIR=/tmp/gh-aw/agent/xdg DOTNET_CLI_TELEMETRY_OPTOUT=1` (mkdir -p, chmod 700) BEFORE `./restore.sh`; otherwise dotnet crashes on missing /run/user/1001 (NuGet named mutex).
- `./restore.sh` succeeds (~35s) and installs pinned SDK (12.0.100-alpha) into `.dotnet/`.
- Build: `./build.sh` ; unit tests: `./build.sh -test` ; pack: `./build.sh -pack`
- Benchmarks: BenchmarkDotNet in `test/Performance/MSTest.Performance.Benchmarks` (Assert.That, CollectionAssert equivalence, TestNode converters, telemetry, data-source utils); E2E runner `test/Performance/MSTest.Performance.Runner` (see test/Performance/README.md). Not PR gates.
- Not yet validated: actually running benchmarks / full build.

## Findings
- Hot paths reviewed and already optimized: PropertyBag (linked list, no LINQ), Assert collection impls (HashSet/Dictionary counts), Assert regex cache (bounded), TestPartition, SequenceEqual any-order.
- No open perf-improver PRs/issues as of 2026-12-06; no open perf-labelled issues found via search.

## Backlog (unmeasured ideas, low priority)
1. TestExecutionManager.SourceExecution: two LINQ passes (Where + Select) over tests - negligible.
2. TestProgressStateAwareTerminal refresh: OrderBy/ToArray per refresh (periodic, not hot).
3. Check AzureDevOpsReporter / QuarantineFile regex construction (per-run, likely fine).
4. Candidate for measurement: discovery path (TypeEnumerator attribute lookups) using Runner PlainProcess scenarios.

## Task log
- 2026-12-06: Task 1 (commands), Task 2 (opportunities), Task 7. Next run: prefer Task 6 (run existing benchmarks to find real hotspots) and Task 3.
