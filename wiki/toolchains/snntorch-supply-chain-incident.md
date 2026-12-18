# snnTorch supply-chain incident (GitHub issue #507, December 2026)

The snnTorch maintainers report malicious installation code in the GitHub repository (jeshraghian/snntorch): six known malicious commits, timestamped from 29 November 2026, removed on 9 December 2026. The inspected PyPI snntorch 1.0.0 wheel and source archive are stated to be clean. The access mechanism, the extent of exposure and the actual push times are still under investigation. The notice comes from the maintainers' own issue tracker; no independent analysis is captured.

## What happened

All of this is the maintainers' account (issue #507), not independently verified.
- **Initial notice:** malicious installation code in commits c9462b9, 27442db, 4697812 and 32f8cc4, dated 30 November 2026.
- **Update, 9 December:** a separate malicious branch, `main`, with commits bc326db and 63fbf5f. Six known malicious commits in total, with commit timestamps beginning 29 November at 23:02 UTC. Actual push times remain under investigation.
- The malicious code is described as a "GitHub installer": it matters when installing or building the affected GitHub revisions on Windows. The notice refers to a "malgitapp" installation but does not say what the payload does.

## Dates

| When | Event |
|---|---|
| 29 Nov 2026, 23:02 UTC | Earliest commit timestamp among the six known malicious commits |
| 30 Nov 2026 | Commit date of c9462b9, 27442db, 4697812, 32f8cc4 |
| 9 Dec 2026, 14:07 UTC | Removal via PR #506; repaired commit 8f13e3f |
| 9 Dec 2026, 14:54 UTC | Deletion of malicious branch `main` verified |

Commit timestamps are not push times; the latter are unknown.

## Affected versus unaffected

- **Affected:** GitHub revisions containing the malicious commits. Attempted installs or builds on Windows count, including installs that failed.
- **Unaffected (claimed):** the inspected PyPI snntorch 1.0.0 wheel and source archive contain neither the installer nor the payload. The capture does not name who inspected them or how, and names no other versions.
- **Repaired state:** the legitimate `master` branch is restored. Commit 8f13e3f has tracked files that exactly match the pre-incident revision 74cc79b.
- **Not repaired:** older affected commits and outside copies may remain accessible. The repair does not clean machines already exposed.

## What the maintainers did and advise

- Removed the code through PR #506 and restored `master`.
- Deleted the malicious `main` branch and verified the deletion.
- Advice for anyone who attempted to install or build affected GitHub revisions on Windows: treat the machine as potentially compromised. Disconnect it from networks and contact your IT/security team. Uninstalling the package, or finding no malgitapp installation, does not establish safety. Change potentially exposed credentials from a trusted device.

## What remains open

- How the attacker gained write access to the repository.
- The extent of exposure (no victim or download counts are given).
- Actual push times.
- The payload's behaviour and any indicators of compromise: none in the capture.
- Whether a GitHub security advisory will be published. One commenter (ixfd64, 9 December) suggested filing one at the repository's security advisories page. No maintainer reply is captured.
- Updates: the maintainers say they will update the notice.

## What is missing from the capture

The capture is short. It has no maintainer comments after the issue body, no payload description, no advisory or CVE id, no affected-version list beyond the PyPI 1.0.0 statement, and no statement about Linux or macOS beyond the Windows scope. The page may be out of date relative to the live issue.

## (synthesis)

- A clean PyPI release with a compromised GitHub default or alternate branch separates two install paths. Anyone pinned to a released PyPI version, as opposed to installing from a GitHub revision, is on the path the maintainers say was inspected. Nothing in the source shows which path wiki-related users take.
- snnTorch is a widely used surrogate-gradient training library, and the NeuroBench harness is stated to be extensible to it ([[../benchmarks/neurobench]]). Toolchain trust is therefore a viability factor alongside the toolchain-maturity blocker in the wiki's goals, but this is inference: the source records no downstream impact.
- For this wiki, repositories installed from a GitHub revision between 29 November and 9 December 2026 deserve checking. The incident concerns the toolchain, not the training method ([[../snn/snn-training-surrogate-gradients]]), so it has no bearing on any result already recorded.

## Source

- raw/research/weekly-2026-12-17/02-snntorch-supply-chain-incident.md ("Security incident: malicious GitHub installer removed on 9 December 2026 · Issue #507 · jeshraghian/snntorch", captured 2026-12-17). URL: https://github.com/jeshraghian/snntorch/issues/507

## Related

- [[../benchmarks/neurobench]] — benchmark harness extensible to snnTorch
- [[../snn/snn-training-surrogate-gradients]] — the training method snnTorch is typically used for
- [[../weekly-briefs/2026-12-17]] — brought in by the 2026-12-17 weekly sweep
