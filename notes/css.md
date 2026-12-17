# CSS notes

CSS controls how HTML is presented. Keep styles understandable by using clear class names, consistent design tokens, and layouts that adapt to their content.

## Adding styles and selecting elements

```html
<link rel="stylesheet" href="/styles.css">
```

```css
:root {
  --color-text: #202124;
  --color-accent: #175cd3;
  --space: 1rem;
}

.card {
  color: var(--color-text);
  padding: var(--space);
}

.card a:hover,
.card a:focus-visible {
  color: var(--color-accent);
}
```

- Prefer classes for reusable styling. Avoid styling by element position or overly specific selectors.
- A selector's specificity, source order, and importance affect which declaration wins. Prefer resolving conflicts by simplifying selectors rather than adding `!important`.
- Use `:focus-visible` to make keyboard focus apparent. Do not remove the browser's focus outline without providing a clear replacement.

## Cascade and box model

The cascade chooses the winning declaration based on origin, importance, specificity, and source order. In the default box model, `width` applies to the content box; padding and borders add to the rendered size.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

The border-box model makes declared dimensions include padding and border. Margin sits outside the box; padding sits inside it.

## Layout

Use Flexbox for a row or column of items and Grid for two-dimensional layouts:

```css
.toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1rem;
}
```

- `gap` is generally easier to maintain than adding margins between every child.
- Avoid fixed heights for content containers; text size, localization, and user settings can change content dimensions.
- Use `position: fixed` or `absolute` only when the design needs an element removed from normal flow.

## Responsive design

Start with a layout that works on narrow screens, then add breakpoints when the content needs them:

```css
.page {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}

@media (min-width: 48rem) {
  .content {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 2rem;
  }
}
```

- Use flexible units such as `%`, `rem`, `fr`, `min()`, and `max()` where appropriate.
- Avoid targeting particular devices; choose breakpoints based on where the content stops fitting well.
- Test zoom, long text, and narrow viewports—not only a single desktop and mobile size.

## Typography, color, and motion

```css
body {
  font-family: system-ui, sans-serif;
  line-height: 1.5;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

- Use readable line lengths and sufficient contrast between text and its background.
- Do not communicate status with color alone; pair colors with text, icons, or other cues.
- Respect reduced-motion preferences when adding animation.

## Quick checklist

- Keep selectors reusable and specificity low.
- Provide visible focus styles and test keyboard navigation.
- Check color contrast, text zoom, and responsive layouts.
- Avoid fixed dimensions that clip content.
- Remove unused rules and verify changes in the browsers you support.
