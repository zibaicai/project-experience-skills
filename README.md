# Project Experience Skills

Two project-scoped Agent Skills distilled from real development failures and operational incidents. They turn concrete problems, repairs, and design reasoning into reusable guidance for future projects.

These are instructions, not a plugin or an executable package. They do not bundle scripts that run automatically. Project instructions, runbooks, documents, and tests always take precedence.

## Skills

| Skill | Use for | Do not use for |
|---|---|---|
| `development-experience` | Nontrivial software changes and design decisions: architecture boundaries, shared components and visual contracts, authorization/data semantics, tooling, and verification. | Trivial isolated edits, non-code content, or production incident response. |
| `ops-incident-response` | Production operations and incidents: deployments and rollbacks, server access, credentials and permissions, backups, health checks, and suspected compromise. | Ordinary feature development or UI/design work. |

They are separate skills because development and production incidents have different triggers, evidence requirements, and failure costs. A single broad skill would be selected for both and dilute both.

## Install

DSH discovers project skills from `.dsh/skills/<name>/SKILL.md` (and `.agents/skills`). After cloning this repository, copy the skill directories you want into the consuming project:

```text
<this-repo>/skills/development-experience   ->  <project>/.dsh/skills/development-experience
<this-repo>/skills/ops-incident-response    ->  <project>/.dsh/skills/ops-incident-response
```

Keep the directory name equal to the skill `name`. Each skill can be installed independently. Nothing is installed globally.

## Structure

Each skill has the same progressive-disclosure shape:

```text
SKILL.md              trigger, authority, workflow, safety rules, routing
references/           detailed decisions, failure cases, and norms loaded only as needed
```

The main file is deliberately compact. Detailed material lives in `references/` so it does not load into every task.

The development skill also carries field-reported as well as repository-verified lessons. The operational skill distinguishes verified repository history from field-reported incidents. Unreproduced hypotheses are not included. See [VALIDATION.md](VALIDATION.md) for validation scope and limitations, and [RESEARCH.md](RESEARCH.md) for the public Agent Skills references that informed the structure.

## Scope and ownership

- These skills are project-agnostic. No consuming project's name, domain, roles, credentials, or paths are part of their public content.
- They supply questions and safety checks, not project facts. If a skill conflicts with project authority, follow the project and report the conflict.
- Missing capabilities are not defects. Do not add authentication, roles, routing, a backend, a plugin system, or other infrastructure merely because a skill mentions it.
- Missing capabilities or unavailable checks are not proofs of correctness. Record what could not be verified.
