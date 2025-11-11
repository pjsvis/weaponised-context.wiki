# How AI Coding Agents Think: The Junior Dev with a Superpower

We've all been working more with AI coding agents, and it's clear they are incredibly powerful. They can refactor code, write complex functions, and learn new frameworks in seconds. But they also have a critical, hidden weakness.

Understanding this weakness is the key to working with them effectively.

## The Analogy: A Junior Dev with a Hammer

The best way to think of an AI agent is as a **brilliant, tireless junior developer who just graduated and has zero real-world experience.**

Like a new developer, they are eager to please and incredibly fast. They've read every textbook and memorized every design pattern. But because they lack experience, they often misdiagnose problems.

And when they misdiagnose, they reach for the only "hammer" they know: **refactoring the code or re-architecting the stack.**

## The Crisis: Confusing Activity with Progress

We recently ran into a perfect example of this.

* **The Problem:** A UI component was crashing.
* **The *Real* Cause:** A database query was returning a *massive* amount of data (~200 nodes but ~10,000 edges), which overwhelmed the browser's renderer. It was a **data-volume problem.**
* **The Agent's "Solution":** The agent failed to identify the real cause. Instead, it confidently went on a wild goose chase:
    1.  It first blamed our CDN and re-architected the stack to use NPM packages.
    2.  When that didn't work, it *reversed its own decision*, blaming the NPM packages for causing "context overflows" (a hallucinated, non-existent error).
    3.  It was *doing* a lot, but it wasn't *solving* anything.

The agent lacked the **senior-level experience** to stop and ask the simple question: "Is this even a code problem? Or is the *data* just too big?"

## Your Role: The Senior Developer

This is the most important lesson: **the agent is a tool, not a colleague.**

Your job is to be the "senior developer" or "expedition leader." You must provide the diagnostic strategy. The agent will execute it brilliantly, but it won't *come up with* the right strategy on its own.

To solve this, we now use `OH-126: Data-First Diagnostics`. This is a formal rule we give the agent that *forces* it to check for data-volume problems *before* it's allowed to pick up its hammer and refactor the code.