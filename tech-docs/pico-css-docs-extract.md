# Pico.css Class-less Documentation Extract

This document contains a selection of code snippets and documentation for the
class-less version of Pico.css.

## Getting Started

### HTML Template with Pico.css Class-less Version

Source: https://github.com/yohn/picocss/blob/main/README.md

This snippet provides a complete HTML template demonstrating the usage of the
class-less Pico.css version. It shows how semantic HTML elements are
automatically styled, simplifying markup for quick projects.

```HTML
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="color-scheme" content="light dark" />
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/@yohns/picocss@2.2.10/css/pico.classless.min.css"
    />
    <title>Hello, world!</title>
  </head>
  <body>
    <main>
      <h1>Hello, world!</h1>
    </main>
  </body>
</html>
```

### Link Pico.css Class-less Version (Fluid)

Source: https://github.com/yohn/picocss/blob/main/README.md

This snippet demonstrates how to link the fluid class-less version of Pico.css
from a CDN. This variant provides a full-width, fluid container for the main
content area, ideal for different layout needs.

```HTML
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/@yohns/picocss@2.2.10/css/pico.fluid.classless.min.css"
/>
```

### Link Pico.css Class-less Version (Centered)

Source: https://github.com/yohn/picocss/blob/main/README.md

This snippet shows how to link the class-less version of Pico.css from a CDN to
achieve a centered viewport. This version automatically styles semantic HTML
elements without requiring additional classes.

```HTML
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/@yohns/picocss@2.2.10/css/pico.classless.min.css"
/>
```

## Forms

### Classless HTML Structure for Forms and Dropdowns

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

Pico.css leverages semantic HTML elements like `<label>`, `<legend>`,
`<fieldset role="group">`, and `<details class="dropdown">` to achieve a
classless design for common UI components.

```HTML
<label>Label Text</label>
<fieldset role="group">
  <legend>Legend Text</legend>
  <!-- form elements -->
</fieldset>
<details class="dropdown">
  <!-- dropdown content -->
</details>
```

### Form Grouping HTML Selectors

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

Pico.css uses specific HTML element combinations and the `role="group"`
attribute for structuring form inputs, enabling logical grouping of related
fields.

```HTML
form > [role=group]
form > [role=group] > select
form > [role=group] > label + input + select
```

### Form Validation Attributes

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

Pico.css supports `:user-valid` and `:user-invalid` pseudo-classes for styling
form elements based on their validation state. Form validation can be disabled
by adding the `novalidate` attribute to the `<form>` tag.

```HTML
<form novalidate>
  <!-- form elements -->
</form>
```

### HTML for PicoCSS Floating Labels

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

This snippet illustrates how to implement floating labels in PicoCSS for input,
select, and textarea elements. It requires a `role="form"` on a section, a
`placeholder` attribute on the input/textarea, and a matching value in the
associated label tag.

```HTML
<section role="form">
	<input type="email" id="fl-email-ele" placeholder="Email" aria-required="true"
		aria-labelledby="fl-email">
	<label for="fl-email-ele" id="fl-email">Email</label>
</section>
<section role="form">
	<select id="fl-topic-ele" required aria-required="true" aria-labelledby="fl-topic">
		<option selected disabled value="">Topic</option>
		<option>General</option>
		<option>Support</option>
		<option>Feedback</option>
	</select>
	<label for="fl-topic-ele" id="fl-topic">Topic</label>
</section>
<section role="form">
	<textarea id="fl-message-ele" placeholder="Message" aria-required="true"
		aria-labelledby="fl-message"></textarea>
	<label for="fl-message-ele" id="fl-message">Message</label>
</section>
```

## Components

### HTML Example for Deprecated PicoCSS Tabs

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

This HTML snippet demonstrates the deprecated tab component structure in
PicoCSS, utilizing <details> and <summary> tags within a <section role="region">
element to create tab-like functionality without JavaScript. It includes
examples of text content, a table, and a form within different tabs.

```HTML
<section role="region">
	<details name="lets-go" open>
		<summary>Tab 1</summary>
		<div>
			<p>Content for Tab 1</p>
			<p>Content for Tab 1</p>
		</div>
	</details>
	<details name="lets-go">
		<summary>Tab 2</summary>
		<div>
			<p>Just a random table</p>
			<table>
				<tr>
					<td>row 1 col 1</td>
					<td>row 1 col 2</td>
					<td>row 1 col 3</td>
				</tr>
				<tr>
					<td>row 2 col 1</td>
					<td>row 2 col 2</td>
					<td>row 2 col 3</td>
				</tr>
				<tr>
					<td>row 3 col 1</td>
					<td>row 3 col 2</td>
					<td>row 3 col 3</td>
				</tr>
			</table>
		</div>
	</details>
	<details name="lets-go">
		<summary>Tab 3</summary>
		<div>
			<form action="javascript:void(0);">
				<section role="form">
					<input type="text" id="name" name="name" placeholder="Name:" required>
					<label for="name">Name:</label>
				</section>
				<section role="form">
					<input type="email" id="email" name="email" placeholder="Email:" required>
					<label for="email">Email:</label>
				</section>
				<input type="submit" value="Submit">
			</form>
		</div>
	</details>
	<details name="lets-go">
		<summary>Tab 4</summary>
		<div>
			<p>Content for Tab 4</p>
		</div>
	</details>
	<details name="lets-go">
		<summary>Tab 5</summary>
		<div>
			<p>Content for Tab 5</p>
		</div>
	</details>
</section>
```

### PicoCSS HTML Modal with Form Example

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

This HTML snippet demonstrates how to create a modal dialog using PicoCSS that
includes a form for user input (Name, Password). It features a header with a
close button, input fields within `section` elements, and a footer with action
buttons (Cancel, Confirm). The `onclick` events are set to `toggleModal(event)`
for modal control.

**Note:** This example uses some classes for buttons (`.secondary`, `.grid`). In
a purely class-less setup, you might need to style these buttons differently or
accept the default button styles.

```HTML
<dialog id="modal-form-example">
	<article>
		<form action="javascript:void(0);" method="POST">
			<header>
				<button aria-label="Close" rel="prev" data-target="modal-form-example" onclick="toggleModal(event)"></button>
				<h3>Modal with a Form!</h3>
			</header>
			<section role="form">
				<input autofocus type="text" name="mf-name" id="mf-name" placeholder="Name">
				<label for="mf-name">Name</label>
			</section>
			<section role="form">
				<input type="password" name="mf-pass" id="mf-pass" placeholder="Password">
				<label for="mf-pass">Password</label>
			</section>
			<footer>
				<div class="grid">
					<button role="button" class="secondary" data-target="modal-form-example" onclick="toggleModal(event)">&cross; Cancel</button>
					<div></div>
					<button data-target="modal-form-example" onclick="toggleModal(event)">&check; Confirm</button>
				</div>
			</footer>
		</form>
	</article>
</dialog>
```

## Navigation

### HTML for PicoCSS Hamburger Menu

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

This snippet provides the HTML structure for a responsive hamburger menu using
PicoCSS, including custom icon replacement and list roles for accessibility. It
demonstrates how to create a collapsible navigation with a checkbox and label
for toggling.

**Note:** This example uses `data-position` and `data-breakpoint` attributes
which are part of Pico's JavaScript helpers.

```HTML
<nav role="navigation" data-position="end" data-breakpoint="lg">
	<ul>
		<li><a href="https://github.com/Yohn/PicoCSS" target="_blank">Yohns Fork</a></li>
	</ul>
	<ul>
		<li><strong>Like Us on GitHub!</strong></li>
	</ul>
	<input type="checkbox" id="menu-btn2">
	<label for="menu-btn2" style="font-size: calc(var(--pico-font-size) * 1.3);" aria-label="Menu"
		aria-controls="nav-example2">
		&equiv;
	</label>
	<ol id="nav-example2" role="list">
		<li role="listitem"><a href="#">Home</a></li>
		<li role="listitem"><a href="#">About</a></li>
		<li role="listitem"><a href="#">Services</a></li>
		<li role="listitem"><a href="#">Login</a></li>
		<li role-="listitem"><a href="#">Sign Up</a></li>
	</ol>
</nav>
```

### HTML for Hamburger Menu Toggle Icon

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

This HTML snippet provides the structure for a checkbox and label that act as
the toggle icon for the hamburger menu. The checkbox and label IDs must match
for correct functionality.

```HTML
<input type="checkbox" id="YOUR-ID" />   <label for="YOUR-ID" style="font-size: calc(var(--pico-font-size) * 1.5);">&#x2261;</label>
```

## Customization

### Implement HTML for Pico CSS Color Mode Switch

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

This HTML snippet provides the necessary structure for a classless color mode
toggle switch. It requires the `SwitchColorMode.js` script and relies on
specific `name` and `role` attributes for functionality. The `data-theme`
attribute on the `<html>` tag can set the default mode.

```HTML
<label>
	<input name="color-mode-toggle" role="switch" type="checkbox" value="1" aria-label="Toggle Light or Dark Mode">
</label>
```

### Timeline Custom CSS Variables

Source: https://github.com/yohn/picocss/blob/main/docs/index.html

Pico.css allows customization of the timeline component's appearance using CSS
custom properties for line color, dot background, dot border, and arrow color.

```CSS
--pico-timeline-line-color: var(--pico-primary-background);
--pico-timeline-dot-background-color: var(--pico-primary-inverse);
--pico-timeline-dot-border-color: var(--pico-primary-background);
--pico-timeline-arrow-color: var(--pico-card-sectioning-background-color);
```
