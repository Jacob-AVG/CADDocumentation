---
type: AutoCADCommand
commandName: "6"
blurb: Detl6 layer control
aliases: [6]
tags: [AutoCADCommand]
cmdAliases:
categories: [Layer]
dwgtypes:
  - "[[Any Drawing]]"
---
# 6
Detl6 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[6 Command|6]] activates the layer "Detail - 6", a magenta detailing layer.

---
## Procedure
Immediately upon running this command, your current layer will be set to "Detail - 6".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 6" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```