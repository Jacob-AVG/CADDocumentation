---
type: AutoCADCommand
commandName: LimBox
blurb: User selects objects, a box is drawn using the limits of the objects
aliases:
  - LimBox
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - ObjectAnalysis
dwgtypes:
  - "[[Any Drawing]]"
---
# LimBox
User selects objects, a box is drawn using the limits of the objects



## Use
		Designed specifically for laser-cutting scenarios where it is vital to know the absolute limits of a given selection of elements.
		The generated rectangle is run on the laser in test mode to ensure that the elements will fit on the material being used.
		
		You can also use this command to find the geometric center of a given selection of elements, which can be used to center things on layouts, or whatever.



## Procedure
		![[LimBox.png|FloatRight]]
		<span class=cmdPrompt>Select objects to create a LimBox around:</span><span class=cmdPrompt>Select objects:</span>
				Select the objects you want to know the limits of.
		
		
		The selected objects will be analyzed to figure out their collective limits in space, then a polyline will be drawn on the laser testing layer.
