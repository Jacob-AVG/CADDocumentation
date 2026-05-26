---
type: AutoCADCommand
commandName: BoltPutter
blurb: Select some hardware, create and place the hardware
aliases:
  - BoltPutter
tags:
  - AutoCADCommand
cmdAliases:
  - BoltPuker
categories:
  - Mechanical
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# BoltPutter
Select some hardware, create and place the hardware

---
## Procedure
- [[#Select and configure a bolt in the Bolt Selector dialog]]
- [[#Place the bolt in modelspace]]

---
### Select and configure a bolt in the Bolt Selector dialog
![[BoltPutter-Dialog.png|FloatRight]] <span class=cmdDialog>Hardware Type:</span>
>Select the bolt or hardware type. The Size, Length, and Include options will update based upon your selection.
>Select from the following:
>>- Grade-8 Hex
>>- Hex Socket Cap
>>- Button Head
>>- Flat Head
>>- Eye Bolt
>>- Threaded Rod

<span class=cmdDialog>Size:</span>
>Select the desired size of hardware. This represents the radius of the shaft.

<span class=cmdDialog>Length:</span>
>Select the desired length of hardware. Your hardware must be long enough to go through the material, plus any used washers and nuts.
>Size and Length are tied together in "Eye Bolt" mode.
>Length is defined by Material Thickness in "Threaded Rod" mode.


#### Other Hardware
You can select which individual components to include at insertion.  Some hardware types will not allow use of other hardware

<span class=cmdDialog>Include Bolt</span>
>Check this box to include the bolt during insertion.
>In "Threaded Rod" mode, this changes to <span class=cmdDialog>Include Front Nut</span>.

<span class=cmdDialog>Include Front Washer</span>
>Check this box to include a washer in front(same side as bolt head). Not available in "Hex Socket Cap", "Button Head", or "Flat Head" mode.

<span class=cmdDialog>Include Back Washer</span>
>Check this box to include a washer in the back(same side as nut). Not available in "Hex Socket Cap", "Button Head", or "Flat Head" mode.

<span class=cmdDialog>Include Nut</span>
>Check this box to include a nut in the back. In <span class=cmdDialog>Threaded Rod</span> mode, this changes to <span class=cmdDialog>Include Back Nut</span>.

#### Material Information
<span class=cmdDialog>Min Thickness:</span>
>Given the currently selected hardware, and the current Include settings, this reports the minimum material thickness in which the current bolt can be used. Flat-head bolts are countersunk into the material, so they cause this value to be non-zero.

<span class=cmdDialog>Max Thickness:</span>
>Given the currently selected hardware, and the current Include settings, this reports the maximum material thickness which can be traversed with the current bolt.

<span class=cmdDialog>Material Thickness:</span>
>Provide a material thickness here. This would represent the distance between the opposite faces of the materials being bolted together. 
>If this value exceeds the "Max Thickness", you will be unable to place the bolt.
>Upon placement, the placed components will have this distance between the front and back.

<span class=cmdDialogButton>Get Thickness</span>
>Clicking this button will allow you to specify a distance in modelspace. The specified distance will be used in the "Material Thickness" field.

<span class=cmdDialogButton>OK</span>
If the current "Material Thickness" is greater than "Min Thickness", and less than "Max Thickness", you will be presented with the option of placing the selected bolt, and all accompanying components, into modelspace.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, place no bolt.

---
## Place the bolt in modelspace
![[BoltPutter-Results.png|FloatRight]]

<span class=cmdPrompt>Specify a base point for the bolt (and everything else):</span>
>Specify a base point for the bolt.
>The point you are selecting is the point where the center of the shaft of the bolt intersects with the material. This is either the bottom surface of the bolt head, or the bottom of the front washer, if placed.
>Upon selecting a point, the bolt, washers, and nut will be placed in the correct location, if included.

<span class=cmdPrompt>Select objects to delete holes from or &lt;None&gt;:</span>
>If the placed bolt interferes with any existing 3d solids, you will be presented with the prompt above.
>Select any 3d solids through which you would like to cut the holes necessary for the placed bolt,	or press <span class=keyboardKey>Enter</span> to select None.

---
## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS "", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```
