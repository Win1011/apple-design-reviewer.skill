# Official Apple Design Coverage

Use this file as the source map for the `apple-design-reviewer` skill. Prefer current Apple documentation over community material. When a user asks for “latest,” verify the relevant official page before answering if possible.

## Primary official sources

- Apple Design: `https://developer.apple.com/design/`
- Human Interface Guidelines: `https://developer.apple.com/design/human-interface-guidelines/`
- What’s new in design guidance: `https://developer.apple.com/design/whats-new/`
- Apple Design Resources: `https://developer.apple.com/design/resources/`
- Latest official docs checklist: `references/latest-official-docs-checklist.md`
- Anti-patterns catalog: `references/anti-patterns.md`
- API availability quick reference: `references/api-availability.md`
- Skill changelog: `references/skill-changelog.md`
- WWDC25 design videos: `https://developer.apple.com/videos/wwdc2025/`
- Design videos: `https://developer.apple.com/videos/design/`
- SwiftUI documentation: `https://developer.apple.com/documentation/swiftui`
- App Intents documentation: `https://developer.apple.com/documentation/AppIntents`

## 2025-2026 design update map

### June 2025

Core new-design launch:

- Liquid Glass introduced as a new system material and design language.
- New iOS/iPadOS 26 and macOS 26 design kits.
- Icon Composer and layered app icon workflow.
- SF Symbols 7 beta.
- WWDC sessions: `Meet Liquid Glass`, `Get to know the new design system`, `Build a SwiftUI app with the new design`, `Build a UIKit app with the new design`, `Build an AppKit app with the new design`, `Design foundations from idea to interface`, `Design interactive snippets`, `What’s new in SF Symbols 7`, `Elevate the design of your iPad app`.
- HIG updates: App icons, Materials, Color, Layout, Toolbars, Tab bars, Sidebars, Search fields, App Shortcuts, Siri, Snippets.

### July 2025

New-design refinements:

- Tab bars: added Liquid Glass guidance.
- Scroll views: added scroll edge effects.
- Menus: added guidance for menu item icons.
- SF Symbols: updated Draw animations and gradient rendering in SF Symbols 7.

### August 2025

Design resources:

- visionOS design kit for Figma.
- watchOS design kit for Figma.

### September 2025

Liquid Glass and device layout updates:

- Materials: updated Liquid Glass guidance.
- Motion: added Liquid Glass guidance.
- Layout: added specifications for iPhone 17, iPhone Air, iPhone 17 Pro, iPhone 17 Pro Max, Apple Watch SE 3, Apple Watch Series 11, and Apple Watch Ultra 3.
- Product bezels updated for new devices.

### December 2025

Cross-platform refinements:

- Widgets and Live Activities: updated all-platform guidance, with visionOS and CarPlay additions.
- Typography: added emphasized weights to Dynamic Type style specifications for each platform.
- Menus: added breakthrough effects guidance for visionOS.
- Images: added spatial photos and spatial scenes guidance for visionOS.
- Apple Pay: clarified supported platforms including web browsers and Apple Vision Pro.
- Writing: clarified language patterns and possessive pronouns.
- Color, Buttons, Toolbars, Tab bars: updated Liquid Glass guidance.

### March 2026

Interaction and presentation updates:

- Sheets: updated button placement guidance.
- Scroll views: added Look to Scroll guidance in visionOS.

### June 2026

Principles and snippets:

- Design Principles reintroduced with the current cross-platform principles: Purpose, Agency, Responsibility, Familiarity, Flexibility, Simplicity, Craft, and Delight.
- Snippets page added for Siri, Spotlight, Shortcuts, and App Intents result or confirmation snippets.
- Tab bars terminology and art updated.

## Coverage categories

### Foundations

- Accessibility
- App icons
- Branding
- Color
- Dark Mode
- Icons
- Images
- Immersive experiences
- Inclusion
- Layout
- Materials
- Motion
- Privacy
- Right to left
- SF Symbols
- Spatial layout
- Typography
- Writing

### Components

- Content
- Layout and organization
- Menus and actions
- Navigation and search
- Presentation
- Selection and input
- Status
- System experiences

### Patterns

- Charting data
- Collaboration and sharing
- Drag and drop
- Entering data
- Feedback
- File management
- Going full screen
- Launching
- Live-viewing apps
- Loading
- Managing accounts
- Managing notifications
- Modality
- Multitasking
- Offering help
- Onboarding
- Playing audio
- Playing haptics
- Playing video
- Printing
- Ratings and reviews
- Searching
- Settings
- Undo and redo
- Workouts

## Module map (skill files)

- Anti-patterns and “feels non-native” diagnosis: `references/anti-patterns.md`
- API availability before recommending iOS 26+ features: `references/api-availability.md`
- UIKit, AppKit, mixed projects: `rules/legacy-frameworks.md`

## Required behavior

- Do not claim complete coverage of every Apple page from memory.
- Use this coverage map to decide which reference or rule file to load.
- For existing UI reviews, scan `references/anti-patterns.md` before detailed component rules.
- When the user asks for “今年,” “最新,” “all current design docs,” or a similar broad claim, also load `references/latest-official-docs-checklist.md`.
- For current implementation APIs, prefer Apple Developer documentation over WWDC transcript wording.
- For design intent and rationale, use HIG and WWDC design sessions.
- For applied examples, use official samples and Meet with Apple showcases as secondary references.
