---
type: AutoCADCommand
commandName: CardFrameClone
blurb: Clone a cardframe-style functional block
aliases:
  - CardFrameClone
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CFClone
categories:
  - CardFrame
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CardFrameClone
Clone a cardframe-style functional block



## Use
		If you require another cardframe which is nearly identical to an existing cardframe, you cannot simply copy it, as when you [[CardFrameEdit command|edit]] the cardframe, it will update all instances of the selected block.
		Instead, the cardframe must be cloned, which creates a new block which is identical to the first.
		



## Procedure
		
			- <span class=cmdPrompt>Select the card frame you would like to clone:</span> - Select an existing cardframe.  This must be a block created from [[MakeCardFrame command|MakeCardFrame]], [[CardFrameClone command|CardFrameClone]], or [[CFPartial command|CFPartial]].
			- <span class=cmdPrompt>Insertion point for gear:</span> - Specify the location for the new cardframe block.
		
		
		The newly placed block will be identical to the original, with the exception that the name will have incremented to the next available number.
		
	
		{{note(text:Cardframe blocks are not [[PushGear command|pushed]] to the library, and aren't available through [[PutGear command|PutGear]].)}}



### Things you probably want to do with the cardframes
		
			- [[CardFrameEdit command|Edit]] the cardframe to change the cards.
			- [[CFPartial command|Split]] the cardframe visually into 2 or more blocks so that it can fit on the page.
		
