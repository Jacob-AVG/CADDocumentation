---
type: AutoCADCommand
commandName: WallWart
blurb: Create a wallwart block with some text in it
aliases:
  - WallWart
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - WW
categories:
  - Power
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# WallWart
Create a wallwart block with some text in it



![[WallWartDialog1.png|FloatRight]]
Create a wallwart block for placement in a functional drawing.
The wallwart block can go in either direction, the user must specify this at creation time.

![[WallWartDialog2.png|FloatRight]]
The wallwart contains a multi-line attribute, whose contents can be set from the dialog which appears at creation time.

![[SingleCableWallwart.png|FloatRight]]
The wallwart block is inserted partway up the side, as shown in the image to the right.
The wallwart block is placed on the layer "AVG_Equipment".
This can also be accomplished using the wallwart option in [[SingleCable Command|SingleCable]].
