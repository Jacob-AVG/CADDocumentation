---
type: AutoCADCommand
commandName: PatchNew
blurb: Create a new patchbay block
aliases:
  - PatchNew
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchNew
Create a new patchbay block



{{helpNode(
	header:## Procedure|
	contents:

		
			
				- Define the patchbay in the {{headerLink(text:New Patchbay dialog|id:newpbdlg)}}.
				- {{headerLink(text:Place the patchbay|id:pbplace)}} in modelspace.
				- Do {{headerLink(text:other things|id:otherthings)}} to the newly placed patchbay.
			
		
  			
	  	{{helpNode(
	  		header:### The New Patchbay dialog|
	  		id:newpbdlg|
	  		contents:
	  			![[PatchNew-Dialog.png|FloatRight]]


	  			{{helpNode(
	  				header:<span class=cmdDialog>Signal</span>|
	  				contents:Select either "Audio" or "Video" signal.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Type</span>|
	  				contents:
	  					With Audio, select either "Longframe" or "Bantam".
	  					With Video, "Standard" is the only option.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>RU</span>|
	  				contents:Specify the height of the patchbay, in standard rack units.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog># of Positions</span>|
	  				contents:Specify the number of patch positions you would like.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Spacing</span>|
	  				contents:When configuring an Audio patchbay with Bantam connectors,
	  							the spacing of the patch positions can be either "Even",
	  							or "Stereo", where they are grouped in pairs.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Rear Connection</span>|
	  				contents:Specify what kind of connection is used on the rear of the patchbay.
	  						Video patchbays always have BNC connectors on the rear.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Start Normals</span>|
	  				contents:Specify how you would like the patchbay to be normalled to start.
	  							This setting can be changed using [[PatchNormConfig command|PatchNormConfig]].
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Row 1 Tag</span> & <span class=cmdDialog>Row 2 Tag</span>|
	  				contents:Provide a label for each row.
	  							These labels will be used on the left and right ends of the label strip of the patchbay.
	  							These labels will also be used in the composition of a block name for the patchbay,
	  							and so must generate a unique block name.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>BName</span>|
	  				contents:Provides a preview of the generated block name for the patchbay block.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialog>Model Number</span>|
	  				contents:Provides an approximate preview of the actual model number for the patchbay as defined.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialogButton>OK</span>|
	  				contents:Accept the settings, and proceed to place the patchbay block in modelspace.
	  			)}}

	  			{{helpNode(
	  				header:<span class=cmdDialogButton>Cancel</span>|
	  				contents:Discard settings, and exit the command without making a patchbay.
	  			)}}
	  					
	  	)}}

	  	{{helpNode(
	  		header:### Place the patchbay|
	  		id:pbplace|
	  		contents:
	  			![[PatchNew-Results.png|FloatRight]]
	  			Upon accepting the settings in the {{headerLink(text:New Patchbay dialog|id:newpbdlg)}},
	  			you will be asked to place the patchbay into modelspace.
	  			Select a location for the bottom-left corner of the block, and it will be created.
	  			Once the block has been placed,
	  			the commands [[PatchNormConfig command|PatchNormConfig]] and [[PatchLabConfig command|PatchLabConfig]] will be run on the new patchbay.
	  	)}}

)}}

{{helpNode(
	header:### Things you probably want to do to the patchbay|
	id:otherthings|
	contents:
		
			
				- [[PatchNormConfig Command|PatchNormConfig]] - {{cmdDesc(cmdName:PatchNormConfig)}}
				- [[PatchLabConfig Command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchClone Command|PatchClone]] - {{cmdDesc(cmdName:PatchClone)}}
				- [[PatchRename Command|PatchRename]] - {{cmdDesc(cmdName:PatchRename)}}
				- [[PatchLabel Command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchClear Command|PatchClear]] - {{cmdDesc(cmdName:PatchClear)}}
				- [[PatchExtractStrips Command|PatchExtractStrips]] - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
)}}
