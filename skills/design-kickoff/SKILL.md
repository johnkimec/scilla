---
name: design-kickoff
description: "Start a design system in Paper from a link the user brings, then stop before applying it. Use for /design-kickoff, \"kick off the design\", \"start a design system\", or when the user brings an inspiration link and wants a system in Paper. Do not use to revise, apply, or explore a system that already exists. Project scope and architecture are /project-doc. An ordinary UI change stays a normal answer."
compatibility: Requires the agent-browser MCP and the Paper MCP
disable-model-invocation: true
---

# Design kickoff

The user brings a page. You look at the whole page, build the first design system in Paper from it, leave a note, and stop. You do not apply the system to a screen.

## Pass

1. **Require the link.** Use the URL the user gave. If they did not give one, ask once and stop. Do not search for inspiration. A page you found is not the page they meant.

2. **Require the tools.** This pass needs the agent-browser MCP and the Paper MCP. If either is missing, stop and name it. Do not look at the page with a fetch or a different browser, and do not build the system in a markdown file.

3. **Look at the whole page.** Open the URL with agent-browser. Scroll until the page ends, and screenshot as you go. One shot of the top is not the page. A summary of the HTML is not the look.

4. **Build the system in Paper.** If the user named a Paper file, open it. Otherwise create one. Read the Paper MCP guide before drawing, then follow this step where the guide disagrees. The scrolled page is the brief. Do not post a mood brief and wait, and do not pick a palette from the guide's mood list. The colors, type, spacing, and radius come from the page you scrolled. Create those as design tokens, and put one sheet on the canvas that shows the tokens in use. Do not draw a product screen. A screen is an application of the system, and this pass stops before that. When the sheet is done, call `finish_working_on_nodes`.

5. **Leave the note.** Write this into `AGENTS.md` at the project root. Create the file if the project has none. If a `## Design system` section is already there, replace that section. A second section names a second file, and the next chat will not know which system is current.

   ```markdown
   ## Design system

   The design system is the Paper file <url>. Comments pinned in that file are how it is revised. Do not apply it to a screen until asked. When asked, the first application is a paste of the system onto the screen. Revise and apply it with a high-end Claude model.
   ```

   Put the file's URL in place of `<url>`.

6. **Stop.** Do not apply the system, leave comments, or explore variations. In the reply, name the Paper file and say the next move is their comments on that system.
