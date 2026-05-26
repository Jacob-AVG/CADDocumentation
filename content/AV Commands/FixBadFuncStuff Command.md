---
type: AutoCADCommand
commandName: FixBadFuncStuff
blurb: Fix bad blocks and bubbles which are off the grid
aliases:
  - FixBadFuncStuff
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
# FixBadFuncStuff
Fix bad blocks and bubbles which are off the grid



## Use
		All functional blocks, bubbles, and cables should be placed onto a grid point.
		This ensures that all functional elements will line up no matter what.
		It also greatly reduces the amount of uncertainty, and therefore fuzzy code required to decide that a cable hits a specific piece of gear, for example.
		
		
		[[FixBadFuncStuff command|FixBadFuncStuff]] will scan and fix any components so that they are on the grid.
		
		{{note(text:If you use [[PutGear command|PutGear]], [[Bubbler command|Bubbler]] and the built-in bubbling commands in [[SingleCable command|SingleCable]] & [[MultiCable command|MultiCable]], no functional elements should ever be off the grid.	Stretching, moving, and copying elements is another likely source of off-the-grid-ness, and can be avoided by ensuring that GridSnap <span class=keyboardKey>F9</span> is on at all times when dealing with functional elements.)}}



## Procedure
		![[FindBadFuncStuff.png|FloatRight]]
		<span class=cmdPrompt>Select Objects:</span> - Select the objects you want scanned and fixed.
		Any functional component not currently on a gridpoint will be moved to the nearest gridpoint.
