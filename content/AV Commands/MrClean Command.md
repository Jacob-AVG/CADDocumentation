---
type: AutoCADCommand
commandName: MrClean
blurb: Clean a drawing, explode all, purge, etc
aliases: [MrClean]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Cleanup, Sterilization]
dwgtypes: 
  - "[[Any Drawing]]"
---
# MrClean
Clean a drawing, explode all, purge, etc



Sometimes, we receive a request to have our drawings sent to others.
We don't want to send them our layers or blocks, so it would be nice to be able to clean out the drawing.

The following steps are taken immediately upon starting [[MrClean Command|MrClean]]:

- For each layout, and ModelSpace:
	
		- For each object:
			
				- Set the object's colour to "ByLayer".
				- Set the object's layer to "0".
				- If the object is a block, explode the block and clean each of the sub-objects.
				- If the object is a polyline, explode it to lines.
			
		
	

- Purge all unused elements from the drawing.  Twice.



The end goal is that all objects in the drawing will be on layer "0", everything's colour set to ByLayer, no blocks or polylines exist in the block.

Upon completion, you will get an alert that says "Mr Clean has finished his work".
