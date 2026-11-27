# Modifier Keys and Apple Pencil Without a Keyboard

Desktop Figma speed depends heavily on chording a left-hand modifier key with a right-hand pointer drag. Removing the Magic Keyboard breaks that loop unless those modifier states remain accessible on screen.

## The three modifiers Figma relies on most

| Modifier + Gesture | Desktop action | Why touch-only fails |
|---|---|---|
| `Option` (`Alt`) + Drag | Duplicate layer or component | Without `Option`, dragging only moves the original layer |
| `Option` (`Alt`) + Hover/Select | Inspect redline spacing between objects | No hover modifier key in Safari |
| `Command` (`Ctrl`) + Tap | Deep-select child layers inside nested Auto Layout frames | Tapping selects the outer frame first, forcing repeated double-taps |
| `Shift` + Tap / Drag | Multi-select frames or lock aspect ratio on resize | Touch menus do not hold `Shift` across drags |

## Hold vs latch on glass

On a physical keyboard, your pinky or thumb rests on `Option` or `Command` while you drag. On a touchscreen, two input patterns are useful depending on what you are doing:

- **Momentary hold**: press and hold `Option` with your left thumb while dragging a layer with Apple Pencil in your right hand to duplicate it. Release the thumb and `Option` resets.
- **Tap to latch**: tap `Command` or `Option` once to keep it active while you tap through several nested frames or measure spacing across a page, then tap again to clear it.

Figgy places these modifiers alongside core tools (`Move`, `Frame`, `Text`, `Pen`, `Undo`, `Redo`, `Copy`, `Paste`) in a native two-row Touchbar along the bottom edge, and switches automatically to normal keyboard shortcuts (with optional macOS or Windows key mapping) whenever a physical keyboard is connected.

## Apple Pencil Hover vs Apple Pencil Pro Squeeze

Different iPad and Pencil generations expose different hardware events to iPadOS:

- **Apple Pencil Hover (supported iPads)**: `UIHoverGestureRecognizer` reports pointer coordinates a few millimeters above the display. Figgy uses hover coordinates to highlight layers before a tap and preview the live pixel color and Hex value under the tip.
- **Apple Pencil Pro Squeeze (`UIPencilInteraction`)**: the barrel squeeze sensor on Apple Pencil Pro triggers a compact floating palette right next to the cursor (`Undo`, `Redo`, `Copy`, `Paste`, `Duplicate`) so your hand does not have to travel down to the toolbar for common actions.
- **All iPadOS 18+ iPads**: even without Hover or Pencil Pro hardware, the bottom two-row Touchbar, two-finger tap Undo, and three-finger tap Redo work across all supported devices.
