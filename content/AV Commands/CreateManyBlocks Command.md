---
type: AutoCADCommand
commandName: CreateManyBlocks
blurb: Create an arbitrary number of blocks.
aliases: [CreateManyBlocks]
tags: [admin, unreviewed]
cmdAliases:
categories: [Admin]
dwgtypes: 
  - "[[Any Drawing]]"
---
# CreateManyBlocks
Create an arbitrary number of blocks.



Creates a specified number of blocks, for use in testing.
![[CreateManyBlocks.png|FloatLeft]]
The user will be asked how many blocks they would like to create.  The specified number of blocks is created and placed in modelspace.
The blocks will be created with the name "RandomBlock - #" where # is a number between 1 and the number specified by the user.
The blocks which are created are composed of a polyline around the outside, and a single MText item inside.  The MText will have it's value set to the number of the block.
