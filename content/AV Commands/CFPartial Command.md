---
type: AutoCADCommand
commandName: CFPartial
blurb: Create a partial of a cardframe-style functional block
aliases:
  - CFPartial
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - CardFrame
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CFPartial
Create a partial of a cardframe-style functional block



## Use
		Some larger [[MakeCardFrame command|cardframes]] can exceed the vertical space of a functional frame,
		or paperspace.  [[CFPartial command|CFPartial]] allows for the creation of partial cardframe functional gear blocks from existing complete cardframe functional blocks.
		



## Procedure
		[[CFPartial command|CFPartial]] follows the same procedure, regardless of which frame type you select:
		
			- Select a cardframe.
			- Configure the partial block.
			- Place the new block in the drawing.
		
		
		
		### Select a cardframe
				<span class=cmdPrompt>Select the card frame you would like to create a partial from:</span> - Select an existing cardframe functional block.
				{{note(text:[[CFPartial command|CFPartial]] only works on the following cardframe types:- Biamp Tesira- Crestron DM- Extron XTP- QSC Q-Sys)}}
		
		
		### Configure the partial block
				![[CardFramePartial.png|FloatRight]]
				Select the starting and ending slots.  The slot names should match the selected frame type.
				You can select the same slot for the starting and ending slot, and it will create a partial block with only that single slot in it.
				If "Use Fixed Connectors" is checked, the fixed connectors on the selected frame will be included in the partial block.
				
		
		
		### Place the cardframe block into the drawing
				![[CardFramePartial-Results.png|FloatRight]]
				Upon accepting the selection of cards, specify the location in the drawing where the partial cardframe should go.
				The partial cardframe block will be named "MANU ~ MODEL Frame #-PARTIAL-S#-E#", where MANU is the manufacturer, MODEL is thecardframe name, # is an auto-incremented number, S# is the starting card location, and E# is the ending card location.
				If the partial is to include the fixed connectors, the block name will include "-F" at the end.
				
				The block will be placed on the layer "AVG_Equipment".
				All functional blocks are created with two attributes, "IP" and "ID", which are positioned beneath the block.  These can be used for any purpose.
		
		
		{{note(text:Cardframe partial blocks are not [[PushGear command|pushed]] to the library, and aren't available through [[PutGear command|PutGear]].
		)}}



### Things you probably want to do with the cardframes
		
			- [[CardFrameEdit command|Edit]] the cardframe to change the cards.
			- [[CardFrameClone command|Clone]] the cardframe to make a new one identical to the first.
		
