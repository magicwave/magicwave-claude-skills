# Design Brief — Intake Template

Use this when starting a new SwiftUI design from scratch. Ask these questions
(or extract answers from conversation context) before writing any code.

---

## Required Information

### 1. Platform
Which Apple platform(s)?
- **iOS** (iPhone) — touch-first, portrait-primary, compact width
- **iPadOS** — touch + pointer, multitasking, flexible window sizes
- **macOS** — pointer-first, keyboard-heavy, menu bar, multiple windows
- **watchOS** — glanceable, tiny screen, Digital Crown, complications
- **tvOS** — focus-based, remote/gamepad, 10-foot viewing distance
- **visionOS** — eye + hand tracking, spatial, ornaments, Liquid Glass everywhere

*If multiple platforms: design for the most constrained first, then adapt.*

### 2. Screen or Component
What are we designing?
- Full app screen (which one? onboarding, home, detail, settings?)
- Reusable component (card, row, button, sheet, widget)
- Navigation structure (tab bar, sidebar, navigation stack)
- Specific interaction (swipe actions, drag/drop, context menu)

### 3. Content Model
What data does this view show and what actions does it expose?
- List the data fields that will be displayed
- List the user actions (buttons, gestures, navigation targets)
- Is the data local or async-loaded? (affects loading/empty states)

### 4. Design Intent
What should this feel like?
- **Aesthetic reference apps**: Name apps the user likes the look of
- **Keywords**: minimal, bold, playful, professional, data-dense, airy, immersive
- **Color direction**: system default, custom brand color, monochrome
- **iOS 26 Liquid Glass**: yes (default for iOS 26 apps) / no (legacy)

### 5. Existing Codebase Context
Before designing, read these files if they exist:
```
XcodeRead: Sources/App/Theme.swift        — color system, typography
XcodeRead: Sources/App/Components/        — existing reusable components
XcodeRead: Sources/App/Models/            — data model types for preview mocks
XcodeRead: Sources/App/ContentView.swift  — root navigation structure
```
Understanding conventions prevents inconsistency and avoids rebuilding what exists.

---

## Optional but Useful

### Constraints
- Minimum iOS version targeted (affects API availability)
- Accessibility requirements beyond HIG defaults
- RTL / localization requirements
- Known performance constraints (large data sets, complex rendering)

### Inspiration References
- Specific screens from other apps to emulate
- Specific Apple HIG patterns to follow (Navigation Stacks, sheets, etc.)
- Screens from the current app that this should feel consistent with

---

## Design Brief Summary Template

Once information is gathered, summarize before writing code:

```
Platform: [iOS 18+ / macOS 15+ / etc.]
Screen: [Name and purpose]
Data: [Key fields and types]
Actions: [User-facing interactions]
Aesthetic: [Keywords + reference apps]
iOS 26 Liquid Glass: [yes / no]
Constraints: [Any special requirements]
Existing patterns to follow: [Files read for context]
```

Present this summary to the user for confirmation before proceeding to Phase 2 (Write the SwiftUI).
