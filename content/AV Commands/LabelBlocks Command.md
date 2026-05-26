---
type: AutoCADCommand
commandName: LabelBlocks
blurb: Generate text near blocks to label them
aliases:
  - LabelBlocks
tags:
  - admin
cmdAliases: 
categories:
  - Admin
dwgtypes:
  - "[[Any Drawing]]"
---
# LabelBlocks
Generate text near blocks to label them



## Use
Because sometimes you've got a big drawing with lots of blocks, and you want the blocks to be labeled with their name.



## Procedure
<span class=cmdPrompt>Select Objects:</span>
User selects some blocks in the drawing

<span class=cmdPrompt>Specify a text height:</span>
User specifies a text height

### Specify a label direction
![[LabelBlocks.png|FloatRight]]This is the direction, relative to the block, in which the text should be created.


![[LabelBlocksResult.png|FloatRight]]The blocks will all be labelled with their name, using MText entities on the layer "AVG_INSTRUCTIONS".
