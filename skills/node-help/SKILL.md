---
name: node-help
description: >
  Generates .md documentation for DynamoRevit node help files in the fallback_docs format.
  Produces correctly structured In Depth + Example File sections matching
  doc/distrib/NodeHelpFiles/en-US/fallback_docs/ convention.
  Use when the user wants to write or draft node documentation for DynamoRevit nodes,
  invokes /node-help, or asks to document a Dynamo node.
---

Generate a node help file for the DynamoRevit `fallback_docs` directory.

Target directory: `doc/distrib/NodeHelpFiles/en-US/fallback_docs/`

## Format

Every file has exactly two sections — no additions, no deviations:

```
## In Depth

[prose paragraph]

___
## Example File

![ShortNodeName](./FullyQualifiedNodeName_img.jpg)
```

## Rules

**Filename:** fully qualified namespace path, e.g. `AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByZoneType.md`

**`## In Depth` section:**
- Plain prose paragraph, 3–5 sentences
- No bullet points, no sub-headers, no bold
- First sentence: `This node [verb] [what].` — always this pattern
- Subsequent sentences: explain behavior, inputs, outputs, filtering logic, or construction approach
- Final 1–2 sentences: concrete example scenario — what inputs the user provides and what the output represents
- Assume domain knowledge (Revit, Dynamo, structural engineering) — no basics explained
- Technical terms exact: Fx/Fy/Fz/Mx/My/Mz, analytical member, connection node, zone, load case, etc.

**`## Example File` section:**
- Single image reference: `![ClassName.MethodName](./FullyQualifiedName_img.jpg)`
- Short name (last two segments) in the alt text brackets
- Full qualified name (no `.md`) in the path

## Examples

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

## Task

`$ARGUMENTS` is the node to document. It may be:
- A fully qualified name: `AnalyticalAutomation.AnalyticalElements.AnalyticalMember.ByCurve`
- A name plus description: `AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByZoneType — filters connection nodes by zone type`
- A plain description of what the node does

If `$ARGUMENTS` is empty or insufficient, ask the user for:
1. Fully qualified node name (Namespace.Class.Method)
2. What the node does — inputs, outputs, filtering/construction behavior
3. A concrete example scenario — what a user would feed in and what comes out

Once you have enough information:
1. State the suggested filename
2. Output the complete `.md` file content, ready to copy into the fallback_docs directory

Do not create the file — output the content only for the user to review and place.
