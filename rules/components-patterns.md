# Components and Patterns Rules

Use this file for buttons, menus, sheets, popovers, alerts, forms, lists, widgets, Live Activities, App Intents, snippets, and common task patterns.

## Buttons

- A button initiates an immediate action.
- Prefer system `Button` over `onTapGesture` for actions.
- Ensure the purpose is clear from label, symbol, or both.
- Use semantic roles, especially `.destructive`.
- Do not make destructive actions primary.
- Limit prominent or primary buttons to the most important action, usually one per view.
- Use style, role, and placement instead of inconsistent sizing to distinguish actions.
- Provide at least a 44x44 pt hit region on touch platforms; use platform-appropriate larger targets where expected.
- Custom buttons need pressed, disabled, focused, hovered, selected, and loading states where relevant.
- Use activity indicators in buttons when an action does not complete immediately.

## Menus and actions

- Use menus for contextual or secondary actions.
- Use standard selectors for common actions so the system can provide expected icons where applicable.
- Match top contextual menu actions to swipe actions for the same item.
- Do not hide primary tasks in deep menu hierarchies.
- Use popovers or sheets instead of nested menus when people need to adjust several related settings without repeatedly reopening a menu.

## Sheets, popovers, alerts, and modality

- Use sheets for focused tasks that temporarily interrupt the current flow.
- Use popovers for contextual controls or settings that relate to a source element.
- Use alerts only for urgent, interruptive, or destructive situations.
- Use confirmation dialogs for destructive or irreversible choices.
- Keep modal flows shallow.
- Provide obvious cancel and recovery paths.
- On current systems, consider removing custom sheet backgrounds so system material can work.
- Follow updated sheet button placement guidance when current HIG applies.
- In iOS and iPadOS single-view sheets, place Cancel or Close on the leading side of the top toolbar and Done on the trailing side when present.
- In multi-step sheets, use Back for previous steps; don’t show Cancel, Back, and Done together.
- If a sheet has a Done button, provide a Cancel, Close, or Back path so people can leave without being forced to complete the task.
- Present only one sheet from the main interface at a time; if a second sheet is necessary, dismiss the first before presenting the second.
- Prefer alternatives for complex or prolonged tasks: full-screen presentation on iOS/iPadOS, separate windows or panels on macOS, and Full Space transitions for immersive visionOS tasks.
- On iPhone resizable sheets, consider medium detents for progressive disclosure, include a grabber when resizing is supported, and confirm before dismissing if unsaved changes exist.

## Lists, forms, and content

- Keep list rows and forms in the content layer, not Liquid Glass.
- Use system list, form, disclosure, picker, toggle, slider, and text field components when possible.
- Provide empty, loading, error, and permission states.
- Keep controls spatially related to the content they affect.
- Avoid dense custom rows that break Dynamic Type or VoiceOver order.
- For sliders and toggles, allow system transient Liquid Glass interaction behavior instead of forcing custom material.

## Snippets

- A snippet is a compact result or confirmation for Siri, Spotlight, Shortcuts, or App Intents.
- Design one clear task response at a time.
- Use confirmation snippets for confirm/cancel flows and result snippets for informational outcomes.
- Keep custom snippet views within the current HIG 400 pt maximum height; for practical interactive snippet layouts, aim to stay around 340 pt or less to avoid scrolling and friction.
- Keep text short and legible.
- If more detail is needed, deep-link to the app.
- Do not rely on dialogue text alone; the custom view should visually communicate the purpose.
- Use specific primary button labels such as `Order`, `Save`, `Start`, or `Confirm`.
- Avoid decorative Liquid Glass inside snippets.
- Use larger, glanceable type, generous spacing, and consistent margins; verify contrast from a distance, not only by nominal contrast ratios.
- Interactive snippets should offer simple, relevant quick actions and visible state feedback when data updates.
- Result snippets should not ask for more decisions; confirmation snippets should use an action verb for the primary button.
- Keep the snippet understandable even if Siri dialogue is not visible or heard.
- Scope: snippets are supported for iOS, iPadOS, and macOS; do not assume tvOS, visionOS, or watchOS support without checking current docs.

## Widgets and Live Activities

- Use widgets for glanceable, periodically updated information.
- Use Live Activities for ongoing, time-sensitive activities.
- Keep content concise and state-focused.
- Respect platform-specific presentations, including visionOS and CarPlay additions where current docs apply.
- Don’t turn widgets or Live Activities into full app screens.

## App Shortcuts and Siri

- Design actions around clear user intent, not internal feature names.
- Keep phrases, titles, and results concise.
- Provide useful visual results when an action benefits from confirmation or summary.
- Match the spoken or textual dialogue with the visual result, but don’t duplicate everything in the custom view.

## Severity

- `必须改`: Destructive action lacks confirmation or role; snippet exceeds task scope; modal traps user; touch target too small; action hidden behind ambiguous UI.
- `建议改`: Too many primary buttons; generic confirmation labels; nested menus create friction; content-layer controls over-customized.
- `可优化`: Better empty states, loading states, menu icons, snippet summary, button grouping, or component selection.
