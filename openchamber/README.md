# Ink Meridian · OpenChamber

Colour theme for [OpenChamber](https://openchamber.dev/), built on the Ink
Meridian palette. Ships a dark and a light variant, like the Zed and opencode
ports.

## Install

```bash
mkdir -p ~/.config/openchamber/themes
cp openchamber/ink-meridian-dark.json  ~/.config/openchamber/themes/
cp openchamber/ink-meridian-light.json ~/.config/openchamber/themes/
```

The `themes` folder belongs to the machine running the OpenChamber server. If
you connect to a remote server, copy the files there instead.

Then select it: open **Settings → Appearance** and pick **Ink Meridian** in the
dark and/or light theme dropdown. OpenChamber picks up new files within a
couple of seconds — no restart needed — and edits to the files apply live in
every open window.

## Verify

Open a chat with Markdown and a code block, a diff, and the settings dialog.
Keywords should read periwinkle-purple, strings green, numbers amber, and the
composer's send button periwinkle (`#83A8F2` dark, `#6F96E8` light). If the
theme does not appear, check the browser console for a validation warning and
re-read the folder with **Reload themes**.

## Palette

Dark variant:

| Role | Hex |
| --- | --- |
| Background | `#101623` |
| Foreground | `#CCD6EA` |
| Accent | `#83A8F2` |
| Success | `#9DD4A7` |
| Warning | `#E9C78C` |
| Error | `#EC8B97` |
| Info | `#87CEE2` |
| Diff added | `#9DD4A7` on `#283B3B` |
| Diff removed | `#EC8B97` on `#3D2937` |

Light variant:

| Role | Hex |
| --- | --- |
| Background | `#E6ECF7` |
| Foreground | `#101623` |
| Accent | `#6F96E8` |
| Success | `#7CBF8E` |
| Warning | `#D9B06E` |
| Error | `#DE6E7C` |
| Info | `#6F96E8` |

## Notes

- Syntax roles follow the Zed port: keywords magenta, functions blue (dark) or
  periwinkle (light), types and operators cyan, strings green, numbers and
  constants yellow, comments dim navy.
- Diff and status backgrounds use the repository's derived tints in the dark
  variant (`#283B3B`, `#3D2937`, `#25324E`, `#3C3834`, `#233949`) and palette
  colours at low alpha in the light variant, matching the Zed light port.
- The dark sidebar shares the chat canvas (`#101623`); panels are separated by
  the hairline edge in surface highlight (`#26365A`).
- Every value is taken verbatim from the source palette, optionally with an
  alpha suffix; no new colours are introduced.
