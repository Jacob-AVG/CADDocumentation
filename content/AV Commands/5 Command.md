---
type: AutoCADCommand
commandName: "5"
blurb: Detl5 layer control
aliases: [5]
tags: [AutoCADCommand]
cmdAliases:
categories: [Layer]
dwgtypes:
  - "[[Any Drawing]]"
---
s# 5
Detl5 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[5 Command|5]] activates the layer "Detail - 5", a blue detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 5".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 5" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```