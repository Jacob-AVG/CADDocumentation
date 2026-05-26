---
type: AutoCADCommand
commandName: PutLink
blurb: Create a link, pear or oval
aliases:
  - PutLink
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Mechanical
  - 3D
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# PutLink
Create a link, pear or oval



In rigging, a link is an oval or pear shaped ring,
for the purpose of linking multiple rigging things.

## Procedure

	
		- Select link in dialog
		- Place the link into modelspace
	


## The Link Selector dialog
![[PutLink-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Link Style:</span></dt>
		<dd>Select from Oval or Pear style link.</dd>

		<dt><span class=cmdDialog>Size:</span></dt>
		<dd>Select the size from the drop-down.
		This size represents the cross-sectional diameter of the link.</dd>

		<dt><span class=cmdDialog>Placement:</span></dt>
		<dd>During placement, you can place based on the Lower or Upper point on the link.</dd>

		<dt><span class=cmdDialog>Starting Orientation:</span></dt>
		<dd>A link may be placed either flat, or on end.</dd>
		<dd>"-" represents the link flat.</dd>
		<dd>"|" represents the link on end.</dd>

		<dt><span class=cmdDialog>Fat End:</span></dt>
		<dd>If you are placing a Pear style link,
		one end is fatter than the other.
		Set the fat/skinny orientation here.
		</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Place the link as currently specified.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, place no link.</dd>
	</dl>



## Place the link into modelspace
![[PutLink-Results.png|FloatRight]]
Place the link into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The link will be placed as a block.  It can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging component as if you are looking at the front of a rigging situation.
You will need to adjust your view so that this is the case and works.
Some forms of UCS manipulation will not play well with the rigging [[Put* command|Put*]] commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}


## Other Rigging/Mech Commands

	 [[MechCount command|MechCount]], for counting mechanical stuff
	 - [[PutShackle command|PutShackle]]
		- [[PutTurnbuckle command|PutTurnbuckle]]
		- [[PutSling command|PutSling]]
		- [[RiggingStack command|RiggingStack]]
		- [[RiggingStack3d command|RiggingStack3d]]
		- [[MechMember command|MechMember]]
		- [[BoltPutter command|BoltPutter]]

## Related Commands
```dataview
TABLE WITHOUT ID
	link(file.link, commandName) AS " ", blurb as ""
FROM "AutoCAD Command Reference"
WHERE contains(categories, this.categories[0]) AND commandName != this.commandName
```

