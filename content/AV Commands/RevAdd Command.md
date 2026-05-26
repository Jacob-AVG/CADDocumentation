---
type: AutoCADCommand
commandName: RevAdd
blurb: Push rev info into all layouts in this drawing
aliases: [RevAdd]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Revisions]
dwgtypes: 
 - "[[Any Drawing]]"
---
# RevAdd
Push rev info into all layouts in this drawing



## Procedure
![[RevAdd-Dialog.png|FloatRight]]
Provide a revision number and an issue.
Provide a date in the format "MM/DD/YY",
or click the calendar button to select a date.
Upon clicking <span class=cmdDialogButton>OK</span>,
a revision block will be placed above the last one on each layout in the current drawing.

![[RevAdd-Results.png|FloatLeft]]
