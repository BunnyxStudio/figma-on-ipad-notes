# Architecture and Tradeoffs

Every third-party attempt to run Figma on an iPad runs into the same boundary: Figma's rendering engine is proprietary WebAssembly and WebGL running inside `figma.com`, while the iPad's touch, stylus, window, and font systems live in iPadOS native frameworks. Where you draw the line between those two layers decides whether the app survives OS updates and Figma redesigns.

## Four ways to put Figma on an iPad

| Approach | How it works | What works well | Where it breaks |
|---|---|---|---|
| **Official Figma App** | Native iOS/iPadOS shell for file browsing, commenting, prototype playback, and FigJam | Fast startup, low RAM footprint, native Pencil ink in FigJam | Design files are locked to view-only; no Auto Layout, variant, or text editing |
| **Apple Sidecar / Remote Desktop** | Streams macOS Figma over Wi-Fi/USB-C to the iPad display | Full desktop Figma, desktop plugins, all Mac fonts | Requires a nearby Mac; latency or drops on cellular/cafe Wi-Fi; no native touch Touchbar |
| **Deep WebKit Patching (Figurative, 2020-2024)** | Wrapped `figma.com` while injecting private WebKit tweaks and custom overlays into the web UI | First proof that desktop Figma could be edited with touch and Pencil on iPad | Relied on WebKit internals and pre-UI3 Figma DOM assumptions; discontinued late 2024 |
| **Boundary-Clean Native Shell (Figgy)** | Runs unmodified `figma.com` inside standard `WKWebView`; places tabs, Touchbar, zoom, and fonts outside the web DOM | Survives Figma UI3 updates and iPadOS 18+ releases; zero account lock-in | Cannot invent features Figma's web editor lacks (such as offline local `.fig` editing) |

When Figurative stopped receiving updates and disappeared from the App Store in late 2024, the lesson was clear: mutating Figma's internal DOM or hooking undocumented WebKit methods creates brittle coupling. Whenever Figma ships a major UI overhaul (like UI3) or Apple updates WebKit gesture recognizers, invasive patches break across the entire editor.

## Drawing a clean boundary around `WKWebView`

Figgy avoids patching Figma's rendering engine or layout DOM. Instead, the app splits responsibilities strictly at the WebKit container boundary:

```text
+-------------------------------------------------------------------+
| Native SwiftUI TopBar (44 pt)                                     |
| [Home] | [Pinned Tabs (RAM-resident)] | [Active Tab] | [+] | [...] |
+-------------------------------------------------------------------+
| Standard WKWebView (Unmodified figma.com WASM / WebGL / UI3)      |
|                                                                   |
|  - Figma Design / FigJam / Figma Slides / Dev Mode                |
|  - Browser edge-back & visualViewport pinch zoom suppressed       |
|  - Page Zoom (80-150% iPad / 60-100% iPhone) & Render Profiles    |
|  - Optional menu-only CJK dictionary translation                  |
|                                                                   |
|  Bridged native events:                                           |
|   * UIHoverGestureRecognizer  --> Hover Pixel Loupe (#1C1E22 HUD) |
|   * UIPencilInteraction       --> Pencil Pro Squeeze capsule      |
|   * On-device 127.0.0.1 agent <-- Files app (.ttf / .otf store)   |
+-------------------------------------------------------------------+
| Native SwiftUI EditorChromeBar (100 pt iPad / 92 pt iPhone)       |
| Row 1: [Left Panel] | Tools & Modes | [Right Panel]               |
| Row 2: [Cmd Opt Shift] | Edit Commands | [Undo Redo]              |
+-------------------------------------------------------------------+
```

Three practical consequences follow from keeping `figma.com` unmodified:

1. **Zero migration and zero file lock-in.** Signing in opens your real Figma cloud account directly inside WebKit. Drafts, team libraries, comments, FigJam boards, Figma Slides, and Dev Mode work with your existing Figma permissions, and you can switch back to a Mac at any second.
2. **UI3 compatibility by default.** Because Figma's tools, properties inspector, Variables, and Dev Mode panels render directly from `figma.com`, Figma updates arrive immediately without waiting for an app release.
3. **Predictable failure modes.** Native bars never collide with Figma's internal web overlays, and standard iPadOS memory and permission APIs handle fonts and tabs without private entitlements.

## Selective UI localization vs browser translation

One problem surfaced immediately among Chinese-speaking designers: Figma's desktop editor does not ship an official Simplified Chinese interface, and using Safari's built-in page translation or third-party translation extensions inside a design file creates a subtle bug.

Generic web translators walk the entire DOM blindly. Inside Figma, that means they translate not only the editor's `Design`, `Auto layout`, and `Stroke` labels, but also layer names in the left Layers panel, component names, and even text nodes inside the workspace. Worse, mutated text nodes can accidentally overwrite real copy when edited or confuse collaborators on English systems.

Figgy handles localization as a strict, toggleable chrome-only layer (`Language -> Original / Chinese`):

- Only known Figma editor menus, inspector headers, and control labels are mapped.
- User-authored layer names, component titles, page names, and text layers on the canvas are left in their original strings.
- Switching back to `Original` restores the untouched English editor UI in one tap.

## Reflections on Free vs Pro boundaries

While deciding what to put behind Figgy Pro (`$1.99/mo` or `$9.99` lifetime in the US; `¥15/mo` or `¥68` lifetime in mainland China), I intentionally avoided gating core editing, exports, or putting a 7-day countdown on the app.

Editing on glass is personal: some designers discover they love fixing Auto Layout spacing with an Apple Pencil on a train, while others realize after two days that they still prefer a laptop trackpad. If a free tier locks saving or hides the `Option` key behind a paywall, you cannot even evaluate whether the workflow makes sense for your hands.

So the boundary sits cleanly between **core editing** and **power-user configuration**:

- **Free includes the full workspace**: Figma Design, FigJam, Figma Slides, Dev Mode, the default two-row Touchbar (`Cmd`, `Opt`, `Shift`), Apple Pencil Hover and Pencil Pro Squeeze, bundled open-source fonts, one-tap Chinese UI toggle, and up to `3` active tabs.
- **Pro unlocks advanced customization**: importing custom `.ttf`/`.otf` font files from the Files app, unlimited pinned tabs, custom Page Zoom ratios (`80%-150%` on iPad, `60%-100%` on iPhone), reordering Touchbar actions, alternative gesture profiles, and Windows (`Ctrl`) shortcut mapping.

Back to [README](../README.md).
