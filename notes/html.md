# HTML notes

HTML describes the structure and meaning of a web page. Prefer semantic elements over generic containers so that browsers, assistive technology, and other developers can understand the content.

## Document structure

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Page title</title>
    <meta name="description" content="A short summary of this page.">
    <link rel="stylesheet" href="/styles.css">
    <script type="module" src="/app.js"></script>
  </head>
  <body>
    <header>
      <a href="/">Site name</a>
      <nav aria-label="Main navigation">
        <a href="/about">About</a>
      </nav>
    </header>
    <main>
      <h1>Page heading</h1>
      <p>Page content.</p>
    </main>
    <footer>Copyright information</footer>
  </body>
</html>
```

Use one clear `<h1>` for the page's main topic, then nest headings by content hierarchy (`<h2>`, `<h3>`, and so on), not by desired font size.

## Semantic elements

- `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, and `<footer>` describe page regions and content.
- `<button>` performs an action; `<a href="…">` navigates.
- `<ul>`/`<ol>` with `<li>` represent lists. Use `<figure>` and `<figcaption>` for self-contained media and its caption.
- Use `<div>` and `<span>` only when no more meaningful element fits.
- A `<section>` should usually have a heading. Use `<article>` for content that can stand on its own.

## Links, images, and media

```html
<a href="/guides">Read the guides</a>
<img src="/images/diagram.png" alt="Diagram showing the request lifecycle">
<img src="/images/divider.png" alt="">
```

- Link text should make sense out of context; avoid “click here”.
- Give informative images a concise text alternative. Use `alt=""` for decorative images so they are ignored by screen readers.
- Set image `width` and `height` when known to reserve layout space.
- Use `<a target="_blank" rel="noopener">` when opening a new tab; tell users when a link opens a new tab.

## Accessible forms

```html
<form action="/subscribe" method="post">
  <label for="email">Email address</label>
  <input id="email" name="email" type="email" autocomplete="email" required>
  <button type="submit">Subscribe</button>
</form>
```

- Associate each control with a visible `<label>`; placeholders are not labels.
- Give controls a `name` so their values are included in form submission.
- Use suitable input types (`email`, `url`, `number`, etc.) and native validation where appropriate.
- Group related controls with `<fieldset>` and `<legend>`. Explain errors in text and associate instructions with their inputs.
- Buttons inside a form submit by default. Set `type="button"` for buttons that should not submit.

## Tables and disclosure

- Use `<table>` for tabular data, not for layout. Add `<caption>` and header cells (`<th scope="col">` or `scope="row"`) where useful.
- Use `<details><summary>More information</summary>…</details>` for a native disclosure control.

## Quick checklist

- Set the document language with `lang` and provide a descriptive `<title>`.
- Use semantic structure and a logical heading hierarchy.
- Ensure every interactive control works with a keyboard and has an accessible name.
- Check that links describe their destination and images have appropriate alternatives.
- Validate the markup and test at different viewport sizes.
