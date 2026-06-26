# Apple HIG Technology Integration Reference

Comprehensive guidance for reviewing technology implementations against Apple's Human Interface Guidelines.

---

## Sign in with Apple

### Overview
Fast, private sign-in leveraging Apple Account with biometric authentication (Face ID, Touch ID, Optic ID). Includes private relay email forwarding and built-in 2FA.

### User Experience Principles
- **Ask to sign in only in exchange for value** — delay authentication as long as possible
- Let users familiarize with app functionality first before requesting credentials
- Be transparent about data collection; welcome users by name or email when appropriate
- Don't ask for password or personal email if private relay is chosen
- Respect private relay settings; let users view and understand their relay address within the app

### Button Specifications

#### Standard System Button Titles
- "Sign in with Apple"
- "Sign up with Apple"
- "Continue with Apple"

#### Button Styles
- **White** — standard on light backgrounds
- **White with outline** — alternative variant
- **Black** — standard on dark backgrounds
- **watchOS**: dark gray (instead of black)

#### Sizing Requirements
- **Minimum button dimensions**: 140×30 pt
- **Minimum margin**: 1/10 of button height (for spacing around button)
- **Placement**: no smaller than other sign-in buttons; must not require scrolling to view
- **Corner radius**: configurable on iOS, macOS, and web platforms

### Custom Button Implementation

#### Logo-Only Buttons
- Use downloaded Apple logo files only — never create custom Apple logos
- Maintain 1:1 aspect ratio
- Apply mask for desired shape (rounded, circular, etc.)

#### Logo + Text Buttons
- Font size = 43% of button height
- Use system-provided text only

#### Design Constraints
- Never use custom Apple logo interpretations
- Never recolor or modify logo appearance
- Download official assets from Apple Developer resources

### Data Handling
- Don't request personal email if user selects private relay
- Display relay email address clearly within app (not hidden)
- Maintain transparency about what data is collected and how it's used
- Welcome users with appropriate personalization (name/email)

---

## Siri Integration

### Overview
SiriKit enables voice, touch, and automation experiences. Design conversational interfaces for people, not scripts.

### Shortcut Design
- **Naming convention**: simple verb-noun phrasing
  - Examples: "Order my coffee", "Start my workout", "Send my location"
- Show suggestions at contextually relevant moments
- Handle intents robustly even when app is not actively running

### Intent Implementation
- **Confirmations**: support for sensitive actions (purchases, deletions, etc.)
- **Parameters**: make optional when reasonable; provide sensible defaults
- **Voice accessibility**: ensure visual confirmations accompany voice interactions
- Design voice experience to feel natural and conversational

### Best Practices
- Test shortcuts in both voice and touch contexts
- Provide clear feedback for all intent execution
- Design error handling for offline or unavailable states
- Keep voice interactions concise and natural

---

## Game Center

### Overview
Integrated gaming social platform supporting achievements, leaderboards, challenges, and multiplayer functionality. Access through menu screens only.

### Access Point Guidelines
- Place in menu screens, not during active gameplay
- Don't place other controls near Game Center access point
- Initialize player at app launch

### Achievements

#### States
- **Locked** — not yet earned
- **In-progress** — partially completed
- **Hidden** — secret achievements
- **Completed** — earned by player

#### Presentation
- Use title-style capitalization for achievement titles
- Design clear visual progression indicators

#### Image Specifications
- **Dimensions**: 512×512 pt (1024×1024 px @2x) for iOS, macOS, visionOS
- **tvOS dimensions**: 320×320 pt
- Ensure legibility at all sizes

### Leaderboards

#### Types
- **Classic** — all-time high scores
- **Recurring** — time-reset leaderboards (weekly, monthly, seasonal)
- Use leaderboard sets for organization by category

#### Image Specifications
- **iOS/macOS dimensions**: 512×512 pt (cropped to 512×312 pt for display)
- **tvOS dimensions**: 659×371 pt
- Optimize for both full and cropped viewing

### Challenges

#### Specifications
- **Duration**: 1–5 minute activities
- **Accomplishment gauging**: provide clear metrics for success
- **Deep-link access**: enable easy entry from notifications/messages
- Design for quick, repeatable engagement

### Multiplayer

#### Party Codes
- **Format**: 8 characters (example: "2MP4-9CMF")
- Allow late join and early leave without disrupting other players
- Make codes easily shareable

### Terminology Guidelines
| Correct | Incorrect |
|---------|-----------|
| Game Center | GameKit |
| Achievements | Awards, Trophies |
| Leaderboards | Rankings |

---

## Game Controls

### Touch Controls (iOS/iPadOS)

#### Button Sizing
- **Frequently used buttons**: 44×44 pt minimum; position near thumbs
- **Secondary buttons**: 28×28 pt minimum; position at top of screen
- Optimize for left-handed and right-handed players

#### Visual & Tactile Feedback
- Always include visible press states (glow, highlight)
- Provide tactile feedback (haptics) for button presses
- Include optional audio feedback for interactions
- Test on multiple device sizes for comfortable reach

#### Control Placement Convention
- **Movement controls**: left side of screen
- **Camera/aiming controls**: right side of screen
- **UI/menu controls**: top or edges as needed

#### Dynamic Input
- **Dynamic thumbstick**: appears where player's thumb lands
- Supports casual and precision input methods

### Physical Controller Support

#### Standard Mapping
- **A button**: activate/confirm primary action
- **B button**: cancel/go back
- **Menu button**: access settings/pause menu

#### Controller Implementation
- Support platform default controller as fallback
- Auto-detect paired Bluetooth controllers
- Allow player to customize button mapping (with defaults)
- Test thoroughly on supported controller types

### Keyboard Input
- **Single-key commands**: prioritize for fast gameplay
- **Customizable bindings**: let players reconfigure shortcuts
- **Visual guide**: display active key bindings during gameplay

### visionOS Game Controls

#### Interaction Models
- **Look + Trigger**: indirect interaction for hands-free control
- **Reach + Trigger**: direct interaction using hand gestures
- **Physical controllers**: for games requiring precision input

#### Design Considerations
- Test comfort during extended play sessions
- Provide clear visual feedback for gaze position
- Support both direct and indirect interaction seamlessly

---

## SharePlay

### Overview
Enable shared activities over FaceTime or Messages, supporting real-time synchronization and up to 5 concurrent participants.

### User Interface

#### Activation
- Use official SharePlay SF Symbol in UI
- Place prominently in activity or content view
- Support Picture-in-Picture (PiP) when technically feasible

#### Terminology
- Use "SharePlay" as standalone noun or verb
  - Correct: "Start SharePlay", "Use SharePlay", "SharePlay is active"
  - Incorrect: "SharePlayed", "SharePlaying" (verb forms), "SharePlay version"
- Never use as adjective or modifier

### Activity Configuration

#### Activity Properties
- Provide brief, clear description of shared activity
- Make starting an activity simple and intuitive
- Prepare activity UI/state before displaying to participants
- Ensure activities are suitable for collaborative experience

#### Participant Management
- Support up to 5 concurrent participants
- Synchronize state across all participants automatically
- Allow late-join without disrupting current activity
- Handle participant disconnection gracefully

### Subscription App Integration
- Help non-subscriber participants join quickly (temporary access)
- Display clear information about feature access
- Make premium content accessible to all during SharePlay session

### Personalization
- Let participants personalize without changing others' experience
  - Examples: volume level, subtitle visibility, visual settings
- Store personalization per user, not per session

### visionOS Templates

#### Side-by-Side Layout
- Ideal for media content (movies, presentations)
- Places participants side-by-side for equal focus
- Maintains synchronized playback/interaction

#### Surround Layout
- Designed for 3D content and spatial experiences
- Positions content centrally with participants around it
- Enhances immersive collaborative activities

#### Conversational Layout
- For background tasks and lower-priority activities
- Positions participants in conversational arrangement
- Keeps activity UI secondary to conversation

---

## Wallet & Apple Pay

### Digital Passes

#### Overview
Secure storage for payment cards, identity documents, tickets, and access keys. System auto-hides expired passes.

#### Adding Passes to Wallet
- Use system UI for seamless one-tap addition
- Bundle related passes as logical group
- Display "Add to Apple Wallet" button wherever pass information appears
- Set expiration dates; system handles auto-hiding

#### Permissions & Data Management
- Always request permission before deleting passes
- Manage pass lifecycle within app
- Never surprise users with pass modifications

### Lock Screen Integration

#### Contextual Information
- Supply context info for Lock Screen suggestions
- Enable smart display based on location/time
- Keep suggestions relevant and timely

#### Change Notifications
- Use change messages for time-critical updates only
  - Example: "Flight delayed 2 hours"
  - Not: Marketing messages, promotions, general announcements
- Minimize notification frequency

### Pass Design Guidelines

#### Design Philosophy
- Keep design clean and simple
- Don't replicate physical items unless absolutely necessary
- Prioritize readability and information hierarchy

#### Layout
- **Essential information placement**: top-right (visible when pass collapsed)
- Use brand color appropriately for recognition
- Ensure content visible at Lock Screen size

#### Pass Styles
1. **Boarding Pass** — travel documents (flights, trains, etc.)
2. **Coupon** — promotional codes and discounts
3. **Store Card** — loyalty and membership cards
4. **Event Ticket** — admissions and reservations
5. **Generic** — flexible format for miscellaneous content

#### Poster Event Ticket (iOS 18+)
- Rich visual presentation with vibrant backgrounds
- Define safe areas for headers and footers
- Support full-bleed imagery with text overlays
- Optimize for Lock Screen and expanded views

### Content & Accessibility

#### Text Display
- Display text only within designated pass fields
- Never embed text within images for accessibility
- Support dynamic type sizing
- Maintain sufficient contrast ratios

#### Images

##### Product Images
- **Dimensions**: 300×300 px
- **Background**: nontransparent, solid color
- **Content**: straightforward depiction without excessive styling
- Test legibility at thumbnail size

### Order Tracking

#### Data Requirements
- Provide tracking data immediately upon order placement
- Keep status current and accurate
- Update in real-time when significant milestones occur
- Display clear, user-friendly status indicators

#### Status Management
- Show order confirmation quickly
- Display estimated arrival/completion time
- Provide tracking URL when available
- Handle delays or issues transparently

### Identity Verification

#### Verification Buttons
- **Verify Age** — confirms user meets age requirement
- **Verify Identity** — confirms user identity via ID document
- **Continue** — generic action for verification flow
- **Verify** — confirmation of verification process

#### Implementation Guidelines
- Ask for verification at precise moment needed
- Minimize data collection requests
- Support multiple verification methods where possible
- Display clear, unambiguous prompts
- Explain why verification is required

---

## Tap to Pay on iPhone

### Overview
NFC-based payment acceptance for merchants. iOS only. Requires obtaining merchant terms acceptance before configuration.

### Button Specifications

#### Button Labels
- "Tap to Pay on iPhone"
- "Tap to Pay" (shortened variant)

#### Icon
- **Symbol**: wave.3.right.circle (SF Symbol)
- Don't include Apple logo in button
- Size icon appropriately relative to text

#### Styling
- Match system button appearance standards
- Ensure sufficient color contrast
- Maintain clear visual hierarchy

### Transaction Flow

#### Pre-Transaction
- Determine final amount (including tips) before displaying Tap to Pay screen
- Communicate total amount clearly
- Allow opportunity to modify amount if needed

#### Processing
- Start payment processing immediately upon card detection
- Display progress indicator during authorization
- Show clear processing status messages

#### Results
- **Success**: green check mark, confirmation message
- **Declined**: red X mark, clear decline message
- **Processing error**: explain issue and offer alternatives

### Error Handling

#### Declined Transactions
- Offer alternate payment method
- Suggest different payment system
- Provide retry option

#### System Failures
- Display clear error messaging
- Suggest troubleshooting steps if applicable
- Enable fallback payment method
- Don't block entire payment process

### Card Lookup (Non-Transaction)

#### Labeling
- Use generic labels: "Look Up", "Verify", "Check"
- Never use "Tap to Pay" for non-payment actions
- Distinguish clearly from actual payment flow

#### Implementation
- Request card without initiating transaction
- Handle declined/invalid cards gracefully
- Provide feedback for lookup results

---

## ResearchKit

### Overview
iOS/iPadOS only. Framework for medical research applications with structured onboarding and consent management.

### Onboarding Flow

#### Standard Sequence
1. **Introduction** — welcome, study overview, expected time commitment
2. **Eligibility** — confirm participant meets criteria
3. **Informed Consent** — detailed, digestible sections with Learn More options
4. **Permissions** — request app-specific permissions (Health, Camera, etc.)

#### Consent Implementation
- Break consent into digestible sections (not single wall of text)
- Use simple, clear language (avoid medical jargon)
- Include "Learn More" buttons for detailed explanations
- Ensure legal/regulatory compliance

### Survey & Assessment

#### Survey Design
- **One question per screen** — reduces cognitive load
- **Progress indicator** — show completion percentage
- **Length**: keep surveys short to maintain engagement
- **Mandatory fields**: mark clearly, validate before proceeding

#### Data Collection Best Practices
- Ask only essential questions
- Explain data usage and privacy
- Allow optional items where appropriate
- Provide context for sensitive questions

### Profile & Dashboard

#### Profile Management
- Centralized data management for participant information
- Clear privacy controls and consent management
- Option to review/modify earlier responses

#### Dashboard
- Show progress toward research goals
- Highlight motivational milestones
- Display notification preferences
- Track completed activities

---

## ShazamKit

### Overview
Audio recognition against Shazam catalog or custom audio catalogs. Requires appropriate privacy controls.

### Audio Recording

#### Permission Management
- Request microphone access with clear, contextual explanation
- Example: "ShazamKit needs microphone access to identify this song"
- Allow easy permission revocation in Settings
- Handle permission denial gracefully

#### Recording Duration
- Stop recording as soon as possible after recognition
- Don't maintain unnecessary background recording
- Minimize microphone access duration for privacy
- Provide visual/audio feedback during recording

### User Opt-In

#### Storing Recognized Songs
- Let users opt in to storing recognized songs
- Never store automatically without permission
- Provide clear option to view/manage stored songs
- Respect user privacy preferences

#### Data Management
- Allow users to delete stored songs
- Show recognition history clearly
- Enable easy access to identified content

---

## Nearby Interactions (UWB)

### Overview
Ultra-wideband technology for physical-world interactions. Provides distance and direction information for proximity-based experiences.

### Design Principles

#### Physical-World Context
- Design for real-world use cases and locations
- Consider environmental factors (obstacles, surfaces)
- Test in intended deployment environments

#### Feedback Types
- **Distance feedback**: numeric value, progress indicator, visual scale
- **Direction feedback**: vector, compass, beacon, pointing indicator
- **Combined feedback**: simultaneous distance and direction information

#### Multiple Feedback Modalities
- Visual feedback (screen display, AR overlay)
- Audio feedback (tones, spatial audio)
- Haptic feedback (vibration intensity/pattern)
- Combine modalities for clarity and accessibility

### Platform-Specific Guidance

#### iOS
- Support both distance AND direction information
- Leverage screen space for detailed feedback
- Enable AR integration where appropriate

#### watchOS
- Display distance information (watch screen constraints)
- Support direction with haptic feedback or minimal visuals
- Optimize for quick glances
- Enable complications for persistent awareness

#### Orientation
- Encourage portrait orientation for optimal UWB performance
- Provide guidance when device orientation affects accuracy
- Handle rotation transitions smoothly

---

## Keyboard Shortcuts

### Overview
Enable keyboard navigation and custom shortcuts across iOS, iPadOS, macOS, and visionOS for efficient user interaction.

### Full Keyboard Access

#### Platform Support
- iOS, iPadOS, macOS, visionOS
- Enable via Settings > Accessibility > Keyboard
- Test all interactive elements for keyboard navigation

#### Navigation
- Tab order follows logical reading flow
- Escape key returns to previous screen/exits modals
- Return/Enter activates focused element

### Standard System Shortcuts

#### Universal Shortcuts (Respect Invariably)
- **Command-Space**: Spotlight search
- **Command-Tab**: Switch between apps
- **Command-Q**: Quit app
- **Command-S**: Save
- **Command-Z**: Undo

#### Do Not Override
- Never reassign standard system shortcuts
- Avoid conflicts with accessibility shortcuts
- Test your shortcuts against system bindings

### Custom Shortcut Design

#### Modifier Key Order
Follow this precedence: Control, Option, Shift, Command
- Example: Command-Shift-K (not Shift-Command-K)
- Maintain consistency across all custom shortcuts

#### Modifier Key Recommendations
- **Prefer Command** as primary modifier (most available to apps)
- **Avoid Control** — extensively used by system (text selection, navigation)
- **Use Option** for secondary/less-common commands
- **Use Shift** for related variants (Command-S = Save, Command-Shift-S = Save As)

#### Shortcut Definition Guidelines
- Define only for **most frequently used commands**
- Avoid cluttering with shortcuts for rarely-used features
- Provide keyboard shortcut hints in menus or documentation
- Allow users to view/customize shortcut list

### visionOS Implementation

#### Shortcut Visibility
- Display shortcuts in overlay when Command key held
- Show hints contextually in UI elements
- Update hints dynamically based on current state

#### Design Considerations
- Minimize complex modifier combinations (accessibility)
- Support both keyboard and gesture input
- Maintain visual clarity of shortcut hints
- Test with Voice Control and eye-tracking

---

## Cross-Technology Best Practices

### Privacy & Security
- Request permissions only when needed
- Explain privacy implications clearly
- Minimize data collection and retention
- Support user control over personal data

### Accessibility
- Test all technologies with accessibility features
- Support VoiceOver, Switch Control, Voice Control
- Maintain keyboard-only navigation paths
- Provide alternative input methods

### Performance
- Design for network latency in cloud-dependent features
- Optimize battery usage for continuous features (UWB, Siri)
- Handle graceful degradation when features unavailable
- Test on minimum supported device specifications

### Testing Checklist
- [ ] All features tested on supported platforms
- [ ] Keyboard navigation complete and logical
- [ ] Permissions explained and justified
- [ ] Error states handled gracefully
- [ ] Private data protected appropriately
- [ ] Accessibility features enabled and tested
- [ ] Visual feedback provided for all interactions
- [ ] Documentation clear and user-friendly
