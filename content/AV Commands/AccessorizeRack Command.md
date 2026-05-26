---
type: AutoCADCommand
commandName: AccessorizeRack
blurb: Add accessories to a rack - Not exactly working
aliases:
  - AccessorizeRack
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Rack
  - Unfinished
dwgtypes:
  - "[[AV-400 - Rack]]"
---
# AccessorizeRack
Add accessories to a rack - Not exactly working

---
## Use
Allows you to add accessories to a [[MakeRack Command|rack]].

---
## Procedure
This command really doesn't work, but if it did, it would do the following:
-  Select a rack block created using [[MakeRack Command|MakeRack]]
	- A dialog would appear, giving you choices about the types of accessories might make sense to add to the selected rack.
	- You would select the desired accessory types, assign any necessary options, and add the accesory to the rack.
	- Placed accessories would be shown either graphically, or just with a leader and some text.
	- [[RackLister Command|RackLister]] would be able to extract the accessories from the rack.

---
## Related Commands
```dataview
LIST FROM "AutoCAD Command Reference" where contains(categories, this.categories[0])
```