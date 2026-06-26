# Apple Platform Guidelines Reference

Comprehensive, actionable platform-specific guidance distilled from Apple's Human Interface Guidelines. Quick lookup resource for design reviews.

---

## iOS (iPhone)

### Input & Orientation
- **Input method**: Touch-first
- **Primary orientation**: Portrait
- **Screen size category**: Compact
- **Orientations**: Support both portrait and landscape when possible

### Full-Screen Display
- Games and immersive experiences: Full-bleed (fill screen)
- Accommodate: Corner radius, sensor housing (Dynamic Island)
- Status bar: Hide only when adding value (e.g., full-screen video, games)

### Navigation & Gestures
- **Undo/Redo**: Three-finger swipe
- **Undo**: Shake device
- **Search field placement**: Prefer tab bar or toolbar (bottom preferred for one-handed use)

### Typography
- **Default**: 17pt
- **Minimum**: 11pt

### Controls & Hit Targets
- **Default size**: 44×44 pt
- **Minimum size**: 28×28 pt (avoid buttons at or below this)
- **Button layout**: Avoid full-width buttons; respect system margins

### Appearance
- **Background hierarchy**: systemGroupedBackground (grouped vs. plain backgrounds)
- **Dynamic system colors**: 30+ available

### Media & Special Features
- **Picture in Picture**: Supported for FaceTime and video playback

### Key Device Sizes (Resolution Scale)
| Device | Width×Height | Scale |
|--------|--------------|-------|
| iPhone 17 Pro Max | 440×956 pt | @3x |
| iPhone 16 | 393×852 pt | @3x |
| iPhone SE | 375×667 pt | @2x |
| iPhone 15/15 Pro | 390×844 pt | @3x |

---

## iPadOS (iPad)

### Input & Multitasking
- **Input methods**: Touch + pointer (trackpad, mouse, Apple Pencil)
- **Key feature**: Multitasking with resizable windows
- **Window behavior**: Apps can run in resizable windows; defer switching to compact view as long as possible

### Testing & Sizes
- **Test at**: Halves, thirds, quadrants of screen
- **Window design**: Account for minimum width/height requirements
- **Toolbar strategy**: Consider combining toolbar with tab bar

### Customization & Accessibility
- **Toolbar customization**: Support full customization by users
- **Full Keyboard Access**: Must be fully supported
- **Menu bar**: Hidden until revealed, centered; ensure all functions accessible via UI

### Pointer Interactions
- **Pointer effects**: Highlight, lift, hover states
- **Hit region padding**:
  - With bezel: ~12pt padding
  - No bezel: ~24pt padding

### Typography
- **Default**: 17pt
- **Minimum**: 11pt

### Controls & Hit Targets
- **Default size**: 44×44 pt
- **Minimum size**: 28×28 pt

### Key Device Sizes (Resolution Scale)
| Device | Width×Height | Scale |
|--------|--------------|-------|
| iPad Pro 12.9" | 1024×1366 pt | @2x |
| iPad Pro 11" | 834×1194 pt | @2x |
| iPad mini | 744×1133 pt | @2x |
| iPad (10.2") | 810×1080 pt | @2x |

---

## macOS

### Input & Navigation
- **Primary input**: Pointer (mouse, trackpad) and keyboard
- **Navigation paradigm**: Keyboard-heavy; standard shortcuts essential
- **Windows**: Multiple windows, standard arrangement

### Menu Bar & Application Structure
- **Standard menu bar order**: App > File > Edit > Format > View > [app-specific] > Window > Help
- **Critical rule**: Every toolbar item must have corresponding menu bar item
- **Settings location**: App menu (Command-Comma shortcut)

### Layout & Safe Zones
- **Controls at window bottom**: Avoid (use toolbar at top instead)
- **Camera housing area**: Avoid placing content in area at top edge
- **Toolbar position**: Top of window (not bottom)

### Typography
- **Default**: 13pt
- **Minimum**: 10pt

### Controls & Hit Targets
- **Default size**: 28×28 pt
- **Minimum size**: 20×20 pt

### Keyboard Shortcuts
- **Standard shortcuts**: 90+ defined in macOS (Command-S, Command-N, Command-W, etc.)
- **Custom shortcut modifier order**: Control, Option, Shift, Command
- **Undo/Redo**: Edit menu, Command-Z / Shift-Command-Z

### Appearance
- **Dynamic system colors**: 30+ available
- **Accent color system**: User-configurable via System Settings

### Menu Bar Extras
- **Icon height**: 24pt
- **Display format**: Menu bar item with menu (not popover)

### Accessibility
- **Full Keyboard Access**: Complete support required

---

## tvOS (Apple TV)

### Input & Navigation
- **Primary input**: Remote or game controller
- **Navigation paradigm**: Focus-based (no direct touch)
- **Viewing distance**: 10-foot UI (larger text, larger hit targets)

### Safe Zone & Layout
- **Safe zone insets**:
  - Top/Bottom: 60pt
  - Left/Right: 80pt
- **Grid specifications**:
  - 2-column: 860pt wide
  - Up to 9-column: 160pt wide
  - Horizontal spacing: 40pt minimum
  - Vertical spacing: 100pt minimum

### Typography
- **Default**: 29pt
- **Minimum**: 23pt

### Controls & Hit Targets
- **Default size**: 66×66 pt
- **Minimum size**: 56×56 pt

### Focus & Visual Feedback
- **Focus indication**: Don't use only color; use scaling and animation
- **Focus visible**: Always clear which element is focused

### Remote & Navigation
- **Siri Remote gestures**: Swipe (scroll), press (activate)
- **Back button behavior**:
  - Return to parent screen
  - At top level: Go to Home
  - In games: Open pause menu

### Media & Special Features
- **App icon**: 800×480 px rectangular with parallax layers
- **Search**: Specialized search keyboard with results displayed below
- **Picture in Picture**: Supported where applicable
- **Loading screens**:
  - Show after 2+ seconds threshold
  - Centered activity indicator
  - Black background

### Graphics & Display
- **Color preference**: Use translucent graphics over bright opaque (image retention concern on OLED displays)

---

## visionOS (Apple Vision Pro)

### Input & Interaction
- **Primary input**: Eye tracking + hand tracking
- **Indirect gestures**: Look + tap (finger/thumb contact at any distance)
- **Direct gestures**: Physically touch objects when close-up
- **Design paradigm**: Spatial, immersive, comfort-first

### Spatial Layout & Ergonomics
- **Component spacing**: ≥60pt apart (center-to-center minimum)
- **Content placement**: Keep within field of view; prefer horizontal layouts
- **Hand interaction**: Reserve area around hands for system overlays
- **Animation**: Reduce animation in periphery; don't anchor UI to head

### Materials & Appearance
- **Window material**: System "glass" material with translucency preferred
- **Interactive controls**: Liquid Glass material
- **Button/control layer**: Thin material
- **Sidebars**: Regular material
- **Dark elements**: Thick material
- **Color usage**: Sparingly on glass; prefer bold text and large areas over bright colors

### Typography
- **Default**: 17pt
- **Minimum**: 12pt

### Controls & Hit Targets
- **Default size**: 60×60 pt
- **Minimum size**: 28×28 pt

### App Icon
- **Base**: 1024×1024 px
- **Shape**: Circular mask applied
- **Layers**: 1-2 foreground layers recommended

### Navigation & Toolbars
- **System toolbar**: Position at window bottom, above window controls
- **Toolbar orientation**: Avoid vertical toolbars (confuse with vertical tab bars)
- **Menu style**: Avoid pull-down menus in toolbar

### Application Spaces
- **Shared Space**: Multiple apps can run; one active window at a time
- **Window management**: Single focused window receives input

### Collaboration & Presence
- **SharePlay**: Supported with spatial personas
- **Spatial layouts**: Side-by-side, surround, conversational templates available
- **Remote participants**: Appear as spatial personas

### Media Playback
- **Pause behavior**: Don't pause video when user looks away (natural eye movement)

### Accessibility
- **Keyboard shortcuts**: Organized in categories, visible when Command held
- **VoiceOver**: Direct Gesture mode for hand input support

---

## watchOS (Apple Watch)

### Input & Design Philosophy
- **Primary input**: Digital Crown, touch
- **Paradigm**: Glanceable information, wrist-based, minimal interaction
- **Screen**: Tiny, circular or rectangular (Series 10 and later)

### Layout & Safe Zones
- **Edge treatment**: Extend content edge-to-edge (bezel provides padding)
- **Control density**: Max 2-3 controls side-by-side
- **Scrolling**: Double-tap gesture for scrolling lists and toggling

### Typography
- **Default**: 16pt
- **Minimum**: 12pt
- **Text enlargement**: ≥140% (lower scaling than other platforms due to small screen)

### Controls & Hit Targets
- **Default size**: 44×44 pt
- **Minimum size**: 28×28 pt

### App Icon
- **Base**: 1088×1088 px
- **Shape**: Circular mask applied
- **Optimization**: Simplified designs work best at tiny size

### Digital Crown & Haptics
- **Digital Crown**: Provides linear haptic detents for precise input
- **Haptic feedback types**: Notification, up, down, success, failure, retry, start, stop, click

### Navigation & Bars
- **Toolbar placement**: Buttons in top corners or bottom areas
- **Primary action**: In scroll view (don't duplicate in toolbar)

### Media & Limitations
- **Video**: ≤30 seconds duration
- **Video codec**: H.264 at 160kbps@30fps
- **Video resolution**: 208×260 px (portrait)

### Workout Apps
- **Three-section layout**:
  - Left: Controls (start/stop, etc.)
  - Middle: Metrics (heart rate, pace, etc.)
  - Right: Media controls

### Advanced Features
- **Nearby Interactions**: Distance only (no direction information)
- **Game Center**: No system UI; appears on connected iPhone instead
- **Settings integration**: No system Settings UI for apps

### Key Device Sizes & Resolutions
| Device | Size | Width×Height | Scale |
|--------|------|--------------|-------|
| Ultra | 49mm | 422×514 px | @2x |
| Series 10 | 46mm | 416×496 px | @2x |
| Series 10 | 42mm | 374×446 px | @2x |
| Series 9/8 | 45mm | 396×476 px | @2x |
| Series 9/8 | 41mm | 352×430 px | @2x |

---

## Size Classes

Size classes describe the amount of horizontal and vertical space available. Used for adaptive layouts across devices and orientations.

| Width | Height | Common Contexts |
|-------|--------|-----------------|
| **Regular** | **Regular** | iPad full screen; large iPhone landscape; external displays |
| **Compact** | **Regular** | iPhone portrait (primary layout) |
| **Compact** | **Compact** | Small iPhone landscape |
| **Regular** | **Compact** | Large iPhone landscape |

### Usage Guidelines
- **Regular width + Regular height**: Deploy full-featured layouts, side-by-side panels
- **Compact width + Regular height**: Single-column layouts, full-height navigation; primary iPhone experience
- **Compact width + Compact height**: Simplified layouts, condensed controls; less common
- **Regular width + Compact height**: Horizontal stacks, secondary panels

---

## Cross-Platform Design Principles

### Consistency
- Respect platform conventions (menu bar on macOS, tab bar on iOS)
- Adapt interactions to input methods (touch vs. pointer vs. remote)

### Hierarchy
- Use size, color, and positioning to establish visual priority
- Ensure focus states are always clear

### Spacing
- Default controls are 44pt on iOS/iPadOS/watchOS, 28pt on macOS, 60pt on visionOS
- Respect system margins and safe zones per platform
- Minimum sizes prevent too-small touch targets

### Typography
- Scale text appropriately per platform (11pt minimum iOS → 23pt minimum tvOS)
- Ensure readability at intended viewing distance

### Accessibility
- Full Keyboard Access on macOS and iPadOS
- VoiceOver support across all platforms
- Don't rely on color alone for information
- Test with actual devices at various viewing distances
