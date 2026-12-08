# PID repository instructions

PID is Western University ECE 4415/4416 Group 20. Read the repository README and open the [Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit) before substantial work or when resuming a task. Use its source map to retrieve the relevant dated evidence. The Master Project Context is a working summary.

## Evidence and project context

- Use Drive for project requirements, approved group decisions, research, meetings and report preparation. Start with the Knowledge Index, then open the dated decision, submission or other primary source relevant to the task. The Current Project Status is a working summary. [Capstone knowledge base](https://drive.google.com/drive/folders/1chPA9-xsB7IpBADRUD_eFvBusxmaKVgk) · [Knowledge Index](https://docs.google.com/document/d/1zEzuPHbhsW_YGkY-W79XmLs2gYmwEDOajOTWmWgWRag/edit) · [Current Project Status](https://docs.google.com/document/d/13gCFblIhYdMbLXE8uNwgqqzMKH8icneOyGyZD94xnU0/edit)
- Use GitHub for implementation, versioned technical and interface specifications, dependency versions, and reproducible build and test procedures. Cite a commit and path for implementation claims.
- State when a required Drive source is inaccessible. Use available evidence and ask for the specific missing source when it affects the work.
- Never fabricate design requirements, engineering decisions, implementation progress, test results or citations. Distinguish proposals, approved decisions, verified implementation, simulation and measured results. Report conflicting sources and seek group confirmation for scope or requirement changes.

## Session continuity

- Before starting or resuming work, read [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md). Check your branch, working tree and recent commits. Review related open PRs and remote branch versions of that file for teammate updates that have yet to merge.
- Whenever you do project work, write directly to your task entry in `docs/PROJECT_CONTEXT.md` at a meaningful checkpoint and before you pause, finish, or hand off. Record the contributor, date, status, branch or PR, work completed, files and evidence, actual verification results, blockers, and the next concrete step. Update the same entry when resuming a task. Preserve teammates’ entries.
- Share the file update alongside the work through the authorized Git workflow. Point to your entry from the PR when one exists. Say when an update is still local or when a teammate’s context is inaccessible. [Sharing context across branches](docs/handoffs/README.md)
- If tasks overlap, identify the active branch and owner and coordinate before editing the same files.

## Repository work

- Keep changes within the approved task. Before changing layout, inspect build paths, scripts, tool manifests and lockfiles, CI, Git history, embedded repositories, submodules and vendor project files. Use a separate branch for approved restructuring and get approval before moving, renaming, deleting, committing or pushing as part of that work.
- Preserve upstream commits, licences and notices, submodule pins, vendor project layout and tool-managed files required to reproduce builds. Keep credentials, model downloads, local environments and generated output out of commits. Review the staged paths before committing.
- Use the documented entry points and report the commands run, results and any checks that required unavailable tools or hardware. For benchmark evidence, record commit, configuration, hardware, model, workload, units and raw evidence location.
- Keep links to project sources concise. Write back to the shared Drive only when the user authorizes it.
