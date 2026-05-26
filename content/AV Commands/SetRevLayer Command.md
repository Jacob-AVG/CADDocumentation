---
type: AutoCADCommand
commandName: SetRevLayer
blurb: Set a rev layer as the current layer
aliases: [SetRevLayer]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Revisions]
dwgtypes: 
 - "[[Any Drawing]]"
---
# SetRevLayer
Set a rev layer as the current layer



![[SetRevLayer-Dialog.png|FloatRight]]
Select a revision layer for use with [[WRev Command|WRev]],
or create a new numbered revision layer, by clicking <span class=cmdDialogButton>New</span>,
and providing a number in the adjacent field.

Upon clicking <span class=cmdDialogButton>OK</span>, the layer will be set,
and if <span class=cmdDialog>Freeze other rev layers</span> is checked,
all other "AVG_REV_#" layers will be frozen.
