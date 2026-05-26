---
type: AutoCADCommand
commandName: FixBadScaledBlocks
blurb: Locate and fix all functional blocks, bubbles, and devices which are not scaled uniformly
aliases:
  - FixBadScaledBlocks
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cleanup
  - Alignment
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# FixBadScaledBlocks
Locate and fix all functional blocks, bubbles, and devices which are not scaled uniformly



## Use
		When analysing functional drawings, and specifically when associating device blocks to location boxes and the functional gear within,
		AutoCAD must figure out what objects intersect with what other objects.
		There is a built-in method on all objects in AutoCAD which allows them to report this information programatically,
		however, if the object is a block, and it's been scaled non-uniformly (scaleX != scaleY != scaleZ), this method crashes, and the analysis fails.
		For this reason, device blocks, functional gear, and bubbles which have been scaled non-uniformly need to be found and fixed.
		{{note(text:Mirroring a block will cause it to become non-uniformly scaled.)}}



## Procedure
		<span class=cmdPrompt>Select objects:</span> Select the objects you want to fix, or type "All".
		All non-uniformly scaled blocks will have all of their scales set to 1.0.
