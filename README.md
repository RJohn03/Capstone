# PID Capstone

PID is Group 20 of Western University’s ECE 4415/4416 engineering capstone. The team is investigating distributed LLM inference across heterogeneous commodity PCs. The proposal describes a Terasic DE10-Standard FPGA, a custom daughterboard, host software, and telemetry-driven workload adjustment. Start with the [Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit), then check the linked project sources for approved scope and current status. [Capstone knowledge base](https://drive.google.com/drive/folders/1chPA9-xsB7IpBADRUD_eFvBusxmaKVgk) · [Knowledge Index](https://docs.google.com/document/d/1zEzuPHbhsW_YGkY-W79XmLs2gYmwEDOajOTWmWgWRag/edit)

## Repository map

| Path | Purpose |
| --- | --- |
| `README.md` | Project overview, setup and verification |
| `AGENTS.md` | Shared repository instructions for AI coding agents |
| `CLAUDE.md` | Loads the shared instructions into Claude Code |
| `.gitignore` | Local credentials and generated artifacts to exclude from Git |
| `docs/PROJECT_CONTEXT.md` | Shared progress, verification, blockers and next steps |

Add subsystem directories when approved source or specifications are ready to enter the repository. Use native project layouts and record each component’s build and test commands alongside it.

## Development environment and setup

Use Git and an account with access to the private repository.

```sh
git clone https://github.com/RJohn03/Capstone.git
cd Capstone
git status --short --branch
```

Start AI coding sessions in the repository root. Open the Drive Master Project Context and read the [shared project context](docs/PROJECT_CONTEXT.md) before work. Write your progress directly into that file at checkpoints and before you hand off, pause, or finish. Share the update through your task branch and point teammates to the entry in your PR. [Sharing context across branches](docs/handoffs/README.md)

## Build and test

The GitHub baseline at `4a27860` contains only the initial README. Build, simulation, firmware flashing, and integration commands are pending versioned project sources and toolchain instructions. Runtime and hardware validation are pending.

The Drive archive contains exploratory exo material. Its Windows preview uses a sibling exo checkout, Python 3.13, and a prebuilt dashboard. It is a loopback-only dashboard and API experiment with networking shims and disabled model runners. Its scripts and environment are outside this repository. [Windows preview notes](https://drive.google.com/open?id=1hoDr6s6Q4NmMQRqulYQNdwtet9gUehHq)

## Where project information lives

| GitHub | Google Drive |
| --- | --- |
| Implementation, versioned interface specifications, toolchain and lock files, build and test procedures, benchmark configurations, and small reproducible fixtures | Course requirements and submissions, group decisions, research, meetings, report drafts, and large validation evidence |

For report claims, link the relevant Git commit, test configuration, and evidence location in Drive. Record the test date, run ID, hardware, software versions, workload and units. Identify simulated results and physical measurements explicitly.
