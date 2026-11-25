Various bowl trail line and name label options can be chosen from.

These can be set via the Settings > Interface menu, underneath 'Trail rating style', as shown below:

<img width="651" height="598" alt="image" src="https://github.com/user-attachments/assets/2191df40-f75d-4732-941f-e9049e2c4858" />

Alternatively, edit `skieogame\mods\ResortMapBowlTweaks\ResortMapBowlTweaks.ini` with your desired values and restart the game. The shipped defaults are 'lines = dashed' and 'trail_name_text = default'.

| Option | Values | Default | Effect |
| --- | --- | --- | --- |
| `lines` | `dashed`, `solid`, `hidden` | `dashed` | Bowl-centreline stroke mode. |
| `dash_length` | 3–30 | `7` | Ink-segment length in dashed mode. |
| `gap_length` | 4–60 | `15` | Gap length in dashed mode. |
| `trail_name_text` | `default`, `inverted`, `box` | `default` | Bowl name-label style. |
| `light_color` | `#RRGGBB` | `#EFE7D4` | Light label colour. |
| `dark_color` | `#RRGGBB` | `#26262B` | Dark label colour. |
| `id_label_style` | `true`, `false` | `true` | Native index/widget matching when true; exact name matching when false. |
| `debug` | `true`, `false` | `false` | Enable diagnostic logging. |

The text styles are:

- **default:** dark letters with a light glyph outline.
- **inverted:** light letters with a dark glyph outline.
- **box:** dark letters on a light rectangular plate, edged in dark colour.

Colours are sRGB hex values. In 'hidden' line mode, bowl strokes are suppressed after the game has used their geometry to place the labels.

**Previews**

![Solid lines with inverted style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/solid_inverted.png)
Solid lines with inverted style name labels

***

![Hidden lines with inverted style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/hidden_inverted.png)
Hidden lines with inverted style name labels

***

![Dashed lines at 7-15 spacing with inverted style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/dashed_7_15_inverted.png)
Dashed lines at 7-15 spacing with inverted style name labels

***

![Solid lines with default style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/solid_default.png)
Solid lines with default style name labels

***

![Hidden lines with default style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/hidden_default.png)
Hidden lines with default style name labels

***

![Dashed lines at 30-30 spacing with default style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/dashed_30_30_default.png)
Dashed lines at 30-30 spacing with default style name labels

***

![Solid lines with box style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/solid_box.png)
Solid lines with box style name labels

***

![Hidden lines with box style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/hidden_box.png)
Hidden lines with box style name labels

***

![Dashed lines at 30-5 spacing with box style name labels](https://raw.githubusercontent.com/Poodmund/ResortMapBowlTweaks/refs/heads/main/media/dashed_30_5_box.png)
Dashed lines at 30-5 spacing with box style name labels