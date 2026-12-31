# Operations Norms

These are safety rules, not guarantees that the target environment is already compliant. Verify the current state and follow the project's runbook.

## A secret that appeared outside its trust boundary is compromised

**Rule:** Treat a secret as compromised once it has appeared in Git history, chat, a screenshot, a log, a build artifact, a diagnostic output, or any other lower-trust place. Disable or stop the old credential, rotate or recreate it, restart consumers, verify that the old value is rejected, and check for misuse. Deleting the visible copy is supplementary remediation, not a substitute.

**Why:** The attacker only needs one observation. Removing a copy cannot prove that no copy was read. Rotation is the action that makes the exposed value stop working.

**Enforcement:** Keep a credential inventory and a tested rotation path. Restrict who can read raw configuration. Redact diagnostic output. Check Git/artifacts/logs for accidental copies. Keep audit logs from before the exposure so misuse can be investigated.

**Boundaries:** A value that is clearly non-secret public configuration need not be rotated. If there is any uncertainty about secrecy, treat it as exposed. Do not rely on Git-history rewriting as the primary fix.

**Verification:** Old value fails; new value works; all consumers restarted; audit events are preserved; no residual copies in outputs/artifacts. For cloud keys, disabling stops new calls but does not prove prior calls were benign.

## Least privilege is per workload, not per person

**Rule:** Applications should run under their own identities or workload roles with only the permissions they need. Do not put long-lived master-account or broad administrative credentials on application servers or in deploy scripts. Use narrowly scoped authorization and, where available, short-lived workload credentials.

**Why:** A leaked credential's blast radius is its permission set. Per-workload identities limit what one compromised service can do and remove a category of long-lived secrets from disk.

**Enforcement:** Review cloud/OS identities and policies, including wildcards and inherited permissions. Prefer workload identities over static keys. Grant resource-level operations rather than account-wide admin. Document emergency access separately and revoke it after use.

**Boundaries:** Provisioning and break-glass operations may need elevated rights, but should be temporary, audited, and separate from the running service. A small project still benefits from separate runtime and deploy identities.

**Verification:** The application identity succeeds on required operations and is denied on out-of-scope resources. Long-lived high-privilege keys are absent from servers, code, and build artifacts. Unexpected resources and permission changes are visible in audit/billing data.

## Auditing precedes exposure

**Rule:** Enable the relevant provider/control-plane audit and resource-access logging before the application or resource is exposed to traffic. Preserve those logs for the incident window the project requires.

**Why:** The most important calls are often the ones just before an alert. Logging enabled afterward cannot recover them. Audit logs are also required to determine which credentials/resources were touched after a leak.

**Enforcement:** Treat logging as part of provisioning and release readiness. Restrict log access; protect retention; verify that the log destination is actually receiving events. Review whether source IP/action/resource/result data is present.

**Boundaries:** Not every log is security evidence. Application debug logs may be useful but may contain secrets; do not turn logging on so broadly that it copies sensitive values. Check retention and privacy obligations.

**Verification:** Confirm events appear for known test actions, long enough before production traffic to cover investigation needs. During an incident, record which periods and regions were reviewed and what remains unavailable.

## Remote access must have an independent path

**Rule:** Before changing SSH/network configuration, running an update that can restart network/SSH/database services, or restarting a host, confirm a second access path (console/workbench/serial/rescue) and an authorized plan. Do not assume the current session can recover the host.

**Why:** The operation can sever the channel carrying it. A remote system reachable only through the connection you are modifying has no recovery path if that change goes wrong.

**Enforcement:** Include a preflight check in the remote-operation runbook. List services that may be restarted. Prefer staged changes; test the out-of-band path in advance. Keep changes logged and avoid unreviewed bulk updates.

**Boundaries:** A read-only inspection does not need the same precautions. An operation that cannot restart connectivity may not need console access, though a host could still fail for unrelated reasons.

**Verification:** The secondary path is available and tested; the operation's restart potential is known; reconnect after the operation using the independent path if needed; inspect service state before retrying.

## Report only the verification that happened

**Rule:** State what commands/checks were actually run, their results, and what they do or do not prove. Missing prerequisites, skipped tests, and unavailable access are reported as gaps.

**Why:** A build, a status display, a key disabling, or an external HTTP probe each prove only a narrow thing. Treating them as universal proof can hide an outage or an unreviewed audit history.

**Enforcement:** Record commands, targets, results, and unverified portions. Distinguish a status view from proof that a release gate passed. Distinguish a stopped credential from evidence of prior use. Prefer read-only probes to verify state before and after changes.

**Boundaries:** Urgent incidents may require decisions before perfect visibility; document what was unknown at the time and what remains to verify. Do not fabricate a clean result to close an incident.

**Verification:** The report contains the actual checks, command results, timestamp/target, missing access, and the remaining uncertainty. If verification was unsafe in production, state that it was skipped and why.
