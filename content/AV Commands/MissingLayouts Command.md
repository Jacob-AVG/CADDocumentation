---
type: AutoCADCommand
commandName: MissingLayouts
blurb: Let the user know if there are frames without layouts
aliases: [MissingLayouts]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layout, Cleanup]
dwgtypes: 
  - "[[Any Drawing]]"
---
# MissingLayouts
Let the user know if there are frames without layouts



![[MissingLayoutsResults.png|FloatRight]]
Occasionally, you may realize that you have a mis-match between the number of [[PutFrames Command|frame]],
and the number of layouts in a drawing.
When that happens, won't you be happy to have [[MissingLayouts Command|MissingLayouts]] at your disposal?
Lists the following things:

	- Any layouts without a matching named frame.
	- Any named frames without a matching layout.

