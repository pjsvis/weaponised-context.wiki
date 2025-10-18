# Guidelines for Using Bun in this Project (for LLM Agents)

This document provides instructions on how to effectively use the Bun toolkit in
this project. Bun is the core of our development workflow, providing a runtime,
package manager, bundler, and test runner.

## Core Principles

1.  **Bun is the All-in-One Toolkit:** Bun should be used for all core
    development tasks. This means using `bun` commands instead of `npm`, `yarn`,
    `node`, `jest`, or `webpack`.

2.  **Hono on Bun:** Our web server is built with Hono, but it runs on top of
    Bun's native, high-performance HTTP server (`Bun.serve`).

3.  **Integrated Testing:** All tests should be written using Bun's built-in
    test runner (`bun test`), which is Jest-compatible.

4.  **Integrated Bundling:** All front-end and server-side code should be
    bundled using Bun's built-in bundler (`bun build`).

5.  **Seamless TypeScript:** Bun has first-class support for TypeScript. There
    is no need for a separate compilation step.

## Workflow for an LLM Agent

### Running the Development Server

To start the development server, use the `bun run` command followed by the
script defined in `package.json`. Typically, this will be something like:

```bash
bun run dev
```

This command will start the Hono server in development mode, with hot-reloading
enabled.

### Running Tests

To run the entire test suite, use the `bun test` command:

```bash
bun test
```

To run tests in watch mode, use the `--watch` flag:

```bash
bun test --watch
```

### Building for Production

To create a production-ready build of the application, use the `bun build`
command. The configuration for the build should be defined in a build script
(e.g., `build.ts`).

```bash
bun build ./src/index.ts --outdir ./dist --target=bun
```

## Key Bun Features to Use

### Running a Hono Server with `Bun.serve()`

While Hono has its own `serve` function, the preferred way to run a Hono
application in this project is with `Bun.serve()`, as it is more performant. The
Hono app instance has a `.fetch` method that is compatible with `Bun.serve()`.

**Example: `src/index.ts`**

```typescript
import { Hono } from "hono";

const app = new Hono();

app.get("/", (c) => {
  return c.text("Hello, Hono!");
});

// Use Bun.serve to run the Hono app
Bun.serve({
  fetch: app.fetch,
  port: 3000,
});

console.log("Hono server running on port 3000");
```

### Writing Tests with `bun test`

Tests are written in `.test.ts` files. Use the `test`, `expect`, and other
Jest-compatible functions from `bun:test`.

**Example: `src/index.test.ts`**

```typescript
import { test, expect } from "bun:test";
import app from "./index"; // Assuming your Hono app is exported

test("GET /", async () => {
  const res = await app.request("http://localhost/");
  expect(res.status).toBe(200);
  const text = await res.text();
  expect(text).toBe("Hello, Hono!");
});
```

### Bundling with `Bun.build`

You can create a build script to configure Bun's bundler.

**Example: `build.ts`**

```typescript
await Bun.build({
  entrypoints: ["./src/index.ts"],
  outdir: "./dist",
  target: "bun", // or 'browser' for client-side code
  minify: true,
  sourcemap: "external",
});
```

You can then run this script with `bun run build.ts`.

By following these guidelines, you will ensure that you are using Bun in a way
that is consistent with the project's architecture and leverages its full
potential for performance and developer experience.
