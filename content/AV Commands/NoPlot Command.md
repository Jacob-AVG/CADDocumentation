---
type: AutoCADCommand
commandName: NoPlot
blurb: Set a collection of layers to not plot
aliases: [NoPlot]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layer]
dwgtypes: 
  - "[[Any Drawing]]"
---
# NoPlot
Set a collection of layers to not plot



## Use
		It may be useful to be able to set a selected object's layer's plot setting OFF.


## Procedure
		<span class=cmdPrompt>Select objects whose layer you don't want to plot:</span>
		<span class=cmdPrompt>Select objects:</span> - Select the object(s) whose layer's plot setting you would like turned off.  
		If there is an active selection at the start of this command,
		that selection will be used instead of asking the user for a new selection.
		
		Regardless of how the selection is obtained, each selected object's layer's plot setting will be turned on.
		
		
		Opposite of the command [[DoPlot command|DoPlot]]
		Tangentially similar to the command [[SwapPlot command|SwapPlot]]
