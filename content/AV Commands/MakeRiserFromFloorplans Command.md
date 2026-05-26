---
type: AutoCADCommand
commandName: MakeRiserFromFloorplans
blurb: Create riser drawings from data found in floorplan drawings
aliases:
  - MakeRiserFromFloorplans
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - MRFFP
categories:
  - Devices
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# MakeRiserFromFloorplans
Create riser drawings from data found in floorplan drawings ^a6a913

>[!NOTE]
>This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.

>[!NOTE]
>[[SetDrawingScaleType Command|SetDrawingScaleType]] will be automatically run if needed at the start of the command.

## Procedure

- [[#Scan the local AV-000 drawing for DeviceManager device definitions]]
- [[#Set a riser level for each device type]]
	- [[#Editing Riser Levels]]
- [[#Get some floorplan files]]
- [[#Scan the floorplan drawings for all rooms and devices]]
- [[#Merge the data from the floorplan scans with previously scanned data in the riser drawing]]
- [[#Organize rooms by floor]]
- [[#Create the riser drawing]]


## Scan the local AV-000 drawing for DeviceManager device definitions
This drawing's directory will be searched for an [[AV-000 - General]] drawing, and it will be scanned for [[device definitions]].
It is not possible to run this command in a drawing that isn't part of a device manager project.
The device definition information is vital for this tool to work.


## Set a riser level for each device type
![[MakeRiserFromFloorplans-DeviceLevelEditor-Dialog.png|FloatRight]]Each **DeviceManager** device type MUST have a riser level set.
This level will be used to determine the vertical position of every instance of that device type in the riser drawing.

>[!BUG]
>The riser level should be set in [[DeviceManager Command|DeviceManager]]

<span class=cmdDialog>Device</span>
>Select one or more devices from this listbox

<span class=cmdDialog>Level</span>
>Select a level from this dropdown list

<span class=cmdDialogButton>Edit Levels</span>
>A collection of levels are available by default, but they can be edited by clicking this button

<span class=cmdDialogButton>OK</span>
>Upon accepting all device level settings (and assuming that all devices have a level set), the riser and device levels will be stored within the riser drawing for later use.


### Editing Riser Levels
![[MakeRiserFromFloorplans-RiserLevelEditor-Dialog.png|FloatRight]]Riser levels are broken into 3 major areas:
- Ceiling
- Wall
- Floor

Each major area can have a number of levels within it.
The idea is that there is going to be a base level, like the "Floor".
Then, for any of the levels within the "Floor" area, their position is an offset from the base level.
In the example to the right, the level "Receptacle" is 2 "levels" above the "Floor" base level.
A "level" is equivalent to 0.5 units.

Each major area has the same buttons to perform the same basic operations on the levels within:

<span class=cmdDialogButton>Add</span>
>Add a new level.  Provide a new level name (must be unique across all major areas), and a position.

<span class=cmdDialogButton>Edit</span>
>Edit the currently selected level. You are able to change the level's name and/or position.

<span class=cmdDialogButton>Delete</span>
>Delete the currently selected level.


---
## Get some floorplan files
![[MakeRiserFromFloorplans-DrawingSelector-Dialog.png|FloatRight]]In order to extract room and device information from floorplan files, the tool will need to know what floorplan files you want to scan.

<span class=cmdDialogButton>Add</span>
>A standard file selection dialog will appear, allowing you to select the floorplan .dwg files

<span class=cmdDialogButton>Delete</span>
>Clicking this will remove the currently selected file from the list

>[!TODO]
>#todo The floorplan files selection ought to be done through the [[Project Information Command]].
>Though, probably almost all of this command should be

The files to be scanned MUST live in the same folder as the riser drawing, and should NOT be renamed after they've been used for a scan.

Upon clicking <span class=cmdDialogButton>OK</span>, the list of files will be stored within the riser drawing for later use.

## Scan the floorplan drawings for all rooms and devices
All floorplan files selected in the previous step will be opened and read to extract the following data:

- [[Plan Room|PlanRoom]] definition's Handle, along with the floor and room name/number information.
- [[Device Block|Device]] instances' Handle, along with the device Tag and ID, and the handle of the room it was found within.

The floorplan files should not be open during this process, as that may result in inconsistent data.
The user doesn't need to do anything at this stage.

## Merge the data from the floorplan scans with previously scanned data in the riser drawing
![[MakeRiserFromFloorplans-DataMergeReport-Dialog.png|FloatRight]]
All data imported from the floorplan scan will need to be merged with existing scanned data which has been stored in the riser drawing.
The following discrepancies are being looked for, and you will be made aware of these changes:

- New rooms - Will be added to the end of their floor.
- Deleted rooms - Will be removed from their floor.
- New Devices - Will be added to the end of their room.
- Deleted Devices - Will be removed from their rooms.
- #todo what else does the DataMerge report report?

Upon accepting all data merges, the data will be completely merged, and stored within the riser drawing for later use.

## Organize rooms by floor
![[MakeRiserFromFloorplans-RoomOrganization-Dialog.png|FloatRight]]The rooms which were imported from the floorplan drawing will have been organized by floor,
and after that, I believe they will be in the order in which they were created in the floorplan drawing.
This is almost certainly not the order in which you want them.

Select rooms in the <span class=cmdDialog>Rooms</span> listbox, and use the <span class=cmdDialogButton>Up</span> and <span class=cmdDialogButton>Down</span> buttons to move them around.
By organizing the rooms from top-to-bottom in this list,
you are defining the left-to-right ordering of rooms by floor during riser creation.

Upon clicking <span class=cmdDialogButton>OK</span>, the room ordering will be stored within the riser drawing for later use.


## Organize rooms by drawing
![[MakeRiserFromFloorplans-RiserDwgOrg1.png|FloatRight]]Your next step is to define riser drawings in terms of what rooms you need to see on each.

Use the <span class=cmdDialogButton>Add</span> button to create a new drawing definition.

Use the <span class=cmdDialogButton>Edit</span> button to edit an existing drawing.

Use the <span class=cmdDialogButton>Delete</span> button to remove a drawing from the list.

Upon clicking <span class=cmdDialogButton>OK</span>, the drawing organization will be stored within the riser drawing for later use.


![[MakeRiserFromFloorplans-RiserDwgOrg2.png|FloatRight]]
The specific complement of rooms for a drawing are edited here.

Use the <span class=cmdDialog>Floors</span> & <span class=cmdDialog>Rooms</span> list to select the desired room.
Use the <span class=cmdDialogButton>></span> button to add a selected room to the current drawing list.
Use the <span class=cmdDialogButton>&lt;</span> button to remove the currently selected room from the current drawing list.
Use the <span class=cmdDialogButton>Up</span> & <span class=cmdDialogButton>Down</span> buttons to change the order of rooms in this drawing.



## Create the riser drawing
Your riser drawings will be created from the scanned information:

- Each floor will be created separately, starting at (0, 0), and continuing upward by multiples of 30 units.

If you are planning on performing more scans after you alter the riser drawings,
it would be a good idea to move your riser drawings out of the way from where new ones will be created.

- Rooms will be created in the order specified earlier.

- Devices will be placed at their proper level, according to the settings specified earlier in the command.

Devices are created as if they were placed through [[PutDevice Command|PutDevice]],
with all device settings turned off.
You are able to run [[ChangeDeviceSettings Command|ChangeDeviceSettings]], and select the devices,
and add any information (from [[DeviceManager Command|DeviceManager]] definitions) that you want.


- Everything can be moved, stretched, copied around as necessary.

![[MakeRiserFromFloorplans-Results.png|Full]]
