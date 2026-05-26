---
type: AutoCADCommand
commandName: AA
blurb: Set "Alert" Current (and take stuff)
aliases: [AA]
tags: [AutoCADCommand]
cmdAliases:
categories: [Layer]
dwgtypes:
  - "[[Any Drawing]]"
---
# AA
Alert layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[AA]] activates the layer "AV_Alert", a yellow notation layer.

---
## Procedure
Immediately upon running this command, your current layer will be set to "AV_Alert".
If you have objects selected when you start the command, those objects will also be sent to the "AV_Alert" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```