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
- 2026-12-07: Task 2 re-scan + Task 7 (created monthly issue 2026-12). Found RegexOptions.Compiled in ValueExpression.GetRegex (TreeNodeFilter, lazy, per-filter), StackTraceHelper (lazy), AzDO reporter config (PR #1 by efficiency-improver covers AzDO validation). No confident measurable change; no PR. Next: Task 6 (run BenchmarkDotNet on test/Performance/MSTest.Performance.Benchmarks) and measure compiled vs interpreted regex in TreeNodeFilter on many tests.
- Open PRs 2026-12-07: #1 (efficiency-improver, not mine), #2 (docs). No maintainer instructions seen.
- 2026-12-08: Task 2/6 + 7. Sandbox has system dotnet 8/9/10 (no .dotnet dir; repo SDK not installed). Microbench (net10, /tmp, throwaway) of TreeNodeFilter-style regex `^.*Test_[0-9]+.*$` IgnoreCase: Compiled ctor+first match ~19ms vs ~(interp) ~1ms; per-match ~0.28us compiled vs ~0.6us interp -> break-even ~50k matches per filter segment. Marginal/noisy; NOT worth a PR. Open PRs: #1,#3 (efficiency-improver regex Compiled removal, overlap w/ this area), #2 docs. Monthly issue search found none for 2026-12 (my 12-07 create apparently not applied) -> created again 12-08.
- Next: avoid regex-compiled direction (covered by efficiency-improver). Try discovery path / TypeEnumerator measurement only if SDK installable (./restore.sh).
- 2026-12-09: Task 2 recheck + 7. Open PRs: #1,#2,#3 (none mine). list_issues returns 0 issues total and no monthly issue found (issues may be disabled on this fork, or earlier creates not applied); re-attempted create. No new perf PR. Backlog unchanged; still avoid regex-compiled direction.
