---
type: AutoCADCommand
commandName: EditPlanRoomShape
blurb: Change the shape of an existing PlanRoom boundary
aliases:
  - EditPlanRoomShape
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Devices
dwgtypes:
  - "[[AV-100 - Floorplan]]"
---
# EditPlanRoomShape
Change the shape of an existing PlanRoom boundary



## Procedure

	
		- Select a room boundary definition block
		- Edit the room vertices
	


## Select a room boundary definition block
Seriously, just select one.  With the cursor.  And your mouse.  It's really that easy.

## Edit the Room Vertices

	Upon selecting a room boundary block, the first vertex in the boundary will be marked,
	and you will be presented with the Vertex Editing Options:
	<dl>
		<dt><span class=cmdPrompt>Enter a vertex editing option: [Next/Previous/Delete/Insert/Move/End] <N>:</span></dt>
		<dd>
			<dl>
				<dt><span class=cmdPrompt>Next</span></dt>
				<dd>Move to the next vertex in the room boundary.</dd>

				<dt><span class=cmdPrompt>Previous</span></dt>
				<dd>Move to the previous vertex in the room boundary.</dd>

				<dt><span class=cmdPrompt>Delete</span></dt>
				<dd>Deletes the currently selected point from the room boundary.</dd>

				<dt><span class=cmdPrompt>Insert</span></dt>
				<dd>You will specify a new point, and it will be added to the room boundary after the currently selected point.</dd>

				<dt><span class=cmdPrompt>Move</span></dt>
				<dd>You will specify a new point, and the currently selected point will be moved to that new location.</dd>

				<dt><span class=cmdPrompt>End</span></dt>
				<dd>Stop editing the room.  Exit the command.</dd>
			</dl>
		</dd>
	</dl>
