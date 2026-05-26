---
type: AutoCADCommand
commandName: PatchExtractStrips
blurb: Extract label strips from a patchbay block
aliases:
  - PatchExtractStrips
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchExtractStrips
Extract label strips from a patchbay block



## Use
		The entire purpose of creating patchbay blocks in the first place was to generate label strips.
		Those strips would be a pain to attempt to print from within the blocks,
		so [[PatchExtractStrips command|PatchExtractStrips]] was created to make your life easier.


## Procedure

		
			
				- Select the patchbay blocks whose labels you would like extracted.
				- Arrange the extracted label strips and plot them.
			
		

		<span class=cmdPrompt>Select objects:</span>Select one or more patchbays created with [[PatchNew command|PatchNew]],
			and press <span class=keyboardKey>Enter</span>.
		

		### Arrange the extracted label strips and plot themThe selected patchbay blocks will have their label strips extracted and copied out 28.5 units to the right.
						These will now be composed of Polylines and MText entities, which can be moved, copied, and otherwise manipulated.
						Arrange the label strips together, and plot them to paper.
						
		


### Things you probably want to do to the patchbay
		
			
				- [[PatchNew command|PatchNew]] - {{cmdDesc(cmdName:PatchNew)}}
				- [[PatchNormConfig command|PatchNormConfig]] - {{cmdDesc(cmdName:PatchNormConfig)}}
				- [[PatchLabConfig command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchClone command|PatchClone]] - {{cmdDesc(cmdName:PatchClone)}}
				- [[PatchRename command|PatchRename]] - {{cmdDesc(cmdName:PatchRename)}}
				- [[PatchLabel command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchClear command|PatchClear]] - {{cmdDesc(cmdName:PatchClear)}}
			
		
