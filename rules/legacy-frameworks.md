# UIKit, AppKit, and Mixed Projects

Use this file when the project uses UIKit, AppKit, storyboards, or mixed SwiftUI/UIKit navigation—not only pure SwiftUI.

## General approach

1. Rebuild with the latest SDK and use standard system chrome before adding custom effects.
2. Remove custom bar backgrounds, blur overlays, and fake glass before adopting new APIs.
3. Prefer system components that adopt Liquid Glass automatically on supported OS versions.
4. For mixed projects, fix the navigation shell first, then leaf screens.

## UIKit navigation and bars

- Use standard `UINavigationController`, `UITabBarController`, and `UISplitViewController` patterns.
- On iOS 26+, review `UITabBarController.Mode.tabSidebar` and `MinimizeBehavior` before custom tab UI.
- Remove custom `UINavigationBarAppearance` / `UIToolbarAppearance` backgrounds that block system materials unless branding truly requires it—and then verify legibility and scroll edge behavior.
- Use system Back and Close affordances; do not replace with nonstandard leading icons.
- When content scrolls under bars, rely on scroll edge behavior instead of manual top shadows or separators.

## UIKit controls

- Prefer `UIButton.Configuration` over fully custom tap targets.
- On iOS 26+, consider `glass()`, `prominentGlass()`, `clearGlass()`, and `prominentClearGlass()` before custom glass layers.
- Use `UISearchBar` or `UISearchTextField` instead of a plain `UITextField` for search.
- Preserve accessibility traits, labels, and minimum hit targets for custom controls.

## AppKit

- Use standard window toolbar, sidebar, and inspector patterns.
- Prefer `NSGlassEffectView` and `NSButton.BezelStyle.glass` only when system chrome is insufficient.
- Support keyboard shortcuts, menu bar conventions, and focus rings.
- Avoid placing critical actions only at the bottom edge of macOS windows.

## SwiftUI in UIKit hosts

- When embedding `UIHostingController`, ensure the hosting hierarchy preserves system navigation and safe areas.
- Do not duplicate navigation chrome in both UIKit shell and SwiftUI child.
- Apply `.searchable`, toolbar, and sheet modifiers at the correct level of the SwiftUI tree.

## Migration checklist (UIKit → new design)

1. Update SDK and run on latest OS simulator.
2. Remove custom tab bar / toolbar / navigation backgrounds.
3. Replace fake blur strips with system scroll edge behavior.
4. Convert primary actions to system button configurations.
5. Test light/dark, Increase Contrast, Reduce Transparency, and Dynamic Type.
6. Only then add targeted `UIGlassEffect` or SwiftUI `glassEffect` for gaps system chrome cannot cover.

## Severity

- `必须改`: Custom chrome breaks back gesture, tab behavior, accessibility, or destructive-action clarity.
- `建议改`: Old appearance APIs fight Liquid Glass; manual search field; redundant hosting navigation.
- `可优化`: Consolidate mixed patterns; adopt sidebar/tab adaptation; improve pointer/keyboard support on iPad/macOS.
