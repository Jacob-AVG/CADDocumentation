---
type: AutoCADCommand
commandName: CArrow
blurb: Create an arrow at the end of a cable, add some text
aliases:
  - CArrow
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cables
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CArrow
Create an arrow at the end of a cable, add some text



## Use
		Arrows may be placed on the end of cables during the [[SingleCable command|SingleCable]] command.
		[[CArrow command|CArrow]] may be used to add an arrow to an existing cable.



## Procedure
		![[CArrow.png|FloatRight]]
		
			- Select a cable
			- Provide a label
			- Repeat steps 1-2, or press <span class=keyboardKey>Enter</span> to end arrowing
		
		
		### Select a cable
				<span class=cmdPrompt>Select a cable to arrow or <Exit>:</span> Select a [[SingleCable command|single-]] or [[MultiCable command|multi-cable]].
				The location where you select the cable matters.  The end of the cable closest to the selected point is the one which will be labelled with an arrow.
				The other end of the cable will not get an arrow.
				The arrow block will be placed on the same layer as the cable.
				
		
		
		### Provide a label
				Upon arrow block creation, the tool will also create an MText entity next to the arrow, and activate the text editor interface.
				If you press <span class=keyboardKey>Enter</span> without providing a label, the MText entity will be deleted.
				
		
