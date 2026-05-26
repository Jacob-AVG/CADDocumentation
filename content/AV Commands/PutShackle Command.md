---
type: AutoCADCommand
commandName: PutShackle
blurb: Place a 3d shackle
aliases:
  - PutShackle
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Mechanical
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# PutShackle
Place a 3d shackle

In rigging, a shackle is round or oval loop with a removable pin,
for the purpose of linking multiple rigging things.

---
## Procedure
- [[#Select shackle in dialog]]
- [[#Place the shackle into ModelSpace]]

---
## Select shackle in dialog
![[PutShackle-Dialog.png|FloatRight]]Define the shackle:

<span class=cmdDialog>Shackle Style:</span>
>Select either Anchor or Chain.

<span class=cmdDialog>Size:</span>
>Select the size from the drop-down.
>This size represents the cross-sectional diameter of the shackle.

<span class=cmdDialog>Placement:</span>
>During placement, you can place based on the Lower or Upper point on the shackle.

<span class=cmdDialog>Starting Orientation:</span>
>A shackle may be placed either flat, or on end.
>>"-" represents the shackle flat.
>>"|" represents the shackle on end.

<span class=cmdDialog>Pin:</span>
>The pin end of the shackle is either at the bottom, or the top.
>Set the pin orientation here.

<span class=cmdDialogButton>OK</span>
>Place the shackle as currently specified.

<span class=cmdDialogButton>Cancel</span>
>Exit the command, place no shackle.

---
## Place the shackle into modelspace
![[PutShackle-Results.png|FloatRight]]The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The shackle will be placed as a block.  It can be moved, copied, rotated, etc, as needed.















> [!NOTE] Placement Note
> You are placing the rigging component as if you are looking at the front of a rigging situation. You will need to adjust your view so that this is the case and works. Some forms of UCS manipulation will not play well with the rigging **put** *  commands, if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.


## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```