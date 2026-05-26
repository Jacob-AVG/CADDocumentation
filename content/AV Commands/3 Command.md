---
type: AutoCADCommand
commandName: "3"
blurb: Detl3 layer control
aliases: [3]
tags: [AutoCADCommand]
cmdAliases:
categories: [Layer]
dwgtypes:
  - "[[Any Drawing]]"
---
# 3
Detl3 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[3 Command|3]] activates the layer "Detail - 3", a green detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 3".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 3" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```