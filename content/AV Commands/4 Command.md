---
type: AutoCADCommand
commandName: "4"
blurb: Detl4 layer control
aliases: [4]
tags: [AutoCADCommand]
cmdAliases:
categories: [Layer]
dwgtypes:
  - "[[Any Drawing]]"
---
# 4
Detl4 layer control

---
## Use
It is often useful to be able to quickly and easily change the current layer, or the layer of selected objects.
[[4 Command|4]] activates the layer "Detail - 4", a cyan detailing layer.

---
## Procedure	
Immediately upon running this command, your current layer will be set to "Detail - 4".
If you have objects selected when you start the command, those objects will also be sent to the "Detail - 4" layer.

---
## Related Commands
```dataview
LIST 
FROM "AutoCAD Command Reference" 
WHERE contains(categories, this.categories[0]) AND file.name != this.file.name
```


