# Modifier Keys and Apple Pencil Without a Keyboard

People often assume Figma on a tablet needs better drawing tools. In practice, UI design in Figma is mostly selection, alignment, nesting, duplication, and spacing checks, and almost all of those actions rely on holding a left-hand modifier key while the right hand moves the pointer.

Once you detach the Magic Keyboard, those chords disappear. Here is what changes in everyday editing:

| Everyday Figma action | Desktop (Mac + Mouse) | Mobile Safari (Pencil only) | Figgy (Left thumb + Right Pencil) |
|---|---|---|---|
| **Deep-select nested text inside Auto Layout** | Hold `Cmd` + click (`1` step) | Double-tap repeatedly through 4-6 wrapper frames | Tap/hold `Cmd` in Row 2 + tap text (`1` step) |
| **Duplicate a card along an axis** | Hold `Opt` + drag (`1` step) | Tap card, open context menu, Copy, Paste, then drag | Hold `Opt` with left thumb + drag copy with Pencil (`1` step) |
| **Measure redline gap to neighbor** | Select frame, hold `Opt` + hover (`1` step) | Not available without hardware keyboard | Latch `Opt` + hover or point with Pencil (`1` step) |
| **Multi-select 3 separate frames** | Hold `Shift` + click each frame | Draw marquee box (often drags background frame) | Tap `Shift` latch + tap each frame |
| **Sample exact pixel Hex color** | Press `I`, click pixel | Tap fill swatch, tap eyedropper, drag blindly under finger | Hover Apple Pencil `5-10 mm` above glass to read live `#HEX` |
| **Collapse both UI3 sidebars** | `Cmd + \` | Tap small web collapse icons at top corners | Tap bottom-left and bottom-right corner cells blindly |
| **Wrap layers in Frame / Group** | `Opt+Cmd+G` / `Cmd+G` | Multi-step right-click context menu | Tap `Frame` or `Group` icon directly in Row 2 |
| **Undo / Redo** | `Cmd+Z` / `Shift+Cmd+Z` | Small top menu or 3-finger swipe bar | Two-finger tap Undo; three-finger tap Redo (or Row 2 buttons) |

## Anatomy of the two-row Touchbar

In Figgy, the bottom bar is `100 pt` tall on iPad (`48 pt` Row 1 + `52 pt` Row 2) and `92 pt` tall on iPhone (`44 pt` + `48 pt`), rendered in native SwiftUI outside the WebKit viewport:

```text
Row 1 (48 pt): Spatial panels, primary tools, and editor modes
+------+--------------------------------------------+---------------+---+------+
| Left | Move v  Frame v  Rect v  Pen v  Text  Code | Draw Des Dev  | ? | Right|
| Panel| (active indicator: 18x2 #2D9980 underline) | (Mode switch) |   | Panel|
+------+--------------------------------------------+---------------+---+------+

Row 2 (52 pt): Thumb modifiers, quick edit actions, and history
+------------------+------------------------------------------+-------+--------+
| Cmd   Opt  Shift | Copy Paste Del Dup Grp Ungrp Frm CopyPNG | [...] | Undo   |
| (Hold or Latch)  | (Customizable order in Figgy Pro)        | More  | Redo   |
+------------------+------------------------------------------+-------+--------+
```

### Three deliberate layout decisions

1. **Strictly icon-only in both rows (no text labels underneath).** Text labels look helpful on day one, but across 7 UI languages (`English`, `Chinese`, `Japanese`, `Korean`, `German`, `Spanish`, `French`), German or French labels widen cells unpredictably and shift physical key coordinates. Keeping both rows pure icons keeps `Cmd`, `Opt`, `Shift`, `Copy`, and `Undo` at exact fixed positions for muscle memory.
2. **Sidebar toggles in the outer corners.** By Fitts's law, the two bottom corners are the easiest blind-tap targets when your eyes stay on the canvas. On an 11-inch iPad, opening Layers, selecting a buried node, and hiding Layers again takes two quick corner taps with zero pointer travel.
3. **Mirrored tool and mode indicators (`#2D9980`).** Switching between `Design`, `FigJam` (`Draw`), `Motion`, and `Dev Mode` is one tap away, and active tools show a small `18 x 2 pt` teal underline directly above the thumb bar.

## Hold vs tap-to-latch state machine

Touch modifier keys fail if they only support one mode:

- **If they only work on hold**: inspecting redlines across 10 elements forces your left thumb to clamp onto glass for 30 seconds straight.
- **If they only work on tap-toggle**: duplicating a single button requires tapping `Opt`, dragging, and remembering to tap `Opt` off before your next click deletes or duplicates something unintended.

Supporting both behaviors solves this:

- **Momentary chord hold**: press and hold `Opt` with your left thumb while dragging a component with Apple Pencil. Releasing your thumb immediately clears `Opt`.
- **Single-tap latch**: tap `Cmd` or `Opt` quickly without dragging on canvas, and the key stays highlighted (`on`) while you tap through multiple nested layers or check spacing redlines. Tap once more to release.

## Apple Pencil Hover vs Pencil Pro Squeeze

Capacitive finger touches cover roughly `7-10 mm` of glass and frequently register a `1-2 px` jitter on lift, which accidentally nudges unlocked frames by `1 px` in Figma. Stylus hover and barrel squeeze address two different parts of that friction:

- **Hover Preview (`UIHoverGestureRecognizer`)**: On iPads with Apple Pencil hover support, holding the tip a few millimeters above the display highlights target layers before you commit a tap and surfaces a compact dark optical loupe (`#1C1E22`) showing a zoomed pixel grid, color swatch, and live `#HEX` value. You can read exact hex codes across an artboard without entering eyedropper mode or risking accidental selection changes.
- **Apple Pencil Pro Squeeze (`UIPencilInteraction`)**: Squeezing the barrel opens a compact floating capsule right next to the cursor (`Undo`, `Redo`, `Copy`, `Paste`, `Duplicate`, or `Cmd`/`Opt`/`Shift` quick access) so repetitive edits happen at the pen tip rather than bouncing back to the bottom bar.
- **Baseline iPads without Hover or Pencil Pro**: Two-finger tap Undo, three-finger tap Redo, and the full two-row bottom Touchbar work on every `iPadOS 18+` and `iOS 18+` device.

## Hardware keyboard handoff

Attaching a Magic Keyboard or Bluetooth keyboard automatically restores normal desktop shortcuts (`Cmd+Z`, `Opt+Drag`, `Cmd+\`), while leaving the native tab bar and local font bridge active. For designers whose primary workstation runs Windows or Linux, Figgy Pro also exposes a `Windows / PC` shortcut mapping option (`Ctrl` mapped to Figma `Command` chords) so external keyboard muscle memory matches desktop Figma on Windows.

Back to [README](../README.md).
