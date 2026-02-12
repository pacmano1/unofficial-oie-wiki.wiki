# Debugger

The OIE Debugger allows you to step through channel JavaScript execution interactively, inspecting variable state at each point in your scripts.

---

## Overview

The Debugger is built on the Rhino JavaScript engine's debugging API. When a channel is deployed in debug mode, a standalone debugger window opens where you can:

- Set line-level breakpoints in JavaScript source
- Step through execution one line at a time
- Inspect `this` and local scope variables at each breakpoint
- Evaluate expressions and set watches
- Control execution flow (break, resume, step into/over/out)

---

## Deploying in Debug Mode

1. Select the channel in the **Channels** view or open it in the channel editor
2. Click **Debug Channel** in the channel tasks panel
3. A **Debug Channel** dialog appears with checkboxes to select which scripts to debug:
   - Deploy/Undeploy/Preprocessor/Postprocessor scripts
   - Attachment/Batch scripts
   - Source connector scripts
   - Source filter/transformer
   - Destination filter/transformer
   - Destination connector scripts
   - Destination response transformer
4. Select the desired script types and click **OK**
5. The channel deploys and the debugger window opens

> **Note:** Debug mode affects performance. Only use it during development, not in production.

---

## Debugger Window

The Debugger opens as a separate Rhino JavaScript Debugger window with two main areas: source windows for viewing code, and a context panel for inspecting variables.

### Source Windows
- Display the JavaScript source for the scripts being debugged
- A yellow arrow in the gutter indicates the currently executing line
- Line numbers and breakpoint markers appear in the left gutter

### Debug Controls

| Control | Shortcut | Action |
|---|---|---|
| **Break** | Pause | Pause execution at the current point |
| **Go** | F5 | Resume execution until the next breakpoint |
| **Step Into** | F11 | Step into the current function call |
| **Step Over** | F7 | Execute the current line without entering sub-functions |
| **Step Out** | F8 | Execute until the current function returns |

### Context Panel
The context panel has a **Context** dropdown to select the current stack frame, and two sets of tabs:

**Variable tabs:**
- **this** — displays properties of the current `this` object in a tree table
- **Locals** — displays local variables in the current scope

**Evaluation tabs:**
- **Watch** — shows watched expressions and their values
- **Evaluate** — a text area where you can type and execute JavaScript expressions during a breakpoint

---

## Debugger Menus

### File Menu
- **Open** — open a JavaScript source file
- **Run** — load and run a JavaScript file
- **Exit** — close the debugger

### Edit Menu
- **Cut**, **Copy**, **Paste** — standard clipboard operations
- **Go to function** — jump to a function definition
- **Go to line** — jump to a specific line number (Ctrl+L)

### Debug Menu
- **Break**, **Go**, **Step Into**, **Step Over**, **Step Out** — execution control
- **Break on Exceptions** — pause when an exception is thrown
- **Break on Function Enter** — pause at each function entry
- **Break on Function Return** — pause at each function return

### Window Menu
- **Cascade** — cascade open source windows
- **Tile** — tile open source windows
- **Console** — show the console window
- Lists open source file windows for quick navigation

---

## Setting Breakpoints

1. In a source window, click in the left gutter next to a line number
2. A breakpoint indicator appears on that line
3. When execution reaches that line, the debugger pauses
4. Inspect variables in the context panel and use step controls to continue

You can also use the right-click context menu in source windows to set or clear breakpoints.

---

## Tips

- Use debug mode to verify transformer step order and variable values
- Check filter rule evaluation to confirm accept/reject behavior
- The debugger is especially useful for complex JavaScript steps
- Remember to redeploy in normal mode when finished debugging

[Back to Home](Home)
