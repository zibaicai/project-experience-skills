---
name: ops-incident-response
description: "Use for production operations and incident response: deployments and rollbacks, server access, credentials and cloud permissions, backups, health checks, and suspected compromise."
whenToUse: "Use when planning, executing, or reviewing changes to live servers, cloud resources, credentials, backups, or releases, and when handling production security or availability incidents. Do not use for ordinary feature development, UI changes, or design decisions."
---

# Operations and Incident Response

This skill is a safety and judgment guide for production systems and security incidents. Project runbooks, server manuals, architecture docs, and access rules are authoritative. This skill helps you ask the right preflight questions and avoid known failure patterns; it does not grant permission to run destructive actions.

If the work is an ordinary code change, use the development-experience skill if available. During a live production incident, do not load or apply development guidance unless the user also requests a source-code change.

## Route the task

| Work involves | Read |
|---|---|
| Release, rollback, credential exposure, suspected compromise, remote-access lockout, control-plane diagnostics | `references/runbooks.md` |
| Automated defenses, stateful security features, diagnostic-output leaks, incomplete artifacts | `references/failure-lessons.md` |
| Credential hygiene, least privilege, audit logging, remote access, verification and reporting | `references/norms.md` |

Reference cases are tagged as verified repository history or field-reported. Field-reported material is a cautionary pattern to check, not a substitute for current evidence from the target system.

## First classify the operation

```text
provisioning or new server
deployment or rollback
credential exposure or rotation
cloud permission or identity audit
remote-access or connectivity failure
production security incident
availability or configuration failure
```

Classify before acting. Deployment, credential response, and suspected compromise have different evidence and authorization requirements. Do not force an incident response pattern onto ordinary maintenance, or vice versa.

## Before any live change

1. Read the project runbook and current configuration. Check whether the change is actually authorized.
2. Identify the blast radius, the current health, and the rollback path. A release must not overwrite the only live version.
3. Confirm how you will access the system if the current connection or service dies. For remote network/SSH/power-sensitive changes, establish an out-of-band path first.
4. Preserve relevant logs, current state, and evidence before cleanup or restart when an incident is suspected.
5. Never print or paste secret values while inspecting configuration. Inspect where a value is referenced and whether the inspection command prints the value.
6. Prefer read-only checks first. Keep exploratory diagnostics separate from authorized changes.

## Non-negotiable safeguards

- **Credentials:** Do not put long-lived high-privilege keys in application servers, scripts, images, logs, or chat. Use workload identities or narrowly scoped application identities. Audit logging and resource logging must be enabled before the application that needs them.
- **Exposure means compromise:** A secret that appeared in a log, screenshot, Git history, build artifact, or chat is treated as exposed. Remove the copy, stop/disable the old credential, rotate or recreate it, verify the old value is rejected, and inspect for misuse. Deleting the copy is not the fix.
- **A secret's output paths are part of its attack surface:** File permissions alone are insufficient. Diagnostic commands, process environments, configuration dumps, crash reports, and build outputs can reproduce it.
- **Releases are transactions:** Back up or create a new immutable release, validate its contents, switch atomically, poll real health, and keep a tested rollback path. Never report success from a build alone.
- **Build output is not automatically a runnable release:** Verify static assets, public files, entry points, and service definitions as an explicit runtime set.
- **Do not weaken safeguards to make a test pass:** Do not disable authentication, authorization, rate limits, firewall rules, or audit logging to unblock verification.
- **Defenses can hit your own automation:** Inventory tests, bots, monitors, and CI that may generate 4xx or high-rate traffic. Verify source-IP/header trust chains and allow authorized automated traffic through safe, explicit mechanisms.
- **Control plane is not data plane:** Service-manager warnings about changed unit metadata are not proof that the application is healthy or unhealthy. Use the application's logs and actual health probes to diagnose.
- **Suspected root compromise:** Preserve evidence, do not trust the old host's secrets or binaries, rotate credentials, and prefer rebuilding from trusted sources. Do not clone the whole compromised host or copy its old environment secrets.
- **Stateful security features need full-lifecycle review:** Check who writes state, how it escalates/de-escalates, how it expires, how it is audited, and how it can be forged or bypassed.

## Verification and reporting

- Run commands that actually exist and are available in the current environment. Record the target, command, result, and any prerequisite that prevented execution.
- Distinguish verification of released state from an assertion that the release process passed. A status command that only shows the visible version does not prove every gate ran.
- Server-side health, logs, ports, and application responses matter. Local success or a build output does not prove production health.
- Do not claim an audit or check ran unless you ran it and observed the result. A disabled credential only stops future calls; it does not prove earlier calls were harmless.
- For risky validation, use a staging or isolated environment where possible. Do not deliberately break production to test a rollback path without an approved risk plan.

## Stop and report

Stop before acting when:

- the target account, server, resource, or environment is unclear;
- the operation would remove or overwrite the only rollback path;
- access depends on the very channel, service, or credential you are about to change and no out-of-band path is available;
- credentials or secrets would be printed, copied to a lower-trust log, or embedded in a unit/config output;
- the request would disable a security control or bypass authorization to make a check pass;
- a suspected compromise has unclear persistence and the available evidence or recovery plan is insufficient;
- required privileges, backups, or recovery validation are unavailable.
