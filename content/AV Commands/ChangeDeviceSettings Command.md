---
type: AutoCADCommand
commandName: ChangeDeviceSettings
blurb: Change device settings on specific device blocks
aliases:
  - ChangeDeviceSettings
tags:
  - AutoCADCommand
cmdAliases:
  - DevSettings
categories:
  - DevMan
dwgtypes:
  - "[[AV-100 - Floorplan]]"
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
---
# ChangeDeviceSettings
`=this.blurb` ^cbcf2c

#task Use the shred notes
>[!NOTE]
>This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.


Upon creation, using [[PutDevice Command|PutDevice]], a device block will have it's visibility settings stored with it, as was specified in the [[PutDevice Command|PutDevice]] dialog.
These settings can be changed, on a by-instance basis, using [[ChangeDeviceSettings Command|ChangeDeviceSettings]]

---
## Procedure
- Select one or more device blocks created using [[PutDevice Command|PutDevice]].
- Change any settings you want in the dialog.

---
## The Device Settings Dialog
![[ChangeDeviceSettings-Dialog.png|FloatRight]]<span class=cmdDialog>Include</span>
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
>Allows you to add or remove a leader from a placed device.  You will be asked to draw the new leader individually for each selected device.

<span class=cmdDialogButton>OK</span>
>Accept the current device settings, and apply them to the previous device selection.

<span class=cmdDialogButton>Cancel</span>
>Exit the dialog, don't change any device settings.






---
## Things you probably want to do to the devices

- [[UpdateDevices Command|Update]] individual devices,based upon changes made to [[DeviceManager Command|device definitions]].
- [[DevLink Command|Link]] some device blocks.
- Dump a list of devices from the current drawing, using one of the following:
	- [[DeviceLister Command|DeviceLister]].
	- [[DeviceListerSorted command|DeviceListerSorted]].
	- [[DeviceListerFromFunc command|DeviceListerFromFunc]].

- Device blocks are also used in the following functional drawing export tools:

- [[CableLister Command|CableLister]]
- [[CableLister2 command|CableLister2]]
- [[CablePullSchedule Command|CablePullSchedule]]
- [[GearLister Command|GearLister]]


