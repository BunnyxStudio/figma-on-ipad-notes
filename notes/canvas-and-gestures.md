# Canvas Ergonomics and Safari Gestures

Figma's web app expects a desktop browser where the viewport stays at 100% scale and trackpad gestures stay inside the canvas. Mobile Safari treats every tab as a scrollable document first.

## Where Mobile Safari conflicts with `figma.com`

### 1. Viewport pinch zoom vs canvas zoom

On a canvas app, a two-finger pinch is supposed to zoom the artboard. In Mobile Safari, pinching near panels or during fast gestures often triggers browser-level `visualViewport` scaling instead. Once the page itself zooms, Figma's toolbars clip off-screen or text inputs trigger involuntary iOS zoom-in on focus.

### 2. Screen-edge back and forward swipes

Swiping near the left or right edge of the glass is a common way to pan a wide frame or adjust a slider in the right inspector. Safari interprets edge drags as browser history navigation, which pops you back to the Figma file browser mid-edit.

### 3. Browser chrome height on 11-inch displays

Figma UI3 uses floating left and right panels plus a bottom toolbar. Safari's address bar and tab strip sit on top of that layout. On an 11-inch iPad held horizontally, the vertical height left for the artboard shrinks noticeably, and UI3 panels are too wide to keep open simultaneously without hiding them frequently.

### 4. Home Screen web clips ("Add to Home Screen")

Adding `figma.com` to the iPadOS Home Screen removes the top URL bar, which helps vertical space. However, a Home Screen web clip still lacks:

- On-screen modifier keys (`Command`, `Option`, `Shift`) when no hardware keyboard is attached
- Independent UI scaling (for example, scaling sidebars between 80% and 150% without distorting canvas coordinates)
- A local font loopback service
- One-tap toggles to collapse the left and right UI3 panels from the bottom edge

## What a canvas container changes

In Figgy, the WebKit container adjusts a small set of browser defaults instead of modifying Figma's renderer:

- Disables browser back/forward edge swipes and whole-page pinch zoom so touch gestures pass straight to the canvas
- Keeps native two-finger tap for Undo and three-finger tap for Redo
- Provides independent Page Zoom (`80-150%` on iPad, `60-100%` on iPhone) to keep UI3 typography readable or compact without breaking canvas panning
- Places native left/right sidebar toggle buttons at both ends of the bottom bar so you can reclaim canvas width with one tap
