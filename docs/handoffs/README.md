# Sharing context across branches

Write project updates directly in [docs/PROJECT_CONTEXT.md](../PROJECT_CONTEXT.md). Update your task’s entry and preserve entries from other sessions. Keep detailed evidence in its existing location and link it from the shared file. [Initial repository audit](2026-12-07-repository-setup.md)

## Start or resume a task

1. Read [AGENTS.md](../../AGENTS.md), the [Drive Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit), and your checkout’s project context file.
2. Check `git status --short --branch` and recent commits. Check relevant open PRs and remote branches for updates the integration branch does not yet have. With remote access, fetch the relevant refs and read a teammate’s update without switching branches.

   ```sh
   git fetch origin
   git show origin/<branch>:docs/PROJECT_CONTEXT.md
   ```

3. Confirm the task owner and planned files if work overlaps. Flag updates or evidence you cannot access.

## Share a checkpoint or handoff

1. Update your task entry before you pause, finish, or hand off. Include actual results, remaining checks, and the next concrete step.
2. Include the edit in the task branch when committing and pushing are authorized. Reference the entry in the PR so teammates can find it before merge. If remote publishing is unavailable, record that the entry is local in your handoff to the user.
3. When integrating parallel updates, preserve each task entry and reconcile duplicate entries using verified history. Keep requirements and approved engineering decisions in Drive. Keep secrets and private transcripts out of Git.
