---
type: AutoCADCommand
commandName: "7"
blurb: Detl7 layer control
aliases: [7]
tags: [AutoCADCommand]
cmdAliases:
categories: [Layer]
dwgtypes:
  - "[[Any Drawing]]"
---
# 7
Detl7 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[7 Command|7]] activates the layer "Detail - 7", a white/black detailing layer.

---
## Procedure
Immediately upon running this command, your current layer will be set to "Detail - 7".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 7" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```