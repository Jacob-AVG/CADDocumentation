---
type: AutoCADCommand
commandName: "8"
blurb: Detl8 layer control
aliases: 
tags: [AutoCADCommand]
cmdAliases: 
categories:
  - Layer
dwgtypes:
  - "[[Any Drawing]]"
---
# 8
Detl8 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[8 Command|8]] activates the layer "Detail - 8", a grey detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 8".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 8" layer.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```
