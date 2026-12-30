# Project Collaboration and Delivery Workflow

**Document ID:** PROJECT-WORKFLOW-001
**Document Title:** Project Collaboration and Delivery Workflow
**Revision:** 1.0
**Status:** Draft / Controlled Baseline
**Owner:** Vincent Ohola
**Effective Date:** 2026-12-30

**Document type:** Project engineering standard
**Applies to:** Repositories maintained with the project owner and ChatGPT assistance
**Maintenance note:** Living reference; tailor each project to its own risk and deployment model
**Final approver:** Repository owner

This document is the starting point for new projects and changes to existing projects. It records the working method established across the Pi-hole, website, Termix, monitoring and homelab projects. It is intentionally practical: the repository and its current operational documentation remain the source of truth for project-specific facts.

## 1. Roles and decision ownership

### Project owner

The project owner:

- defines the goal, priorities, budget/resource limits and acceptable risk;
- owns the repositories, infrastructure, credentials and production environments;
- reviews pull requests and makes the final merge decision;
- explicitly approves production deployments, destructive actions, migrations and recovery rehearsals;
- runs production commands when no authorized remote execution connection is available, and supplies the resulting output for verification.

### AI engineering assistant — ChatGPT (OpenAI)

The assistant supports:

- requirements clarification, project planning and architecture;
- repository discovery and implementation planning;
- code changes, scripts, tests and failure-injection design;
- troubleshooting, command-by-command diagnostics and log analysis;
- pull-request descriptions, review checklists and documentation;
- verification against the connected GitHub repositories and evidence supplied from live systems.

AI assistance is not a substitute for owner review or acceptance. ChatGPT is not a human GitHub collaborator account and must not be represented as one. Documentation may acknowledge AI assistance, but must preserve the authorship, licenses and notices of upstream projects and third-party contributors.

## 2. Working principles

1. **Protect working systems first.** Understand the existing environment before changing it. Adopt existing services in place where that is the requirement; do not reinstall, rebuild or replace a working service as a shortcut.
2. **One project, one agreed scope.** Record goals, non-goals, assumptions, acceptance criteria and deferred work. Do not silently expand scope.
3. **Git is the change record.** Use a feature branch and pull request for repository changes. Do not push routine work directly to `main`.
4. **Green CI is necessary, not sufficient.** Review the actual diff, test coverage, risks and deployment effects. A green run does not authorize a merge or production change.
5. **The owner merges.** Never auto-merge or claim a PR is accepted. The owner performs the final review and merges.
6. **Verify the exact revision.** After merge, identify the merge commit and require successful main-branch CI for that exact commit before deployment when the project has a CI-gated release process.
7. **Back up before risky changes.** Prove the backup is usable and stored where expected; record what it contains and excludes. Do not confuse code rollback with data or configuration restore.
8. **Test failures, not only success.** Add failure injection for gates, backups, installation, health checks and recovery where applicable.
9. **Document observed behavior.** Record real commit IDs, CI runs, backups and test results. Clearly label anything not yet rehearsed.
10. **No surprise production changes.** Do not create/delete LXCs, change networking, expose services publicly, alter DNS, change credentials, install persistent agents or run destructive commands unless the project scope and owner approval explicitly allow it.

## 3. Start a new project

### 3.1 Establish the brief

Before implementation, produce a short project brief containing:

- problem to solve and intended users;
- desired result and measurable acceptance criteria;
- existing systems, versions, network boundaries and dependencies;
- target environment (host, LXC, VM, container, cloud service or local workstation);
- security, privacy and availability requirements;
- resource, cost and maintenance constraints;
- explicit non-goals and deferred phases;
- backup, recovery and rollback expectations.

Ask only for information that materially affects a safe design. Use known project context and do not ask the owner to repeat facts already established.

### 3.2 Discover before designing

Inspect the actual repository, current branch, recent commits, existing documentation, tests, deployment scripts and runtime state available to the session. For an existing deployment, establish its identity and baseline before proposing changes.

Separate:

- verified facts;
- assumptions that need confirmation;
- proposed design decisions;
- items explicitly deferred.

Do not infer live state from a README if fresher command output or deployment evidence is available.

### 3.3 Define architecture and boundaries

Agree on a small, understandable architecture. Define component responsibilities, data flow, network listeners, service accounts, secrets, persistent state, logs, ports and dependencies. Identify what runs on the Proxmox host versus inside a guest.

Prefer native, lightweight tooling where practical. Do not add monitoring agents, dashboards, databases, timers or other persistent services without a demonstrated need and owner approval.

### 3.4 Create the repository foundation

A typical repository should have:

- a useful README with scope, prerequisites, commands, current status and roadmap;
- a clear source/configuration layout;
- a Makefile or equivalent operator command interface where it simplifies repeatable work;
- safe example configuration and a strict `.gitignore`;
- scripts with explicit preconditions, error handling and idempotency;
- tests for core behavior and failure paths;
- GitHub Actions CI for pull requests and main-branch pushes;
- operational, deployment, security and recovery documentation appropriate to the project.

Keep credentials, PATs, private keys, OAuth files, live `.env` files, database dumps and sensitive backup archives outside Git. Track required configuration through examples and documented setup steps, never by committing secrets.

## 4. Implement in small, reviewable changes

For each change:

1. Confirm the current repository, base branch and current implementation.
2. State the intended behavior and acceptance criteria.
3. Create a descriptive feature or fix branch from the verified current `main`.
4. Make a focused change; avoid unrelated refactoring.
5. Add or update tests, including negative/failure cases where risk warrants.
6. Update relevant README, runbooks, examples and operator help.
7. Run available local checks, inspect the diff and remove generated files/secrets.
8. Open a pull request with a clear summary, evidence, risks and a tailored review checklist.

Use the simplest implementation that satisfies the requirements. Prefer explicit commands over hidden automation. Any timer, auto-deploy, auto-provision, self-healing or public-access behavior must be deliberate and documented.

## 5. Testing strategy

Choose test layers according to the project:

| Test layer | Purpose |
| --- | --- |
| Static checks | Syntax, formatting, lint, types, policy and unsafe-pattern checks |
| Unit tests | Pure functions and individual components |
| Integration tests | Component interaction with controlled dependencies |
| Smoke tests | Minimum critical functionality of the running service |
| End-to-end tests | Important user/operator workflows across components |
| Failure injection | Confirm safe stopping, rollback and error reporting |
| Live acceptance | Verify the approved behavior in the actual target environment |

CI should be deterministic and safe. Use temporary directories, disposable repositories, fixtures and mocked external commands for orchestration tests. Do not let ordinary CI alter production DNS, data, cloud drives, LXC state or external services.

For production-facing scripts, test the critical branches: failed CI, wrong commit, unhealthy preflight, failed or missing backup, install failure, post-change health failure, rollback failure and interrupted operation as appropriate.

A test name is not proof of coverage. Inspect what it executes, what it mocks and what it deliberately does not test. Clearly document the boundary between simulated tests and live rehearsals.

## 6. Pull request standard

### 6.1 Every PR description includes

- **Summary:** what changed and why.
- **Scope:** files/components affected and important non-goals.
- **Implementation notes:** key behavior, dependencies and compatibility impacts.
- **Validation:** exact tests/commands run and their results.
- **Risk and recovery:** production impact, backup, migration and rollback approach.
- **Deployment:** whether deployment is required, where it runs and which manual actions are required.
- **Documentation:** updated guides and known limitations.
- **Review checklist:** tailored tick boxes for the owner.

### 6.2 Standard owner review checklist

The repository's `.github/PULL_REQUEST_TEMPLATE.md` (or existing project-specific equivalent) should insert this checklist automatically. For repositories without a template, paste it into the PR description. Tailor it to the change. Mark genuinely inapplicable items as N/A with a short reason; do not remove a relevant check merely to make the list shorter.

- [ ] **Scope:** The diff matches the PR purpose; no unrelated changes or hidden scope expansion.
- [ ] **Implementation:** The code/configuration has been inspected and matches the intended behavior.
- [ ] **Tests:** Relevant static, unit, integration, smoke and failure-path tests are present and passing.
- [ ] **Security:** No secrets committed; permissions, authentication, network exposure and input validation are appropriate.
- [ ] **Compatibility:** Existing settings, data, service identities and supported environments are preserved or deliberately migrated.
- [ ] **Recovery:** Backup, rollback and restore implications are understood and documented.
- [ ] **Documentation:** README, operator runbooks, examples and command help reflect the actual behavior.
- [ ] **CI:** All required PR checks are green for the current PR head commit.
- [ ] **Deployment impact:** Target, prerequisites, manual actions, downtime risk and post-deployment checks are clear.
- [ ] **Owner approval:** Questions are resolved and the repository owner explicitly approves the merge.

Use project-specific checkboxes as well—for example DNS resolution, HTTPS, authentication, data migration, firewall policy, dashboards or hardware acceptance.

### 6.3 PR lifecycle

1. Open the PR; do not merge it immediately just because it is small.
2. Wait for CI and inspect the actual run and commit SHA.
3. Review the diff and checklist; request targeted corrections when needed.
4. Push fixes to the same PR and wait for CI to pass again on the updated head.
5. The owner reviews and merges. The assistant never merges on the owner's behalf unless the owner explicitly changes this rule for a specific project.
6. Verify that GitHub reports the PR as merged and capture the actual merge commit SHA.

## 7. Post-merge and deployment

For projects with a production release:

1. Verify the merged commit on `main`.
2. Verify successful main-branch push CI for that exact merge commit. Do not substitute a green PR test-merge SHA or a run for a different commit.
3. Confirm the production target and current health.
4. Create a pre-change backup and verify its integrity and required remote copy.
5. Run the documented deployment/update command against the explicitly approved target.
6. Verify installation/release activation and run the post-deployment smoke tests.
7. Check dependent services, listeners, logs, scheduled jobs and remote integrations as appropriate.
8. Confirm the running revision/version and preserve the previous known-good recovery point.
9. Stop and investigate if a gate fails. Do not work around a safety gate by manually pulling, skipping backups or deploying an unmerged branch.

The exact sequence is project-specific. Some projects stage immutable releases; others fast-forward a checkout. Follow that repository's tested operator runbook rather than forcing one generic deployment implementation onto every project.

### Smoke-test meaning

A smoke test should test the critical service behavior, not just whether a process exists. Examples include:

- HTTP response and expected route/content;
- TLS certificate and reverse-proxy readiness;
- authenticated health or API response where safe;
- database connectivity and a read-only query;
- DNS resolution through the intended resolver path;
- background worker or required integration status.

Separate read-only health checks from tests that mutate state. State what a smoke test does not verify (for example DHCP lease issuance, failover, all client networks, full payment flow or external provider settlement).

## 8. Backup, rollback and restore

Use precise terminology:

- **Application/project rollback:** returns code or release pointer to a previous known-good revision.
- **Configuration restore:** restores service configuration from an archive.
- **Data restore:** restores a database, uploads or other persistent application data.
- **Package rollback:** downgrades installed binaries, which may not be supported or safe.

A Git reset does not restore a database. A Teleporter/configuration restore does not automatically downgrade Pi-hole binaries. A VM/LXC backup is not the same as an application configuration export.

Before a risky change, record the backup location, timestamp, target identity, manifest/checksum, retention behavior and verified remote copy. Preserve the last known-good recovery point. Do not prune it before the new release is accepted.

Test restore procedures in a disposable target where possible. If a full production restore or destructive recovery rehearsal has not occurred, say so explicitly and obtain approval before attempting it.

## 9. Production operating discipline

The default interaction style for operational troubleshooting is:

- one actionable command or step at a time;
- wait for the actual output before selecting the next command;
- do not repeat completed checks or ask for known information again;
- keep explanations focused on the immediate decision;
- prefer a maintained script or runbook over a long ad-hoc command sequence;
- never claim that a command was run on the owner's infrastructure unless a connected execution tool actually ran it and returned evidence.

The owner normally executes commands on Proxmox, LXCs and other production systems. The assistant interprets the output and prepares the next safe action. Never ask the owner to paste passwords, PATs, private keys, OAuth configuration, or full secret-bearing environment files.

Do not promise background work or a later result. Complete available work in the current session and be explicit about blockers or required owner actions.

## 10. Documentation and phase closeout

Keep documentation proportional and authoritative:

- **README:** purpose, scope, setup path, common commands, current status and roadmap.
- **Architecture/design document:** component boundaries, data flow and important decisions.
- **Operations runbook:** deployment, health, backups, rollback, restore and troubleshooting.
- **Security document:** threat model, access boundaries, secrets and exposure.
- **Project workflow:** this shared lifecycle and review standard.

At the end of a phase, record:

- accepted deliverables and exact repository/deployed revisions;
- PRs and relevant successful CI run IDs;
- live test commands and observed results;
- backup and recovery evidence;
- versions/configuration that were intentionally left unchanged;
- known gaps, untested paths and deferred scope;
- the next phase's entry criteria.

A phase can be declared complete when its agreed acceptance criteria are met and remaining limitations are explicitly recorded. It does not mean every future roadmap feature or optional recovery rehearsal is complete.

## 11. Existing projects and returning to a project

When changing an existing project:

1. Identify the repository and verify access to its current default branch.
2. Read this workflow and the project's README, architecture and operations documents.
3. Inspect recent commits, open PRs, current implementation and relevant tests.
4. Reconfirm the live deployed revision from actual evidence before planning a production change.
5. Reuse established project constraints and avoid reintroducing rejected approaches.
6. Create a focused PR and follow the same review/CI/merge/deployment lifecycle.

The Git repository is the durable source for project code and decisions. Chat memory can help carry preferences and recent context, but it is not a guaranteed, complete archive of every project. The GitHub connection only exposes repositories for which the current connection has permission; access can change or require reconnection. Never assume access to an unlisted or newly created private repository.

For the 2026-12-30 audit, the connected GitHub account could access these ten owner repositories:

- `aficionado-of-technology/aficionado-of-technology` — GitHub profile repository.
- `aficionado-of-technology/chaoscalmer.home` — personal website and hosting automation.
- `aficionado-of-technology/chelsea-patrova-website` — website and deployment project.
- `aficionado-of-technology/home-wisp-project` — current self-hosted WISP application/MVP.
- `aficionado-of-technology/home-wifi-project-grok` — WISP design, network configuration and legacy engineering reference.
- `aficionado-of-technology/homelab-backup-assurance` — cross-system backup assurance and metadata ingestion.
- `aficionado-of-technology/homelab-monitoring` — Prometheus/Grafana/Alertmanager and optional network telemetry.
- `aficionado-of-technology/oraimo-power-monitor` — smart-plug power monitoring.
- `aficionado-of-technology/pi-hole-servers` — Git-managed Pi-hole and DNS server operations.
- `aficionado-of-technology/termix-own` — Termix application and deployment/operations tooling.

This is a point-in-time access inventory, not a permanent guarantee. Reconfirm access when a project is resumed and add newly created repositories to the inventory through a reviewed documentation PR.

## 12. Project collaboration attribution

Where a project README has a Collaboration or Credits section, use a clear and modest attribution such as:

 > **Project owner and final approver:** Vincent Ohola.
 > **AI engineering assistance:** ChatGPT (OpenAI) supported planning, architecture discussions, implementation assistance, troubleshooting, test design, review and documentation. All changes remain subject to project-owner review and approval.
> **Ownership and third-party rights:** Repository ownership, merge decisions, production operations and acceptance remain with the project owner. Upstream authors, maintainers and third-party contributors retain their original attribution and license terms.

This records AI assistance honestly without implying that ChatGPT is a GitHub user, legal co-owner, human contributor or replacement for the project's upstream authors.

## 13. Required workflow document in every repository

Every owner-maintained repository must carry a complete local copy of this standard at `docs/PROJECT_WORKFLOW.md`, including repositories that primarily hold documentation, designs or profile content. This is a required project bootstrap document, not an optional README link.

The Pi-hole Servers copy is the canonical source for the shared standard. When the standard changes:

1. Propose and review the change in the canonical repository through a feature branch and PR.
2. After the canonical change is accepted, synchronize the complete file to every other accessible owner repository through separate, focused PRs.
3. Require the relevant CI checks to pass on each PR head; do not bypass a repository's normal quality gates.
4. The repository owner reviews and merges each PR. Do not merge or deploy on the owner's behalf.
5. Verify that every accessible repository contains the synchronized document and record any repository that could not be updated.

Do not replace or flatten repository-specific documentation to make the shared copies match. Keep actual commands, host/container identities, network details, ports, service units, backup/restore instructions, configuration ownership and known limitations in the relevant README, architecture document and operations runbook. The shared workflow defines how changes are made; project runbooks define what is true for that project.

When starting a new repository, create `docs/PROJECT_WORKFLOW.md` from the canonical copy in the same bootstrap PR that establishes the README, project scope, development/test instructions and applicable operational/security documents. Add a discoverable README link to the local copy. If a repository is intentionally excluded (for example, an archived repository), record that exception rather than silently omitting it.

The local copy may be extended with a clearly labeled project-specific appendix only when the shared standard remains intact. Project-specific instructions must not contradict the owner-approval, PR-first, exact-commit CI and deployment-safety requirements in this standard.

---

**Working agreement:** This document is the common starting point. Project-specific READMEs and runbooks take precedence for actual commands, system identities, production boundaries and tested behavior. Update this standard through a reviewed PR when the collaboration method materially changes.

## Revision History

| Revision | Date | Description | Author |
|---|---|---|---|
| 1.0 | 2026-12-30 | Established the shared project collaboration, PR, CI, deployment and documentation standard. | Vincent Ohola |
