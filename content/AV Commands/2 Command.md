---
type: AutoCADCommand
commandName: "2"
blurb: Detl2 layer control
aliases:
tags:
  - AutoCADCommand
cmdAliases:
categories:
  - Layer
dwgtypes:
  - "[[Any Drawing]]"
publish: true
---
# 2
Detl2 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[2 Command|2]] activates the layer "Detail - 2", a yellow detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 2".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 2" layer.

---
## Related Commands
```dataview
LIST FROM "CAD Reference/AV Commands" where contains(categories, this.categories[0])
```