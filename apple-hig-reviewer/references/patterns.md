# Apple Human Interface Guidelines: Design Patterns Reference

## Gestures

### Accessibility & Multiple Interaction Methods
- Provide gesture alternatives for all primary interactions
- Support voice input, keyboard shortcuts, and Switch Control as essential alternatives
- Never rely on gestures as the sole method of interaction
- Gestures should complement, not replace, accessible input methods

### Gesture Response & Feedback
- Respond consistently with user expectations and system conventions
- Provide immediate visual, haptic, or auditory feedback for every gesture
- Make gesture recognition forgiving and intuitive
- Cancel actions if the user's finger moves outside activation area

### Custom Gestures
- Use only when standard gestures are insufficient
- Must be discoverable through onboarding, help, or contextual hints
- Must be straightforward and easy to understand
- Must be distinct from existing platform or system gestures
- Cannot be the sole method of accessing important functionality
- Document clearly in app onboarding or help system

### Standard Platform Gestures

**Universal Gestures:**
- **Tap**: Primary selection and activation
- **Swipe**: Navigate between screens or dismiss
- **Drag**: Move, reorder, or resize content
- **Long press/Touch and hold**: Reveal context menu or alternative actions
- **Double tap**: Zoom, toggle state, or secondary action
- **Pinch**: Zoom in or out
- **Rotate**: Rotate content or UI elements

**iOS-Specific Gestures:**
- **Three-finger swipe left**: Undo
- **Three-finger swipe right**: Redo
- **Three-finger pinch**: Copy
- **Spreading three-finger pinch**: Paste
- **Shake**: Undo (alternative method)

**visionOS Gestures (Indirect Interaction - Primary)**
- **Look + tap**: Primary interaction method using gaze and finger/thumb tap
- Designed for comfortable interaction at viewing distance
- System provides visual feedback for what's interactive
- Thumb taps are preferred over finger taps for ergonomics

**visionOS Gestures (Direct Interaction - Physical Touch)**
- Users physically reach out and touch virtual objects
- Avoid requiring specific body positions or uncomfortable arm placements
- Don't anchor interactions to hands or wrists
- Reserve space around hands for system-level overlays
- Design for natural, comfortable reaching distances

**watchOS Gestures:**
- **Double-tap gesture**: Primary method for scrolling through lists and toggling controls
- Most commonly used action should be assigned as primary interactive button

### Gesture Conflict Avoidance
- Don't create custom gestures that conflict with system gestures
- Test on target OS version to verify no conflicts
- Consider keyboard shortcuts that might conflict with accessibility features

---

## Playing Haptics

### Haptic Design Principles
- Use system-provided haptic patterns with documented, consistent meanings
- Provide consistency to establish clear cause-and-effect relationships
- Complement haptic feedback with visual and/or auditory feedback
- Match haptic intensity and duration with accompanying animation intensity
- Never overuse haptics; keep them brief and occasional
- Make haptic feedback optional and respect user accessibility settings
- Test haptic intensity on actual devices for optimal feedback

### Haptic Building Blocks
**Transient (Brief, Discrete):**
- Quick, momentary vibrations
- Used for individual actions and acknowledgments
- Measured in milliseconds

**Continuous (Sustained):**
- Ongoing vibrations
- Used for states and progress
- Can be modulated for intensity changes

**Haptic Parameters:**
- **Sharpness**: How crisp or soft the haptic feels
- **Intensity**: Strength of the vibration (0-1.0 scale typically)

### iOS Haptic Patterns

**Notification Patterns:**
- Success: Brief, warm feedback indicating positive outcome
- Warning: Cautious, moderate feedback for warnings or alerts
- Error: Sharp, distinctive feedback for failures or problems

**Impact Patterns:**
- Light: Subtle feedback for minor interactions
- Medium: Standard feedback for primary actions
- Heavy: Strong feedback for significant actions or state changes
- Rigid: Crisp, mechanical feedback for precise interactions
- Soft: Gentle, smooth feedback for delicate interactions

**Selection Pattern:**
- Used when selecting items or making choices
- Provides clear feedback for selection state changes

### macOS Haptics (Magic Trackpad)
- **Alignment**: Feedback when snapping to grids or alignment guides
- **Level change**: Feedback when moving between interface levels
- **Generic**: General-purpose feedback for interactions

### watchOS Haptic Patterns
- Notification: Alert user to important information
- Up: Directional feedback for upward navigation
- Down: Directional feedback for downward navigation
- Success: Confirm positive outcome or action completion
- Failure: Indicate action failure or problem
- Retry: Suggest user should retry an action
- Start: Signal beginning of a process or session
- Stop: Signal end of a process or session
- Click: Feedback similar to button press (primary interaction feedback)

### Haptic Best Practices
- Test on actual devices; haptics vary by hardware
- Use for confirmation, not distraction
- Respect system haptic settings and accessibility options
- Don't create custom patterns; use only system-provided haptics
- Keep haptic feedback to 50-100 milliseconds for most interactions

---

## Playing Video

### Video Player Strategy
- Use system-provided video player for consistent, familiar experience
- Leverage built-in player features users expect from the platform
- Avoid implementing custom video players unless absolutely necessary

### Video Display & Aspect Ratio
- Display video at original aspect ratio
- Never embed letterbox or pillarbox borders within the video content itself
- Let the platform's video player handle safe area adjustments
- Scale video to fit available screen space appropriately

### Playback Controls & Keyboard Support
- Support Space key for play/pause on keyboard
- Implement standard transport controls (play, pause, seek)
- Make controls discoverable and accessible

### Automatic Playback & Resume
- Resume playback automatically when user returns to video without prompting
- For long clips (>10 minutes), store and resume from last position
- For short clips, restart from beginning
- Preserve playback position across sessions

### Loading Indicators
- Show loading screen only if content takes 2+ seconds to load
- Center spinner in middle of screen with minimal content
- Use black background for loading state
- Remove immediately when video begins playing

### tvOS Video Playback
- Display transport controls prominently for easy access
- Organize content into logical tabs or categories
- Implement 0.5-second delay before interactive overlays appear (prevents accidental touch)
- Use translucent graphics to avoid obscuring video content
- Ensure all controls are easily accessible via remote

### visionOS Video Playback
- Offer small window options for user comfort and presence
- Let users choose when to start playback (avoid autoplay)
- Make surroundings visible while video plays
- Don't pause video when user looks away
- Support seamless transition between different app arrangements

### watchOS Video Requirements
- Keep video clips ≤30 seconds in length
- **Video Codec**: H.264 High Profile
- **Bitrate**: 160 kbps @ 30 fps
- **Portrait Resolution**: 208×260 pixels
- **Landscape Resolution**: 320×180 pixels
- **Audio Codec**: HE-AAC
- **Audio Bitrate**: 64 kbps
- Optimize for low bandwidth and small screen

---

## Multitasking

### Activity State Management
- Pause any activity requiring active user participation when user switches to another app
- Resume activity seamlessly when user returns to your app
- Distinguish between background suspension and foreground operation

### Audio Interruption Handling
- Respond smoothly to audio interruptions (incoming calls, music, notifications)
- Pause audio playback appropriately during interruptions
- Resume playback intelligently after interruption clears
- Allow users to control audio behavior in settings

### Background Tasks
- Complete essential background work before app suspension
- Save user state and context automatically
- Restore previous state when app relaunches

### State Restoration
- Automatically save and restore user context:
  - Current view or screen
  - Scroll position
  - Input field contents
  - Selection state
  - Edit history
- Don't require users to repeat actions after switching apps

### iPadOS Multitasking
- Support multiple windows of your app
- Allow windows to be resizable and draggable
- Support Picture-in-Picture (PiP) for video content
- Design layout to adapt gracefully to split-screen arrangements
- Preserve state across multiple app windows

### visionOS Multitasking
- Support multiple app instances in Shared Space
- System applies automatic feathering to inactive windows (visual separation)
- Design for coexistence with other apps
- Don't require users to quit other apps to use your app
- Consider window size and placement for harmony with other content

---

## Settings

### Settings Design Principles
- Provide sensible defaults that give the best experience for the largest user group
- Minimize the number of settings presented to users
- Never duplicate system or global settings in app settings
- Make default values obvious and accessible

### Settings Organization
- **General/Infrequently Changed**: Place in dedicated settings area
- **Task-Specific Options**: Make available in the screens where they apply (inline)
- Group related settings together logically
- Use clear, descriptive labels for all options

### Platform-Specific Settings Patterns

**macOS:**
- Include "Settings" menu item in app menu bar
- Use preference panes for organizing related settings
- Allow Settings window to be always accessible
- Provide keyboard shortcut (typically Command+comma)

**watchOS:**
- Do NOT integrate with system Settings app
- Place essential options at the bottom of main app view
- Minimize settings exposure on small screen
- Keep settings to absolute essentials only

**iOS/iPadOS:**
- Can optionally integrate with system Settings
- Prefer in-app settings for frequently-adjusted options
- Use standard settings UI components

---

## Undo/Redo

### Undo/Redo Functionality Requirements
- Implement undo/redo for all user actions that modify content
- Help users predict results by using descriptive action labels
- Examples: "Undo Typing", "Redo Bold", "Undo Delete", "Redo Move"

### Visual Feedback
- Show visual results of undo/redo immediately
- Highlight or indicate restored content
- Make changes unmistakable to the user
- Update related UI elements consistently

### Undo Depth
- Allow multiple sequential undos (no arbitrary depth limit)
- Let users step through entire action history
- Consider grouping related rapid actions as single undo operation (e.g., continuous typing)

### Platform-Specific Implementation

**iOS:**
- Three-finger swipe left: Undo
- Three-finger swipe right: Redo
- Shake device: Undo
- Provide all three methods for accessibility

**macOS:**
- Undo in Edit menu
- Keyboard shortcut: Command+Z (Undo)
- Keyboard shortcut: Shift+Command+Z (Redo)
- Descriptive menu labels showing action being undone

**General:**
- Update menu labels dynamically to reflect next undo/redo action
- Disable undo/redo when no actions available
- Maintain undo history across sessions when appropriate

---

## Ratings & Reviews

### Requesting Reviews - Timing Strategy
- Only request after user demonstrates clear engagement with app
- Never request on first launch
- Never request during critical user tasks
- Wait minimum 1-2 weeks before first request
- Space requests appropriately (system limits to 3 requests per 365 days)

### Implementation Approach
- Use system-provided prompt (SKStoreReviewController on iOS, iPadOS, macOS)
- Never create custom review request UI
- Respect user's decision without pressure or alternative prompts
- Don't offer incentives for positive reviews (violates guidelines)

### Best Practices
- Request at natural completion points (task finished, milestone reached)
- Request after user has generated content or invested time
- Gracefully handle user dismissal of rating prompt
- Don't re-prompt if user declined

---

## Printing

### Making Printing Discoverable
- **macOS**: Include Print option in File menu (standard location)
- **iOS/iPadOS**: Include Print button in app toolbar or action sheet
- Make print option always visible and accessible

### Print Availability
- Present print option only when printing is actually possible
- Disable print if no printer is available (gracefully degrade)
- Show printer selection and options appropriately for platform

### Print Customization

**macOS:**
- Provide custom print panel categories for document-specific options
- Include page setup dialog for document formatting options
- Integrate with standard print system for consistent experience

**iOS/iPadOS:**
- Use standard print controller
- Present printer selection
- Offer basic page range and copies options

---

## Nearby Interactions (Ultra Wideband)

### UWB Interaction Principles
- Use UWB hardware for distance and directional information
- Leverage context about relative positions for natural interactions
- Provide feedback based on precise proximity data

### Feedback Strategy
- Provide continuous feedback as distance/direction changes
- Use multiple feedback types (visual, haptic, audio) in combination
- Update feedback in real-time as users move
- Make directional indicators clear and intuitive

### Device Orientation
- Encourage portrait orientation for optimal UWB sensing
- Design interactions that work naturally in portrait
- Support landscape gracefully with adjusted feedback

### Platform-Specific Capabilities

**iOS:**
- Access both distance AND directional information from UWB
- Create more sophisticated proximity-based interactions
- Use both parameters for richer user experience

**watchOS:**
- Access distance information only
- Design simpler distance-based interactions
- Compensate for single parameter with clear visual feedback

---

## Generative AI

### Core Principles
- Design responsibly with people remaining in control
- Honor user requests and intent
- Handle sensitive content appropriately
- Let users dismiss, revert, or modify AI outputs

### Transparency & Expectations
- Clearly identify when AI is being used in your app
- Set realistic expectations about AI capabilities
- Communicate limitations transparently
- Help users understand what AI can and cannot do
- Show example outputs so users know what to expect

### Content Attribution
- Never deceive users about AI-generated vs. human-created content
- Clearly label AI-generated content
- Don't misrepresent AI capabilities as human capabilities
- Be honest about processing, generation, or synthesis

### Processing Strategy
- Prioritize on-device processing for privacy and speed
- Minimize server-side processing where possible
- Be transparent about data handling and storage
- Comply with privacy regulations (GDPR, CCPA, etc.)

### User Guidance
- Provide diverse examples of feature usage
- Guide users on how to craft effective requests
- Teach users about AI limitations upfront
- Acknowledge that errors and hallucinations may occur
- Communicate that outputs should be reviewed

### Performance & Latency
- Factor AI processing latency into your design
- Show loading states during generation
- Don't freeze UI during processing
- Provide estimated time-to-completion when relevant
- Offer cancellation option for long-running operations

### Feedback & Improvement
- Let users provide feedback on AI outputs
- Use feedback to improve system performance
- Make feedback mechanism discoverable and simple
- Explain how feedback will be used

---

## Workouts

### Key Metrics Display
- Show most-cared-about metrics prominently:
  - Elapsed time
  - Remaining time
  - Calories burned
  - Distance covered
- Prioritize metrics based on workout type
- Make metrics large and easily readable

### Standard Metric Layout (watchOS)
- **Left Side**: Workout controls (pause, resume, stop)
- **Middle**: Primary metrics (time, distance, calories)
- **Right Side**: Media controls (music)
- Organize consistently across workout types

### Workout Appearance & State
- Use distinct visual appearance during active workout
- Provide clear indication of current workout state (active, paused, completed)
- Differentiate from normal app UI
- Make it obvious that a workout is in progress

### Control Accessibility
- Make pause/resume/stop controls easy to find
- Position controls for quick access during activity
- Ensure controls are large enough to tap while moving
- Provide haptic feedback for control activation

### Sensor Limitations
- Help users understand what sensors are measuring
- Explain accuracy limitations of on-device sensors
- Acknowledge that factors like motion can affect readings
- Provide clear communication about measurement uncertainty

### Session Summary
- Display comprehensive summary at end of workout
- Include all relevant metrics from the session
- Show time, distance, calories, and workout-specific metrics
- Provide options to save, share, or view detailed data
- Allow users to manually edit data if needed
- Connect to Health app for data integration

---

## Additional Pattern Guidance

### Consistency Across Platforms
- Maintain consistent interaction patterns when app appears on multiple platforms
- Adapt patterns to platform idioms while preserving core functionality
- Document which patterns are platform-specific vs. universal
- Test interactions on each target platform

### Accessibility Integration
- All patterns described above support accessibility features
- Verify VoiceOver, Switch Control, and other accessibility tools work with custom gestures
- Test with multiple input methods before launch
- Provide alternative methods for every interaction pattern

### Performance Considerations
- Ensure haptic feedback doesn't cause performance issues
- Optimize video playback for target device capabilities
- Design multitasking features with memory constraints in mind
- Test state restoration on devices with limited storage

