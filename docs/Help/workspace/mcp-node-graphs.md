---
title: Authoring Node Graphs through MCP
parent: "Workspace"
nav_order: 27
description: Create a reusable tool with nested graphs, wire sockets and edit parameters through the assistant or MCP.
keywords: MCP, node editor, node graphs, create_graph, add_node, connect, Gridfinity, subgraphs
---
# Authoring node graphs through MCP

External clients and the embedded assistant share the same tools. Call
`list_catalog` with `{"section":"nodes"}` for node identifiers from the current
Add Node menu. Use the full category and title when two entries share a name.
The catalog includes shape and operation factories and a blank `Graph`.
**My Tools** and **Examples** supply reusable graph cards. Use the full
catalog ID, such as `Examples/Hold Z to 0`, with `add_node` to insert an
independent editable copy.

## Search the Library

Call `list_catalog` with `{"query":"cube"}` to search **Included**, including
**Design Apps** when available, plus the node menu and scene operations.
The search matches all words in any order. The `included` list gives up to
60 library paths. Check `total` and narrow the query if needed. Check
`errors` for incomplete searches. A library path helps you find the item in
the Library. Use IDs from `nodes` with `add_node`, `creatables` with
`create`, and `operations` with `operate`. The search does not walk private
folders. Saved tools on the toolbar or Favorites appear in **My Tools**.

## Share a graph

Right-click the graph and choose **Save as Tool**. The resulting MCX holds
the nested graphs. Share that one file to keep the construction together.
Drag a saved tool from the Library into another graph to reuse it as a card.
Edits affect that instance only. To distribute a revision, share the updated
file and replace older instances where you want the changes.

Editors of the public [Design Apps](../library/design-apps.md) collection
can put a finished design in that folder for everyone to use. Check the
design on the test service before saving it in the production collection.

## Make a reusable shape

Send this batch to `apply`. Each node name belongs to its immediate graph.
The outer Span parameter drives an inner graph's Length, which controls the
block's Width. Both levels remain editable in the Node Designer.

```json
{
  "label": "Make adjustable block",
  "steps": [
    {"op":"create_graph","name":"Tool","graph":{"inputs":[{"name":"Span","type":"number","value":37,"min":5,"max":100,"step":1}]}},
    {"op":"add_node","id":"Tool","catalogId":"Graph","name":"Body","graph":{"inputs":[{"name":"Length","type":"number","value":12}]}},
    {"op":"add_node","id":"Tool","catalogId":"Shapes/Cube","name":"Block","properties":{"Depth":17},"graph":{"levels":["Body"],"at":[0,200]}},
    {"op":"connect","id":"Tool","graph":{"levels":["Body"],"from":["Input","Length"],"to":["Block","Width"]}},
    {"op":"connect","id":"Tool","graph":{"levels":["Body"],"from":["Block","Result"],"to":["Output","Result"]}},
    {"op":"connect","id":"Tool","graph":{"from":["Input","Span"],"to":["Body","Length"]}},
    {"op":"connect","id":"Tool","graph":{"from":["Body","Result"],"to":["Output","Result"]}}
  ]
}
```

## Inspect and iterate

- Read `get_object` with the outer graph's returned ID. Its `graph` lists cards,
  sockets and connections at that level. Add `"nodePath":["Body"]` to inspect
  the inner graph or `"nodePath":["Body","Block"]` to read the block's settings.
- In later batches keep the outer ID and use `graph.levels` to reach a nested
  graph. Use `set` on the outer graph to change Span, or `set_node` with
  `"name":"Block","graph":{"levels":["Body"]},"properties":{"Depth":25}`
  to change the inner cube. The optional `at` on a new node gives the top left
  of its card in graph coordinates. Set `graph.outputAt` to a pair of coordinates
  when creating a graph to place its Output card.
- Each `connect` takes two pairs of node and socket names. A single input
  replaces its previous connection. A multiple input accepts another wire.
  Use the socket ID when names collide. Use `disconnect` with the same pairs
  to remove a wire or `delete_node` with the node name to remove a card.
- `add_onscreen_handle` with the graph's `id` and an Input parameter's `name`
  adds the handle the Input card's **Add On-Screen Handle** adds: an Arrow
  Handle for a number, a Chip Handle for a choice, yes/no or whole number,
  wired between the parameter and the settings it fed.
- To expose an existing setting, connect from `["Input",""]` to the setting.
  To expose another result, connect its socket to `["Output",""]`. Read the
  graph again to see the generated names. For a formula like `=Input.Span/2`,
  wire `["Input","Parameters"]` to the reader's Variables socket.
- Declare an input with a value of type `number`, `int`, `boolean`, `string` or
  `choice`. A choice needs an `options` array containing its value. Numeric
  parameters snap to any supplied limits and step. Use `description` for a
  tooltip and `showWhen` for conditional rows. Use `displayName` for the
  title the row shows and `section` to put it under a heading; rows that
  name the same section are grouped. Object slots take `geometry`, `paths`
  or `copies`, omit the value and take no `displayName` or `section`.
- A successful batch is one undo step. A refused step rolls the batch back.
  Check the reply for build failures and verify dimensions after each change.

## Lengths and choice rows

Use `"units":"length"` on a number to accept millimeters or an inch suffix.
For example, passing `"6in"` to a length input sets it to 152.4 mm.
On a choice, `"showAs":"buttons"` gives a row with the choice's name and a
button for each option, and its description shows when you rest on the row.
This is what a choice of three options or fewer gets when you leave `showAs`
out; a longer one gets a menu. `"showAs":"tabs"` gives a row of tabs with no
name, so use it only where the options explain themselves, and
`"showAs":"dropdown"` gives a menu. A choice can control other rows.
For example, set `"showWhen":"Sizing = \"Width\""` on a length input to
show it only when the user picks Width.

## Gridfinity baseplate example

The [Gridfinity sample](https://github.com/MatterHackers/mattercad-rust/tree/main/plugins/Gridfinity)
includes an editable MCX tool and the full `apply.json` request. Open the tool
or pass the request to `apply` in an empty design. To fit a baseplate in a
six-inch space, send this second batch to `apply`.

```json
{
  "label": "Fit a baseplate",
  "steps": [
    {"op":"set","id":"Gridfinity","properties":{"Part":"Baseplate","Sizing":"Width","Width":"6in","Margin":"Left"}}
  ]
}
```

The Plate graph divides the width by 42 mm and rounds down to fit three
whole cells. Left puts all 26.4 mm of remaining material on the left.
Center puts 13.2 mm on each side and Right puts it all on the right.
Choose Cells to drive the plate by Across again. Bins and blanks always
use cell counts. Inspect `"nodePath":["Plate","Grid"]` with `get_object`
to see how two sets of Line Copies and Place on Copies make the array.

For bins, **Wall** controls the outside wall, **Divider** the partitions and
**Floor** the material above the feet. **Rows** and **Columns** divide the
inside evenly. The Compartments graph intersects the cutters with the inner
perimeter to preserve the corners. **Stackable** adds the stacking lip.

For bins and blanks, **Magnets** and **Screws** each offer **None**,
**Corner** (four outer positions) and **Full** (four per cell). The graph
uses 6.5 × 2.4 mm magnet pockets and 3.2 mm screw holes through the feet.
Check a single cell with your hardware before printing a set.
