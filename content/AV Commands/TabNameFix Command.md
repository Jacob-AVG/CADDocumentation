---
type: AutoCADCommand
commandName: TabNameFix
blurb: Make the current Tab name the same as the drawing name
aliases: [TabNameFix]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layout]
dwgtypes: 
 - "[[Any Drawing]]"
---
# TabNameFix
Make the current Tab name the same as the drawing name



{{helpNode(
	header:## Use|
	contents:
		A layout tab's name should match the drawing name on the titleblock on that layout.
)}}


{{helpNode(
	header:## Procedure|
	contents:
		Instantly makes the current layout tab name match the drawing number in the titleblock on the current layout.
		Similar, but kinda opposite to [[DNameFix Command|DNameFix]].
		![[DrawingNumberOnTitleBlock.png|FloatLeft]]
		![[DrawingNumberOnLayoutTab.png|FloatRight]]
)}}
