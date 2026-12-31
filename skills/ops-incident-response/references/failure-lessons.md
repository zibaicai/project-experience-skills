# Failure Lessons

"Verified" means the source project's repository history or operational docs directly support the rule or change. "Field-reported" means the incident comes from project experience but its logs were not archived; treat it as a cautionary pattern to confirm against the target system.

## Release is a transaction, not a copy

**Context:** The early release flow copied files over the live application and treated a fixed sleep followed by one request as success. A failed start could leave production on a half-applied version with no reliable rollback. The release path was later hardened.

**Failure mode:** There was no defined state boundary between old and new, no artifact/content validation, no polling for readiness, and no tested rollback.

**Repair:** Use immutable versions or a staging copy, verify the artifact/runtime set, perform an atomic switch, poll real health, and retain the previous version for rollback. Validate with a documented check and service logs.

**Why it happens:** Copying files feels simple, so teams skip the state transition. A fixed sleep encodes an assumption about startup time; a single request tests only that moment.

**Transferable rule:** For every production change, define begin/commit/rollback. If traffic can observe an intermediate state, the operation is not atomic. Write the rollback path before the release.

**Boundaries:** Local development, immutable data migrations, and non-service artifacts need different transaction designs. Do not run destructive rollback drills on production without a risk plan.

**Verification:** On staging/an approved safe environment, simulate a bad artifact and confirm health failure and rollback. Confirm which checks ran: artifact validation, atomic switch, polling, and post-switch logs.

**Evidence:** Verified from repository release-hardening history and operations docs.

## Build output is not always the runnable artifact set

**Context:** A build completed and was uploaded, but the deployed site served bare HTML without required styles or static assets. The framework's minimal/standalone output did not include every runtime directory the server needed.

**Failure mode:** The deployment treated a build directory as the full runtime set. Static resources, public files, or the chosen entry point were omitted. Build success was reported as deployment success.

**Repair:** Define an explicit runtime set and validate it before/after upload. Include generated static assets, public assets, and entry/service files. Update the list when the framework changes. Verify with a real request in a clean environment.

**Why it happens:** Modern build tools optimize for minimal artifacts. Each framework has its own concept of standalone output, and a build tool is not a deployment contract.

**Transferable rule:** Deployment code should own a tested "complete runtime set" manifest, not assume every build output is self-contained.

**Boundaries:** Static projects still need a content manifest, just in a different shape. Container images still need runtime entrypoint/asset validation; "image built" is not "service works".

**Verification:** Start from a clean artifact directory, not the developer cache. Check CSS/static file requests, key routes/APIs, process/service startup, and logs. Missing assets should fail the release gate if the project defines one.

**Evidence:** Field-reported from the source project; operational documentation describes the build/runtime gap.

## Automated defenses can block your own automation

**Context:** Automated tests or monitoring generated repeated 4xx responses against a protected surface. The security layer could not distinguish that automation from a scanner. In a related trust-chain failure, a source address was parsed from a header that a client could spoof.

**Failure mode:** A test or monitor could be blocked, paged, or self-locked-out. A spoofed value could cause a ban or rate-limit decision against the wrong identity.

**Repair:** Inventory the project's automated clients, identify the credentials/allow-listing they should use, and skip protected paths when credentials are unavailable. Derive security decisions only from trusted network layers and verify every hop in the header chain. Add a safe test/allowlist path that does not weaken protection for anonymous traffic.

**Why it happens:** Tests and monitors are written for functionality, not for how a defense will interpret their traffic. Header values that look authoritative are often client-controlled.

**Transferable rule:** Before enabling a defense, list your own bots, tests, monitors, and CI and check how they will be classified. Draw the trust chain for every source-identity input.

**Boundaries:** Fixed egress addresses and authenticated clients still need monitoring. Rate limits and ban policies still apply; the goal is to avoid false positives without weakening the protection.

**Verification:** Compare ban/rate-limit state before and after a test run. Confirm owned automation does not add entries. Send requests with spoofed headers and confirm they cannot create or alter security state.

**Evidence:** Field-reported from the source project; repository documentation records the risk and test boundary.

## Stateful security features need a lifecycle review

**Context:** A blocking/banning feature was built incrementally. Later review found holes across the lifecycle: source identity could be forged, a permanent block could be downgraded when a temporary rule fired, and operators lacked enough information to audit or correct false positives.

**Failure mode:** The feature handled only the initial write path. Later state transitions could weaken a stronger control; responsive actions could be blocked; and operators could not safely investigate individual cases.

**Repair:** Define the state machine and its monotonicity rules explicitly. Derive identity from trusted inputs. Preserve escalation direction, expiry semantics, and audit information. Add an operator-facing view with enough evidence to correct mistakes.

**Why it happens:** Security features are often delivered as "block action works" rather than as a stateful workflow. Dangerous transitions only occur on repeated or reactivated events, which the happy-path demo misses.

**Transferable rule:** Review a stateful security feature across five questions: who writes state, how it escalates/de-escalates, how it expires, how it is audited/corrected, and how it can be forged or bypassed.

**Boundaries:** Not every security feature has all five dimensions; the review still forces the relevant ones to be named. Read-only logging does not need downgrade semantics, but it still needs access control and retention.

**Verification:** Test sequences, not just single actions: permanent then temporary trigger; expiry/recovery; manual correction; spoofed source; unauthenticated access; audit visibility. Confirm the stronger control never silently weakens.

**Evidence:** Field-reported from the source project's security-feature review.

## Diagnostic commands can bypass file permissions by printing secrets

**Context:** A secret was stored in service configuration in a form that a standard inspection command printed in full. An operator pasted the raw output into a session/log. The file itself was access-restricted, but the diagnostic path re-exposed the value.

**Failure mode:** Secret-management reviews considered file permissions and ignored output channels: service-manager unit dumps, process environments, config dumps, logs, crash dumps, and build output. The value reached a lower-trust medium.

**Repair:** Move secrets to an appropriate secret store or restricted environment file referenced by the service, and ensure diagnostic commands cannot print the raw value. Rotate/disable the exposed secret and check for misuse. Treat the old value as compromised even if it was "only in an internal log".

**Why it happens:** Read access is necessary for operating the service; printing raw configuration is convenient. The existence of a legitimate diagnostic path defeats the assumption that restrictive file permissions make copying impossible.

**Transferable rule:** For every secret, enumerate every path that outputs or exposes its value. Do not paste unfiltered system/configuration output into chat, issue trackers, logs, or build artifacts.

**Boundaries:** An operator with sufficient privileges may always be able to read a secret; the rule is about avoiding unnecessary copies to lower-trust outputs and responding correctly when one occurs. Hiding a deletion from a local log does not fix a leaked credential.

**Verification:** Check the output of common diagnostic commands for secret values. Confirm restricted configuration ownership/permissions. After rotation, verify the old value fails and services consume the new value. Record the exposure and remediation.

**Evidence:** Field-reported from the source project's incident-response and diagnostic notes; operational docs explicitly warn about raw service-manager output.

## Unit metadata warnings are not application failures

**Context:** After a service restart, the service manager reported that a unit file on disk had changed. The warning was treated as an application-start failure until logs showed the running metadata was stale.

**Failure mode:** Control-plane metadata drift and application failure look similar after restart. Time was spent debugging the wrong layer.

**Repair:** Inspect service status and application logs; reload the service manager when unit metadata changed, in an appropriate window; then re-check real health. Do not use a command's exit text as proof of application health.

**Why it happens:** Two different states both present as "restart did not match configuration". Relying on command echo instead of component logs leads to wrong-layer debugging.

**Transferable rule:** Classify runtime anomalies first: control-plane/metadata state or data-plane/application failure. Use the component's own health signal to decide.

**Boundaries:** Reloading metadata does not fix an application bug, and a data-plane restart does not load changed service metadata. The two actions are distinct.

**Verification:** Confirm metadata was reloaded, process state is correct, health probe returns healthy, and logs contain no startup errors. Keep a maintenance-safe reload procedure.

**Evidence:** Field-reported from source-project diagnostics; operational documentation records the control-plane warning and handling.
