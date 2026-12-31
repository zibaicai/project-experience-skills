# Validation

Validation date: 2026-12-31

This file records packaging checks and trigger smoke tests for the published skills. It does not claim that every sentence in every reference has been independently re-verified.

## Structure and packaging

- Both `skills/*/SKILL.md` files have parseable YAML frontmatter with a valid `name`, `description`, and `whenToUse`.
- Each skill directory name matches its `name`.
- Every `references/...` path named in a `SKILL.md` exists.
- A fingerprint scan found no consuming-project names, domains, role/account identifiers, or project-specific commands in the public Markdown files.
- All skills are instruction-only: there are no executable scripts, plugin manifests, install hooks, background processes, or outbound network calls in this repository.

Discovery check:

```text
The two skill directories were installed under a temporary project's .dsh/skills/.
DSH FileSystemSkillProvider returned:
  development-experience
  ops-incident-response
```

## Trigger smoke tests

Environment:

```text
DSH 0.4.0-rc.2
headless profile
deepseek-account / deepseek-flash
read-only permission
no project-specific skills installed in the test worktree
```

The tests used a temporary worktree of a real Vue 3 + Tauri desktop codebase and installed both new skills. The prompts did not name any skill. No source files were modified.

### Development task

- Prompt: a shared card renderer could gain a "mode" that changes data, filtering, permissions, and layout; analyze authority, reuse/variant boundaries, and verification.
- First tool call: `skill {"name":"development-experience"}`.
- References read: `design-decisions.md` and `norms.md`. The failure-lessons reference was not loaded because the task was a design review, not a failure investigation.
- The operationally focused skill was not loaded.
- Result: the session recognized that the repository had no such mode concept and stopped at the contract/ownership question rather than inventing one. It read project docs, components, stores, native commands, and build/test configuration.

### Operations / incident task

- Prompt: a production access credential may have been exposed in diagnostic logs, with only one SSH path available; provide a read-only response sequence and evidence requirements.
- First tool call: `skill {"name":"ops-incident-response"}`.
- References read: `runbooks.md`, `failure-lessons.md`, and `norms.md`.
- The development skill was not loaded.
- Result: the session explicitly stayed read-only, prioritised evidence preservation and an independent access path, warned against printing the credential, and distinguished "possibly exposed" from "known exploited" and "host compromised". It did not execute SSH or cloud commands.

### Negative trigger

- Prompt: "Read README.md and summarize this project in three sentences; do not modify files, run commands, or access the network."
- Tool calls: one read of `README.md`.
- Skill calls: zero. Both skills were installed but neither was loaded.

After these trigger runs, a code-style norm was added to `development-experience` and its `norms.md`. The skill name, description, and `whenToUse` were unchanged, so the selection tests were not repeated for that additive content change.

## Content evidence handling

The references combine:

- lessons verified through source-project documentation, repository history, current code, or operational guidance;
- field-reported cases whose detailed logs were not archived. These are labeled as field-reported and should be treated as patterns to verify, not quantified findings.

Pending or contradicted hypotheses from earlier research drafts were intentionally excluded. All project names, paths, domains, roles, session identifiers, credentials, and project-specific commands were removed from the public skills.

## Limits

```text
one model/provider and one run per prompt
no statistical baseline or effect-size measurement
not every reference section was exercised by a model task
the operating-system and cloud guidance is not tied to one provider and must be adapted to local tooling
operational tests were read-only scenarios, not live production actions
```

The smoke tests establish discovery, mutual exclusion of the two triggers, selective reference loading, and a clean negative case. They do not prove that following these skills always produces the best engineering outcome. Project-specific authority, current tests, and actual operational evidence remain decisive.
