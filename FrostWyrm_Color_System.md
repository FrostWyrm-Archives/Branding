# FrostWyrm Endeavors - Color System

**Status:** Working reference, 27 December 2026  
**Scope:** Parent brand; project-specific palettes and game/player colors may be established separately.

This document records the five selected core colors and the suggested functional and tonal extensions. The extensions are proposed working values, not a commitment to a final interface or brand standard.

## Visual example

![FrostWyrm color system application and contrast reference](FrostWyrm_Color_System_Preview.png)

The companion [PDF reference](FrostWyrm_Color_System.pdf) includes the full visual palette and example applications.

## 1. Core palette (selected)

| Role | Hex | Intended use |
| --- | --- | --- |
| Text | `#040316` | Primary text and dark foundation. |
| Background | `#FBFBFE` | Default light background. |
| Primary | `#007FFF` | Signature brand blue; main actions and emphasis. |
| Secondary | `#217B9C` | Supporting color; secondary actions and structure. |
| Accent | `#16D0CD` | Highlights and occasional emphasis. |

The monochrome emblem remains the foundational brandmark; the glacial gradient is an expressive variant. Let neutrals carry most of the visual composition, secondary colors support structure, and primary/accent colors draw attention selectively.

```css
:root {
  --text: #040316;
  --background: #fbfbfe;
  --primary: #007fff;
  --secondary: #217b9c;
  --accent: #16d0cd;
}
```

## 2. Functional hues (proposed)

| Family | Hex | Purpose | Suggested text on solid fill |
| --- | --- | --- | --- |
| Success | `#238346` | Completion | White |
| Warning | `#E5A100` | Caution | Text |
| Danger | `#C0394B` | Failure / destructive | White |
| Information | `#007FFF` | Notice / guidance | Text |

Information reuses the brand primary. Semantic colors communicate meaning rather than decorative identity. Use a label, icon, or other cue in addition to color when communicating status.

## 3. Neutral scale (proposed)

A slightly cool neutral ladder anchored by the selected Background and Text values.

| Token | Hex |
| --- | --- |
| Neutral50 | `#FBFBFE` |
| Neutral100 | `#E9EAF2` |
| Neutral200 | `#CDD0DE` |
| Neutral300 | `#A2A7BA` |
| Neutral400 | `#757B91` |
| Neutral500 | `#545A70` |
| Neutral600 | `#353A50` |
| Neutral700 | `#202437` |
| Neutral800 | `#111326` |
| Neutral900 | `#040316` |

## 4. Primary blue tonal scale (proposed)

| Token | Hex |
| --- | --- |
| Primary lightest | `#DCEEFF` |
| Primary light | `#80BFFF` |
| Primary base | `#007FFF` |
| Primary dark | `#005CC0` |
| Primary darkest | `#002F65` |

The primary base is selected. The other shades are provisional; expand secondary, accent, and semantic scales when actual hover, selection, disabled, alert, and other functional states require them.

## 5. Suggested theme mappings (proposed)

| Role | Light | Dark |
| --- | --- | --- |
| Background | `#FBFBFE` | `#040316` |
| Surface | `#FFFFFF` | `#111326` |
| Text | `#040316` | `#FBFBFE` |
| Muted text | `#545A70` | `#A2A7BA` |
| Border | `#CDD0DE` | `#353A50` |
| Primary action | `#007FFF` | `#007FFF` |
| Secondary action | `#217B9C` | `#217B9C` |
| Accent | `#16D0CD` | `#16D0CD` |

These are semantic aliases, not independent brand hues. They distinguish backgrounds, surfaces, text, borders, and actions. In a light theme use the blue-to-black logo; in a dark theme use the blue-to-white logo. For monochrome applications, use the appropriate high-contrast solid mark.

## 6. Contrast reference

WCAG 2.2 AA calls for a minimum 4.5:1 contrast ratio for ordinary text (3:1 for large text). The table uses the WCAG relative-luminance calculation and rounds results to two decimals.

| Foreground / background | Colors | Contrast | AA ordinary text |
| --- | --- | ---: | --- |
| Text / background | `#040316` / `#FBFBFE` | 19.74:1 | Pass |
| Text / primary | `#040316` / `#007FFF` | 5.32:1 | Pass |
| White / primary | `#FFFFFF` / `#007FFF` | 3.83:1 | Fail |
| White / secondary | `#FFFFFF` / `#217B9C` | 4.80:1 | Pass |
| Text / accent | `#040316` / `#16D0CD` | 10.62:1 | Pass |
| Dark blue / background | `#005CC0` / `#FBFBFE` | 6.18:1 | Pass |
| White / success | `#FFFFFF` / `#238346` | 4.77:1 | Pass |
| Text / warning | `#040316` / `#E5A100` | 9.16:1 | Pass |
| White / danger | `#FFFFFF` / `#C0394B` | 5.35:1 | Pass |

- Use dark text on the bright primary blue and turquoise. White is appropriate on the secondary, success, and danger fills; dark text is appropriate on the warning fill.
- Use the proposed darker primary `#005CC0` for ordinary-sized link text on the light background.
- Evaluate new combinations, including hover/focus states and disabled states, before adopting them.
- Avoid conveying information by color alone.

## 7. Further development

- Expand tonal scales only when actual use cases require them.
- Create project-specific accent and categorical palettes separately (e.g., player colors or charts).
- Keep logo color and usage guidelines in the Branding repository.
- Review the chosen values in real interfaces and documentation before promoting proposed values to final.

## References

- [Realtime Colors](https://www.realtimecolors.com/) - live palette preview and export.
- [Radix Colors - Understanding the scale](https://www.radix-ui.com/colors/docs/palette-composition/understanding-the-scale) - a role-based approach to color scale development.
- [W3C WCAG 2.2 - Understanding Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum) - accessibility contrast reference.
