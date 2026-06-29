# Navigation, Bars, and Search Rules

Use this file for navigation hierarchy, tab bars, sidebars, toolbars, search fields, scroll edge effects, and adaptive app structure.

## Navigation structure

- Use `NavigationStack` for hierarchical navigation.
- Use `NavigationSplitView` for multi-column layouts, sidebars, and iPad/macOS style navigation.
- Use `inspector(isPresented:content:)` when a detail or inspector panel belongs alongside selected content.
- Avoid recreating navigation, back buttons, close buttons, tab bars, or sidebars manually unless the system component cannot satisfy the task.
- Preserve context when people switch tabs, resize windows, rotate devices, or move across platforms.
- On iPad, defer switching to compact layouts for as long as possible. Keep the full layout stable until it no longer fits.
- On iPadOS 26-style layouts, choose a navigation pattern that can adapt non-destructively as windows resize; resizing should not permanently change the user’s layout or navigation state.
- For iPad apps with many destinations or nested content, prefer a sidebar; for simpler top-level sections, a tab bar can scale into a sidebar when appropriate.

## Tab bars

- Use tab bars for top-level navigation only, not for actions.
- Keep tab bar items stable; don’t disable or hide tab buttons just because content is empty.
- Prefer fewer tabs. Avoid overflow tabs where possible.
- Include short labels.
- Prefer SF Symbols, especially filled symbols or platform-consistent icons.
- Use badges only for critical information.
- On iOS, tab bars float above content on Liquid Glass.
- For tab bars with bottom accessories, consider `tabBarMinimizeBehavior` so content can remain central during scrolling.
- On iPadOS, consider `sidebarAdaptable` when the same navigation should convert between tab bar and sidebar.
- Use `NavigationSplitView` if the app should present a sidebar without tab/sidebar conversion.
- On visionOS, tabs are vertical and reveal labels on look/hover; always provide both symbol and label.

## Toolbars

- A toolbar provides commands, controls, navigation, and search for the current view. A tab bar navigates app sections.
- Choose toolbar items deliberately; avoid overcrowding.
- Use the system-managed overflow menu on iPadOS/macOS instead of adding a fake overflow menu manually.
- Add a More menu only when additional actions are truly needed.
- Reduce custom toolbar backgrounds and tinted controls.
- Use content and scroll edge effects to define the transition between content and toolbar.
- Prefer standard components in toolbars because their shapes and states adapt to the new design.
- Use standard Back and Close buttons.
- Prefer simple recognizable symbols over text for toolbar items, except when a symbol is ambiguous.
- Use `.prominent` or prominent glass styling for one key action such as Done or Submit; place it on the trailing side.
- Group toolbar items by function and frequency.
- Keep critical navigation and Done/Close/Save actions in familiar dedicated areas.
- Aim for no more than three toolbar groups.
- Keep text-labeled actions separate from symbol actions.
- Use `ToolbarSpacer`, `ToolbarOverflowMenu`, and `visibilityPriority(_:)` where supported.
- On iPadOS 26, account for window controls in the leading toolbar area; avoid compatibility layouts that reserve a permanent extra safe area above the toolbar when the toolbar can wrap around window controls.
- For document-style iPad apps, opening additional documents should preserve existing context by creating additional windows when multitasking is supported; provide descriptive window names so people can find windows later.
- For iPad pointer interactions, test hover and selection states with the newer precise pointer behavior and Liquid Glass highlight effects.

## Menu bar

- On iPadOS and macOS, organize menu bar items by purpose and frequency, not alphabetically.
- Keep menus and menu items spatially stable. Disable unavailable items instead of hiding them.
- Populate the View menu with useful navigation controls, such as tab switching and sidebar toggles, when relevant.
- Assign keyboard shortcuts to frequent actions and keep shortcuts consistent across platform conventions.
- Use symbols for menu items when they improve recognition, especially when the same symbol appears in the app UI.

## Search

- Use `.searchable` where possible.
- Attach `.searchable` to the navigation element or column that owns the search scope.
- Use structural placement before explicit `SearchFieldPlacement`.
- Provide a prompt when “Search” is too vague.
- If search is a primary top-level destination, consider a dedicated search tab.
- If search is secondary, let the system place or minimize it when appropriate.
- On UIKit interfaces, use `UISearchBar` or `UISearchTextField` before building a generic text field search UI.
- Provide empty states, suggestions, and clear result states.

## Scroll edge and safe area

- If content scrolls behind controls, use system bars or register custom bars with `safeAreaBar(...)`.
- Use `scrollEdgeEffectStyle(_:for:)` when a custom control layer needs scroll edge legibility.
- Do not add hard dividers, manual dark overlays, or old blur strips when the scroll edge effect is more appropriate.
- Respect safe areas around Dynamic Island, camera housings, rounded corners, tab bars, sidebars, and inspectors.
- Use a soft scroll edge effect in most iOS and iPadOS toolbar/control-over-scroll cases.
- Use a hard scroll edge effect primarily on macOS or for pinned headers, interactive text, or backless controls that need stronger separation.
- Apply only one scroll edge effect per view. In split views, each pane can have its own effect, but keep heights aligned.
- Do not use scroll edge effects decoratively when there is no floating interface element adjacent to scrolling content.

## Severity

- `必须改`: Tab bar used for actions; missing or broken back/close behavior; custom navigation breaks expected gestures or accessibility; toolbar controls overlap or become untappable.
- `建议改`: Too many toolbar groups; crowded tab bar; search attached to the wrong scope; custom toolbar background interferes with system material.
- `可优化`: Improve grouping, visibility priorities, adaptive sidebar/tab behavior, search prompt, or scroll edge styling.
