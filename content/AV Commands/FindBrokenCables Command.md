---
type: AutoCADCommand
commandName: FindBrokenCables
blurb: Find smart cables that go through bubbles, but whose partner has been deleted
aliases:
  - FindBrokenCables
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cable
  - Cleanup
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# FindBrokenCables
Find smart cables that go through bubbles, but whose partner has been deleted



## Use
		Functional cables which have traversed a functional reference bubble are composed of two separate polyline objects.
		If one of those polylines is deleted, the other polyline is left with an association to a deleted object, and that cable is considered "broken", and will not label properly.
		
		The command [[FindBrokenCables command|FindBrokenCables]] allows the user to find and mark all "broken" cables.



## Procedure
		![[FindBrokenCablesDialog.png|FloatLeft]]
		![[FindBrokenCablesResult.png|FloatRight]]
		[[FindBrokenCables command|FindBrokenCables]] will report on the number of broken cables which were located in the current drawing.
		The broken cables will be outlined with a polyline on the layer "AVG_BadGearCheck".  All objects on 
		You probably want to [[FixBrokenCable command|fix]] the broken cables.

