# Cinematic journeys and optional media

Use this guidance for the selected concept, not as a list of effects to add. A typography-led or illustrative website can meet the same quality bar as a photographic, 3D, or video-led one. The signature experience may start in the hero or appear later.

## Storyboard before implementation

Define the important beats in a short table or prose: scene purpose, starting composition, subject/camera change, text/action placement, transition to the next beat, and mobile/reduced-motion treatment. Choose the number of beats from the story. Do not impose three chapters or a fixed scroll length.

Describe behavior concretely. For example: “The camera approaches the opening while the frame turns; the headline clears the travel path; the next room becomes visible before the camera enters; the collection action remains available.” Specify relative scale, framing, timing and easing where they determine the effect. Values can change during visual refinement.

Give each transformation a reason: revealing a space, explaining construction, switching perspective, or connecting content. Contrast movement with moments of visual clarity. Persistent ambient motion can continue where appropriate, but do not compete with every major transition. Readability does not require suppressing the signature movement.

When combining two strong sections, decide what the first establishes and what the second adds. Preserve the approved art and interactions while adapting duplicated headlines, transition spacing, or secondary labels. Inspect the handoff itself: two attractive sections can still produce an awkward jump, repeated introduction, or exhausting scroll.

## Choose media from the intended behavior

| Medium | Useful when | Design consideration |
| --- | --- | --- |
| Typography, SVG, illustration, CSS | Identity comes from graphic rhythm, expressive lettering, tactile objects, or lightweight interaction | Design actual behavior and composition; do not add a model just to appear sophisticated |
| Photography | Realism, atmosphere, product detail, or a sense of place drives the experience | Compose crops, layers and perspective for all relevant sizes; keep meaningful text in the DOM |
| Real-time 3D | Visitors need changing viewpoints, material choices, lighting, dimensional transitions, or manipulation | Model and inspect the views the camera will expose; match visual ambition to achievable asset quality and performance |
| Video, when supplied or appropriate within the brief | Recorded or rendered motion carries detail or choreography better than runtime geometry | Choose ordinary playback, looping, or scroll control deliberately; a video file does not automatically justify scrubbing |
| Hybrid | Different media serve different parts of the story | Align framing, scale, lighting and timing at the handoff; avoid loading every heavy scene at once |

These are decision criteria, not required combinations. Use existing suitable assets where possible; do not require every project to provide files, commission footage, or include photography.

## Spatial choreography and 3D quality

- Use a coherent progress or scene-state model for related camera, target, subject, light and text changes. Independent clocks should serve genuinely independent ambient motion, not accidentally desynchronize one narrative.
- Define start, intermediate and end poses, including the camera's look target. Inspect the entire path for clipping through geometry, unintended roll, abrupt scale changes, empty frames and occluded controls. Separate scrolling progress from ambient time.
- If motion follows native scroll, make the story reversible and able to recover after fast scrolling, direct chapter jumps, refresh partway down, resize, and browser back. Do not let smoothing create a long catch-up after the visitor has left the section.
- Give the subject physical credibility appropriate to the style: silhouette, proportions, thickness, surface joins, plausible material response and lighting. A stylized treatment is valid when intentional. Do not describe crude placeholder geometry as photorealistic or production-quality merely because it is rendered in WebGL.
- Inspect assets at their actual display size and the closest planned camera view before expanding the implementation. Watch for visible faceting, intersecting parts, stretched textures, plastic-looking materials and missing surfaces revealed by the camera. Iterate the asset or change the rendering approach within scope when it cannot support the planned view.
- Carry visual relationships across media changes where relevant. A transition from an image into 3D benefits from matching viewpoint, scale, palette and light; otherwise design a deliberate editorial cut instead of implying seamless continuity.

## Optional video files

### Decide the role first

Inspect the available footage: subject, duration, dimensions, framing, opening/closing frames, motion, sound and any meaningful information embedded in the image. Choose a role such as a short ambient loop, a visitor-controlled film, an inter-section transition, or a scroll-driven sequence. Do not force every clip into the same role.

Keep essential headings, navigation and actions independent of video loading or playback. Supply captions or an equivalent text alternative when speech or other meaningful media content requires it. Decorative footage should not produce duplicate screen-reader content.

### Playback and delivery

- For decorative autoplay, use muted inline playback and expect playback to be refused or interrupted. Provide an intentional poster and a usable static composition. Never conceal the page behind an indefinite loading or autoplay gate.
- Keep sound opt-in. For a meaningful film, provide accessible play/pause, audio and relevant playback controls. Connect persistent decorative video to the site's motion control and reduced-motion policy; leave explicitly requested content playback under the visitor's control.
- Choose crops or alternate renditions for portrait, landscape and narrow screens based on the subject. Verify that focal points and overlays remain visible throughout the clip, not just on its poster. Use mobile-specific footage only when justified and available.
- Reserve the media's layout space, choose appropriate compression/resolution, and load footage according to its role and proximity. Avoid downloading several full-resolution background films before visitors can use the page. Pause offscreen/hidden decorative playback and clean up media listeners and resources.

### Scroll-controlled video, only when appropriate

- Use footage whose changing frames tell a useful story as visitors move forward or backward. Prototype seeking on the actual file before designing the whole website around smooth scrubbing; file encoding, seekability and device decoding affect the result.
- Map bounded progress to a valid time range after metadata is available. Coordinate video position with text and other scene changes. Avoid piling up seek requests or competing playback and seek loops; update at a cadence the device can sustain.
- Inspect slow scrubs, abrupt reversals, large scroll jumps, returning from another route/tab, and resizing. Check that the displayed frame catches up promptly and that the beginning/end do not flash blank.
- Choose a lighter encode, alternate playback behavior, or deliberate static/poster treatment when seeking is unreliable. Image sequences are another option only when their download and decoded-memory costs are justified and tested; they are not a mandatory replacement for video.
- Reduced motion should retain the story's useful content in a readable arrangement with selected stills or other appropriate media. Do not require a long scrub through an effectively frozen section to reach the rest of the website.

## Responsive composition and review

Design camera framing and text/control space together for wide desktop, portrait tablet, phone and short landscape conditions. Resizing the same desktop projection is often insufficient. Reserve space for the full moving subject and its alternate modes; do not make a signature model insignificant just to avoid a collision.

Check sticky-stage height against the actual usable viewport, including the header and controls. A large minimum height can hide chapter navigation on short landscape screens. Watch for competing sticky containers and abrupt layout jumps when pausing, changing orientation or leaving a scene.

Keyboard users must be able to reach meaningful actions without traversing invisible scene controls. Keep inactive layers out of interaction and accessibility order when appropriate; essential content still needs a complete reduced-motion alternative. Optional chapter controls should move through the story predictably and never delay ordinary navigation.

Judge the result as a website: visual impact, readable hierarchy, scene continuity, a clear next action, complete internal pages, and performance under tested conditions. A polished demonstration or hero alone does not establish working routes, reliable controls, or mobile quality.

## Provenance and limits of the lesson

These are general engineering and storytelling principles, not an instruction to reuse a previous project or showcase composition. Use fresh Awwwards and MotionSites research for each new creative direction. Inspect any user-supplied video before drawing specific conclusions; do not infer commercial value, universal usability, or a guaranteed visual impact from a showcase.
