---
type: AutoCADCommand
commandName: PutSling
blurb: Place a 3d sling
aliases:
  - PutSling
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Mechanical
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# PutSling
Place a 3d sling

In rigging, a sling is a piece of wire rope with thimbles on the ends.

---
## Procedure
- [[#Select and Configure the Sling]]
- [[#Place the sling into modelspace]]

---
## Select and Configure the Sling
![[PutSling-Dialog.png|FloatRight]] Define the sling:

<span class=cmdDialog>Wire Rope Diameter:</span>
>Select the wire rope diameter from the drop-down.

<span class=cmdDialog>Sling Length</span>
>Specify the total length of the sling, in inches.

<span class=cmdDialog>Upper Termination</span>
<span class=cmdDialog>Lower Termination</span>
>Specify the upper and lower termination. Select from the following:	
>- Thimble
>- Open Socket
>- Closed Socket

<span class=cmdDialog>Placement:</span>
>During placement, you can place based on the Lower or Upper point on the sling.

<span class=cmdDialog>Starting Orientation:</span>
>A sling may be placed either flat, or on end.
>"-" represents the sling flat.
>"|" represents the sling on end.

<span class=cmdDialog>Twist</span>
>A sling could have it's ends twisted relative to each other.
>If you would like this, check the box here.

<span class=cmdDialogButton>OK</span>
>Place the sling as currently specified.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, place no sling.

---
## Place the sling into modelspace
![[PutSling-Results.png|FloatRight]]Place the sling into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The sling will be placed as a block.  It can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging component as if you are looking at the front of a rigging situation.
You will need to adjust your view so that this is the case and works.
Some forms of UCS manipulation will not play well with the rigging [[Put* command|Put*]] commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}

## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```
