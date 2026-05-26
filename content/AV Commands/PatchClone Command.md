---
type: AutoCADCommand
commandName: PatchClone
blurb: Clone a patchbay block
aliases:
  - PatchClone
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchClone
Clone a patchbay block



## Use
		Patchbays are created as blocks.
		If you copy a patchbay block, and attempt to [[PatchLabel command|label]] it,
		any changes you make to the new patchbay will affect the old patchbay as well.  That's how blocks work.
		In order to copy the patchbay and create a new patchbay, you would have to copy the block definition and save it as a new block.
		[[PatchClone command|PatchClone]] allows you to very quickly create a clone of a patchbay.


## Procedure
		
			
				- {{headerLink(text:Select the panel to clone|id:patchcloneselect)}}
				- {{headerLink(text:Provide a new name|id:patchclonenewname)}}
			
		
		
		<span class=cmdPrompt>Select the panel to clone:</span>Select a patchbay created with [[PatchNew command|PatchNew]].
		

		### Provide a new name
				![[PatchRename-Dialog.png|FloatRight]]
				You will be presented with the Patchbay Renamer dialog.

				<span class=cmdDialog>Old Name</span>Displays the name of the selected patchbay block.
				

				<span class=cmdDialog>Row 1 Tag</span> & <span class=cmdDialog>Row 2 Tag</span>
						Provide new tags	to compose a new block name.
						The new block name must be a unique block name in the current drawing.
				
				
				<span class=cmdDialog>New Name</span>Displays the newly composed block name.
				

				<span class=cmdDialogButton>OK</span>Accept the new name, clone the selected patchbay and name it according to the new name.
				

				<span class=cmdDialogButton>Cancel</span>Cancel the command, don't clone any patchbays.
				
						
		


### Things you probably want to do to the patchbay
		
			
				- [[PatchNew command|PatchNew]] - {{cmdDesc(cmdName:PatchNew)}}
				- [[PatchNormConfig command|PatchNormConfig]] - {{cmdDesc(cmdName:PatchNormConfig)}}
				- [[PatchLabConfig command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchRename command|PatchRename]] - {{cmdDesc(cmdName:PatchRename)}}
				- [[PatchLabel command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchClear command|PatchClear]] - {{cmdDesc(cmdName:PatchClear)}}
				- [[PatchExtractStrips command|PatchExtractStrips]] - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
