# Repository setup handoff

- Updated 2026-12-07 (America/Toronto). Status is ready for review on `codex/pid-repo-organization`, based on `4a278608206e133d7840b6d232c755e4c074f00c`.
- Start with the [Master Project Context](https://docs.google.com/document/d/1sKSFNdkv6ML3uYT4xvlNU8jPvf2alOhDe4VxeAmqlUY/edit) and [Knowledge Index](https://docs.google.com/document/d/1zEzuPHbhsW_YGkY-W79XmLs2gYmwEDOajOTWmWgWRag/edit). Both opened during the audit. The Engineering Decision Log returned HTTP 404 via the connected account.
- The audited GitHub baseline contained only a README. The approved setup adds shared agent instructions, a handoff guide and ignore rules. No implementation, vendor checkout, report files or runtime evidence were imported.
- A [Drive technical archive](https://drive.google.com/drive/folders/1soeTLDUPOUAdRC0JLbucGIbVIg0eQZ4S) contains an exo checkout and a separate Windows preview. The preview launcher expects its sibling directory to be named `exo`. The archived shallow reference resolves to [upstream exo commit bc412e2](https://github.com/exo-explore/exo/commit/bc412e2230f395e652c23426a5eb88dfa515769b). Working-tree differences remain unverified.
- Verification covers the staged documentation, relative references, Claude import and Git ignore behaviour. The baseline contains no project build or test entry point.
- Next step is team review of the collaboration branch. Before importing implementation, obtain the relevant original checkout and compare tracked files, local changes and toolchain inputs. Record any import proposal as a separate task.
