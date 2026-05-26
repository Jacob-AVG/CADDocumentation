---
type: AutoCADCommand
commandName: BlockCleaner
blurb: Alter or delete a variety of entities inside of blocks, which a recursion option
aliases:
  - BlockCleaner
tags:
  - AutoCADCommand
cmdAliases: 
  - "BlockDestroyer"
categories: 
dwgtypes:
  - "[[Any Drawing]]"
---
# BlockCleaner
`= this.blurb `

---
## Use
Poorly constructed [[AcDbBlockTableRecord|blocks]] can cause problems;
unnecessary layering, points, bad linetypes, etc. ^19c90c

BlockCleaner can clean up a lot of problems with blocks.

>[!NOTE]
>You shouldn't ever need to run BlockCleaner on blocks created from the Aligned Vision Group AutoCAD system.  This tool is meant to clean up other people's blocks.


---
#todo replace this image with blockcleaner's
## Procedure
![[BlockDestroyer-Dialog.png|FloatRight]]Select one or more blocks to be cleaned.  A dialog will be displayed.
You are able to delete the following elements from the block definition:
- Attributes
- Text
- Points

You are able to make the following modifications to the objects in the block definition
- Set the object's layer to "0"
- Set the object's colour, linetype, lineweight, etc to "ByLayer"
- Set the object's linetype scale to 0

<span class=cmdDialog>Recurse on blocks</span>
When this is checked,
all blocks found within the selected block will also be destroyed with the same settings.
