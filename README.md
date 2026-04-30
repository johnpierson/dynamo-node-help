# dynamo-node-help

Claude Code skill for generating DynamoRevit node help documentation.

Produces `.md` files matching the `doc/distrib/NodeHelpFiles/en-US/fallback_docs/` format used in [DynamoRevit](https://github.com/DynamoDS/DynamoRevit).

## Install

```bash
claude plugin install github:johnpierson/dynamo-node-help
```

## Usage

```
/node-help AdvanceSteel.ConnectionAutomation.Nodes.Filter.ByZoneType
```

Or with context:

```
/node-help AnalyticalAutomation.AnalyticalElements.AnalyticalMember.ByPoints — creates an analytical member from two XYZ points
```

With no arguments, the skill will ask for the node name, behavior, and an example scenario before generating.

## Output

The skill outputs:
1. The suggested filename (`FullyQualified.Node.Name.md`)
2. Complete `.md` content ready to place in `fallback_docs/`

It does not write the file — you review and place it.

## Format

Every generated file follows the two-section pattern:

```markdown
## In Depth

This node [does something]. [Behavior details]. [Concrete example scenario].

___
## Example File

![ClassName.MethodName](./FullyQualified.Node.Name_img.jpg)
```
