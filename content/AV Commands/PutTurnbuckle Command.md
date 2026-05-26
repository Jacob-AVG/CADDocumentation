---
type: AutoCADCommand
commandName: PutTurnbuckle
blurb: Place a 3d turnbuckle
aliases:
  - PutTurnbuckle
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Mechanical
dwgtypes:
  - "[[AV-600 - Detail]]"
---
# PutTurnbuckle
Place a 3d turnbuckle



In rigging, a turnbuckle is a variant-length link.

## Procedure

	
		- Select turnbuckle in dialog
		- Place the turnbuckle into modelspace
	


## The Turnbuckle Selector dialog
![[PutTurnbuckle-Dialog.png|FloatRight]]

	<dl>
		<dt><span class=cmdDialog>Thread Diameter:</span></dt>
		<dd>Select the thread diameter from the drop-down.</dd>

		<dt><span class=cmdDialog>Take-Up</span></dt>
		<dd>The take-up is the amount of variation available on this turnbuckle.
		Select the take-up from the drop-down.</dd>
		
		<dt><span class=cmdDialog>Placement:</span></dt>
		<dd>During placement, you can place based on the Lower or Upper point on the turnbuckle.</dd>

		<dt><span class=cmdDialog>Starting Orientation:</span></dt>
		<dd>A turnbuckle may be placed either flat, or on end.</dd>
		<dd>"-" represents the turnbuckle flat.</dd>
		<dd>"|" represents the turnbuckle on end.</dd>

		<dt><span class=cmdDialog>Twist</span></dt>
		<dd>A turnbuckle could have it's ends twisted relative to each other.
		If you would like this, check the box here.</dd>

		<dt><span class=cmdDialogButton>OK</span></dt>
		<dd>Place the turnbuckle as currently specified.</dd>

		<dt><span class=cmdDialogButton>Cancel</span></dt>
		<dd>Exit the command, place no turnbuckle.</dd>
	</dl>



## Place the turnbuckle into modelspace
![[PutTurnbuckle-Results.png|FloatRight]]
Place the turnbuckle into modelspace.
The "Node" snap mode will be activated in order to facilitate alignment with other rigging components.

The turnbuckle will be placed as a block.  It can be moved, copied, rotated, etc, as needed.

{{note(text:You are placing the rigging component as if you are looking at the front of a rigging situation.
You will need to adjust your view so that this is the case and works.
Some forms of UCS manipulation will not play well with the rigging [[Put* command|Put*]] commands,
if you stick to "View" -> "3d View" -> "Top"/"Right"/etc, you should be okay.)}}

## Other Rigging/Mech Commands

	
		- [[MechCount command|MechCount]], for counting mechanical stuff
		- [[PutShackle command|PutShackle]]
		- [[PutLink command|PutLink]]
		- [[PutSling command|PutSling]]
		- [[RiggingStack command|RiggingStack]]
		- [[RiggingStack3d command|RiggingStack3d]]
		- [[MechMember command|MechMember]]
		- [[BoltPutter command|BoltPutter]]
	
