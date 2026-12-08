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

## Architecture clarification: in-path FPGA and dynamic redistribution

- **Updated and contributor** 2026-12-08 · ChatGPT, based on Ryan's clarification
- **Status and branch** Current design direction clarified · `main` · documentation only
- **Work completed** PID is targeting four heterogeneous PCs with an in-path FPGA and telemetry-driven dynamic workload redistribution. These are complementary objectives, not alternative architectures.
  - **Data plane:** Tensor traffic traverses the FPGA. Intended application-specific functions include packet parsing, expert dispatch/routing, replication and weighted aggregation of expert outputs. The goal is to reduce communication and host-processing overhead relative to software-only distributed MoE inference.
  - **Control plane:** Host resource and execution telemetry, together with network telemetry, informs dynamic expert/workload allocation across heterogeneous PCs. The goal is to reduce bottlenecks caused by unequal or changing compute and memory availability. The exact scheduling and migration mechanism remains to be specified and validated.
  - **Alternative considered:** An off-path FPGA would leave tensor traffic on a conventional network switch while providing telemetry or control assistance. It could avoid the FPGA's link-speed constraint, but would forgo inline replication and aggregation. Treat this as a preliminary design alternative, not the current target or an alternative to dynamic redistribution.
- **Files and references** `docs/PROJECT_CONTEXT.md`; architecture clarification in the December 8 project discussion. For formal requirements and group approval, reconcile with the linked Drive Master Project Context and dated sources.
- **Verification** Design direction clarified by Ryan; no new implementation, simulation, benchmark or hardware measurements were performed. Expected performance benefits remain hypotheses.
- **Blocker or next step** In the midyear report, distinguish the two objectives and justify selecting the in-path topology. Validate link capacity, communication latency, aggregation accuracy, and the cost/benefit of dynamic redistribution against a matched software-only baseline. Do not assume that lower host traffic guarantees faster end-to-end inference.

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
