---
type: AutoCADCommand
commandName: CSpare
blurb: Mark a cable as spare
aliases:
  - CSpare
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - CS
categories:
  - Cables
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CSpare
Mark a cable as spare



## Use
		A cable may be made a spare during the [[SingleCable command|SingleCable]].
		[[CSpare command|CSpare]] may be used to add a spare loop to an existing cable.



## Procedure
		![[CSpare.png|FloatRight]]
		
			- Select a cable
			- Repeat step 1, or press <span class=keyboardKey>Enter</span> to end sparing
		
		
		### Select a cable
				<span class=cmdPrompt>Select a cable to make spare or <Exit>:</span> Select a [[SingleCable command|single-]] or [[MultiCable command|multi-cable]].
				Both ends of the selected cable will have a spare block placed on them.
				The spare block will be placed on the same layer as the cable.
		
