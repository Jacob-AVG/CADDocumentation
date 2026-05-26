---
type: AutoCADCommand
commandName: PutIcon
blurb: Select and insert functional icon
aliases:
  - PutIcon
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - PI
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PutIcon
Select and insert functional icon




![[PutIconDialog.png|FloatRight]]
Select an icon from the list.
Upon clicking the <span class=cmdDialogButton>OK</span> button, you will be able to place the selected icon into your drawing.
The block will be placed on the layer "AVG_Equipment"


## Why the heck does this exist?
[[PutIcon Command|PutIcon]] was originally intended to be a way of inserting icons with the gear during [[PutGear Command|PutGear]],
ensuring a certain proximity between the gear and icon.  The original intent was that the icon blocks would be graphical representations of the actual objects, such as cameras, projectors, etc.
This would ensure that the functional blocks always follow the same pattern, and nobody is trying to put connectors on the side of graphical touch panel blocks and pass them off as gear blocks.
