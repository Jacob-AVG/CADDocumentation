---
type: AutoCADCommand
commandName: PullGear
blurb: Update a functional block from the source drawing
aliases:
  - PullGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PullGear
Update a functional block from the source drawing

---
## Use
In AutoCAD, a block is resident to a specific drawing, meaning that changes made to the block in a drawing are not reflected in other instances of the block in other drawings, or in the source drawing.
[[PullGear Command|PullGear]] allows you to update a local functional gear block definition to match the library definition.
[[PullGear Command|PullGear]] is effectively the opposite of [[PushGear Command|PushGear]].

---
## Procedure
---

### Select the gear to update from the library
Select a piece of functional gear that you want updated.

The selected functional block will be updated to match the library definition, and if there are more than 1 instance of the selected block in the current drawing,	you will be presented with the marking dialog:

---
### The marking dialog
![[PullGearConfirmation.png]]
If you opt to mark the blocks,	each instance of the affected block will be enclosed within a revcloud on the layer "AV_BadGearCheck".
