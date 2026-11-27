# Tabs, Render Profiles, and WebKit Memory on iPadOS

The single fastest way Safari breaks an iPad Figma session is not input lag; it is losing your place. You open a design file, zoom into a component state, switch to Slack or Files for 20 seconds to check a message or copy a hex code, switch back to Safari, and watch the page flash white with `"This webpage was reloaded"`.

## Why Figma tabs get killed faster than normal web tabs

On iPadOS, each WebKit tab runs in an out-of-process `com.apple.WebKit.WebContent` helper process. Unlike a news article or documentation page, a single active Figma Design file allocates substantial non-purgeable dirty memory:

- **WebAssembly linear heap** holding the document node graph, Auto Layout solver, and undo history.
- **WebGL2 backing framebuffers** scaled to the iPad's `2x` Retina display (`1210 x 834 pt` = `2420 x 1668 px`; `1376 x 1032 pt` = `2752 x 2064 px`).
- **Decoded raster images and glyph texture atlases** cached on GPU memory across dozens of pages and artboards.

When iPadOS switches away from a browser or runs low on free RAM, the kernel's **Jetsam** memory manager ranks background processes by dirty memory footprint. Because a heavy Figma `WebContent` process can easily consume several hundred megabytes, it sits near the very top of Jetsam's eviction list. In Safari, mixing 10 casual web tabs (social feeds, documentation, video embeds) with 3 Figma tabs forces constant background termination and cold reloads.

## Render profiles: trading pixel density for frame rate and RAM

To handle files ranging from a 5-frame wireframe to a multi-page production design system on both `8 GB` iPads (M1/M2 Air, base iPads) and `16 GB` iPad Pros, Figgy exposes four selectable **Rendering** profiles in the `...` options menu:

| Profile | Rendering & memory tradeoff | Best suited for |
|---|---|---|
| **High Res** | Full native Retina canvas backing scale and sharpest text/vector edges; highest GPU & RAM usage | `16 GB` iPads, color/typography review, presentation mode, light-to-medium files |
| **Balanced** *(default)* | Balances Retina sharpness with controlled memory footprint for sustained multi-tab work | Everyday UI3 editing across `8 GB` and `16 GB` iPads |
| **Performance** | Reduces canvas rendering overhead to prioritize `120 Hz` ProMotion pan/zoom responsiveness | Large multi-page files with heavy shadows, blurs, or high-res mockups that stutter during pan |
| **Low Memory** | Aggressively caps canvas backing memory to avoid `WebContent` Jetsam crashes | Very heavy design systems on `8 GB` iPads or iPhones, or when holding multiple pinned files open simultaneously |

If a large Figma file starts stuttering during two-finger pans or triggers a sudden tab reload mid-zoom, dropping from `High Res` or `Balanced` to `Performance` or `Low Memory` immediately lowers WebGL framebuffer pressure without closing the file.

## Pinned tabs vs unbounded browser tabs

Figgy separates active Figma work from general web browsing by treating the `44 pt` top bar as a bounded project switcher rather than an infinite tab strip:

- **Free tier (`3` active tabs)** vs **Pro (`unlimited` + pinned residency)**: frequently referenced files (a master component library, a design token sheet, a sprint scratchpad) can be pinned via the tab context menu (`Refresh` / `Pin` / `Close`). Pinned tabs appear as compact icon cells on the left of the `TopBar` with a `#2D9980` bottom bar on the active tab.
- **RAM-budgeted residency**: keeping open tabs focused strictly on active Figma/FigJam documents avoids sharing WebKit's memory budget with unrelated web media tabs, letting quick switches to Slack, Messages, or Files return to the exact viewport position and zoom level.

## Honest hardware limits on 8 GB vs 16 GB devices

Software scheduling helps, but it cannot override iPadOS kernel limits:

- **On `8 GB` iPads (most iPad Air and 256/512 GB iPad Pro models)**: iPadOS caps per-app and background `WebContent` memory tightly. Keeping 2-3 medium files pinned while switching to light apps (Slack, Notes, Files) works cleanly; launching a heavy camera, video editor, or 3D game in the background will still prompt iPadOS to reclaim WebKit memory.
- **On `16 GB` iPads (1 TB / 2 TB M-series iPad Pro)**: significantly more headroom for holding multiple pinned component libraries and high-resolution canvases simultaneously.
- **Practical habit**: if you work across a giant 20-page company design file on an `8 GB` iPad, switching Rendering to `Low Memory` or `Performance` and pinning only 2-3 active files gives the most reliable reload-free session.

Back to [README](../README.md).
