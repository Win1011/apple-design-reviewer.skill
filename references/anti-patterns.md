# Common Anti-Patterns

Use this file when reviewing existing UI or answering “why doesn’t this feel native?” Check these high-risk patterns before detailed component review.

## Navigation and chrome

| Symptom | Why it’s risky | Fix |
|---|---|---|
| Custom bottom bar mimicking `TabView` | Breaks system tab behavior, safe areas, minimize behavior, accessibility | Use `TabView` or `sidebarAdaptable` |
| Manual back/close buttons with custom placement | Breaks gestures, focus order, platform conventions | Use `NavigationStack` / `NavigationSplitView` system chrome |
| Hard divider or dark strip above scrolling content | Fights scroll edge effects and Liquid Glass | Use `scrollEdgeEffectStyle` or system bars |
| Tab used for a one-screen action | Tabs are for destinations, not actions | Move action to toolbar, button, or sheet |

## Liquid Glass and materials

| Symptom | Why it’s risky | Fix |
|---|---|---|
| `.glassEffect()` on list rows or content cards | Mixes content and control layers; hurts legibility | Keep content in content layer; use grouped list or standard materials |
| Glass-on-glass stacking | Weak hierarchy, noisy UI | Consolidate into one glass surface or use `GlassEffectContainer` intentionally |
| Custom toolbar/tab blur backgrounds | Blocks system material adaptation | Remove custom backgrounds; use system bars |
| Clear glass over bright text-heavy UI | Labels become hard to read | Switch to regular glass or add dimming only when needed |
| Glass everywhere “to look modern” | Feels less native, hurts performance | Reserve glass for navigation/control layers |

## Buttons and actions

| Symptom | Why it’s risky | Fix |
|---|---|---|
| `onTapGesture` instead of `Button` | Poor accessibility, missing roles/states | Use `Button` with label and role |
| Destructive action styled as primary | Increases mistake risk | `Button(role: .destructive)`; never make destructive primary |
| Multiple prominent buttons per screen | Unclear priority | One primary/prominent action per view |
| Icon-only button without accessibility label | VoiceOver users cannot act confidently | Add `.accessibilityLabel` or visible text |
| Hit target under 44×44 pt on touch platforms | Mis-taps | Increase tappable area with padding or `contentShape` |

## Sheets, menus, and modality

| Symptom | Why it’s risky | Fix |
|---|---|---|
| Cancel, Back, and Done all visible in one sheet | Confusing exit paths | Follow current sheet button placement guidance |
| Alert used for non-urgent info | Interruptive, non-native | Use inline message, banner, or sheet |
| Deep nested menus for primary tasks | Hides core actions | Surface primary task; use sheet/popover for multi-setting edits |
| Custom full-screen dimmed overlay modal | Misses native sheet/popover behavior | Use `.sheet`, `.popover`, or confirmation dialog |

## Search

| Symptom | Why it’s risky | Fix |
|---|---|---|
| Generic `TextField` pretending to be search | Misses system search placement and behavior | Use `.searchable` or `UISearchBar` |
| Search attached to wrong navigation scope | Results feel disconnected | Attach `.searchable` to the owning column or shell |
| Essential browsing hidden behind search | Breaks discoverability unless search-first product | Keep browse path visible for secondary search |

## Snippets and App Intents

| Symptom | Why it’s risky | Fix |
|---|---|---|
| Snippet looks like a mini app home screen | Wrong mental model for Siri/Shortcuts | One task, one result or confirmation |
| Dialogue alone explains the result | Visual may be seen without speech | Custom view must communicate purpose |
| Generic “OK” / “Proceed” confirm label | Action intent unclear | Use verb labels like `Save`, `Order`, `Start` |
| Decorative Liquid Glass inside snippet | Legibility over rich media matters more | Plain, high-contrast snippet content |

## Accessibility

| Symptom | Why it’s risky | Fix |
|---|---|---|
| Color-only state indication | Fails color-blind users and Increase Contrast | Add icon, text, or shape change |
| Fixed font sizes ignoring Dynamic Type | Clipping at large text sizes | Semantic text styles |
| Custom control with no disabled/selected/focus state | Keyboard and assistive-tech users lose context | Mirror system states or use system controls |

## How to use in review

1. Scan this table first for obvious mismatches.
2. For each hit, load the detailed rule file for concrete APIs and severity.
3. Prefer the highest-severity anti-patterns in the final issue table.
