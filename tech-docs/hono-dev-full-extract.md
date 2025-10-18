# Guidelines for Using Hono with Unpoly and Pico.css (for LLM Agents)

This document provides instructions on how to effectively use the Hono web
framework in this project, with a focus on Server-Side Rendering (SSR) and
integration with Unpoly and Pico.css.

## Core Principles

1.  **Hono is the Server:** Hono will be used as the web server to handle
    requests, define routes, and render HTML content.

2.  **JSX for Templating:** All server-rendered HTML will be generated using
    Hono's native JSX templating engine (`hono/jsx`). This allows for creating
    reusable UI components in a modern and efficient way. We are **not** using
    React.

3.  **Semantic and Class-less HTML:** JSX components should produce clean,
    semantic HTML (`<article>`, `<nav>`, `<button>`, etc.). This HTML will be
    automatically styled by the class-less version of Pico.css. Avoid adding
    custom classes for styling unless absolutely necessary.

4.  **Unpoly for Interactivity:** The server-rendered HTML will be enhanced with
    Unpoly attributes (`up-target`, `up-layer`, `up-follow`, etc.) to provide a
    rich, interactive user experience without writing complex client-side
    JavaScript.

5.  **Focus on SSR Routes:** The primary focus should be on creating routes that
    render HTML (SSR routes). API routes that return JSON are a secondary
    concern and should only be created when explicitly needed for remote
    functionality.

## Workflow for an LLM Agent

When you need to create a new page or UI component, follow these steps:

1.  **Define a Route:** Create a new route in a Hono application file (e.g.,
    `src/index.ts`) using `app.get()`.

2.  **Create a JSX Component:** Write the UI for the page or component as a JSX
    function. These components can be defined in the same file or in separate
    files (e.g., `src/components.tsx`).

3.  **Use Semantic HTML and Unpoly Attributes:** Inside the JSX component, use
    semantic HTML tags. Add Unpoly attributes to links, forms, and other
    elements to enable interactivity.

4.  **Create a Layout Component:** Create a reusable `Layout` component that
    includes the main HTML structure (`<html>`, `<head>`, `<body>`), and links
    to the Pico.css stylesheet.

5.  **Render the Component:** Use the `jsxRenderer` middleware to automatically
    render your JSX components within the layout. In your route handler, use
    `c.render()` to pass the component and any props to the renderer.

## Key Hono Features to Use

### JSX Setup

To enable JSX in the project, your `tsconfig.json` should be configured as
follows:

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "hono/jsx"
  }
}
```

### `jsxRenderer` Middleware

The `jsxRenderer` middleware is the easiest way to render JSX. It allows you to
define a layout and then simply call `c.render()` in your routes.

```typescript
// src/index.ts
import { Hono } from 'hono';
import { jsxRenderer } from 'hono/jsx-renderer';

const app = new Hono();

// 1. Define the renderer with a layout
app.use(
  '*',
  jsxRenderer(({ children, title }) => {
    return (
      <html lang="en">
        <head>
          <meta charset="utf-8" />
          <meta name="viewport" content="width=device-width, initial-scale=1" />
          <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@1/css/pico.classless.min.css" />
          <title>{title}</title>
        </head>
        <body>
          <main>
            {children}
          </main>
        </body>
      </html>
    );
  })
);

// 2. Use c.render() in your routes
app.get('/', (c) => {
  return c.render(<h1>Hello!</h1>, { title: 'Home' });
});

export default app;
```

### Routing

Use `app.get()`, `app.post()`, etc. to define routes. The last argument is the
handler function that returns a `Response`.

```typescript
app.get('/about', (c) => {
  return c.render(
    <article>
      <h2>About Us</h2>
      <p>This is the about page.</p>
    </article>,
    { title: 'About' }
  );
});
```

## Example: A Simple Hono SSR App with Unpoly

This example demonstrates how to create a simple Hono application that serves a
page with an Unpoly-enhanced link that updates a fragment of the page.

**File: `src/index.ts`**

```typescript
import { Hono } from 'hono';
import { jsxRenderer } from 'hono/jsx-renderer';

const app = new Hono();

// Layout component
const Layout = ({ children, title }: { children: any; title: string }) => (
  <html lang="en">
    <head>
      <meta charset="utf-8" />
      <meta name="viewport" content="width=device-width, initial-scale=1" />
      <title>{title}</title>
      {/* Pico.css for class-less styling */}
      <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@1/css/pico.classless.min.css" />
      {/* Unpoly for interactivity */}
      <script src="https://unpoly.com/unpoly.min.js" defer></script>
      <link rel="stylesheet" href="https://unpoly.com/unpoly.min.css" />
    </head>
    <body>
      <main>
        {children}
      </main>
    </body>
  </html>
);

// JSX Renderer Middleware
app.use(
  '*',
  jsxRenderer(({ children, title = 'Hono App' }) => {
    return <Layout title={title}>{children}</Layout>;
  })
);

// Component for the initial page
const HomePage = () => (
  <div>
    <h1>Hono + Unpoly</h1>
    <p>This is the home page.</p>
    <div id="content">
      <p>Initial content.</p>
    </div>
    <a href="/load-more" up-target="#content">
      Load more content
    </a>
  </div>
);

// Component for the fragment to be loaded
const MoreContent = () => (
  <div id="content">
    <p>This is the new content loaded via Unpoly!</p>
    <p>It was rendered on the server by Hono.</p>
  </div>
);

// --- Routes ---

// Route for the home page
app.get('/', (c) => {
  return c.render(<HomePage />, { title: 'Hono + Unpoly' });
});

// Route that renders the fragment for Unpoly
app.get('/load-more', (c) => {
  return c.render(<MoreContent />);
});

export default app;
```

By following these guidelines, you will be able to create server-rendered,
interactive web applications that are consistent with the project's architecture
and design principles.
