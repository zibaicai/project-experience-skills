# Design Decisions

These patterns capture decisions that reduced long-term change cost. They are explained with their constraints and trade-offs so you can judge whether they fit. Project-specific architecture, ADRs, and tests override them.

## Separate access surfaces without duplicating the UI

**Situation:** The same resources are shown in different access contexts, such as a public view and a logged-in management view. Access rules, caching, and URL semantics differ, but the visual presentation is largely shared.

**Options and trade-offs:**

```text
copy the UI for each surface      -> fast initially, visual and behavior drift later
share UI but duplicate requests   -> still two state machines with different rules
separate access routes/data,
share presentation components     -> clearer security/cache boundaries, one shared contract
```

**Decision:** Separate the routes, data scopes, caching rules, and server-side authorization. Reuse the shared directory/list/card UI. The presentation component may receive different data, state, permissions, links, and toolbar actions. Enforce filtering and access in the service layer.

**Why it works:** Access and caching are boundary decisions, so they belong at the route/server boundary. Presentation reuse does not require sharing the security model.

**Consequences and risks:** The shared component must define which differences are data/state and which are true layout variants. Duplicating routes adds surface area, so each route needs explicit tests for unauthorized and cross-user access. Changing the permission model later means updating both the contract and the ADR.

**Use when / avoid:** Use when the same resources require different visibility or access scopes but a common presentation. Avoid if the reading model, interaction model, or core data shape is fundamentally different; in that case share primitives but not the whole page skeleton.

**Check:** Public responses contain only public data; private requests are authorized on the server; private responses are not publicly cached; a data/filter/mode change does not unexpectedly change the shared layout; authorization and caching tests cover all roles and ownership cases.

**Evidence:** Documented architecture decision and public/management routing rules from the source project.

## Keep external variability behind adapters

**Situation:** Data comes from multiple external sources whose structures, media locations, or rendering rules differ. Letting those differences reach the UI spreads source-specific conditionals through presentation code.

**Options and trade-offs:** Source-specific parsing in each consumer is quick but duplicated and fragile. A broad normalizer without source-specific parsing loses information. A per-source adapter feeding a common model isolates variability and gives each integration a testable boundary.

**Decision:** `external payload → source adapter → normalized domain object → domain service → presentation`. Platform-specific logic stays in the adapter. Normalize content and media into the domain's representation; default imported content to a non-public draft until a human reviews it.

**Why it works:** External changes then affect one adapter rather than the presentation and business layers. A conservative import default prevents accidental publication of untrusted or poorly parsed content.

**Consequences and risks:** Each adapter needs ownership and test samples. A common model that is too narrow discards useful data; one that is too broad leaks provider concepts. Adapter boundaries do not remove the need for validation and safe defaults.

**Use when / avoid:** Use when several variable sources or providers feed one core model, including import pipelines and provider integrations. A single fixed source with no variation may not justify an adapter layer; do not add layers purely for symmetry.

**Check:** Presentation code contains no provider-specific branches; a new provider requires only an adapter and test samples; imported media and links are normalized; the default state is non-public; failing adapters do not publish partial records.

**Evidence:** Documented architecture decision for an import-adapter pipeline.

## Share primitives, not incompatible page skeletons

**Situation:** Several modules use similar cards, buttons, and visual tokens, but their content model, reading layout, or interaction model differs. Duplicating all styling causes drift; forcing everything through one component causes branches and opaque contract changes.

**Options and trade-offs:**

```text
force all modules through one component   -> fewer components, unclear semantics, fragile options
copy DOM and CSS per module              -> local freedom, visual/behavior drift
share low-level primitives, compose per
module/page                              -> some intentional duplication, clear ownership
```

**Decision:** Reuse when semantics and layout contract match. Share low-level primitives, tokens, types, and utilities across different modules. Keep separate page or reading shells when the semantic or interaction model differs. If a single component remains, `mode` may change data scope, filters, state, permissions, headings, links, or toolbar actions; it must not silently change geometry, line height, text height, meta/tag placement, or grid. Name layout variants explicitly.

**Why it works:** The reuse boundary follows meaning, not visual similarity alone. Explicit variants make the contract reviewable; a mode that changes layout hides a second design inside a data option.

**Consequences and risks:** There will be more components than in an aggressively DRY design. Shared primitives still need an owner and tests. Review should catch copy-pasted DOM/CSS and catch a variant that was implemented as a hidden mode.

**Use when / avoid:** Use for component systems, card/list renderers, and shared design systems. Prototypes may defer the split; do not pre-create abstractions for hypothetical future uses.

**Check:** Every shared component has one canonical owner; two callers with the same semantics use the same renderer; different layout models use explicit variants; changing data/filter/state does not move geometry; contract or visual checks cover the affected callers.

**Evidence:** Documented reuse and mode/layout rules from the source project.

## Let real constraints drive architecture complexity

**Situation:** A codebase can accumulate abstractions, layers, and infrastructure for hypothetical scale. Each extra moving part adds deployment, debugging, and consistency costs. At the same time, a clear boundary between UI, application logic, and external providers is valuable.

**Options and trade-offs:** A small modular monolith is easier to run and debug, but demands strong internal boundaries. Distributed services enable independent scaling and ownership, but add network, deployment, observability, and data consistency work. The correct choice depends on actual coupling, team boundaries, and load, not on whether a diagram looks sophisticated.

**Decision:** Add boundaries where they separate real responsibilities or contain real variability. A simple default can be layered UI → application/composition → primitives, and controller → service → repository behind it, with adapters around external systems. Avoid adding microservices, message queues, or complex state machines merely to appear architectural. Revisit when independent deployment, scaling, or team ownership becomes a real requirement.

**Why it works:** Architecture should reduce the cost of change. A simpler topology with explicit boundaries is easier to reason about than prematurely distributed complexity, while the boundaries preserve a path to later separation.

**Consequences and risks:** A modular monolith can become a ball of mud if import rules, ownership, and contracts are not enforced. Independent scaling or release cadence may eventually justify a split. Decisions should be recorded so the current structure is explained by constraints rather than inertia.

**Use when / avoid:** Use for technology and architecture selection in small to medium projects with limited operational capacity, and for reviewing speculative abstraction. Do not use it to reject a distributed design that has a concrete scaling, isolation, compliance, or team-boundary requirement.

**Check:** Every new layer or service names the variation it isolates; dependency direction is explicit and testable; new operational components have an owner and a failure/rollback plan; the decision record explains the alternatives and the conditions under which it should be revisited.

**Evidence:** Documented architecture philosophy and dependency principles from the source project.

## Give every rule an enforcement path

**Situation:** Shared contracts drift even when the rule is written down. A local change that "just fixes one page" can bypass a shared renderer, change fixed geometry, or introduce a second implementation. A rule with no feedback loop is merely a reminder.

**Decision:** Keep four layers distinct:

```text
hard rules         what is forbidden, including concrete forbidden forms
rationale / ADR    why this choice exists, alternatives, consequences
workflow / skill   what to read and check before editing; when to stop
enforcement        machine checks, tests, visual baselines, or explicit human review
```

For every rule, answer: **what executes it?** A rule that cannot be executed should be labeled a reminder and trusted less. Machine-checkable constraints belong in checks; judgment-based constraints need an explicit review checklist. Do not convert every heuristic into a hard rule, because exceptions will be misclassified.

**Why it works:** Documents prevent ignorance; checks and review prevent recurrence under delivery pressure. Separating rationale from enforcement lets the project update one without pretending the others changed.

**Consequences and risks:** Checks themselves drift and need ownership. Some contracts need multiple forms of evidence: a source check may guard a structure, while a visual check is required for rendered behavior. A passing static check does not validate the CSS cascade, responsiveness, or runtime states.

**Use when / avoid:** Use in long-lived projects and shared component/API contracts. Early prototypes may use lighter review, but a contract that becomes authoritative should get an enforcement path.

**Check:** For each rule, identify its execution mechanism; shared-contract changes run existing contract checks and visual/manual coverage where available; enforcement failures are investigated rather than bypassed; manual checks state their coverage limits.

**Evidence:** Documented rule layering and a working contract-check/ADR structure from the source project.
