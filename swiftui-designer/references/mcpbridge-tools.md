# xcrun mcpbridge — Tool Reference

Full tool signatures and usage for Xcode 26.3+ MCP bridge.

## Connection

```bash
# Claude Code
claude mcp add --transport stdio xcode -- xcrun mcpbridge

# Verify
xcrun mcpbridge --list-tools
```

Requires: Xcode 26+ open, with project loaded. Settings → Intelligence → Model Context Protocol → ✓ Enable.

---

## File Operations

### XcodeRead
Read the contents of any file in the open Xcode workspace.

```
Input:
  path: string  — Absolute or workspace-relative path to the file

Output:
  content: string  — Full UTF-8 file contents
```

Usage: Always call before XcodeWrite or XcodeUpdate. Never write blind.

---

### XcodeWrite
Create or completely overwrite a file in the workspace.

```
Input:
  path: string     — Target file path
  content: string  — New file contents (replaces existing)

Output:
  success: bool
  path: string  — Confirmed written path
```

Usage: New files, or full structural rewrites. For targeted edits, prefer XcodeUpdate.

---

### XcodeUpdate
Apply a search-and-replace edit within an existing file. Safer than XcodeWrite for iteration — only touches what you specify.

```
Input:
  path: string       — Target file path
  oldContent: string — Exact text to find (must be unique in the file)
  newContent: string — Replacement text

Output:
  success: bool
  linesChanged: int
```

Usage: Fixing a specific function, updating a modifier, changing a color value. The `oldContent` match must be unique within the file — if ambiguous, include more surrounding lines for context.

---

## Build Operations

### BuildProject
Trigger an incremental build of the currently selected scheme and destination in Xcode.

```
Input:
  (none required — uses active scheme)
  scheme?: string       — Override active scheme name
  destination?: string  — Override destination (e.g., "iPhone 16 Pro Simulator")
  configuration?: string — "Debug" (default) | "Release"

Output:
  success: bool
  errors: Array<{
    file: string
    line: int
    column: int
    message: string
    severity: "error" | "warning"
  }>
  warnings: Array<same structure>
  buildLog: string  — Full build output
```

Usage: Call after every XcodeWrite/XcodeUpdate before attempting RenderPreview. Iterate on errors until `success: true`.

---

## Preview Operations

### RenderPreview  ← THE SCREENSHOT TOOL

Trigger Xcode's SwiftUI preview renderer for a specific `#Preview` macro and return the rendered image.

```
Input:
  filePath: string    — Absolute path to the .swift file containing the #Preview
  previewName?: string — Name of the #Preview to render (e.g., "Dark Mode")
                         If omitted, renders the first #Preview in the file
  deviceType?: string  — Override device frame (e.g., "iPhone 16 Pro", "iPad Pro 13-inch")
  colorScheme?: string — "light" | "dark"  (overrides view's own scheme)

Output:
  image: base64-encoded PNG
  width: int   — Rendered width in points
  height: int  — Rendered height in points
  scale: float — Display scale (2.0 = @2x, 3.0 = @3x)
  previewName: string  — Which preview was rendered
```

**Critical requirements:**
1. The file must have a valid `#Preview` macro (not `PreviewProvider` — use the macro syntax)
2. The project must compile cleanly — `RenderPreview` on broken code will fail or show stale output
3. Xcode's preview canvas must be able to reach the view — ensure mock data is provided in the `#Preview` body

**Preview macro syntax (required for RenderPreview):**

```swift
// ✅ Correct — macro syntax, works with RenderPreview
#Preview("Light Mode") {
    ContentView()
        .environment(\.colorScheme, .light)
}

#Preview("Dark Mode") {
    ContentView()
        .environment(\.colorScheme, .dark)
}

// ❌ Old syntax — may not work with RenderPreview
struct ContentView_Previews: PreviewProvider {
    static var previews: some View { ... }
}
```

**Error responses:**
- `PREVIEW_BUILD_FAILED` — Compile errors present; fix via BuildProject first
- `PREVIEW_NOT_FOUND` — No `#Preview` with that name in that file
- `XCODE_NOT_RUNNING` — Xcode isn't open or MCP is disabled
- `PREVIEW_TIMEOUT` — Preview took >30s; usually means complex view or slow machine

---

## Documentation

### DocumentationSearch
Semantic search across Apple Developer Documentation, WWDC videos, and Swift API references. Powered by local MLX embeddings — no network required.

```
Input:
  query: string    — Natural language or symbol query
  platform?: string — Filter: "iOS" | "macOS" | "watchOS" | "tvOS" | "visionOS"
  type?: string    — Filter: "api" | "article" | "sample" | "video"
  limit?: int      — Max results (default: 5)

Output:
  results: Array<{
    title: string
    url: string
    platform: string[]
    snippet: string  — Relevant excerpt
    type: string
  }>
```

Usage examples:
```
DocumentationSearch("SwiftUI List selection binding iOS 18")
DocumentationSearch("glassEffect modifier visionOS")
DocumentationSearch("NavigationSplitView three column iPad")
DocumentationSearch("SF Symbol animated variable")
```

---

## Test Operations

### RunAllTests
Run the full test suite for the active scheme.

```
Input:
  scheme?: string  — Override scheme

Output:
  passed: int
  failed: int
  skipped: int
  failures: Array<{
    testName: string
    file: string
    line: int
    message: string
  }>
```

### RunSomeTests
Run specific test methods or test classes.

```
Input:
  tests: string[]  — Array of test identifiers, e.g.:
                     ["MyAppTests/ContentViewTests/testEmptyState",
                      "MyAppTests/ContentViewTests"]
  scheme?: string

Output:
  (same as RunAllTests)
```

---

## Swift REPL

### ExecuteSwift
Run Swift code in a REPL session connected to the running app or simulator.

```
Input:
  code: string  — Swift expression or statement to evaluate
  
Output:
  result: string  — Expression result or print output
  error?: string  — Any runtime error
```

Usage: Inspecting values, testing expressions, verifying logic without a full build. Not typically needed in design workflows.

---

## Notes on mcpbridge Limitations

- Requires **Xcode 26.3 or later** — does not exist in earlier versions
- Only one Xcode instance can be bridged at a time — use the frontmost workspace
- `RenderPreview` renders using the **iOS Simulator** internally — not the live running app
- `BuildProject` triggers the **active scheme** — set it explicitly in Xcode before agent sessions if your project has multiple schemes
- File paths are workspace-relative or absolute — be explicit to avoid ambiguity
- The bridge does not support adding/removing targets, modifying `.xcodeproj` structure, or managing signing — for that, use XcodeProj library or Tuist externally
