# Tabs and WebKit Memory on iPadOS

One of the most common complaints about editing Figma in Mobile Safari is losing your viewport and waiting through a white-screen reload every time you switch to Slack, Messages, or Files and come back.

## Why iPadOS kills background Figma tabs

WebKit on iPadOS isolates each browser tab into an out-of-process `WKWebView` `WebContent` process. Unlike simple HTML pages, an open Figma file holds:

- WebAssembly heap memory for the Figma document tree
- WebGL textures and canvas buffers for artboards and raster assets
- Component library state

When you background Safari or open several tabs at once, iPadOS enforces per-process and system-wide RAM budgets (Jetsam). Because a single heavy Figma document can consume hundreds of megabytes of `WebContent` memory, iPadOS routinely terminates background WebKit processes first to keep the foreground app responsive. When you switch back, Safari detects the terminated `WebContent` process and reloads the entire file from scratch.

## Practical ways to reduce reloads

1. **Keep the active file count small.** Having 8-12 Figma tabs open simultaneously in a general browser guarantees aggressive background purging on 8 GB iPads. Keep only the active feature file and 1-2 reference libraries open.
2. **Switch rendering profiles when files get heavy.** Lowering rendering overhead on large multi-page files reduces peak GPU/WebGL memory pressure and helps prevent sudden crashes during pan and zoom.
3. **Separate pinned working tabs from casual browsing.** Mixing general web browsing (social feeds, video, documentation) in the same tab pool as Figma competes for the same WebKit process budget.

## How Figgy handles pinned tabs

Figgy treats open Figma files as a bounded set of pinned project tabs rather than an unbounded general browser:

- Up to **3 active tabs** are included in the free tier; **unlimited tabs and pinned residency** are part of Figgy Pro.
- Pinned tabs are scheduled to stay resident within iPadOS RAM limits so quick trips to another app (for example, copying a hex code or checking a spec) do not immediately drop your zoom level and scroll position.
- Hardware memory limits still apply: on 8 GB iPads with huge files, iPadOS itself can still reclaim memory under heavy multitasking, so keeping pinned files focused remains good hygiene.
