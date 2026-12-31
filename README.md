# Project Experience Skills

Two project-scoped Agent Skills distilled from real development failures and operational incidents. They turn concrete problems, repairs, and design reasoning into reusable guidance for future projects.

These are instructions, not a plugin or an executable package. They do not bundle scripts that run automatically. Project instructions, runbooks, documents, and tests always take precedence.

Canonical skill content is in English. A Chinese overview is available in [README.zh-CN.md](README.zh-CN.md).

## Skills

| Skill | Use for | Do not use for |
|---|---|---|
| `development-experience` | Substantive software changes and design decisions, including focused changes to shared components, design tokens, or contract checks: architecture boundaries, visual contracts, authorization/data semantics, tooling, and verification. | Trivial isolated edits with no shared contract, non-code content, or production incident response. |
| `ops-incident-response` | Production operations and incidents: deployments and rollbacks, server access, credentials and permissions, backups, health checks, and suspected compromise. | Ordinary feature development or UI/design work. |

They are separate skills because development and production incidents have different triggers, evidence requirements, and failure costs. A single broad skill would be selected for both and dilute both.

## Validated runtime

The only runtime validated for this repository is **DSH 0.4.0-rc.2**. Its project-level skill roots are `.dsh/skills/<name>/SKILL.md` and `.agents/skills/<name>/SKILL.md`; both paths were tested with the skill files.

This repository is a **collection**, not a skill itself: it has no root `SKILL.md`. Do not copy the repository root into `.dsh/skills/`; install the individual directories under `skills/`.

Other Agent Skills-compatible clients may use different skill roots or packaging requirements. The Markdown format can be reused there, but installation and triggering have not been validated for those clients. Follow each runtime's own documentation; do not assume `.dsh/skills/` works everywhere.

## Install

After cloning this repository, copy the skill directories you want into a DSH project's `.dsh/skills/` directory. From the consuming project root (POSIX shell):

```sh
mkdir -p .dsh/skills
cp -R /path/to/project-experience-skills/skills/development-experience .dsh/skills/
cp -R /path/to/project-experience-skills/skills/ops-incident-response .dsh/skills/
```

PowerShell equivalent:

```powershell
New-Item -ItemType Directory -Force .dsh\skills | Out-Null
Copy-Item -Recurse -LiteralPath C:\path\to\project-experience-skills\skills\development-experience -Destination .dsh\skills\
Copy-Item -Recurse -LiteralPath C:\path\to\project-experience-skills\skills\ops-incident-response -Destination .dsh\skills\
```

Keep the directory name equal to the skill `name`. Each skill can be installed independently. Nothing is installed globally.

## Structure

Each skill has the same progressive-disclosure shape:

```text
SKILL.md              trigger, authority, workflow, safety rules, routing
references/           detailed decisions, failure cases, and norms loaded only as needed
```

The main file is deliberately compact. Detailed material lives in `references/` so it does not load into every task.

The development skill also carries field-reported as well as repository-verified lessons. The operational skill distinguishes verified repository history from field-reported incidents. Unreproduced hypotheses are not rules; a separate development reference keeps a few unresolved visual leads explicitly labeled for diagnostic use only. See [VALIDATION.md](VALIDATION.md) for validation scope and limitations, and [RESEARCH.md](RESEARCH.md) for the public Agent Skills references that informed the structure.

## Scope and ownership

- These skills are project-agnostic. No consuming project's name, domain, roles, credentials, or paths are part of their public content.
- They supply questions and safety checks, not project facts. If a skill conflicts with project authority, follow the project and report the conflict.
- Missing capabilities are not defects. Do not add authentication, roles, routing, a backend, a plugin system, or other infrastructure merely because a skill mentions it.
- Missing capabilities or unavailable checks are not proofs of correctness. Record what could not be verified.
