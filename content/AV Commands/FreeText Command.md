---
type: AutoCADCommand
commandName: FreeText
blurb: Create MText freely in a functional drawing
aliases:
tags: [AutoCADCommand,unreviewed]
cmdAliases: 
  - "FText"
categories: [Text]
dwgtypes: 
  - "[[Any Drawing]]"
---
# FreeText
Create MText freely in a functional drawing



## Use
		It may be necessary to create text.  I find the text commands to be a little annoying, and remembering text heights sucks a lot.
		[[FreeText command|FreeText]] aims to simplify the creation of MText entities in our drawings.


## Procedure
		
			
				- {{headerLink(text:Define the bounding box of the text|id:ftextgetpts)}}
				- {{headerLink(text:Select the justification for the text|id:ftextjust)}}
				- {{headerLink(text:Provide the text|id:ftexttext)}}
			
		

		### Define the bounding box of the text
				You will be presented with the following prompt:
				<span class=cmdPrompt>Specify the text box:</span>
				Pick a rectangle defining the boundary of the text.  Press <span class=keyboardKey>Escape</span> to cancel.
		

		### Select the justification for the text
				![[FreeText-Justification-Dialog.png|FloatRight]]
				Select a justification setting from the dialog.
				Simply click the button that represents your desired justification.

				Press the <span class=cmdDialogButton>Cancel</span> button to cancel from the command.
		

		### Provide the text
				Provide the contents of the text within the text editor interface which will appear.
				Text may be edited as you see fit.
		

		[[FreeText command|FreeText]] will create a piece of multi-line text on the layer "AVG_Equip_Text".
		This object can be copied, moved, edited, deleted, and otherwise handled like a normal AutoCAD object,
		because it is.
