---
type: AutoCADCommand
commandName: DevLink
blurb: Link 2 device blocks with an arc segment
aliases:
  - DevLink
tags:
  - AutoCADCommand
cmdAliases:
  - DLink
categories:
  - DevMan
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# DevLink
Link 2 device blocks with an arc segment

Designed for drawing connections between ceiling speakers.
Also planned to draw an arrow at the end of a segment, if desired.

---
## Procedure
![[DevLink-Results.png|FloatRight]]

<span class=cmdPrompt>Select a device:</span>
>Select a device block.

<span class=cmdPrompt>Select another device to link or [Arrow]:</span>
>Select another device block, and an arc will be created connecting the two blocks.

<span class=cmdPrompt>Arrow</span>
>Creates an arrow on the end of an arc segment. Also creates an MText entity next to the arrow, and activates the text editor interface. If you press <span class=keyboardKey>Enter</span> without providing a label, the MText entity will be deleted.



The arc which is created is simply a polyline segment on the layer "AVG_Wires".
It can be deleted, moved, copied, whatever you want.
It isn't actually linked to the device blocks in any meaningful way.
