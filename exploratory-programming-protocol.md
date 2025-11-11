# The Workbench Protocol (OH-127): A Workflow for AI-Driven R&D

## 1. The Problem: Exploratory Code is Messy

Our "Tree-Climbing" (Accelerated Discovery-Driven Development) strategy is effective but creates two major problems:

1.  **Workflow Friction:** R&D is messy. We create temporary files, test new approaches, and fail often. Being forced to "file" these scraps in the correct `src/` sub-folders *while* we are busy exploring breaks our flow.
2.  **Broken Archives:** Our `BRIEF`/`DEBRIEF` system was failing. We'd start `BRIEF-056`, but by the time we finished, the context was lost, and the archive would be `DEBRIEF-078`. The pairing was disconnected.

## 2. The Solution: The "Workbench vs. Filing Cabinet"

We are adopting `OH-127: Exploratory Programming`. This protocol formally separates our *active work* (the "Workbench") from our *archived work* (the "Filing Cabinet").



## 3. How It Works: The "Workbench" (Active Development)

Your project root is now your "workbench." It's *supposed* to look busy.

1.  **The "Job Ticket":** All new work *must* begin by creating a **`!_CURRENT_TASK.md`** file in the project root.
    * This "shouty" file (the `!` sorts it to the top) is your active `BRIEF`, plan, and scratchpad.
    * It's temporary and will be deleted or archived later.

2.  **The "Work-in-Progress":** To solve all pathing issues, you create your *actual* code files in their **final, permanent location** (e.g., `src/features/my-new-feature/index.ts`).
    * This is not "filing"—this is just putting the work on the bench.
    * All your relative imports (`../../utils`) will be correct from the start.

3.  **The "Pointer":** Your `!_CURRENT_TASK.md` file *must* contain a "POINTER" that points to the code you're working on (e.g., `POINTER: /src/features/my-new-feature/`).

## 4. How It Works: The "Tidy-Up" (The "Filing Cabinet")

When your task is finished (either a success or a failure), you *must* clear your workbench.

### On Failure (You "Climb Back Down")

1.  Delete the `!_CURRENT_TASK.md` file.
2.  Delete the `src/features/my-new-feature` folder.
3.  Your workbench is now clean, and you're ready to start a new task.

### On Success (You "Archive the Findings")

1.  The code in `src/features/my-new-feature` **stays where it is.** It's already in the right place.
2.  Assign a new, consistent ID (e.g., `079`).
3.  **Rename** `!_CURRENT_TASK.md` to `079-BRIEF.md`.
4.  Create your new **`079-DEBRIEF.md`**.
5.  Create a new archive folder (e.g., `archive/079-new-feature/`).
6.  Move *only* the `079-BRIEF.md` and `079-DEBRIEF.md` (and any other *non-code* files) into the archive folder.

This process keeps our `BRIEF`/`DEBRIEF` files perfectly paired, maintains a clean project structure, and gives us a clear, low-friction workflow for R&D.

> **Why We Archive:** The reason we formally archive our `BRIEF` and `DEBRIEF` files is to build a knowledge base. This allows us to harvest valuable **lessons-learned** from every task—successful or not—to improve our future processes.