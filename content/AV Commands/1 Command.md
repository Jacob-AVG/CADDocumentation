---
type: AutoCADCommand
commandName: "1"
blurb: Detl1 layer control
aliases:
  - "1"
tags:
  - AutoCADCommand
cmdAliases:
categories:
  - Layer
dwgtypes:
  - "[[Any Drawing]]"
dg-publish: true
publish: true
title: "1"
---
# 1
Detl1 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[1 Command|1]] activates the layer "Detail - 1", a red detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 1".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 1" layer.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "CAD Reference/AV Commands"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```