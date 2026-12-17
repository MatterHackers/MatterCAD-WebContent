---
title: Using AI Assistants
parent: "Getting Started"
nav_order: 7
description: Let an AI tool such as Claude Code, Codex or Claude Desktop read and change your designs in MatterCAD.
keywords: mcp, mcp server, llm, connect an ai, ai agent, automation, external ai
---
# Using AI Assistants with MatterCAD

AI chat tools such as Claude Code, Codex and Claude Desktop can work on your designs in MatterCAD. Ask one to "add four 3 mm holes in the corners" or "make the lid 2 mm thicker", and it reads the design, makes the change, and checks the result. It works on the design in front unless you name another open design by its tab name (see [Which Design the AI Works On](#which-design-the-ai-works-on)).

To chat with an AI inside MatterCAD instead, with nothing to set up outside it, use the side panel's **AI** tab: see [The AI Tab](ai-tab.md).

When the design is in front, you watch every change happen live in the 3D view. Each AI change is a single undo step in that design's undo history, with a name that starts with "AI:", for example "AI: add mounting holes", so one Undo takes it back.

<!-- AUTO_IMAGE: type=shot id=gs-ai-undo-step -->
![MatterCAD just after an AI added mounting holes to a plate: the pointer rests on the Undo button, whose tool tip reads Undo - AI: add mounting holes, above the 3D view showing the drilled plate](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-ai-undo-step.png)

## Turn It On

AI assistant access is off until you turn it on.

1. Open **☰ MatterCAD** › **Settings**, click **AI Providers** to open it, and click **Open** beside **AI Assistant Access (MCP)**. You don't need to be signed in. Once access is on, clicking the **AI** item in the status bar opens the same panel.
2. Turn on **Allow AI assistants to edit designs**.

Outside AI tools can't connect to MatterCAD in the browser. There, use the **AI** tab instead.

<!-- AUTO_IMAGE: type=shot id=gs-ai-access-panel -->
![The AI Assistant Access (MCP) panel with Allow AI assistants to edit designs turned on, the Address and Port rows, the AI can save and export to folder, and the Copy buttons for Claude Code, Codex and Claude Desktop](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-ai-access-panel.png)

Access stays on when you close and reopen MatterCAD, until you turn it off again.

While access is on, the status bar item shows what is happening:

- **AI Ready** - access is on, and no AI tool has talked to MatterCAD in the last minute.
- **AI Connected** - an AI tool has talked to MatterCAD in the last minute.
- **AI Editing** - an AI tool is changing a design right now. You can keep working while it does.

If the [feedback log](#the-feedback-log) is on, the item adds "(logging)", for example "AI Connected (logging)". When access is off, the item is hidden.

<!-- AUTO_IMAGE: type=shot id=gs-ai-status-bar -->
![The right end of the status bar: the AI Connected item beside the network panel reading Connected](https://matterhackers.github.io/MatterCAD_Docs/assets/gs-ai-status-bar.png)

## Connect Your AI Tool

Each tool needs a setup line that tells it where MatterCAD is. In the **AI Assistant Access (MCP)** panel, press the **Copy** button next to your tool's name, then paste the copied text where that tool expects it, as described below.

The copied text contains a private access key. Anyone who has it can edit your designs while MatterCAD is open, so don't share it or paste it into a chat. If you think it has leaked, press **New access token**. This replaces the key and disconnects every tool you set up with the old one. Copy the setup again for each tool you still want to use.

### Claude Code

1. Press **Copy** next to **Claude Code**.
2. Paste the copied command into a terminal and run it. It adds a server named `mattercad` for every folder you use Claude Code in. The command looks like this, with your own port and key:

   ```
   claude mcp add --transport http --scope user mattercad http://127.0.0.1:47813/mcp --header "Authorization: Bearer <your key>"
   ```

3. Start a new Claude Code session, or type `/mcp` in a session that's already running to reconnect.

### Codex

1. Press **Copy** next to **Codex**.
2. Open `~/.codex/config.toml` in a text editor. On Windows, this is `%USERPROFILE%\.codex\config.toml`. If the file doesn't exist, create it.
3. Paste the copied section at the end of the file and save it. Codex reads its MCP servers from `[mcp_servers.<name>]` sections, and the copied one is named `mattercad`. It connects straight to MatterCAD's address with your key in a header, so Codex needs no helper program:

   ```toml
   [mcp_servers.mattercad]
   url = "http://127.0.0.1:47813/mcp"
   http_headers = { "Authorization" = "Bearer <your key>" }
   ```

4. Start a new Codex session.

### Claude Desktop

Claude Desktop connects through a small helper called mcp-remote, which it downloads and runs with Node's `npx`. Install [Node.js](https://nodejs.org) first if you don't have it.

1. Press **Copy** next to **Claude Desktop**.
2. In Claude Desktop, open **Settings**, then **Developer**, then **Edit Config**. This opens `claude_desktop_config.json`, which is here:
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
3. Paste the copied text into the file and save it:
   - If the file is empty, or has no `mcpServers` section, replace its contents with the copied text.
   - If it already has an `mcpServers` section, copy just the `"mattercad"` entry into it.

   The copied text looks like this, with your own port and key:

   ```json
   {
     "mcpServers": {
       "mattercad": {
         "command": "npx",
         "args": ["-y", "mcp-remote@0.14.3", "http://127.0.0.1:47813/mcp", "--allow-http", "--header", "Authorization:${AUTH_HEADER}"],
         "env": { "AUTH_HEADER": "Bearer <your key>" }
       }
     }
   }
   ```

   Leave out the space after `Authorization:` and keep the key in `env` as shown. On Windows, a space there breaks the setup.
4. Quit Claude Desktop completely and open it again. Closing its window is not enough, because Claude Desktop keeps running in the background. On macOS, choose **Quit Claude** from the **Claude** menu. On Windows, right-click the Claude icon in the system tray and choose **Quit**.

Don't use Claude Desktop's **Connectors** screen for MatterCAD. It can't reach an app running on your own computer.

### After Updating MatterCAD

When you update MatterCAD, start a new chat session, or reconnect the tool (in Claude Code type `/mcp`; restart Codex or Claude Desktop), so the AI sees the newest tools. A chat that loaded MatterCAD's tools before the update can keep using their old descriptions.

## What the AI Can Do

The assistant can create and edit nested node graphs. See [Authoring Node Graphs through MCP](../workspace/mcp-node-graphs.md) for a working example.

Once connected, the AI can:

- **See your open designs** - list every open design tab by name, with where it is kept (its file, or your cloud library), whether it has unsaved changes, and which one is in front.
- **Read a design** - see the objects in any open design, their sizes, and every property you can edit.
- **Keep the design's notes** - read the [Design Notes](../workspace/design-notes.md) first, and keep them a short, current brief of the design's goal, key sizes, decisions and open questions. It keeps what you wrote unless you ask it to change it.
- **Measure** - get the size, volume and surface area of objects in any open design, without bringing it to the front, check that they are solid, find the gap between two objects, and read a part's holes, rounds and flat faces: each hole's diameter and depth, the spacing between two holes, a wall's thickness and the angle between two faces, the same numbers the [Measure bar](../workspace/measuring.md) shows.
- **Keep a measurement** - leave a [Measure Tool](../workspace/measure-tool.md) in the design showing what the assistant measured, as one step you can undo. It follows its parts like one you keep yourself, and your selection stays as it was.
- **Take pictures** - look at any open design from a named view (front, back, left, right, top, bottom or isometric), without bringing it to the front. The six straight-on views are drawn without perspective, and the AI is told how many mm each pixel covers, so it can read sizes off the picture. It can also ask for a cut-through picture that shows the inside, drawn as [Section View](../workspace/section-view.md) draws it, without changing your view or the design.
- **Hide and show** - hide objects or show only some of them, the same as the app's own [Hide](../workspace/lock-hide.md). This changes the view only, not the design.
- **Build and change** - create shapes, change their properties (including [expressions](../workspace/expressions.md)) and colors, rename, delete, move, rotate and scale them, [combine or subtract](../operations/boolean/index.md) them, make [arrays](../operations/array/index.md), and [group](../workspace/grouping.md) or ungroup them. A new shape lands where the app's own Add puts it: centered on the bed and resting on it, unless the AI gives it a position.
- **Round and bevel edges** - add a [Fillet](../operations/reshape/fillet.md) or [Chamfer](../operations/reshape/chamfer.md), list the part's edges with their positions, and pick the edges to round or bevel, the same edges you could click in the 3D view.
- **Use formulas in positions** - drive a [Translate](../operations/transform/translate.md)'s **Translation** from sheet values, for example `=[wall_thickness * 2, 0, 5]`, so the part moves when the sheet changes.
- **Edit sheets** - read and write cells in a [Variable Sheet](../workspace/variable-sheet.md), so your design can be driven by named values.
- **Undo and redo** - step back or forward through the design's undo history.
- **Start, open and save designs** - start a new design in a new tab, open a model file in a new tab, and save an open design. A new or opened tab comes to the front.
- **Export** - write STL or 3MF files into the AI folder (see below). If a file with that name is already there, the AI replaces it only when it asks to overwrite. A 3MF keeps each part's color. See [Saving and Exporting](saving-and-exporting.md).
- **Search these help pages** - look up what an operation does before using it.

### What the AI Can't Do

- **Write files outside your chosen folder.** The AI only saves new designs and exports into the folder shown next to **AI can save and export to:** in the panel. It starts as the **MatterCAD AI Exports** folder in your Documents folder; press **Choose...** to pick another.
- **Overwrite a file your design didn't come from.** The AI can save a design back to the file it was opened from, the same as pressing Save. It can't save it over any other file. The one exception is export: it can replace a file inside the AI folder when it asks to overwrite, and it never writes outside that folder.
- **Run code.** The AI builds designs only from MatterCAD's own shapes and operations.
- **Work while MatterCAD is closed.** MatterCAD must be open, with access turned on.
- **Work in the browser.** Outside AI tools can't connect to MatterCAD in a browser; use the **AI** tab there.

## Which Design the AI Works On

The AI can work on any design you have open, not only the one in front.

- **Name the design to work on another tab.** Tell the AI the name on the design's tab, for example "in Lid, make the wall 2 mm thicker". It works on that design where it is, without bringing it to the front, and its changes go to that design even if you switch tabs while it works.
- **Name no design, and it works on the one in front.** If you switch to a different tab while it is working that way, MatterCAD stops its next change and tells it which design is in front and which one it was working on, so it can ask you which one you mean. A change never lands in a tab you switched to without the AI knowing.
- **Give each design its own name.** When several open tabs share a name, such as unsaved **New Design** tabs, MatterCAD won't guess: the AI is shown each of them, with where it is kept, so it can ask you which one you mean. Saving each design under its own name avoids that.
- **A closed design is gone for the AI.** If you close a design the AI was working on, it is told the design was closed.
- **Each AI tool keeps its own place.** A connected AI tool that keeps a session with MatterCAD remembers the design it last worked on, so its work doesn't move where another tool's changes go. Tools that don't keep a session share one place.
- **The AI tab inside MatterCAD is separate.** The AI chat in the side panel's **AI** tab works only on its own design, whichever tab is in front. See [The AI Tab](ai-tab.md).

## Undo and Safety

- **One Undo takes back one AI change.** However many steps the AI took to make a change, they are one "AI: ..." step in that design's undo history. If any part of a change fails, the AI's whole change is undone and your design is left as it was.
- **The AI can reach every open design.** To be sure the AI can't change a design, close it. Short of that, don't name it to the AI and keep it out of the front. When it isn't clear which design you mean, MatterCAD stops the change and tells the AI, so it can ask you before it changes anything.
- **Everything stays on your computer.** MatterCAD only accepts connections from your own computer, and only from tools that have your access key. MatterCAD sends nothing anywhere for these tools. The record of their work is saved in the design's file, so anyone you share the file with can read it; use **Clear chat** in the **AI** tab first if you'd rather they didn't.

## The AI's Work Is Saved With the Design

What an outside AI tool does on a design is kept with that design's [AI tab](ai-tab.md) chat and saved in its `.mcx` file: each tool it called, what it asked for, the answer it got, and the changes it made. The access key is never kept. Up to 50 of the newest calls are kept, and long answers and very large requests are shortened.

- **You can see it.** Open the design's **AI** tab. The tool's work shows as one collapsed group under the name the tool gives itself, for example "Claude Code (outside assistant): 3 tool calls, changed add mounting holes". Click the group to see each call.
- **Any AI can pick up.** The next time you chat in that design's **AI** tab, the AI is given a short summary of what the outside tool did, so it can carry on. Because the record is saved in the file, this also works after you save, close and reopen the design.
- **Clear chat removes it.** **Clear chat** in the **AI** tab deletes the record along with the chat.

A call that changed the design marks it as having unsaved changes. A call that only read the design is saved the next time you save.

## The Feedback Log

**Keep a feedback log** is off by default. When it's on, MatterCAD keeps a record on your computer of what the AI tried and where it got stuck. We use these records to find the parts of MatterCAD, and of these help pages, that are hard to understand. Nothing is uploaded.

- **Include pictures** also saves the pictures the AI takes. It can only be turned on while the log is on.
- **Delete log** deletes the records kept so far.
- Turning **Keep a feedback log** off also deletes the log.

## Troubleshooting

### "Port 47813 is in use"

Another program is already using the port MatterCAD listens on. Close that program, or type a different number into **Port** in the panel. When you change the port, copy the setup again for every tool you use, because the old setup still points at the old port.

### My AI tool says it can't connect to MatterCAD

1. Check that MatterCAD is open and that the status bar shows **AI Ready** or **AI Connected**. If there's no AI item, turn on **Allow AI assistants to edit designs**.
2. Reconnect the tool: in Claude Code type `/mcp`, and restart Codex or Claude Desktop.
3. If you pressed **New access token** or changed the port since you set the tool up, copy its setup again and paste it in place of the old one.

### The status bar never leaves AI Ready

MatterCAD hasn't heard from your AI tool yet.

- Make sure you pasted the setup into the right place for your tool, and restarted or reconnected it.
- Ask the tool to do something with MatterCAD, for example "describe the design open in MatterCAD". It only connects when it has something to do.
- For Claude Desktop, check that Node.js is installed.

"AI Connected" changes back to "AI Ready" when the tool has been quiet for a minute. That's normal.

## Related Topics

- [The AI Tab](ai-tab.md) - Chat with an AI inside MatterCAD
- [Design Notes](../workspace/design-notes.md)
- [Undo and Redo](../workspace/undo-redo.md)
- [Saving and Exporting](saving-and-exporting.md)
- [Variable Sheet](../workspace/variable-sheet.md)
