# Runbooks

These are decision and safety playbooks. Adapt every step to the target system's actual tooling, permissions, and runbook. A step that cannot be executed or verified is a gap to report, not an assumption.

## Release and rollback

Use when changing a live application, service, static site, or runtime artifact.

1. **Define the transaction.** Identify the artifact, target, health signal, backup, and previous known-good version. Keep the old version until the new one is confirmed healthy.
2. **Prepare the artifact.** Build in a controlled environment or on the target as the project prescribes. Validate content and provenance. Do not infer runtime completeness from build success.
3. **Handle by mechanism:**
   - Immutable release directory + current symlink: switch with an atomic rename operation and keep the previous target.
   - Directory exchange: use an atomic exchange mechanism where supported, or a documented equivalent with the same live-cutover properties. Do not silently replace it with delete-then-rename.
   - Uploaded binary/archive: verify the checksum, ownership, and permissions; move atomically; keep the prior version until healthy.
4. **Restart and poll.** Restart required services, then poll the project's health endpoint or real request path until healthy or timed out. A fixed sleep followed by one request is a race, not a health check.
5. **Check real state.** Inspect service status, application logs, ports, and the public or internal response the user relies on. Build success and service "started" are not enough.
6. **Rollback.** If health fails, switch back to the previous version, restart/reload, and verify real health. Report when there was no previous version to restore.
7. **Record.** Report artifact revision, commands actually run, health result, and rollback status. Never overwrite the only live release.

**Why this order:** A deployment is a state transition. The important invariant is that traffic sees a complete old or new version, and a failure can be reversed. Polling replaces hope with evidence.

## Credential exposure or suspected key misuse

Use when a secret appeared outside its trusted storage, a key has abnormal calls, or unauthorized access to cloud resources is suspected.

1. **Preserve evidence and reduce further damage.** Record the alert and relevant timestamps. Preserve audit logs before they expire. If a credential is suspected compromised, disable it or stop its use first; do not wait for investigation to finish. Do not delete it before checking its history.
2. **Identify the credential and scope.** Which identity, key, role, service, or environment? What permissions did it have? Which accounts, regions, buckets, or servers could it reach?
3. **Audit before claims.** Review the provider's audit/control-plane logs and resource-access logs for the relevant period, including source IP, action, resource, success/failure, and all relevant regions. All calls failing after disablement does not prove the key was never used earlier.
4. **Rotate or recreate.** Issue a new credential, restart consumers, and verify the old value is rejected. Rotate every secret that could have shared the exposure path. Do not only delete the file or clean history.
5. **Contain blast radius.** Review identities, roles/policies, access keys, security groups, snapshots, storage buckets, DNS, messaging, and billing for unexpected resources. Enable MFA where appropriate and inspect privileged account activity.
6. **Contain host-level risk.** If a server may have given an attacker root, see the root-compromise runbook below before trusting or copying its data/binaries.
7. **Verify and report.** Record what was disabled, what was rotated, what logs were reviewed, what remains unknown, and which checks were not completed.

**Boundaries:** The exposure could be a read-only key with minimal permissions, but the response still starts from "exposed"; tune urgency, not the need for verification. Do not claim old keys were unused merely because disabling them stopped new calls.

## Suspected root compromise

Use when an attacker may have had root/administrator control of a host. This is a high-assurance scenario, not routine maintenance.

1. **Preserve evidence first.** Snapshot the host, preserve logs, and avoid restarting or cleaning in ways that destroy evidence unless safety requires it. Collect enough evidence to identify the scope.
2. **Assume the host's trust is broken.** Root-level compromise can leave persistence in keys, scheduled jobs, service definitions, binaries, kernel modules, or other locations too numerous to verify exhaustively.
3. **Contain network and identity exposure.** Identify and disable credentials/keys that could have been read or used, and isolate the host as appropriate.
4. **Rebuild from trusted sources.** Reinstall the host, fetch code from trusted version control, restore data from trusted backups, and regenerate all secrets. Do not clone the whole host or copy old environment files, access keys, embedded binary secrets, or suspicious binaries.
5. **Keep the old host read-only for investigation.** Do not repurpose a compromised host as the clean production host.
6. **Verify the new environment.** Confirm no old secret value is present, audit new identities, and verify recovery and monitoring before exposing traffic.

**Boundaries:** A non-root application vulnerability can sometimes be assessed with evidence and repaired without rebuilding; this runbook is for confirmed or high-confidence root/administrator compromise. Apply the response based on the risk, not on whether a visible backdoor was found.

## Remote access and self-lockout prevention

Use before remote changes that could restart or cut off the access path: system updates, SSH configuration, firewall/network rules, and service management changes.

1. List the services/processes the operation may restart or disconnect. Modern package managers or update tools can expose which services will be restarted.
2. Confirm an independent access path before starting: provider console/workbench, serial console, rescue mode, or another managed route. Test it if possible.
3. Prefer staged changes and a maintenance window. Do not combine many independent risky changes into one unreviewed operation.
4. Keep the currently working access path available until the new path is proven. Avoid irreversible remote configuration changes from a single session.
5. If the session dies, use the independent path and inspect the actual service state before rerunning the operation. Do not repeatedly restart blindly.

**Why:** The transport carrying the operation can be the thing the operation kills. An out-of-band path is not optional when the action can break the only route.

## Control plane versus data plane

Use when a command "succeeds" but the runtime does not match expectations, or a service manager reports a configuration mismatch.

1. Read the component's actual status and logs.
2. Separate metadata/control-plane state from process/data-plane failure. For systemd-like managers, "unit file changed on disk" usually means the manager has not reloaded metadata; it is not evidence that the application itself is broken. Reload during an appropriate window if required, then restart/check.
3. For application failures, inspect the process exit, bind/listen state, dependencies, and application logs. Use the layer's own health signal.
4. Do not infer health solely from command exit output; confirm with actual requests/probes after reload or restart.

**Safety note:** Diagnostic commands can print raw configuration. Never paste unfiltered unit/config output into logs or chat; inspect for secret values.

## Stateful security features

Use when adding or changing a control with state: temporary or permanent bans, rate-limit blocks, risk scores, lockouts, privilege grants, or security flags.

Before considering it done, answer:

```text
who writes the state?
how does it escalate and de-escalate?
how does it expire or recover?
who can audit or correct a false positive?
what input can forge, bypass, or weaponize it?
```

Do not assume one "happy path" covers the lifecycle. Test repeated triggers, escalation, expiration, manual correction, and spoofed sources. If the feature can lock out legitimate automated clients, inventory those clients first.
