# Apple HIG Foundations Reference

Comprehensive, actionable guidance distilled from Apple's Human Interface Guidelines for reviewing app designs across all Apple platforms.

---

## Accessibility

### Vision: Typography

Designers must support readable text at all accessibility levels by respecting platform-specific font size defaults and minimums, implementing Dynamic Type support, and maintaining proper contrast ratios.

**Default and Minimum Font Sizes**

| Platform | Default | Minimum |
|----------|---------|---------|
| iOS | 17pt | 11pt |
| macOS | 13pt | 10pt |
| tvOS | 29pt | 23pt |
| visionOS | 17pt | 12pt |
| watchOS | 16pt | 12pt |

**Dynamic Type Support**

- All platforms must support Dynamic Type scaling up to 200% enlargement
- watchOS supports up to 140% enlargement
- Ensure layouts remain functional and readable at maximum sizes
- Test interface with largest accessibility text setting enabled

**Contrast Ratios (WCAG AA Compliance)**

- Text 17pt or smaller: minimum 4.5:1 contrast ratio
- Text 18pt or larger: minimum 3:1 contrast ratio
- Bold text 18pt or larger: minimum 3:1 contrast ratio
- Apply contrast ratios to text and background interactions

**System Colors with Accessible Variants**

- Use system-provided colors that automatically adapt for accessibility
- Leverage accessible variants that adjust for color-blind users
- Don't hard-code color values that override system accessibility features
- Verify color appearance in Accessibility Inspector on each platform

**Information Conveyed Beyond Color**

- Never rely on color alone to communicate meaning or status
- Supplement color with text labels, icons, patterns, or shapes
- Example: indicate status changes with both color and text or symbol
- Test interface with color-blind simulator (Simulator accessibility settings)

---

### Hearing: Audio and Video

Provide alternative ways to access audio and video content for users with hearing loss.

**Requirements**

- **Captions**: Include synchronized text for all speech and relevant sounds
- **Subtitles**: Translated text for spoken dialogue (if applicable)
- **Audio Descriptions**: Narrated descriptions of important visual information during silent moments
- **Transcripts**: Full text record of audio content (downloadable or displayed separately)
- **Haptics**: Supplement audio cues with tactile feedback when appropriate

**Implementation Details**

- Ensure captions are always available (not optional-only experience)
- Position captions clearly without obscuring critical video content
- Use standard caption file formats (WebVTT, SRT, CEA-608/708 for video)
- Test caption accuracy and timing synchronization

---

### Mobility: Touch and Input Controls

Ensure all interactive elements meet size requirements and provide multiple interaction methods.

**Control Sizes (Minimum Touch Target)**

| Platform | Default | Minimum |
|----------|---------|---------|
| iOS | 44×44 pt | 28×28 pt |
| macOS | 28×28 pt | 20×20 pt |
| tvOS | 66×66 pt | 56×56 pt |
| visionOS | 60×60 pt | 28×28 pt |
| watchOS | 44×44 pt | 28×28 pt |

**Spacing and Padding**

- When bezel or screen edges are present: minimum 12pt padding around controls
- Without bezel or safe area constraints: minimum 24pt padding between interactive elements
- Respect Safe Area on iOS/iPadOS (Dynamic Island, camera housing, Home indicator)

**Gesture and Input Alternatives**

- Support simple, discoverable gestures (tap, long press, swipe)
- Provide alternatives for complex multi-finger gestures
- Enable Voice Control for all primary actions and navigation
- Support Switch Control for users with mobility limitations
- Test with actual assistive technology, not just Accessibility settings

**Additional Accessibility Features**

- Ensure keyboard navigation works logically across entire app
- Support Hardware Keyboard with full shortcut support
- Make interactive elements clearly identifiable and focusable
- Minimize rapid interaction requirements

---

### Cognitive: Consistency and Clarity

Design predictable, understandable interfaces that reduce cognitive load.

**Interaction Consistency**

- Use consistent terminology, controls, and interaction patterns throughout app
- Follow platform conventions for gesture and navigation behavior
- Keep interactions simple and predictable

**Time-Based Elements**

- Avoid or minimize time-boxed elements (alerts that disappear automatically)
- If time limits are necessary, allow users to extend them
- Provide clear warnings before time-sensitive actions

**Motion and Animation**

- Respect the Reduce Motion accessibility setting
- Reduce or remove animations for users with vestibular disorders
- Test interface with Reduce Motion enabled in device settings
- Provide static alternatives for animated content

**Assistive Access**

- Simplify interface for Assistive Access mode (larger controls, fewer options)
- Group related functions clearly
- Provide single-tap access to essential actions where possible

---

### visionOS: Spatial Comfort

Design for spatial awareness and prevent discomfort in augmented reality environments.

**Field of View and Content Placement**

- Keep primary content centered and within comfortable field of view
- Avoid placing important elements in extreme periphery
- Test content positioning at different distances from user

**Layout Orientation**

- Prefer horizontal layouts over vertical rotations
- Arrange content to feel natural in three-dimensional space
- Avoid extreme perspective transformations

**Animation in Peripheral Vision**

- Reduce animation frequency and movement in app periphery
- Avoid rapidly moving objects outside focal area
- Keep primary animations in central viewing area

**Head Anchoring**

- Never anchor content directly to user's head movement
- Allow content to occupy space independent of head position
- Prevent disorienting effects from head-locked animations

---

## Color

### Consistent Color Usage

Use color consistently to communicate meaning and maintain clarity.

**Core Principles**

- Never use the same color to represent different meanings or statuses
- Establish a consistent color language throughout the app
- Map specific colors to specific meanings (e.g., red for error, green for success)
- Apply colors uniformly across all similar interface elements

### System Color Support

Support light, dark, and increased contrast appearances across all platforms.

**Dynamic System Colors**

- Always use system-defined colors provided by Apple
- Never hard-code RGB or hex color values for system colors
- System colors automatically adapt to device settings, appearance, and accessibility needs
- Verify colors render correctly in both light and dark modes

**Appearance Variants**

- Test interface in Light Appearance, Dark Appearance, and Increased Contrast
- Ensure sufficient contrast in all appearance modes
- Leverage system color variants designed for accessibility

---

### Wide Color Support (Display P3)

Support Display P3 color gamut for enhanced color richness on capable devices.

**Implementation**

- Create assets using Display P3 color space when applicable
- Ensure sRGB fallback for devices without wide color support
- Use color management tools to verify appearance across devices
- Don't assume all users have wide color displays

---

### Liquid Glass and Material Design

Implement Liquid Glass (iOS 18, macOS 15, visionOS 2+) for floating control layers.

**Liquid Glass Principles**

- Forms a distinct control layer floating above content layer
- Never use Liquid Glass in the primary content layer
- Creates visual separation and hierarchy through transparency and blur

**Regular Variant**

- Blurs content beneath and adjusts luminosity
- Maintains legibility of controls
- Use as default for most control backgrounds

**Clear Variant**

- Highly translucent, minimal blur
- Ideal for floating controls over media or images
- Add 35% dark dimming on bright backgrounds to ensure readability
- Test readability on varied background content

**Material Thickness Standards**

- **ultraThin**: Minimal visual weight, maximum transparency
- **thin**: Subtle presence, for interactive elements
- **regular**: Default thickness for most controls
- **thick**: Greater visual presence, for emphasized areas

**visionOS Material Usage**

- Windows use system "glass" material by default
- Prefer translucency over fully opaque backgrounds
- Use **thin** material for interactive controls
- Use **regular** material for sidebars and secondary areas
- Use **thick** material for dark elements requiring emphasis

**watchOS Material Usage**

- Apply materials for context in full-screen modals
- Ensure readability against watch band visibility
- Test appearance with Liquid Glass on supported devices

---

### Platform-Specific Color Palettes

**iOS and iPadOS Background Hierarchy**

| Color | Usage |
|-------|-------|
| `systemBackground` | Primary background layer |
| `secondarySystemBackground` | Secondary grouped content layer |
| `tertiarySystemBackground` | Tertiary grouped content layer |
| `systemGroupedBackground` | Grouped table/collection background |
| `secondarySystemGroupedBackground` | Secondary grouped section background |
| `tertiarySystemGroupedBackground` | Tertiary grouped section background |

**iOS and iPadOS Foreground Colors**

| Color | Usage |
|-------|-------|
| `label` | Primary text/foreground |
| `secondaryLabel` | Secondary text, disabled states |
| `tertiaryLabel` | Tertiary text, subtle information |
| `quaternaryLabel` | Quaternary text, very subtle information |
| `placeholderText` | Input field placeholder text |
| `separator` | Visual separators and dividers |
| `link` | Interactive links (blue by default) |

**macOS Color System**

- macOS provides 30+ dynamic colors for different UI elements
- All colors automatically adapt to Light, Dark, and Increased Contrast modes
- Use accent color system for brand consistency
- Avoid overriding system colors with custom palettes

**visionOS Color Application**

- Use color sparingly on glass materials
- Rely on bold text and large color areas over subtle tints
- Avoid color combinations that reduce clarity through transparency
- Ensure colors remain distinct when viewed through glass material

---

### Inclusive Color Design

Design color usage that works for all users, regardless of color perception or cultural context.

**Color-Blind Accessibility**

- Never rely on color alone to communicate critical information
- Use patterns, textures, or labels alongside color
- Test interface with Color Blindness simulator in Accessibility Inspector
- Ensure sufficient contrast for red-green and blue-yellow color blindness

**Cultural Considerations**

- Research color meaning in target markets and cultures
- Avoid color combinations with negative cultural associations
- Test localized versions with native speakers and cultural advisors

---

## App Icons

### Design Principles

Create recognizable, distinctive app icons using layered design that works across all platforms.

**Layered Design and System Effects**

- Design icons as vector files with distinct layers
- System applies visual effects automatically:
  - Specular highlights
  - Shadows
  - Bevels
- Never pre-apply masking, custom shaders, or visual effects
- Let system rendering create final appearance

**Platform-Specific Dimensions and Masks**

| Platform | Dimensions | Mask Shape |
|----------|-----------|-----------|
| iOS/iPadOS | 1024×1024 px | Square with rounded corners (system-applied) |
| macOS | 1024×1024 px | Square with rounded corners (system-applied) |
| tvOS | 800×480 px | Rectangular (no mask) |
| visionOS | 1024×1024 px | Circular (system mask) |
| watchOS | 1088×1088 px | Circular (system mask) |

**File Format Requirements**

- Use vector graphics (SVG or PDF) for scalability
- Avoid rasterized or bitmap formats
- Ensure crisp rendering at all sizes from 16×16 to 1024×1024 pt
- Include high-resolution variants if necessary

### Design Guidelines

**Simplicity and Recognition**

- Embrace minimalism; use essential shapes only
- Avoid unnecessary detail that obscures icon meaning
- Ensure icon is recognizable at smallest sizes
- Use negative space effectively

**Content Restrictions**

- Don't use photos or photo collages
- Don't use interface replicas (buttons, screens, etc.)
- Don't use Apple hardware (iPhone, Apple Watch, etc.)
- Don't include app UI elements or screenshots
- Avoid text unless core to brand identity

**Visual Consistency**

- Maintain consistent line weights and stroke thickness
- Use consistent perspective and viewing angle
- Keep visual style aligned across all size variants
- Ensure icon works on both light and dark backgrounds

**Dark/Tinted Appearance Support (iOS/iPadOS/macOS)**

- Provide dark mode variant for iOS 13+, iPadOS 13+, macOS 11+
- Support tinted appearance on iOS 15+ and iPadOS 15+
- Test icon appearance with device appearance settings
- Ensure recognizability in both light and dark contexts

**Circular Mask Compatibility (visionOS/watchOS)**

- Keep primary icon content centered
- Ensure critical details remain visible within circular mask
- Avoid placing important elements near edges that get masked
- Design with 60pt safe margin from edges (visionOS)

---

## Icons (Interface)

### SF Symbols First

Prioritize SF Symbols for all interface icons and custom graphics.

**SF Symbols Usage**

- Use existing SF Symbols whenever possible for consistency and accessibility
- Access 5000+ symbols in SF Symbols app or via native frameworks
- SF Symbols automatically scale and update with platform changes
- Symbol variants available for different weights and scales

**When to Create Custom Icons**

- Create custom icons only when no SF Symbol matches the concept
- Match SF Symbols visual language and design principles
- Ensure custom icons feel native to the platform

---

### Custom Icon Design Guidelines

**Recognizability and Simplicity**

- Design icons that are instantly recognizable
- Minimize complexity; use 2–5 essential shapes
- Avoid detail that obscures meaning or renders poorly at small sizes
- Test at actual runtime sizes (not just at creation size)

**Visual Consistency Standards**

| Standard | Requirement |
|----------|------------|
| Size | All related icons should occupy similar visual space |
| Detail Level | Match complexity across icon set |
| Stroke Weight | Use consistent line thickness |
| Perspective | Maintain consistent viewing angle (typically straight-on or isometric) |
| Alignment | Align similar elements vertically and horizontally |

**Text Weight Matching**

- Match icon stroke/weight with adjacent text weight
- Use lighter icons with light text, heavier icons with bold text
- Maintain visual balance in combined text + icon layouts
- Test icon-text combinations at multiple sizes

**File Format and Scalability**

- Create icons as vector PDFs or SVGs
- Avoid bitmap/rasterized formats
- Ensure icons scale cleanly without pixelation
- Provide single vector asset for all sizes where possible

**Accessibility Labeling**

- Provide accessibility labels for every icon
- Labels describe icon purpose, not visual appearance
- Example: label "Settings" icon as "Settings", not "gear icon"
- Test accessibility labels with VoiceOver/TalkBack

**Inclusive Imagery**

- Use gender-neutral representations
- Avoid cultural stereotypes or insensitive symbols
- Represent diverse users in multi-person icons
- Test imagery with international audiences

**macOS Document Icons**

- Provide multi-size document icons (512×512, 256×256, 128×128, 32×32, 16×16 pt)
- Include folded corner in top-right for document file convention
- Ensure icon represents document type clearly
- Scale corner fold proportionally with icon size

---

## Layout

### Content Grouping and Information Hierarchy

Organize interface to make essential information and actions easy to find.

**Grouping Principles**

- Group related items visually and functionally
- Use whitespace, dividers, or container backgrounds to delineate groups
- Order groups logically (most important first, related items together)
- Limit cognitive load by preventing overwhelming option count

**Information Hierarchy**

- Prioritize essential content in primary viewing area
- Use size, color, and position to indicate importance
- Hide advanced options in secondary areas or menus
- Ensure critical actions are always accessible

### Safe Areas and Edge Rendering

**Extending to Screen Edges**

- Extend content to screen edges for immersive appearance
- Use full screen width/height for backgrounds and supporting elements
- Respect Safe Area bounds for interactive controls and critical content

**Safe Area Compliance**

| Platform | Considerations |
|----------|---|
| iOS | Dynamic Island, notch, Home indicator, status bar |
| iPadOS | Camera housing (top center), rounded corners |
| macOS | Rounded corners, title bar, application menu |
| tvOS | Safe zone inset 60pt top/bottom, 80pt sides |
| visionOS | Rounded corners, system ornaments, spatial boundaries |
| watchOS | Rounded screen (circular), crown position, device bezels |

**Status Bar Handling (iOS)**

- Keep status bar visible unless hiding adds significant value
- Never permanently hide status bar without clear purpose
- Test readability when status bar is present

### Dynamic Type and Text Scaling

**Supporting Text Size Changes**

- Ensure interface remains usable and readable at all Dynamic Type sizes
- Use system font sizes that scale proportionally
- Test layouts with minimum and maximum text sizes enabled
- Adjust spacing and sizing to accommodate scaling

**Layout Adaptation for Text**

- Allow containers to expand vertically for larger text
- Avoid fixed heights that clip or truncate text
- Test multi-line text in all font size accessibility levels
- Verify that truncation doesn't occur at any scaling level

### iOS: Orientation Support

**Portrait and Landscape**

- Support both portrait and landscape orientations
- Adapt layouts intelligently:
  - Portrait: full-width, vertical scrolling
  - Landscape: side-by-side columns, wider content areas
- Test functionality and content accessibility in both orientations
- Test on multiple device sizes (e.g., SE, regular, Plus variants)

### iPadOS: Responsive Design

**Resizable Windows and Multitasking**

- Design for window resizing (not just fixed full-screen)
- Support Split View (50% screen width)
- Support Slide Over (variable width, typically 1/3–1/2 screen)
- Test at multiple window sizes: 1/4, 1/3, 1/2, 2/3, 3/4, full width

**Size Classes**

- Use Regular/Compact width and height size classes for layout adaptation
- Design different layouts for Regular+Regular vs. other combinations
- Defer compact interface variants until absolutely necessary
- Test interfaces at common split-view breakpoints

### macOS: Window and Layout Considerations

**Control Positioning**

- Avoid placing controls at bottom of window
- Bottom controls are easy to hide behind Dock or gestures
- Use top/middle of window for primary controls and navigation

**Content Positioning**

- Avoid content hidden behind camera housing (top center, some models)
- Ensure critical information is never obscured by hardware features
- Test on various Mac models to verify visibility

### tvOS: Grid Layout Standards

**Safe Zone**

- Inset content 60pt from top and bottom edges
- Inset content 80pt from left and right edges
- Don't place critical controls or content outside safe zone

**Grid Specifications**

- Tvos interfaces commonly use 2–9 columns of items
- Standard grid approaches:
  - 2 columns: full-width, larger content area
  - 3–5 columns: balanced, most content
  - 6–9 columns: information-dense, detailed views
- Test grid layouts for TV viewing distance (10 feet)
- Ensure remote navigation (directional pad) works logically across grid

### visionOS: Spatial Layout

**Central Content Placement**

- Center important content in spatial environment
- Avoid placing critical elements in extreme corners or edges
- Test content visibility from different head positions and distances

**Interactive Component Spacing**

- Space interactive controls minimum 60pt apart
- Prevent accidental activations from proximity
- Test spacing with various hand positions and sizes

**Ornaments for Secondary Controls**

- Use ornaments for supplementary actions and information
- Position ornaments around windows without blocking primary content
- Maintain spatial separation between window and ornament

### watchOS: Compact Layouts

**Edge-to-Edge Extension**

- Extend content to screen edges on round watch display
- Accommodate circular screen shape in layout
- Test content visibility on circular screens with various bezels

**Control Density**

- Maximum 2–3 controls side-by-side
- Stack controls vertically when more than 3 are needed
- Ensure comfortable spacing for touch on small screen
- Test on actual watch models to verify sizing and spacing

### Device Size Classes

**Regular vs. Compact Dimensions**

- Regular width/height: larger devices (iPad Pro, larger Mac, full-screen iPhone)
- Compact width: narrower devices (iPhone, split-view iPad)
- Compact height: landscape orientation or small vertical space
- Design layouts that work across multiple size class combinations

---

## Materials (Liquid Glass)

Liquid Glass creates a floating control layer that separates interactive elements from content.

### Fundamental Principles

**Control vs. Content Layers**

- Liquid Glass materials apply to the control layer only
- Controls (buttons, toggles, segmented controls) use Liquid Glass
- Never use Liquid Glass in the content layer
- Maintain clear visual distinction between layers

**Visual Separation**

- Liquid Glass creates layering through blur and luminosity adjustment
- Provides depth perception (controls appear to float above content)
- Enables content to remain visible beneath controls
- Adjusts automatically based on background brightness

### Material Variants

**Regular Variant**

- Blurs content beneath and adjusts luminosity
- Maintains legibility of controls over varied backgrounds
- Default choice for most control backgrounds
- Use for buttons, toggles, pickers, and standard controls

**Clear Variant**

- Highly translucent with minimal blur effect
- Ideal for floating controls directly over media (images, video)
- Requires manual adjustment for bright backgrounds
- Add 35% dark dimming/overlay on bright content to ensure readability
- Test against various background brightness levels

### Material Thickness Standards

**Visual Weight Levels**

| Thickness | Visual Effect | Primary Use |
|-----------|---|---|
| ultraThin | Maximum transparency, minimal visual weight | Subtle backgrounds |
| thin | Subtle presence, strong transparency | Interactive elements |
| regular | Moderate blur and luminosity adjustment | Default for controls |
| thick | Greater visual presence, pronounced effect | Emphasis, secondary areas |

### Platform-Specific Material Implementation

**visionOS Material Usage**

- Windows default to system "glass" material
- Prefer translucency over fully opaque backgrounds
- Adapt material thickness based on functional importance:
  - **thin**: Interactive controls (buttons, toggles)
  - **regular**: Sidebars, secondary navigation areas
  - **thick**: Dark elements requiring strong emphasis
- Test material appearance in various lighting conditions
- Ensure legibility through glass material with varied content

**watchOS Material Implementation**

- Apply materials for context in full-screen modals
- Create visual separation between primary and secondary content
- Account for watch band positioning behind display
- Test readability against both dark and light bands
- Verify appearance on Liquid Glass supported devices

### iOS/iPadOS/macOS Material Usage

- Use Regular material as default for control backgrounds
- Apply Clear variant for floating controls over rich content (photos, video)
- Ensure sufficient contrast between controls and content layer
- Test material rendering across all appearance modes (light/dark/contrast)

---

## Typography

### System Fonts

**San Francisco Font Family**

- Use San Francisco system font on all platforms for consistency
- Provides optimal readability, accessibility, and native appearance
- Automatically substitutes for localized fonts where needed
- Never embed or substitute custom fonts for body text

**Platform Font Names**

- iOS/iPadOS: ".SF Pro Display" (large), ".SF Pro Text" (small)
- macOS: ".SF Pro Display" and variants
- tvOS: ".SF Pro Display"
- visionOS: ".SF Pro Display"
- watchOS: ".SF Pro Display"
- System frameworks automatically select correct variant

### Dynamic Type and Accessibility Sizing

**Scaling Support**

- Support all Dynamic Type sizes from smallest to largest
- Test interface functionality at minimum (11–10pt) and maximum (200% or 140% watchOS)
- Ensure layout adapts gracefully as text expands
- Verify no content truncation or overflow at any size

**Weight Selection for Readability**

- Use heavier font weights (semibold, bold) at smaller sizes for readability
- Use lighter weights (regular, light) at larger sizes to avoid visual heaviness
- Match icon weight with adjacent text weight
- Test text-icon combinations at multiple Dynamic Type sizes

### Platform-Specific Typography Defaults

Reference the accessibility section for platform-specific default and minimum font sizes:

- **iOS**: 17pt default, 11pt minimum
- **macOS**: 13pt default, 10pt minimum
- **tvOS**: 29pt default, 23pt minimum
- **visionOS**: 17pt default, 12pt minimum
- **watchOS**: 16pt default, 12pt minimum

### Text Style Consistency

- Use system text styles (Headline, Body, Caption, etc.) for automatic scaling
- Never hard-code font sizes that override Dynamic Type
- Apply styles consistently across similar content types
- Test all text styles at multiple accessibility sizes

---

## Quick Audit Checklist

Use this checklist when reviewing designs against these foundations:

- [ ] **Accessibility**: All text meets minimum sizes, Dynamic Type supported, contrast ratios verified
- [ ] **Color**: System colors used, light/dark/contrast modes tested, no color-only meaning
- [ ] **App Icons**: Vector format, layered design, correct dimensions, circular mask safe for visionOS/watchOS
- [ ] **Interface Icons**: SF Symbols prioritized, custom icons have accessibility labels, weight matches text
- [ ] **Layout**: Safe areas respected, content extends to edges, Dynamic Type scaling tested, orientation/size class variations supported
- [ ] **Materials**: Liquid Glass used only in control layer, clarity and readability verified, platform-appropriate thickness
- [ ] **Typography**: San Francisco used, system text styles applied, all Dynamic Type sizes tested
- [ ] **Hearing**: Captions, subtitles, transcripts, audio descriptions provided
- [ ] **Mobility**: Touch targets meet minimums, spacing adequate, gesture alternatives provided, Voice Control and Switch Control tested
- [ ] **Cognitive**: Interactions consistent, time-boxed elements minimized, Reduce Motion respected
- [ ] **visionOS Comfort**: Content centered, field of view respected, head not anchored, animations in focus area

---

**Document Version**: 1.0
**Last Updated**: March 2026
**Based on**: Apple Human Interface Guidelines (iOS 18, macOS 15, tvOS 18, visionOS 2, watchOS 11)
