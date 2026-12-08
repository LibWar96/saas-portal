# Theme

The single source of truth for the SaaS Portal MUI theme (`createTheme`). Components use these tokens only, never hard-coded colours or sizes.

- UI library: MUI Material UI v9 (MIT). Only MIT-licensed packages and templates are used.
- Decided: 2026-12-08. Change this file through a PR before changing the theme in code.

## Colour palette

Contrast ratios are WCAG 2.x contrast against the background named in the table. AA requires 4.5:1 for normal text and 3:1 for large text and UI components.

### Light mode

| Token | Hex | On `#F5F7FA` | On `#FFFFFF` | Text on it |
|---|---|---|---|---|
| `primary.main` (indigo) | `#3F51B5` | 6.40 | 6.87 | white 6.87 |
| `secondary.main` (teal) | `#00796B` | 4.96 | 5.32 | white 5.32 |
| `success.main` | `#2E7D32` | 4.78 | 5.13 | white 5.13 |
| `warning.main` | `#A15C00` | 4.84 | 5.19 | white 5.19 |
| `error.main` | `#D32F2F` | 4.64 | 4.98 | white 4.98 |
| `info.main` | `#0270B0` | 4.96 | 5.32 | white 5.32 |
| `text.primary` | `#1A1F36` | 15.13 | 16.24 | |
| `text.secondary` | `#5A6478` | 5.54 | 5.95 | |
| `background.default` | `#F5F7FA` | | | |
| `background.paper` | `#FFFFFF` | | | |

Changes from the starting proposal: MUI's default `warning.main` (`#ED6C02`, 2.90:1) and `info.main` (`#0288D1`, 3.59:1) fail AA as text on the light background, so they are replaced by the darker `#A15C00` and `#0270B0`.

### Dark mode

| Token | Hex | On `#121212` | On `#1E1E1E` | Text on it |
|---|---|---|---|---|
| `primary.main` | `#9FA8DA` | 8.11 | 7.21 | black 9.09 |
| `secondary.main` | `#4DB6AC` | 7.67 | 6.83 | black 8.60 |
| `success.main` | `#66BB6A` | 7.92 | 7.05 | black 8.88 |
| `warning.main` | `#FFA726` | 9.64 | 8.58 | black 10.81 |
| `error.main` | `#F44336` | 5.09 | 4.53 | black 5.70 |
| `info.main` | `#29B6F6` | 8.13 | 7.24 | black 9.12 |
| `text.primary` | `#E6E8EF` | 15.30 | 13.62 | |
| `text.secondary` | `#A9B0C2` | 8.63 | 7.68 | |
| `background.default` | `#121212` | | | |
| `background.paper` | `#1E1E1E` | | | |

## Typography

- Font: Inter (variable, self-hosted through Fontsource), fallback `"Roboto", "Helvetica", "Arial", sans-serif`.
- Base size 16 px (`htmlFontSize: 16`, `fontSize: 14` for body2 as in MUI defaults).
- Headings use weight 600, body text 400, buttons 500 with `textTransform: "none"`.

## Shape and spacing

- Spacing unit: 8 px (`spacing: 8`). Use `theme.spacing(n)`, never raw pixel values.
- Border radius: 8 px (`shape.borderRadius: 8`).

## Light and dark mode

- Both colour schemes are defined in one theme with `colorSchemes: { light, dark }` and CSS variables.
- The default follows the operating system setting; the user can override it with a toggle that is remembered.

## Accessibility rules

- Text contrast at least 4.5:1, large text and UI components at least 3:1 (all tokens above pass).
- Status is never shown by colour alone: always an icon and a text label (for example a "Paid" chip with a check icon).
- Focus is always visible: keep MUI's focus ring and do not remove `outline` in overrides.
- Every form field has a visible label; errors are shown as helper text next to the field.
- Checked with Lighthouse and Playwright (axe) in CI once the frontend exists.

## Component overrides

- `MuiButton`: `disableElevation: true`, `textTransform: "none"`.
- `MuiTextField`: `variant: "outlined"`, `fullWidth: true`.
- `MuiCard` / `MuiPaper`: elevation 0 with a 1 px divider border in both modes.
