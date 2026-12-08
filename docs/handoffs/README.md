# Team handoffs

Use this directory to carry engineering context across people, shells and AI agents. Each active task gets its own short Markdown note in its working branch. Keep it current when you change direction, run an important check, encounter a blocker, or finish. Tasks with a pull request should link their note from the PR description so teammates can find it before the branch merges.

## Starting or resuming work

1. Read [AGENTS.md](../../AGENTS.md) and open the [Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit). Use its linked sources to verify the requirement or decision affecting the task.
2. Check `git status --short --branch` and recent commits. With GitHub access, check related open pull requests and branch activity when work may overlap. Use the GitHub view or `gh pr list`. Read a teammate’s branch note without switching branches using `git show origin/<branch>:docs/handoffs/<note>.md` after refreshing that remote branch if needed.
3. Read the latest relevant handoff and compare it with the current code. Confirm the task owner and intended files before editing overlapping work. If an agent lacks a source or a teammate’s changes are local, record the gap and ask for the specific information needed to continue.
4. Update the same task note when handing work back. Include the next concrete step and its evidence. Keep live session context private and share only the engineering facts the next person needs.

## Handoff template

Use a unique filename such as `YYYY-MM-DD-<task>-<member>.md`. The status can be `active`, `blocked`, `ready for review`, or `complete`.

```markdown
# Task title

- Updated (date/time and zone) and owner
- Status, branch or PR, and baseline or relevant commits
- Goal, relevant files, and overlapping work
- Drive source links and Git paths consulted
- Work completed and current state
- Verification commands, results and evidence links, or checks still pending
- Assumptions, blockers and decisions awaiting group confirmation
- Next concrete step and person needed, if known
```

Keep approved decisions and requirements in Drive. Link those sources from the note. Keep measurements and confirmations traceable to evidence. Leave credentials, local logs and full chat transcripts out of handoffs.
