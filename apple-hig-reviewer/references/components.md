# Apple HIG Components Reference Guide

Comprehensive guidance for reviewing iOS, iPadOS, macOS, tvOS, visionOS, and watchOS component implementations against Apple's Human Interface Guidelines.

---

## Toolbars

### General Principles
- **Composition**: View title + navigation controls + action items
- **Content Density**: Choose items deliberately to avoid overcrowding
- **Overflow Handling**: Define behavior for narrow toolbars; add "More" menu for secondary actions
- **Styling**: Reduce custom backgrounds; use `ScrollEdgeEffectStyle` for appropriate visual treatment
- **Title Specifications**:
  - Useful and concise (~15 characters maximum)
  - Never use app name in toolbar
  - Clear indication of current view context

### Navigation Standards
- **Buttons**: Standard Back/Close buttons only
- **Symbols**: Use standard system symbols; no text labels on navigation buttons
- **Appearance**: Consistent with platform conventions

### Action Items
- **Icon Preference**: Prefer symbols over text
- **Primary Action**: Use `.prominent` style at trailing edge
- **Symbols**: No bordered circle symbols
- **Spacing**: Separate text-labeled actions with `fixedSpace`

### Toolbar Positioning & Sections

#### Leading Edge (Fixed, Not Customizable)
- Back button (when applicable)
- Sidebar toggle
- View title
- Document menu

#### Center Section (Customizable on macOS/iPadOS)
- Common controls
- Collapses to overflow menu when space constrained
- Optional on iOS

#### Trailing Edge (Always Visible)
- Inspector controls
- Search action
- More menu (⋯)
- Primary action (use `.prominent`)

### Group Limits & Organization
- **Maximum Groups**: 3 per toolbar
- **Text-Labeled Actions**: Separate with `fixedSpace` to avoid visual collision
- **Overflow**: Secondary items automatically move to More menu

### Platform-Specific Guidelines

#### iOS
- **Large Title Mode**: Transitions from large to standard title on scroll
- **Prioritization**: Limit to essential actions in toolbar
- **Tab Bar Integration**: Use tab bar for primary navigation

#### iPadOS
- **Combined Navigation**: Integrate toolbar with tab bar
- **Horizontal Space**: Leverage wider screen for more toolbar items
- **Customization**: Support customizable center items

#### macOS
- **Title Bar Integration**: Toolbar integrated into window title bar
- **Menu Bar Requirement**: Every toolbar item must have corresponding menu bar entry
- **Customization**: Support customizable items via ⌘+` shortcut

#### visionOS
- **Position**: Bottom of window
- **Visual Treatment**: Variable blur effects
- **Preferences**: Prefer system toolbar over custom implementations
- **Layout**: Horizontal orientation only (avoid vertical toolbars)
- **Menus**: Avoid pull-down menus in favor of toolbar actions

#### watchOS
- **Button Positions**: Top corners or bottom of screen
- **Primary Action**: Place in scrollable content area when possible
- **Space Constraint**: Highly limited; prioritize essential actions only

---

## Menu Bar (macOS/iPadOS)

### Standard Menu Order
1. **App Menu** (application name)
2. **File**
3. **Edit**
4. **Format** (when applicable)
5. **View**
6. **App-Specific Menus** (1–2 custom menus)
7. **Window**
8. **Help**

### Standard Menu Contents

#### App Menu
- About [App Name]
- Settings (⌘,)
- Services
- Hide [App Name] (⌘H)
- Hide Others (⌘⌥H)
- Show All
- Quit [App Name] (⌘Q)

#### File Menu
- New (⌘N)
- Open (⌘O)
- Open Recent
- Close (⌘W)
- Save (⌘S)
- Duplicate
- Rename
- Move To
- Export As
- Revert To
- Page Setup
- Print (⌘P)

#### Edit Menu
- Undo (⌘Z)
- Redo (⌘⇧Z)
- Cut (⌘X)
- Copy (⌘C)
- Paste (⌘V)
- Delete
- Select All (⌘A)
- Find (⌘F)
- Spelling and Grammar
- Substitutions

### Menu Bar Behaviors
- **Item Visibility**: Always show same menu items; disable rather than hide
- **Keyboard Shortcuts**: Support all standard shortcuts consistently
- **Dynamic Items**: Reveal via modifier keys (⌘, ⌘⌥, etc.) only in menu bar menus
- **Consistency**: Never hide menu items; disable them when unavailable

### iPadOS Menu Bar
- **Visibility**: Hidden until revealed by user gesture
- **Position**: Centered on screen
- **Contents**: No extra items; only essential commands
- **UI Accessibility**: Ensure all functions accessible via standard UI controls

### Menu Bar Extras (macOS)
- **Icon Size**: 24pt height maximum
- **Presentation**: Display menu, not popover
- **Reliability**: Don't rely on always being visible (system may hide for space)
- **Overflow**: System may remove extras in crowded menu bar scenarios

---

## Search Fields

### Fundamental Behavior
- **Placeholder Text**: Descriptive and specific (not generic "Search")
- **Timing**: Start search immediately when user begins typing
- **Suggestions**: Display before and during typing
- **Results Simplification**: Categorize, filter, and organize results logically

### Scope Controls & Filtering
- **Scope Buttons**: Allow category filtering above or below search field
- **Search Tokens**: Display previous search terms as removable tokens
- **Filtering**: Support attribute-based filtering (date, type, author, etc.)

### iOS Placement Options
1. **Tab Bar** (bottom navigation bar)
2. **Toolbar** (inline at top, below navigation bar)
3. **Inline with Content** (within scroll view, collapses on scroll)

**Recommendation**: Prefer bottom toolbar placement for consistency.

### iPadOS & macOS Placement
- **Preferred**: Trailing edge of toolbar
- **Alternative**: Top of sidebar or dedicated search header
- **Width**: Expand to fill available horizontal space

### tvOS
- **Specialized Keyboard**: Present full-screen keyboard with results area below
- **Navigation**: Arrow keys navigate between keyboard and results
- **Layout**: Results grid or list format below input

### watchOS
- **Full Screen**: Text input covers entire watch screen
- **Minimal Results**: Show only most relevant results
- **Quick Return**: Tapping result returns to previous screen

---

## Navigation & Search Patterns

### Search as Primary Interface
- **Priority**: Use search field as primary discovery method when applicable
- **Visibility**: Make search prominent in navigation
- **Discoverability**: Clearly indicate search is available

### Personalization
- **Recent Searches**: Display list of recent search queries
- **Suggestions**: Offer context-relevant suggestions
- **Favorites**: Allow saving frequent searches

### Privacy Considerations
- **History**: Consider privacy implications before persisting search history
- **Transparency**: Disclose what search data is retained
- **Controls**: Provide clear option to clear history

### Spotlight Integration (iOS/macOS)
- **Searchability**: Make all app content searchable via Spotlight
- **Metadata**: Provide rich metadata (title, description, image) for better indexing
- **Deep Linking**: Direct users to specific content when selected from Spotlight

---

## Menus & Actions

### Context Menus
- **Activation**: Long press (iOS), right-click (macOS), or secondary click
- **Content**: 2–5 relevant actions for the specific context
- **Destructive Actions**: Place at bottom with red text
- **Disable**: Disable rather than remove unavailable actions

### Edit Menus
- **Standard Items**: Undo, Redo, Cut, Copy, Paste, Delete, Select All
- **Custom Items**: Add app-specific editing actions below standard items
- **Keyboard Shortcuts**: Provide standard keyboard equivalents

### Dock Menus (macOS)
- **Activation**: Right-click on app icon in Dock
- **Content**: Quick actions relevant to app state
- **Count**: 2–8 actions maximum

### Activity Views (Share/Export)
- **Purpose**: Share content via Mail, Messages, AirDrop, etc.
- **Data**: Provide appropriate data representation (text, image, URL)
- **Customization**: Offer multiple share destinations
- **Preview**: Show what will be shared

### Buttons
- **Labels**: Clear, concise action text (e.g., "Delete", "Add", "Save")
- **Style**: Primary (filled), secondary (outlined), or tertiary (text-only)
- **Primary Action**: Single per screen; use prominent style

### Pop-Up Buttons
- **Default Selection**: Always show current selection
- **Menu Items**: 2–15 items (more requires search/filter)
- **Grouping**: Separate related items with dividers

### Pull-Down Buttons
- **Appearance**: Reveal menu on press
- **Content**: Actions or options
- **Distinction**: Pull-down triggers action; pop-up shows state

### Home Screen Quick Actions (iOS)
- **Count**: Up to 4 actions maximum
- **Purpose**: Common or predictable tasks
- **Icons**: Use SF Symbols
- **Testing**: Verify on multiple devices and orientations

---

## Presentation Components

### Action Sheets & Alerts
- **Action Sheets**: Present at bottom of screen on iOS; centered popover on iPadOS/macOS
- **Alerts**: Modal dialogs with clear message and actionable buttons
- **Destructive Actions**: Display as red; require confirmation
- **Button Order**: Affirm (right), Cancel (left)

### Page Controls
- **Indicator Style**: Dots or custom indicators showing current page
- **Count**: Clear indication of total pages
- **Navigation**: Tap to navigate to specific page when applicable
- **Visibility**: Hide when single page of content

### Panels
- **Detachable**: Allow separation from main window (macOS/visionOS)
- **Resizable**: Support user-defined dimensions
- **Persistence**: Remember size and position between sessions

### Popovers
- **Trigger**: Tap button, long press, or click
- **Dismissal**: Tap outside or press Escape
- **Arrow**: Point to source control
- **Size**: Constrain to readable content (max ~400pt width)

### Scroll Views
- **Indicators**: Show scroll position; hide when content fits
- **Deceleration**: Smooth, natural momentum scrolling
- **Edge Effects**: Use system bounce or scroll edge effect as appropriate
- **Safe Area**: Respect safe area insets on notched/Dynamic Island devices

### Sheets
- **Presentation**: Slide up from bottom (iOS); centered modal (macOS/iPadOS)
- **Dismissal**: Swipe down (iOS) or click background
- **Blur**: Semi-transparent blur behind sheet
- **Minimal Height**: Support collapse to minimal form on iPadOS/macOS

### Windows
- **Appearance**: Consistent with platform (window chrome, title bar, etc.)
- **Sizing**: Smart default sizes; remember user resizing
- **Position**: Cascade new windows; remember last position
- **Close**: Support standard close button

---

## Selection & Input Components

### Color Wells
- **Appearance**: Square swatch showing selected color
- **Interaction**: Click/tap to open color picker
- **Picker**: Standard system color picker (HCL or RGB model)
- **Default**: Show sensible default color

### Combo Boxes
- **Input**: Text entry field with dropdown suggestions
- **Filtering**: Filter suggestions as user types
- **Selection**: Allow typing exact value or selecting from list
- **Autocomplete**: Optional; suggest completions if appropriate

### Digit Entry Views (watchOS)
- **Input Method**: Specialized picker for numeric entry
- **Range**: Define min/max values
- **Haptics**: Provide feedback on selection
- **Default**: Clear default value

### Image Wells
- **Appearance**: Frame showing current image
- **Interaction**: Click/tap to open image picker
- **Drag & Drop**: Support drag-and-drop image assignment
- **Placeholder**: Show placeholder when empty

### Pickers
- **Wheels**: Scrollable columns for selection (date, time, list items)
- **Inline**: Compact picker integrated in forms
- **Appearance**: Consistent spacing between options
- **Feedback**: Haptic feedback on selection (iOS)

### Segmented Controls
- **Options**: 2–5 mutually exclusive options
- **Labels**: Clear, concise option titles (~5–10 characters)
- **Icons**: Use symbols or simple icons
- **Appearance**: Tinted background; selected segment highlighted
- **Responsiveness**: Immediate action on selection

### Sliders
- **Range**: Clear min/max endpoints
- **Thumb**: Easily tappable (minimum 44pt)
- **Feedback**: Live value display or haptic feedback
- **Constraints**: Support discrete steps or continuous range
- **Vertical/Horizontal**: Platform appropriate (mostly horizontal)

### Steppers
- **Controls**: Plus/minus buttons for numeric adjustment
- **Value Display**: Show current value between buttons
- **Range**: Define logical limits
- **Wrapping**: Cycle values or stop at limits
- **Increment**: Specify step size

### Text Fields
- **Placeholder**: Helpful, descriptive placeholder text
- **Keyboard Type**: Context-specific keyboard (email, number, phone, etc.)
- **Return Key**: Appropriate label (Search, Send, Go, Done, etc.)
- **Capitalization**: Smart capitalization rules for text type
- **Correction**: Spell-check and autocorrect as appropriate
- **Validation**: Real-time feedback on invalid entries
- **Secure Entry**: Dot masking for passwords

### Toggles (Switches)
- **On/Off State**: Clear visual distinction between states
- **Animation**: Smooth transition between states
- **Haptics**: Tactile feedback on tap (iOS)
- **Labels**: Optional label to left (iPadOS/macOS)
- **Accessibility**: Clear on/off semantics

### Virtual Keyboards
- **Type**: Context-appropriate keyboard (standard, email, number, phone, URL, etc.)
- **Appearance**: System keyboard styling
- **Shortcuts**: Provide predictive text and quick actions
- **Return Key**: Contextually labeled return key

---

## Status Components

### Activity Rings
- **Purpose**: Show progress toward daily activity goals (Apple Watch)
- **Colors**: Move (red), Exercise (green), Stand (blue)
- **Appearance**: Circular progress indicator
- **Animation**: Smooth fill animation as progress updates
- **Tap Target**: 44pt minimum for watch interactions

### Gauges
- **Purpose**: Visual representation of scalar values (0–100%)
- **Appearance**: Circular or linear gauge with fill
- **Label**: Show value numerically and with descriptive label
- **Color**: Use semantic colors (green = good, red = alert, etc.)
- **Animation**: Smooth transition when value changes

### Progress Indicators
- **Linear Progress**: Horizontal bar showing percent complete
- **Circular Progress**: Spinner or ring for indeterminate progress
- **Appearance**: Tinted fill over background
- **Labels**: Optional label showing percent or estimated time remaining
- **Determinate vs. Indeterminate**: Use determinate when duration is known

### Rating Indicators
- **Star Rating**: 5-star or 10-point scale (common patterns)
- **Appearance**: Filled/empty stars or custom symbols
- **Interactive**: Allow user to set rating by tapping
- **Visual Hierarchy**: Distinguish current vs. highlighted state
- **Accessibility**: Provide numeric value alternative for assistive tech

---

## Component Implementation Checklist

When reviewing components, verify:

- [ ] **Behavior**: Component behaves according to platform conventions
- [ ] **Accessibility**: Full VoiceOver/Switch Control support; semantic labels
- [ ] **Responsiveness**: Appropriate sizing; works on small/large screens
- [ ] **Animation**: Smooth, purposeful transitions; respects reduced motion preference
- [ ] **Styling**: Consistent with system appearance; respects dark/light mode
- [ ] **Touch Targets**: Minimum 44pt (iOS), appropriate spacing between elements
- [ ] **Keyboard Support**: Full keyboard navigation on macOS/iPadOS; appropriate input method on mobile
- [ ] **Localisation**: Text fits in other languages; RTL-aware layout where needed
- [ ] **Error States**: Clear feedback for invalid input; helpful error messages
- [ ] **Performance**: Smooth 60fps (iOS/iPadOS/macOS) or 90fps (120Hz devices); responsive interaction
