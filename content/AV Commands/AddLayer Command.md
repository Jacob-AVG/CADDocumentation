---
type: AutoCADCommand
commandName: AddLayer
blurb: Add a currently frozen or off layer to the visible set
aliases:
  - AddLayer
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Layer
dwgtypes:
  - "[[Any Drawing]]"
---
# AddLayer
Add a currently frozen or off layer to the visible set


---
## Use
It is only a matter of time before you find yourself wanting to see something on a hidden layer, but you don't remember the name of the layer.
[[AddLayer Command|AddLayer]] allows you to select objects from hidden layers in order to have those layers made visible.

---
## Procedure
Upon launching [[AddLayer Command|AddLayer]], all frozen and off layers will be shown.
Select the objects whose layers you want made visible, and press <span class=keyboardKey>Enter</span>.
The selected objects' layers will be made visible.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```
