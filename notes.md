# Efficiency Improver memory (last run 2026-12-07)
## Commands
- Repo SDK pinned in global.json (12.0 alpha) NOT installed on runner; ./build.sh needs download -> repo build not validated. System SDKs 8-11 exist.
- Standalone micro-benchmarks: project in /tmp/gh-aw/agent/bench (outside repo so global.json doesn't apply); set XDG_RUNTIME_DIR=/tmp/gh-aw/agent/xdg DOTNET_CLI_HOME=/tmp/gh-aw/agent/dnhome; add `using System;`.
## Done
- PR #1 (open, draft, no CI checks, no comments as of 12-07): removes RegexOptions.Compiled in AzureDevOpsCommandLineProvider validation. Bench ~4x CPU, 8x alloc.
- 2026-12-07: branch efficiency/assert-that-regex-no-compile -> PR created (number unknown): removes Compiled from 3 static regexes in Assert.That.StringHelpers (non-NET #else). Bench 36-39ms/123KB vs 12ms/26KB.
- 2026-12-07: created monthly issue "[efficiency-improver] Monthly Activity 2026-12" (title prefix auto-added; label efficiency). Number unknown; update it next run (needs update_issue with issue_number).
## Backlog
- MEDIUM: ValueExpression.GetRegex uses Compiled (lazy; non-trivial patterns only).
- MEDIUM: StackTraceHelper (Platform non-NET) & MSBuild/Tasks/StackTraceHelper use Compiled; per-frame use.
- LOW: ArtifactNamingHelper non-NET TemplateFieldRegex Compiled.
- LOW: AzureDevOpsReporter.Configuration compiled regexes at runtime.
- LOW: CountDownEventExtensions single-threaded poll 10ms (wasm only).
- Checked fine: slow-test poll uses Task.Delay; GitHubWorkItemAttribute uses GeneratedRegex.
## Tasks last run
- 2026-12-06: T1(partial),T2,T3. 2026-12-07: T4,T2,T3,T7. Not yet: T5 (no open issues exist), T6.
## Next run: Task 6, Task 5, Task 4 for new PR.
