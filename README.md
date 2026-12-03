# claude-dev-profile

A Claude Code skill that turns your chat history into a small, categorised set of working rules.

Run `/dev-profile` inside any project. Claude reads your past sessions, memory, skills and git history,
then shows you one report: how you work, what you repeat, what slows you down, which rules should become
a personal profile, which should become team skills, and what private data should not be stored.
Nothing on disk changes until you say **go**. When you do, every file about to change is backed up first,
and `/dev-profile undo` puts it all back.

Works for any language or framework. The skill itself contains no personal data.

## Why

Long chat histories do not make Claude better at working with you. Rules do. But rules scattered across
hundreds of memory notes are recalled unreliably, mixed with stale task state, and easy to bloat with
private details. This skill separates them:

| Category | Examples | Lands in |
|---|---|---|
| Coding principles | minimal change, no refactor unless asked, no rationale comments | personal profile |
| Communication style | restate a complex bug before fixing, no trailing questions | personal profile |
| Debugging workflow | reproduce → root cause → minimal fix → edge cases → verify | personal profile |
| Architecture preferences | reuse the module's state layer, respect layer boundaries | personal profile |
| Code patterns | approved implementations with the file that shows them | project memory |
| Change-management rules | never delete unwired code, wait for go before commit | personal profile |
| Skills and workflows | scaffolding, audits, PR review, release steps | team skills |
| Project knowledge | architecture, utilities, naming, tooling facts | project memory |
| Temporary context | current bugs, branches, open PRs, dated and expiring | project memory |
| Working-habit observations | context re-explained each session, credentials pasted, repeated manual steps | report only |
| Repeated prompts | anything typed twice in similar form → template or skill | report only |

Every recommendation is labelled **personal** or **team**, so you know what to keep for yourself and what
to propose to your teammates.

## Install

Choose **one** method below, not both. If you install it both ways, the skill appears twice in the `/` list.

### Option 1 — plugin (one command)

Run these in Claude Code in a **terminal**. IDE extensions (VS Code, JetBrains and others) may not support
`/plugin` commands in their chat panel, so open the IDE's built-in terminal and start `claude` there.

```
/plugin marketplace add sumant22/claude-dev-profile
/plugin install dev-profile@claude-dev-profile
```

Plugin skills are namespaced, so after a plugin install every command in this README starts with
`/dev-profile:dev-profile` instead of `/dev-profile` (for example `/dev-profile:dev-profile undo`).
Prefer the short `/dev-profile`? Use Option 2.

To update, run `claude plugin update dev-profile@claude-dev-profile` in your terminal.
Uninstalling the plugin does not revert the files it changed. Run `/dev-profile:dev-profile undo` first if
you want them back.
To update automatically, open `/plugin` → **Marketplaces** → **claude-dev-profile** → **Enable auto-update**.

### Option 2 — copy the skill (plain `/dev-profile` command)

Personal, every project on this machine:

```bash
git clone https://github.com/sumant22/claude-dev-profile.git
cp -r claude-dev-profile/skills/dev-profile ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/sumant22/claude-dev-profile.git
Copy-Item -Recurse claude-dev-profile\skills\dev-profile "$env:USERPROFILE\.claude\skills\"
```

Team, one repository:

```bash
cp -r claude-dev-profile/skills/dev-profile <your-repo>/.claude/skills/
```

Start a new Claude Code session. `/dev-profile` appears in the skill list.

## Use

The skill runs only when you type the command. Claude never starts it on its own, because it reads your
past session transcripts.

| Command | What happens |
|---|---|
| `/dev-profile` | Full analysis. Read-only. Produces the ten-part report below. |
| `/dev-profile apply` | Applies the plan you approved in the report. Run it in the same session as the report. |
| `/dev-profile privacy` | Only the privacy scan: credentials, emails, customer data stored where they should not be. |
| `/dev-profile undo` | Reverses the most recent **go**. Run it again to go further back. Asks before overwriting any file you edited since. |

### The report

1. Summary of how you work, five lines, including what already works well, plus how much text is loaded
   into every session before and after the plan
2. Action table: Create / Update / Delete / Keep, one row per file, rule or skill, each labelled personal or team
3. Proposed global profile for `~/.claude/CLAUDE.md`, under 80 lines
4. Proposed memory index, grouped by category
5. Skills: existing ones with keep / update / merge / retire, plus proposed new ones with trigger sentences
6. Working-habit observations: what costs you time or risk today, and the one change that fixes each
7. Repeated prompts, each with a proposed reusable template or skill
8. Conflicts: rules that contradict each other across `CLAUDE.md`, `AGENTS.md`, memory and skills, with a resolution
9. Privacy findings
10. Open questions where the evidence is thin or conflicts

Review it. Edit anything. Then say **go**. Claude backs up every file the plan touches to
`~/.claude/dev-profile-backups/<date-time>/`, applies exactly the approved rows, and lists the final files.
If you change your mind, `/dev-profile undo` restores that backup. It works newest first, so running it
twice undoes the last two applies. If you edited a file after the apply, undo shows what changed and asks
before overwriting it. Undo keeps a copy of whatever it replaces, and backups are never deleted.

Two checks keep the profile small: a rule goes global only if the same correction shows up in two or more
projects, and every rule must be concrete enough to point at a moment it was broken. Vague rules are rewritten
or dropped.

### Where the evidence comes from

You do not need a CLAUDE.md or curated memory. Claude Code already saves every session on your machine.
The skill reads, in order of usefulness:

1. Session transcripts under `~/.claude/projects/<project>/`
2. Prompt history at `~/.claude/history.jsonl`
3. Your own git commits in the repo
4. The codebase itself
5. Memory, CLAUDE.md, `AGENTS.md`, skills, hooks, if they exist
6. The current conversation

Transcripts may contain things you pasted, including secrets. The skill reads them for patterns only and
never copies a credential, email or customer record into the report or any file.

The skill runs inside your own Claude Code session. Transcripts are read the same way Claude reads any
other file you open with it. The skill sends nothing anywhere else, and writes nothing until you say **go**.

**New user with almost no history?** The skill runs a short interview instead of inventing a profile. Rules
from the interview are marked *stated, not yet observed* and upgrade to *confirmed* on a later run once the
transcripts show them in practice.

## Does it restrict Claude?

No. The profile's first principle is **analyse freely, act narrowly**. Rules limit what Claude changes
without asking, never what it notices or suggests. Better approaches, hidden risks and newer APIs still
arrive, in a short separate section after the requested work, so your fix stays exactly scoped and the ideas
are yours to take or leave. Open design questions are exempt from the minimal-change rules entirely.

## Does it break anything?

No. Analysis is read-only. Existing memory, skills and hooks keep working unchanged. After **go**, only the
rows you approved are touched. Temporary notes never become permanent rules without your explicit
confirmation.

## What is in this repo

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   marketplace listing, enables /plugin install
skills/dev-profile/SKILL.md       the skill. Copy this folder for a manual install.
templates/CLAUDE.md.example       a starting global profile you can edit by hand
CHANGELOG.md                      release notes
```

## Roadmap

Ideas for upcoming versions, in planned order. What gets built next depends on your feedback.

1. **Faster, safer transcript reading:** a small script that extracts only your own messages from session
   transcripts and masks secrets, so every command runs faster, cheaper and more consistently
2. **`/dev-profile check`:** see which rules are working, which never fire, and which corrections still repeat
3. **Export to `AGENTS.md`:** write your rules where Codex, Cursor and Copilot read them
4. **`/dev-profile team`:** merge several developers' reports; rules everyone shares go to the repo
   `CLAUDE.md`, the rest stay personal
5. **Secrets report for transcripts:** `/dev-profile privacy` also scans old session transcripts and lists
   any passwords or tokens found, with steps to rotate them. Report only; transcripts are never edited
6. **Hooks from hard rules:** offer to turn "never" rules (such as "never commit without go") into hooks
   that actually block the action

Have an idea or a problem? [Open an issue](https://github.com/sumant22/claude-dev-profile/issues).

## Contributing

Issues and pull requests welcome. Keep the skill stack-neutral and free of personal data.

## License

MIT
