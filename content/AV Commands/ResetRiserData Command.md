---
type: AutoCADCommand
commandName: ResetRiserData
blurb: Reset selected hunks of information taken from a floorplan for riser building
aliases:
  - ResetRiserData
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Devices
  - Admin
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# ResetRiserData
Reset selected hunks of information taken from a floorplan for riser building



![[ResetRiserData-Dialog.png|FloatRight]]
Allows for the easy deleting of data from a riser drawing.

<dl>
	<dt><span class=cmdDialog>Level Info</span></dt>
	<dd>
		Information about riser and device levels
		<dl>
			
			<dt><span class=cmdDialog>RiserLevels</span></dt>
			<dd>The generic levels available for devices</dd>

			<dt><span class=cmdDialog>DeviceLevels</span></dt>
			<dd>The specific level associations for each device type</dd>
		</dl>
	</dd>

	<dt><span class=cmdDialog>Scanned Info</span></dt>
	<dd>
		Information scanned from the floorplan drawing files.
		Selecting any of these will cause the items beneath them to also be selected.
		<dl>
			<dt><span class=cmdDialog>FloorplanFiles</span></dt>
			<dd>The list of floorplan files from which the room and device information will be scanned</dd>

			<dt><span class=cmdDialog>AllRoomsInfo</span></dt>
			<dd>The list of all room handles, along with their block names</dd>

			<dt><span class=cmdDialog>RoomsByFloor</span></dt>
			<dd>The listing of each floor, and the order of the rooms within it</dd>

			<dt><span class=cmdDialog>AllDevicesInfo</span></dt>
			<dd>The list of all device handles, along with their device info, and the room handle they are found within</dd>

			<dt><span class=cmdDialog>DevicesByRoom</span></dt>
			<dd>The list of all rooms, and what devices are found within</dd>

			<dt><span class=cmdDialog>DeviceConnections</span></dt>
			<dd>The list of all devices, and their conduit connections</dd>
		</dl>
	</dd>
</dl>
