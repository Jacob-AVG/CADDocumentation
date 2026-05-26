---
type: AutoCADCommand
commandName: PatchManager
blurb: Display a modeless dialog with patchbay launching buttons
aliases:
  - PatchManager
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchManager
Display a modeless dialog with patchbay launching buttons



{{helpNode(
	header:## Use|
	contents:
		
		In order to simplify in the creation of audio or video patchbay labels,
		the PatchManager commands can create patchbay blocks, and label them.

		These commands are currently configured to work with <a href="http://whirlwindusa.com/catalog/patch-bays-and-punch-panels/audio/adc-pro-patch-patchbays">ADC</a> patchbays.
)}}

{{helpNode(
	header:### The PatchManager dialog|
	contents:
		![[PatchManager-Dialog.png|FloatRight]]
		Displays a floating dialog that contains buttons which launch the {{categoryLink(category:Patchbay)}} commands.
		Click any of the follwing buttons to get to the panel command:

		{{helpNode(
			header:{{button(text:New Patch Panel|
			contents:{{cmdDesc(cmdName:PatchNew)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Configure Patch Normals|
			contents:{{cmdDesc(cmdName:PatchNormConfig)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Configure Patch Labels|
			contents:{{cmdDesc(cmdName:PatchLabConfig)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Clone Patch Panel|
			contents:{{cmdDesc(cmdName:PatchClone)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Rename Patch Panel|
			contents:{{cmdDesc(cmdName:PatchRename)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Label Patch|
			contents:{{cmdDesc(cmdName:PatchLabel)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Clear Labelling|
			contents:{{cmdDesc(cmdName:PatchClear)}}
		)}}
		
		{{helpNode(
			header:{{button(text:Extract Label Strips|
			contents:{{cmdDesc(cmdName:PatchExtractStrips)}}
		)}}
	)}}
