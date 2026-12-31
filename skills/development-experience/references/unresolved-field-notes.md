# Unresolved Field Notes

These are reported symptoms and candidate explanations kept for investigation. They are **not verified rules**. The source project's authoritative production notes still mark these items as pending or hypothesis, and the current implementation may have changed since the report. Use them to design reproductions and diagnostics, not to assert a root cause.

Do not cite this file as evidence that a cause is confirmed. If a project reproduces one of these issues and identifies the real cause, record the reproduction and fix in that project's authoritative documentation before promoting a rule.

## Possible multiple-opacity layers during a transition

**Reported symptom:** A page transition flickers repeatedly, or a glass effect appears briefly without blur, when several visual effects start together.

**Candidate factors:**

- a page-level opacity transition and card-level opacity/stagger running in the same perceived transition;
- a backdrop-filter/compositing layer that is not ready on the first painted frame;
- an empty data shell visible while the destination data is still loading;
- a background image that arrives after the splash/cover has disappeared.

**What is known:** At one source snapshot, the page transition itself had been reduced to a transform-only animation and some card view-entry animations still existed. A later source note still labels the multi-layer explanation as a hypothesis. Do not assume the same code remains in a target project.

**Diagnostic steps:**

1. Reproduce with a clearly recorded browser, viewport, cache state, data latency, and navigation path.
2. Enumerate every owner that modifies opacity, transform, filter, or backdrop-filter during the transition. Include page transitions, card entry animations, skeletons, and overlays.
3. Use a frame-by-frame recording or paint/compositing trace to distinguish opacity changes, delayed blur readiness, and content arriving late.
4. Remove or isolate one owner at a time. Do not add a compensating animation to hide another animation.
5. After a fix, repeat the same reproduction and record the remaining states.

**Possible rule if confirmed:** Assign entry feedback to one perceived transition layer. Within one transition, avoid stacking independent opacity starts; coordinate data, background, and cover timing explicitly. Preserve independent entry motion for genuinely independent surfaces such as modals or toasts.

## Possible viewport-width overflow on narrow screens

**Reported symptom:** A page can scroll horizontally by about a pixel at a narrow viewport, while a device-emulation overlay makes the page look almost fine.

**Candidate factors:** A root element using `100vw`/`w-screen`, scrollbar-width differences, subpixel rounding, fixed or absolutely positioned layers, a flex/grid child that cannot shrink, or a positioned overlay. The source project uses an `overflow-x: clip` mitigation on a root element; that is a mitigation, not proof of the cause.

**What is not established:** It is not confirmed that one viewport unit is the sole cause, that changing one root class removes the issue, or that the behavior is identical across mobile/desktop browsers. Do not state these as facts without reproducing them.

**Diagnostic steps:**

1. Record the viewport, device pixel ratio, browser, scrollbar behavior, and whether the page is at zoom.
2. Compare `documentElement.clientWidth` and `scrollWidth`.
3. Find elements whose bounding-box right edge exceeds the viewport. Include fixed/absolute/sticky layers and elements inside a scroll container.
4. Decide whether this is an actual oversized element, scrollbar/unit handling, or subpixel rounding. A blanket `overflow: hidden` can break sticky behavior and hides the wrong layer.
5. If a change is made, test narrow and wide layouts, overlays, sticky elements, and a scrollable child.

**Possible rule if confirmed:** Prefer layout widths derived from the available containing block for root containers, and add a regression check that knows the difference between a true overflow and subpixel rounding. Do not apply a blanket overflow rule without identifying the offending layer.

## Possible splash/content timing seam

**Reported symptom:** The first screen shows a hard cut, a brief flash, or content that is visible before/after the splash is ready.

**Candidate factors:** The splash fade and the content reveal are separate timelines; content is hidden only after client hydration; a background image loads after the cover disappears; the first paint occurs before the bootstrap/state decides which version to show.

**What is not established:** The source project's authoritative notes record this as reported but not reproduced in the relevant verification pass. Details may differ between a static-shell first paint and a hydrated application.

**Diagnostic steps:**

1. Use a fresh browser profile and cold cache. Disable accidental warm-cache effects; record the request waterfall and first paint.
2. Record a frame-by-frame video of first load with the splash, content, and background image.
3. Separate server/static first paint, hydration, CSS visibility toggles, and image load events.
4. Identify exactly when content becomes visible relative to the splash fade.
5. After changing timing, repeat with slow network and a background image that finishes late.

**Possible rule if confirmed:** Treat a splash/cover and the content reveal as one timeline. Coordinate the reveal point with the cover's fade, cache or preload critical imagery, and decide the first-paint visibility in initial CSS where necessary. Validate at least the cold-cache, slow-network, and cached cases.
