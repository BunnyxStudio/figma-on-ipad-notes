# Canvas Ergonomics and Safari Gestures

Figma's web client assumes a desktop browser where the viewport stays pinned at `100%` scale, scrollbars stay inside the canvas, and browser navigation only happens when you click a tab or press a back button. Mobile Safari assumes the opposite: every webpage is a scrollable article where touch drags belong to browser navigation and page zooming first.

## Four collisions in Mobile Safari

### 1. Screen-edge history swipes (`UIScreenEdgePanGestureRecognizer`)

On iPadOS, swiping inward within roughly `20 pt` of the left or right bezel triggers Safari's back/forward page navigation. In Figma UI3, the Layers panel scrollbar sits right along the left edge, and the Design inspector's numeric scrubbers and panel edges sit right along the right edge. Reaching to drag a slider or pan near the edge routinely pops the browser back to the Figma file list mid-edit.

### 2. `visualViewport` pinch scaling vs WebGL canvas zoom

In Figma, a two-finger pinch is supposed to zoom the WebGL artboard around your fingers. In Safari, if either finger lands near a floating UI3 panel or the gesture starts slightly fast, Safari intercepts the event as a browser-level `visualViewport` zoom. Once the DOM itself zooms to `135%` or `160%`, Figma's sidebars clip off the screen, mouse/pencil hit-testing drifts, and tapping a numeric input box forces iOS to zoom the viewport again.

### 3. Double-tap and input-focus zoom

Tapping rapidly on a text box or a small `X / Y / W / H` inspector field in a mobile browser often triggers WebKit's double-tap zoom or auto-focus zoom-in when the `<input>` font size is below `16 px`. Editing a string of Auto Layout padding values (`16`, `24`, `12`) turns into repeated pinch-out resets.

### 4. Vertical and horizontal chrome loss

Compare how a `1210 x 834 pt` 11-inch iPad screen is divided between Safari and a dedicated container:

```text
Mobile Safari (11-inch iPad, 1210 x 834 pt)
+-------------------------------------------------------------------+
| Safari URL Bar + Tab Strip (~90-110 pt)                           |
+-------------+---------------------------------------+-------------+
| UI3 Layers  | Canvas (~730 pt wide)                 | UI3 Design  |
| (~240 pt)   |                                       | (~240 pt)   |
|             | [Figma Web Floating Toolbar]          |             |
+-------------+---------------------------------------+-------------+
(No modifier keys; pinch & edge-swipe compete with canvas)

Figgy (11-inch iPad, 1210 x 834 pt)
+-------------------------------------------------------------------+
| Native TopBar (44 pt): Home | Pinned Tabs | Doc Tab | + | ...     |
+-------------+---------------------------------------+-------------+
| UI3 Layers  | Canvas (full 1210 x 690 pt when collapsed) | Design |
| (1-tap hide)|                                       | (1-tap hide)|
+-------------+---------------------------------------+-------------+
| Row 1 (48 pt): [Sidebar] | Tools & Modes | [Sidebar]              |
| Row 2 (52 pt): [Cmd Opt Shift] | Edit Commands | [Undo Redo]      |
+-------------------------------------------------------------------+
```

Adding `figma.com` to the iPadOS Home Screen removes the top Safari URL bar (`~810 pt` tall), which looks tempting at first. In day-to-day editing, it still leaves you without left-hand modifiers, without local fonts, without independent panel scaling, and with only one active web view.

## Independent Page Zoom vs canvas zoom

Zooming the canvas (`Cmd + +` / pinch) changes how big an artboard appears inside WebGL, while Figma's UI3 panels stay at fixed CSS pixel sizes. **Page Zoom** scales the surrounding web UI chrome independently, without breaking canvas panning or touch coordinates.

| Device | Available Page Zoom steps | Default | Practical use case |
|---|---|---|---|
| **iPad (`iPadOS 18+`)** | `80%`, `90%`, `100%`, `110%`, `125%`, `150%` | `100%` | `80%-90%` fits more UI3 inspector sections on an 11-inch screen without scrolling; `110%-125%` enlarges tiny numeric fields and dropdown targets for finger taps without Pencil |
| **iPhone (`iOS 18+`)** | `60%`, `70%`, `80%`, `90%`, `100%` | `80%` | `60%-80%` shrinks desktop UI3 panels enough that opening one inspector drawer does not cover the entire phone viewport |

A subtle detail on iPad is how `80%-90%` combines with the one-tap sidebar toggles in Row 1 of the bottom Touchbar. Even on an 11-inch iPad, leaving both UI3 sidebars open costs `~480 pt` of width (nearly `40%` of the display). Putting the Left Sidebar and Right Sidebar collapse buttons at the extreme bottom-left and bottom-right corners lets you treat panels like drawers: tap corner to pick a frame or token, tap corner to drop back to a `1210 pt` wide canvas.

## Form-factor adaptation: iPad, iPhone, and Duo

- **iPad (`1210 x 834 pt` 11-inch / `1376 x 1032 pt` 13-inch)**: `44 pt` top bar + `100 pt` two-row bottom Touchbar (`48 pt` + `52 pt`). Gestures lock out browser history swipes and viewport pinch while keeping two-finger tap to Undo and three-finger tap to Redo.
- **iPhone (`402 x 874 pt`)**: `44 pt` top bar + compact `92 pt` bottom Touchbar (`44 pt` + `48 pt`) above the `30 pt` home indicator, with sidebars collapsed by default and `80%` initial Page Zoom (`60%-100%` range). Enough for fixing copy, swapping component variants, adjusting Auto Layout gaps, or checking Dev Mode values away from a desk.
- **Foldable Duo**: When unfolded across two halves, the Figma canvas moves to the upper display while the lower display acts as a dedicated native trackpad workspace so your fingers never obscure the artboard.

Back to [README](../README.md).
