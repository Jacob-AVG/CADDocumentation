---
type: AutoCADCommand
commandName: UpdateDevices
blurb: Update devices to match the definitions in DeviceManager
aliases:
  - UpdateDevices
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases:
  - DevUpdate
  - DevSync
  - SyncDev
categories:
  - DevMan
dwgtypes:
  - "[[AV-100 - Floorplan]]"
  - "[[AV-200 - Riser]]"
  - "[[AV-300 - Functional]]"
  - "[[AV-400 - Rack]]"
---
# UpdateDevices
Update devices to match the definitions in DeviceManager ^92cc5e



{{note(text:This command requires that this drawing be part of a [[DeviceManager Command|DeviceManager]] project.)}}
## Procedure
Select device blocks created with [[PutDevice Command|PutDevice]],
and press <span class=keyboardKey>Enter</span>, and all selected device blocks will be re-created to reflect changes made in [[DeviceManager Command|DeviceManager]].


## Things you probably want to do to the devices

	
		- [[ChangeDeviceSettings command|Change]] individual device settings.
		- [[DevLink command|Link]] some device blocks.
		- Dump a list of devices from the current drawing, using one of the following:
		
			- [[DeviceLister command|DeviceLister]].
			- [[DeviceListerSorted command|DeviceListerSorted]].
			- [[DeviceListerFromFunc command|DeviceListerFromFunc]].
		
		- Device blocks are also used in the following functional drawing export tools:
		
			- [[CableLister command|CableLister]]
			- [[CableLister2 command|CableLister2]]
			- [[CablePullSchedule command|CablePullSchedule]]
			- [[GearLister command|GearLister]]
		
	
