---
name: development-experience
description: "Transfer field-tested engineering judgment to source-code design, implementation, and review: architecture boundaries, shared UI components or design tokens, application data and access-control contracts, tooling, and verification. Does not cover live operations, deployments, credentials, or incidents."
whenToUse: "Use when planning, reviewing, or changing source code or application architecture, including focused changes to a shared component or style/token contract. Do not use for production servers, deployments, cloud credentials, diagnostic sessions, or incident response; use ops-incident-response for those."
---

# Development Experience

This skill is a compact field guide for software work where shared contracts, architecture choices, or known failure modes matter. It is distilled from real failures and design decisions, with project names, paths, identities, roles, and commands removed.

It helps you ask better questions, find the real owner of a rule, and avoid known failure modes. It does not expand the user's request or override the project's own instructions.

## Authority and scope

Project instructions, repository documents, ADRs, tests, linters, and existing code are authoritative. Use this skill to interpret and apply them, not to replace them. If this skill conflicts with project authority, follow the project and report the conflict.

Missing capabilities are not defects and do not create scope. Inspect only what the task needs. If a shared component system, design tokens, routing, authentication, roles or permissions, backend APIs, an admin console, or verification tooling is absent, skip the dependent branch and do not create it. Do not require or add any capability merely because this skill mentions it. If the request cannot be completed without a missing capability, stop and report the gap and options.

This skill is for software development. For production operations, credential incidents, or security incidents, use an operations/incident-response skill if available.

## Route the task

Read only the references relevant to the work:

| Work involves | Read |
|---|---|
| Architecture boundaries, ownership, reuse versus variants, adapters, technology or abstraction choices, rule enforcement | `references/design-decisions.md` |
| Concrete failures, hidden regressions, verification traps, inherited-project risks | `references/failure-lessons.md` |
| Authorization and visibility, HTTP auth semantics, verification claims, visual-system conventions, repository documentation | `references/norms.md` |
| Reported visual anomalies with an unconfirmed cause | `references/unresolved-field-notes.md` (diagnostic leads only) |

References contain verified source records, field-reported lessons, and a separate set of unresolved diagnostic leads. Treat field-reported material as a warning to check. Unreproduced hypotheses are never rules; the unresolved file exists only to guide reproduction and measurement.

## Workflow

1. Read the project's entry instructions, relevant architecture docs/ADRs, and the code around the target. Confirm the actual build, test, and visual-check commands instead of assuming them.
2. Identify the target surface, canonical owner, data/security boundary, and every consumer that shares the contract.
3. Classify the work: architecture or design decision, shared visual contract, API/data/authorization behavior, tooling/script, or verification change. Open the matching references.
4. Before editing, write down:

   ```text
   target and canonical owner
   authoritative rules and affected surfaces
   the smallest change that preserves the contract
   real verification commands and what each can prove
   conflicts or missing prerequisites
   ```

5. Implement the smallest change that satisfies the request and preserves authoritative contracts. Do not introduce a parallel implementation, new framework, new capability, or unrelated cleanup without explicit scope.
6. Verify with the project's real commands and by exercising the behavior when possible. Report exact commands, results, and what remains unverified.
7. If the change creates or alters a long-lived architecture fact, update the project's authoritative docs or ADR in the same change.

## High-signal defaults

- Define the boundary and contract before writing the implementation.
- Reuse a shared component when its semantics and layout contract match; keep separate composition or page skeletons when the reading or interaction model differs.
- Keep a single owner for shared geometry, visual tokens, and layout rules. Pages compose; they do not override shared contracts.
- Keep external variability behind adapters. Let the core consume a normalized model.
- Add abstraction, a new layer, or new infrastructure only when a concrete constraint justifies its cost.
- Authorization and data visibility are enforced by the server. Hiding UI is not security.
- Preserve user-selected or domain-selected values. A hard-coded default or a later duplicate field must not silently override them.
- Separate verification evidence. Static checks, type checks, builds, tests, runtime checks, and visual checks do not prove each other's coverage.
- Treat a missing test, type check, or toolchain step as a known coverage gap, not as a pass.
- Follow the project's formatter, linter, and local code conventions. Do not mix unrelated reformatting with a functional change; if conventions are missing, record a local decision instead of treating this skill as a universal style guide.
- Keep architecture facts and decisions in repository docs, not in chat memory.

## Stop conditions

Stop and report before editing when:

- project documents, tests, or existing behavior conflict with the request;
- the canonical owner or target surface is ambiguous;
- the change would alter a shared contract without an owner and verification plan;
- the requested behavior requires a capability the project lacks and the user has not asked to add it;
- the only available verification cannot substantiate the claim being made;
- a shortcut would require weakening tests, safeguards, authorization, or visibility rules.
