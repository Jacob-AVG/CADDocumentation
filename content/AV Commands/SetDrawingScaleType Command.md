---
type: AutoCADCommand
commandName: SetDrawingScaleType
blurb: Set the drawing scale type for the current drawing
aliases: [SetDrawingScaleType]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
  - "SetDwgScaleType"
categories: [DevMan, Scale]
dwgtypes: 
 - "[[Any Drawing]]"
---
# SetDrawingScaleType
Set the drawing scale type for the current drawing



![[SetDrawingScaleType-Dialog.png|FloatRight]]
[[PutDevice Command|PutDevice]] depends upon having a scale for block placement.
[[SetDrawingScaleType Command|SetDrawingScaleType]] allows this scale to be set.



Select from the following drawing types:

	- General
	- Functional
	- Riser
	- Plan - Metric
	- Plan - Imperial
	- Custom



{{note(text:[[SetDrawingScaleType Command|SetDrawingScaleType]] will be automatically run if needed at the start of the following commands:


	- [[PutDevice command|PutDevice]]
	- [[RevAdd command|RevAdd]]
	- <span style="text-decoration: line-through;">
			[[WRev command|WRev]]
		</span>...Not yet...


)}}
