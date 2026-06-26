# Snapshot Fallback Methods

Use these when `RenderPreview` via `xcrun mcpbridge` is unavailable (Xcode < 26.3,
MCP disabled, or preview engine not responding).

Ranked from most to least preferred for AI agent workflows.

---

## Method 1: Iron-Ham/XcodePreviews CLI (Recommended Fallback)

A purpose-built CLI for AI coding agents that captures `#Preview` output to PNG
without requiring Xcode's MCP bridge.

**How it works**: Parses Swift files → injects temporary PreviewHost target →
builds only required modules → launches in simulator → captures via simctl → cleans up.

**Setup** (one-time):
```bash
git clone https://github.com/Iron-Ham/XcodePreviews
cd XcodePreviews
swift build -c release
cp .build/release/xcode-previews /usr/local/bin/
```

**Usage**:
```bash
xcode-previews path/to/MyView.swift --output ~/Desktop/preview.png
xcode-previews path/to/MyView.swift --preview-name "Dark Mode" --output ~/Desktop/dark.png
xcode-previews path/to/MyView.swift --device "iPhone 16 Pro" --output ~/Desktop/preview.png
```

**Requires**: A booted simulator. Boot one first:
```bash
xcrun simctl boot "iPhone 16 Pro"
open -a Simulator
```

---

## Method 2: xcrun simctl Screenshot (Headless)

Captures the full simulator screen after launching the app.

**Setup** (one-time, add to project):

1. Add `EmergeTools/SnapshotPreviews` to your Package.swift:
```swift
.package(url: "https://github.com/EmergeTools/SnapshotPreviews.git", from: "0.9.0")
```

2. Run all preview snapshots:
```bash
xcodebuild test \
  -scheme MyApp \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro" \
  -testPlan PreviewSnapshots \
  -resultBundlePath ./Results.xcresult

xcrun xcresulttool export attachments \
  --path Results.xcresult \
  --output-path ./Snapshots/
```

This exports one PNG per `#Preview` macro in the project to `./Snapshots/`.

---

## Method 3: xcrun simctl io screenshot (Manual)

Simplest approach — capture whatever is currently showing on a booted simulator.

```bash
# Boot simulator
xcrun simctl boot "iPhone 16 Pro"

# Install and launch your app
xcodebuild build \
  -scheme MyApp \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro"

xcrun simctl install booted path/to/MyApp.app
xcrun simctl launch booted com.yourcompany.myapp

# Wait for view to load, then capture
sleep 3
xcrun simctl io booted screenshot \
  --type png \
  ~/Desktop/screenshot.png

# Clean status bar for documentation screenshots
xcrun simctl status_bar booted override \
  --time "9:41" \
  --batteryState charged \
  --batteryLevel 100 \
  --cellularMode active \
  --cellularBars 4

xcrun simctl io booted screenshot ~/Desktop/clean.png
```

---

## Method 4: ImageRenderer (Headless, No Simulator)

Pure Swift — renders SwiftUI views to PNG without any simulator.
Works in a macOS command-line tool or Swift package.

**When to use**: Rendering simple, self-contained views for documentation or
AI feedback when no Xcode/simulator is available.

**Limitation**: Cannot render UIKit-backed views (Maps, WebViews show gray placeholders).
Pure SwiftUI only.

**Setup** — create a Swift CLI tool:
```swift
// PreviewRenderer.swift
import SwiftUI
import AppKit

@MainActor
func renderView<V: View>(_ view: V, size: CGSize, outputPath: String) async {
    let renderer = ImageRenderer(content: view)
    renderer.proposedSize = .init(size)
    renderer.scale = 2.0  // @2x

    if let cgImage = renderer.cgImage {
        let nsImage = NSImage(cgImage: cgImage, size: size)
        if let tiffData = nsImage.tiffRepresentation,
           let bitmap = NSBitmapImageRep(data: tiffData),
           let pngData = bitmap.representation(using: .png, properties: [:]) {
            try? pngData.write(to: URL(fileURLWithPath: outputPath))
            print("Saved: \(outputPath)")
        }
    }
}

// Render a specific view
Task {
    await renderView(
        MyView(items: .mockData),
        size: CGSize(width: 390, height: 844),  // iPhone 16 Pro logical size
        outputPath: "/tmp/preview.png"
    )
}
```

**Build and run**:
```bash
swiftc PreviewRenderer.swift -o renderer -sdk $(xcrun --show-sdk-path --sdk macosx)
./renderer
```

---

## Method 5: pointfreeco/swift-snapshot-testing

Best for **visual regression testing** in a CI pipeline. Generates PNGs from
`#Preview` and UIHostingController-wrapped views.

**Add to Package.swift**:
```swift
.package(url: "https://github.com/pointfreeco/swift-snapshot-testing.git", from: "1.16.0")
```

**Write a test**:
```swift
import XCTest
import SnapshotTesting
import SwiftUI

final class SnapshotTests: XCTestCase {
    func testMyViewLightMode() {
        let view = MyView(items: .mockData)
        assertSnapshot(of: view, as: .image(layout: .device(config: .iPhone13)))
    }

    func testMyViewDarkMode() {
        let view = MyView(items: .mockData)
            .preferredColorScheme(.dark)
        assertSnapshot(of: view, as: .image(layout: .device(config: .iPhone13)))
    }
}
```

**Run and export**:
```bash
xcodebuild test \
  -scheme MyApp \
  -destination "platform=iOS Simulator,name=iPhone 16 Pro"

# Snapshot PNGs are saved to __Snapshots__/ directory alongside the test file
ls MyAppTests/__Snapshots__/SnapshotTests/
```

**First run** records reference images. Subsequent runs compare against them —
failures are saved as diff images you can inspect.

---

## Choosing the Right Method

| Situation | Best Method |
|-----------|------------|
| Xcode 26.3+ with MCP enabled | `RenderPreview` via mcpbridge (primary skill) |
| Xcode 26 but MCP disabled | Method 1: Iron-Ham/XcodePreviews CLI |
| Need all previews exported at once | Method 2: EmergeTools/SnapshotPreviews |
| Quick one-off simulator screenshot | Method 3: xcrun simctl io screenshot |
| Pure SwiftUI, no simulator | Method 4: ImageRenderer CLI tool |
| CI visual regression pipeline | Method 5: swift-snapshot-testing |
