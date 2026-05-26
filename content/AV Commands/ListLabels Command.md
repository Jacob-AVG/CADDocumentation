---
type: AutoCADCommand
commandName: ListLabels
blurb: List all used labels in drawing
aliases:
  - ListLabels
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - DataDump
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# ListLabels
List all used labels in drawing


Even though the [[Labels Command|Labels]] tool can automatically avoid duplicates,
It may be useful to know what ranges of labels have or haven't been used.
**ListLabels** collects a list of all used labels found in the current drawing,
exports them to a text document, and opens it.
