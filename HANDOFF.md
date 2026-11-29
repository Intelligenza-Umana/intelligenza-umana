# Handoff — 2026-11-28
## Current state
Foundation v0.3.0: open-source engineering lab, applied research and technical community. The organization hosts independent repositories; project discovery uses the live GitHub catalog. The founder maintains the Foundation; no additional maintainer permissions independently confirmed. Discord and Sentinel are reported operational by the founder; membership and role procedures are documented, with end-to-end verification pending. Historical deployment and product observations below are not current status evidence.
## Decisions
GitHub sole source; independent repositories; security, data integrity, backend, algorithms and reliable AI; human review and reproducible checks. Editorial strategy retired (16 files removed); history in Git. English is canonical for active documentation, code comments, commits, issues and PRs; Italian manifesto retained. Historical sessions may remain Italian.
## Open-source readiness
Engineering standard, CONTRIBUTING, SECURITY, RFC and GitHub issue/PR templates created. The founder reports creating intelligenzaumana.lab@gmail.com for general contact and private vulnerability reports. The founder confirmed receipt of a test message on 2026-11-26; reply delivery and each project's reporting channel still need verification. No SLA.
## Product audit
- Learning Ledger: README, MIT LICENSE, marketplace and plugin 1.0.0 manifests, CONTRIBUTING and Python 3.11–3.13 CI workflow verified. Seven skills declared; deterministic local ledger. At 0c733aa: 45 tests pass locally on Python 3.12; main CI passed. Latest GitHub release v0.2.2; manifest declares 1.0.0. Installation and compatibility unverified.
- Spring Security Advisor: README, MIT LICENSE, marketplace and plugin 1.0.0 manifests, Python 3.11–3.13 CI workflow verified. README declares 23 rules and 31 contextual checks; standalone scanner. CONTRIBUTING added in 9415bb7. At ea7ed69 and after the documentation update: 124 tests pass locally on Python 3.12; previous main CI passed. Latest GitHub release v0.2.0; manifest declares 1.0.0. Coverage, false positives and installation remain unverified.
- Project Lifecycle Skill: README, SKILL and Claude/Codex integrations read. README reports v0.3.0 and a Python installer; MIT licensed. Native host workflows remain unverified.
- Model Router: early model-routing skill for coding agents, MIT licensed; native discovery, delegation and model selection are unverified. No GitHub release was found on 2026-11-26.
## Next steps
1. Verify mailbox reply delivery and ongoing monitoring; check reporting channels in each project.
2. The founder created the GitHub organization. The public `.github` repository and organization profile are live. Codex connector write access to `.github` was verified by commit 67cf03a. Canonical URLs have been aligned; verify CI and deployment results after the updates.
3. Verify Project Lifecycle packaging, native installation and integration tests.
4. Consolidate tools: reconcile manifest 1.0.0 with GitHub releases v0.2.2 (Learning Ledger) and v0.2.0 (Spring Security Advisor), verify installation and release policy, and verify each project security reporting channel.
5. Shared marketplace exists at https://github.com/Intelligenza-Umana/iu-marketplace and lists four plugins; verify live installation.
6. Align website and portfolio; research flagship problem with evidence and RFC.
## Verification limits
Foundation tree enumerated at 765c1de: 54 files, including 46 Markdown files; checked Markdown relative link paths exist. The 2026-11-26 check covered relative link paths, not anchors; subsequent website deployments reached READY. The project registry now records the foundation repository as public; the foundation now carries an MIT license. Project Lifecycle tests and installs, product installation compatibility remains unverified. Both production deployments reached READY; the founder reports the website worked on a small screen on 2026-11-26 before the fourth project was added; independent testing of the updated layout was not performed. The organization profile is published and Codex write access to `.github` is verified; the marketplace exists and lists four plugins. Method name and slogan provisional. No artificial deadlines.

## Project identity
Official project READMEs use the label “An Intelligenza Umana project” and link to the foundation and canonical project registry. The label is descriptive and not a cryptographic signature. Publicly verifiable release signing or provenance remains to be researched and designed; no key or signing workflow has been created.

On 2026-11-26 the canonical repository URLs for the then-registered products were verified with the `iu-` prefix; earlier names redirect. The founder reported the website works on a small screen.

## Organization alignment — 2026-11-27
Canonical project links now point to Intelligenza-Umana. The website repository is public; the marketplace is registered. Founder reports that the first additional community member has joined; membership and maintainer permissions have not been independently checked. Previous test and deployment results are historical evidence, not verification of current HEAD. Current CI, production deployment and live plugin installation require fresh checks.

## Discord community invitation — 2026-11-27

The official server invite is https://discord.gg/Zt85ZYEXAA. It is linked from the foundation README, community README, organization profile, website, portfolio and Discord bot repository README. The official Discord symbol is used unmodified on the website and portfolio; source attribution is recorded in those repositories.

## 2026-11-27 — Membership requests (proposed change)
Added an optional public membership request template and a private email alternative; no automatic admission, no mandatory membership and no changes to access permissions. Owners may also invite contributors directly. Website CTA is prepared separately. Verify the form after merge; no invitation sent by this change. Existing open documentation PRs may require reconciliation of this handoff.

## 2026-11-27 — Future ideas
Created a non-binding ideas register with an index and reusable template, linked from the foundation README, roadmap, documentation map and sources of truth. IU-IDEA-001 records deferred membership invitation automation, approval safeguards, alternatives and revisit criteria. Manual invitations remain the current process. No executable workflow, credentials, permissions or invitation behavior changed. Documentation-only change; no runtime tests apply. Existing open PRs may require documentation reconciliation.

## 2026-11-28 — Contributor discovery (proposed)
Added organization-wide public beginner issue links to the foundation README, contribution guide and onboarding. The organization profile already has contribution discovery links. Website draft PR #17 proposes a live issue list; build and browser verification remain pending. External directory submissions are not confirmed; GoodFirstIssue.org requires GitHub sign-in. No membership, access, release or deployment changes.

## 2026-11-28 — Membership request: optional Discord user ID
Added an optional "Discord user ID (optional)" section to the public membership request template. It is numeric only, asks not to include personal data, and points to the private email when the applicant prefers not to publish the ID. The membership process is unchanged: no automatic admission, no mandatory membership, no access changes. The website links this template unchanged and needs no edit. Manual Discord Member assignment happens only after identity and organization membership are verified. Verification: template diff inspected; the form itself was not rendered on GitHub in this session. Next step: verify the rendered form after merge.

## 2026-11-28 — Foundation 0.3.0

The owner approved the Community & Governance milestone. README, changelog and governance versioning policy updated. Previous community alignment changes were merged; outdated conflicting PRs were closed as superseded and the incompatible Model Router rename remains a draft. No runtime, license, permission or deployment changes are part of this version bump. Foundation documentation release is distinct from a GitHub Release/tag; publication must be independently confirmed. Next: validate the contribution and membership procedures in practice, maintain project-local evidence and avoid premature platform automation.

## 2026-11-29 — Flagship product portfolio (proposal)
Recorded IU-IDEA-003 in [Future ideas](ideas/flagship-product-portfolio.md): product concepts and alternative names, category/branding proposal, human-reviewed processing model, documentation-first community contributions and promotion criteria. This is non-binding; existing roadmap, governance, registry, naming, licenses and repositories remain unchanged. No product creation, issue creation, implementation or release authorized by this capture. Next: founder reviews the catalog and selects candidates for separate RFCs if desired. Documentation-only; no runtime tests apply. Other open documentation PRs may require handoff reconciliation.

## 2026-11-29 — Product initialization (follow-up)
Supersedes the earlier capture-only status for SIGNAL and AEGIS. Founder created public repositories with `iu-products` topic; both initial READMEs and Apache-2.0 licenses verified. Documentation bootstrap proposals opened: https://github.com/Intelligenza-Umana/iu-signal/pull/1 and https://github.com/Intelligenza-Umana/iu-aegis/pull/1. Each contains product scope, open decisions, contribution/security policies, roadmap, verification and templates; no application code or runtime tests. Branch diffs and key files checked; license blobs preserved. PRs remain open. Website category PR #28 is merged; production deployment not verified. Updated ecosystem, registry, roadmap and portfolio proposal; remaining product ideas are uncommitted. Next: review PRs, then founder-led SIGNAL requirements. No new issues, policy changes, deployment or release.
