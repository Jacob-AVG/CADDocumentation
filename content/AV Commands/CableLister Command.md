---
type: AutoCADCommand
commandName: CableLister
blurb: List all cables and their associated block/end-point info in the drawing
aliases:
  - CableLister
tags:
  - AutoCADCommand
  - unreviewed
cmdAliases: 
categories:
  - DataDump
  - PullSchedule
  - Unfinished
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# CableLister
List all cables and their associated block/end-point info in the drawing




## Use
	[[GearLister command|GearLister]] exports a list of cables, and their associated block/endpoint info from a functional drawing to an excel spreadsheet file.
	


## Procedure
	
		
			- {{headerLink(text:Select the cables whose information you want exported|id:cablelistselect)}}
			- {{headerLink(text:AutoCAD analyzes the cables|id:cablelistanalysis)}}
			- {{headerLink(text:Handle the exported data|id:cablelisthandledata)}}
		
	



### Select the cables whose information you want exported
		Select the cables whose information you want to export.
		Your selection will be automatically filtered to only include functional cables.
		


### AutoCAD analyzes the cables
		Each selected cable will be analyzed to find the following properties, if available:
			
				- The other cable, if this cable traverses a bubble.
				- The start and end points of the composite cable.
				- The piece of functional gear at the start and end points, from which the following will be extracted:
					
						- Manufacturer
						- Model
						- Description
					
				
				
				- The functional frame at the start and end points, from which the following will be extracted:
					
						- Room Name
						- Room Number
					
				
				
				- The location box(es) at the start and end points, which will be used to extract the following:
					
						- Location (composed of a concatenation of all containing locations' names)
						- Device block, from which the following will be extracted:
							
								- Device Type
								- Device ID
							
						
					
				
			
		



### Handle the exported data
		Once you've made your selection, the tool will process the drawing for a moment.
		Eventually, AutoCAD will export the cable list to an excel spreadsheet.
		All used cells will be formatted as "text" to ensure proper display of device IDs.
		Each column will also have a filter applied to it, to facilitate navigation of the data.
		You should save this file to your project directory.
		
		![[CableLister-Results.png|Full]]
