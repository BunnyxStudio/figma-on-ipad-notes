# Local Fonts in Figma on iPadOS

Opening a team Figma file in Safari on iPad often triggers a "Missing fonts" warning as soon as you select a text layer, even if those fonts are already installed in iPadOS settings.

## Why system font profiles do not work

On macOS and Windows, `figma.com` reads local fonts through a background process (Figma Font Helper) that listens on `127.0.0.1`. The browser editor does not read arbitrary system fonts directly for privacy and sandboxing reasons.

On iPadOS:

- Apple allows installing fonts via configuration profiles (`Settings > General > Fonts`), which exposes them to native apps through CoreText.
- Safari and third-party WebKit browsers cannot query CoreText font lists on behalf of a web page in the format `figma.com` expects.
- Mobile browsers on iPadOS cannot install or run desktop helper executables.

As a result, `figma.com` only sees Google Fonts and organization-uploaded fonts unless a local font service responds on the expected local interface.

## How local fonts work in practice

### Option 1: Upload fonts to your Figma organization

If you are on a Figma Organization or Enterprise plan, an admin can upload `.ttf` or `.otf` files directly to the workspace. Once uploaded, those fonts render across all browsers, including Safari on iPad.

### Option 2: On-device local font service

In Figgy, an on-device service answers Figma's local font helper checks from files imported through the iPadOS Files app (custom imports require Figgy Pro; open-source fonts are bundled for free):

1. Import single `.ttf` or `.otf` files from the Files app into Figgy's Fonts panel.
2. Open an editable Figma Design file.
3. In Figma, open the top-left Figma menu -> `Preferences` -> `Permissions and helpers` -> `Local network access`.
4. Tap `Connect` and allow the iPadOS `Local Network` permission prompt if shown.
5. Reload the file and search by the font family name shown in Figgy's installed list.

## Common edge cases

- **ZIP archives**: iPadOS Files lets you select `.zip` downloads, so archives must be extracted to `.ttf` or `.otf` files before importing.
- **Font collections (`.ttc` / `.otc`)**: Figma's local font picker expects individual `.ttf` or `.otf` font files rather than packed collection files.
- **Missing weights (Bold / Italic)**: each weight is typically a separate font file. Importing only `Regular` leaves `Bold` or `Medium` unavailable in Typography.
- **Family name vs file name**: Figma searches by the internal OpenType `name` table family string rather than the filename on disk (for example, a file named `PingFangTest.otf` may appear under its internal English family name).
- **Declined Local Network permission**: if the iPadOS permission prompt was denied on first run, `figma.com` cannot reach the loopback service until toggled back on in `Settings > Privacy & Security > Local Network`.
- **Collaborators on other devices**: imported fonts stay local to the iPad and are never uploaded to Figma or external servers; teammates still need the same font installed on their own machines.

## References

- [Figma Help: Local network access in Figma](https://help.figma.com/hc/en-us/articles/34458998159511-Local-network-access-in-Figma)
- [Figma Help: Missing font alert in Figma Design](https://help.figma.com/hc/en-us/articles/360039956994-Missing-font-alert-in-Figma-Design)
- [Apple Support: Control access to local network on iPad](https://support.apple.com/en-us/102229)
- [Figgy step-by-step font guide](https://figgy.cc/guides/figma-local-fonts-on-ipad/)
