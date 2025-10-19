## Unpoly Documentation Extract - UI Patterns

This document contains a selection of code snippets and documentation for Unpoly
UI patterns.

### Shorthand for Overlay Mode on Link (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Shows a concise way to define the overlay mode by appending it directly to the
`up-layer="new"` attribute value, for example, `new drawer`.

```HTML
<a href="/menu" up-layer="new drawer">
```

### HTML: Initial Expensive Fragment Example

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/partials/defer-example.md>

This snippet shows a typical large HTML fragment, such as a navigation menu,
that can be costly to render during the initial page load. It represents content
that is not immediately visible or required by the user upon page entry.

```HTML
<div id="menu">
  Hundreds of links here
</div>
```

### Make Unpoly Components Keyboard Focusable and Show Focus Rings

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/partials/focus-ring-show-example.md>

This section provides code examples for making interactive components focusable
using the keyboard's `Tab` key by assigning a `tabindex` attribute. It also
includes CSS to display a focus ring specifically for keyboard users, enhancing
accessibility and user experience.

```html
<span class="my-button" tabindex="0"> ... </span>
```

```css
.my-button {
  &:focus-visible:not(.up-focus-hidden),
  &.up-focus-visible {
    outline: 1px solid royalblue;
  }
}
```

### Define Dynamic Unpoly Templates with Variables

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/templates.md>

Create flexible Unpoly templates that can be customized with dynamic content.
This example illustrates a basic HTML template with a placeholder variable,
demonstrating how to design reusable components that can be varied upon cloning.

```HTML
<template id="task-template">
  <div class="task">
    {{taskDescription}}
  </div>
</template>
```

### Display Placeholders During Fragment Loading (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/loading-state.md>

Implement temporary spinners or UI skeletons using the "up-placeholder"
attribute on interactive elements. This provides immediate visual feedback to
users while a fragment is loading, improving perceived performance. See
Placeholders for more examples.

```HTML
<a href="/path" up-target="#target" up-placeholder="Loading…">Show story</a>

<div id="#target">
  Loading…
</div>
```

### Unpoly HTML Link for User Detail Overlay with `up-accept-location`

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/url-patterns.md>

This HTML example demonstrates how to use an `<a>` tag with Unpoly attributes
(`up-accept-location`, `up-layer`, `up-on-accepted`) to open a new overlay. It
shows how to define a URL pattern (`/users/:name`) to accept a specific
location, capture a dynamic segment (like 'foo' from `/users/foo`), and make it
available as a result value (`{ name: 'foo' }`) when the overlay closes.

```HTML
<!-- Closes layer when user visits any URL beginning with "/users/" and captures the suffix as { name } -->
<a href="/users/"
  up-accept-location="/users/:name"
  up-layer="new"
  up-on-accepted="console.log(`Reached user ${value.name}`!)">
  Users
</a>
```

### Mark HTML Fragments for Page View Tracking

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/analytics.md>

This HTML example demonstrates how to mark a significant fragment, such as a
`<main>` element, with a `[track-page-view]` attribute. This attribute signals
to a Unpoly compiler that a page view should be tracked when this element is
rendered or updated.

```HTML
<main track-page-view>
  ...
</main>
```

### HTML: Custom switching effect setup with up-switch and highlight-for

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/switching-form-state.md>

Shows the HTML structure for implementing a custom switching effect, combining
`up-switch` on a select element with a custom `highlight-for` attribute on a
target input field.

```HTML
<select name="role" up-switch=".role-dependent">
  <option value="trainee">Trainee</option>
  <option value="manager">Manager</option>
</select>

<input class="role-dependent" name="department" highlight-for="manager">
```

### Configure Unpoly Auto-Attributes for Complex Defaults

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/attributes-and-options.md>

Some Unpoly attributes accept an 'auto' value, indicating a more complex,
context-dependent default behavior. For example, `[up-cache=auto]` caches GET
requests by default. This behavior can be customized by modifying the
corresponding JavaScript configuration, such as `up.network.config.autoCache`,
allowing fine-grained control over automatic processes.

```HTML
<a href="/path" up-follow up-cache="auto">Click me</a>
```

```JS
let defaultAutoCache = up.network.config.autoCache
up.network.config.autoCache = function(request) {
  return defaultAutoCache(request) && !request.url.endsWith('/edit')
}
```

### HTML: Customize Unpoly Placeholders with Dynamic Templates

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/placeholders.md>

This snippet demonstrates how to use up-placeholder with a template selector and
variables to create dynamic loading content. It shows an example using
text/minimustache for simple variable substitution, allowing placeholder markup
to adapt based on context like size or message.

```html
<a
  href="/path"
  up-target="#target"
  up-placeholder="#loading-template { size: 'xl', text: 'Please wait' }"
>
  Show story
</a>
```

```html
<script id="loading-template" type="text/minumustache">
  <p class="{{ size }}">
    {{ message }}
  </p>
</script>
```

### Open Unpoly Overlay with Custom Dismiss Controls (Button Only)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/closing-overlays.md>

Customize how an Unpoly overlay can be dismissed by using the `up-dismissable`
attribute. This example shows how to enable only the close button, preventing
dismissal by Escape key or clicking outside.

```HTML
<a href="/terms" up-layer="new" up-dismissable="button">Show terms</a>
```

### Await Unpoly overlay acceptance (JavaScript)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/subinteractions.md>

This JavaScript example shows how to open an Unpoly overlay using
`up.layer.ask()` and asynchronously wait for its acceptance value. The function
returns a promise that resolves with the accepted value upon successful
completion of the overlay.

```javascript
let user = await up.layer.ask({ url: "/users/new" });
console.log("New user is " + user);
```

### Unpoly: Focus Main Element with `focus: 'main'` Option

Source: <https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/focus.md>

Use this option to reveal and focus the designated main element of the updated
layer. This helps guide users to the primary content area after an update.

```APIDOC
up.render({
  target: '.page-content',
  focus: 'main'
})
```

### Configure Unpoly Overlay Sizes with HTML and CSS

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/customizing-overlays.md>

This snippet shows how to set predefined sizes for Unpoly overlays using the
`up-size` attribute in HTML links. It also provides an example of how to
customize these sizes further using CSS, overriding the default width for a
medium modal to a specific pixel value.

```html
<a href="/path" up-layer="new" up-size="small">open small modal</a>
<a href="/path" up-layer="new" up-size="medium">open medium modal</a>
<a href="/path" up-layer="new" up-size="large">open large modal</a>
<a href="/path" up-layer="new" up-size="grow">open growing modal</a>
<a href="/path" up-layer="new" up-size="full">open full-width modal</a>
```

```css
up-modal[size="medium"] up-modal-box {
  width: 500px;
}
```

### Observe Unpoly's Current Link Class Application in HTML

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/navigation-bars.md>

Examine how Unpoly automatically applies both the default `.up-current` class
and any custom classes configured via JavaScript (e.g., `.my-current`) to the
currently active navigation link. This HTML snippet demonstrates the resulting
structure, showing how multiple classes can be present on a single `<a>` tag. No
direct input is required for this snippet, it's an output example.

```html
<nav>
  <a href="/foo" class="up-current my-current">Foo</a>
  <a href="/bar">Bar</a>
</nav>
```

### JavaScript: Accepting an Overlay with a Result Value

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/closing-overlays.md>

This example illustrates how to accept an Unpoly overlay and pass a structured
result value back to the opening layer. The object passed to up.layer.accept()
will be available as the value property in the up:layer:accepted event handler
of the parent layer.

```JavaScript
up.layer.accept({ name: 'Anna', email: 'anna@domain.tld' })
```

### Implement Custom Loading Indicator in Unpoly with JavaScript and HTML

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/progress-bar.md>

This example demonstrates how to create a custom loading indicator using
Unpoly's event system, replacing the default progress bar. It involves placing a
custom HTML element and then using a JavaScript compiler to show or hide it
based on `up:network:late` (request taking long) and `up:network:recover`
(request finished) events. This provides full control over the loading UI.

```HTML
<loading-indicator>Please wait!</loading-indicator>
```

```JavaScript
// Disable the default progress bar
up.network.config.progressBar = false

up.compiler('loading-indicator', function(indicator) {
  function show() { up.element.show(indicator) }
  function hide() { up.element.hide(indicator) }

  hide()

  return [
    up.on('up:network:late', show),
    up.on('up:network:recover', hide)
  ]
})
```

### Open Overlay with up.navigate (JavaScript)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Illustrates how to programmatically open a new overlay by passing the
`layer: 'new'` option to the `up.navigate()` function, triggering a navigation
and layer creation.

```JavaScript
up.navigate({ url: '/users/new', layer: 'new' })
```

### Open Overlay with up.layer.ask (JavaScript)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Shows how to use `up.layer.ask()` to open an overlay and await a result. It
returns a promise that resolves with the overlay's acceptance value upon
closure.

```JavaScript
let address = await up.layer.ask({ url: '/address-picker' })
```

### Specify Overlay Mode with up-mode (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Illustrates how to choose a specific overlay mode, such as `drawer`, by using
the `up-mode` attribute alongside `up-layer="new"` on a hyperlink.

```HTML
<a href="/menu" up-layer="new" up-mode="drawer">
```

### Handle Network Issues with Unpoly Events (JavaScript)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/loading-state.md>

Listen for `up:fragment:offline` events to detect and respond to network
problems like disconnects or flaky connections. This allows applications to
provide user-friendly feedback, such as a retry prompt, when network
connectivity is lost. See Handling network issues for more examples.

```JavaScript
up.on('up:fragment:offline', function(event) {
  if (confirm('You are offline. Retry?')) event.retry()
})
```

### HTML: Define a Form with Unpoly Target

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/feedback-classes.md>

This HTML snippet illustrates a form configured with up-target to update a
specific fragment upon submission. When the form is submitted, both the form and
the submit button will receive the .up-active class, and the target element will
get the .up-loading class, indicating an ongoing submission.

```html
<form action="/action" up-target="#target">
  <input type="text" name="email" />
  <button type="submit">Submit</button>
</form>

<div id="target">Initial content</div>
```

### Open Overlay with up.layer.open (JavaScript)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Demonstrates using `up.layer.open()` to explicitly create and open a new
overlay. This function returns a promise that resolves with the new `up.Layer`
instance.

```JavaScript
let layer = await up.layer.open({ url: '/users/new' })
```

### Open Overlay with Template Content (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Shows how to load content for a new popup overlay from a `<template>` element by
referencing its ID with the `up-content` attribute.

```HTML
<a up-layer="new popup" up-content="#help">
  Help
</a>

<template id="help">
  <p>Helpful instructions here</p>
</template>
```

### Unpoly HTML & JS: Swap a Single Fragment

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/targeting-fragments.md>

Unpoly uses CSS selectors like `.content` to match an element in the current
page and server response. This example shows how to use `up-target` on an anchor
tag to update a specific `div` element, and how to achieve the same with the
JavaScript API.

```HTML
<a href="/posts/5" up-target=".content">Read post</a>

<div class=".content">
  Post will appear here!
</div>

<div class=".other">
  This fragment will not change.
</div>
```

```JavaScript
up.render({ target: '.content', url: '/posts/5' })
```

### Open Overlay from Link (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Demonstrates how to open a new modal overlay from a hyperlink by adding the
`up-layer="new"` attribute. The response from the `href` will be loaded into the
new overlay.

```HTML
<a href="/menu" up-layer="new">Open menu</a>
```

### HTML: Dismissing Overlay with Result Value on Button Click

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/closing-overlays.md>

This HTML example shows how to dismiss an Unpoly overlay and pass a result value
using the up-dismiss attribute on a button. The value is provided as relaxed
JSON directly within the attribute, allowing for simple data transfer upon
dismissal.

```HTML
<button up-dismiss="{ id: 5 }">Choose user #5</button>
```

### Open Overlay for Form Success (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Explains how to display the response of a successful form submission within a
new overlay by setting `up-layer="new"` on the `<form>` element.

```HTML
<form action="/submit" up-layer="new">
  ...
</form>
```

### JavaScript: Accessing Form Parameters from Accepted Overlay

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/closing-overlays.md>

This JavaScript code shows how to retrieve form field values from an overlay
that was closed by a form submission. The value property of the onAccepted event
provides an up.Params object, allowing access to individual form parameters
using the get() method.

```JavaScript
up.layer.open({
  url: '/form',
  onAccepted: ({ value }) => {
    console.log(value.get('foo')) // result: "1"
    console.log(value.get('bar')) // result: "2"
  }
})
```

### Render Unpoly Templates Using HTML Selectors

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/templates.md>

Learn how to render HTML fragments from <template> elements using CSS selectors
in Unpoly. This method allows reusing the same HTML multiple times without
embedding long strings, improving maintainability. The example demonstrates
updating a target element with content cloned from a specified template.

```HTML
<a href="#" up-target=".target" up-document="#my-template">Click me</a>

<div class="target">
  Old content
</div>

<template id="my-template">
  <div class="target">
    New content
  </div>
</template>
```

### JavaScript: Manually Trigger Unpoly Deferred Content Loading

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/lazy-loading.md>

This example shows how to take manual control over when deferred content is
loaded using Unpoly. By setting `up-defer="manual"` on the placeholder, the
content won't load automatically. A JavaScript compiler then uses `setTimeout`
to call `up.deferred.load()` after a specified delay, allowing for custom
loading logic.

```HTML
<div up-defer="manual" id="menu" up-href="/menu">
  Loading...
</div>
```

```JavaScript
up.compiler('#menu[up-defer]', function(placeholder) {
  setTimeout(() => up.deferred.load(placeholder), 2000)
})
```

### HTML: Placeholder with up-defer and up-href

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/partials/defer-example.md>

This HTML demonstrates how to create a placeholder for deferred content using
Unpoly. The `up-defer` attribute signals that the content should be loaded
asynchronously, while `up-href` specifies the URL from which the full content
will be fetched.

```HTML
<div id="menu" up-defer up-href="/menu"> <!-- mark: up-defer -->
  Loading...
</div>
```

### Open Overlay with Inline HTML (HTML)

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/opening-overlays.md>

Demonstrates opening a popup overlay with content provided directly as an HTML
string within the `up-content` attribute, bypassing a server request.

```HTML
<a up-layer="new popup" up-content="<p>Helpful instructions here</p>">
  Help
</a>
```

### HTML: Show Placeholders for New Unpoly Overlays

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/placeholders.md>

This HTML snippet demonstrates how to display a temporary loading state when
opening a new Unpoly overlay. By adding up-placeholder to a link with
up-layer="new", a temporary overlay with the specified content is shown until
the actual response is received, ensuring a smooth transition.

```html
<a href="/path" up-follow up-layer="new" up-placeholder="<p>Loading…</p>"
  >Open overlay</a
>
```

### Preserving HTML Elements with `up-keep` in Unpoly

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/preserving-elements.md>

This example demonstrates how to use the `up-keep` attribute to preserve an HTML
element, such as an <audio> player, across page updates. It shows the initial
page state, the expected server response, and the final page state after
Unpoly's preservation logic has been applied, highlighting how the preserved
element retains its state while surrounding content updates.

```HTML
<!-- label: Initial page -->
<div id="article">
  <p>Article 1</p>
  <audio id="player" up-keep src="song1.mp3"></audio> <!-- mark: up-keep -->
</div>

<a href="/article2" up-target="#article">Go to article 2</a>
```

```HTML
<!-- label: Response from the server -->
<div id="article">
  <p>Article 2</p>
  <audio id="player" up-keep src="song2.mp3"></audio>
</div>
```

```HTML
<!-- label: Page after update -->
<article>                                             <!-- mark-line -->
  <p>Article 2</p>                                    <!-- mark-line -->
  <audio id="player" up-keep src="song1.mp3"></audio> <!-- chip: preserved -->
</article>                                            <!-- mark-line -->

<a href="/article2" up-target="#article">Go to article 2</a> <!-- chip: not targeted -->
```

### Unpoly: Make Targets Optional with :maybe Suffix

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/targeting-fragments.md>

This example shows how to make a target selector optional using the `:maybe`
suffix. If a target marked with `:maybe` is missing in the current page or the
server response, Unpoly will proceed with updating other required targets
without generating an error, ensuring a more resilient rendering process.

```HTML
<a href="/card/5" up-target=".content, .details:maybe">...</a>
```

### Unpoly Layer Terminology and Modes Overview

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/layer-terminology.md>

This section defines core Unpoly concepts for UI stacking. It clarifies what a
'layer' is, differentiates between 'root' and 'overlay' layers, and explains
'modes' for various layer types. It also shows how to explicitly set a layer
mode using HTML attributes.

```APIDOC
{
  "Layer Terminology": {
    "Layer": {
      "description": "Each stack element when stacking multiple pages on top of each other.",
      "reference": "/up.layer"
    },
    "Mode": {
      "description": "The kind of layer (e.g., a modal dialog vs. a popup box)."
    },
    "Root Layer": {
      "description": "The initial page."
    },
    "Overlay": {
      "description": "Any layer that is not the root layer."
    }
  },
  "Available Modes": {
    "Root Layer Mode": "root",
    "Overlay Modes": {
      "description": "Specific modes available for overlays (details typically found in an overlay-modes-table).",
      "examples": [
        "modal",
        "drawer",
        "popup"
      ]
    },
    "Specifying Overlay Mode": {
      "method": "When opening an overlay, you can pass a mode for the new overlay using the 'up-layer' attribute.",
      "example_html": "<a href=\"/users/new/\" up-layer=\"new drawer\">",
      "default_behavior": "When no explicit mode is given, a 'modal' overlay is opened.",
      "default_mode_configuration": "up.layer.config.mode",
      "default_attributes_configuration": "You may configure default attributes for each layer mode in up.layer.config."
    }
  }
}
```

### Updating select options with new foreign key after Unpoly subinteraction

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/subinteractions.md>

This example illustrates how to update a `<select>` element with a newly created
foreign key after a subinteraction. It uses `up.validate()` to simulate a form
submission preview, allowing the new company ID to be selected in the parent
form without persisting changes immediately.

```html
<select name="company">
  ...
</select>

<a
  href="/companies/new"
  up-layer="new"
  up-accept-location="/companies/$id"
  up-on-accepted="up.validate('select', { params: { company: value.id } })"
>
  New company
</a>
```

### Unpoly HTML Attribute for Multiple Scroll Strategies

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/scrolling.md>

This HTML snippet demonstrates how to apply multiple scroll strategies using the
`up-scroll` attribute. Strategies are separated by commas, and Unpoly will
attempt them in order until one is applicable. For example, it first tries to
scroll to a URL hash, then falls back to scrolling to the top if no hash is
present.

```html
<a href="/path#section" up-follow up-scroll="hash, top">Link label</a>
```

### Style Unpoly Current Navigation Links with CSS

Source:
<https://github.com/unpoly/unpoly/blob/master/src/unpoly/pages/navigation-bars.md>

Apply custom CSS to `.up-current` links to visually highlight the active
navigation item. Unpoly does not provide default styling, requiring developers
to define their own styles for `font-weight`, `background-color`, or other
properties. This snippet shows a basic example for bolding text and changing
background color.

```css
.up-current {
  font-weight: bold;
  background-color: yellow;
}
```
