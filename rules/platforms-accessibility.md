# Platforms and Accessibility Rules

Use this file for platform-specific design, accessibility, input methods, inclusion, privacy, and cross-device behavior.

## Platform fit

- iOS: prioritize focused, direct, touch-first flows; respect safe areas, Dynamic Island, and bottom navigation patterns.
- iPadOS: support resizable windows, multitasking, keyboard, pointer, tab/sidebar adaptation, menu bar, window controls, and large-canvas layouts.
- macOS: support windowing, keyboard shortcuts, menu bar conventions, toolbar customization, inspectors, and precise pointer input.
- watchOS: prioritize glanceability, short interactions, complications, Smart Stack, and large tap targets.
- tvOS: design for focus, remote input, overscan-safe layouts, and 10-foot readability.
- visionOS: design for spatial layout, gaze, pinch, depth, comfort, glass windows, hover, and physical surroundings.
- CarPlay: keep interactions extremely simple, glanceable, and driving-safe.

## visionOS and gaze input

- For reading or browsing scroll views in visionOS, consider Look to Scroll when the content benefits from comfortable hands-free scrolling.
- Do not use Look to Scroll for dense secondary panes, control-heavy surfaces, or views requiring fast precise scrolling.
- If one browsing view supports Look to Scroll, support it consistently across similar browsing views.
- Make scroll areas visually clear and generous; full-width or full-height scroll regions usually work better than ambiguous inset scroll regions.
- Remove custom parallax or scroll-position animations before enabling Look to Scroll if they could make eye-driven scrolling unpredictable.
- Account for the thicker visionOS scroll indicator when content uses tight margins.

## iPadOS 26 adaptation

- Test resizable windows across compact, medium, and expansive sizes; layout changes should be reversible and should preserve user context.
- Keep window controls from occluding toolbar items; prefer an in-line toolbar layout that accounts for the system controls.
- For document-based or file-opening workflows, avoid replacing existing context when multitasking is available; new documents should generally open in their own windows.
- Provide descriptive window names, especially when multiple windows can be open.
- Test the new precise pointer behavior and hover highlights on toolbar groups, Liquid Glass controls, custom buttons, and dense inspector panels.

## CarPlay and ambient platforms

- For Widgets and Live Activities, verify current platform-specific HIG guidance before claiming support for CarPlay, macOS, or visionOS presentations.
- Do not assume a full app interaction model in CarPlay. Prefer glanceable status, limited actions, and driving-safe decision paths.

## Accessibility baseline

- VoiceOver labels, values, hints, roles, and traits must match the control’s purpose.
- Support Dynamic Type and avoid clipping at accessibility sizes.
- Support Reduce Motion, Reduce Transparency, Increase Contrast, Bold Text, and Smart Invert where relevant.
- Do not use color alone for meaning.
- Ensure touch targets are large enough.
- Preserve logical focus and reading order.
- Support keyboard navigation and focus on iPad and macOS.
- Support pointer, hover, remote, gaze, or eye input where platform-relevant.
- Announce errors and state changes when needed.

## Inclusive design

- Design for different abilities, languages, cultures, devices, input modes, and contexts.
- Consider right-to-left layout from the start.
- Avoid assuming color meanings are universal across cultures.
- Use plain, concise writing.
- Avoid interactions that require unnecessary precision, speed, or sustained motion.

## Privacy and responsibility

- Ask only for permissions the app needs.
- Explain why data or permission is needed at the moment it matters.
- Make destructive, privacy-sensitive, or irreversible actions clear and recoverable.
- Avoid dark patterns, hidden subscriptions, unclear data use, or manipulative defaults.

## Runtime verification

Static code review cannot fully verify:

- actual contrast on rendered backgrounds
- Dynamic Type clipping
- VoiceOver traversal
- gesture conflicts
- spatial comfort
- true Liquid Glass legibility over dynamic content
- localization expansion

When these are relevant, ask for screenshots, previews, simulator/device checks, or accessibility inspector results.

## Severity

- `必须改`: Accessibility barrier, unsafe destructive flow, privacy confusion, unsupported platform assumption, severe motion discomfort, or unreadable content.
- `建议改`: Missing keyboard/focus support, weak Dynamic Type support, unclear permission rationale, poor platform adaptation.
- `可优化`: Improve input diversity, inclusive copy, localization resilience, or cross-device continuity.
