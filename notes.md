# Efficiency Improver memory (last run 2026-12-09)
## Commands
- Repo SDK pinned in global.json (12.0 alpha) NOT installed on runner; ./build.sh needs download -> repo build not validated. System SDKs 8-11 exist.
- Standalone micro-benchmarks: project in /tmp/gh-aw/agent/bench (outside repo so global.json doesn't apply); set XDG_RUNTIME_DIR=/tmp/gh-aw/agent/xdg DOTNET_CLI_HOME=/tmp/gh-aw/agent/dnhome; add `using System;`.
## Done
- PR #1 (open, draft, no CI checks, no comments as of 12-07): removes RegexOptions.Compiled in AzureDevOpsCommandLineProvider validation. Bench ~4x CPU, 8x alloc.
- 2026-12-07: branch efficiency/assert-that-regex-no-compile -> PR created #3: removes Compiled from 3 static regexes in Assert.That.StringHelpers (non-NET #else). Bench 36-39ms/123KB vs 12ms/26KB.
- 2026-12-07: created monthly issue "[efficiency-improver] Monthly Activity 2026-12" (title prefix auto-added; label efficiency). Number unknown; update it next run (needs update_issue with issue_number).
## Backlog
- MEDIUM: ValueExpression.GetRegex uses Compiled (lazy; non-trivial patterns only).
- MEDIUM: StackTraceHelper (Platform non-NET) & MSBuild/Tasks/StackTraceHelper use Compiled; per-frame use.
- LOW: ArtifactNamingHelper non-NET TemplateFieldRegex Compiled.
- LOW: AzureDevOpsReporter.Configuration compiled regexes at runtime.
- LOW: CountDownEventExtensions single-threaded poll 10ms (wasm only).
- Checked fine: slow-test poll uses Task.Delay; GitHubWorkItemAttribute uses GeneratedRegex.
- PR numbers: #1 (AzDO regex), #3 (Assert.That regexes). Both open drafts, no CI checks/comments as of 12-08. Monthly issue from 12-07 did NOT exist on 12-08 (0 issues in repo) -> re-created 12-08 via create_issue; verify next run.
## Task 6 assessment (12-08)
- test/Performance has MSTest.Performance.Benchmarks (BenchmarkDotNet: AssertThat, CollectionAssertEquivalence, converters, telemetry, TestDataSource) and MSTest.Performance.Runner (e2e processes; records CPU time, peak WS, median/IQR; README says not PR gate; scheduled runs publish artifacts).
- Gap: no benchmark for regex-construction paths (StackTraceHelper, TreeNodeFilter ValueExpression, ArtifactNaming). Infra is good; no PR/issue needed now.
## Tasks last run
- 12-06: T1(partial),T2,T3. 12-07: T4,T2,T3,T7. 12-08: T6(assess),T5(no open issues),T4(nothing to fix),T7.
## Next run: T3 on backlog (StackTraceHelper Compiled removal needs bench of per-frame cost; only if flagged), T2 rescan other areas (non-regex: LINQ in hot paths, string concat in loops).

- 12-09: T7 only (re-created monthly issue AGAIN; none existed in repo issues - check next run, may be a safe-output/issue-disabled problem). PRs #1,#3 still open drafts, no comments. Rescan of Thread.Sleep/Count() found nothing actionable.
