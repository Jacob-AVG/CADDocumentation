---
type: AutoCADCommand
commandName: DeviceLister
blurb: Extract information about devices in the current drawing
aliases: [DeviceLister]
tags: [AutoCADCommand,unreviewed]
cmdAliases: 
  - "DevLister"
  - "DevList"
categories: []
dwgtypes: 
  - "[[Any Drawing]]"
---
# DeviceLister
Extract information about devices in the current drawing




## Use
	[[DeviceLister command|DeviceLister]] exports a list of cables, and their associated block/endpoint info from a functional drawing to an excel spreadsheet file.
	


## Procedure
		
			
				- {{headerLink(text:Select the device and drawing properties to be exported|id:devlistprops)}}
				- {{headerLink(text:Select the device blocks whose information you would like exported|id:devlistselect)}}
				- {{headerLink(text:Handle the exported data|id:devlisthandledata)}}
			
		
		
		### Select the device and drawing properties to be exported			
				![[DeviceLister-Props-Floorplan.png|FloatRight]]
				A dialog will appear in which you will select the device and drawing properties to be exported.
				There are a number of device properties which are shared among all drawing types,
				then some drawing-specific properties which will only be available if you are in the correct drawing type:
				
				### Device Manager properties
					
						The device properties are either extracted from attributes in the device block,
							or from the [[DeviceManager command|DeviceManager]] device definition.
							
						<span class=cmdDialog>Device Type</span>
								The device type is extracted from an attribute in the device block.
						

						<span class=cmdDialog>Device ID</span>
								The device ID is extracted from an attribute in the device block.
						
						
						<span class=cmdDialog>Combined</span>
								The device type and ID can be combined into a single field in the output.
									Check this box to combine the type and ID.
								
						
						
						<span class=cmdDialog>Device Name</span>
								The Device Name is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
						
						<span class=cmdDialog>Conduit Info</span>
								The Conduit Info is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
						
						<span class=cmdDialog>Power Info</span>
								The Power Info is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
						
						<span class=cmdDialog>Comm Info</span>
								The Comm Info is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
						
						<span class=cmdDialog>Backbox Type</span>
								The Backbox Type is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
						
						<span class=cmdDialog>Mounting Height</span>
								The Mounting Height is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
						
						<span class=cmdDialog>Description</span>
								The Description is extracted from the [[DeviceManager command|DeviceManager]] definition for the device.
						
				
				
				### Floorplan drawing properties
						![[DeviceLister-Props-Floorplan.png|FloatRight]]
						When run from within a Floorplan drawing, [[DeviceLister command|DeviceLister]] will display the Floorplan Properties dialog.
						This gives you access to the [[MakePlanRoom command|MakePlanRoom]] room properties.
						A device placed within the confines of a [[MakePlanRoom command|MakePlanRoom]] room definition will be considered to be "in" that room, 
						and the room's properties can be extracted with the device itself.
						
						
						<span class=cmdDialog>Floor</span>
								Refers to the floor on which this room is located.
						
						
						<span class=cmdDialog>Room Name</span>
								Refers to the room's name.
						
						
						<span class=cmdDialog>Room #</span>
								Refers to the room's number.
						
				
				
				### Riser drawing properties
						![[DeviceLister-Props-Riser.png|FloatRight]]
						When run from within a riser drawing, [[DeviceLister command|DeviceLister]] will display the Riser properties dialog.
						This gives you access to the [[MakePlanRoom command|MakePlanRoom]] room properties.
						
						The plan is that, from a riser drawing in which [[MakeRiserFromFloorplans command|MakeRiserFromFloorplans]] has been run,
						the floor and room properties would be read for each separate drawing, and compiled together, 
						as if you had run [[DeviceLister command|DeviceLister]] from each floorplan drawing.
						
						<span class=cmdDialog>Floor</span>
								Refers to the floor on which this room is located.
						
						
						<span class=cmdDialog>Room Name</span>
								Refers to the room's name.
						
						
						<span class=cmdDialog>Room #</span>
								Refers to the room's number.
						
				
				
				### Functional drawing properties
						![[DeviceLister-Props-Functional.png|FloatRight]]
						When run from within a Functional drawing, [[DeviceLister command|DeviceLister]] will display the Functional Properties dialog.
						This gives access to the functional drawing properties based on the placement of the device block.
						
						
						<span class=cmdDialog>Locations</span>
								Locations are extracted from [[LocBox command|Location Boxes]].
								See [[GearLister command|GearLister Frames]] for more info.
						
						
						<span class=cmdDialog>Room Number</span>
								Room Number is extracted from the containing [[FuncFrames command|Functional Frame]]. 
								See [[GearLister command|GearLister Frames]] for more info.
						
						<span class=cmdDialog>Room Name</span>
								Room Name is extracted from the containing [[FuncFrames command|Functional Frame]].  
								See [[GearLister command|GearLister Frames]] for more info.
						
						<span class=cmdDialog>Dwg Number</span>
								Dwg Number is extracted from the containing [[FuncFrames command|Functional Frame]].  
								See [[GearLister command|GearLister Frames]] for more info.
						
				
		
		
		
		### Select the device blocks whose information you would like exported
				You are now tasked with selecting the device blocks whose information you would like exported.
				Select the devices manually (your selection will be automatically filtered to only select devices),
				or type <span class=cmdPrompt>All</span> to select everything.
				
				In a riser drawing, it is likely that you will not select the devices in the same manner.
		
		
		
		### Handle the exported data
				Once you've made your selection, the tool will process the drawing for a moment.
				Eventually, AutoCAD will export the device list to an excel spreadsheet.
				All used cells will be formatted as "text" to ensure proper display of device IDs.
				Each column will also have a filter applied to it, to facilitate navigation of the data.
				You should save this file to your project directory.
				
				![[DeviceLister-Results.png|Full]]
		
