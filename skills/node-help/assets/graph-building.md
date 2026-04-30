# Graph Building via dynamo-mcp

Use the `dynamo-mcp` MCP server to create a live Dynamo graph demonstrating the node.

---

## Standard Workflow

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

---

## Key Rules

- Always call `get_nodes_info` before `create_nodes` — node `creationName` may include `@` overload signatures
- Batch creates, connects, and style assignments — one call each, not one per node
- Left-to-right data flow; input nodes on left, outputs/Watch nodes on right
- Pin notes to input nodes that need user guidance; leave function nodes unnoted unless non-obvious
- Group styles: Inputs (pink) for input parameter nodes, Actions (green) for processing, Outputs (orange) for results
- After `run_workspace`, check `get_node_output_values` if results need verification

---

## Available dynamo-mcp Tools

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
