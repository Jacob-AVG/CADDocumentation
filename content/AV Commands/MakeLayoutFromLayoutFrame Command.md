---
type: AutoCADCommand
commandName: MakeLayoutFromLayoutFrame
blurb: Create a layout from an existing layout frame
aliases:
  - MakeLayoutFromLayoutFrame
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - MLFLF
categories:
  - Layout
dwgtypes:
  - "[[Any Drawing]]"
---
# MakeLayoutFromLayoutFrame
Create a layout from an existing layout frame



An amazing, wonderous command, which would do the following for a selected layout frame:

	- Create a layout
	- Copy the information from the functional frame to the titleblock on the layout.
	Equivalent to [[PushFrameInfoToLayout command|PushFrameInfoToLayout]],
	or [[GetInfoForLayout command|GetInfoForLayout]].
	- Create a new viewport, or select the main viewport,
	and focus it upon the selected functional frame.

but the viewport part was incredibly broken, and caused drawings to become corrupted,
so the entire command had to be completely thrown out the window.
There is some hope that this will eventually work again.
