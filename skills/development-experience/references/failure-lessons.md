# Failure Lessons

Each case records a concrete failure pattern, its cause, and the check that reduces recurrence. "Verified" means the source project has repository documentation or history for the behavior. "Field-reported" means the incident comes from project experience but its detailed logs were not archived; treat it as a warning to verify, not as a quantified finding.

## A duplicate field silently overrides the user's choice

**Context:** A save operation assembled a request object from form state, but the object contained the visibility key twice. A later hard-coded public value won at runtime. The normal build completed; the separate type-check command could have caught the duplicate object key.

**Failure mode:** The UI showed one value, the payload sent another, and the saved record could become public unexpectedly. Build success was mistaken for type safety, and the duplicate property was easy to miss in review.

**Repair:** Remove the hard-coded override and let the user-selected value flow through once. Add the separate type check to the required verification list. Return a type error to the caller where a response contract is incomplete.

**Why it happens:** JavaScript object literals permit duplicate keys; the last assignment wins. A build command and a type-check command have different jobs. Without the type check in the real verification path, a silent precedence rule becomes a business decision.

**Transferable rule:** Never restate a domain field with a default constant in the middle of payload assembly. Make the form-to-payload path singular. If a type check is required, run and report it separately; a build passing is not enough.

**Boundaries:** Type checks catch duplicate keys and missing fields, not every wrong-but-valid type or runtime permission issue. Add a behavioral check for the saved value and its public visibility.

**Verification:** Run the project's type check and build. Save a private/draft record and inspect the payload, persisted result, and public API. Verify that public output still excludes it. A type check alone does not prove runtime confidentiality.

**Evidence:** Verified from repository history and documented verification scope.

## One field, two consumers, two meanings

**Context:** A media field was consumed by two players. One player passed it directly as an audio source; another resolved the real media URL from an identifier. The stored value was a webpage URL, so one path worked while the other failed.

**Failure mode:** The same "play address" field held different semantics depending on the path. A working path masked the bad data; only the other path exposed the bug.

**Repair:** Normalize by source and identifier at the data boundary into a real media URL. Keep the webpage URL for navigation. Make the field's meaning explicit instead of letting consumers reinterpret it.

**Why it happens:** When no single contract defines a field, each new consumer interprets legacy data locally. A "working" consumer can hide the ambiguity indefinitely.

**Transferable rule:** When the same data works on one path and fails on another, suspect inconsistent field semantics before assuming a local UI bug. Normalize once at the producer/import boundary.

**Boundaries:** This applies to fields with multiple consumers or representations. Do not add a normalization layer for a single, well-defined field.

**Verification:** Inspect the final value used by each consumer. Confirm media responses are really media, not HTML. Exercise both paths with the same real record.

**Evidence:** Field-reported from the source project; detailed logs not normalized.

## A performance counter is not the user-visible symptom

**Context:** A trace showed frequent dropped-frame events, which suggested saturation. Another independent signal—frame interval distribution—showed no frames exceeding the threshold, and JS long tasks were small. The first explanation did not match the measured user-visible behavior.

**Failure mode:** The investigation optimized for a counter that included internal pipeline drops, not frames the user would notice. A plausible diagnosis could have led to stopping harmless animation work.

**Repair:** Change the hypothesis and the planned optimization direction. Use metrics that track the symptom: long frames, long tasks, input latency, or reproduced visual behavior, and verify them again after the change.

**Why it happens:** Instrumentation counters have internal semantics. A dramatic counter can include aborted work or pipeline drops that never became a visible frame. One proxy metric is not a causal explanation.

**Transferable rule:** Corroborate performance conclusions with at least two independent measurements; one must track user-visible behavior. When evidence contradicts a plausible hypothesis, update the hypothesis and the plan.

**Boundaries:** Some simple measurements can be sufficient when they directly represent the symptom. The rule is to avoid treating an opaque proxy as proof.

**Verification:** Record the symptom, viewport/device/conditions, and the two measurements. Re-run them after the fix; do not reuse the old trace as evidence.

**Evidence:** Field-reported from the source project; detailed trace not archived.

## Inherited project assets can carry obligations and old automation

**Context:** A project started from an upstream template and reused some early components. It inherited update/upgrade scripts that still referenced the upstream repository and an old layout, plus license and attribution obligations that were not documented in one place.

**Failure mode:** Old automation could overwrite local work if run. The code lineage and license obligations were unclear, which complicates later rewrite, redistribution, or commercial-use decisions.

**Repair:** Inventory and disable inherited automation that targets upstream code, read the license and attribution requirements, and record which parts are inherited, rewritten, or original. Keep the license and attribution files accurate.

**Why it happens:** When people copy code from a template, they often take its scripts, configuration, and documentation as a bundle without reviewing them separately.

**Transferable rule:** When adopting external code, audit three things before building on it: automation that can execute automatically, license/attribution obligations, and code lineage. Make upstream automation explicit and unable to silently target the local checkout.

**Boundaries:** A fully original project with no duplicated upstream code may not need a lineage inventory, but it still needs dependency-license review. License interpretation should be based on the actual license text, not only on code similarity.

**Verification:** Confirm no stale upstream automation remains; check license/NOTICE/README attribution; retain and update the provenance inventory when importing more code.

**Evidence:** Repository license, attribution, and source-record changes verified; the audit process is field-reported.

## Default assets are code; service dependencies are product features

**Context:** Default images and icons were loaded from an external image host. User uploads legitimately depended on an upload service. Treating both as "third-party URLs" would either keep the availability risk or remove an actual product capability.

**Failure mode:** When the external host failed, default page assets could 404. The product features that depended on external storage were a different risk category.

**Repair:** Self-host default resources and ship them with the application. Keep purposeful service dependencies behind explicit configuration and operational monitoring. Audit external URLs into resource, service, and removable categories.

**Why it happens:** Default values live in code but are often not treated as deployable artifacts. "Remove all third parties" is too blunt because some dependencies are the feature.

**Transferable rule:** Defaults are part of the release: same source, same artifact, same rollback. Functional external services need explicit ownership, configuration, and failure handling.

**Boundaries:** User uploads, large CDN assets, and specialized external services may remain external by design. Do not self-host large or dynamic content automatically.

**Verification:** Enumerate external URLs by category; block or simulate the asset host and confirm default pages still render; verify the release artifact contains self-hosted resources.

**Evidence:** Verified from source repository history and asset layout.

## A URL pathname is not a filesystem path

**Context:** A Node ESM script built a filesystem path from a URL pathname. On a machine with a non-ASCII user name, the generated path did not exist.

**Failure mode:** Path handling worked in ASCII development environments and failed only on some machines. The script depended on the current working directory and on URL string encoding coinciding with filesystem encoding.

**Repair:** Use the platform's URL-to-path conversion for the runtime, then resolve directories from the script's own location. Do not decode URL strings by hand or assume the working directory.

**Why it happens:** URL and filesystem path are different abstractions. ASCII paths can make them look interchangeable.

**Transferable rule:** Cross-platform scripts resolve their own paths with path APIs, not URL string manipulation. Treat a non-ASCII or space-containing path as a required test case.

**Boundaries:** Browser URL routing and in-memory web URLs are not filesystem paths. Use the corresponding API at the boundary.

**Verification:** Run the script from a different working directory and from a path containing non-ASCII characters and spaces. Confirm writes land relative to the script, not the caller.

**Evidence:** Current scripts use the platform path API; the failure context is field-reported.

## "Collapse on blur" must not destroy work in progress

**Context:** An input area was designed to expand on focus and collapse to a single line when focus left. The design assumed users were always in a neutral state, but a user can be halfway through typing.

**Failure mode:** A click outside could hide the text and the submit control while the draft still existed. The visual cleanliness gain was smaller than the risk of losing the user's work context.

**Repair:** Keep the expanded state while there is content or an active task. Only auto-collapse an empty/completed state. Cover this with an interaction test.

**Why it happens:** Auto-hide/collapse logic tends to optimize for the idle state. The in-progress states are where the user's work is.

**Transferable rule:** For any auto-collapse, auto-hide, or auto-exit behavior, enumerate in-progress states and ensure content and actions remain available until the task is finished or explicitly abandoned.

**Boundaries:** Transient confirmations, toasts, and content with no persistent draft may legitimately hide on blur/timeout. The risk depends on the cost of losing state.

**Verification:** Test "start typing → click outside/trigger timeout → draft and action remain visible." Also test the empty state collapses. Include focus/keyboard paths.

**Evidence:** Verified from source repository history; the pre-implementation risk analysis is field-reported.
