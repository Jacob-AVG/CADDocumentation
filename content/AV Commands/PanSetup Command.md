---
type: AutoCADCommand
commandName: PanSetup
blurb: Set up the semi-auto pan distances
aliases: [PanSetup]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [View, Panning]
dwgtypes: 
  - "[[Any Drawing]]"
---
# PanSetup
Set up the semi-auto pan distances



## Use
		Panning around functional drawings, especially larger projects, can be confusing and time consuming.
		There are a number of {{categoryLink(category:Panning)}} tools which can simplify this process, and [[PanSetup command|PanSetup]] is where the panning distances are set up.



## Procedure
		At each prompt, set the distance by either typing it at the prompt, or picking points in modelspace,
		or press <span class=keyboardKey>Enter</span> to accept the previous setting:
		
			- <span class=cmdPrompt>Specify the small horizontal pan distance or <34>:</span>
			- <span class=cmdPrompt>Specify the large horizontal pan distance or <170>:</span>
			- <span class=cmdPrompt>Specify the small vertical pan distance or <30>:</span>
			- <span class=cmdPrompt>Specify the large vertical pan distance or <150>:</span>
		
		
		The distances set in [[PanSetup command|PanSetup]] are used in the {{categoryLink(category:Panning)}} tools.
