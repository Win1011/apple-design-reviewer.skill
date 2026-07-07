# API Availability Quick Reference

Use before recommending version-specific APIs. If the user’s target OS/SDK is unknown, ask or state your assumption explicitly.

When official docs and this file differ, trust live Apple Developer documentation.

## Liquid Glass and navigation (iOS/iPadOS/macOS 26+)

| API / pattern | Typical availability | Older fallback or note |
|---|---|---|
| `.glassEffect(...)` | iOS 26+, iPadOS 26+, macOS 26+ | Use standard materials (`.background(.regularMaterial)` etc.); do not fake Liquid Glass |
| `.buttonStyle(.glass)` / `.glassProminent` | iOS 26+ family | `.borderedProminent`, `.bordered`, or semantic `Button` styles |
| `GlassEffectContainer`, `glassEffectID`, `glassEffectUnion` | iOS 26+ family | Simplify to one material surface; avoid custom morphing |
| `backgroundExtensionEffect()` | iOS 26+ family | Extend media visually with layout only; avoid fake under-sidebar blur |
| `scrollEdgeEffectStyle(_:for:)` | iOS 26+ family | Remove manual top gradients/dividers |
| `safeAreaBar(...)` | iOS 26+ family | Custom bar with safe area padding; verify legibility manually |
| `tabBarMinimizeBehavior(...)` | iOS 26+ family | No direct older equivalent; guard with availability |
| `sidebarAdaptable` | iOS 18+ / platform-dependent | Use `NavigationSplitView` sidebar on larger layouts |
| `inspector(isPresented:content:)` | iOS 17+ / macOS 14+ | Secondary column or trailing detail panel |

## UIKit equivalents (iOS 26+)

| API | Typical availability | Note |
|---|---|---|
| `UIGlassEffect` | iOS 26+ | Prefer system bars first |
| `UIButton.Configuration.glass()` / `prominentGlass()` | iOS 26+ | Standard button configurations on older OS |
| `UIBackgroundExtensionView` | iOS 26+ | For media under sidebar-like chrome |
| `UITabBarController.MinimizeBehavior` | iOS 26+ | Availability-gated |

## AppKit equivalents (macOS 26+)

| API | Typical availability | Note |
|---|---|---|
| `NSGlassEffectView` | macOS 26+ | Prefer standard window/toolbar chrome |
| `NSButton.BezelStyle.glass` | macOS 26+ | Use standard bezel styles on older macOS |

## Snippets

| Feature | Typical scope | Note |
|---|---|---|
| App Intents static/interactive snippets | iOS, iPadOS, macOS per current docs | Do not assume tvOS, visionOS, watchOS without checking docs |
| Snippet max height | HIG guidance (~400 pt) | Aim lower (~340 pt) for interactive layouts |

## Recommendation rules

- Name the assumed deployment target in the answer.
- If the project supports older OS versions, show an `@available` or `#available` split when needed.
- Do not recommend Liquid Glass APIs as required for older targets.
- For migration tasks, prefer “rebuild with latest SDK and remove custom chrome first” before adding custom glass.
