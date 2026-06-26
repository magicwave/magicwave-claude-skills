# SwiftUI Patterns Reference

Production-ready SwiftUI patterns for common UI components. All examples follow
Apple HIG conventions and include `#Preview` macros compatible with `RenderPreview`.

---

## Table of Contents
1. Navigation Structures
2. List Patterns
3. Detail Views
4. Sheets and Modals
5. Empty and Loading States
6. Typography System
7. Color and Materials
8. Animation Patterns
9. Mock Data Helpers

---

## 1. Navigation Structures

### iOS — NavigationStack (push/pop)
```swift
struct RootView: View {
    var body: some View {
        NavigationStack {
            ContentListView()
                .navigationTitle("My App")
                .navigationBarTitleDisplayMode(.large)
                .toolbar {
                    ToolbarItem(placement: .topBarTrailing) {
                        Button("Add", systemImage: "plus") { }
                    }
                }
        }
    }
}
```

### iOS — Tab Bar
```swift
struct AppRootView: View {
    var body: some View {
        TabView {
            Tab("Home", systemImage: "house") {
                HomeView()
            }
            Tab("Search", systemImage: "magnifyingglass") {
                SearchView()
            }
            Tab("Profile", systemImage: "person.circle") {
                ProfileView()
            }
        }
    }
}
```

### iPadOS/macOS — NavigationSplitView
```swift
struct SplitRootView: View {
    @State private var selection: Item?

    var body: some View {
        NavigationSplitView {
            SidebarView(selection: $selection)
        } detail: {
            if let item = selection {
                DetailView(item: item)
            } else {
                ContentUnavailableView("Select an item", systemImage: "sidebar.left")
            }
        }
    }
}
```

---

## 2. List Patterns

### Basic List with Section
```swift
struct ItemListView: View {
    let sections: [ItemSection]

    var body: some View {
        List {
            ForEach(sections) { section in
                Section(section.title) {
                    ForEach(section.items) { item in
                        ItemRow(item: item)
                    }
                }
            }
        }
        .listStyle(.insetGrouped)
    }
}

struct ItemRow: View {
    let item: Item

    var body: some View {
        HStack(spacing: 12) {
            Image(systemName: item.iconName)
                .font(.title3)
                .foregroundStyle(.tint)
                .frame(width: 28)
            VStack(alignment: .leading, spacing: 2) {
                Text(item.title)
                    .font(.body)
                Text(item.subtitle)
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
            Spacer()
            Image(systemName: "chevron.right")
                .font(.caption)
                .foregroundStyle(.tertiary)
        }
        .contentShape(Rectangle())
    }
}
```

### Swipe Actions
```swift
.swipeActions(edge: .trailing) {
    Button(role: .destructive) {
        deleteItem(item)
    } label: {
        Label("Delete", systemImage: "trash")
    }
}
.swipeActions(edge: .leading) {
    Button {
        pinItem(item)
    } label: {
        Label("Pin", systemImage: "pin")
    }
    .tint(.orange)
}
```

---

## 3. Detail Views

### Standard Detail with Hero Content
```swift
struct DetailView: View {
    let item: Item
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 0) {
                // Hero image / graphic
                AsyncImage(url: item.imageURL) { image in
                    image.resizable().aspectRatio(contentMode: .fill)
                } placeholder: {
                    Rectangle().fill(.fill.tertiary)
                }
                .frame(height: 280)
                .clipped()

                // Content
                VStack(alignment: .leading, spacing: 16) {
                    Text(item.title)
                        .font(.title.bold())
                    Text(item.body)
                        .font(.body)
                        .foregroundStyle(.secondary)
                }
                .padding(20)
            }
        }
        .ignoresSafeArea(.container, edges: .top)
        .navigationBarTitleDisplayMode(.inline)
        .toolbar {
            ToolbarItem(placement: .topBarTrailing) {
                ShareLink(item: item.shareURL)
            }
        }
    }
}
```

---

## 4. Sheets and Modals

### Bottom Sheet with Detents
```swift
struct ParentView: View {
    @State private var showSheet = false

    var body: some View {
        Button("Open Sheet") { showSheet = true }
            .sheet(isPresented: $showSheet) {
                SheetView()
                    .presentationDetents([.medium, .large])
                    .presentationDragIndicator(.visible)
                    .presentationCornerRadius(24)
            }
    }
}

struct SheetView: View {
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        NavigationStack {
            // Sheet content
            Text("Sheet content here")
                .navigationTitle("Title")
                .navigationBarTitleDisplayMode(.inline)
                .toolbar {
                    ToolbarItem(placement: .topBarLeading) {
                        Button("Cancel") { dismiss() }
                    }
                    ToolbarItem(placement: .topBarTrailing) {
                        Button("Done") { dismiss() }
                            .fontWeight(.semibold)
                    }
                }
        }
    }
}
```

### Confirmation Dialog (not Alert for multi-action)
```swift
.confirmationDialog("Are you sure?", isPresented: $showConfirmation, titleVisibility: .visible) {
    Button("Delete", role: .destructive) { performDelete() }
    Button("Cancel", role: .cancel) { }
}
```

---

## 5. Empty and Loading States

### ContentUnavailableView (iOS 17+)
```swift
// Empty state — use system component
ContentUnavailableView {
    Label("No Items", systemImage: "tray")
} description: {
    Text("Items you add will appear here.")
} actions: {
    Button("Add Item") { addItem() }
        .buttonStyle(.borderedProminent)
}

// Search empty state
ContentUnavailableView.search(text: searchText)

// Custom
ContentUnavailableView {
    Image(systemName: "wifi.slash")
        .font(.system(size: 56))
        .foregroundStyle(.secondary)
} description: {
    Text("No Connection")
        .font(.title2.bold())
    Text("Check your network settings and try again.")
        .foregroundStyle(.secondary)
} actions: {
    Button("Try Again", action: retry)
        .buttonStyle(.bordered)
}
```

### Loading Overlay
```swift
struct LoadingView<Content: View>: View {
    let isLoading: Bool
    @ViewBuilder let content: () -> Content

    var body: some View {
        content()
            .overlay {
                if isLoading {
                    ProgressView()
                        .scaleEffect(1.5)
                        .frame(maxWidth: .infinity, maxHeight: .infinity)
                        .background(.ultraThinMaterial)
                }
            }
    }
}
```

---

## 6. Typography System

```swift
// Use semantic font styles — never hardcoded sizes
Text("Title").font(.largeTitle.bold())
Text("Section Header").font(.title2.weight(.semibold))
Text("Body").font(.body)
Text("Caption").font(.caption).foregroundStyle(.secondary)
Text("Footnote").font(.footnote).foregroundStyle(.tertiary)

// Custom fonts with fallback
Text("Brand Name")
    .font(.custom("YourFont-Bold", size: 28, relativeTo: .title))
```

---

## 7. Color and Materials

```swift
// ✅ System semantic colors — adapt to light/dark automatically
Color.primary           // Main text
Color.secondary         // Secondary text (≡ .foregroundStyle(.secondary))
Color.accentColor       // App tint
Color.background        // Window/view background
Color(.systemGroupedBackground)  // Grouped list background

// ✅ Fill colors for shapes
Color(.systemFill)
Color(.secondarySystemFill)
Color(.tertiarySystemFill)

// ✅ Materials (Liquid Glass family)
.background(.regularMaterial)      // Standard frosted glass
.background(.ultraThinMaterial)    // Lightest
.background(.thickMaterial)        // Darkest blur

// iOS 26 — Liquid Glass effect
.glassEffect()                     // On controls
.glassEffect(.regular.interactive) // Interactive state

// ✅ Asset catalog custom color
Color("BrandPrimary")  // Defined in Assets.xcassets with light/dark variants

// ❌ Avoid
Color(red: 0.2, green: 0.4, blue: 0.8)  // Doesn't adapt to appearance
```

---

## 8. Animation Patterns

### Standard transitions
```swift
// State-driven animation — always use .animation(.spring, value:)
@State private var isExpanded = false

var body: some View {
    VStack {
        // ...
    }
    .animation(.spring(response: 0.3, dampingFraction: 0.8), value: isExpanded)
}

// Phase animator (iOS 17+)
Button("Animate") {
    withAnimation(.bouncy) {
        animationPhase.advance()
    }
}
```

### Reduce motion respect
```swift
@Environment(\.accessibilityReduceMotion) var reduceMotion

.animation(reduceMotion ? .none : .spring, value: triggered)
```

---

## 9. Mock Data Helpers

Every `#Preview` needs realistic data. Define mock data extensions alongside your models:

```swift
// In preview-only file or #if DEBUG block
extension Item {
    static let mock = Item(
        id: UUID(),
        title: "Sample Title",
        subtitle: "Supporting detail text here",
        iconName: "star.fill",
        date: Date()
    )

    static let mockData: [Item] = (1...8).map { i in
        Item(
            id: UUID(),
            title: "Item \(i)",
            subtitle: "Description for item \(i) with some detail",
            iconName: ["star.fill", "heart.fill", "bookmark.fill", "bell.fill"][i % 4],
            date: Date().addingTimeInterval(Double(i) * -86400)
        )
    }
}

// Usage in #Preview
#Preview("Default") {
    ItemListView(items: .mockData)
}

#Preview("Empty") {
    ItemListView(items: [])
}

#Preview("Single Item") {
    ItemListView(items: [.mock])
}
```

---

## Preview Variants Checklist

For every significant view, include:

```swift
#Preview("Light")       { MyView().preferredColorScheme(.light) }
#Preview("Dark")        { MyView().preferredColorScheme(.dark) }
#Preview("Large Type")  { MyView().environment(\.dynamicTypeSize, .accessibility2) }
#Preview("RTL")         { MyView().environment(\.layoutDirection, .rightToLeft) }
#Preview("iPad")        { MyView() }  // set device in preview canvas
#Preview("Empty State") { MyView(items: []) }
#Preview("Loading")     { MyView(isLoading: true) }
```

These map directly to `RenderPreview` calls — each named variant is independently capturable.
