# PID repository instructions

PID is Western University ECE 4415/4416 Group 20. Read the repository README and open the [Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit) before substantial work or when resuming a task. Use its source map to retrieve the relevant dated evidence. The Master Project Context is a working summary.

## Evidence and project context

- Use Drive for project requirements, approved group decisions, research, meetings and report preparation. Start with the Knowledge Index, then open the dated decision, submission or other primary source relevant to the task. The Current Project Status is a working summary. [Capstone knowledge base](https://drive.google.com/drive/folders/1chPA9-xsB7IpBADRUD_eFvBusxmaKVgk) · [Knowledge Index](https://docs.google.com/document/d/1zEzuPHbhsW_YGkY-W79XmLs2gYmwEDOajOTWmWgWRag/edit) · [Current Project Status](https://docs.google.com/document/d/13gCFblIhYdMbLXE8uNwgqqzMKH8icneOyGyZD94xnU0/edit)
- Use GitHub for implementation, versioned technical and interface specifications, dependency versions, and reproducible build and test procedures. Cite a commit and path for implementation claims.
- State when a required Drive source is inaccessible. Use available evidence and ask for the specific missing source when it affects the work.
- Never fabricate design requirements, engineering decisions, implementation progress, test results or citations. Distinguish proposals, approved decisions, verified implementation, simulation and measured results. Report conflicting sources and seek group confirmation for scope or requirement changes.

## Session continuity

- Check the current branch, working tree and recent commits before editing. Read the latest relevant [team handoffs](docs/handoffs/README.md). Check related open pull requests and remote branches when work may overlap. Use the handoff to identify outstanding work and verify it against the current files and project sources.
- Preserve other people’s local work. If tasks overlap, identify the active branch and owner and coordinate before editing the same files.
- For substantial tasks, update a short handoff on the task branch at a checkpoint or before ending a session. Include the branch or PR, relevant commits or paths, source links, what changed, actual verification results, blockers and the next step. Link the note from the PR when one exists. Only publish it through the authorized Git workflow.

## Repository work

- Keep changes within the approved task. Before changing layout, inspect build paths, scripts, tool manifests and lockfiles, CI, Git history, embedded repositories, submodules and vendor project files. Use a separate branch for approved restructuring and get approval before moving, renaming, deleting, committing or pushing as part of that work.
- Preserve upstream commits, licences and notices, submodule pins, vendor project layout and tool-managed files required to reproduce builds. Keep credentials, model downloads, local environments and generated output out of commits. Review the staged paths before committing.
- Use the documented entry points and report the commands run, results and any checks that required unavailable tools or hardware. For benchmark evidence, record commit, configuration, hardware, model, workload, units and raw evidence location.
- Keep links to project sources concise. Write back to the shared Drive only when the user authorizes it.
