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
Loading saved tools or built-in examples as cards is outside this catalog.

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
- To expose an existing setting, connect from `["Input",""]` to the setting.
  To expose another result, connect its socket to `["Output",""]`. Read the
  graph again to see the generated names. For a formula like `=Input.Span/2`,
  wire `["Input","Parameters"]` to the reader's Variables socket.
- Declare an input with a value of type `number`, `int`, `boolean`, `string` or
  `choice`. A choice needs an `options` array containing its value. Numeric
  parameters snap to any supplied limits and step. Use `description` for a
  tooltip and `showWhen` for conditional rows. Object slots take `geometry`,
  `paths` or `copies` and omit the value.
- A successful batch is one undo step. A refused step rolls the batch back.
  Check the reply for build failures and verify dimensions after each change.

## Lengths and choice tabs

Use `"units":"length"` on a number to accept millimeters or an inch suffix.
For example, passing `"6in"` to a length input sets it to 152.4 mm.
On a choice, use `"showAs":"tabs"` for a row of buttons or
`"showAs":"dropdown"` for a menu. A choice can control other rows.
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
