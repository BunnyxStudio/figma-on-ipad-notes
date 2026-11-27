# Local Fonts in Figma on iPadOS

Opening a client or team Figma file in Safari on an iPad works fine until you double-click a text layer. As soon as the selection enters edit mode, Figma displays a yellow `"Missing fonts"` alert if the typeface is not a built-in Google Font or a cloud-uploaded Organization font, and editing the string resets the layer to a fallback font.

## Why iPadOS font profiles do not reach `figma.com`

On macOS and Windows, Figma's web editor does not ask the browser for a list of installed OS fonts directly (modern browsers block full font enumeration to prevent fingerprinting). Instead, Figma runs a local helper daemon (`Figma Font Helper` / `FigmaAgent`) that serves installed fonts over localhost (`127.0.0.1`).

On iPadOS, those paths are separated by the OS sandbox:

```text
macOS / Windows:
  figma.com (Browser) <---> 127.0.0.1 (FigmaAgent) <---> OS Font Directories

iPadOS Safari + Font Configuration Profile:
  Settings > General > Fonts ---> CoreText (Native Apps Only)
                                       X  (Blocked from WebKit pages)
                                  figma.com inside Safari (Cannot see profile fonts)

iPadOS + On-Device Loopback Font Service (Figgy):
  Files App (.ttf/.otf) ---> App Sandbox Store ---> On-Device Loopback Agent
                                                         ^
                                                         | (iPadOS Local Network permission)
                                                         v
                                               figma.com inside WKWebView
```

This is why installing a `.mobileconfig` font profile or a third-party font manager app (which registers fonts into iPadOS CoreText for Keynote or Procreate) still fails inside Safari when opening `figma.com`.

## Comparing the four font options on iPad

| Method | Works in `figma.com`? | Setup & requirements | CJK / custom brand fonts | Privacy / licensing boundary |
|---|---|---|---|---|
| **Google Fonts / Figma cloud defaults** | Yes | Zero setup | Missing custom brand & most CJK weights | Hosted by Figma / Google |
| **Figma Organization / Enterprise Shared Fonts** | Yes | Org/Enterprise plan admin upload | Full support across all team browsers | Uploaded to Figma workspace cloud |
| **iPadOS Font Configuration Profiles** | No | Install profile via Settings | CoreText native apps only; invisible to `figma.com` | Local to device |
| **On-device loopback font service (Figgy)** | Yes | Bundled open-source fonts free; custom `.ttf`/`.otf` import via Files (Pro) | Full support for `.ttf` and `.otf` (no file-size limit) | Files stay strictly on your iPad; never uploaded |

## Handshake steps inside Figma UI3

When using an on-device loopback service in Figgy:

1. Open the `...` menu in the upper-right corner of Figgy, open **Fonts**, tap `+`, and pick `.ttf` or `.otf` files from the iPadOS **Files** app.
2. Open an editable **Figma Design** file.
3. Open the top-left Figma menu and go to `Preferences` -> `Permissions and helpers` -> `Local network access`.
4. If the status shows `Show Me How To Connect`, open it and tap **Connect**, then tap **Allow** on the iPadOS `Local Network` permission prompt.
5. Reload the file once if needed (the connection pill inside Figgy's Fonts sheet also refreshes the active document) and search the font family in the right **Typography** panel.

Once connected, Figgy's Fonts sheet displays a green `Connected` indicator and lists each imported family under **Installed**.

## Real OpenType and file-format edge cases

Testing custom Western and CJK typefaces on iPadOS turns up several non-obvious quirks that have nothing to do with permissions:

| Symptom | Cause | Fix |
|---|---|---|
| File appears in Files picker, but `Installed` list stays empty | Selected an unextracted `.zip` archive, or picked a `.ttc` / `.otc` font collection | Extract the `.zip` in Files first. For `.ttc` / `.otc` collections (common on macOS system fonts), split or obtain standalone `.ttf` / `.otf` files; Figma's local font picker skips packed collections. |
| Imported `BrandFont_CN_Bold.otf` does not show up under that filename | Figma indexes by the OpenType `name` table **Family Name** (often an English string), not the filename on disk | Check the family name listed under `Installed` in Figgy's Fonts sheet (for example `Chiron GoRound TC VF` or `Departure Mono`) and search that exact string in Figma Typography. |
| Regular works, but Medium or Bold is missing | Each static weight lives in a separate `.ttf` / `.otf` file | Import the matching `Medium`, `SemiBold`, `Bold`, and `Italic` files into Figgy; Figma groups them automatically under the same family. |
| Large CJK font files (`10-25 MB`) fail elsewhere | Some web wrappers or font tools impose upload size caps | Figgy imposes no artificial file-size or font-count limits since files are served directly from local iPad storage. |
| Previously tapped "Don't Allow" on the iPadOS prompt | `Local Network` access was denied at the OS level | Open iPadOS `Settings` -> `Privacy & Security` -> `Local Network`, enable **Figgy**, then reload the Figma tab. |
| Teammates still see "Missing fonts" on their laptops | Local loopback fonts are never uploaded to Figma's servers | Any collaborator editing that text layer on another machine still needs the same `.ttf` / `.otf` installed locally unless your team uses Figma Org Shared Fonts. |

## References

- [Figma Help: Local network access in Figma](https://help.figma.com/hc/en-us/articles/34458998159511-Local-network-access-in-Figma)
- [Figma Help: Missing font alert in Figma Design](https://help.figma.com/hc/en-us/articles/360039956994-Missing-font-alert-in-Figma-Design)
- [Apple Support: Control access to local network on iPad](https://support.apple.com/en-us/102229)
- [Figgy step-by-step local fonts walkthrough](https://figgy.cc/guides/figma-local-fonts-on-ipad/)

Back to [README](../README.md).
