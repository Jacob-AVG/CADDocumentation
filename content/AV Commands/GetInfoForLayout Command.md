---
type: AutoCADCommand
commandName: GetInfoForLayout
blurb: Get the info for specific layout
aliases:
  - GetInfoForLayout
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Layout
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# GetInfoForLayout
Get the info for specific layout



## Use
		Synchronizing the information on functional frames and layouts is annoying.
		[[GetInfoForLayout command|GetInfoForLayout]] makes the info on a layout's titleblock match the proper functional frame.



## Procedure
		![[LayoutInfo.png|FloatLeft]]
		![[FuncFrameInfo.png|floatRight]]
		If run while on a layout for which there is a matching [[PutFrames command|functional frame]],
		the current layout's title block will be updated with the information from the frame.
		
		Opposite of the command [[PushFrameInfoToLayout command|PushFrameInfoToLayout]].
