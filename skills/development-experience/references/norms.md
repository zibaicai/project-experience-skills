# Norms

These rules came from real contracts and failure modes. Apply a rule only where the corresponding capability exists. Project-specific rules take precedence.

## Authorization and visibility are server-side

**Rule:** Public APIs and pages return only public resources. Private resources require service-layer checks of role, ownership, and visibility. Hiding a button is a UX choice, not authorization. When saving a resource, preserve the visibility value the user selected; never overwrite it with a hard-coded public/private default.

**Why:** A client can be bypassed, cached, or outdated. If a default constant overrides domain state, the client, UI, and API have three different truths. See the duplicate-field failure lesson for a concrete manifestation.

**Enforcement:** Put ownership/visibility decisions in the service layer; construct save payloads from one source of state; test anonymous, wrong-user, privileged, public, and private cases. Review response payloads and public caches for private data.

**Boundaries:** Background jobs and internal tools still need an explicit data scope. Administrative roles do not silently waive ownership rules unless the contract says so. Public caches must never contain private objects.

**Check:** Save a private/draft object, then query it as an unrelated user and through the public API. It must not be visible. Confirm the request payload contains no duplicate or hard-coded visibility field.

## HTTP 401 and 403 have different actions

**Rule:** If the protocol uses HTTP semantics, treat 401 as unauthenticated or invalid/expired credentials: clear the invalid login state if appropriate. Treat 403 as authenticated but unauthorized: preserve the login state and display a permission error. Do not convert all non-success responses into a logout, and do not treat a 403 as permission to silently retry under another identity.

**Why:** Logging a user out on a permission failure destroys unrelated work and gives a false diagnosis. Hiding the real cause also turns authorization bugs into session bugs. The reverse error (returning 401 for an authenticated but unauthorized user) can cause confusing login loops.

**Enforcement:** Return the semantics from the server. Handle them distinctly in clients and tests. Verify the resulting UI state as well as the HTTP code.

**Boundaries:** This is specifically about HTTP authentication/authorization semantics. Other transports may model the distinction differently; keep the concepts separate even if their encoding differs.

**Check:** Exercise no token, invalid/expired token, valid login without permission, and authorized access. A 403 must not clear a valid session; a 401 must not masquerade as permission denied.

## Evidence types are not interchangeable

**Rule:** Record and report each verification layer separately. Static source checks, type checks, builds, unit/integration tests, runtime checks, and visual checks prove different things. A missing command or prerequisite is an unverified gap, not a passed check.

**Why:** A build can succeed without running a separate type check; type checks do not exercise authorization or rendering; source regex checks do not compute layout. When checks are conflated, a silent bug can pass every command that was reported.

**Enforcement:** Keep the real commands in project docs/CI. Include type checks in the required path when they cover a real gap. Have the change author report commands run, results, coverage, and missing prerequisites. Never turn a skipped visual test into "UI verified". Use staging/preview for live-browser checks when possible and avoid unauthenticated or invalid-cookie tests that can trip security rules.

**Boundaries:** Not every project needs every layer. When a layer is absent, name the gap rather than inventing a command or calling the remaining layers equivalent.

**Check:** The report names each command and result. Type checking is run separately where configured. Runtime-sensitive behavior gets behavioral tests, and visual changes get real visual/manual confirmation where available. Unverified parts are explicit.

## Style is owned by tokens and primitives

**Rule:** In a project with a design system, typography, color, spacing, radii, shadows, and repeated visual behavior come from its tokens and shared primitives. Pages compose. A page-local selector must not override shared geometry or duplicate a shared component's DOM/CSS. New visual requirements first ask: is this a token, a primitive, a composition, or an isolated one-off?

**Why:** Page-specific overrides win by selector order and silently bypass the component contract. The next change sees a different effective component on every page, so every fix is local and regressions multiply. Duplicate DOM/CSS creates the same result.

**Enforcement:** Use the project's token/style rules and checks. Review page CSS for high-specificity overrides, hard-coded visual values, and duplicated structures. If a shared contract must change, update the owner and documentation, then verify all callers.

**Boundaries:** Pages own composition and layout of their sections. One-off decorative styles are acceptable when documented and not overriding a shared contract. A project without a design system should keep styling local rather than inventing one to satisfy this rule.

**Check:** Search for page-specific effects that duplicate a primitive. Check that the shared geometry renders correctly across variants and affected callers. A static check is necessary but not a substitute for real visual confirmation.

## Architecture facts live in the repository

**Rule:** Long-lived facts about roles, authentication, resource visibility, public routes, caching, component layering, import flows, and deployment/recovery belong in repository entry docs, architecture docs, or ADRs. Chat logs and memory are leads, not authoritative sources.

**Why:** Chat is lost and can contain outdated assumptions. Future agents and contributors can only reliably honor what is in the repository. Hidden decisions are re-decided inconsistently and turn into drift.

**Enforcement:** Change architecture docs or add an ADR in the same change as the architecture change. Link from the repository entry instructions to the authority. Make skills index or excerpt rules; do not make them a second source of truth. When a skill conflicts with repository docs, stop and resolve the conflict.

**Boundaries:** Debug notes, measurements, and unreproduced hypotheses may remain working notes. They become project rules only after verification and an update to the authoritative record. Temporary project configuration is not architecture.

**Check:** An architecture-changing commit has the matching documentation change. A new session can locate the relevant rule from the repository alone. Expired hypotheses are marked or removed instead of silently becoming "known facts".

## Code style belongs to the project, not the skill

**Rule:** Use the project's formatter, linter, file layout, naming, and local idioms as the style authority. Match nearby code where no written rule exists. Do not bring a generic style preference into an unrelated change. When no convention/tooling exists and the work requires one, propose and document a local rule rather than encoding a universal style in this skill.

**Why:** Style consistency makes changes reviewable, while unrelated reformatting hides the real diff. Generic styles conflict across languages and teams, and a linter/format config is executable while prose is not.

**Enforcement:** Run the repository's format/lint commands when they exist. Keep functional and formatting-only changes separate unless the request explicitly includes cleanup. Add or update local config and documentation when introducing a convention.

**Boundaries:** If the project has no formatter/linter, do not invent or install one as part of an unrelated task. The skill should teach discovery and respect for local convention, not prescribe naming or formatting aesthetics.

**Check:** Confirm the relevant local commands and config were consulted; review diffs for unrelated style churn; state which lint/format commands ran and which were unavailable.
