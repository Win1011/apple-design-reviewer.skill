# Liquid Glass Rules

Use this file for Liquid Glass, materials, new design system, and iOS/iPadOS/macOS 26+ interface updates.

## Core judgment

Liquid Glass is a functional layer for controls and navigation, not a decoration to apply everywhere. It should help separate controls from content while keeping content visually central.

## Must check

- Is Liquid Glass used mainly for controls, navigation, bars, sidebars, sheets, popovers, menus, tab bars, or floating controls?
- Is the main content still in the content layer?
- Are custom backgrounds, tinted controls, blur overlays, borders, or shadows interfering with system Liquid Glass or scroll edge effects?
- Does the interface still work in light, dark, increased contrast, reduce transparency, reduce motion, and different Liquid Glass appearance settings?
- Are there too many custom glass elements onscreen at once?
- Are custom effects placed inside `GlassEffectContainer` when multiple glass views need to blend or morph?

## Do

- Use standard SwiftUI, UIKit, and AppKit components first. Bars, sheets, popovers, controls, and navigation elements adopt the latest material automatically when rebuilt with the latest SDK.
- Use `regular` glass for most controls and components, especially when text or legibility matters.
- Use `clear` glass only over visually rich media where foreground content remains legible and dimming does not harm the content.
- Consider a dark dimming layer around 35% opacity behind clear glass on bright media when needed for contrast.
- Use standard materials for content-layer separation.
- Use scroll edge effects to preserve legibility when content scrolls under controls.
- Use system button styles like `.glass` and `.glassProminent` before building custom glass buttons.
- Use `backgroundExtensionEffect()` for hero images or media that should visually extend beneath sidebars or inspectors.
- Use `ConcentricRectangle` or concentric shapes when nested rounded elements need to align with containers.
- Use `Glass.identity` when a view should look unchanged at rest but gain subtle interactive response during manipulation.

## Don’t

- Don’t use Liquid Glass in ordinary list rows, table cells, content cards, body text containers, app backgrounds, or dense content surfaces.
- Don’t stack glass on glass.
- Don’t tint many glass controls at once.
- Don’t use color on glass just for visual flair.
- Don’t create a custom toolbar or tab bar background if the system version fits.
- Don’t use decorative motion or glass effects that compete with content.
- Don’t assume a community Liquid Glass recreation equals Apple guidance.

## API reference

SwiftUI:

- `Glass.regular`
- `Glass.clear`
- `Glass.identity`
- `Glass.tint(_:)`
- `Glass.interactive(_:)`
- `glassEffect(_:in:)`
- `GlassEffectContainer`
- `glassEffectID(_:in:)`
- `glassEffectTransition(_:)`
- `glassEffectUnion(id:namespace:)`
- `GlassButtonStyle`
- `GlassProminentButtonStyle`
- `buttonStyle(.glass)`
- `buttonStyle(.glassProminent)`
- `backgroundExtensionEffect()`
- `scrollEdgeEffectStyle(_:for:)`
- `safeAreaBar(edge:alignment:spacing:content:)`

UIKit/AppKit:

- `UIGlassEffect`
- `UIButton.Configuration.glass()`
- `UIButton.Configuration.prominentGlass()`
- `UIButton.Configuration.clearGlass()`
- `UIButton.Configuration.prominentClearGlass()`
- `UIBackgroundExtensionView`
- `NSGlassEffectView`
- `NSButton.BezelStyle.glass`

## Severity

- `必须改`: Glass in content layer causes poor legibility or hierarchy; destructive action is hidden in a glass effect; glass-on-glass makes controls unclear; custom backgrounds block system material or scroll edge effects.
- `建议改`: Overuse of custom glass; unnecessary tinting; no accessibility testing; custom control does not use available system style.
- `可优化`: Improve morphing, concentricity, subtle interaction, or performance by consolidating glass views into containers.
