# Implementation Plan

- [x] 1. Initialize Next.js project and configure base styling





  - Create Next.js 14+ project with TypeScript and Tailwind CSS in retro-horror-os directory
  - Configure Tailwind with custom monochrome color palette (#19FF17, #000000)
  - Add VT323 font import and configure global font family
  - Set up base CSS with monochrome colors and remove default styling
  - _Requirements: 8.1, 8.2, 8.3, 8.4_

- [x] 2. Create core hooks and utilities





  - Create useWindowManager hook with WindowState interface and methods (openWindow, closeWindow, minimizeWindow, restoreWindow, focusWindow, updatePosition)
  - Create useLocalStorage hook for localStorage abstraction with error handling
  - Create useAudio hook for managing Web Audio API with preloading and error handling
  - Add audio files to public/sounds directory (boot-beep.mp3, key-clack.mp3, window-action.mp3, shutdown.mp3)
  - Create lib/constants.ts for color palette and timing constants
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 6.2, 11.1, 11.2, 11.3, 11.4_

- [x] 3. Implement CRT visual effects and custom cursor





  - Create CRTEffects component with fixed overlay, scanlines, flicker animation, and chromatic aberration
  - Create CustomCursor component that tracks mouse position and renders blocky character
  - Add global CSS to hide default cursor (cursor: none on body)
  - Apply pointer-events: none to CRT overlay to allow interaction
  - _Requirements: 2.4, 9.1, 9.2, 9.3, 9.4_

- [x] 4. Build boot sequence component





  - Create BootSequence component with full-screen overlay
  - Implement 3-second timer that triggers onComplete callback
  - Add flickering boot text animation using CSS keyframes
  - Integrate beep sound playback on component mount
  - Auto-unmount component after completion
  - _Requirements: 1.1, 1.2, 1.3, 1.4_

- [x] 5. Build reusable Window component





  - Create Window component with title bar and content area
  - Style window with blocky borders and monochrome palette
  - Add minimize and close buttons with pixel-art styling
  - Implement drag functionality on title bar using mouse events
  - Add boundary constraints to keep windows within viewport
  - Integrate sound effects for minimize and close actions
  - Call onFocus when window is clicked
  - _Requirements: 3.1, 3.2, 3.4, 11.2, 11.3, 11.4_

- [x] 6. Create desktop environment and status bar





  - Create Desktop component with icon grid layout
  - Add desktop icons for Clock, Calculator, Notes, and Shutdown (pixel-art style)
  - Implement double-click handler to launch applications
  - Create StatusBar component with system version display
  - Add flickering CPU indicator block character to status bar
  - Display minimized window icons in status bar with click-to-restore functionality
  - _Requirements: 1.2, 1.3, 2.1, 2.2, 2.3, 3.3_

- [x] 7. Implement Clock application





  - Create ClockApp component with time state (HH:MM:SS format)
  - Use setInterval to update time every 1000ms
  - Format time with leading zeros for 24-hour notation
  - Apply CSS flicker animation to time display
  - Clean up interval on component unmount
  - _Requirements: 4.1, 4.2, 4.3_

- [x] 8. Implement Calculator application





  - Create CalculatorApp component with calculator state (display, currentValue, previousValue, operation)
  - Build grid layout for number buttons (0-9) and operation buttons (+, -, *, /)
  - Implement calculator logic for chained operations
  - Add decimal point and clear functionality
  - Integrate key-clack sound on each button press
  - Style display and buttons with monochrome aesthetic
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 11.1_

- [x] 9. Implement Notes application with persistence





  - Create NotesApp component with textarea
  - Create useLocalStorage hook for localStorage abstraction
  - Load saved content from localStorage on mount (key: 'rhos-notes-content')
  - Implement debounced auto-save (500ms) on content change
  - Add try-catch error handling for localStorage failures
  - Integrate key-clack sound on keypress events
  - Style textarea with monochrome colors and retro font
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [x] 10. Implement Shutdown application





  - Create ShutdownApp component that triggers full-screen overlay
  - Display shutdown sequence text with flicker animation
  - Play shutdown sound effect on activation
  - Implement 5-second timer before returning to desktop
  - Remove overlay and reset state after timer completes
  - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [x] 11. Create glitch artifact system





  - Create GlitchOverlay component with random interval scheduling
  - Implement random timeout between 5-20 seconds for glitch events
  - Generate random position and size for static block overlay
  - Render semi-transparent div with CSS noise pattern for 100ms
  - Select random non-input text elements and replace 2-5 characters with garbage (█, ▓, ░, ▒)
  - Restore original text after 100ms
  - Reschedule next glitch event after completion
  - _Requirements: 10.1, 10.2, 10.3, 10.4_

- [x] 12. Integrate all components in main page and add responsive scaling





  - Create main page component that orchestrates boot sequence and desktop
  - Show BootSequence on initial load, then transition to Desktop
  - Render CRTEffects, CustomCursor, and GlitchOverlay as global overlays
  - Pass window manager state and methods to Desktop and StatusBar
  - Render active windows using WindowManager state
  - Wire up application launching from desktop icons to window creation
  - Add CSS media query for viewports < 1280px with transform scale
  - _Requirements: 1.1, 1.2, 1.4, 2.1, 2.2, 2.3, 2.4, 12.1, 12.2, 12.3_
