# Latest Official Apple Design Docs Checklist

Use this checklist when the user asks for the “latest,” “this year,” “2025,” “2026,” “iOS 26,” “macOS 26,” “Liquid Glass,” or whether the skill covers current Apple design guidance.

This file is a routing and verification aid, not a replacement for checking the live official page when accuracy matters.

## Required source order

1. Apple HIG and Apple Design pages.
2. Apple Developer documentation for SwiftUI, UIKit, AppKit, App Intents, Xcode, and platform frameworks.
3. WWDC design and framework sessions.
4. Apple Design Resources, UI kits, Icon Composer, SF Symbols, and official samples.
5. User-provided internal references when they do not conflict with Apple guidance.
6. Community material only as implementation inspiration.

## 2026 official design updates to cover

### June 2026

- HIG `Design principles`: reintroduced the current cross-platform principles: Purpose, Agency, Responsibility, Familiarity, Flexibility, Simplicity, Craft, and Delight.
- HIG `Snippets`: new page for Siri, Spotlight, Shortcuts, and App Intents result or confirmation snippets.
- WWDC26 `Principles of great design`: use as current high-level rationale when reviewing purpose, agency, responsibility, familiarity, flexibility, simplicity, craft, and delight.
- Tab bars: terminology and artwork updates; verify the current HIG page if reviewing tab naming, tab placement, or platform-specific tab behavior.

### March 2026

- HIG `Sheets`: updated button placement guidance.
- HIG `Scroll views`: added Look to Scroll guidance for visionOS.

## 2025 official design updates to cover

### June 2025 launch set

- HIG `App icons`: updated for layered icons, cross-platform consistency, and Liquid Glass best practices.
- HIG `Materials`: added Liquid Glass guidance.
- HIG `Color`: updated system color values and Liquid Glass guidance.
- HIG `Layout`: added Liquid Glass guidance and updated device layout specifications.
- HIG `Toolbars`, `Tab bars`, `Sidebars`, `Search fields`, `App Shortcuts`, `Siri`, and `Snippets`: updated for the new design direction.
- Apple Design Resources: new iOS/iPadOS 26 and macOS 26 design kits; Icon Composer; SF Symbols 7 beta.
- WWDC25 design sessions: `Meet Liquid Glass`, `Get to know the new design system`, `Design foundations from idea to interface`, `Design interactive snippets`, `Elevate the design of your iPad app`, `Say hello to the new look of app icons`, `Create icons with Icon Composer`, and platform-specific SwiftUI/UIKit/AppKit new-design sessions.

### July 2025

- HIG `Tab bars`: added Liquid Glass guidance.
- HIG `Scroll views`: added scroll edge effects.
- HIG `Menus`: added menu item icon guidance.
- HIG `SF Symbols`: updated for Draw animations and gradient rendering in SF Symbols 7.

### September 2025

- HIG `Materials`: updated Liquid Glass guidance.
- HIG `Motion`: added Liquid Glass guidance.
- HIG `Layout`: added iPhone 17, iPhone Air, iPhone 17 Pro, iPhone 17 Pro Max, Apple Watch SE 3, Apple Watch Series 11, and Apple Watch Ultra 3 specifications.
- Apple Design Resources: product bezels updated for current devices.

### December 2025

- HIG `Widgets`: updated all-platform guidance and added visionOS and CarPlay guidance.
- HIG `Live Activities`: updated all-platform guidance and added macOS and CarPlay guidance.
- HIG `Typography`: added emphasized weights to Dynamic Type specifications.
- HIG `Menus`: added visionOS breakthrough effects guidance.
- HIG `Images`: added spatial photos and spatial scenes guidance for visionOS.
- HIG `Apple Pay`: clarified support across platforms, web browsers, and Apple Vision Pro.
- HIG `Writing`: clarified language patterns and possessive pronouns.
- HIG `Color`, `Buttons`, `Toolbars`, and `Tab bars`: updated Liquid Glass guidance.

## Topic-to-module routing

- “不像原生” / common UI mistakes / quick risk scan: load `references/anti-patterns.md`.
- API names, OS availability, migration targets: load `references/api-availability.md`.
- UIKit, AppKit, storyboard, or mixed SwiftUI/UIKit projects: load `rules/legacy-frameworks.md`.
- Liquid Glass, materials, visual refresh, custom glass, glass APIs, and adoption strategy: load `rules/liquid-glass.md`.
- Toolbars, tab bars, sidebars, search, split views, scroll edge effects, iPad windows, menu bar, and adaptive navigation: load `rules/navigation-bars-search.md`.
- Color, typography, layout, app icons, Icon Composer, SF Symbols, motion, writing, and visual hierarchy: load `rules/foundations-visual.md`.
- Buttons, sheets, popovers, menus, snippets, App Intents, Siri, widgets, Live Activities, forms, lists, loading, error, empty states: load `rules/components-patterns.md`.
- visionOS Look to Scroll, platform-specific behavior, CarPlay, watchOS, tvOS, macOS, iPad pointer, keyboard, accessibility, privacy, and runtime verification: load `rules/platforms-accessibility.md`.

## Current official pages to verify when relevant

- HIG What’s new: `https://developer.apple.com/design/whats-new/`
- HIG: `https://developer.apple.com/design/human-interface-guidelines/`
- Apple Design Resources: `https://developer.apple.com/design/resources/`
- HIG Design principles: `https://developer.apple.com/design/human-interface-guidelines/design-principles`
- HIG Materials: `https://developer.apple.com/design/human-interface-guidelines/materials`
- HIG Color: `https://developer.apple.com/design/human-interface-guidelines/color`
- HIG Layout: `https://developer.apple.com/design/human-interface-guidelines/layout`
- HIG Motion: `https://developer.apple.com/design/human-interface-guidelines/motion`
- HIG Typography: `https://developer.apple.com/design/human-interface-guidelines/typography`
- HIG App icons: `https://developer.apple.com/design/human-interface-guidelines/app-icons`
- HIG SF Symbols: `https://developer.apple.com/design/human-interface-guidelines/sf-symbols`
- HIG Buttons: `https://developer.apple.com/design/human-interface-guidelines/buttons`
- HIG Toolbars: `https://developer.apple.com/design/human-interface-guidelines/toolbars`
- HIG Tab bars: `https://developer.apple.com/design/human-interface-guidelines/tab-bars`
- HIG Sidebars: `https://developer.apple.com/design/human-interface-guidelines/sidebars`
- HIG Search fields: `https://developer.apple.com/design/human-interface-guidelines/search-fields`
- HIG Scroll views: `https://developer.apple.com/design/human-interface-guidelines/scroll-views`
- HIG Sheets: `https://developer.apple.com/design/human-interface-guidelines/sheets`
- HIG Menus: `https://developer.apple.com/design/human-interface-guidelines/menus`
- HIG Widgets: `https://developer.apple.com/design/human-interface-guidelines/widgets`
- HIG Live Activities: `https://developer.apple.com/design/human-interface-guidelines/live-activities`
- HIG Siri: `https://developer.apple.com/design/human-interface-guidelines/siri`
- HIG App Shortcuts: `https://developer.apple.com/design/human-interface-guidelines/app-shortcuts`
- HIG Snippets: `https://developer.apple.com/design/human-interface-guidelines/snippets`
- SwiftUI `Glass`: `https://developer.apple.com/documentation/swiftui/glass`
- SwiftUI `Applying Liquid Glass to custom views`: `https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views`
- Technology Overview `Adopting Liquid Glass`: `https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass`
- App Intents snippets: `https://developer.apple.com/documentation/AppIntents/displaying-static-and-interactive-snippets`

## Completeness rules

- Never claim “all Apple design docs are covered” without qualification. Say the skill has a current official coverage map and should verify the live page for fast-changing topics.
- Treat `What’s new` as the canonical update index before answering “latest” questions.
- If a current official page introduces a new topic not present in these modules, add it to this checklist and the relevant rule file before answering as if covered.
- For conflicts between WWDC wording and HIG pages, use HIG for normative guidance and WWDC for rationale and examples.
- For conflicts between HIG and Developer API availability, use Developer documentation for API names and OS availability.
