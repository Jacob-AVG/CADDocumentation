---
type: AutoCADCommand
commandName: PatchNormConfig
blurb: Configure the normals in a patchbay block
aliases:
  - PatchNormConfig
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Patchbay
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PatchNormConfig
Configure the normals in a patchbay block



{{helpNode(
	header:## Use|
	contents:It may be necessary to alter the normal setup for a patchbay.
			[[PatchNormConfig Command|PatchNormConfig]] allows you to change the normal setting for each position on the patchbay,
			and have the block update to display the new settings.
			
)}}

{{helpNode(
	header:## Procedure|
	contents:
		
			
				- Select a patchbay block created using [[PatchNew Command|PatchNew]].
				- Define the normal settings in the normals dialog.
			
		

		{{helpNode(
			header:### The normals dialog|
			id:normconfigdlg|
			contents:
				![[PatchNormConfig-Dialog.png|FloatRight]]

				{{helpNode(
					header:<span class=cmdDialog>None</span> / <span class=cmdDialog>Half</span> / <span class=cmdDialog>Full</span>|
					contents:
						Select the normal setting for each position in the patchbay.
						Select from the following:
		  				<dl>
		  					<dt>None</dt>
		  					<dd>No connection between the top and bottom connector.</dd>

		  					<dt>Half-Normal</dt>
		  					<dd>The top and bottom connectors are connected,
		  					unless a patch cable is plugged into the bottom connector.</dd>

		  					<dt>Full-Normal</dt>
		  					<dd>The top and bottom connectors are connected,
		  					regardless of patch cables plugged into either connector.</dd>
		  				</dl>
		  		)}}

		  		{{helpNode(
		  			header:<span class=cmdDialog>Cascade</span>|
		  			contents:If this is checked, setting a normal will cause the same normal setting to be set in the next position,
		  			all the way down the row.
		  			If you previously set one of the normals later in the row, the cascade will only flow until it hits that position.
		  			Cascade is the easiest way of changing a large number of normals at once.
		  		)}}

		  		{{helpNode(
		  			header:<span class=cmdDialogButton>OK</span>|
		  			contents:Accept the new normal settings, apply them to the patchbay block, and update its visuals.
		  		)}}

		  		{{helpNode(
		  			header:<span class=cmdDialogButton>Cancel</span>|
		  			contents:Discard any changes to the normal settings, exit the command.
		  		)}}
		)}}

		![[PatchNormConfig-Results.png|FloatRight]]
		Upon accepting the normal settings, the block will be updated to reflect the new settings.
)}}


{{helpNode(
	header:### Things you probably want to do to the patchbay|
	id:otherthings|
	contents:
		
			
				- [[PatchNew Command|PatchNew]] - {{cmdDesc(cmdName:PatchNew)}}
				- [[PatchLabConfig Command|PatchLabConfig]] - {{cmdDesc(cmdName:PatchLabConfig)}}
				- [[PatchClone Command|PatchClone]] - {{cmdDesc(cmdName:PatchClone)}}
				- [[PatchRename Command|PatchRename]] - {{cmdDesc(cmdName:PatchRename)}}
				- [[PatchLabel Command|PatchLabel]] - {{cmdDesc(cmdName:PatchLabel)}}
				- [[PatchClear Command|PatchClear]] - {{cmdDesc(cmdName:PatchClear)}}
				- [[PatchExtractStrips Command|PatchExtractStrips]] - {{cmdDesc(cmdName:PatchExtractStrips)}}
			
		
)}}
