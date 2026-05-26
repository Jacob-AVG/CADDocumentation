---
type: AutoCADCommand
commandName: PutDevice
blurb: Allow the user to select a device, and place it in space at a specified scale and some other stuff
aliases:
  - PutDevice
tags:
  - AutoCADCommand
cmdAliases:
  - PutDev
  - DevPut
  - PD
categories:
  - DevMan
dwgtypes:
  - "[[AV-100 - Floorplan]]"
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
---
# PutDevice
Allow the user to select a device, and place it in space at a specified scale and some other stuff ^5f2ed0

#todo reference shared DevMan dependence note
>[!NOTE]
>This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.

>[!NOTE]
>[[SetDrawingScaleType Command|SetDrawingScaleType]] will be automatically run if needed at the start of the command.

---
## Procedure
- Select device
- Specify labelling options
- Specify placement options
- Place the device(s)

---
## PutDevice Dialog
![[PutDevice-Dialog.png|FloatRight]]Select a device type and placement options

<span class=cmdDialog>Devices</span>
>Lists the devices as defined in [[DeviceManager Command|DeviceManager]].

<span class=cmdDialog>Device Info</span>
>Lists all info for the currently seleted device.

<span class=cmdDialog>Labelling</span>
>During device placement, you can have the option to label the placed device blocks.
>This tool will auto-increment, starting at "Start #", and avoiding duplicate labels in the current drawing.

<span class=cmdDialog>Use ID</span>
>By default, when using [[PutDevice Command|PutDevice]], you are placing unlabelled device blocks.
>Checking this box will activate auto-incrementing ID labels for the placed device blocks.

<span class=cmdDialog>Prefix</span>
>Provide an optional prefix.  This can be any character. This will go at the start of the label, because that's what a prefix is.

<span class=cmdDialog>Suffix</span>
>Provide an optional suffix. This can be any character. This will go at the end of the label, because that's what a suffix is.


<span class=cmdDialog>Start #</span>
>Provide a starting number.  The auto-incrementing labeller will start at this number.

<span class=cmdDialog>Include</span>
>Allows you to place power and comm symbols, and add backbox and height information, to the device blocks during placement.
>All of this information is from the device definition.


<span class=cmdDialog>Symbol Side</span>
>If power and comm symbols are being placed, this controls the side of the device block on which the symbols will be placed.

<span class=cmdDialog>Box</span>
>It may be useful to contain the placed device block, power & comm symbols, and attributes within a box, for clarity on the drawing.

<span class=cmdDialog>Box</span>
>Draws a rectangular polyline around the placed objects.

<span class=cmdDialog>Wipeout</span>
>Also creates a wipeout of the same size as the Box, which will occlude things behind/under the placed objects.

<span class=cmdDialog>MLeader</span>
>There isn't always room to place all of your devices directly within a specific area. In those cases, it may be helpful to define the device location with a leader.

<span class=cmdDialog>MLeader</span>
>Will create an MLeader during device placement.

<span class=cmdDialogButton>Manage Devices</span>
>Launches the command [[DeviceManager Command|DeviceManager]].

<span class=cmdDialogButton>Set DwgScaleType</span>
>Launches the command [[SetDrawingScaleType Command|SetDrawingScaleType]].

<span class=cmdDialogButton>OK</span>
>Accept the current device selection and placement options, and proceed to the device placement process.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, don't place any devices.

---
## Device Placement
Devices can be placed on their own ([[#Normal Placement]]), or with a [[#Leader Placement|leader]]

### Normal Placement
<span class=cmdPrompt>Specify insertion point for next device or &lt;End>:</span>
>Select the desired location for the device.
>You are placing the device block by it's center point.

### Leader Placement
<span class=cmdPrompt>Specify leader point or [Undo/End]&lt;End>:</span>
>Select points on the leader.  You are starting at the arrow end of the leader.
>Upon ending the leader, the device block will be placed at the end of the leader.


<span class=cmdPrompt>Undo</span>
>Remove the previously selected point from the leader line.

<span class=cmdPrompt>End</span>
>Press <span class=keyboardKey>E</span>, or press <span class=keyboardKey>Enter</span> to end placement.

<span class=keyboardKey>Escape</span>
>Will Cancel the command, but will leave all placed devices.



---

## Things you probably want to do to the devices


- [[UpdateDevices Command|Update]] individual devices, based upon changes made to [[DeviceManager Command|device definitions]].
- [[ChangeDeviceSettings Command|Change]] individual device settings.
- [[DevLink Command|Link]] some device blocks.
- Dump a list of devices from the current drawing, using one of the following:
	- [[DeviceLister Command|DeviceLister]].``
	- [[DeviceListerSorted command|DeviceListerSorted]].
	- [[DeviceListerFromFunc command|DeviceListerFromFunc]].``

- Device blocks are also used in the following functional drawing export tools:

- [[CableLister Command|CableLister]]
- [[CableLister2 command|CableLister2]]
- [[CablePullSchedule Command|CablePullSchedule]]
- [[GearLister Command|GearLister]]

	
