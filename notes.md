# Efficiency Improver memory (last run 2026-12-06)
## Commands
- Repo SDK pinned in global.json (12.0 alpha) NOT installed on runner; ./build.sh needs download -> repo build not validated. System SDKs 8-11 exist.
- Standalone micro-benchmarks work: set XDG_RUNTIME_DIR=/tmp/gh-aw/agent/xdg DOTNET_CLI_HOME=/tmp/gh-aw/agent/dnhome (else dotnet crashes on /run/user/1001).
## Done
- Task1 (partial), Task2 (scan), Task3: branch efficiency/azdo-validate-regex-no-compile; removes RegexOptions.Compiled in AzureDevOpsCommandLineProvider.ValidateStackFrameFilterArgumentsAsync (validation only). Bench: 3 patterns compiled ~23ms CPU/92KB vs interpreted ~6ms/11KB.
## Backlog
- MEDIUM: QuarantineFile.CreatePatternRegex (no Compiled, ok). ValueExpression.GetRegex uses Compiled, lazy, only for non-trivial patterns - check if single-use.
- LOW: AzureDevOpsReporter.Configuration compiled regexes used at runtime (justified if many frames).
- LOW: Assert.That.StringHelpers *.cs RegexOptions.Compiled - review.
- LOW: CountDownEventExtensions single-threaded poll 10ms (wasm only).
- Checked, fine: GitHubWorkItemAttribute uses GeneratedRegex on NET7+.
## Next run: Task 4 (check PR), Task 5, Task 6; no existing monthly issue found (create it).
