---
type: AutoCADCommand
commandName: PanUpSmall
blurb: Pan Up Small
aliases: [PanUpSmall]
tags: [AutoCADCommand,unreviewed]
cmdAliases: 
  - "PUS"
categories: [View, Panning]
dwgtypes: 
  - "[[Any Drawing]]"
---
# PanUpSmall
Pan Up Small



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		[[PanUpSmall command|PanUpSmall]] pans the current view up by the small vertical panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When [[PanUpSmall command|PanUpSmall]] is run, the current view will be immediately panned up.
		The default small vertical panning distance is 30 units, or the default vertical distance between adjacent [[PutFrames command|functional frames]].
		The default value can be changed using [[PanSetup command|PanSetup]].
