---
type: AutoCADCommand
commandName: PatchClear
blurb: Clear the labels from a patchbay block
aliases:
  - PatchClear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchClear
Clear the labels from a patchbay block



## UseIt may be necessary to delete all labels on a patchbay,
				especially after using [[PatchClone command|PatchClone]].

			[[PatchClear command|PatchClear]] will clear a patchbay block.


## Procedure
		<span class=cmdPrompt>Select the panel to clear:</span>Select a panel created with [[PatchNew command|PatchNew]],
			and all labels will be immediately deleted from the panel.
		


### Things you probably want to do to the patchbay
		
			
				- [[PatchNew command|PatchNew]] - {{cmdDesc(cmdName:PatchNew)}}
				- [[PatchNormConfig command|PatchNormConfig]] - {{cmdDesc(cmdName:PatchNormConfig)}}
				- [[PatchLabConfig command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchClone command|PatchClone]] - {{cmdDesc(cmdName:PatchClone)}}
				- [[PatchRename command|PatchRename]] - {{cmdDesc(cmdName:PatchRename)}}
				- [[PatchLabel command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchExtractStrips command|PatchExtractStrips]] - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
