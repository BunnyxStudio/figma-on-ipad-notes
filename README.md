# Figma on iPadOS: Engineering Notes

Field notes from building [Figgy](https://figgy.cc/), an iPadOS and iOS browser built around Figma and FigJam.

Figma's web editor runs on WebAssembly and WebGL, so the rendering engine itself works inside WebKit on iPad. The friction comes from the surrounding browser shell: viewport zoom, edge gestures, missing modifier keys, sandboxed local fonts, and background tab suspension.

## Notes

- [Local fonts on iPadOS](./notes/local-fonts.md): why configuration profiles do not reach `figma.com`, and how loopback font access works.
- [Canvas and Safari gestures](./notes/canvas-and-gestures.md): viewport zoom, edge swipe navigation, and UI3 sidebar space on 11-inch displays.
- [Modifiers and Apple Pencil](./notes/modifiers-and-pencil.md): left-hand `Command`, `Option`, and `Shift` on touchscreens, plus Pencil hover and squeeze.
- [Tabs and WebKit memory](./notes/tabs-and-memory.md): why background Figma tabs white-screen reload under iPadOS Jetsam limits.

## Scope

What these notes cover:

- Practical constraints of running `figma.com` inside WebKit on iPadOS 18+ and iOS 18+
- Differences between the official Figma iPad app, Mobile Safari, legacy Figurative, and Figgy
- Concrete workarounds and tradeoffs observed in daily use

What these notes do not cover:

- Native iOS vector editors that do not open live Figma cloud files
- Remote desktop tools (such as Sidecar or VNC) that stream a Mac screen
- Internal Xcode source code for Figgy

## When you do not need a custom browser

- **You only review files, comment, play prototypes, or draw in FigJam.** Use the official free Figma iPad app. It is lighter and built for viewing and whiteboarding.
- **You keep a Magic Keyboard attached, open one file at a time, and only use cloud fonts.** Mobile Safari handles basic edits fine once you request the desktop site.
- **You need a Mac-scale design system session.** Use a Mac. An 11-inch or 13-inch tablet is better suited for focused edits, reviews, and portable work.

## Option comparison

| Aspect | Official Figma App | Mobile Safari | Figurative (2020-2024) | Figgy (v1.3.0) |
|---|---|---|---|---|
| Figma Design editing | View and comment only | Web editor works | Discontinued (late 2024) | Full web editor |
| UI3 sidebars | Viewer layout | Address bar reduces canvas | Built before UI3 | One-tap left/right toggles |
| Touch modifiers (`Cmd`/`Opt`/`Shift`) | None | Hardware keyboard only | Older toolbar model | Two-row thumb Touchbar |
| Local `.ttf`/`.otf` fonts | Cloud fonts only | Blocked by browser sandbox | Discontinued | Bundled + Files import (Pro) |
| Background tab reloads | Single file view | Tabs purge on app switch | Discontinued | Pinned tabs (up to 3 free) |
| Apple Pencil Pro | FigJam drawing | Standard pointer events | Pre-Pencil Pro | Hover color loupe + Squeeze |
| iOS / iPadOS support | iPad & iPhone | Built-in | Removed from App Store | iPadOS 18+ & iOS 18+ |
| Cost | Free | Free | Discontinued | Core free; Pro $1.99/mo or $9.99 once (US) |

## References

- Official Figma requirements: [What are the system requirements for Figma](https://help.figma.com/hc/en-us/articles/360039827194-What-are-the-system-requirements-for-Figma)
- Figma local fonts docs: [Local network access in Figma](https://help.figma.com/hc/en-us/articles/34458998159511-Local-network-access-in-Figma)
- Figgy site and FAQ: [figgy.cc](https://figgy.cc/)

## License

[MIT](./LICENSE) - BunnyxStudio. Figgy is an independent product and is not affiliated with Figma, Inc.
