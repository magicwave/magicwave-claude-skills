---
name: swiftui-designer
description: >
  Design, iterate, and visually preview SwiftUI interfaces directly through Xcode using xcrun mcpbridge
  — no intermediate design tools, no hand-off, no translation layer. SwiftUI code is the design. Use
  this skill whenever someone wants to: build or improve a SwiftUI screen, create a native iOS/macOS/
  watchOS/visionOS UI, iterate on SwiftUI layouts with visual preview feedback, prototype Apple platform
  UIs with an AI agent, or wire a coding agent (Codex, Cursor, Claude Code) into Xcode's live preview
  pipeline. Triggers on: "design a SwiftUI view", "build this iOS screen", "iterate on my UI", "preview
  this SwiftUI", "help me design with Xcode", "make this look better in SwiftUI", "vibe code my iOS app",
  or any request to produce a beautiful native Apple UI. Always use this skill alongside apple-hig-reviewer
  for design quality feedback — they are designed to work together.
compatibility:
  required:
    - Xcode 26+ with MCP enabled (Settings → Intelligence → Model Context Protocol)
    - xcrun (ships with Xcode Command Line Tools)
    - An AI coding agent with MCP client support (Claude Code, Cursor, Codex CLI, etc.)
  optional:
    - EmergeTools/SnapshotPreviews — for automated PNG export of all #Preview macros
    - pointfreeco/swift-snapshot-testing — for visual regression testing
---

# SwiftUI Designer Skill

Design beautiful Apple platform UIs through code — directly in Xcode, with live preview feedback, zero
design-to-dev translation, and Apple HIG compliance baked into the loop.

This skill orchestrates an AI coding agent (operating through xcrun mcpbridge) to write SwiftUI, trigger
Xcode's preview renderer, capture visual output, and iterate until the design is right. The **apple-hig-reviewer**
skill provides the design quality gate at each iteration.

---

## How the System Works

```
User prompt
    │
    ▼
[swiftui-designer]  ← you are here
    │
    ├─ Reads / writes .swift files via mcpbridge (XcodeRead, XcodeWrite, XcodeUpdate)
    ├─ Triggers builds via mcpbridge (BuildProject)
    ├─ Captures previews via mcpbridge (RenderPreview)  ← screenshot mechanism
    ├─ Consults Apple docs via mcpbridge (DocumentationSearch)
    │
    └─ Passes preview image + code → [apple-hig-reviewer]
                                          │
                                          └─ Returns HIG findings → back into iteration loop
```

---

## Phase 0: Setup (One-Time)

### 1. Enable Xcode MCP
In Xcode 26+: **Xcode → Settings → Intelligence → Model Context Protocol → Enable**

### 2. Register the MCP server with your agent

**Claude Code:**
```bash
claude mcp add --transport stdio xcode -- xcrun mcpbridge
```

**Cursor / other MCP clients** — add to `mcp.json`:
```json
{
  "mcpServers": {
    "xcode": {
      "command": "xcrun",
      "args": ["mcpbridge"],
      "transport": "stdio"
    }
  }
}
```

### 3. Open your Xcode project
mcpbridge bridges into the **currently running Xcode instance**. Xcode must be open with your project loaded. The agent operates on whichever workspace is frontmost.

### 4. Verify connection
Ask the agent to call `DocumentationSearch` with a test query like "SwiftUI NavigationStack". If it returns results, the bridge is live.

---

## Phase 1: Understand the Design Brief

Before writing a single line of SwiftUI, gather:

1. **Platform** — iOS, iPadOS, macOS, watchOS, tvOS, or visionOS? (different HIG rules, different layout idioms)
2. **Screen/component scope** — Full screen? Reusable component? Sheet? Widget?
3. **Content model** — What data does this view display? What actions does it expose?
4. **Design intent** — Describe the aesthetic goal. Examples: "clean minimal", "Liquid Glass modern", "data-dense", "consumer delight". Reference apps the user likes.
5. **Existing codebase** — Use `XcodeRead` to read relevant existing files for context (color schemes, navigation structure, existing components, naming conventions).

Read reference file **`references/design-brief.md`** for a structured intake interview template.

---

## Phase 2: Write the SwiftUI

### Core principles before writing code

- **Write real SwiftUI** — use the full language. No placeholder rectangles, no `Text("TODO")`, no hardcoded magic numbers. Real components, real layout logic.
- **Use system components** — `NavigationStack`, `TabView`, `List`, `Form`, `.toolbar`, `Picker`, `Toggle` — let the system do the heavy lifting. Custom components only where genuinely needed.
- **Use semantic system colors** — `.primary`, `.secondary`, `.background`, `.fill`, `Color.accentColor` — never hardcoded hex unless it's a brand color.
- **Use SF Symbols** — `Image(systemName:)` for all icons unless there's a specific custom asset.
- **Preview-first structure** — Every view gets a `#Preview` macro. Structure views so they can be previewed in isolation with realistic mock data.
- **iOS 26 / Liquid Glass** — Use `.glassEffect()` for control surfaces, `.ultraThinMaterial` for overlays. Read `references/ios26-patterns.md` for current idioms.

### File operations via mcpbridge

```
XcodeRead   — read the content of any file in the project
XcodeWrite  — create or overwrite a file
XcodeUpdate — apply targeted edits (search/replace within a file — prefer this for iterations)
```

**Read before write** — always read the current file state before modifying it. The agent should never blindly overwrite.

**Anatomy of a well-structured SwiftUI file for this workflow:**

```swift
import SwiftUI

// MARK: - Main View

struct MyView: View {
    // State and data
    let items: [Item]
    @State private var selection: Item?

    var body: some View {
        // Layout here
    }
}

// MARK: - Subcomponents

private struct ItemRow: View { ... }
private struct EmptyState: View { ... }

// MARK: - Preview

#Preview("Default") {
    MyView(items: .mockData)
}

#Preview("Empty State") {
    MyView(items: [])
}

#Preview("Dark Mode") {
    MyView(items: .mockData)
        .preferredColorScheme(.dark)
}
```

Multiple named `#Preview` entries in a single file give you multiple render targets for `RenderPreview`.

---

## Phase 3: Build and Verify Compilation

**Always build before previewing.** A preview of code with compiler errors will fail or show stale output.

```
BuildProject — triggers an incremental build of the current scheme
```

The agent should:
1. Call `BuildProject`
2. Read build output for errors
3. Fix any errors via `XcodeUpdate`
4. Rebuild until clean

**Common build issues and fixes:**

| Error | Likely cause | Fix |
|-------|-------------|-----|
| `cannot find type in scope` | Missing import or wrong module | Add `import SwiftUI` / `import Foundation` |
| `extra argument in call` | API mismatch or deprecated signature | Use `DocumentationSearch` to verify current API |
| `protocol requires property` | Missing `Identifiable` conformance | Add `var id: ... { }` |
| `ambiguous use of` | Conflict between custom and system type names | Namespace or rename |
| `@MainActor` isolation | Async call off main thread | Wrap in `await MainActor.run { }` |

If you hit a genuinely unfamiliar API, call `DocumentationSearch` before guessing:
```
DocumentationSearch("SwiftUI NavigationStack path binding")
```

---

## Phase 4: Capture the Preview (Screenshot)

This is the core of the visual feedback loop. **`RenderPreview` is the screenshot mechanism.**

```
RenderPreview — triggers Xcode's preview renderer for a specific #Preview
              — returns the rendered image directly to the agent
              — no simulator launch, no screen capture, no external tools needed
```

**How to call it:**

The agent invokes `RenderPreview` with:
- The file path containing the `#Preview` macro
- Optionally, the preview name (e.g., `"Default"`, `"Dark Mode"`) to target a specific variant

**What it returns:**

A rendered PNG image of the SwiftUI preview canvas — exactly what you'd see in Xcode's preview pane. The image is returned inline to the agent for visual inspection.

**Capture a full design review set:**

For each major view, capture:
1. Light mode (default)
2. Dark mode (`preferredColorScheme(.dark)`)
3. Large Dynamic Type (`.environment(\.dynamicTypeSize, .accessibility3)`)
4. Empty/loading state (if applicable)

This gives the HIG reviewer the visual context to assess color, contrast, layout, and accessibility at once.

**If RenderPreview fails:**

- Confirm Xcode has a preview canvas open (click the Adjust Editor button and show Canvas in Xcode)
- Confirm the file has a valid `#Preview` macro and the build is clean
- Check that MCP is enabled in Xcode preferences
- As fallback, read `references/snapshot-fallbacks.md` for alternative capture methods

---

## Phase 5: HIG Review Pass

After capturing preview images, invoke the **apple-hig-reviewer** skill for a design quality gate.

### How to invoke it

Read the `apple-hig-reviewer` SKILL.md, then apply its review framework to:
1. The rendered preview image(s) from `RenderPreview`
2. The SwiftUI source code (which encodes layout intent that may not be visible in a static render)

Provide the reviewer with:
- The target platform
- The preview images
- The SwiftUI source
- Any specific concerns (e.g., "is the navigation pattern correct for iOS?")

### What the HIG reviewer returns

Findings organized by severity:
- 🔴 **Critical** — fix immediately before next preview capture
- 🟡 **Important** — fix in current iteration
- 🟢 **Suggestion** — queue for later polish pass

### Iteration decision logic

```
If 🔴 findings exist:
    → Fix all critical issues via XcodeUpdate
    → Rebuild (BuildProject)
    → Re-capture preview (RenderPreview)
    → Re-run HIG review
    → Repeat until no 🔴 findings

If only 🟡 findings:
    → Fix high-priority important issues
    → Single rebuild + re-capture
    → Present to user with remaining 🟡 list

If only 🟢 suggestions:
    → Present to user as optional polish items
    → Exit iteration loop
```

---

## Phase 6: Present and Document

### Show the user

1. The final rendered preview image(s)
2. The SwiftUI source code
3. A summary of HIG issues fixed during iteration
4. Any remaining 🟢 suggestions

### Document with preview snapshots

To save preview images as design documentation, the agent can:

**Via mcpbridge** — after `RenderPreview` returns an image, write it to disk:
```
XcodeWrite — write the image bytes to a path like Docs/Previews/MyView-Light.png
```

**For automated snapshot export of all #Preview macros** — add `EmergeTools/SnapshotPreviews` as a test dependency and run it from the agent:
```bash
xcodebuild test -scheme MyApp -testPlan PreviewSnapshots -resultBundlePath ./Results.xcresult
xcrun xcresulttool export attachments --path Results.xcresult --output-path ./Docs/Previews/
```
See `references/snapshot-fallbacks.md` for full setup.

---

## Phase 7: Agentic Iteration Patterns

### Pattern A: Design from scratch
```
1. Interview user → design brief
2. XcodeRead existing codebase for conventions
3. Write new view file (XcodeWrite)
4. BuildProject → fix errors
5. RenderPreview → capture
6. HIG review → fix critical issues
7. Rebuild → re-capture → re-review
8. Present final output
```

### Pattern B: Improve existing view
```
1. XcodeRead the target file
2. RenderPreview → capture current state
3. HIG review → identify issues
4. XcodeUpdate targeted fixes
5. BuildProject → fix errors
6. RenderPreview → compare before/after
7. Confirm improvement, repeat if needed
```

### Pattern C: Design system component
```
1. Identify reuse surface (button, card, row, etc.)
2. Write component with multiple #Preview variants:
   - default, empty, long content, RTL, dark, accessibility sizes
3. BuildProject → fix errors
4. RenderPreview each variant
5. HIG review all variants
6. Iterate to resolution
```

### Pattern D: Full-screen design exploration
```
1. Write 2-3 structural variants of the same screen
2. Name the #Preview macros clearly ("Variant A: Tab Bar", "Variant B: Sidebar")
3. RenderPreview all variants
4. HIG review each
5. Discuss tradeoffs with user, pick direction
6. Iterate on winning variant
```

---

## Quick Reference: mcpbridge Tool Cheat Sheet

| Tool | Purpose | When to use |
|------|---------|-------------|
| `XcodeRead` | Read file content | Before every write operation |
| `XcodeWrite` | Create or overwrite a file | New files, full rewrites |
| `XcodeUpdate` | Targeted search/replace edit | Iterative fixes (prefer over XcodeWrite) |
| `BuildProject` | Incremental build | After every write, before RenderPreview |
| `RenderPreview` | Capture #Preview as image | Visual verification at each iteration |
| `DocumentationSearch` | Semantic Apple docs search | Unfamiliar APIs, verifying current signatures |
| `RunAllTests` | Run full test suite | Before declaring "done" |
| `RunSomeTests` | Run specific tests | Targeted regression check |

Full tool signatures: **`references/mcpbridge-tools.md`**

---

## Reference Files

Read these as needed — don't load all at once:

| File | Read when... |
|------|-------------|
| `references/mcpbridge-tools.md` | Need exact tool signatures, parameters, return types |
| `references/design-brief.md` | Starting a new design from scratch (intake interview) |
| `references/swiftui-patterns.md` | Need SwiftUI code patterns for common components |
| `references/ios26-patterns.md` | Targeting iOS 26 / Liquid Glass / visionOS 2 |
| `references/snapshot-fallbacks.md` | RenderPreview unavailable; need alternative screenshot methods |
