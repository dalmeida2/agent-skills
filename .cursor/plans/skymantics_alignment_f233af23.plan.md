---
name: Skymantics Alignment
overview: Tailor this fork as an internal Skymantics standards overlay while keeping the upstream lifecycle skills easy to sync. The first pass will align agent behavior, contribution policy, delivery standards, and routing guidance with Skymantics' Applied AI, aviation, federal modernization, security, and data-platform work; domain skill promotion stays out of scope until the standards overlay is validated.
todos:
  - id: identity-policy
    content: Update repo identity, fork policy, and attribution guidance in README, CONTRIBUTING, CLAUDE, AGENTS, LICENSE, and docs/skymantics-fork.md.
    status: pending
  - id: operating-overlay
    content: Add Skymantics delivery and domain reference overlays under references/ and link them from the highest-impact lifecycle skills.
    status: pending
  - id: domain-skills
    content: Capture Apicurio, OpenMetadata, and ICM as a future domain-skill backlog, but do not promote them in the first standards-only pass.
    status: pending
  - id: routing-docs
    content: Update AGENTS, CLAUDE, using-agent-skills, and README so agents discover Skymantics overlays and domain skills at the right time.
    status: pending
  - id: install-ci
    content: Retarget internal install docs and CI/plugin metadata only as needed for the chosen internal distribution path.
    status: pending
  - id: verification
    content: Run skill, command, hook, and plugin validation commands appropriate to the files changed.
    status: pending
isProject: false
---

# Skymantics Agent Skills Alignment Plan

## Direction

Optimize the first implementation pass for one primary outcome:

- Internal Skymantics standards overlay: make agents reliably apply Skymantics delivery expectations in internal/customer delivery repos, while keeping the upstream lifecycle skill pack recognizable and easy to sync.

Do not optimize the first pass for public marketplace rebranding or a full domain skill pack. Skymantics' website positions the company around Applied AI, federal domain expertise, critical infrastructure modernization, security-compliant systems, and moving prototypes into production-grade capability ([Skymantics](https://skymantics.com), [Capabilities](https://skymantics.com/capabilities/), [Solutions](https://skymantics.com/solutions/)). The repo should reflect that by adding company-specific standards and routing guidance, not by rewriting the core SDLC skills or turning the fork into project-specific technical documentation.

Confirmed intent:

- User: Skymantics engineers and AI coding agents working in internal and customer delivery repos.
- Success: agents account for Skymantics delivery expectations without repeated explanation in every chat.
- Constraint: keep the first pass upstream-syncable and standards-focused.
- Out of scope for first pass: full Apicurio/OpenMetadata/ICM domain skill promotion and public marketplace rebrand.

## Recommended Approach

Use a layered model:

1. Keep core lifecycle skills generic and upstream-aligned.
2. Add Skymantics operating standards in root guidance and [`references/`](references/).
3. Update discovery/routing docs so agents know when Skymantics-specific standards apply.
4. Capture domain skill opportunities as a backlog, but do not add new domain skill directories in the first pass.
5. Validate with existing repo checks before any PR.

Approaches considered:

- Rebrand-only: quick but shallow; it would not help agents make better decisions for Skymantics customers.
- Public plugin rebrand: useful later, but it creates marketplace, CI, naming, and support work before the internal standard is stable.
- Full internal overlay plus domain pack: valuable later, but too broad for the first pass because it mixes operating standards with detailed project workflows.
- Standards-only internal overlay: best fit now because it improves agent behavior quickly, preserves upstream maintainability, and creates a clear validation point before adding domain-specific skills.

## Phase 1: Fork Identity And Policy

Update public/internal orientation without breaking upstream attribution.

- Modify [`README.md`](README.md): add a Skymantics fork note near the top, replace the upstream-only framing with “core lifecycle skills plus Skymantics overlays,” and keep MIT/upstream attribution clear.
- Modify [`CONTRIBUTING.md`](CONTRIBUTING.md): add a short Skymantics fork workflow before the existing new-skill process. Preserve the current anti-duplication rule:

```7:16:CONTRIBUTING.md
### Before proposing a new skill

This pack already covers most of the development lifecycle, and many proposals overlap with an existing skill or another open PR. Before opening one, do these checks so reviewers aren't triaging duplicates:
// ... existing code ...
If your idea is a refinement of an existing skill, prefer a focused edit to that skill over a new directory.
```

- Modify [`CLAUDE.md`](CLAUDE.md) and [`AGENTS.md`](AGENTS.md): replace upstream-PR assumptions with Skymantics fork guidance, while still requiring upstream overlap checks when touching shared lifecycle skills.
- Modify [`LICENSE`](LICENSE): add Skymantics copyright attribution only if legal/ownership wants it, and do not remove the existing Addy Osmani MIT notice.
- Create [`docs/skymantics-fork.md`](docs/skymantics-fork.md): document what stays upstream-aligned, what is Skymantics-only, and when a change should be proposed upstream versus kept in the fork.

## Phase 2: Skymantics Operating Overlay

Add reusable standards that agent workflows can reference without duplicating content inside every skill.

- Create [`references/skymantics-delivery-standard.md`](references/skymantics-delivery-standard.md): a company-level extension of [`references/definition-of-done.md`](references/definition-of-done.md) covering security-compliant delivery, evidence, customer mission impact, auditability, data sensitivity, lineage, and rollback.
- Create [`references/skymantics-domain-context.md`](references/skymantics-domain-context.md): concise context for Skymantics work: Applied AI, NAS/FAA modernization, synthetic data/digital twins, OpenShift/Kubernetes-style platform engineering, secure data governance, PII/PHI/SUI handling, NIST/FISMA-aware delivery, and customer-facing federal constraints.
- Lightly update [`references/security-checklist.md`](references/security-checklist.md) or link from the new delivery standard instead of duplicating it. The current checklist already covers security fundamentals:

```21:29:references/security-checklist.md
## Threat Modeling (Start Here)
Before reaching for controls, spend five minutes thinking like an attacker:

- [ ] Trust boundaries mapped (requests, uploads, webhooks, third-party APIs, LLM output)
- [ ] Assets named (credentials, PII, payment data, admin actions, money movement)
// ... existing code ...
```

- Add one-line references from the most relevant skills, not every skill: [`skills/spec-driven-development/SKILL.md`](skills/spec-driven-development/SKILL.md), [`skills/planning-and-task-breakdown/SKILL.md`](skills/planning-and-task-breakdown/SKILL.md), [`skills/security-and-hardening/SKILL.md`](skills/security-and-hardening/SKILL.md), [`skills/observability-and-instrumentation/SKILL.md`](skills/observability-and-instrumentation/SKILL.md), and [`skills/shipping-and-launch/SKILL.md`](skills/shipping-and-launch/SKILL.md).

## Phase 3: Domain Skill Backlog

Do not add domain skill directories in the first pass. Instead, document which existing user-level domain skills may be promoted later and what bar they must clear.

- Add a section to [`docs/skymantics-fork.md`](docs/skymantics-fork.md) called “Future Domain Skills” with candidates:
  - Apicurio Registry integration: schema registration, validation, references, idempotency, and artifact links.
  - OpenMetadata governance integration: ingestion, lineage, custom properties, idempotent writes, and governance bootstrap.
  - ICM workflows: folder-based, human-reviewed, interpretable AI pipelines.
- For each candidate, record the trigger, target user, evidence needed, and why the generic lifecycle skills are insufficient.
- Do not copy the current user-level `apicurio-sdk`, `openmetadata-sdk`, or `icm-workflows` skills into [`skills/`](skills/) yet.
- Update skill names/descriptions to satisfy [`docs/skill-anatomy.md`](docs/skill-anatomy.md), especially the rule that descriptions say what the skill does and when to use it:

```30:34:docs/skill-anatomy.md
**Rules:**
- `name`: Lowercase, hyphen-separated. Must match the directory name.
- `description`: Start with what the skill does in third person, then include one or more clear "Use when" trigger conditions. Include both *what* and *when*. Maximum 1024 characters.
```

- Before any future domain skill directory is added, run the CONTRIBUTING pre-flight: catalog search, upstream PR/issue check, skill anatomy fit, and gap justification.

## Phase 4: Discovery And Routing

Make agents reach the Skymantics overlays at the right time.

- Modify [`AGENTS.md`](AGENTS.md): add Skymantics-specific intent routing, for example:
  - federal/regulated delivery -> consult `references/skymantics-delivery-standard.md`
  - customer or mission-critical work -> surface assumptions, data sensitivity, evidence, rollback, and audit trail requirements
  - domain-specific schema/catalog/workflow questions -> consult project-local skills or references if present; otherwise use the generic lifecycle skill plus `references/skymantics-domain-context.md`
- Modify [`CLAUDE.md`](CLAUDE.md): add the same Skymantics routing and fork boundaries for Claude-style agents.
- Modify [`skills/using-agent-skills/SKILL.md`](skills/using-agent-skills/SKILL.md) only if the root guidance is not enough. This file is injected by the session-start hook, so keep additions minimal.
- Modify [`README.md`](README.md): add a short “Skymantics Overlay” section without changing the “All 24 Skills” count in the first pass.

## Phase 5: Installation And CI Cleanup

Keep distribution internal-first, but stop documentation and CI from pointing users at the wrong source.

- Update setup docs that currently point to `addyosmani/agent-skills`, at minimum [`docs/getting-started.md`](docs/getting-started.md), [`docs/opencode-setup.md`](docs/opencode-setup.md), [`docs/gemini-cli-setup.md`](docs/gemini-cli-setup.md), and [`docs/antigravity-setup.md`](docs/antigravity-setup.md). Use the Skymantics fork URL once the canonical repo location is confirmed.
- Leave public marketplace naming alone unless Skymantics wants public distribution. If marketplace install is retained for internal CI, retarget [`/.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) and [`.github/workflows/test-plugin-install.yml`](.github/workflows/test-plugin-install.yml) together so the install smoke test exercises this fork rather than upstream.
- Preserve command parity across [`.claude/commands/`](.claude/commands/), [`.gemini/commands/`](.gemini/commands/), and [`commands/`](commands/) if any command descriptions change.

## Phase 6: Verification

Run validation after edits and before PR review.

- Run `node scripts/validate-skills.js` if any skill file changes.
- Run `node scripts/validate-commands.js` after touching commands.
- Run `bash hooks/session-start-test.sh` if [`hooks/session-start.sh`](hooks/session-start.sh) or [`skills/using-agent-skills/SKILL.md`](skills/using-agent-skills/SKILL.md) changes.
- Run `claude plugin validate .` if plugin manifests or marketplace metadata change.
- Review the final diff for upstream-sync risk: root docs and new `references/`/domain skill files are low risk; shared scripts, hooks, and core skill rewrites are high risk.

## Scope Boundaries

- Do not rewrite all 24 core skills to sound like Skymantics. Add links and examples only where they change agent behavior.
- Do not create vague skills like “Skymantics best practices” or “data governance.” Each new skill must be a repeatable workflow with verification.
- Do not promote Apicurio, OpenMetadata, or ICM skills in the first pass; capture them as candidates for the next iteration.
- Do not remove upstream attribution or MIT license text.
- Do not introduce public marketplace rebranding until the internal fork and domain pack are stable.