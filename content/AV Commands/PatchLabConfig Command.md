---
type: AutoCADCommand
commandName: PatchLabConfig
blurb: Configure label options for a patchbay block
aliases:
  - PatchLabConfig
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchLabConfig
Configure label options for a patchbay block



## Use
		Unlike [[PanelManager command|panels]],
		the patchbay labelling system is designed to allow the patchbays to have different number of rows of labels in the label strip.
		[[PatchLabConfig command|PatchLabConfig]] allows this property to be set for a patchbay before it can be labelled.
		


## Procedure
		
			
				- {{headerLink(text:Select the panel to edit label rows|id:patchlabconfigselect)}}
				- {{headerLink(text:Set the label rows in dialog|id:patchlabconfigdlg)}}
			
		

		<span class=cmdPrompt>Select the panel to edit label rows:</span>Select a patchbay created with [[PatchNew command|PatchNew]].
		

		### Set the label rows in dialog
				![[PatchLabConfig-Dialog.png|FloatRight]]

				<span class=cmdDialog># of Label Rows</span>Select the number of label rows you would like in the label strip for the selected patchbay.
				

				<span class=cmdDialogButton>OK</span>Accept the new row setting, and update the patchbay block.
							{{warning(text:Changing the number of rows in a patchbay block which already contains labels,
							will cause those labels to be deleted.)}}
				
					
		


### Things you probably want to do to the patchbay
		
			
				- [[PatchNew command|PatchNew]] - {{cmdDesc(cmdName:PatchNew)}}
				- [[PatchNormConfig command|PatchNormConfig]] - {{cmdDesc(cmdName:PatchNormConfig)}}
				- [[PatchLabConfig command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchClone command|PatchClone]] - {{cmdDesc(cmdName:PatchClone)}}
				- [[PatchRename command|PatchRename]] - {{cmdDesc(cmdName:PatchRename)}}
				- [[PatchLabel command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchClear command|PatchClear]] - {{cmdDesc(cmdName:PatchClear)}}
				- [[PatchExtractStrips command|PatchExtractStrips]] - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
