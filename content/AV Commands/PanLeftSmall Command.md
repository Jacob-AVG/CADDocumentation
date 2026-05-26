---
type: AutoCADCommand
commandName: PanLeftSmall
blurb: Pan Left Small
aliases: [PanLeftSmall]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
  - "PLS"
categories: [View, Panning]
dwgtypes: 
  - "[[Any Drawing]]"
---
# PanLeftSmall
Pan Left Small



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		[[PanLeftSmall command|PanLeftSmall]] pans the current view left by the small horizontal panning distance.
		Originally designed for quickly panning viewports between functional frames.


## Procedure
		When [[PanLeftSmall command|PanLeftSmall]] is run, the current view will be immediately panned left.
		The default small horizontal panning distance is 34 units, or the default horizontal distance between adjacent [[PutFrames command|functional frames]].
		The default value can be changed using [[PanSetup command|PanSetup]].
