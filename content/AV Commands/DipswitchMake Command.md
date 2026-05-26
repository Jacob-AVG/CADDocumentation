---
type: AutoCADCommand
commandName: DipswitchMake
blurb: Create dipswitch block
aliases:
  - DipswitchMake
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - DipMake
categories: 
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# DipswitchMake
Create dipswitch block



## Use
		You may need to specify dipswitch settings for specific pieces of gear.
		[[DipswitchMake command|DipswitchMake]] allows for the creation of a dipswitch detail, and allows you to set the switch positions.



## Procedure
		
			- Supply a name for the detail, and specify how many ports or switches you need
			- Set the switch positions, and customize labelling
			- Place the dipswitch block in your drawing
		
		
		
		### Supply a name for the detail, and specify how many ports or switches you need
				![[DipSwitchMakeDialog1.png|FloatRight]]
				Supply a name, and specify how many ports you require.
				The name will appear above the dipswitch block, and will be used in the generated block name.
				
		
		
		### Set the switch positions, and customize labelling
				![[DipSwitchMakeDialog2.png|FloatRight]]
				After the name and number of ports have been specified, you will be presented with a slightly different version of the [[DipSwitchEdit command|DipSwitchEdit]] dialog.
				Here, you can change the labels for each port and the labels for "ON" and "OFF".  These labels can only be changed in this dialog.
				If the dipswitch block is copied, and [[DipSwitchEdit command|edited]], it will keep the same label options as the parent block.
				The dipswitch settings can also be changed from this dialog.
				Upon clicking <span class=cmdDialogButton>OK</span>, you will proceed to placing the block.
		
		
		### Place the dipswitch block in your drawing
				![[DipSwitchBlock.png|FloatRight]]
				The block will be created, and you will be asked to place it into the drawing.
				The block will be named "WB - DipSwitch - NAME-P-BIT", where NAME is the provided name, P is the number of ports, and BIT is a bitcode translation of the dipswitch settings.
				The block created with the dialog above is called "WB - DipSwitch - CTX-8000-8-100".
		
		
		You will likely need to [[DipSwitchEdit command|edit]] the dipswitch blocks.
