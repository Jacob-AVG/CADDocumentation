---
type: AutoCADCommand
commandName: FindUnlabeledCables
blurb: Find and mark unlabelled cables
aliases:
  - FindUnlabeledCables
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Cable
  - Labels
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# FindUnlabeledCables
Find and mark unlabelled cables



## Use
		You may not always know exactly where unlabeled cables are in your drawing.
		In a large drawing, especially, this can be problematic, and lead to a lot of wasted time.
		[[FindUnlabeledCables command|FindUnlabeledCables]] simplifies the process of locating these cables.



## Procedure
		![[FindUnlabeledCables.png|FloatRight]]
		The drawing will be immediately scanned to locate any cables which don't have labels associated with them.
		These cables will be marked at the ends with revclouds on the layer "AVG_BadGearCheck".
		
		You probably want to [[Labels command|label]] the cables.
