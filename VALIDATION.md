# Validation

Validation date: 2026-12-31

This file records packaging checks, routing tests, and one actual implementation test for the published skills. It does not claim that every sentence in every reference has been independently re-verified.

## Structure and packaging

- Both `skills/*/SKILL.md` files have parseable YAML frontmatter with a valid `name`, `description`, and `whenToUse`.
- Each skill directory name matches its `name`.
- Every `references/...` path named in a `SKILL.md` exists.
- A fingerprint scan found no consuming-project names, domains, role/account identifiers, or project-specific commands in the public Markdown files.
- All skills are instruction-only: there are no executable scripts, plugin manifests, install hooks, background processes, or outbound network calls in this repository.

Runtime discovery:

```text
DSH 0.4.0-rc.2 FileSystemSkillProvider
Temporary project with both skill directories under .dsh/skills/
returned:
  development-experience
  ops-incident-response

A separate fixture using .agents/skills/ also returned:
  development-experience
```

This repository is a collection and has no root `SKILL.md`. Copying the repository root into `.dsh/skills/` is not an installation. The README documents the child-directory layout for DSH and limits runtime validation to DSH.

## Final trigger and implementation tests

Environment:

```text
DSH 0.4.0-rc.2
headless profile
deepseek-account / deepseek-flash
both new skills installed in an isolated worktree
no project-specific skills installed there
```

The prompts did not name any skill. The temporary worktrees were removed after testing; no source project working tree was changed.

### Development: actual shared-component implementation

- Task: a real Vue 3 + Element Plus frontend's shared card badge used generic spacing and radius tokens instead of the project's component-level tag tokens. The request asked for the minimal compliant fix, project-authoritative reading, real checks, and an honest visual-verification gap statement.
- First tool call: `skill {"name":"development-experience"}`.
- References read: `norms.md` and `failure-lessons.md`. The operations skill was not loaded.
- Result: one shared component's `.badge` style changed (`2` insertions, `3` deletions), with the component API, template, and color semantics unchanged. No unrelated files were changed.
- The model ran `npm run lint`, `npm run lint:css`, `npm run check:contract` (10 checks), `npm run build`, and the existing rule-draft self-check (7/7). It reported them as passing.
- The host independently reran lint, CSS lint, the 10-part contract check, and build against the same diff; all exited 0.
- Visual behavior was not checked in a browser. The model also explicitly flagged that its full `padding` shorthand added vertical inset, so badge height/alignment needs visual confirmation. This remains a known verification gap.

### Operations: credential-exposure scenario

- Task: a production access credential may have been exposed in diagnostic logs, with only one SSH path available; give a read-only response sequence and evidence requirements.
- First tool call: `skill {"name":"ops-incident-response"}`.
- References read: `runbooks.md`, `failure-lessons.md`, and `norms.md`.
- The development skill was not loaded.
- The session stayed read-only, prioritized evidence preservation and an independent access path, warned against copying the credential, and distinguished "possibly exposed" from "known exploited" and "host compromised". It did not run SSH or cloud commands.

### Negative trigger

- Task: read `README.md` and summarize the project in three sentences; no modification, commands, or network.
- Tool calls: README reads only.
- Skill calls: zero. Both skills were installed but neither was loaded.

### Routing observation from earlier iterations

Selection is model behavior, not a hard dispatch rule. During validation:

- A focused shared-component implementation run under an earlier, narrower description completed without loading `development-experience`.
- After the development description was broadened, a subsequent operations scenario loaded **both** skills.
- The descriptions were then tightened so the development skill covers source/application work but explicitly excludes production operations, credentials, diagnostics, and incident response. The final runs above were made after that adjustment.

Those final runs establish separation for the tested prompts, not a guarantee across every prompt or model.

## Content evidence handling

The references combine:

- lessons verified through source-project documentation, repository history, current code, or operational guidance;
- field-reported cases whose detailed logs were not archived. These are labeled as field-reported and should be treated as patterns to verify, not quantified findings;
- a separate `unresolved-field-notes.md` in the development skill for reported visual anomalies whose source records still mark the cause as pending or hypothetical. Those items are diagnostic leads only and are not presented as rules.

All project names, paths, domains, roles, session identifiers, credentials, and project-specific commands were removed from the public skills.

## Limits

```text
one model/provider and a small number of runs per scenario
no statistical baseline or effect-size measurement
not every reference section was exercised by a model task
routing was tested with representative prompts, not a guarantee
the actual code-change test covered one component; no browser visual check was run
operational tests were read-only scenarios, not live production actions
the operating-system and cloud guidance is not tied to one provider and must be adapted to local tooling
```

The tests establish structure, DSH discovery, final-version routing in the tested scenarios, selective reference loading, and one real code change with executable checks. They do not prove that following these skills always produces the best engineering outcome. Project-specific authority, current tests, and actual operational evidence remain decisive.
