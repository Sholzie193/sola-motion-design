# Motion engineering and browser review

Use the sections relevant to the chosen stack and observed issue. These are lessons from the reference projects, not a requirement to add every technique.

## Motion impact review

For a new design or substantial motion revision, assess expressive success separately from functional correctness. A renderer running, a drag control working, or a cap opening proves implementation, not that the requested visual impact has been achieved.

- Describe the defining event as a visitor would experience it: its starting state, meaningful change, and resulting composition. If the description is mostly “fades in,” “zooms slightly,” or “floats,” revisit whether the result meets an explicitly bold brief.
- Follow the ordinary arrival and browsing path. Is the motion identity evident without hunting for it? Does an invited interaction produce a visible, satisfying response at the displayed size? A later centerpiece is valid; its placement should serve the experience rather than conceal the only expressive moment.
- Compare moving and paused states, then compare the motion's scale, pacing, and transformation with the relevant observed references. Judge whether motion meaningfully shapes the experience; do not substitute animation counts, library choice, screenshots, or marketing adjectives for that assessment. The paused state must still be complete and usable.
- Check relationships where the concept calls for them: subject, light, camera, typography, and section handoffs should support the same event. An isolated interaction may be enough when it is compelling; surrounding elements do not all need to move, and scenes do not all need to connect.

If the result is underwhelming, revise choreography, composition, placement, or interaction response before adding decorative loops. When performance or accessibility constrains the implementation, adapt the medium and composition to retain the defining idea, and provide the appropriate reduced-motion alternative. Do not rationalize a diluted result as inherently “premium,” or claim impact was verified when browser access prevented observation.

## Frame timing and animation lifecycle

Initialize time on the first animation frame, or clamp elapsed time at both ends. An RAF timestamp can be earlier than a separately initialized `performance.now()` value. A negative delta passed into path sampling can stop an otherwise healthy animation.

```js
let previousTime;
function frame(now) {
  const dt = previousTime === undefined
    ? 0
    : Math.max(0, Math.min((now - previousTime) / 1000, 0.04));
  previousTime = now;
  // Advance animation using dt in seconds; schedule through the owner.
}
const wrap01 = value => ((value % 1) + 1) % 1;
```

The upper bound is an example simulation safeguard, not a universal timing rule. Use a suitable timestep for the effect, wrap cyclic parameters safely, and reset time when resuming so a hidden tab does not cause a giant jump.

Give each scene one clear lifecycle owner. Cancel RAF, disconnect observers, remove listeners, and dispose resources the scene owns on teardown. Release the renderer/context when appropriate; do not dispose resources shared with another live scene. Verify repeated navigation, resizing, and pause/resume rather than testing only a fresh load.

Pause unnecessary rendering when offscreen or the document is hidden. Render a stable paused composition. Interactive controls such as material sliders still need to request an updated frame while ambient motion is paused. Keep parameter updates separate from full scene reconstruction.

## Rendering and input

- Size a renderer from its layout box (`clientWidth`/`clientHeight`), not a perspective-transformed bounding rectangle. Observe the actual container and avoid resize feedback loops.
- Bound pixel ratio and geometry complexity according to measured performance and visual needs. Prefer transform/material updates over rebuilding geometry each frame.
- Load large graphics code and assets deliberately; reserve layout space and show a coherent fallback if WebGL is unavailable. Do not require canvas rendering for the site's essential content or navigation.
- Keep DOM headings and controls semantically usable above/around decorative canvas. A decorative overlay should not intercept clicks; enable pointer handling only where interaction requires it.
- Distinguish horizontal object dragging from vertical page scrolling. Use an appropriate `touch-action`, pointer capture where needed, and handle cancellation. Avoid blanket `preventDefault()` on the page.
- Respect reduced motion initially; any explicit user override must be understandable. Pause controls need an accessible label/state and must stop all persistent decorative motion they promise to control.

## Text, art, and responsive geometry

Separate layout responsibility from visual transformation. A flow spacer or grid area can reserve room while an independent art layer rotates/translates. Size for the complete motion envelope and the widest alternate scene, not only the starting frame.

Check heading glyph overhangs, line height, letter spacing, stroke extents, scale, and ancestors' overflow rules. Add actual space where needed. For foreground outline text, specify a visible stroke color; transparent `currentColor` can silently make the outline disappear. Duplicated decorative heading layers should be hidden from assistive technology so the real heading is announced once.

Text and art can overlap intentionally when contrast and timing make the words readable. For a repeating reveal, verify that the meaningful heading is discoverable promptly and that a paused/reduced-motion state remains readable. Never make the visitor wait through an extended cycle to identify the site or find a control.

Avoid percentage row gaps in intrinsically sized/auto-height grids when they produce unexpected overflow. Use suitable fixed or fluid lengths for row gaps and separate row/column gap values when needed. This caused real form/footer collisions in the earlier work; investigate it when symptoms match rather than replacing all grids.

## Navigation and functional continuity

Keep click response immediate. A decorative route transition can run concurrently with navigation; it should not impose an artificial delay. Use the existing framework's routing/prefetch facilities where appropriate, and preserve browser back behavior and scroll expectations.

For a header that hides while scrolling down, track direction with appropriate tolerance, force visibility near the top, and reset state after route/menu changes. Test on mobile with short scroll reversals, long pages, and the browser's changing toolbar height. A stable sticky header is also valid if it fits the brief.

Menus need visible focus, coherent tab order, a close action, and focus restoration. Forms should have usable labels, errors, and success states. Test cart, saved items, search, booking/demo flows, and other implemented features rather than assuming motion work leaves them intact.

## Review sequence

1. Load the route and confirm assets/hydration are ready. Inspect its starting composition and a later frame; a screenshot alone cannot establish whether motion works.
2. Observe a complete repeat or representative interaction, including maximum rotations and alternate modes. Verify readable text and reachable controls throughout.
   For a cinematic journey, inspect the handoffs between scenes, slow and fast scrolling in both directions, direct chapter jumps, and entry partway through the page. For video, also verify poster/loading behavior, refused or interrupted playback, and seeking if implemented. Use [cinematic journeys and optional media](cinematic-journeys-and-media.md) for the relevant mode-specific decisions.
3. Exercise pointer, keyboard, and available touch input; pause/resume and reduced motion; navigate away/back and resize. Watch for stopped animation, lost context, duplicate loops, or incorrect dimensions.
4. Inspect narrow phones (for example 320 and 390 CSS px), tablet sizes (for example 768 and 1024), and wider desktops (for example 1440), adding landscape and widths around actual breakpoints. These are starting examples, not a universal checklist of supported devices.
5. Review below the hero and on representative internal pages: long button labels, wrapped tabs, form rows, card actions, footer columns, drawers, and empty/error states. Check horizontal overflow and zoomed text.
6. Run relevant build/type/lint checks already used by the project. Re-test changed behavior, then stop broadening checks unless a new failure or unresolved concern warrants it.
7. When deployment is in scope, inspect the deployed result and public access as available. Report actual tested conditions and distinguish emulation from real hardware.

Use browser tooling according to its applicable skill and environment rules. Do not bypass an unavailable browser with an unauthorized automation surface or claim visual verification from source inspection. If blocked, document the limitation while completing other authorized work.
