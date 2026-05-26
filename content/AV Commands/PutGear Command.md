---
type: AutoCADCommand
commandName: PutGear
blurb: Select and insert functional gear block
aliases:
  - PutGear
tags:
  - AutoCADCommand
cmdAliases:
  - PG
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# PutGear
Select and insert functional gear block
![[PutGearFromPart.png]]


<span class=cmdDialog>Type</span> - Select what type of block you are placing.  Select from the following:
	
- Functional - Anything connected.
- Accessory - Additional items to the system.

Based upon your selection, the "Manufacturer" and "Model" lists will have different options.

	
Select a manufacturer in the list on the left.
Select a model in the list in the center.
If you would like to insert an icon with the block, check the "Use Icon" toggle, and select an icon block.  [[PutIcon Command|PutIcon]] will also allow for insertion of icons.
If you do not see the piece of gear that you require, press the <span class=cmdDialogButton>MakeGear</span> button, which will launch the [[MakeGear Command|MakeGear]] command.
Upon clicking the <span class=cmdDialogButton>OK</span> button, you will be able to place the selected block into your drawing.
The basepoint of the block will be the midpoint of the end of the first input connector, even if there is no connector at that position.


"Functional" gear will be placed on the layer "AVG_Equipment".
"Accessory" gear will be placed on the layer "AVG_Equipment_Accessories".


---
## PutGear Array
![[PutGear-Array-Dialog.png]]
You are also able to place gear in an array.  The array settings are edited in the PutGear Array dialog.
Specify the desired number of rows and columns, and the desired row and column spacing.
You may also create cables with the array.  The assumption is that you are creating an array of speakers, so the cables are on the Audio layer.


---
## Things that should be true for all pieces of functional gear
See [[GearLister Command|GearLister]] for why this stuff matters.

- All gear should be placed on the grid.  That is, the block's insertion point is on a grid point.
- All gear should be placed on the layer "AVG_Equipment".  (This is handled internally by [[PutGear Command|PutGear]].)
- All gear blocks should be named in the following pattern:  "MANUFACTURER ~ MODEL.dwg", and should be stored in the folder "...\Engineering Cad Standards\Blocks\Functionals\MANUFACTURER\.
(This is handled internally by [[MakeGear Command|MakeGear]].)
- All gear should be placed entirely within a [[PutFrames Command|functional frame]].  ([[CFMake command|CardFrames]] which have been made partial are an exception.)
- All gear should be placed entirely within a [[Location Box]].  ([[CFMake command|CardFrames]] which have been made partial are an exception.)
- All gear should have a device block placed nearby.
