---
type: AutoCADCommand
commandName: MakePlanRoom
blurb: Create room boundary definitions within a Plan/RCP drawing
aliases:
  - MakePlanRoom
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - PlanRoom
categories:
  - Devices
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# MakePlanRoom
Create room boundary definitions within a Plan/RCP drawing



![[MakePlanRoom-Results.png|FloatRight]]
Create room definitions for use in Plan/RCP drawings,
in which will be placed device instances from PutDevice.
These room definitions are used by [[MakeRiserFromFloorplans Command|MakeRiserFromFloorplans]] to create riser drawings.


## Procedure

	
		- Draw a room
		- Specify the room information
		- Place the room information box
	




## Draw a room
Rooms may be drawn as simple rectangles, or as more complex polygons.
	<dl>
		<dt>Rectangular</dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Specify first corner or [Polygon/Select]:</span></dt>
				<dd>Specify one corner of the room definition,
				or type <span class=cmdPrompt>Polygon</span> to change to a polygon creation method.
				</dd>

				<dt><span class=cmdPrompt>Specify opposite corner or [Undo]:</span></dt>
				<dd>Specify the opposite corner of a rectangular room,
				or type <span class=cmdPrompt>Undo</span> to undo the last point selection and re-select it.</dd>
			</dl>
		</dd>

		<dt>Polygonal</dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Specify first point or [Rectangle/Select]:</span></dt>
				<dd>Specify the first point of the polygonal room outline,
				or type <span class=cmdPrompt>Rectangle</span> to change to a rectangle creation method.</dd>

				<dt><span class=cmdPrompt>Specify next point or [Undo/End]<End>:</span></dt>
				<dd>Keep specifying points of the room.  When you are done,
				type <span class=cmdPrompt>End</span> or press <span class=keyboardKey>Enter</span> to close the polygon.</dd>
				<dd>Type <span class=cmdPrompt>Undo</span> to remove the last selected point from the room outline.</dd>
			</dl>
		</dd>
		
		<dt>Select</dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Select a closed polyline to turn into a room:</span></dt>
				<dd>Select a closed polyline.  The selected polyline will be analyzed relative to the other rooms, and will be converted into a room.
				The selected polyline will be deleted.
				</dd>
			</dl>
		</dd>
	</dl>

You cannot select a point within an existing room,
or select points such that an existing room's point ends up within this room.
This is important, because devices must only be placed within one room.
If the rooms were to overlap, it could become unclear in which room the device belongs.

The current room creation method is stored within the floorplan drawing,
so it will be recalled each time you run [[MakePlanRoom Command|MakePlanRoom]].


## Specify the room information
![[MakePlanRoom-Dialog.png|FloatRight]]

	The room information is entered via the "Plan Room Information" dialog:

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
Specify a location for the room's information box.
You can place this box within the boundary of the room, or outside.
If you place the box outside of the room boundary, a line will be created to link them together.



## Things to keep in mind while working with room boundary definitions

	
		- Never rename a room boundary definition block.  This will only cause problems during scanning.
		- Take great care when moving room boundary definitions.
		The creation code checks placement of points and compares to the existing rooms,
		but moving the rooms, no check is done.
		If rooms overlap, you may have problems during the scanning process.
		- If the room on the floorplan's shape or size changes, you will need to carefully block edit the block to change it's outline.
		This is advanced level stuff, you might want to ask Jacob for help.
	


## Things you may want to do with room boundary definitions

	
		- [[EditPlanRoomInfo command|Edit]] an existing plan room's information.
		- [[MakeRiserFromFloorplans command|Create riser drawings]] from the plan rooms and devices.
		- Fill the room with [[SpkrPlan command|speakers]]
	

	If you've created room definitions for a floorplan, and require the same for RCP drawings,
	you should copy the existing room definitions.
