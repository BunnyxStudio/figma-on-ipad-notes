# Figma on iPadOS: Engineering Notes

Technical notes, measurements, and design tradeoffs from building [Figgy](https://figgy.cc/), an iPadOS and iOS browser built around Figma and FigJam (`v1.3.0`, App Store ID `6770059807`).

I started writing these down because most discussions about using Figma on an iPad stop at "Figma should make an official iPad app." In practice, Figma's editor already runs on WebAssembly and WebGL, which means Safari on an M-series iPad can load and render the full desktop editor today. The real gap is everything around the canvas: browser chrome eating vertical space, screen-edge gestures canceling drags, no thumb access to `Command`, `Option`, or `Shift`, blocked local `.ttf`/`.otf` fonts, and iPadOS terminating background WebKit tabs.

These notes document what actually happens inside WebKit on iPadOS 18+ and iOS 18+, how the different workarounds compare, and why I chose specific layout and interaction boundaries in Figgy.

## Contents

1. [Architecture and tradeoffs](./notes/architecture-and-tradeoffs.md): comparing the official viewer, Sidecar, legacy WebKit patching (Figurative), and an unmodified `WKWebView` shell, plus menu-only CJK localization and free/Pro boundaries.
2. [Canvas ergonomics and Safari gestures](./notes/canvas-and-gestures.md): viewport `pt` budgets, `UIScreenEdgePanGestureRecognizer` conflicts, `visualViewport` pinch scaling, UI3 panel density, and independent Page Zoom steps.
3. [Modifier keys and Apple Pencil](./notes/modifiers-and-pencil.md): step-by-step action comparisons without a keyboard, the two-row `100 pt` bottom Touchbar layout, hold-vs-latch states, Pencil Hover color sampling, and Pencil Pro Squeeze.
4. [Local fonts on iPadOS](./notes/local-fonts.md): why iPadOS font configuration profiles never reach `figma.com`, how loopback local network font access works, and OpenType `.ttf`/`.otf`/`.ttc` edge cases.
5. [Tabs, render profiles, and WebKit memory](./notes/tabs-and-memory.md): how `WebContent` Jetsam eviction causes white-screen reloads, how `High Res` / `Balanced` / `Performance` / `Low Memory` profiles trade sharpness for frame rate, and how pinned tabs behave on 8 GB vs 16 GB iPads.

## Measured viewport and chrome budgets

On an 11-inch iPad held horizontally (`1210 x 834 pt` effective layout coordinates) and a standard iPhone in portrait (`402 x 874 pt`), the browser frame surrounding `figma.com` determines how much room remains for UI3 floating panels and the artboard itself.

| Environment | Device & frame | Top chrome | Bottom chrome | Net WebKit viewport | Left/right UI3 panels | Notes |
|---|---|---|---|---|---|---|
| Official Figma App | 11-inch iPad (`1210 x 834 pt`) | Minimal header | Viewer bar | Native viewer | None (read-only) | Fast launch; no Design layer editing |
| Mobile Safari | 11-inch iPad (`1210 x 834 pt`) | `~90-110 pt` (address + tab strip) | `0 pt` native (`~56 pt` Figma web bar inside) | `~1210 x 724 pt` | `~480 pt` combined (`~240 pt` each) | Pinch zoom scales DOM; edge swipe pops history |
| Safari Home Screen clip | 11-inch iPad (`1210 x 834 pt`) | `~24 pt` status bar | `0 pt` native | `~1210 x 810 pt` | `~480 pt` combined | No modifier bar; no local fonts; background reload |
| Figgy (`v1.3.0`) | 11-inch iPad (`1210 x 834 pt`) | `44 pt` (`TopBar`) | `100 pt` (`48 pt` + `52 pt`) | `1210 x 690 pt` | One-tap collapse to `0 pt` | Reclaims `~480 pt` width via corner toggles |
| Mobile Safari | iPhone (`402 x 874 pt`) | `62 pt` safe + `~90 pt` Safari bar | `30 pt` home bar | `402 x 692 pt` | Panels overlap canvas | `100%` desktop panels block editing |
| Figgy (`v1.3.0`) | iPhone (`402 x 874 pt`) | `62 pt` safe + `44 pt` (`TopBar`) | `92 pt` (`44 pt` + `48 pt`) + `30 pt` safe | `402 x 646 pt` | Collapsed by default | `60%-100%` Page Zoom (`80%` default) |

On first glance, `1210 x 690 pt` looks slightly shorter than a Home Screen web clip (`810 pt`). In actual use, the difference is the opposite: because Figgy's bottom `100 pt` bar mirrors Figma's tools, modes, sidebar toggles, and `Cmd`/`Opt`/`Shift` keys in native SwiftUI, collapsing Figma's web sidebars from the two lower corners immediately opens up `~1210 pt` of uninterrupted horizontal space instead of leaving `~730 pt` squeezed between two `~240 pt` panels.

## Side-by-side capability matrix

| Capability | Official Figma App | Mobile Safari | Home Screen Web Clip | Figurative (2020-2024) | Figgy (`v1.3.0`) |
|---|---|---|---|---|---|
| Figma Design layer & Auto Layout editing | View and comment only | Full web editor | Full web editor | Discontinued (late 2024) | Full web editor |
| FigJam, Figma Slides & Dev Mode | FigJam edit; Slides view | Full web workspace | Full web workspace | Built before UI3 and Slides | Design, FigJam, Slides, Dev Mode |
| UI3 sidebars on 11-inch iPads | Viewer layout | Manual web clicks | Manual web clicks | Built for older UI | One-tap native left/right toggles |
| Touch modifiers (`Cmd`, `Opt`, `Shift`) | None | Hardware keyboard only | Hardware keyboard only | Older overlay bar | Native two-row thumb Touchbar |
| Hold vs tap-to-latch modifiers | None | Hardware keyboard only | Hardware keyboard only | Limited | Momentary chord hold or single-tap latch |
| Browser edge-swipe / viewport zoom lock | Native app | Conflicts with canvas | Partial | Custom patches | Suppressed in container; 2/3-finger Undo/Redo |
| Apple Pencil Hover & Pencil Pro Squeeze | FigJam sketching | Basic pointer events | Basic pointer events | Pre-Pencil Pro | Live hex color loupe + Squeeze palette |
| Local `.ttf` / `.otf` font files | Cloud fonts only | Blocked by sandbox | Blocked by sandbox | Legacy workaround | Bundled free + Files import (Pro) |
| Background tab residency | Single file | Purged by Jetsam | Single web view | Legacy | Pinned tabs (`3` free; unlimited Pro) |
| Independent UI chrome scaling (Page Zoom) | Canvas only | Scales entire viewport | Fixed `100%` | Fixed | `80%-150%` iPad; `60%-100%` iPhone (Pro) |
| Heavy-file GPU/RAM throttling | Native | Fixed | Fixed | Fixed | `High Res`, `Balanced`, `Performance`, `Low Memory` |
| Menu-only Chinese interface toggle | System language | Web translate breaks layers | None | None | Translates menus only; canvas untouched |
| iPhone emergency editing | Mirror & comments | Desktop UI overflows | Desktop UI overflows | iPad-focused | Universal (`iPadOS 18+` & `iOS 18+`) |
| Pricing | Free | Free | Free | Discontinued | Core free; Pro `$1.99/mo` or `$9.99` once (US) |

## Which setup fits which job

These approaches solve different problems, and it is easy to waste time forcing the wrong one:

- **Use the official free Figma iPad app** when you are walking into a review meeting, playing back a prototype, leaving comments, or sketching on a FigJam board. It opens faster than any WebKit session and uses less memory.
- **Use Apple Sidecar (or a remote desktop app)** when your MacBook is already sitting next to you or on the same fast local network and you need a multi-thousand-component design system with desktop plugins and full OS fonts.
- **Use Mobile Safari** if you always carry a Magic Keyboard and trackpad, work on one file at a time, and only rely on Google Fonts or Figma Organization cloud fonts.
- **Use Figgy** when you want to detach the keyboard and edit Figma Design UI3, Slides, or Dev Mode directly on glass with your left thumb and Apple Pencil, keep a small set of design files pinned without constant reloads, or load local `.ttf`/`.otf` brand fonts on an iPad or iPhone.
- **Still keep a Mac for** heavy library architecture, batch plugin scripts, multi-monitor color grading, or days-long layout production. An 11-inch or 13-inch iPad is a focused bench for portable editing and iteration, not a replacement for a 27-inch studio display.

## Scope and verification

What these notes cover:

- Measured viewport geometry, input behavior, font loading constraints, and WebKit memory limits observed on `iPadOS 18+` and `iOS 18+`.
- Design decisions and tradeoffs made while shipping Figgy `v1.0` through `v1.3.0`.
- Public references to Apple UIKit/WebKit behavior and Figma Help Center documentation.

What these notes do not cover:

- Native iPad vector apps that cannot open live Figma cloud `.fig` files collaboratively (such as Affinity Designer or Concepts).
- Internal Xcode source files for Figgy.
- Undocumented private WebKit SPI hooks.

## References

- Apple App Store listing: [Figgy for Figma (id6770059807)](https://apps.apple.com/us/app/figgy-for-figma/id6770059807)
- Official Figma system requirements: [What are the system requirements for Figma](https://help.figma.com/hc/en-us/articles/360039827194-What-are-the-system-requirements-for-Figma)
- Figma local fonts documentation: [Local network access in Figma](https://help.figma.com/hc/en-us/articles/34458998159511-Local-network-access-in-Figma)
- Product site, FAQ, and guides: [figgy.cc](https://figgy.cc/)

## License

[MIT](./LICENSE) - Copyright (c) 2026 BunnyxStudio. Figgy is an independent product and is not affiliated with Figma, Inc.
