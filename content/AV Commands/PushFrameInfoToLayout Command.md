---
type: AutoCADCommand
commandName: PushFrameInfoToLayout
blurb: Push the info stored in a funcframe out to a layout
aliases: [PushFrameInfoToLayout]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Layout]
dwgtypes: [Functional]
---
# PushFrameInfoToLayout
Push the info stored in a funcframe out to a layout



![[FuncFrameInfo.png|floatLeft]]
![[LayoutInfo.png|FloatRight]]
Select a [[PutFrames Command|functional frame]],
and if there is a layout tab with a matching drawing name,
its title block will be updated with the information from the selected frame.
Opposite of the command [[GetInfoForLayout Command|GetInfoForLayout]].
