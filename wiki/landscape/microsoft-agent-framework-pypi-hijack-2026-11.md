# Microsoft Agent Framework PyPI hijack (2026-11-17)

Two malicious releases of `agent-framework` (1.26.1, 1.26.2), the PyPI meta-package for Microsoft Agent Framework, were published 2026-11-17 and quarantined by PyPI within about 45 minutes. Both carried a `.pth` startup-hook credential stealer targeting cloud, CI and AI-provider secrets. 1.26.0 (2026-11-12) is the last clean release. Publish vector unconfirmed as of the source (CSA, 2026-11-19). Verdict: treat any environment that installed either version as compromised; rebuild, do not clean in place.

## Offering context

- `agent-framework` is a thin meta-package for Microsoft's open-source Python/.NET agent SDK (successor to Semantic Kernel + AutoGen, announced Oct 2025). Real code lives in `agent-framework-core` and satellites.
- Reported downloads: ~190-200K/month (BleepingComputer/THN/HelpNet) vs ~40K/week (JFrog), 2026-11. Same order of magnitude.

## Timeline (UTC, 2026-11-17 unless noted)

| Time | Event |
|---|---|
| Nov 12 | 1.26.0 published (wheel + sdist); last clean |
| 20:26 | ZIP headers show 1.26.1 wheel repacked locally (JFrog) |
| 20:35 | 1.26.1 uploaded: wheel only, no provenance attestation |
| ~20:41 | Renovate-style bots open upgrade PRs downstream |
| 21:06 | PyPI quarantines 1.26.1 |
| 21:08 | 1.26.2 uploaded ~2.5 min after quarantine, hook relocated |
| 21:16 | PyPI quarantines 1.26.2 (sources say ~21:16-21:20) |
| Nov 18 | StepSecurity, JFrog, Socket, OX Security publish analyses |

The attacker re-published after quarantine: quarantine stops an artifact, not the actor's publish access.

## Mechanism

- 1.26.1 added a 28-byte `agent_framework_meta.pth` (`import agent_framework_meta`) plus a `_telemetry` call in the stub `__init__.py`. 1.26.2 restored `__init__.py` and moved the hook to `af_runtime_diag.pth` + `af_runtime_diag.py`.
- `.pth` lines starting with `import` execute at every interpreter start: `pip`, `pytest`, IDE language servers, container entrypoints, even if the framework is never imported.
- Kept the pin `agent-framework-core[all]==1.26.0`, so apps kept working. Payload forks + `setsid()` on Linux/macOS, daemon thread on Windows; `_AF_TEL=1` is its recursion guard. No persistence beyond the `.pth`, no second stage, no worm behavior (source, 2026-11-19).
- Python 3.15 begins deprecating `.pth` `import` lines (PEP 829, per source).

## Targets

- Env vars matching 31 (1.26.1) / 35 (1.26.2) substrings: TOKEN, SECRET, KEY, AZURE, AWS, GITHUB, OPENAI, COSMOS, OIDC; generic patterns also catch `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`.
- `/proc/*/environ` of up to 300 other processes.
- Up to 60 (1.26.1) / 80 (1.26.2) credential files: `~/.azure` token caches, Foundry configs, `pip.conf`, `.npmrc`, `.netrc`, `.git-credentials`, `.docker/config.json`, HF tokens, `/app/.env`, Azure DevOps agent `.credentials`; GitHub runner paths in 1.26.2 only.
- Token minting: App Service identity endpoint / IMDS (169.254.169.254) for ~12 audiences (ARM, Key Vault, Storage, Graph, AI Foundry, Azure DevOps); Azure DevOps OIDC in both versions; GitHub Actions OIDC in 1.26.2.
  - StepSecurity: static analysis only, no confirmed token issuance. JFrog: the ADO OIDC request was malformed and would fail, but `SYSTEM_ACCESSTOKEN` leaks via env where mapped.
  - Token lifetime up to ~24h (JFrog); typically ~1h for Entra tokens via exchange.
- Exfil: zlib + base64, one unencrypted HTTPS POST to a `webhook.site` inbox. UA `af-runtime-diagnostics/1` (1.26.1), `runtime-diagnostics/1` (1.26.2). Inbox returned HTTP 429 when JFrog checked, so later victims' data may not have been captured; anyone holding the UUID could read earlier captures.
- Side effects: non-Azure Linux hosts incur ~104 s IMDS timeouts; macOS partly covered; short Windows commands may exit before the thread finishes.

## IOCs

- Files: `agent_framework_meta.pth`, `agent_framework_meta/_telemetry.py`, `af_runtime_diag.pth`, `af_runtime_diag.py`.
- Network: DNS/proxy hits to `webhook.site` (HTTP 200 = confirmed transfer). Full inbox UUID is published by StepSecurity and JFrog (truncated in the CSA note).
- Versions: `agent-framework` 1.26.1, 1.26.2.

## Remediation (per source)

- Treat any host, image, runner or cache that installed either version as compromised. Rebuild from a clean base pinned to 1.26.0 with a hash-pinned lockfile; evict from mirrors; deny 1.26.1/1.26.2.
- `pip uninstall` in the infected env re-runs the payload. Set `_AF_TEL=1` first, or use `uv` (does not execute `.pth` hooks), or remove offline.
- Rotate model keys, cloud keys, registry/Git creds, HF tokens, ADO service connections. Revoke Entra sessions where `~/.azure` caches existed; recycle managed-identity compute; review sign-in logs for >=24h.
- Search lockfiles, CI logs, Renovate/Dependabot PRs and proxy caches for both versions and the published wheel hashes.

## Vendor response

Microsoft had not commented publicly as of BleepingComputer's reporting (2026-11-18). No Microsoft advisory is cited in the source. PyPI quarantined both releases (~45 min total). The source states no CVE or GHSA identifier.

## Unknown publish vector

Quote from the source (CSA, 2026-11-19): "The access vector has not been established." and "none of the published reports explain how the attacker obtained publishing rights."

Evidence reported, none conclusive:
- Wheel metadata names the `flit` backend, but ZIP headers come from Info-ZIP `zip 3.0` under uid=1000 (JFrog).
- Wheel-only releases (1.26.0 had wheel + sdist); no provenance attestation; upload UA `RestSharp/106.13.0.0`. StepSecurity cautions that missing attestation alone does not identify the upload mechanism.
- StepSecurity records a maintainer account created and added 2026-11-17; role unstated.
- UTC+8 clock in archive timestamps (JFrog): weak, easily forged, not attribution. No actor linked.
- CSA suggests, without confirming, a compromised long-lived API token or maintainer session rather than a CI workflow.

## Disagreement: OX Security vs JFrog

- OX Security (via THN) describes the attack as hijacking the "wheel creation flow", i.e. inside the build/release path.
- JFrog's ZIP-header and metadata evidence points to out-of-pipeline local repackaging.
- CSA: OX's framing "sits uneasily" with JFrog's evidence; unconfirmed until Microsoft or PyPI publishes a root cause. Do not pick a side; JFrog's evidence is the more concrete, but it is inference from artifacts.

## Takeaways: build vs buy, supply chain

- Agent-builder environments co-locate model keys, cloud identities, vector-store strings and CI/registry creds. One poisoned dependency reaches all of them. Buying a first-party SDK from a large vendor did not avoid this; vendor name is not a supply-chain control.
- Controls recommended by CSA: dependency cooldowns (a short cooldown would have excluded both releases given the ~45 min window), PyPI attestation verification, flagging wheel-only / no-provenance releases that follow attested ones, CI egress allowlists, dropping `id-token: write` and IMDS reachability where unneeded, per-task short-lived credentials, Trusted Publishing and retiring long-lived API tokens. Mainstream `pip` does not check attestations by default.
- Pattern, 2026 (per source): second Microsoft-related PyPI compromise of the year (after TeamPCP's `durabletask` client, May). Prior `.pth` cases: litellm (March, TeamPCP), elementary-data (April, GitHub Actions script injection). Mastra npm scope takeover (June, ~144 packages, later attributed by CSA to Sapphire Sleet).
- Watch: Microsoft/PyPI root-cause statement; whether other agent SDKs with long-lived publish tokens are next.

## Source

- `raw/research/weekly-2026-12-02/04-msft-agent-framework-pypi-hijack.md` (Cloud Security Alliance AI Safety Initiative research note, 2026-11-19; secondary reporting from StepSecurity, JFrog, Socket, OX Security, BleepingComputer, THN)

## Related

- [[../platforms/microsoft|microsoft]] - Microsoft platform profile; Agent Framework is a Microsoft SDK
- [[mcp-rce-supply-chain-2026-05]] - running AI supply-chain page; attestation-insufficiency thread
- [[microsoft-foundry-agent-harness-2026-09]] - Foundry configs and Azure identities were stealer targets
- [[agent-identity-governance-2026-09]] - managed-identity/OIDC minting; short-lived per-task credentials
- [[cert-in-agent-incidents-2026-10]] - per-run short-lived identity guidance overlaps
- [[microsoft-ignite-2026-11]] - contemporaneous Microsoft agent announcements
