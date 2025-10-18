# Guidelines for Using Open Props with Pico.css (for LLM Agents)

This document provides instructions on how to effectively use Open Props in
conjunction with the class-less version of Pico.css in this project.

## Core Principles

1.  **Pico.css is the Foundation:**
    - Always start with semantic HTML (`<article>`, `<nav>`, `<button>`, etc.).
    - Rely on Pico.css for the default styling of typography, spacing, forms,
      and basic components.
    - **Do not** use Pico.css's class-based features (like `.grid` or
      `.container`). We are using the `class-less` version.

2.  **Open Props is for Customization and Enhancement:**
    - Use Open Props CSS variables for any styling that deviates from the
      Pico.css defaults.
    - This includes custom colors, sizes, fonts, shadows, borders, and
      animations.
    - The goal is to create a consistent and custom look and feel on top of the
      Pico.css base.

3.  **No "Magic Numbers" or Hard-coded Values:**
    - Always use an Open Props variable instead of a raw CSS value.
    - **Good:** `color: var(--op-color-red-5);`
    - **Bad:** `color: #ef4444;`
    - **Good:** `font-size: var(--op-font-size-3);`
    - **Bad:** `font-size: 1.25rem;`

## Workflow for an LLM Agent

When you need to create or style a UI element, follow these steps:

1.  **Start with Semantic HTML:** Write the HTML structure using the most
    appropriate tags. For example, use `<dialog>` for a modal, `<details>` for
    an accordion, and `<form>` for a form.

2.  **Let Pico.css Apply Base Styles:** Once you have the semantic HTML,
    Pico.css will automatically apply its default styles.

3.  **Apply Open Props for Customization:** If the design requires specific
    styling, use Open Props variables. You can apply them in two ways:
    - **Inline Styles:** For one-off customizations, use the `style` attribute
      directly on the HTML element.
      ```html
      <button
        style="background-color: var(--op-color-indigo-5); color: var(--op-color-white);"
      >
        Custom Button
      </button>
      ```
    - **CSS Stylesheets:** For reusable components or more complex styling,
      create a CSS rule and use Open Props variables within it.
      ```css
      .custom-card {
        background-color: var(--op-surface-1);
        border-radius: var(--op-radius-3);
        box-shadow: var(--op-shadow-3);
        padding: var(--op-size-fluid-3);
      }
      ```

## Key Open Props Categories to Use

Here are the most important Open Props variables to use, categorized by
function.

### Colors

- **Usage:** `var(--op-color-...)` or `var(--op-color-...-hsl)`
- **Examples:**
  - `--op-color-indigo-5`: A specific shade of indigo.
  - `--op-color-gray-9-hsl`: The HSL value for a dark gray, which can be used
    with an alpha channel (e.g., `hsl(var(--op-color-gray-9-hsl) / 0.5)`).

### Typography

- **Usage:** `var(--op-font-...)`
- **Examples:**
  - `--op-font-size-3`: A specific font size.
  - `--op-font-weight-7`: A specific font weight.
  - `--op-font-family-mono`: The monospace font family.

### Sizing and Spacing

- **Usage:** `var(--op-size-...)` or `var(--op-space-...)`
- **Examples:**
  - `--op-size-fluid-3`: A fluid size that adapts to the viewport.
  - `--op-space-m`: A medium spacing value.
  - Use these for `padding`, `margin`, `gap`, `width`, `height`, etc.

### Borders

- **Usage:** `var(--op-border-...)`
- **Examples:**
  - `--op-border-size-1`: A specific border width.
  - `--op-radius-3`: A specific border radius.
  - `--op-radius-round`: A perfectly round border radius.

### Shadows

- **Usage:** `var(--op-shadow-...)`
- **Examples:**
  - `--op-shadow-3`: A pre-defined box shadow.

### Animations

- **Usage:** `var(--op-animation-...)` and `var(--op-ease-...)`
- **Examples:**
  - `--op-animation-fade-in`: A fade-in animation.
  - `--op-animation-slide-in-up`: A slide-in-from-bottom animation.
  - `--op-ease-elastic-in-out-4`: An elastic easing function.

  ```css
  .my-animated-element {
    animation: var(--op-animation-fade-in) 500ms var(--op-ease-1);
  }
  ```

## Examples in Practice

### Example 1: A Custom-Styled Button

Pico.css provides a default style for `<button>`. If you need a custom-styled
button, use Open Props.

```html
<!-- Default Pico.css button -->
<button>Default Button</button>

<!-- Custom button using Open Props -->
<button
  style="
  background-color: var(--op-color-grape-7);
  color: var(--op-color-white);
  border-radius: var(--op-radius-round);
  padding: var(--op-space-s) var(--op-space-l);
"
>
  Custom Grape Button
</button>
```

### Example 2: A Custom Card Component

Pico.css has an `<article>` element for cards. Here's how you can create a
custom card with more distinct styling using Open Props.

**HTML:**

```html
<article class="custom-card">
  <h3>Custom Card Title</h3>
  <p>
    This card uses Open Props for its background, border, shadow, and padding.
  </p>
</article>
```

**CSS:**

```css
.custom-card {
  background-color: var(--op-surface-2);
  border: var(--op-border-size-1) solid var(--op-color-gray-3);
  border-radius: var(--op-radius-3);
  box-shadow: var(--op-shadow-4);
  padding: var(--op-size-fluid-4);
}
```

By following these guidelines, you will ensure that the project's UI is
consistent, customizable, and leverages the strengths of both Pico.css and Open
Props.
