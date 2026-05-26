---
type: AutoCADCommand
commandName: PatchRename
blurb: Rename a patchbay block
aliases:
  - PatchRename
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchRename
Rename a patchbay block



{{helpNode(
	header:## Use|
	contents:
		Patchbays are created as blocks.
		The name of each patchbay block can be changed using the built-in AutoCAD command [[rename command|rename]],
		however, because of the way the blocks are created and managed, its not a good idea to use that command.
		[[PatchRename Command|PatchRename]] allows you to rename a patchbay.
)}}

{{helpNode(
	header:## Procedure|
	contents:
		
			
				- {{headerLink(text:Select the panel to rename|id:patchrenameselect)}}
				- {{headerLink(text:Provide a new name|id:patchrenamenewname)}}
			
		
		
		{{helpNode(
			header:<span class=cmdPrompt>Select the panel to rename:</span>|
			id:patchrenameselect|
			contents:Select a patchbay created with [[PatchNew Command|PatchNew]].
		)}}

		{{helpNode(
			header:### Provide a new name|
			id:patchrenamenewname|
			contents:
				![[PatchRename-Dialog.png|FloatRight]]
				You will be presented with the Patchbay Renamer dialog.

				{{helpNode(
					header:<span class=cmdDialog>Old Name</span>|
					contents:Displays the name of the selected patchbay block.
				)}}

				{{helpNode(
					header:<span class=cmdDialog>Row 1 Tag</span> & <span class=cmdDialog>Row 2 Tag</span>|
					contents:
						Provide new tags	to compose a new block name.
						The new block name must be a unique block name in the current drawing.
				)}}
				
				{{helpNode(
					header:<span class=cmdDialog>New Name</span>|
					contents:Displays the newly composed block name.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>OK</span>|
					contents:Accept the new name, rename the selected patchbay.
				)}}

				{{helpNode(
					header:<span class=cmdDialogButton>Cancel</span>|
					contents:Cancel the command, don't rename the patchbay.
				)}}
						
		)}}
)}}


{{helpNode(
	header:### Things you probably want to do to the patchbay|
	id:otherthings|
	contents:
		
			
				- [[PatchNew Command|PatchNew]] - {{cmdDesc(cmdName:PatchNew)}}
				- [[PatchNormConfig Command|PatchNormConfig]] - {{cmdDesc(cmdName:PatchNormConfig)}}
				- [[PatchLabConfig Command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchClone Command|PatchClone]] - {{cmdDesc(cmdName:PatchClone)}}
				- [[PatchLabel Command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchClear Command|PatchClear]] - {{cmdDesc(cmdName:PatchClear)}}
				- [[PatchExtractStrips Command|PatchExtractStrips]] - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
)}}
