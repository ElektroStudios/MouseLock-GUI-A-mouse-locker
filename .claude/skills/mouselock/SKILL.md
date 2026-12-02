---
name: mouselock
description: Maintain MouseLock GUI and its separate CLI for Windows, VB.NET .NET Framework 4.8. Use for code review, bug fixes, cursor-lock state transitions, timers, scheduled/process triggers, hotkeys, INI settings, WinForms themes, native interop, MSTest, CI and release preparation. Activates for MouseLock GUI, MouseLock.CLI, bloqueo del ratón, atajos globales, temporizadores y temas.
---

# MouseLock

## Required workflow
1. Inspect the actual supplied worktree, solution, project files and related tests. Identify whether the task affects GUI, CLI or both; do not assume that they share a core or version.
2. Read [coding standards](references/coding-standards.md) completely and [repository and standards](references/repository-and-standards.md). Read every specialist reference relevant to the task, including the regression history before changing established behavior.
3. Establish the affected contracts and resource ownership before editing. For bug fixes, prefer a failing deterministic regression test first where feasible. Preserve the user's ability to release the cursor, pause, stop and exit; do not operate the real desktop in unattended tests.
4. Make the smallest coherent change across callers, state, interop, UI, tests and documentation. Explicit user constraints prevail, including static-only work. Specific project contracts override general defaults; a known defect is not a contract.
5. Follow [testing and verification](references/testing-and-verification.md) and [delivery and release](references/delivery-and-release.md). Use actual tool availability. Never fabricate results or access real settings without permission.

## Reference map
- [Lock state and triggers](references/lock-state-and-triggers.md): GUI state machine, timing, manual and automatic transitions, process list.
- [Hotkeys and interop](references/hotkeys-and-interop.md): registration, native ownership, keyboard semantics and safe testing.
- [Settings and persistence](references/settings-and-persistence.md): MouseLock.ini, numeric validation and theme settings.
- [Themes and controls](references/themes-and-controls.md): palette, runtime theme changes, floating window, designer and DPI.
- [CLI and lifecycle](references/cli-and-lifecycle.md): separate console program, parser and lifecycle, differences from GUI.
- [Lessons and regressions](references/lessons-and-regressions.md): historical fixes and current audit candidates.

## Definition of Done
Preserve supported behaviors and escape paths, validate the actual targets and classic project registrations, add relevant regression coverage, restore resources/state on all exits, and report exact build/test results or limitations. Do not equate static inspection, a portable runner, or successful compilation with Windows UI/native verification. Return only requested deliverables; describe changes and verification in Spanish, with English source, documentation and proposed commit text. Never commit or publish without explicit authorization.
