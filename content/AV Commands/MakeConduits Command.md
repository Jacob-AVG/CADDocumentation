---
type: AutoCADCommand
commandName: MakeConduits
blurb: Create a bunch of conduits
aliases:
  - MakeConduits
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - Conduit
dwgtypes:
  - "[[AV-200 - Riser]]"
---
# MakeConduits
Create a bunch of conduits



[[MakeConduits Command|MakeConduits]] draws a number of conduits together in an offset bus, to a common location.
This tool currently only "knows" about one way of connecting from a device,
and that's in the middle of the top or bottom of the device block.
Multiple conduit connections will have to be created manually by the user.

For the purpose of this tool, it is assumed that conduits travel a specific type of path.

	- A vertical segment
	- A horizontal segment
	- A vertical segment



## Procedure

	
		- Select one or more [[PutDevice command|devices]]
		- Draw the conduits up or down by a set amount
		- Land all of the drawn conduits to a common location
	


## Select one or more devices
Simply select any [[PutDevice Command|devices]] that you would like to draw conduits from.

## Draw the conduits up or down by a set amount

	<dl>
		<dt><span class=cmdPrompt>Set the minimum height or [Buss(Off)]: </span></dt>
		<dd>Here, you are setting the vertical distance from the selected devices,
		to the first conduit to turn.</dd>
		<dd>If you are drawing upward from the devices,
		this will be the vertical distance from the highest device to the lowest conduit.</dd>
		<dd>If you are drawing downward from the devices,
		this will be the vertical distance from the lowest device to the highest conduit.</dd>
		<dd>Choosing the <span class=cmdPrompt>Buss</span> option will toggle bussing.  
		When "On", the conduits will leave their respective devices and join a single bus.
		When "Off", each conduit will be offset from the previous one.</dd>
	</dl>


## Land all of the drawn conduits to a common location

	<dl>
		<dt><span class=cmdPrompt>Set the horizontal distance or [Buss(Off)]: </span></dt>
		<dd>Here, you are setting the horizontal distance from the selected devices,
		to the first conduit to turn vertically.
		You are also setting the vertical position of the end of the conduits</dd>
		<dd>If you are drawing to the right of the devices,
		this will be the horizontal distance from the right-most device to the left-most conduit.</dd>
		<dd>If you are drawing to the left of the devices,
		this will be the horizontal distance from the left-most device to the right-most conduit.</dd>
		<dd>Choosing the <span class=cmdPrompt>Buss</span> option will toggle bussing.  
		When "On", the conduits will leave their respective devices and join a single bus.
		When "Off", each conduit will be offset from the previous one.</dd>
	</dl>



At this point, the conduits have been drawn.
They are simple polyline objects, which can be moved, copied, deleted, etc.

## Things you probably want to do with the conduits:

	
		- [[ConduitLoop command|Add fillets]] to the conduits
		- [[ConduitDLoop command|Remove fillets]] from the conduits
		- [[ConduitFillFromDev command|Label conduit contents]], as specified in [[DeviceManager command|DeviceManager]]
		- [[ConduitFill command|Label conduit contents]], specified manually
	
