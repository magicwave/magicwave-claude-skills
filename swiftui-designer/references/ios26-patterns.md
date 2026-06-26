# iOS 26 / Liquid Glass Design Patterns

Reference for iOS 26, iPadOS 26, macOS 26, and visionOS 2 design language.
The dominant new design system is **Liquid Glass** — a physically-based material that
blurs, refracts, and tints content beneath it. This file covers idioms, APIs, and
common patterns.

---

## Core Principle: Layer Separation

iOS 26 enforces a strict visual hierarchy with three layers:

```
┌─────────────────────────────┐
│  Controls Layer             │  ← Liquid Glass lives here
│  (toolbars, tab bars, pills)│
├─────────────────────────────┤
│  Interface Layer            │  ← Your app UI
│  (cards, sheets, forms)     │
├─────────────────────────────┤
│  Content Layer              │  ← Raw content (photos, text, maps)
│  (background, wallpaper)    │
└─────────────────────────────┘
```

**Rule**: Liquid Glass belongs on the Controls Layer, not the Content Layer.
Do not put `glassEffect` on content cards or body text backgrounds.

---

## `.glassEffect()` Modifier

```swift
// Basic glass effect — applies to any view
Button("Action") { }
    .buttonStyle(.glass)  // System button with glass style

// Manual glass on any shape
RoundedRectangle(cornerRadius: 16)
    .fill(.clear)
    .glassEffect()

// Glass variants
.glassEffect(.regular)             // Default
.glassEffect(.regular.interactive) // Pressed/interactive state
.glassEffect(.thin)                // Less prominent
.glassEffect(.thick)               // More prominent, less see-through
.glassEffect(.ultraThin)           // Nearly invisible glass

// Tinted glass
.glassEffect(.regular.tinted(.blue))

// Disable glass
.glassEffect(.none)
```

### Common glass use cases

```swift
// Floating action button
Button(action: addItem) {
    Image(systemName: "plus")
        .font(.title2.weight(.semibold))
        .frame(width: 56, height: 56)
}
.buttonStyle(.glass)
.clipShape(Circle())

// Toolbar / control strip
HStack(spacing: 12) {
    ForEach(tools) { tool in
        Button(action: tool.action) {
            Image(systemName: tool.icon)
        }
        .buttonStyle(.glass)
    }
}
.padding(8)
.background(.regularMaterial)
.clipShape(RoundedRectangle(cornerRadius: 20))

// Floating pill label
Text("New")
    .font(.caption.bold())
    .padding(.horizontal, 10)
    .padding(.vertical, 5)
    .glassEffect(.regular.tinted(.blue))
    .clipShape(Capsule())
```

---

## Updated Navigation Components

### Tab Bar (iOS 26 — floating glass bar)
```swift
TabView {
    Tab("Home", systemImage: "house.fill") {
        HomeView()
    }
    Tab("Library", systemImage: "books.vertical.fill") {
        LibraryView()
    }
    Tab("Profile", systemImage: "person.crop.circle.fill") {
        ProfileView()
    }
}
.tabViewStyle(.sidebarAdaptable)  // Collapses to floating bar on iPhone
```

The system applies Liquid Glass to the tab bar automatically on iOS 26.
Do not try to manually style the tab bar background.

### NavigationBar with Glass
```swift
.navigationBarTitleDisplayMode(.large)
// Glass toolbar appearance is automatic on iOS 26
// Use .toolbarBackground(.hidden, for: .navigationBar) for immersive layouts
.toolbarBackground(.hidden, for: .navigationBar)
.toolbar {
    ToolbarItem(placement: .topBarTrailing) {
        Button("Edit") { }
            .buttonStyle(.glass)
    }
}
```

---

## Sheet and Overlay Design

### Adaptive Sheet Presentation
```swift
.sheet(isPresented: $showSheet) {
    SheetView()
        .presentationDetents([.height(320), .large])
        .presentationBackground(.regularMaterial)  // Glass sheet
        .presentationCornerRadius(28)
        .presentationDragIndicator(.visible)
}
```

### Inline Card with Glass
```swift
struct GlassCard<Content: View>: View {
    @ViewBuilder let content: () -> Content

    var body: some View {
        content()
            .padding(16)
            .background(.regularMaterial)
            .clipShape(RoundedRectangle(cornerRadius: 20, style: .continuous))
            .shadow(color: .black.opacity(0.08), radius: 8, y: 4)
    }
}
```

---

## Typography Updates (iOS 26)

```swift
// New display font variant
Text("Hero Title")
    .font(.system(size: 52, weight: .black, design: .rounded))

// Vibrant text over glass / blurred background
Text("Overlay text")
    .foregroundStyle(.primary)  // Automatically vibrant over materials

// Use .fontDesign for personality without custom fonts
Text("App Name")
    .fontDesign(.rounded)  // Friendly, modern
Text("Data Value")
    .fontDesign(.monospaced)  // Technical, precise
```

---

## SF Symbols 7 (iOS 26)

New in SF Symbols 7:
- **Expressive animations** — `.wiggle`, `.rotate`, `.breathe`, `.boing`
- **Variable color** fills based on a 0.0–1.0 value
- **Hierarchical rendering** — multi-layer automatic coloring

```swift
// Animated symbol (iOS 17+ APIs, enhanced in iOS 26)
Image(systemName: "bell.fill")
    .symbolEffect(.bounce, value: notificationCount)

Image(systemName: "wifi", variableValue: signalStrength)
    .symbolRenderingMode(.hierarchical)
    .foregroundStyle(.tint)

// New iOS 26 animation style
Image(systemName: "heart.fill")
    .symbolEffect(.wiggle.up, options: .repeating)
```

---

## visionOS 2 Specifics

```swift
// Ornaments — floating UI panels attached to a window
.ornament(attachmentAnchor: .scene(.bottom)) {
    HStack { /* toolbar content */ }
        .glassBackgroundEffect()
        .padding(8)
}

// Volumetric content
.windowStyle(.volumetric)
.frame(depth: 200)

// Hover effects
.hoverEffect(.lift)    // Raises element on look/hover
.hoverEffect(.highlight) // Gentle highlight

// Spatial audio indication
.accessibilitySpeechAdjustedPitch(1.2)
```

---

## Anti-Patterns to Avoid on iOS 26

```swift
// ❌ Don't apply glass to content cards
VStack { Text("Article content here...") }
    .glassEffect()  // Wrong — glass on content layer

// ❌ Don't shadow over glass surfaces
Button("Tap") { }
    .buttonStyle(.glass)
    .shadow(radius: 20)  // Clashes with glass refractive appearance

// ❌ Don't use opaque backgrounds on floating controls
HStack { /* toolbar */ }
    .background(Color.white)  // Defeats the purpose of the controls layer

// ❌ Don't use custom tab bar styling
.tabViewStyle(.page)  // Wrong for primary navigation
// Use .sidebarAdaptable or default TabView

// ✅ Instead — trust the system
HStack { /* toolbar */ }
    .background(.regularMaterial)  // Adaptive glass material
    .clipShape(RoundedRectangle(cornerRadius: 20))
```

---

## Preview Setup for iOS 26

```swift
#Preview("iOS 26 — Light") {
    ContentView()
        .preferredColorScheme(.light)
}

#Preview("iOS 26 — Dark") {
    ContentView()
        .preferredColorScheme(.dark)
}

// Preview with wallpaper (shows glass refractive behavior)
#Preview("Glass over content") {
    ZStack {
        // Simulated content layer
        LinearGradient(colors: [.blue, .purple], startPoint: .top, endPoint: .bottom)
            .ignoresSafeArea()
        ContentView()
    }
}
```

The glass refractive effect only shows in Xcode Preview when there's content below it.
Always include a background layer in your previews to validate glass appearance.
