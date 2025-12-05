# Design Document: Retro-Horror Operating System (RH-OS)

## Overview

RH-OS is a Next.js web application that simulates a corrupted 1980s monochrome desktop environment. The architecture leverages React's component model for window management and application logic, while Tailwind CSS and custom CSS provide the retro-horror aesthetic through CRT effects, glitches, and strict monochrome styling.

The application consists of three main layers:
1. **Visual Effects Layer**: Global CRT effects, scanlines, flicker, and glitch artifacts
2. **Desktop Environment Layer**: Window manager, status bar, and desktop icons
3. **Application Layer**: Individual utility applications (Clock, Calculator, Notes, Shutdown)

## Architecture

### High-Level Component Structure

```
app/
├── layout.tsx                 # Root layout with global effects
├── page.tsx                   # Main desktop environment
├── components/
│   ├── BootSequence.tsx       # Initial boot animation
│   ├── Desktop.tsx            # Desktop container with icons
│   ├── StatusBar.tsx          # Top/bottom status bar
│   ├── WindowManager.tsx      # Window state and rendering
│   ├── Window.tsx             # Individual window component
│   ├── effects/
│   │   ├── CRTEffects.tsx     # Scanlines, flicker, chromatic aberration
│   │   ├── GlitchOverlay.tsx  # Random artifact generator
│   │   └── CustomCursor.tsx   # Blocky cursor replacement
│   └── apps/
│       ├── ClockApp.tsx       # Time display application
│       ├── CalculatorApp.tsx  # Calculator logic and UI
│       ├── NotesApp.tsx       # Text editor with localStorage
│       └── ShutdownApp.tsx    # Shutdown sequence trigger
├── hooks/
│   ├── useWindowManager.ts    # Window state management
│   ├── useLocalStorage.ts     # localStorage abstraction
│   └── useAudio.ts            # Sound effect management
├── lib/
│   ├── audio.ts               # Audio file loading and playback
│   └── constants.ts           # Color palette, timing constants
└── styles/
    └── globals.css            # CRT effects, fonts, custom cursor
```

### Technology Stack Implementation

- **Next.js 14+**: App Router for routing and server components where beneficial
- **React 18+**: Client components for interactive elements
- **Tailwind CSS**: Utility-first styling with custom configuration for monochrome palette
- **TypeScript**: Type safety for component props and state management
- **Web Audio API**: Low-latency sound effect playback
- **localStorage API**: Client-side persistence for Notes content and window positions

## Components and Interfaces

### 1. Boot Sequence Component

**Purpose**: Display initial loading screen with flickering text and beep sounds

**Props**:
```typescript
interface BootSequenceProps {
  onComplete: () => void;
  duration?: number; // Default: 3000ms
}
```

**Behavior**:
- Renders full-screen overlay with boot text
- Plays beep sound on mount
- Triggers CSS flicker animation on text
- Calls `onComplete` after duration expires
- Auto-unmounts after completion

### 2. Desktop Component

**Purpose**: Main workspace area displaying application icons

**Props**:
```typescript
interface DesktopProps {
  onLaunchApp: (appId: string) => void;
}
```

**State**:
- Icon positions (fixed grid layout)
- Selected icon (for keyboard navigation)

**Behavior**:
- Renders 4 desktop icons: CLOCK.EXE, CALC.EXE, EDIT.EXE, SHUTDOWN.EXE
- Double-click or Enter key launches application
- Icons use pixel-art SVG or CSS-based graphics

### 3. Window Manager Component

**Purpose**: Orchestrate multiple application windows with z-index, position, and state management

**State**:
```typescript
interface WindowState {
  id: string;
  appId: string;
  title: string;
  position: { x: number; y: number };
  size: { width: number; height: number };
  isMinimized: boolean;
  zIndex: number;
}

interface WindowManagerState {
  windows: WindowState[];
  nextZIndex: number;
}
```

**Methods**:
- `openWindow(appId: string)`: Create new window instance
- `closeWindow(id: string)`: Remove window from state
- `minimizeWindow(id: string)`: Set isMinimized flag
- `restoreWindow(id: string)`: Clear isMinimized flag and bring to front
- `focusWindow(id: string)`: Increment zIndex and bring to front
- `updatePosition(id: string, position: {x, y})`: Update window coordinates

**Behavior**:
- Maintains array of active windows
- Assigns unique IDs to each window instance
- Manages z-index stack (most recent interaction = highest z-index)
- Persists window positions to localStorage on position change
- Loads saved positions on mount

### 4. Window Component

**Purpose**: Reusable draggable window container with title bar and controls

**Props**:
```typescript
interface WindowProps {
  id: string;
  title: string;
  position: { x: number; y: number };
  size: { width: number; height: number };
  zIndex: number;
  onClose: () => void;
  onMinimize: () => void;
  onFocus: () => void;
  onDragEnd: (position: { x: number; y: number }) => void;
  children: React.ReactNode;
}
```

**Behavior**:
- Renders title bar with application name
- Provides minimize and close buttons (pixel-art style)
- Implements drag functionality on title bar using mouse events
- Calls `onFocus` when clicked anywhere
- Plays sound effect on minimize/close
- Constrains dragging to viewport boundaries

**Drag Implementation**:
- Track `isDragging` state and initial mouse offset
- On `mousedown` on title bar: capture initial position
- On `mousemove`: calculate new position based on mouse delta
- On `mouseup`: finalize position and call `onDragEnd`

### 5. Status Bar Component

**Purpose**: Display system info and minimized application icons

**Props**:
```typescript
interface StatusBarProps {
  minimizedWindows: Array<{ id: string; title: string; appId: string }>;
  onRestoreWindow: (id: string) => void;
  version: string;
}
```

**Behavior**:
- Renders fixed bar at top or bottom of viewport
- Displays "RH-OS v1.0" text
- Shows flickering CPU indicator (animated block character)
- Lists minimized windows as clickable icons with labels
- Clicking minimized icon calls `onRestoreWindow`

### 6. Application Components

#### Clock Application

**State**: Current time (HH:MM:SS)

**Behavior**:
- Uses `setInterval` to update time every 1000ms
- Formats time with leading zeros
- Applies flicker effect to text via CSS animation

#### Calculator Application

**State**:
```typescript
interface CalculatorState {
  display: string;
  currentValue: number;
  previousValue: number;
  operation: '+' | '-' | '*' | '/' | null;
}
```

**Behavior**:
- Grid layout of number buttons (0-9) and operation buttons
- Displays current input/result in monochrome text
- Implements basic calculator logic (chain operations)
- Plays clack sound on each button press
- Handles decimal point and clear functionality

#### Notes Application

**State**: Text content (string)

**Behavior**:
- Renders textarea with monochrome styling
- Loads content from localStorage on mount (`rhos-notes-content` key)
- Saves content to localStorage on every change (debounced 500ms)
- Plays clack sound on keypress
- Textarea fills window content area

#### Shutdown Application

**Behavior**:
- Triggers full-screen shutdown sequence overlay
- Displays shutdown text with flicker effect
- Plays shutdown sound
- After 5 seconds, removes overlay and returns to desktop
- Does not actually close the application

### 7. CRT Effects Component

**Purpose**: Apply visual filters to entire viewport

**Implementation**:
- Fixed-position overlay div covering entire screen
- CSS-based scanlines using repeating linear gradient
- Flicker animation using `@keyframes` with `filter: brightness()`
- Chromatic aberration using multiple text-shadow layers with slight RGB offset
- Pointer-events: none to allow interaction with underlying elements

**CSS Structure**:
```css
.crt-overlay {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 9999;
  
  /* Scanlines */
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0.15),
    rgba(0, 0, 0, 0.15) 1px,
    transparent 1px,
    transparent 2px
  );
  
  /* Flicker animation */
  animation: flicker 0.15s infinite;
}

@keyframes flicker {
  0%, 100% { filter: brightness(1); }
  50% { filter: brightness(0.97); }
}
```

### 8. Glitch Overlay Component

**Purpose**: Generate random visual artifacts periodically

**State**:
- Active glitch blocks (position, size, opacity)
- Corrupted text positions

**Behavior**:
- Sets random interval (5-20 seconds) using `setTimeout`
- On trigger:
  - Generate random position and size for static block
  - Render semi-transparent div with CSS noise pattern
  - Select random non-input text elements
  - Replace 2-5 characters with garbage (█, ▓, ░, ▒)
  - After 100ms, remove block and restore original text
- Reschedule next glitch event

**Implementation**:
```typescript
useEffect(() => {
  const scheduleGlitch = () => {
    const delay = Math.random() * 15000 + 5000; // 5-20s
    setTimeout(() => {
      triggerGlitch();
      scheduleGlitch();
    }, delay);
  };
  scheduleGlitch();
}, []);
```

### 9. Custom Cursor Component

**Purpose**: Replace default cursor with blocky character

**Implementation**:
- Set `cursor: none` on body via global CSS
- Render fixed-position div that follows mouse
- Track mouse position with `mousemove` event listener
- Display solid block character (█) in foreground color
- Add slight blink animation for authenticity

## Data Models

### Window State Model

```typescript
interface WindowState {
  id: string;              // Unique identifier (UUID)
  appId: string;           // Application type: 'clock' | 'calculator' | 'notes' | 'shutdown'
  title: string;           // Display title (e.g., "CLOCK.EXE")
  position: {
    x: number;             // X coordinate in pixels
    y: number;             // Y coordinate in pixels
  };
  size: {
    width: number;         // Window width in pixels
    height: number;        // Window height in pixels
  };
  isMinimized: boolean;    // Minimization state
  zIndex: number;          // Stacking order
}
```

### localStorage Schema

```typescript
// Key: 'rhos-notes-content'
// Value: string (raw text content)

// Key: 'rhos-window-positions'
// Value: JSON string
interface SavedWindowPositions {
  [appId: string]: {
    x: number;
    y: number;
  };
}
```

## Error Handling

### localStorage Failures

**Scenario**: localStorage is disabled or quota exceeded

**Handling**:
- Wrap all localStorage calls in try-catch blocks
- Fall back to in-memory state if localStorage unavailable
- Display no error to user (silent degradation)
- Notes content will not persist between sessions

### Audio Loading Failures

**Scenario**: Audio files fail to load or Web Audio API unavailable

**Handling**:
- Check for Web Audio API support on mount
- Catch audio loading errors and log to console
- Continue without sound effects (visual experience unaffected)
- No error message displayed to user

### Window Positioning Edge Cases

**Scenario**: Window dragged outside viewport boundaries

**Handling**:
- Constrain window position to viewport bounds during drag
- Minimum visible area: 50px of title bar must remain in viewport
- On window restore from minimized, validate position is within current viewport

### Application State Corruption

**Scenario**: Invalid data in localStorage

**Handling**:
- Validate localStorage data structure on load
- If invalid, clear corrupted data and use defaults
- Log warning to console for debugging

## Testing Strategy

### Unit Tests

**Components to Test**:
- Window drag logic (position calculation)
- Calculator operations (arithmetic accuracy)
- localStorage hooks (save/load/error handling)
- Time formatting in Clock app

**Testing Library**: Jest + React Testing Library

**Example Test Cases**:
```typescript
describe('Calculator', () => {
  it('should add two numbers correctly', () => {
    // Test addition logic
  });
  
  it('should handle division by zero', () => {
    // Test error case
  });
});

describe('useWindowManager', () => {
  it('should bring focused window to front', () => {
    // Test z-index management
  });
});
```

### Integration Tests

**Scenarios**:
- Launch application → window appears → drag window → minimize → restore
- Type in Notes → close window → reopen → content persists
- Open multiple windows → verify z-index stacking
- Boot sequence → desktop loads → all icons clickable

### Visual Regression Tests

**Purpose**: Ensure CRT effects and aesthetic remain consistent

**Approach**:
- Capture screenshots of key states (desktop, windows, glitches)
- Compare against baseline images
- Flag any visual deviations

**Tools**: Playwright or Cypress with visual testing plugin

### Manual Testing Checklist

- [ ] Boot sequence plays and completes
- [ ] All desktop icons launch correct applications
- [ ] Windows can be dragged smoothly
- [ ] Minimize/restore functionality works
- [ ] Calculator performs all operations correctly
- [ ] Notes content persists after page refresh
- [ ] Shutdown sequence displays and returns to desktop
- [ ] CRT effects (scanlines, flicker) are visible
- [ ] Glitch artifacts appear periodically
- [ ] Sound effects play on interactions
- [ ] Custom cursor displays and follows mouse
- [ ] Status bar shows correct information
- [ ] Multiple windows stack correctly (z-index)

### Performance Considerations

**Optimization Targets**:
- Glitch animation should not cause frame drops
- Window dragging should feel responsive (60fps)
- CRT effects should use GPU acceleration

**Monitoring**:
- Use React DevTools Profiler to identify slow renders
- Monitor animation frame rate during glitch events
- Test on lower-end hardware to ensure acceptable performance

**Optimizations**:
- Use `will-change` CSS property on animated elements
- Debounce localStorage writes in Notes app
- Memoize window components to prevent unnecessary re-renders
- Use CSS transforms for window positioning (GPU-accelerated)

## Implementation Notes

### Tailwind Configuration

Extend Tailwind config to include custom colors and utilities:

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        'rhos-fg': '#19FF17',
        'rhos-bg': '#000000',
      },
      fontFamily: {
        'retro': ['VT323', 'monospace'],
      },
    },
  },
}
```

### Font Loading

Load VT323 or similar pixel font via Google Fonts or self-hosted:

```css
@import url('https://fonts.googleapis.com/css2?family=VT323&display=swap');

body {
  font-family: 'VT323', monospace;
  color: #19FF17;
  background: #000000;
}
```

### Audio File Management

Store audio files in `public/sounds/`:
- `boot-beep.mp3`
- `key-clack.mp3`
- `window-action.mp3`
- `shutdown.mp3`

Preload audio on application mount to reduce latency.

### Responsive Scaling

For viewports < 1280px, apply CSS transform scale:

```css
@media (max-width: 1279px) {
  .desktop-container {
    transform: scale(calc(100vw / 1280));
    transform-origin: top left;
  }
}
```

This maintains the fixed aspect ratio while fitting smaller screens.
