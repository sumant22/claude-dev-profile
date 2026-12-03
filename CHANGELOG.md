# Changelog

## 1.1.2 — 2026-12-03

- **Safer undo:** backups now keep the files as they were before and after the apply, plus a manifest
- Undo asks before overwriting a file you edited after the apply, instead of silently replacing it
- Undo works newest first: run it again to reverse the next older apply. Each undo is marked, and the files it replaces are kept in the backup folder
- Older backups (1.1.1 and earlier) still restore, after a warning
- README: uninstalling the plugin does not revert changed files; run undo first

## 1.1.1 — 2026-12-03

- **Undo fix:** the backup step now writes `created.txt`, so `/dev-profile undo` also removes files the plan created
- **Manual start only:** the skill sets `disable-model-invocation: true`; it runs only when you type the command, never on its own
- Marketplace entry now carries the plugin version
- README: plugin installs use `/dev-profile:dev-profile` for every command; Option 2 gives the short form

## 1.1.0 — 2026-10-04

- **Backup and undo:** on **go**, every file the plan changes is copied to `~/.claude/dev-profile-backups/<date-time>/` first. New `/dev-profile undo` restores the most recent backup
- **Conflict detection:** new report section listing rules that contradict each other across global and repo `CLAUDE.md`, `AGENTS.md`, memory and skills, each with a proposed resolution
- **Context cost:** the summary now shows roughly how much text loads into every session before and after the plan, and proposes moving long detail out of `CLAUDE.md`
- **Global or project test:** a personal rule goes to the global profile only when the same correction appears in two or more projects; otherwise it stays in that project's memory
- **Rule quality test:** vague rules ("write clean code") are rewritten into the concrete behaviour the evidence shows, or dropped
- `AGENTS.md` is now read alongside `CLAUDE.md`

## 1.0.1 — 2026-10-04

- Template: added an iOS/SwiftUI example beside Flutter, React and PHP
- README: install notes (use a terminal for `/plugin` commands, choose one install method)
- README: correct plugin update command and auto-update steps
- README: note to back up `~/.claude/CLAUDE.md`, memory and skills before saying **go**

## 1.0.0 — 2026-10-01

- First release of the `dev-profile` skill: `/dev-profile`, `/dev-profile apply`, `/dev-profile privacy`
- Global profile template at `templates/CLAUDE.md.example`, with Flutter, React and PHP examples
- One-command install through the Claude Code plugin marketplace
