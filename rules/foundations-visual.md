# Foundations and Visual Design Rules

Use this file for color, layout, typography, materials, motion, icons, app icons, SF Symbols, writing, and visual hierarchy.

## Current design principles

Use the current HIG design principles as the top-level review lens:

- Purpose: the UI should serve a meaningful user goal and focus on the product’s core value.
- Agency: people should remain informed, in control, free to explore, and able to recover from mistakes.
- Responsibility: privacy, safety, permissions, and data use should be transparent and in people’s best interest.
- Familiarity: build on established physical and digital patterns, and keep visual and interaction behavior consistent.
- Flexibility: adapt across devices, contexts, input methods, accessibility needs, localization, and platform conventions.
- Simplicity: remove what isn’t necessary, use concise wording, and establish clear hierarchy.
- Craft: polish visual detail, animation, wording, audio, reliability, and performance.
- Delight: create satisfying moments without letting decoration distract from the task.

## Color

- Prefer system colors and semantic dynamic colors.
- Avoid hard-coded system color values.
- Provide light, dark, and increased-contrast variants for custom colors.
- Do not use the same color to mean different things.
- Do not rely only on color to communicate state, meaning, or interactivity.
- Test color under light, dark, increased contrast, different lighting, True Tone, display profiles, and Liquid Glass contexts.
- For Liquid Glass, apply color sparingly. Use background tint for primary actions rather than coloring every label or symbol.
- If content is colorful, prefer monochrome toolbar/tab labels or a clearly differentiated accent color.

## Layout

- Separate controls and content clearly.
- Extend content to the screen or window edges where appropriate, because controls and navigation now float above content.
- Use `backgroundExtensionEffect()` or platform equivalents to visually extend media under sidebars or inspectors without placing important content under them.
- Group related items with spacing, backgrounds, materials, or separators, but keep content and controls distinct.
- Give essential information enough space.
- Respect safe areas, margins, guides, Dynamic Island, camera housings, rounded corners, tab bars, toolbars, sidebars, and inspectors.
- Support Dynamic Type, localization, right-to-left layout, window resizing, rotation, external displays, Display Zoom, and common iPad window sizes.
- On iOS, avoid full-width buttons unless they harmonize with hardware curvature and safe-area margins.
- On macOS, avoid placing critical controls at the bottom edge of a window.

## Typography

- Prefer semantic text styles over fixed sizes.
- Support Dynamic Type and emphasized weights where relevant.
- Avoid clipping or truncating essential information at larger accessibility sizes.
- Use hierarchy through style, weight, spacing, and alignment before adding decoration.
- In current design-system reviews, check whether important titles, alerts, onboarding text, and snippet content use enough weight and alignment for readability without relying on custom fixed sizes.

## Motion

- Use motion purposefully to clarify feedback, cause-effect, state, or spatial continuity.
- Do not add motion for its own sake.
- Make motion optional and respect Reduce Motion.
- Avoid frequent custom animations that slow repeated interactions.
- Let people cancel or interrupt motion where possible.
- In visionOS, avoid motion near the edge of the field of view, avoid large moving objects that make people feel unstable, and consider fades when relocating objects.
- Use SF Symbol animations where they clarify state or feedback.
- Liquid Glass motion should feel tactile and responsive, not heavy or distracting.
- For Liquid Glass and new-system interactions, prefer motion that preserves spatial continuity between source control and presented content.

## Icons and SF Symbols

- Prefer SF Symbols for standard actions.
- Use familiar symbols for familiar actions.
- Use labels when a symbol is ambiguous.
- Keep symbol style, weight, and rendering consistent with surrounding text and controls.
- Use SF Symbols 7 guidance for Draw animations and gradient rendering when relevant.
- Do not use custom outlined symbol borders in toolbars when the system container and hover/selection states already provide affordance.

## App icons

- For the new design, icons should be layered and optically balanced across supported platforms.
- Use Icon Composer for layered icons and preview light, dark, clear, and tinted appearances where supported.
- Let the system apply masking, blur, reflection, refraction, shadow, and highlights; don’t bake these effects into the source artwork.
- Keep important elements centered to avoid clipping in updated grids and masks.
- Check icon clarity in default, dark, clear, and tinted appearances, and across iPhone, iPad, Mac, and Apple Watch when the app supports those platforms.

## Writing

- Use concise labels.
- Prefer verbs for actions.
- Avoid generic confirmation labels like `OK` when a specific action label is available.
- Keep toolbar and tab labels short.
- For App Intents, Siri, Shortcuts, and snippets, make dialogue and visual content align without duplicating unnecessary text.

## Severity

- `必须改`: Essential text unreadable; state indicated only by color; layout violates safe areas; motion causes likely discomfort; icon/action meaning is dangerously ambiguous.
- `建议改`: Hardcoded colors or font sizes; weak hierarchy; too much color on Liquid Glass; poor Dynamic Type resilience.
- `可优化`: Improve spacing, alignment, symbol consistency, app icon layering, writing clarity, or subtle motion.
