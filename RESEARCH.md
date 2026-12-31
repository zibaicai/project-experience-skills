# Research Basis

Research date: 2026-12-31

This repository combines project-specific engineering experience with the public Agent Skills conventions below. The public pages were used for structural and authoring guidance, not as a source of project facts. External repositories are not runtime dependencies.

## References consulted

- [Anthropic — Equipping agents with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)
  - A skill is a directory rooted at `SKILL.md`; frontmatter exposes `name` and `description` so an agent can decide whether to load the body.
  - Progressive disclosure: keep the main instructions lean and put detail in linked files that are read only when relevant.
  - Split mutually exclusive or rarely combined contexts so only the needed path loads.
  - Start from observed agent failures, evaluate on representative tasks, and iterate.
  - Skills can contain scripts; install them from trusted sources and audit bundled code/resources. Our published skills are instruction-only and contain no executable scripts.
- [anthropics/skills — repository README](https://github.com/anthropics/skills)
  - Public reference skills are self-contained folders with `SKILL.md`.
  - The repository organizes many independent skills under `skills/`.
  - A basic skill needs `name` and a description of what it does and when to use it.
- [Supabase Agent Skills — README](https://github.com/supabase/agent-skills)
  - A vendor example of a multi-skill collection: independent skills under `skills/`, with optional `references/` for detailed documentation and explicit "use when" descriptions.
- [Awesome SKILL.md](https://github.com/appssemble/awesome-skill-md)
  - Community index used to survey the ecosystem. It includes general software-engineering, framework, design, security, and operations collections; it was not used as normative guidance.
- [Agent Skills standard](https://agentskills.io/)
  - Open standard referenced by the official repositories above.

## Design decisions taken from that research

1. **Two skills instead of one broad playbook.** Development and production incident response are rarely used together and have different consequence models. Keeping separate `SKILL.md` entry points reduces selection ambiguity.
2. **Short entry point, on-demand depth.** Each main file states authority, workflow, safety rules, and a reference map. Detailed cases live in references and are not loaded by default.
3. **Case-led references.** Development experience is conveyed through concrete failures and design decisions rather than detached slogans. The main file keeps the operational rules; the references keep the evidence and nuance.
4. **Trigger-oriented metadata.** Each `description` and `whenToUse` says what the skill is for and where it does not apply.
5. **Project authority wins.** The skills route the agent to the target project's docs, ADRs, tests, and commands instead of hard-coding project facts.
6. **Truthful evidence labels.** Verified repository history and field-reported lessons are distinguished; unreproduced hypotheses are excluded.
7. **No bundled execution.** These are instruction-only skills; there is no plugin, install script, background process, or outbound network behavior.

## What was deliberately not adopted

- putting every case into one giant `SKILL.md` (excessive context and trigger dilution);
- merging development and operations into one entry skill (different triggers and safety models);
- generic essays made entirely of common software-engineering slogans (low marginal value);
- unreproduced hypotheses as rules;
- copying project names, paths, commands, roles, session identifiers, or credentials into the public skills.

## Language and runtime decisions

- **Runtime:** DSH 0.4.0-rc.2 is the validated runtime. Its project-skill discovery was tested against both `.dsh/skills/<name>/SKILL.md` and `.agents/skills/<name>/SKILL.md`. Other Agent Skills clients use their own installation conventions; they are not claimed as validated.
- **Language:** English is the canonical skill language for portability and consistency with the public Agent Skills examples reviewed. A Chinese README is provided for human review, while the normative instructions and references remain in English to avoid two drifting copies.
