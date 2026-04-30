# Node Descriptions — fallback_docs Format

Node help files live in `doc/distrib/NodeHelpFiles/en-US/fallback_docs/`. Each file covers one node.

---

## File Format

Every file has exactly two sections — no additions, no deviations:

```markdown
## In Depth

[prose paragraph]

___
## Example File

![ClassName.MethodName](./FullyQualifiedNodeName_img.jpg)
```

**Filename:** fully qualified namespace path — e.g. `AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByZoneType.md`

---

## `## In Depth` Section

- Plain prose paragraph, 3–5 sentences
- No bullet points, no sub-headers, no bold
- First sentence: `This node [verb] [what].` — always this pattern; never start differently
- Subsequent sentences: explain behavior, inputs, outputs, filtering logic, or construction approach
- Final 1–2 sentences: concrete example scenario — what inputs the user provides and what the output represents
- Technical terms exact: Fx/Fy/Fz/Mx/My/Mz, analytical member, connection node, zone, load case, etc.

### Writing Style

| Do | Don't |
|----|-------|
| Start with a third-person verb: "Filters a list of…", "Returns the zones…" | Start with a second-person verb or noun: "Filter a list…", "The node filters…" |
| Use "Returns" or "Creates" instead of "Gets" | Use "Gets" — it is less specific and translates poorly |
| Refer to inputs with "given" or "input": "Deletes the given file" | Use "specified" when directly referring to inputs |
| Capitalize Boolean, True, False | Lowercase boolean, true, false |
| Capitalize the first word and proper nouns only | Over-capitalize geometry objects: "Plane", "Curve", "Surface" |
| Use present tense: "filters", "returns", "creates" | Use future tense: "will filter", "will return" |
| Format node names, inputs, outputs with backticks: `List.Flatten` | Write node names as plain text |

### Writing Approach — Feynman Technique

Before drafting, work through these steps internally (do not output them):

1. **State it plainly** — in one sentence, what does this node do? No jargon, no qualifiers. If you can't say it simply, you don't understand it well enough yet.
2. **Find the hard part** — what concept would confuse someone encountering this node for the first time? A zone? A load case? A connection node?
3. **Explain the hard part with an analogy or plain language** — anchor it to something concrete before using the technical term. E.g., "A connection node groups the structural members at a single joint — like a label for everything that meets at one point."
4. **Write the paragraph** — plain statement → mechanism explained simply (with analogy if needed) → concrete example that makes it real.

The goal: a colleague who knows Revit but has never seen this node should finish the paragraph knowing exactly what to feed it and what they'll get back. Technical precision is kept; assumed context is not.

---

## `## Example File` Section

- Single image reference: `![ClassName.MethodName](./FullyQualifiedName_img.jpg)`
- Short name (last two namespace segments) in the alt text brackets
- Full qualified name (without `.md`) in the image path

---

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

---

## Quality Checklist

Before outputting the file, verify:

- [ ] Filename is fully qualified namespace path ending in `.md`
- [ ] Exactly two sections: `## In Depth` and `## Example File`
- [ ] First sentence starts with `This node [verb]`
- [ ] Paragraph is plain prose — no bullets, sub-headers, or bold
- [ ] Concrete example scenario is included in the final 1–2 sentences
- [ ] Image alt text uses the short name (last two segments)
- [ ] Image path uses the full qualified name without `.md`
