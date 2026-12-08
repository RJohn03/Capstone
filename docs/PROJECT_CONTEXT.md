# PID shared project context

Update this file when you do project work. Each task has one entry. Start or refresh your entry at a meaningful checkpoint and before handing off, pausing, or finishing. Include investigation findings when they affect the next person. Keep open tasks current and leave completed entries available for reference.

Read the [Drive Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit) for project background and follow its sources for approved requirements and decisions. This Git file records work in progress, verification and what happens next. [Collaboration instructions](../AGENTS.md) · [Reading updates across branches](handoffs/README.md)

## Repository documentation and shared progress

- **Updated and contributor** 2026-12-07 · Codex
- **Status and branch** Complete · `codex/pid-repo-organization` · integration into `main` approved
- **Work completed** Audited the README-only baseline, linked the Drive Master Project Context, set up shared Codex and Claude instructions, and made this file the progress record for project sessions.
- **Files and references** `README.md`, `AGENTS.md`, `CLAUDE.md`, `docs/PROJECT_CONTEXT.md`, and `docs/handoffs/README.md`. [Initial repository audit](handoffs/2026-12-07-repository-setup.md)
- **Verification** The baseline has no project build or test entry point. The earlier setup verified ignore rules and the Claude import. Verified the links and both agents’ route to this file. The Drive Master Project Context and AI Instructions now document the Git write-back workflow.
- **Blocker or next step** Use this file to record the next implementation or investigation task. Confirm original checkouts and toolchains before importing implementation.

## Entry template

Copy this template for a new task and update the same entry on later sessions. Use a stable task or issue title so parallel updates can be reconciled.

```markdown
## Task or issue title

- **Updated and contributor** Date, time zone if relevant, and team member or agent
- **Status and branch** Active, blocked, ready for review, or complete with branch or PR
- **Work completed** Changes or findings that matter to the next person
- **Files and references** Paths, relevant commits and links to source evidence
- **Verification** Commands and results, or which checks remain pending
- **Blocker or next step** The concrete next action, open question, or dependency
```
