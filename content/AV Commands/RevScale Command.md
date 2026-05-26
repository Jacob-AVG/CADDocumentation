---
type: AutoCADCommand
commandName: RevScale
blurb: Set the revision scale
aliases: [RevScale]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Revisions]
dwgtypes: 
 - "[[Any Drawing]]"
---
# RevScale
Set the revision scale



![[RevScale-Dialog.png|FloatRight]]
Sets the scale for [[WRev Command|WRev]] clouds.


{{warning(text:Setting the revscale is very important,
ESPECIALLY IN PLAN DRAWINGS, because if the scale is 1,
and you are in a metric plan, where the bubble is thousands of units large,
the function that divides the generated box shits the bed.  Your drawing WILL crash!)}}
