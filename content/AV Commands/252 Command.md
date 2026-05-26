---
type: AutoCADCommand
commandName: "252"
blurb: Change the selected object's layer to colour 252
aliases: 
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Layer
dwgtypes:
  - "[[Any Drawing]]"
---
# 252
Change the selected object's layer to colour 252

---
## Use
You may want to change a layer's colour to 252, a light grey.

---
## Procedure
Upon launching [[252 Command|252]], you will be asked to select objects whose layer's colour you want changed to 252.
If there is an active selection when the command is launched, it will be used instead of asking for a new selection.

Regardless of how the selection is obtained, each selected object's layer's colour will be changed to 252

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```