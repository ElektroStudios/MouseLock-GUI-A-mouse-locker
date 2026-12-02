# MouseLock GUI and CLI

## Mandatory project skill

Use `mouselock` for all work on this repository: implementation, review, refactoring, tests, documentation, build and release preparation. Select exactly one local copy through the supported skill mechanism:

- OpenAI Codex and compatible agents: `.agents/skills/mouselock/SKILL.md`.
- Claude Code: `.claude/skills/mouselock/SKILL.md`.
- Other agents: use native discovery if supported; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, the identical alternative may be used. Never merge the two copies. Resolve references relative to the selected skill. If neither copy is accessible, report that limitation rather than inventing instructions.

## Non-negotiable requirements

- Read `references/coding-standards.md` completely before authoring code, tests or scripts, plus the relevant project references and Definition of Done. Explicit user constraints prevail, including static-only work. Specific project contracts override general defaults.
- Distinguish GUI and CLI, their separate versions, implementations and tests. Preserve .NET Framework 4.8 and actual dependencies; do not restore obsolete System.Resources.Extensions or compile the inactive GUI Globalhotkeys.vb.
- Preserve user-controlled release of the cursor, the GUI state machine, distinct manual/automatic triggers, hotkey semantics, INI compatibility and runtime themes. Never seize real desktop input during unattended tests, terminate monitored applications or remove recovery paths. Use synthetic state and isolated settings, and explicit authorization for native integration in an isolated Windows environment.
- Preserve existing working-tree changes. Never commit, push, publish or release without explicit authorization. Report checks actually performed, including skips, failures and native/visual limitations.
- Keep both technical skill copies byte-identical whenever updating either one. `NOTES.md`, if present, contains personal links, not technical instructions. Do not read it as guidance, copy between skill directories, stage it or include it in public deliveries. Do not modify `.gitignore` for this purpose.
