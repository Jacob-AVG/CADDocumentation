---
type: AutoCADCommand
commandName: Patchbay
blurb: Create a patch panel in model space for use in a functional drawing
aliases:
  - Patchbay
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Gear
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# Patchbay
Create a patch panel in model space for use in a functional drawing



![[PatchBayDialog.png|FloatRight]]

- Label - Provide a label for each of the In and Out side.
- In - Start # - Provide a starting number for the input side.
- In - # of Pts - Provide the number of patch points in total which are required.
- Out - Use In - Check this if the output should start at the same number as the inputs.
- Out - Start # - Provide a starting number for the output side, if "Use In" is unchecked.
- Normalling Type - Select a normalling type from the drop-down.
	
	- Thru - 
	- Half-Normal - 
	- Full-Normal - 
	

- Layer - Select the layer on which the normalling lines should be created.
- Continue - Offsets the placement point by 1 connector spacing, allowing you to select the last patch point on a previous patchbay, and the new ports will line up nicely.


![[PatchBay.png|FloatRight]]
