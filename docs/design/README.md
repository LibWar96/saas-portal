# Design

- `theme.md`: colour palette, typography, spacing and component overrides for the shared MUI theme (`createTheme`). Every colour is checked for WCAG AA contrast (4.5:1 for text).
- `wireframes/`: low-fidelity wireframes (SVG). Figma exports can be added here later.

Components use theme tokens only, never hard-coded colours or sizes.
