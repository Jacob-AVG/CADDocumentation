---
type: AutoCADCommand
commandName: SwapPlot
blurb: Swap the plot state of a selection of layers
aliases: [SwapPlot]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layer]
dwgtypes: 
 - "[[Any Drawing]]"
---
# SwapPlot
Swap the plot state of a selection of layers



{{helpNode(
	header:## Use|
	contents:
		It may be useful to be able to toggle a selected object's layer's plot setting.
)}}



{{helpNode(
	header:## Procedure|
	contents:
		<span class=cmdPrompt>Select objects whose layer you want to toggle the plot for:</span>
		<span class=cmdPrompt>Select objects:</span> - Select the object(s) whose layer's plot setting you would like toggled.  
		If there is an active selection at the start of this command,
		that selection will be used instead of asking the user for a new selection.
		
		Regardless of how the selection is obtained, each selected object's layer's plot setting will be toggled.
		
		
		Tangentially similar to the commands [[NoPlot Command|NoPlot]] & [[DoPlot Command|DoPlot]]
)}}
