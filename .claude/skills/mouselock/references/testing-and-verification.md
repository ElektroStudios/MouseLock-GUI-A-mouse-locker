# Testing and verification

- Preserve the existing net48 MSTest 3.6.4 project, assembly `MouseLock.Tests`, and explicit test references. Tests organized under Core, CustomControls, Interop and Theming: LockSessionTests, ProcessNameListTests, ScheduledTimeTriggerTests, SettingsFileLocatorTests, ToggleKeyParserTests, UserSettingsTests, CustomControlsTests, InteropTests, LogoRecolorizerTests, ThemeManagerTests, ThemePaletteTests and ThemePreferenceTests. Inspect actual runner capabilities; do not use MSTest 4.x-only syntax or switch frameworks automatically.
- The snapshot has 121 TestMethod attributes and 97 DataRow/DataTestMethod attributes combined; these are static counts, not runner cases. Historical report of 197/199 passing under Mono (2 hotkey handle-destruction failures attributed to Mono, not independently verified) is not current verification. The tests for real duplicate registration and Dispose use Integration category and Assert.Inconclusive when initial registration is unavailable. Do not weaken assertions or mark real regressions Inconclusive. Distinguish failures from platform restrictions.
- Prefer pure state-machine, fake-clock, process-name, settings and parser tests. Cover every legal and illegal transition, stale timer callbacks, day changes, cultures, bounds, overflow and state changes exactly once. Add integration seams for manual/automatic transitions rather than driving actual cursor. Include process monitoring with multiple names, manual stop, changing trigger, and unavailable hotkey recovery. Test CLI separately when changed.
- WinForms/GDI/NativeWindow tests should run in STA on Windows with deterministic cleanup and an appropriate message pump for actual messages; inspect the runner's STA support or create controlled STA helper. Existing tests are ordinary TestClass/TestMethod; do not assume all are STA. Restore culture, settings and static state in Finally and avoid parallelism for shared desktop resources. Do not instantiate or show Main with real remembered startup settings. Native integration runs only in an explicitly authorized isolated environment, with input never confined on an unattended/shared desktop.
- For a theme change test both palettes, default system colors in light, contrast, custom control states, checked/focus/hover/disabled and actual Windows non-client behavior; smoke drawing is not enough. Preserve existing assertions and add tests that fail before a regression fix. Do not assert hard-coded desktop DPI or fixed pixel counts outside the contract.

## Windows verification example (PowerShell 5.1, from repo root)
Use a Developer PowerShell with NuGet/MSBuild, appropriate .NET Framework targeting pack and dotnet test SDK available. Detect actual tools; do not install or change dependencies without permission. Explicit static-only requests skip every restore/build/test. Example, not a claim of execution:

```powershell
$solution = 'Source\MouseLock.sln'
$testProject = 'Source\MouseLock GUI.Tests\MouseLock GUI.Tests.vbproj'
& nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& msbuild $solution /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'MSBuild failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('MouseLock-tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
# Safe baseline excludes real hotkey integration; still requires Windows for WinForms/native checks.
& dotnet test $testProject -c Release --no-build --filter 'TestCategory!=Integration' --results-directory $results --logger 'trx;LogFileName=MouseLock.trx'
$testExit = $LASTEXITCODE
$trx = Join-Path $results 'MouseLock.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw 'No TRX result was produced.' }
[xml]$report = Get-Content -LiteralPath $trx -Raw
$counters = $report.TestRun.ResultSummary.Counters
if ($null -eq $counters) { throw 'TRX counters are missing.' }
$counters | Format-List total,executed,passed,failed,inconclusive,notExecuted
if ($testExit -ne 0 -or [int]$counters.total -le 0 -or [int]$counters.passed -ne [int]$counters.total -or [int]$counters.executed -ne [int]$counters.total) {
    throw 'The selected test run was not completely successful; inspect the TRX.'
}
```

- Run without the filter only on an appropriate isolated Windows session after explicit consent for native registration. A filtered run is not full-suite success; report the filter and excluded categories. Keep unique results directory for each run, check exit and actual TRX counts, no stale --no-build. Report warnings, skipped/not-executed/inconclusive separately and no claim of success on zero tests.
- Sonar builds root solution with preserialized resources false; AppVeyor uses Visual Studio 2026, nuget restore, msbuild Release and dotnet test root solution --no-build. Neither historical CI configuration nor a past success guarantees a current result. Validate actual packaging includes intended GUI and CLI (CLI nesting differs) and excludes tests. Do not modify CI or publish artifacts merely to test.
