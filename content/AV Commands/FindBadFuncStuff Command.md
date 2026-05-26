---
type: AutoCADCommand
commandName: FindBadFuncStuff
blurb: Locate and mark all functional blocks and bubble blocks that are \"Off the grid\"
aliases:
  - FindBadFuncStuff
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
# FindBadFuncStuff
Locate and mark all functional blocks and bubble blocks that are \"Off the grid\"



## Use
		All functional blocks, bubbles, and cables should be placed onto a grid point.
		This ensures that all functional elements will line up no matter what.
		It also greatly reduces the amount of uncertainty, and therefore fuzzy code required to decide that a cable hits a specific piece of gear, for example.
		
		
		{{note(text:If you use [[PutGear command|PutGear]], [[Bubbler command|Bubbler]] and the built-in bubbling commands in [[SingleCable command|SingleCable]] & [[MultiCable command|MultiCable]], no functional elements should ever be off the grid.	Stretching, moving, and copying elements is another likely source of off-the-grid-ness, and can be avoided by ensuring that GridSnap <span class=keyboardKey>F9</span> is on at all times when dealing with functional elements.)}}



## Procedure
		![[FindBadFuncStuff.png|FloatRight]]
		[[FindBadFuncStuff command|FindBadFuncStuff]] will locate all functional blocks and bubbles which are currently not on a grid point, and mark them with revclouds.  The revclouds will be created on the layer "AVG_BadGearCheck".
		You probably want to [[FixBadFuncStuff command|fix]] the gear.
		
