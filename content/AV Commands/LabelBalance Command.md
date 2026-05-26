---
type: AutoCADCommand
commandName: LabelBalance
blurb: Add a second label to a cable which only has 1
aliases:
  - LabelBalance
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cables
  - Labels
  - Cleanup
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# LabelBalance
Add a second label to a cable which only has 1



## Use
		Through the complicated process of creating functional drawings, you may end up with cables labeled on one end only,
		but that require the label on the other end.  You could use the copy command, but that would suck.
		[[LabelBalance command|LabelBalance]] will re-balance the labels on cables that aren't labeled at both ends.



## Procedure
		
			- Select a cable or a label
			- Repeat step 1, or press <span class=keyboardKey>Enter</span> to end balancing
		
		
		### Select a cable
				<span class=cmdPrompt>Select the cable to balance or [End]<End>:</span> - Select a [[SingleCable command|single-]] or [[MultiCable command|multi-cable]] which only has 1 label,
				or a [[Labels command|cable label]] on a cable which only has 1 label.
				The cable's label situation will be analyzed, and if there is only one label, the unlabelled end will also be labelled.
				
				
				If there aren't any labels on the cable, you will see the following prompt:
				<span class=cmdPrompt>That cable or label does not have a label to be balanced.</span>
				
				If there are already 2 labels on the cable, you will see the following prompt:
				<span class=cmdPrompt>That cable already has enough labels!</span>
				You will also receive this prompt when you attempt to label a cable which was copied from a labelled cable.
		
		
		### Repeat step 1
				Just keep clicking, just keep clicking, clicking clicking clicking...
				
				or press <span class=keyboardKey>Enter</span> to end balancing.
				
				Ha ha ha ha ha haa I like to CLIIIICK!!!
		
