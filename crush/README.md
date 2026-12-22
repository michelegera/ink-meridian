# Ink Meridian · crush

Colour theme for [Crush](https://crush.charm.land), built on the Ink Meridian palette.

## Install

```bash
mkdir -p ~/.config/crush/themes
cp crush/ink-meridian.json ~/.config/crush/themes/
```

Then select it in `~/.config/crush/crush.json`:

```json
{
  "$schema": "https://charm.land/crush.json",
  "options": {
    "tui": {
      "active_theme": "ink-meridian"
    }
  }
}
```

Merge the `options.tui.active_theme` key into an existing config rather than
replacing it. On macOS, Crush may keep your active config in
`~/.local/share/crush/crush.json` instead — edit whichever file already holds
your `options` (the Themes dialog writes to that one). You can also switch at
runtime: open the command palette with `Ctrl+P`, choose **Themes**, and pick
`ink-meridian`.

## Verify

Run `crush`, open the command palette (`Ctrl+P`) and choose **Themes** —
`ink-meridian` should be listed, and the preview should show the navy
background with the periwinkle accent.

## Palette

| Role | Hex |
| --- | --- |
| Background | `#101623` |
| Foreground | `#CCD6EA` |
| Primary | `#83A8F2` |
| Secondary | `#BDA3EC` |
| Accent | `#87CEE2` |
| Success | `#9DD4A7` |
| Warning | `#E9C78C` |
| Error | `#EC8B97` |
| Info | `#87CEE2` |
| Diff added | `#9DD4A7` on `#283B3B` |
| Diff removed | `#EC8B97` on `#3D2937` |

## Notes

- Crush themes are a single flat palette — there is no light/dark pair, so
  this port ships the dark scheme only.
- All 56 palette tokens are set explicitly; `base` is `charmtone-panther`
  only so any future tokens inherit from a known theme.
- Crush asks for four foreground steps and four background steps. The two
  intermediate neutrals (`fg_more_subtle` `#7C8AA6`, `bg_most_visible`
  `#3A4864`) are taken from the opencode port's neutral ramp; every other
  value is a base palette colour or one of the six derived tints.
- Diff gutters share the code-area tints (`#283B3B`, `#3D2937`) so no new
  derived values are introduced.
- The ANSI 16-color block matches the terminal palette in the root README,
  so shell output inside Crush reads the same as in Ghostty.