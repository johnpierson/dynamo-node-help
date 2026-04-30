---
name: node-help
description: >
  Generates .md documentation for DynamoRevit node help files in the fallback_docs format,
  and can build live Dynamo graphs via the dynamo-mcp MCP server.
  Produces correctly structured In Depth + Example File sections matching
  doc/distrib/NodeHelpFiles/en-US/fallback_docs/ convention.
  Use when the user wants to write or draft node documentation for DynamoRevit nodes,
  build a Dynamo graph, invokes /node-help, or asks to document or demo a Dynamo node.
---

Two capabilities, usable together or independently:

1. **Document** — generate a `fallback_docs` `.md` file for a node
2. **Build** — create a live Dynamo graph demonstrating the node via `dynamo-mcp`

---

## Capability 1: Generate Node Help File

Target directory: `doc/distrib/NodeHelpFiles/en-US/fallback_docs/`

### Format

Every file has exactly two sections — no additions, no deviations:

```
## In Depth

[prose paragraph]

___
## Example File

![ShortNodeName](./FullyQualifiedNodeName_img.jpg)
```

### Rules

**Filename:** fully qualified namespace path, e.g. `AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByZoneType.md`

**`## In Depth` section:**
- Plain prose paragraph, 3–5 sentences
- No bullet points, no sub-headers, no bold
- First sentence: `This node [verb] [what].` — always this pattern
- Subsequent sentences: explain behavior, inputs, outputs, filtering logic, or construction approach
- Final 1–2 sentences: concrete example scenario — what inputs the user provides and what the output represents
- Technical terms exact: Fx/Fy/Fz/Mx/My/Mz, analytical member, connection node, zone, load case, etc.

**Writing approach — Feynman technique:**

Before drafting, work through these steps internally (do not output them):

1. **State it plainly** — in one sentence, what does this node do? No jargon, no qualifiers. If you can't say it simply, you don't understand it well enough yet.
2. **Find the hard part** — what concept in this node would confuse someone encountering it for the first time? A zone? A load case? A connection node?
3. **Explain the hard part with an analogy or plain language** — anchor it to something concrete before using the technical term. E.g., "A connection node groups the structural members at a single joint — like a label for everything that meets at one point."
4. **Write the paragraph** — plain statement → mechanism explained simply (with analogy if needed) → concrete example that makes it real.

The goal: a colleague who knows Revit but has never seen this node should finish the paragraph knowing exactly what to feed it and what they'll get back. Technical precision is kept; assumed context is not.

**`## Example File` section:**
- Single image reference: `![ClassName.MethodName](./FullyQualifiedName_img.jpg)`
- Short name (last two segments) in the alt text brackets
- Full qualified name (no `.md`) in the path

### Examples

**`AdvanceSteel.ConnectionAutomation.Nodes.ConnectionNode.Zones.md`**
```markdown
## In Depth

This node returns a list of zones within each connection node.

In this example, selecting a structural beam element returns a list of zones. The input is a list of connection nodes, where a connection node groups structure data elements together (like beams and columns) in a singular connection. Within a connection node, the zone represents a specific portion of the structure data element involved in the connection. The primary zone types are 'end' and 'body'. End zone represents the end of a structure data element where the connection occurs. Body zone refers to a location away from the end, such as where a brace or member frames into the web of a beam.

___
## Example File

![ConnectionNode.Zones](./AdvanceSteel.ConnectionAutomation.Nodes.ConnectionNode.Zones_img.jpg)
```

**`AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByAnalysisResults.md`**
```markdown
## In Depth

This node filters a list of ConnectionNodes by checking whether the force value at a specified index falls within a defined range.

The force data comes from either structural analysis results or the Revit analytical model, and is filtered by the selected result type (e.g., Fx, Fy, Fz, Mx, My, Mz). In this example, a set of column elements is selected and evaluated based on the Fz force component, using the chosen analysis result and load case. Only those elements whose Fz value falls within the specified force range are returned as accepted connections.

___
## Example File

![Filter.ByAnalysisResults](./AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByAnalysisResults_img.jpg)
```

---

## Capability 2: Build a Dynamo Graph (via dynamo-mcp)

Use the `dynamo-mcp` MCP server to create a live graph demonstrating the node.

### Standard workflow

1. `get_workspace_info` — check current workspace state before touching anything
2. `get_nodes_info` — look up `creationName` for every node type needed (always do this; never guess creation names)
3. `create_nodes` — batch-create all nodes in one call; position left-to-right (≥300px apart)
4. `connect_nodes` — batch-wire all connections in one call
5. `set_node_value` — set initial values on input nodes if needed
6. `create_group` + `assign_group_styles` — group related nodes; use Inputs/Actions/Outputs styles
7. `create_notes` — pin notes to key input nodes explaining what to set and why
8. `auto_layout_workspace` — clean up layout if graph is complex
9. `run_workspace` — execute and verify outputs
10. `set_workspace_description` with `isUserRequest=false`, then `save_workspace`

### Key rules

- Always call `get_nodes_info` before `create_nodes` — node `creationName` may include `@` overload signatures
- Batch creates, connects, and style assignments — one call each, not one per node
- Left-to-right data flow; input nodes on left, outputs/Watch nodes on right
- Pin notes to input nodes that need user guidance; leave function nodes unnoted unless non-obvious
- Group styles: Inputs (pink) for input parameter nodes, Actions (green) for processing, Outputs (orange) for results
- After `run_workspace`, check `get_node_output_values` if results need verification

### Available dynamo-mcp tools

| Tool | Purpose |
|------|---------|
| `get_workspace_info` | Full workspace state — nodes, connectors, groups, notes |
| `get_nodes_info` | Discover node `creationName` by search term |
| `create_nodes` | Batch-create nodes at X/Y positions |
| `connect_nodes` | Batch-create connectors between ports (zero-indexed) |
| `disconnect_nodes` | Remove connectors between nodes |
| `set_node_value` | Set value on input nodes (Number, String, Code Block, etc.) |
| `set_node_lacing` | Set lacing: Auto / Shortest / Longest / CrossProduct |
| `set_node_property` | Freeze, hide preview, mark as Input/Output |
| `rename_node` | Rename any node |
| `delete_node` | Remove nodes by GUID |
| `create_group` | Create annotation group around node GUIDs |
| `assign_group_styles` | Batch-apply Inputs/Actions/Outputs/Review styles |
| `get_available_group_styles` | List default + custom group styles |
| `ungroup_by_guid` / `ungroup_by_title` | Remove groups |
| `create_notes` | Add pinned or free-floating notes |
| `update_notes` / `delete_notes` | Edit or remove notes |
| `set_note_state` | Pin note to a node |
| `run_workspace` | Execute current workspace |
| `save_workspace` | Save; auto-appends timestamp on first save |
| `auto_layout_workspace` | Auto-arrange all nodes |
| `set_workspace_description` | Update tool + graph descriptions |
| `get_node_output_values` | Read computed output values |
| `get_node_connections` | Inspect connections on a node |
| `get_node_property` | Read node UI flags |
| `get_node_lacing` | Read lacing strategy |
| `select_nodes` | Select nodes in UI |
| `get_selection` | Get currently selected elements |
| `get_notes` | List all notes |
| `edit_graph_from_path` | Open a .dyn file for editing |
| `run_graph_from_path` | Run a .dyn file |
| `get_graph_info_from_path` | Get metadata from a .dyn file |
| `get_graphs_info_from_path` | Scan folder for .dyn files |
| `get_available_graphs_folders` | List known graph folders |
| `getInstallationInfo` | Dynamo version and host info |

---

## Task

`$ARGUMENTS` is the node or task to handle.

**Default behavior: do both** — generate the `.md` doc and build the matching Dynamo graph, unless the user explicitly says "docs only" or "graph only".

If `$ARGUMENTS` is empty, ask:
1. Fully qualified node name (Namespace.Class.Method) or description
2. What the node does — inputs, outputs, behavior
3. A concrete example scenario

If a node name or description is provided, proceed with both capabilities immediately — do not ask for intent.

**For docs:** output the suggested filename and complete `.md` content. Do not write the file.

**For graph:** follow the standard workflow above. Call `get_nodes_info` first — always.

**For both (default):** generate docs first, then build the graph so the example scenario in the docs matches what's in the workspace.
