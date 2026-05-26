---
type: AutoCADCommand
commandName: CloneGear
blurb: Clone an existing functional gear block
aliases:
  - CloneGear
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CloneGear
Clone an existing functional gear block



## Use
		Create an exact copy of an existing piece of functional gear, with changes to the header.



## Procedure
		
			- Select a piece of functional gear to be cloned
			- Specify new header information
			- Place the new block in the drawing
			- Make any required additional changes to the new block and push it to the library
		
		
		
		
		### Select a piece of functional gear to be cloned
				<span class=cmdPrompt>Select the gear to clone:</span> - Select the piece of gear which you would like to create a copy of.
				This must be a functional gear block which was originally created with [[CloneGear command|CloneGear]].
		
		
		### Specify new header information
				![[MakeGearDialog1.png|FloatRight]]
				The [[MakeGear command|MakeGear]] dialog will be displayed, showing the information of the selected block.
				Provide new information, and click <span class=cmdDialogButton>OK</span>.  If you provide information for a block which already exists, you will be asked if you want to redefine.
				You can create an attributed block from a non-attributed block, and vice-versa.
		
		
		### Place the new block in the drawing
				<span class=cmdPrompt>Insertion point for gear:</span> Upon accepting the new information, place the new block into the drawing.
		
		
		### Make any required additional changes to the new block and push it to the library
				![[CloneGearReminder.png|FloatRight]]
				The newly created block exists in the current drawing, and has also been [[PushGear command|pushed]] to the library.
				However, if you make changes to the block (using **BlockEditor** you will need to manually [[PushGear command|push]] the block.
		


### Things you can do to functional gear
		
			- [[MakeGear command|Create]] new functional gear.
			- [[PutGear command|Put]] the gear into a functional drawing.
			- [[FlipGear command|Flip]] the gear horizontally, to swap inputs and outputs.
			- [[PushGear command|Push]] the gear back to the library, after making changes to the block.
			- Compile a [[GearLister command|list]] of selected gear.
		
