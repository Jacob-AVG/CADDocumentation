---
type: AutoCADCommand
commandName: ConnStretch
blurb: Move some stuff by a set number of connector spaces
aliases:
  - ConnStretch
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Connectors
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# ConnStretch
Move some stuff by a set number of connector spaces



## Use
		Due to the fact that functional drawings are drawn on a grid, and that many tools depend on objects being precisely on the grid,
		working on the grid is a good habit to form.
		[[ConnStretch command|ConnStretch]] allows you to stretch drawing elements up or down by a set number of connector spaces,
		which could simplify the process of shifting things around on a drawing.



## Procedure
		<span class=cmdPrompt>Select objects:</span> Select some objects that you want to move down.
		<span class=cmdPrompt>How many connectors down:</span> Provide an integer, the number of connector spacings down you want the selected objects to move.
		If you want the objects to move upwards on the page, simply provide a negative number, and the selected objects will move up by the specified number of connector spacings.
		{{note(text:This is actually a stretch command, not a move command, so you are able to select a piece of gear as well as it's cables, and they should all stretch just like when using [[Stretch command|Stretch]].)}}
