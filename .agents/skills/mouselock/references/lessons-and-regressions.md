# Lessons and regression history

## Evidence and scope
- Historical user-provided conversation, 82 lines, is about MouseLock GUI v1.2 only. It contains no unrelated project requests. Key evidence: initial requirements for system-color light theme, runtime persisted switch and DWM in OnHandleCreated (lines 17-24); reported implementation and testing limitations (28-56); commit title/body (58-80).
- Main refactor `1223ed87dbc8b08af0f0c1ef1d159ea16f579801` contains full rationale in commit body; `7617756` updates changelog; `6ffdbea7e8c81e9544b3bb074f60845e6c3c27d4` adds independent CLI later; `d5f03ed` updates Main. Inspect current source before applying any historical suggestion. The old GUI Globalhotkeys deletion instruction is satisfied by excluding it from compilation, not physically removing the file. Do not silently delete it or confuse it with CLI source.

## Fixed GUI regressions to protect
| Historical problem | Regression contract |
|---|---|
| Scheduled lock compared culture-dependent time strings | Numeric hours/minutes; daily trigger |
| Loaded scheduled time ignored | Apply settings and update monitor immediately |
| Repeated timer subscription | Fixed handlers, explicit start/stop |
| Manual Unlock closed MouseLock under Kill MouseLock | Manual stop never invokes exit action |
| Manual unlock followed by process end started a lock | Stop only if active; never toggle on exit |
| Scheduled/process trigger unlocked active lock | Start only if inactive |
| Hotkey while idle corrupted state | No-op idle/delaying; pause/resume only |
| Resuming kept paused state | Explicit Locked/Paused transitions |
| Hotkey not released on change/disable | Dispose old registration and handle |
| Held key toggled repeatedly | MOD_NOREPEAT |
| Modified digit registered mouse-button key | Explicit D0..9 mapping; bare digit NumPad |
| Duplicate hotkey failed silently | Win32 error notification |
| Partial process names matched | Whole-token, case-insensitive comparison |
| List editing lowercased names | Preserve original casing |
| Tray menu states stale | Derive from state and visibility |
| Hotkey controls enabled when unchecked | Respect both active and checked state |
| Zero interval and huge initial delay crashed | Bounds and checked conversion |
| Invalid INI crashed startup | Tolerant parser with validated defaults |
| Remember disabled retained previous settings | Delete resolved INI on close |
| INI depended on working directory or unwritable Program Files | Executable-relative precedence and user data fallback |
| Minimize left title bar on desktop | Hide in Shown and restore opacity |
| Resolution changes ignored | Recalculate primary screen bounds |
| Process wrappers leaked | Dispose every owned wrapper |

## Current static audit candidates (not reproduced)
- GUI: RegisterToggleHotkey unregisters before replacement; failure leaves the checkbox enabled but no actual shortcut. Startup mode can start anyway, and default bare F1 may not register. Review explicit safe recovery path, especially when starting minimized or hotkey disabled; never start an unattended real lock to reproduce. No implicit auto-lock changes without user authorization.
- GUI: ProcessMonitorTimer tracks one name even when multiple configured names are running. When the tracked name exits, it invokes exit action despite another matching name still running; later tick may relock. Review ownership of a manually started session versus automatically monitored session. Current behavior is not “all matching apps must exit”. Define desired contract and cover deterministic traces before editing.
- GUI: lastFiredDate belongs to one trigger instance; switching trigger/time, restart or clock rollback can change once-per-day semantics. Current implementation is not persistent scheduling. Do not claim exactly-once across restarts or missed minutes.
- GUI: Main_FormClosing saves/deletes settings (may show modal warning) before FormClosed stops timers. A lock may still be active while a warning is open. Ensure releasing input is prioritized and lifecycle cleanup works on exceptions, Dispose without FormClosed and failed construction. Shared theme subscriptions and timers should be owned and cleaned even if window never shown.
- GUI: `AppThemeService.SetTheme` changes current state and My.Settings before Save, then raises event; failure may leave views inconsistent. UserSettings.Save is File.WriteAllText, not an atomic replace. Read-only existing local INI wins over AppData, and changing writability can select different paths. Review only with isolated settings and explicit migration/recovery policy.
- GUI: GlobalHotkey ignores native unregister failure, and its ID counter wraps via Mod &HBFFF; review bounded IDs, failure cleanup and actual owner thread. Do not confuse raw pointers with bounded message IDs.
- CLI: see dedicated reference. Its parser, native registrations, cached resolution, timer races, abrupt exit and cleanup have not received all GUI fixes. Particularly distinguish real-time cursor safety from console message-pump liveness. CLI tests are currently absent from GUI suite; no claim of CLI parity.
- CI: artifact include `Source\*\bin\*` must be checked against deeper CLI path; root solution builds CLI but that alone does not establish artifact inclusion. Historical installer .iss version warning is unverified for the current archive, which lacks the installer source ZIP.
