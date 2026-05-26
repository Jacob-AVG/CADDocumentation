---
type: AutoCADCommand
commandName: DeLoop
blurb: Remove all filleting and intesection loops from a selection of cables
aliases:
  - DeLoop
tags:
  - AutoCADCommand
cmdAliases:
  - DLOOP
categories:
  - Cable
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# DeLoop
Remove all filleting and intesection loops from a selection of cables


---
## Use
![[CablesLooped.png|FloatRight]][[Functional Cable|Cables]] are drawn as polylines without any fillets on the corners, as they are easier to work with, stretch, etc, if they are composed of only straight lines.		However, when it comes time to print the functional drawing, it looks nicer if the cables have filleted corners, and also that the cables appear to jump over each other where they cross.		After the cables have been looped, it may be necessary to make some changes, and that's easier if the cables don't have loops.  This can be accomplished by running the command [[DeLoop Command|DeLoop]]
![[CablesUnlooped.png|FloatRight]]


---
## Procedure
<span class=cmdPrompt>Select objects:</span> Select the cables that you want to have de-looped.
The [[DeLoop Command|DeLoop]] command doesn't need to analyze cables against each other, so selecting more cables won't cause the command to take longer.

[[DeLoop Command|DeLoop]] is the opposite of the command [[LOOP Command|LOOP]]
