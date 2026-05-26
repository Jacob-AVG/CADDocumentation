---
type: AutoCADCommand
commandName: FixBrokenCable
blurb: Allow the user to fix a \"broken\" smart cable that used to go through a bubble, and who's partner has been deleted
aliases:
  - FixBrokenCable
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
# FixBrokenCable
Allow the user to fix a \"broken\" smart cable that used to go through a bubble, and who's partner has been deleted



## Use
		Functional cables which have traversed a functional reference bubble are composed of two separate polyline objects.
		If one of those polylines is deleted, the other polyline is left with an association to a deleted object, and that cable is considered "broken", and will not label properly.
		
		The command [[FindBrokenCables command|FindBrokenCables]] allows the user to find and mark all "broken" cables.
		The command [[FixBrokenCables command|FixBrokenCables]] allows the user to link existing cables together to fix the broken association.
		



## Procedure
		<span class=cmdPrompt>Select the broken cable to fix:</span> Select a broken cable which has lost its link.
		<span class=cmdPrompt>Select the other cable to link:</span> Select another broken cable to link to the first.
		The two selected cables will now be linked, as if they had been drawn together in the first place.
