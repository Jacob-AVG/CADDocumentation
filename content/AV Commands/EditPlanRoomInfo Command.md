---
type: AutoCADCommand
commandName: EditPlanRoomInfo
blurb: Edit a floorplan room boundary definition's information
aliases:
  - EditPlanRoomInfo
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Devices
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# EditPlanRoomInfo
Edit a floorplan room boundary definition's information



## Procedure

	
		- Select a room boundary definition block
		- Change or accept the current room information
		- Place the room information box
	



## Select a room boundary definition block
Seriously, just select one.  With the cursor.  And your mouse.  It's really that easy.

## Specify the room information
![[MakePlanRoom-Dialog.png|FloatRight]]

	The room information is entered via the "Plan Room Information" dialog.
	The room's existing information will be filled in on the dialog,
	so if you're just moving the info box, you can simply accept the values in this dialog.

	<dl>
		<dt><span class=cmdDialog>Floor Name/Number</span></dt>
		<dd>Enter the name/number of the floor.
		This is the floor on which the room is found.
		A single floorplan drawing may contain multiple floor's geometry.</dd>
		<dd>The floor name/number will be used in other places,
		EXACTLY AS ENTERED HERE, so you may want to carefully consider floor naming.</dd>

		<dt><span class=cmdDialog>Room Name</span></dt>
		<dd>Enter the name of the room.</dd>

		<dt><span class=cmdDialog>Room Number</span></dt>
		<dd>Enter the room number.  This can contain any character, not just numbers.</dd>
	</dl>



The Floor Name/Number, Room Name, and Room Number will be combined to create a block name for the room boundary, in the following format:


	<span style="margin-left: 4em;">"AVG_ROOM_[Floor]~[RoomName]~[RoomNum]"</span>


Room boundary blocks must be named uniquely, so if the entered information creates a block name which already exists,
an alert will be shown to tell you as much.


The Room Name and Room Number will be combined during the riser creation process in the following format:

<span style="margin-left: 4em;">"ROOMNAME [ROOMNUMBER]"</span>
This will be used to label the room on the riser drawing.



## Place the room information box

<dl>
	<dt><span class=cmdPrompt>Specify a point for the note or [Previous]:</span></dt>
	<dd>Specify a new location for the room's information box,
	or press <span class=cmdPrompt>Previous</span> to accept the existing information box location.</dd>

	<dd>You can place this box within the boundary of the room, or outside.
	If you place the box outside of the room boundary, a line will be created to link them together.
	</dd>
</dl>
