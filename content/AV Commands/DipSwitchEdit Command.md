---
type: AutoCADCommand
commandName: DipSwitchEdit
blurb: Edit the current settings of a dipswitch block
aliases:
  - DipSwitchEdit
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - DipEdit
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# DipSwitchEdit
Edit the current settings of a dipswitch block



## Use
		After creation, a [[DipSwitchMake command|dipswitch]] block can be edited using the [[DipSwitchEdit command|DipSwitchEdit]] command.



## Procedure
		<span class=cmdPrompt>Select a dipswitch block to edit:</span> Select an existing dipswitch block to edit.
		![[DipSwitchEditDialog.png|FloatRight]]
		Upon selecting a dipswitch block, the edit dialog will appear.  Set the dipswitch settings.
		Upon clicking <span class=cmdDialogButton>OK</span>, if needed, a new block is created and the existing block will be replaced.
		The dipswitch block naming standard follows that from [[DipSwitchMake command|DipSwitchMake]].
		
		The labels for each port and the labels for "ON" and "OFF" cannot be changed at this point.  These labels can only be changed in the [[DipSwitchMake command|DipSwitchMake]] dialog.
		
