# Audit: Destructive Buttons

## Ticket changes

This change adds a destructive action intent for irreversible or high-risk actions. `.button-destructive` modifies an explicit filled primary, tonal, elevated, outlined, text, neutral text, or icon shape. Shape controls the button's emphasis and structure; destructive controls intent and color. Destructive action colors are semantic and theme-aware, with explicit filled and container interaction roles across the default and earth appearances.

- Ticket: Not provided.
- Pull request: [#26](https://github.com/robanderson513/design-system/pull/26).

### Files changed

- `tokens/semantic/colors.json`, `dist/tokens.css`, and `dist/index.js`: add exported destructive action colors for all themes and appearances.
- `dist/common.css`: adds `.button-destructive` with shared button structure, accessible focus and disabled behavior, and composable filled, tonal, elevated, outlined, text, neutral text, and icon states.
- Elevated destructive retains the elevated shape's subtle border and shadow; the destructive border is reserved for outlined destructive.
- `docs/components/buttons/README.md` and `docs/components/buttons/preview.html`: document when to use destructive actions and preview the variant in every appearance.
- `README.md`: includes the shipped destructive variant in the package overview.
- `tests/theme.test.js`: verifies token resolution, interaction-state mappings, and WCAG AA text contrast.
- `audits/destructive-buttons.md`: records the implementation and validation notes.

## Validation

- `node --test tests/theme.test.js` passed (15 tests), including composable shape coverage and WCAG AA contrast for destructive filled, hover, pressed, and container states.
- Parsed `tokens/semantic/colors.json` and loaded `dist/index.js`; the CommonJS destructive exports resolve for the default and earth themes.
- Confirmed the button preview places each destructive example beside its corresponding filled primary, tonal, elevated, outlined, text, neutral text, or icon shape in all four theme and palette combinations.
- `git diff --check` passed.

## Package version impact

Verified impact: **minor**. This adds a new public CSS modifier and semantic token group without changing existing behavior or compatibility. The package version was updated from `1.2.0` to `1.3.0`.
